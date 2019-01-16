
---
## 1、通过组织机构代码查询员工信息
请求地址 :http://localhost:8080/organize/employeeByCode

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| organizeCode| String |组织机构代码| 否 |
| page| String |初始页码| 是|
| size| Integer|每页数量| 是|


`输入数据示例`
```
{
"organizeCode":"1003002001",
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
        "birthday": "2018-12-13",
        "phone": "13300000000",
        "entryTime": "2018-12-20",
        "position": "工程师",
        "name": "龚其",
        "organizeName": "工程部",
        "img": "img:2018/12/20/1545302121393.jpg",
        "state": 1,
        "email": "110@qq.com",
        "employeeNo": "20151102"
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
      "unpaged": false,
      "paged": true
    },
    "totalElements": 17,
    "last": false,
    "totalPages": 17,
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