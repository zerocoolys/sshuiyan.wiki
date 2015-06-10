匹配规则 | key   |  value
--------|-------|---------
trackid -> siteid | **t**:[trackid] | [siteid]
trackid ->sitejson|  **tj**:[trackid] | [[站点JSON](https://github.com/zerocoolys/sshuiyan/wiki/%E9%85%8D%E7%BD%AE%E5%8F%82%E6%95%B0%5Bredis-key-%E8%A7%84%E8%8C%83%5D#%E7%AB%99%E7%82%B9-json)]
siteid -> 鼠标点击|  **m**:[siteid]:[url] | [true\|false]
siteid -> 事件跟踪 |  **e**:[siteid]:[url] | [[事件配置JSON](https://github.com/zerocoolys/sshuiyan/wiki/%E9%85%8D%E7%BD%AE%E5%8F%82%E6%95%B0%5Bredis-key-%E8%A7%84%E8%8C%83%5D#%E4%BA%8B%E4%BB%B6%E9%85%8D%E7%BD%AEjson)]


### Example

#### 站点 JSON

``` json
{
  "siteid":".....",
  "siteurl":"http://www.163.com"
}

````

#### 事件配置JSON

``` json
{
   "evt":[
      {
          "id" : "elementid",
          "evttag" : "btn_click"
      }
   ]

}

```