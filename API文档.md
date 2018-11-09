# 企业API
## 1、根据ID获取所有企业
请求地址 :http://api/enterprise/all/

请求类型：get

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| id | int |id| 否 |
| pageCurrent | int |第几页| 是 |
| pageSize | int |单页容量| 是 |

`输出数据示例` 
```
{
	"code": "A01020201",
	"msg": "权限校验未通过",
	"data": {}
}

```
|入参| 描述 |
|--|--|
| id | int |
| pageCurrent | int |
| pageSize | int |
---