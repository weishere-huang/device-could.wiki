---
## 1、员工登录
请求地址 :http://localhost:8080/user/appLogin

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| phoneOrName| String |用户名或密码| 否 |
| passWord| String |用户密码| 否 |

`输入数据示例`
```
{
"passWord":"123456",
"phoneOrName":"13100000000",
}
```
`输出数据示例` 
```
{
  "code": 200,
  "msg": "成功",
  "data": {
    "employeeName": "杨二娃 ",
    "organizeName": "工程部",
    "roleId": 624331,
    "organizeCode": "1003002001",
    "roleCode": "JS1545629096564",
    "permissionUrl": [
        {
        "module": "employee_lookup",
        "permissionItem": [
          "employee_add",
          "employee_modification",
          "employee_delete",
          "employee_enable",
          "employee_disabled"
        ]
      },
      {
        "module": "employee_add_lookup",
        "permissionItem": [
          "employee_add_save"
        ]
      },
      {
        "module": "employee_modification_lookup",
        "permissionItem": [
          "employee_modification_save"
        ]
      }
    ],
    "name": "杨二娃 ",
    "roleName": "CTO",
    "employeeId": 623620,
    "position": "经理",
    "tokenStr": "5zKFdNodaeaT899ygAmVg4QXHSlT1shs",
    "userId": 623619
  }
}

```

---
## 2、忘记密码
请求地址 :http://localhost:8080/user/forgetPassword

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| userPhone| String |用户电话号码| 否 |
| password| String |用户密码| 否 |
| verifyCode| Integer|验证码| 否 |


`输入数据示例`
```
{
"password":"123456",
"userPhone":"13100000000",
"verifyCode":1014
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
## 3、修改手机号
请求地址 :http://localhost:8080/user/updatePhone

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| oldPhone| String |用户旧电话号码| 否 |
| newPhone| String |用户新电话号码| 否 |
| verifyCode| Integer|验证码| 否 |


`输入数据示例`
```
{
"oldPhone":"18800000000",
"newPhone":"18180484843",
"verifyCode":1014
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
## 3、修改密码
请求地址 :http://localhost:8080/user/updatePwd

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| oldPwd| String |用户旧密码| 否 |
| newPwd| String |用户新密码| 否 |

`输入数据示例`
```
{
"oldPhone":"123456（加密后的字符）",
"newPhone":"1234567（加密后的字符）"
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