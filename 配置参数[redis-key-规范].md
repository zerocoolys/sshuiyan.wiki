匹配规则 | key   |  value
--------|-------|---------
trackid ->siteid|  **track**:[trackid] | [siteid]
siteid -> 鼠标点击|  **mouse**:[siteid]:[url] | [true\|false]
siteid -> 事件跟踪 |  **evt**:[siteid]:[url] | [事件配置JSON]




### Example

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