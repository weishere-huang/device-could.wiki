
---
## 1、工单列表
请求地址 :http://localhost:8080/maintenanceWork/appWorkList

请求类型：get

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


---
## 2、工单签到||完成
请求地址 :http://localhost:8080/maintenanceWork/appWorkRegister

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| workId|long|工单id| 否|
| createTime| date-time|签到时间| 否|
| endTime| date-time|结束时间（执行签到时可空）| 是|
| address| string|地址| 否|
| state| integer|签到状态（0：签到 1：完成）| 否|


`输入数据示例`
```
{
"workId":628336,
"createTime":2019/1/24
"endTime":2019/1/24
"address":四川省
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



---
## 3、获取工单签到信息
请求地址 :http://localhost:8080/maintenanceWork/appWorkRegisterInfo

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| workId|long|工单id| 否|



`输入数据示例`
```
{
"workId":626559
}
```
`输出数据示例` 
```
{
  "code": 200,
  "msg": "成功",
  "data": {
    "id": 649578,
    "workId": 626559,
    "gmtCreate": "2019-01-23 16:00:00",
    "gmtFinish": "2019-01-23 16:00:00",
    "builderId": 623620,
    "builder": "杨二娃 ",
    "address": "四川长虹科技大厦",
    "state": 1
  }
}
```


---
## 4、工单完成提交
请求地址 :http://localhost:8080/maintenanceWork/appWorkFinish

请求类型：post

`入参列表` 

|入参| 数据类型| 描述 | 可空| 
|--|--|--|--|
| workId|long|工单id| 否|
| sustainedTime|Integer|持续时间| 否|
| desc|String|简介| 否|
| workSheetMaterialDTOS|String|物料集合字符串| 否|


`输入数据示例`
```
{
"workId":626559
"sustainedTime":1
"desc":已处理
"workSheetMaterialDTOS":[
{
 "materielNo":"qw111000"
 "materielName":"螺丝"
 "materielModel":"qw111000"
 "planCount":"5"
 "actualCount":"5"
 "unit":"个"
 "price":"100"
 "supplier":"长虹制造"
 },{
 "materielNo":"qw111000"
 "materielName":"螺丝"
 "materielModel":"qw111000"
 "planCount":"5"
 "actualCount":"5"
 "unit":"个"
 "price":"100"
 "supplier":"长虹制造"
 }
 ]
}
```
`输出数据示例` 
```
{
  "code": 400,
  "msg": "对不起，当前工单还有人员未完成",
  "data": null
}

{
  "code": 200,
  "msg": "工单完成",
  "data": null
}
```
---
## 5、工单详情
请求地址 :http://localhost:8080/maintenanceWork/appFindOneWork

请求类型：get

`入参列表`

|入参| 数据类型| 描述 | 可空|
|--|--|--|--|
| workId | Long |工单id| 否 |

`输入数据示例`

```
{
  
  "workId":"1593"
}

