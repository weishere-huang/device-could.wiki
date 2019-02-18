
---
## 1、APP故障列表
请求地址 :http://localhost:8080/fault/appList

请求类型：get

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| page| String |初始页码(-1查全部)| 是|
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
        "gmtCreate": "2018-12-21 06:37",
        "id": 2,
        "faultDesc": "我是渣渣辉，系兄弟就来砍我",
        "faultNo": "GZ20181221001"
      }
    ],
    "pageable": {
      "sort": {
        "sorted": false,
        "unsorted": true
      },
      "offset": 0,
      "pageNumber": 0,
      "pageSize": 1,
      "unpaged": false,
      "paged": true
    },
    "totalPages": 5,
    "totalElements": 5,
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