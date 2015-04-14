### 如何使用

初始化：` cf.renderChart(data,chartConfig);`

`data`:服务器返回数据,格式为：

`{`

     label:"uv",

     data:[

     {key:"xxx",value:123},

     {key:"xxx",value:123},...],

     config:{

      dataKkey:"xxx",

      dataValue:"xxx"

     }

`}`

`chartConfig`:图表配置参数：

1. `chartObj` 图表对象，使用` cf.renderChart(data,chartConfig);`前需要初始化chartObj类型，
这里指已经初始化后的，也就是通过：
`var chart=echarts.init(document.getElementById(chartConfig.chartId));`初始化后的chart对象，
eg：`chartConfig['chartObj']=chart;cf.renderChart(data,chartConfig);`

2. `legendData：`：require ，图例说明，数组类型：eg： `legendData: ["pv", "uv", "跳出率", "抵达率"]`，array

3. `chartId`:require,要渲染的图表元素id，string

4.  `chartType`: require,图表类型,目前支持line，bar，map，pie三种图形，string

5. `dataKey` : "require",传入数据的key值，string

6. `dataValue`: "require"传入数据的value值，string

7. `bGap`:图表首行缩进，bool

8. `min_max`:是否显示最大值最小值，bool

9. `serieName`:饼状图说明，只用于pie类型图表