---
## 1、忘记密码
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
        "module": "system_contacts_lookup",
        "permissionItem": [
          "system_contacts_save"
        ]
      },
      {
        "module": "organize_lookup",
        "permissionItem": [
          "organize_add",
          "organize_edit",
          "organize_delete"
        ]
      },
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
      },
      {
        "module": "device_lookup",
        "permissionItem": [
          "device_add",
          "device_redact",
          "device_delete"
        ]
      },
      {
        "module": "device_add_lookup",
        "permissionItem": [
          "device_add_save"
        ]
      },
      {
        "module": "device_redact_lookup",
        "permissionItem": [
          "device_redact_save"
        ]
      },
      {
        "module": "device_cate_lookup",
        "permissionItem": [
          "device_cate_add",
          "device_cate_edit",
          "device_cate_delete"
        ]
      },
      {
        "module": "device_state_lookup",
        "permissionItem": [
          "device_state_log"
        ]
      },
      {
        "module": "device_OEE_lookup",
        "permissionItem": [
          "device_OEE_add",
          "device_OEE_termination",
          "device_OEE_delete",
          "device_OEE_edit"
        ]
      },
      {
        "module": "device_OEE_add_lookup",
        "permissionItem": [
          "device_OEE_add_save"
        ]
      },
      {
        "module": "device_OEE_termination_lookup",
        "permissionItem": [
          "device_OEE_termination_save"
        ]
      },
      {
        "module": "device_OEE_edit_lookup",
        "permissionItem": [
          "device_OEE_edit_save"
        ]
      },
      {
        "module": "operation_fault_lookup",
        "permissionItem": [
          "operation_fault_audit",
          "operation_fault_dispel",
          "operation_fault_delete"
        ]
      },
      {
        "module": "operation_fault_detail_lookup",
        "permissionItem": [
          "operation_fault_detail_audit"
        ]
      },
      {
        "module": "operation_overhaul_lookup",
        "permissionItem": [
          "operation_overhaul_add",
          "operation_overhaul_detail",
          "operation_overhaul_delete",
          "operation_overhaul_stop",
          "operation_overhaul_audit"
        ]
      },
      {
        "module": "operation_overhaul_add_lookup",
        "permissionItem": [
          "operation_overhaul_add_save"
        ]
      },
      {
        "module": "operation_overhaul_detail_lookup",
        "permissionItem": [
          "operation_overhaul_detail_save",
          "operation_overhaul_detail_audit"
        ]
      },
      {
        "module": "operation_maintain_lookup",
        "permissionItem": [
          "operation_maintain_add",
          "operation_maintain_detail",
          "operation_maintain_delete",
          "operation_maintain_stop",
          "operation_maintain_audit"
        ]
      },
      {
        "module": "operation_maintain_add_lookup",
        "permissionItem": [
          "operation_maintain_add_save"
        ]
      },
      {
        "module": "operation_maintain_detail_lookup",
        "permissionItem": [
          "operation_maintain_detail_audit",
          "operation_maintain_detail_save"
        ]
      },
      {
        "module": "operation_fault_report_lookup",
        "permissionItem": [
          "operation_fault_report_save"
        ]
      },
      {
        "module": "part_info_lookup",
        "permissionItem": [
          "part_info_add",
          "part_info_detail",
          "part_info_delete"
        ]
      },
      {
        "module": "part_info_add_lookup",
        "permissionItem": [
          "part_info_add_save"
        ]
      },
      {
        "module": "part_info_detail_lookup",
        "permissionItem": [
          "part_info_detail_save"
        ]
      },
      {
        "module": "part_cate_lookup",
        "permissionItem": [
          "part_cate_add",
          "part_cate_edit",
          "part_cate_delete"
        ]
      },
      {
        "module": "part_warehouse_lookup",
        "permissionItem": [
          "part_warehouse_add"
        ]
      },
      {
        "module": "part_warehouseInfo_lookup",
        "permissionItem": []
      },
      {
        "module": "part_outgoing_lookup",
        "permissionItem": [
          "part_outgoing_save"
        ]
      },
      {
        "module": "part_outgoingInfo_lookup",
        "permissionItem": []
      },
      {
        "module": "work_list_lookup",
        "permissionItem": [
          "work_list_detail"
        ]
      },
      {
        "module": "work_list_detail_lookup",
        "permissionItem": [
          "work_list_detail_save",
          "work_list_detail_audit"
        ]
      },
      {
        "module": "work_create_lookup",
        "permissionItem": [
          "work_create_save"
        ]
      },
      {
        "module": "message_lookup",
        "permissionItem": [
          "message_delete"
        ]
      },
      {
        "module": "role_lookup",
        "permissionItem": [
          "role_add",
          "role_edit",
          "role_delete"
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