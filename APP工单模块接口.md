
---
## 1、工单列表
请求地址 :http://localhost:8080/maintenanceWork/appWorkList

请求类型：get

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| state| String |工单状态码| 是|
| page| String |初始页码| 是|
| size| Integer|每页数量| 是|


`输入数据示例`
```
{
"page":"1",
"size":1
}
```
`输出数据示例` 
```
{
  "code": 200,
  "msg": "成功",
  "data": {
    "content": [
      {
        "workNo": "GD2019121002",
        "workType": 2,
        "id": 648938,
        "state": 15,
        "gmtCreate": "2019-01-21 17:13:34"
      }
    ],
    "pageable": {
      "sort": {
        "sorted": false,
        "unsorted": true
      },
      "offset": 0,
      "pageSize": 1,
      "pageNumber": 0,
      "paged": true,
      "unpaged": false
    },
    "totalElements": 31,
    "totalPages": 31,
    "last": false,
    "number": 0,
    "size": 1,
    "sort": {
      "sorted": false,
      "unsorted": true
    },
    "numberOfElements": 1,
    "first": true
  }
}
```


---
## 2、工单签到||完成
请求地址 :http://localhost:8080/maintenanceWork/appWorkRegister

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| workId|long|工单id| 否|
| createTime| date-time|签到时间| 否|
| endTime| date-time|结束时间（执行签到时可空）| 是|
| address| string|地址| 否|
| state| integer|签到状态（0：签到 1：完成）| 否|


`输入数据示例`
```
{
"workId":628336,
"createTime":2019/1/24
"endTime":2019/1/24
"address":四川省
"state":1
}
```
`输出数据示例` 
```
{
  "code": 200,
  "msg": "成功",
  "data": null
}
```



---
## 3、获取工单签到信息
请求地址 :http://localhost:8080/maintenanceWork/appWorkRegisterInfo

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| workId|long|工单id| 否|



`输入数据示例`
```
{
"workId":626559
}
```
`输出数据示例` 
```
{
  "code": 200,
  "msg": "成功",
  "data": {
    "id": 649578,
    "workId": 626559,
    "gmtCreate": "2019-01-23 16:00:00",
    "gmtFinish": "2019-01-23 16:00:00",
    "builderId": 623620,
    "builder": "杨二娃 ",
    "address": "四川长虹科技大厦",
    "state": 1
  }
}
```


---
## 4、工单完成提交
请求地址 :http://localhost:8080/maintenanceWork/appWorkFinish

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| workId|long|工单id| 否|
| sustainedTime|Integer|持续时间| 否|
| desc|String|简介| 否|
  


`输入数据示例`
```
{
"workId":626559
"sustainedTime":1
"desc":已处理
"workSheetMaterialDTOS":[
{
 "materielNo":"qw111000"
 "materielName":"螺丝"
 "materielModel":"qw111000"
 "planCount":"5"
 "actualCount":"5"
 "unit":"个"
 "price":"100"
 "supplier":"长虹制造"
 },{
 "materielNo":"qw111000"
 "materielName":"螺丝"
 "materielModel":"qw111000"
 "planCount":"5"
 "actualCount":"5"
 "unit":"个"
 "price":"100"
 "supplier":"长虹制造"
 }
 ]
}
```
`输出数据示例` 
```
{
  "code": 400,
  "msg": "对不起，当前工单还有人员未完成",
  "data": null
}

{
  "code": 200,
  "msg": "工单完成",
  "data": null
}
```
