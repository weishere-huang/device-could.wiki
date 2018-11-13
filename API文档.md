# 企业API
## 1、根据ID获取所有企业
请求地址 :http://localhost:8080/enterprise/findOne/

请求类型：get

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| id | int |id| 否 |
| token | String |权限验证token| 是 |

`输入数据示例`
```
{
"id":"79"
}
```
`输出数据示例` 
```
{
  "code": 200,
  "msg": "成功",
  "data": {
    "id": 79,
    "name": "长虹",
    "address": "绵阳",
    "phone": "08251112222",
    "creditCode": "chang",
    "businessLicenseImg": "CHANGHONG",
    "legalPerson": "小三",
    "gmtCreate": "2018-11-13T02:57:23.000+0000",
    "gmtModified": "2018-11-13T02:57:23.000+0000",
    "state": 0
  }
}

```
`输出数据列表` 
```
{
  "code": 状态码,
  "msg": "信息",
  "data": [
    {
      "id": id,
      "name": 名称,
      "address": 地址,
      "phone": 企业电话号码,
      "creditCode": 统一信用代码,
      "businessLicenseImg":营业执照,
      "legalPerson": 法人代表,
      "gmtCreate": 创建时间,
      "gmtModified": 更新时间,
      "state": 0
    }
  ]
}
```
---
## 2、获取所有企业
请求地址 :http://localhost:8080/enterprise/all

请求类型：get

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| token | String |权限验证用token| 是 |
| page | int |第几页| 是 |
| size | int |单页容量| 是 |
`输入数据示例`
```
{
}
```
`输出数据示例` 
```
{
  "code": 200,
  "msg": "成功",
  "data": [
    {
      "id": 79,
      "name": "长虹",
      "address": "绵阳",
      "phone": "08251112222",
      "creditCode": "chang",
      "businessLicenseImg": "CHANGHONG",
      "legalPerson": "小三",
      "gmtCreate": "2018-11-13T02:57:23.000+0000",
      "gmtModified": "2018-11-13T02:57:23.000+0000",
      "state": 0
    },
    {
      "id": 82,
      "name": "长虹",
      "address": "绵阳",
      "phone": "08251112222",
      "creditCode": "chang",
      "businessLicenseImg": "CHANGHONG",
      "legalPerson": "小三",
      "gmtCreate": "2018-11-13T02:57:38.000+0000",
      "gmtModified": "2018-11-13T02:57:38.000+0000",
      "state": 0
    },
    {
      "id": 85,
      "name": "长虹",
      "address": "绵阳",
      "phone": "08251112222",
      "creditCode": "chang",
      "businessLicenseImg": "CHANGHONG",
      "legalPerson": "小三",
      "gmtCreate": "2018-11-13T02:59:10.000+0000",
      "gmtModified": "2018-11-13T02:59:10.000+0000",
      "state": 0
    }
  ]
}
```
`输出数据列表` 
```
{
  "code": 状态码,
  "msg": 信息,
  "data": [
    {
      "id":id,
      "name": 名称,
      "address": 地址,
      "phone": 企业电话号码,
      "creditCode": 统一信用代码,
      "businessLicenseImg":营业执照,
      "legalPerson": 法人代表,
      "gmtCreate": 创建时间,
      "gmtModified": 更新时间,
      "state": 0
    }
  ]
}
```

---
## 3、根据IDS批量删除企业
请求地址 :http://localhost:8080/enterprise/delete/

请求类型：delete

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| ids | String |id字符串，逗号隔开| 否 |
| token | String |权限验证token| 是 |

`输入数据示例` 
```
{
 "ids":"79,82"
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
`输出列表` 
```
{
  "code": 200,
  "msg": "成功",
  "data": null
}
````
---
## 4、添加企业
请求地址 :http://localhost:8080/enterprise/add

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| token | String |权限验证token| 是 |
| enterpriseName | String |企业名称| 否 |
| enterpriseAddress | String |企业地址| 否 |
| enterprisePhone | String |企业电话| 否 |
| creditCode | String |统一信用代码| 否 |
| businessLicenseImg | String |营业执照| 否 |
| legalPerson | String |法人代表| 否 |
| userName | String |用户名| 否 |
| passWord | String |用户密码| 否 |
| phone | String |用户电话号码| 否 |
| eMail | String |用户电子邮箱| 否 |

`输入数据示例` 
```
{
    "name": "长虹",
    "address": "绵阳",
    "phone": "08251112222",
    "creditCode": "chang",
    "businessLicenseImg": "CHANGHONG",
    "legalPerson": "小三",
    "userName":"小三",
    "passWord":"123456",
    "phone":"13100000000"
    "eMeil":"972325986@qq.com"
}
```
`输出数据示例` 
```
{
  "code": 200,
  "msg": "成功",
  "data": {
    "id": 79,
    "name": "长虹",
    "address": "绵阳",
    "phone": "08251112222",
    "creditCode": "chang",
    "businessLicenseImg": "CHANGHONG",
    "legalPerson": "小三",
    "gmtCreate": "2018-11-13T02:57:23.000+0000",
    "gmtModified": "2018-11-13T02:57:23.000+0000",
    "state": 0
  }
}
```
`输出列表` 
```
{
  "code": 状态码,
  "msg": 信息,
  "data": [
    {
      "id":id,
      "name": 名称,
      "address": 地址,
      "phone": 企业电话号码,
      "creditCode": 统一信用代码,
      "businessLicenseImg":营业执照,
      "legalPerson": 法人代表,
      "gmtCreate": 创建时间,
      "gmtModified": 更新时间,
      "state": 0
    }
  ]
}

```
