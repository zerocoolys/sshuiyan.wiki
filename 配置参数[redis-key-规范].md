匹配规则 | key   |  value
--------|-------|---------
trackid -> typeid | **tt**:[trackid] | [estypeid]
trackid -> siteid | **ts**:[trackid] | [siteid]
siteid -> trackid | **st**:[siteid] |[trackid]
trackid ->siteurl| **tsu**:[trackid] |[siteurl
***
]
trackid ->sitejson| **tsj**:[trackid] | [[站点JSON]
(https://github.com/zerocoolys/sshuiyan/wiki/%E9%85%8D%E7%BD%AE%E5%8F%82%E6%95%B0%5Bredis-key-%E8%A7%84%E8%8C%83%5D#%E7%AB%99%E7%82%B9-json)]
siteid -> 鼠标点击|  [siteid]:**m**:[site_url] | [[鼠标点击JSON](https://github.com/zerocoolys/sshuiyan/wiki/%E9%85%8D%E7%BD%AE%E5%8F%82%E6%95%B0%5Bredis-key-%E8%A7%84%E8%8C%83%5D#%E9%BC%A0%E6%A0%87%E7%82%B9%E5%87%BBjson)]
siteid -> 事件跟踪 |  [siteid]:**e**:[event_page] | [[事件配置JSON](https://github.com/zerocoolys/sshuiyan/wiki/%E9%85%8D%E7%BD%AE%E5%8F%82%E6%95%B0%5Bredis-key-%E8%A7%84%E8%8C%83%5D#%E4%BA%8B%E4%BB%B6%E9%85%8D%E7%BD%AEjson)]
siteid -> 时长转换|  **t**:[siteid] | [时长转换JSON]
siteid -> PV转换 |  **p**:[siteid] | [PV转换JSON]


### Example

#### 鼠标点击JSON

``` json
{
    "mouse": true
}

```

#### 站点 JSON

``` json
{
  "siteid":".....",
  "siteurl":"http://www.163.com",
  "sitepause":"true|false"  true:暂停，false:开启（默认）
}

````

#### 事件转换配置JSON

``` json
{
   "evt":[
      {
          "id" : "elementid",  事件元素ID
          "evttag" : "btn_click",  事件目标名称
          "evpage" :"www.best-ad.cn/login"  事件转换页面
      },
      ......
   ]

}

```
#### 时长转换JSON

``` json
{
    "ttpause" : "true|false",  true:暂停，false:开启（默认）
    "tttime" : "30"   时长 单位：秒
}

```
#### PV转换JSON

``` json
{
    "pvpause" : "true|false",  true:暂停，false:开启（默认）
    "pvtimes" : "3"   访问次数 单位:次
}

```