```
`输出数据示例` 

```
{
  "code": 200,
  "msg": "成功",
  "data": {
    "maintenancePlan": {
      "id": 1089,
      "organizeCode": "1000",
      "organizeName": "工程技术中心",
      "planName": "安全检修",
      "planCode": "21000",
      "maintenanceClassify": 1,
      "maintenanceLevel": 2,
      "maintenanceType": 1,
      "planType": 0,
      "startTime": "2018-11-12",
      "endTime": "2018-11-12",
      "executeTime": "2018-11-13 08:35:23",
      "frequency": -1,
      "frequencyType": 0,
      "maintenanceCc": "1231",
      "reminding": "暂无",
      "remindNum": 0,
      "isReceipt": 0,
      "createTime": "2018-11-30 08:34:55",
      "editorTime": "2018-12-04 08:32:06",
      "creatorId": 2,
      "creator": "gcjszx",
      "state": 3
    },
    "devices": [
      {
         {
        "overhauls": "xuyitain,李四",
        "locationNo": "333",
        "deviceModel": "ZA100-315315",
        "maintains": "1234567,杨光",
        "location": "金牛市民中心",
        "repairs": "xaioyuan,xuyitain,王五",
        "deviceName": "液压机",
        "charges": "赵六",
        "id": 311,
        "operations": "杨光",
        "deviceNo": "CH000001"
      },
      {
        "deviceName": "笔记本",
        "charges": null,
        "repairs": "xaioyuan",
        "overhauls": "xuyitain",
        "locationNo": "333",
        "deviceModel": "ZA100-315315",
        "id": 364,
        "deviceNo": "CH0000003",
        "location": "金牛市民中心",
        "maintains": "1234567",
        "operations": "杨光"
      }
    ],
    "work": {
      "id": 1593,
      "workNo": "GD20181203002",
      "organizeCode": "1000",
      "workCauseAnalysis": null,
      "workDesc": "1231",
      "workType": 0,
      "maintenanceId": 1089,
      "maintenanceType": 0,
      "gmtCreate": "2018-12-03 11:05:11",
      "gmtModified": "2018-12-03 11:05:11",
      "state": 1,
      "executeTime": "2018-12-05 09:16:41"
    },
    "workReceiptInfo": [
      {
        "id": 1891,
        "workId": 1593,
        "builderId": null,
        "builder": "张三",
        "dealState": 1,
        "dealTime": "2018-12-04 08:29:31",
        "dealContent": "已处理",
        "gmtCreate": "2018-12-04 08:29:31",
        "gmtModified": "2018-12-04 08:29:31",
        "state": 0
      },
      {
        "id": 1892,
        "workId": 1593,
        "builderId": null,
        "builder": "李四",
        "dealState": 0,
        "dealTime": "2018-12-04 08:29:54",
        "dealContent": "未处理",
        "gmtCreate": "2018-12-04 08:29:54",
        "gmtModified": "2018-12-04 08:29:54",
        "state": 0
      },
      {
        "id": 1894,
        "workId": 1593,
        "builderId": null,
        "builder": "王五",
        "dealState": 0,
        "dealTime": "2018-12-04 08:35:10",
        "dealContent": "未处理",
        "gmtCreate": "2018-12-04 08:35:10",
        "gmtModified": "2018-12-04 08:35:10",
        "state": 0
      },
      {
        "id": 1895,
        "workId": 1593,
        "builderId": null,
        "builder": "赵六",
        "dealState": 1,
        "dealTime": "2018-12-04 08:35:24",
        "dealContent": "已处理",
        "gmtCreate": "2018-12-04 08:35:24",
        "gmtModified": "2018-12-04 08:35:24",
        "state": 0
      },
      {
        "id": 2765,
        "workId": 1593,
        "builderId": 655,
        "builder": "杨光",
        "dealState": 0,
        "dealTime": "2018-12-06 08:32:51",
        "dealContent": "不知道怎么说",
        "gmtCreate": "2018-12-06 08:32:51",
        "gmtModified": "2018-12-06 08:32:51",
        "state": 0
      }
    ],
    "sysLog": [
      {
        "id": 2957,
        "operateDesc": "gcjszx审核意见：同意。，系统派发工单给:1234567,xuyitain,xaioyuan,杨光",
        "operatorId": 2,
        "operatorName": "gcjszx",
        "operateType": 1,
        "dataType": 3,
        "dataId": 1593,
        "gmtCreate": "2018-12-06 10:58:28",
        "gmtModified": "2018-12-06 10:58:28",
        "state": 0
      }
    ],
    "workSheetMaterial": [
      {
        "partClassifyName": "产业类机电设备",
        "partCategory": 1,
        "actualCount": null,
        "planCount": 10,
        "workId": 624269,
        "manufactor": null,
        "outStockId": 1,
        "id": 624546,
        "gmtCreate": "2018-12-24T09:27:06.000+0000",
        "partName": "矿山机械",
        "partClassify": "100000001",
        "partUnit": "台",
        "price": null,
        "partNo": "ks-0945",
        "batchNum": "1",
        "partModel": "op-324r43",
        "state": 0,
        "gmtModified": "2018-12-24T09:27:06.000+0000"
      }
    ],
    "workState": {
      "state": 13,
      "id": 624269
      },
  }
}
```
`输出数据列表` 

```
{
  "code": 200,
  "msg": "成功",
  "data": {
运维信息：
    "maintenancePlan": {
      "id": 维保计划id
      "organizeCode": 所属组织机构代码
      "organizeName": 组织机构名称
      "planName": 维保计划名称
      "planCode": 维保计划代码
      "maintenanceClassify": 维保类别
      "maintenanceLevel": 维保等级
      "maintenanceType": 维保类型
      "planType": 计划类型
      "startTime": 开始时间
      "endTime": 结束时间
      "executeTime": 执行时间
      "frequency": 执行频次
      "frequencyType": 频次类型
      "maintenanceCc": 维保计划信息
      "reminding":提醒方式
      "remindNum": 提醒次数
      "isReceipt":是否回执
      "createTime": 创建时间
      "editorTime": 更新时间
      "creatorId": 创建人id
      "creator": 创建人名称
      "state": 状态
    },
设备信息：
    "devices": [
      {
        "locationNo": 设备位号
        "repairs": 维修人员名称
        "operations": 操作人员名称
        "deviceModel": 设备型号
        "overhauls": 检修人员名称
        "location": 设备位置
        "deviceName": 设备名称
        "charges": 设备负责人名称
        "id": 设备id
        "maintains": 保养人员名称
        "deviceNo": 设备编号
      }]
工单信息：
    "work": {
      "id": 1593,
      "workNo": 工单编号
      "organizeCode": 组织机构代码
      "workCauseAnalysis": 工单原因分析
      "workDesc": 工单描述
      "workType": 工单类型
      "maintenanceId": 运维id
      "maintenanceType": 工单来源类型（0：人工，1：设备）
      "gmtCreate": 创建时间
      "gmtModified": 更新时间
      "state": 状态
      "executeTime": 执行时间
    },
回执信息：
    "workReceiptInfo": [
      {
        "id": 1891,
        "workId": 工单id
        "builderId": 人员id
        "builder": 人员名称
        "dealState": 处理状态
        "dealTime": 处理时间
        "dealContent": 处理内容
        "gmtCreate": 创建时间
        "gmtModified": 更新时间
        "state": 状态
      }
      
    ],
工单日志：
    "sysLog": [
      {
        "id": 2957,
        "operateDesc":操作描述
        "operatorId": 操作人id
        "operatorName": 操作人名称
        "operateType": 操作类型
        "dataType": 数据类型
        "dataId": 数据id
        "gmtCreate": 创建时间
        "gmtModified": 更新时间
        "state": 状态
      }
    ],
物料信息：
    "workSheetMaterial": [
      {
        "id": 2054,
        "workId": 工单id
        "outStockId":出库单编号
        "materielNo": "物料编码
        "materielName": "物料名称
        "materielModel": 型号规格
        "planCount": 计划数量
        "actualCount": 实际数量
        "unit": 计量单位
        "price": 参考交个
        "supplier": 厂家
        "gmtCreate": 创建时间
        "gmtModified": 更新时间
        "state": 0
        "partCategory":备件级别
        "partClassify":备件类别代码
        "partClassifyName":备件类别名称
        "batchNum":批次编号
      }
    ],
 工单状态：
     {
      "state"：状态(16：签到，17：待回执)
      "id"：工单ID
     }
  }
}
```