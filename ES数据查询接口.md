
时间偏移量
--------------------

| 时间 			   | startOffset                  | endOffset        |
 ----------------- | ---------------------------- | ------------------
| 今天 			   | `0`           				  | `0`              |
| 昨日      		   | `-1`            			  | `-1`   			 |
| 最近7天           | `-7` 						  | `-1` 			 |
| 最近30天          | `-30` 						  | `-1` 			 |
| 自定义            | `?(<=0)` 						  | `?(<=0)` 			 |


### 统计指标标识

**Elasticsearch** 查询的指标(quota)参数说明:

名称	 	  	 | 标识
--------     | ---
浏览量	     | pv
访客数		 | uv
访问次数    	 | vc
跳出率    	 | outRate
抵达率    	 | arrivedRate
页面转化    	 | pageConversion
事件转化    	 | eventConversion
IP数    		 | ip
新访客数    	 | nuv
新访客比率	 | nuvRate
平均访问时长   | avgTime
平均访问页数   | avgPage


### 统计维度标识

**Elasticsearch** 查询维度(dimension)传入的参数说明:

> **Note:** 除时间轴维度外, 其余维度的参数均为ES的文档字段;若不需要维度传入null即可

时间轴维度
:   period

访问来源
:   rf_type(1 -> 直接访问, 2 -> 搜索引擎, 3 -> 外部链接)

访问设备
:   pm(0 -> PC, 1 -> Mobile)

地域分析
:   region(省份), city(城市)

新老访客
:   ct(0 -> 新访客, 1 -> 老访客)


### 函数方法接口

```
	/**
     * 
     * @param es  Elasticsearch Client
     * @param indexes  需要查询的索引, 参数为数组形式
     * @param type  Elasticsearch的索引类型(为trackId, 开发环境下为1)
     * @param quotas  统计指标, 参数为数组形式
     * @param dimension  统计维度(时间维度下默认值为: "period", 其余统计维度的值均为ES的文档字段)
     * @param filters  过滤器(参数形式为JSON对象数组: [{"city": ["成都市", "北京市"]}, {"rf_type": [1, 2]}],               "city"与"rf_type"为ES的文档字段)
     * @param start  开始时间(毫秒数)
     * @param end  结束时间(毫秒数)
     * @param interval  时间间隔(每天为24小时间隔, 大于一天的以天为间隔)
     * @param callbackFn  回调函数
     */
search: function (es, indexes, type, quotas, dimension, filters, start, end, interval, callbackFn) {
	 // implement
};

```

> **调用说明:**

> - about **start & end**:
> ```
> // 返回一个long型数组, 为毫秒值, period[0] -> start, period[1] -> end
> var period = date.period(startOffset, endOffset);
> ```
> - about **interval**:
> ```
> // 根据不同的时间偏移量返回相应的时间间隔毫秒值
> var interval = date.interval(startOffset, endOffset);
> ```
