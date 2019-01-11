## 1、创建维保计划工单（维修、保养）
请求地址 :http://localhost:8080/mplan/addWork

请求类型：post

`入参列表`

|入参| 数据类型| 描述 | 可空|
|--|--|--|--|
|token| String|用户token（请求头）| 否 |
|planName| String | 计划名称| 否 |
|maintenanceClassify | int| 维保分类| 否 |
|maintenanceLevel| int| 维保级别| 否 |
|maintenanceType | int| 维保类型| 否 |
|planType|String|计划类型|否|
|startTime|date|开始时间|否|
|endTime|date|结束时间|否|
|executeTime|date|执行时间|否|
|frequancy|int|频次|否|
|frequancyType|int|频次类型|否|
|maintnanceCc|String|检修内容|是|
|deviceIds|String|设备id字符串，逗号隔开|是|

`输入数据示例`
```
{
"token":"321"
"planName":"十一月二十二日测试计划（单次维保）"
"maintenanceClassify ":"1"
"maintenanceLevel":"1"
"maintenanceType":"0"
"planType":"0"
"startTime":"2018/11/22"
"endTime":"2018/11/22"
"executeTime":"2018/11/22"
"frequency":"0"
"frequencyType":"0"
"maintenanceCc":"十一月二十二日测试计划（单次维保）"
"deviceIds":"357,358,359,360"
}

```

`输出数据示例`
```
{
  "code": 200,
  "msg": "成功",
  "data": {
   "code": 200,
  "msg": "成功",
  "data": {
     "id": 2905,
    "workNo": "GD20181206002",
    "organizeCode": "1035",
    "workCauseAnalysis": null,
    "workDesc": "简单测试",
    "workType": 0,
    "maintenanceId": 2580,
    "maintenanceType": 0,
    "gmtCreate": "2018-12-06 10:47:31",
    "gmtModified": "2018-12-06 10:47:31",
    "state": 0,
    "executeTime": "2018-12-11 05:20:54"
  }
}

```
`输出数据描述`
```
{
   
     "id": 工单id,
    "workNo": 工单编号
    "organizeCode": 组织机构代码
    "workCauseAnalysis": 工单原因分析
    "workDesc": 工单描述
    "workType": 工单类型（0检修，1保养，2故障）
    "maintenanceId": 运维id
    "maintenanceType":运维来源类型（故障来源）
    "gmtCreate":创建时间
    "gmtModified":更新时间
    "state": 状态
    "executeTime": 执行时间
}

```
---

