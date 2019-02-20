
---
## 1、版本更新
请求地址 :http://localhost:8080/version/getVersion

请求类型：get

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| versionCode| Integer |版本号| 是|


`输入数据示例`
```
{
"versionCode":101
}
```
`输出数据示例` 
```
{
  "code": 200,
  "msg": "成功",
  "data": {
    "versionType": 1,
    "gmtModified": "2019-02-20T06:59:22.000+0000",
    "updateUrl": "192.168.1.104:8080",
    "isOk": false(false非最新版本),
    "versionData": "测试",
    "id": 3,
    "state": 1,
    "gmtCreate": "2019-02-20T06:59:18.000+0000",
    "versionCode": 103
  }
}
```

