
---
## 1、版本更新
请求地址 :http://localhost:8080/version/getVersion

请求类型：get

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| versionCode| Integer |版本号| 否 |
| versionType| Integer |版本类型(安卓 1 ，IOS传2)| 是|


`输入数据示例`
```
{
"versionCode":101
"versionType":1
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


---
## 2、版本信息上传
请求地址 :http://localhost:8080/version/saveVersion

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| versionCode| Integer |版本号| 否|
|versionType| Integer|版本类型（1为安卓，2为IOS）|否|
| versionData| string |版本信息| 否|
| updateUrl| string |更新地址| 否|
| gmtCreate| date-time |创建时间| 否|
| gmtModified| date-time |编辑时间| 否|
| state| Integer |状态| 否|

`输入数据示例`
```
{
"versionCode":101
"versionType":1
"versionData":"测试版本"
"updateUrl":"192.168.1.104"
"gmtCreate":"2019/01/01"
"gmtModified":"2019/01/03"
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

