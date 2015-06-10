匹配规则 | key   |  value
--------|-------|---------
trackid -> siteid | **t**:[trackid] | [siteid]
trackid ->sitejson|  **tj**:[trackid] | [_站点JSON_]
siteid -> 鼠标点击|  **m**:[siteid]:[url] | [true\|false]
siteid -> 事件跟踪 |  **e**:[siteid]:[url] | [_事件配置JSON_]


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