
---
## 1、工单列表
请求地址 :http://localhost:8080/organize/employeeByCode

请求类型：post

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