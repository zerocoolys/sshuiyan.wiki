# Cardinality聚合查询分析

## 查询语句分析

```java


Boolean rehash = null;
XContentParser.Token token;
        String currentFieldName = null;
        while ((token = parser.nextToken()) != XContentParser.Token.END_OBJECT) {
            if (token == XContentParser.Token.FIELD_NAME) {
                currentFieldName = parser.currentName();
            } else if (vsParser.token(currentFieldName, token, parser)) {
                continue;
            } else if (token.isValue()) {
              // 可以传递rehash 参数
                if ("rehash".equals(currentFieldName)) {
                    rehash = parser.booleanValue();
                } else if (PRECISION_THRESHOLD.match(currentFieldName)) { 
                  // 精确度控制
                    precisionThreshold = parser.longValue();
                } else {
                    throw new SearchParseException(context, "Unknown key for a " + token + " in [" + name + "]: [" + currentFieldName + "].");
                }
            } else {
                throw new SearchParseException(context, "Unexpected token " + token + " in [" + name + "].");
            }
        }

        ValuesSourceConfig<?> config = vsParser.config();

        // 如果查询中没有设置rehash，则根据查询的字段来确认是否需要
        // 依据: Murmur3FieldMapper
        if (rehash == null && config.fieldContext() != null && config.fieldContext().mapper() instanceof Murmur3FieldMapper) {
            rehash = false;
        } else if (rehash == null) {
            rehash = true;
        }

        return new CardinalityAggregatorFactory(name, config, precisionThreshold, rehash);
```

聚合工厂实例构造完成

## 工厂类生成聚合实例

CardinalityAggregatorFactory.create()

```java

// 非数字类型的字段必须要进行hash
if (!(valuesSource instanceof ValuesSource.Numeric) && !rehash) {
            throw new AggregationExecutionException("Turning off rehashing for cardinality aggregation [" + name + "] on non-numeric values in not allowed");
        }
        // 关键点
        // parent.estimatedBucketCount 如果是单一聚合，bucketcount == 1
        // 否则传递上一级聚合的涉及到的桶大小

        // 暂时先不考虑precision参数
        return new CardinalityAggregator(name, parent == null ? 1 : parent.estimatedBucketCount(), valuesSource, rehash, precision(parent),
                config.formatter(), context, parent);

```
实例生成时需要检查字段类型是否能够做聚合操作

## 聚合

CardinalityAggregator.createCollector()


```java


        // if rehash is false then the value source is either already hashed, or the user explicitly
        // requested not to hash the values (perhaps they already hashed the values themselves before indexing the doc)
        // so we can just work with the original value source as is

        // 这样看来如果在索引之前就hash会加快性能
if (!rehash) {
           MurmurHash3Values hashValues = MurmurHash3Values.cast(((ValuesSource.Numeric) valuesSource).longValues());
           return new DirectCollector(counts, hashValues);
       }


       if (valuesSource instanceof ValuesSource.Numeric) {
           ValuesSource.Numeric source = (ValuesSource.Numeric) valuesSource;
           MurmurHash3Values hashValues = source.isFloatingPoint() ? MurmurHash3Values.hash(source.doubleValues()) : MurmurHash3Values.hash(source.longValues());
           return new DirectCollector(counts, hashValues);
       }

       if (valuesSource instanceof ValuesSource.Bytes.WithOrdinals) {
           ValuesSource.Bytes.WithOrdinals source = (ValuesSource.Bytes.WithOrdinals) valuesSource;
           final RandomAccessOrds ordinalValues = source.ordinalsValues();
           final long maxOrd = ordinalValues.getValueCount();
           if (maxOrd == 0) {
               return new EmptyCollector();
           }

           final long ordinalsMemoryUsage = OrdinalsCollector.memoryOverhead(maxOrd);
           final long countsMemoryUsage = HyperLogLogPlusPlus.memoryUsage(precision);
           // only use ordinals if they don't increase memory usage by more than 25%
           if (ordinalsMemoryUsage < countsMemoryUsage / 4) {
               return new OrdinalsCollector(counts, ordinalValues, bigArrays);
           }
       }

       return new DirectCollector(counts, MurmurHash3Values.hash(valuesSource.bytesValues()));
```
Collector的作用是在遍历luceneindex时获取原始数据

1.  DirectCollector
2.  OrdinalCollector

## OrdinalCollector

涉及到lucene的相关知识

1.  lucene的每一条记录称之为 Document，并分配一个doc id
2.  访问lucene索引的数据必须根据id查找
3.  id表示起在index中的位置，通过RandomAccess访问到内存（磁盘）相应位置之后，调用index相关的方法往后查找对应额数据在内存（磁盘）的位置

```java
public void collect(int doc, long bucketOrd) {
            // 尝试增大已访问数据的容量
           visitedOrds = bigArrays.grow(visitedOrds, bucketOrd + 1);
           // 根据当前桶获取相对较小区间的BitSet
           FixedBitSet bits = visitedOrds.get(bucketOrd);
           if (bits == null) {
             // 如果没有则创建一个
               bits = new FixedBitSet(maxOrd);
               visitedOrds.set(bucketOrd, bits);
           }
           // 设置RandomAccess的起始位置
           // document的开始位置
           values.setDocument(doc);
           // 获取该document的候选值的位置
           final int valueCount = values.cardinality();
           // 保存位置
           for (int i = 0; i < valueCount; ++i) {
               bits.set((int) values.ordAt(i));
           }
       }

````

```java

       public void postCollect() {
         // 合并桶
           final FixedBitSet allVisitedOrds = new FixedBitSet(maxOrd);
           for (long bucket = visitedOrds.size() - 1; bucket >= 0; --bucket) {
               final FixedBitSet bits = visitedOrds.get(bucket);
               if (bits != null) {
                   allVisitedOrds.or(bits);
               }
           }

           // 遍历所有的候选值位置
           // 因为凡是通过OrdCollect收集的数据都是非数值型，所以要进行rehash(参考Murmur3FieldMapper.innerParseCreateField)
           final org.elasticsearch.common.hash.MurmurHash3.Hash128 hash = new org.elasticsearch.common.hash.MurmurHash3.Hash128();
           try (LongArray hashes = bigArrays.newLongArray(maxOrd, false)) {
               for (int ord = allVisitedOrds.nextSetBit(0); ord != -1; ord = ord + 1 < maxOrd ? allVisitedOrds.nextSetBit(ord + 1) : -1) {
                   final BytesRef value = values.lookupOrd(ord);
                   org.elasticsearch.common.hash.MurmurHash3.hash128(value.bytes, value.offset, value.length, 0, hash);
                   // 保存hash结果
                   hashes.set(ord, hash.h1);
               }

              
               for (long bucket = visitedOrds.size() - 1; bucket >= 0; --bucket) {
                   final FixedBitSet bits = visitedOrds.get(bucket);
                   if (bits != null) {
                       for (int ord = bits.nextSetBit(0); ord != -1; ord = ord + 1 < maxOrd ? bits.nextSetBit(ord + 1) : -1) {
                         // counts == HyperLogLog算法
                           counts.collect(bucket, hashes.get(ord));
                       }
                   }
               }
           }
       }
```

https://github.com/elastic/elasticsearch/blob/2.0/plugins/mapper-murmur3/src/main/java/org/elasticsearch/index/mapper/murmur3/Murmur3FieldMapper.java


