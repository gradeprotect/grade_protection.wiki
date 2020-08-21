## 等保 API 接口文档

### API 接口说明

- 接口基准地址：`http://localhost:8080/api/v1`
- API 认证统一使用 Token 认证
- 需要授权的 API，必须在请求头中使用 Authorization 字段中提供 token 令牌
- 使用 HTTP Status Code 标识状态
- 数据返回格式统一使用 JSON

#### 支持的请求方法

- GET(SELECT)：从服务器获取资源，返回完整的资源对象(数组)
- POST(CREATE)：新建服务器资源，返回新生成的资源对象
- PUT(UPDATE)：服务器更新资源，返回完整的资源对象
- DELETE(DELETE)：从服务器删除资源，返回一个空文档

#### 通用返回状态说明

| 状态码 | 含义                  | 说明                                     |
| ------ | --------------------- | ---------------------------------------- |
| 200    | OK                    | 请求成功                                 |
| 201    | CREATED               | 创建成功                                 |
| 204    | DELETED               | 删除成功                                 |
| 400    | BAD REQUEST           | 请求的地址不存在或包含不知处的参数       |
| 401    | UNAUTHORIZED          | 未授权                                   |
| 403    | FORBIDDEN             | 被禁止访问                               |
| 404    | NOT FOUND             | 请求的资源不存在                         |
| 422    | UPPROCESSABLE ENTITY  | [POST/PUT]当创建一个对象时，发生验证错误 |
| 500    | INTERNAL SERVER ERROR | 服务器内部错误                           |

### 登录

#### 登录验证接口

- 请求路径：`/users/login`
- 请求方法：`post`
- 请求参数

| 参数名   | 参数说明 | 备注 |
| -------- | -------- | ---- |
| username | 用户名   | 非空 |
| password | 密码     | 非空 |

- 响应参数

| 参数名     | 参数说明     | 备注                                  |
| ---------- | ------------ | ------------------------------------- |
| id         | 用户 ID      |                                       |
| authority  | 用户权限     | 0代表管理员、1代表审核员、2代表导入员 |
| token      | 令牌         | 基于 jwt 的令牌                       |
| name       | 姓名         |                                       |
| email      | 电子邮箱     |                                       |
| telephone  | 手机号       |                                       |
| department | 用户所属部门 |                                       |

```json
{
    "data":{
        "id":"10072",
        "authority":2,
        "name":"许文滨",
        "token":"",
        "email":"1682618@qq.com",
        "telephone":"19087712931",
        "department":"AILPHA大数据"
    },
    "meta":{
        "msg":"登录成功",
        "status":200
    }
}
```

### 用户管理

#### 用户数据列表

- 请求路径：`/users`
- 请求方法：`get`
- 请求参数

| 参数名   | 参数说明     | 备注 |
| -------- | ------------ | ---- |
| query    | 查询参数     | 可空 |
| pagenum  | 当前页码     | 非空 |
| pagesize | 每页显示条数 | 非空 |

- 响应参数

| 参数名      | 参数说明     | 备注 |
| ----------- | ------------ | ---- |
| totalrecord | 总记录数     |      |
| pagenum     | 当前页码     |      |
| users       | 用户数据集合 |      |

```json
{
    "data":{
        "totalrecord":10000,
        "pagenum":12,
        "users":[
            {
                "id":"10032",
                "authority":2,
                "name":"许文滨",
                "email":"123123721736@qq.com",
                "telephone":"17698629782",
                "department":"AILPHA大数据"
            },
            {
                "id":"18822",
                "authority":2,
                "name":"谢振瑜",
                "email":"17862916186@qq.com",
                "telephone":"16896826811",
                "department":"AILPHA大数据"
            }
        ]
    },
    "meta":{
        "msg":"获取成功",
        "status":200
    }
}
```

#### 添加用户

- 请求路径：`users`
- 请求方法：`post`
- 请求参数

| 参数名     | 参数说明 | 备注         |
| ---------- | -------- | ------------ |
| username   | 用户姓名 | 非空         |
| password   | 密码     | 非空         |
| email      | 电子邮箱 | 可空         |
| telephone  | 手机号   | 可空         |
| authority  | 权限     | 默认为导入员 |
| department | 所属部门 | 非空         |

- 响应数据

| 参数名     | 参数说明 | 备注 |
| ---------- | -------- | ---- |
| id         | 用户 ID  |      |
| name       | 用户姓名 |      |
| authority  | 用户权限 |      |
| email      | 电子邮箱 |      |
| telephone  | 手机号   |      |
| department | 所属部门 |      |

```json
{
    "data":{
        "id":"10002",
        "name":"许文滨",
        "authority":2,
        "email":"187629691@qq.com",
        "telephone":"1677861182",
        "department":"AILPHA大数据"
    },
    "meta":{
        "msg":"添加成功",
        "status":201
    }
}
```

#### 修改用户信息

- 请求路径：`/users/{id}`
- 请求方法：`put`
- 请求参数

| 参数名        | 参数说明     | 备注                                     |
| ------------- | ------------ | ---------------------------------------- |
| alterid       | 修改者的 ID  | 只有超级管理员可以修改用户权限           |
| id            | 用户 ID      | 非空，携带在 url 中                      |
| name          | 用户姓名     | 可空                                     |
| authority     | 用户权限     | 可空                                     |
| email         | 电子邮件     | 可空                                     |
| telephone     | 手机号       | 可空                                     |
| department    | 所属部门     | 可空                                     |
| alterpassword | 修改前的密码 | 若 password 为空，则其也为空，反之不为空 |
| password      | 修改后的密码 | 可空                                     |

- 响应数据

| 参数名     | 参数说明 | 备注 |
| ---------- | -------- | ---- |
| id         | 用户 ID  |      |
| name       | 用户姓名 |      |
| authority  | 用户权限 |      |
| email      | 电子邮箱 |      |
| telephone  | 手机号   |      |
| department | 所属部门 |      |

```json
{
    "data":{
        "id":"10002",
        "name":"许文滨",
        "authority":1,
        "email":"1721937192@qq.com",
        "telephone":"1778137213",
        "department":"AILPHA大数据"
    },
    "meta":{
        "msg":"修改成功",
        "status":200
    }
}
```

#### 删除用户

- 请求路径：`/users/{id}`
- 请求方法：`delete`
- 请求参数

| 参数名   | 参数说明      | 备注                             |
| -------- | ------------- | -------------------------------- |
| deleteid | 删除者的 ID   | 只能高权限的用户删除低权限的用户 |
| id       | 被删除者的 ID |                                  |

- 响应参数

```json
{
    "data":null,
    "meta":{
        "msg":"删除用户成功",
        "status":204
    }
}
{
    "data": null,
    "meta": {
        "msg": "删除失败",
        "status": 403
    }
}
```

### 部门信息

#### 部门数据列表

- 请求路径：`/departments`
- 请求方法：`get`
- 请求参数

| 参数名   | 参数说明     | 备注 |
| -------- | ------------ | ---- |
| query    | 查询参数     | 可空 |
| pagenum  | 当前页码     | 非空 |
| pagesize | 每页显示条数 | 非空 |

- 响应参数

| 参数名      | 参数说明 | 备注 |
| ----------- | -------- | ---- |
| totalrecord | 总记录数 |      |
| pagenum     | 当前页码 |      |
| departments | 部门列表 |      |

```json
{
    "data":{
        "totalrecord":1889,
        "pagenum":2,
        "departments":[
            {
                "id":"123123",
                "name":"大数据",
                "privipal_name":"德林",
                "principal_telephone":"18763281237",
                "principal_email":"16852862@qq.com",
                "principal_title":"架构师",
                "prinvipal_office_telephone":"7967261"
            }
        ]
    },
    "meta":{
        "msg":"获取成功",
        "status":200
    }
}
```

#### 添加部门

- 请求路径：`/departments`
- 请求方式：`post`
- 请求参数：

| 参数名                     | 参数说明         | 备注 |
| -------------------------- | ---------------- | ---- |
| id                         | 部门编号         | 非空 |
| name                       | 部门名           | 非空 |
| principal_name             | 负责人姓名       | 非空 |
| principal_telephone        | 负责人手机号     | 可空 |
| principal_email            | 负责人电子邮箱   | 可空 |
| principal_title            | 负责人职称       | 可空 |
| principal_office_telephone | 负责人办公室电话 | 可空 |

- 响应参数

| 参数名                     | 参数说明         | 备注 |
| -------------------------- | ---------------- | ---- |
| id                         | 部门编号         |      |
| name                       | 部门名           |      |
| principal_name             | 负责人姓名       |      |
| principal_telephone        | 负责人手机号     |      |
| principal_email            | 负责人电子邮箱   |      |
| principal_title            | 负责人职称       |      |
| principal_office_telephone | 负责人办公室电话 |      |

```json
{
    "data":{
        "id":"10021",
        "name":"大数据",
        "principal_name":"德林",
        "principal_telephone":"1869618622",
        "principal_email":"1768267826@qq.com",
        "principal_title":"架构师",
        "principal_office_telephone":"1785628111"
    },
    "meta":{
        "msg":"添加成功",
        "status":201
    }
}
```

#### 修改部门信息

- 请求路径：`/departments/{id}`
- 请求方式：`put`
- 请求参数

| 参数名                     | 参数说明           | 备注 |
| -------------------------- | ------------------ | ---- |
| id                         | 部门编号           | 非空 |
| name                       | 部门名             | 非空 |
| principal_name             | 部门负责人         |      |
| principal_telephone        | 负责人手机号       |      |
| principal_email            | 负责人电子邮箱     |      |
| principal_title            | 负责人职称         |      |
| principal_office_telephone | 负责人办公室电话号 |      |

- 响应参数

| 参数名                     | 参数说明           | 备注 |
| -------------------------- | ------------------ | ---- |
| id                         | 部门编号           |      |
| name                       | 部门名             |      |
| principal_name             | 部门负责人         |      |
| principal_telephone        | 负责人手机号       |      |
| principal_email            | 负责人电子邮箱     |      |
| principal_title            | 负责人职称         |      |
| principal_office_telephone | 负责人办公室电话号 |      |

```json
{
    "data":{
        "id":"18872",
        "name":"大数据",
        "principal_name":"德林",
        "principal_telephone":"17561922",
        "principal_email":"1769623781@qq.com",
        "principal_title":"架构师",
        "principal_office_telephone":"1756321123"
    },
    "meta":{
        "msg":"修改成功",
        "status":200
    }
}
```

### 系统信息

#### 系统信息列表

- 请求路径：`/sysinfos`
- 请求方式：`get`
- 请求参数

| 参数名   | 参数说明     | 备注 |
| -------- | ------------ | ---- |
| query    | 查询参数     | 可空 |
| pagenum  | 当前页码     | 非空 |
| pagesize | 每页显示条数 | 非空 |

- 响应参数

| 参数名      | 参数说明     | 备注 |
| ----------- | ------------ | ---- |
| totalrecord | 总记录数     |      |
| pagenum     | 当前页码     |      |
| sysinfos    | 系统信息列表 |      |

```json
{
    "data":{
        "totalrecord":1889,
        "pagenum":2,
        "sysinfos":[
            {
                "id":"111",
                "name":"系统",
                "import_time":"2020-8-11 11-23-13",
                "importer_id":"10002",
                "reviewer_id":"10003",
                "review_state":0,
                "failure_reason":""，
                "pass_time":"2020-8-12 11-22-22",
                "grade_protect_level":3,
                "department_id":"10002",
                "annex":"/附件存放路径",
                "business_type":"业务类型",
                "business_desc":"业务描述",
                "service_area":"服务范围",
                "service_obj":"服务对象",
                "network":"网络性质",
                "sys_interconnect":"系统互联情况",
                "safety_num":33,
                "domestic_safety_num":44,
                "network_num":22,
                "domestic_network_num":111,
                "operate_sys_num":555,
                "domestic_operate_sys_num":222,
                "database_num":222,
                "domestic_database_num":111,
                "server_num":11,
                "domestic_server_num":5,
                "rank_evaluation":true,
                "risk_assessment":false,
                "disaster_recover":false,
                "emergency_response":false,
                "sys_integration":true,
                "security_advisory":true,
                "security_train":false,
                "evaluate_firm_name":"安恒信息",
                "put_into_time":"2020-5-10",
                "business_info_level":3,
                "sys_service_level":4,
                "info_sys_level":2,
                "rank_time":"2020-6-3",
                "expert_review":false,
                "competent_authority_name":"大数据",
                "sys_rate_report":false
            }
        ]
    },
    "meta":{
        "msg":"获取成功",
        "status":200
    }
}
```

#### 添加/临时保存系统

- 请求路径：`/sysinfos`
- 请求方式：`post`
- 请求参数

| 参数名                   | 参数说明             | 备注 |
| ------------------------ | -------------------- | ---- |
| name                     | 系统名               | 非空 |
| import_time              | 导入时间             | 非空 |
| importer_id              | 导入员编号           | 非空 |
| grade_protect_level      | 等保等级             | 可空 |
| department_id            | 所属部门编号         | 非空 |
| business_type            | 业务类型             | 可空 |
| business_desc            | 业务描述             | 可空 |
| service_area             | 服务范围             | 可空 |
| service_obj              | 服务对象             | 可空 |
| network                  | 网络性质             | 可空 |
| sys_interconnect         | 系统互联情况         | 可空 |
| safety_num               | 安全产品数           | 可空 |
| domestic_safety_num      | 国产安全产品数       | 可空 |
| network_num              | 网络产品数           | 可空 |
| domestic_network_num     | 国产网络产品数       | 可空 |
| operate_sys_num          | 操作系统数           | 可空 |
| domestic_operate_sys_num | 国产操作系统数       | 可空 |
| database_num             | 数据库数             | 可空 |
| domestic_database_num    | 国产数据库数         | 可空 |
| server_num               | 服务器数             | 可空 |
| domestic_server_num      | 国产服务器数         | 可空 |
| rank_evaluation          | 等级评测             | 可空 |
| risk_assessment          | 风险评估             | 可空 |
| disaster_revover         | 灾难恢复             | 可空 |
| emergency_response       | 应急响应             | 可空 |
| sys_integration          | 系统集成             | 可空 |
| security_advisory        | 安全咨询             | 可空 |
| security_train           | 安全培训             | 可空 |
| evaluate_firm_name可空   | 等级测评单位名称     | 可空 |
| put_into_time            | 投入使用时间         | 可空 |
| business_info_level      | 业务信息安全保护等级 | 可空 |
| sys_service_level        | 系统服务安全保护等级 | 可空 |
| info_sys_level           | 信息系统安全保护等级 | 可空 |
| rank_time                | 定级时间             | 可空 |
| expert_review            | 专家评审情况         | 可空 |
| competent_authority_name | 主管部门名称         | 可空 |
| sys_rate_report          | 系统定级报告         | 可空 |
| annex可空                | 附件                 | 可空 |

- 响应参数

| 参数名                   | 参数说明             | 备注 |
| ------------------------ | -------------------- | ---- |
| id                       | 系统编号             |      |
| name                     | 系统名               |      |
| import_time              | 导入时间             |      |
| importer                 | 导入员姓名           |      |
| reviewer                 | 审核员姓名           |      |
| review_state             | 审核状态             |      |
| failure_reason           | 审核未通过原因       |      |
| pass_time                | 审核通过时间         |      |
| grade_protect_level      | 等保等级             |      |
| department               | 所属部门名           |      |
| annex                    | 附件路径             |      |
| business_type            | 业务类型             |      |
| business_desc            | 业务描述             |      |
| service_area             | 服务范围             |      |
| service_obj              | 服务对象             |      |
| network                  | 网络性质             |      |
| sys_interconnect         | 系统互联情况         |      |
| safety_num               | 安全产品数           |      |
| domestic_safety_num      | 国产安全产品数       |      |
| network_num              | 网络产品数           |      |
| domestic_network_num     | 国产网络产品数       |      |
| operate_sys_num          | 操作系统数           |      |
| domestic_operate_sys_num | 国产操作系统数       |      |
| database_num             | 数据库数             |      |
| domestic_database_num    | 国产数据库数         |      |
| server_num               | 服务器数             |      |
| domestic_server_num      | 国产服务器数         |      |
| rank_evaluation          | 等级评测             |      |
| risk_assessment          | 风险评估             |      |
| disaster_recover         | 灾难恢复             |      |
| emergency_response       | 应急响应             |      |
| sys_integration          | 系统集成             |      |
| security_advisory        | 安全咨询             |      |
| security_train           | 安全培训             |      |
| evaluate_firm_name       | 等级测评单位名称     |      |
| put_into_time            | 投入使用时间         |      |
| business_info_level      | 业务信息安全保护等级 |      |
| sys_service_level        | 系统服务安全保护等级 |      |
| info_sys_level           | 信息系统安全保护等级 |      |
| rank_time                | 定级时间             |      |
| expert_review            | 专家评审情况         |      |
| competent_authority_name | 主管部门名称         |      |
| sys_rate_report          | 系统定级报告         |      |

```json
{
    "data":{
        "id":"111",
        "name":"系统",
        "import_time":"2020-8-11 11-23-13",
        "importer":"许文滨",
        "reviewer":"",
        "review_state":0,
        "failure_reason":""，
        "pass_time":"2020-8-12 11-22-22",
        "grade_protect_level":3,
        "department":"大数据",
        "annex":"/附件存放路径",
        "business_type":"业务类型",
        "business_desc":"业务描述",
        "service_area":"服务范围",
        "service_obj":"服务对象",
        "network":"网络性质",
        "sys_interconnect":"系统互联情况",
        "safety_num":33,
        "domestic_safety_num":44,
        "network_num":22,
        "domestic_network_num":111,
        "operate_sys_num":555,
        "domestic_operate_sys_num":222,
        "database_num":222,
        "domestic_database_num":111,
        "server_num":11,
        "domestic_server_num":5,
        "rank_evaluation":true,
        "risk_assessment":false,
        "disaster_recover":false,
        "emergency_response":false,
        "sys_integration":true,
        "security_advisory":true,
        "security_train":false,
        "evaluate_firm_name":"安恒信息",
        "put_into_time":"2020-5-10",
        "business_info_level":3,
        "sys_service_level":4,
        "info_sys_level":2,
        "rank_time":"2020-6-3",
        "expert_review":false,
        "competent_authority_name":"大数据",
        "sys_rate_report":false
    },
    "meta":{
        "msg":"添加/保存成功",
        "status":201
    }
}
```

#### 修改系统信息

- 请求地址：`/sysinfos/{id}`
- 请求方式：`put`
- 请求参数

与保存系统信息相同

- 响应参数

```json
{
    "data":{
        "id":"111",
        "name":"系统",
        "import_time":"2020-8-11 11-23-13",
        "importer":"许文滨",
        "reviewer":"",
        "review_state":0,
        "failure_reason":""，
        "pass_time":"2020-8-12 11-22-22",
        "grade_protect_level":3,
        "department":"大数据",
        "annex":"/附件存放路径",
        "business_type":"业务类型",
        "business_desc":"业务描述",
        "service_area":"服务范围",
        "service_obj":"服务对象",
        "network":"网络性质",
        "sys_interconnect":"系统互联情况",
        "safety_num":33,
        "domestic_safety_num":44,
        "network_num":22,
        "domestic_network_num":111,
        "operate_sys_num":555,
        "domestic_operate_sys_num":222,
        "database_num":222,
        "domestic_database_num":111,
        "server_num":11,
        "domestic_server_num":5,
        "rank_evaluation":true,
        "risk_assessment":false,
        "disaster_recover":false,
        "emergency_response":false,
        "sys_integration":true,
        "security_advisory":true,
        "security_train":false,
        "evaluate_firm_name":"安恒信息",
        "put_into_time":"2020-5-10",
        "business_info_level":3,
        "sys_service_level":4,
        "info_sys_level":2,
        "rank_time":"2020-6-3",
        "expert_review":false,
        "competent_authority_name":"大数据",
        "sys_rate_report":false
    },
    "meta":{
        "msg":"修改成功",
        "status":200
    }
}
```

#### 删除系统信息

- 请求路径：`/sysinfos/{id}`
- 请求方式：`delete`
- 请求参数

| 参数名   | 参数说明         | 备注 |
| -------- | ---------------- | ---- |
| deleteid | 删除者的id       | 非空 |
| id       | 被删除的系统的id | 非空 |

- 响应参数

```json
{
    "data":null,
    "meta":{
        "msg":"删除成功",
        "status":204
    }
}
```

#### 提交审核

- 请求路径：`/sysinfos/review/{id}`
- 请求方式：`put`
- 请求参数

| 参数名         | 参数说明       | 备注                            |
| -------------- | -------------- | ------------------------------- |
| id             | 被审核的系统id | 非空                            |
| reviewer_id    | 审核员id       | 非空                            |
| revier_state   | 审核后的状态   | 非空，且只能为2(通过),3(未通过) |
| failure_reason | 审核失败原因   | 与pass_time有一个不为空         |
| pass_time      | 审核通过时间   |                                 |

- 响应参数

| 参数名                   | 参数说明             | 备注 |
| ------------------------ | -------------------- | ---- |
| id                       | 系统编号             |      |
| name                     | 系统名               |      |
| import_time              | 导入时间             |      |
| importer                 | 导入员姓名           |      |
| reviewer                 | 审核员姓名           |      |
| review_state             | 审核状态             |      |
| failure_reason           | 审核未通过原因       |      |
| pass_time                | 审核通过时间         |      |
| grade_protect_level      | 等保等级             |      |
| department               | 所属部门名           |      |
| annex                    | 附件路径             |      |
| business_type            | 业务类型             |      |
| business_desc            | 业务描述             |      |
| service_area             | 服务范围             |      |
| service_obj              | 服务对象             |      |
| network                  | 网络性质             |      |
| sys_interconnect         | 系统互联情况         |      |
| safety_num               | 安全产品数           |      |
| domestic_safety_num      | 国产安全产品数       |      |
| network_num              | 网络产品数           |      |
| domestic_network_num     | 国产网络产品数       |      |
| operate_sys_num          | 操作系统数           |      |
| domestic_operate_sys_num | 国产操作系统数       |      |
| database_num             | 数据库数             |      |
| domestic_database_num    | 国产数据库数         |      |
| server_num               | 服务器数             |      |
| domestic_server_num      | 国产服务器数         |      |
| rank_evaluation          | 等级评测             |      |
| risk_assessment          | 风险评估             |      |
| disaster_recover         | 灾难恢复             |      |
| emergency_response       | 应急响应             |      |
| sys_integration          | 系统集成             |      |
| security_advisory        | 安全咨询             |      |
| security_train           | 安全培训             |      |
| evaluate_firm_name       | 等级测评单位名称     |      |
| put_into_time            | 投入使用时间         |      |
| business_info_level      | 业务信息安全保护等级 |      |
| sys_service_level        | 系统服务安全保护等级 |      |
| info_sys_level           | 信息系统安全保护等级 |      |
| rank_time                | 定级时间             |      |
| expert_review            | 专家评审情况         |      |
| competent_authority_name | 主管部门名称         |      |
| sys_rate_report          | 系统定级报告         |      |

```json
{
    "data":{
        "id":"111",
        "name":"系统",
        "import_time":"2020-8-11 11-23-13",
        "importer":"许文滨",
        "reviewer":"谢振瑜",
        "review_state":2,
        "failure_reason":""，
        "pass_time":"2020-8-12 11-22-22",
        "grade_protect_level":3,
        "department":"大数据",
        "annex":"/附件存放路径",
        "business_type":"业务类型",
        "business_desc":"业务描述",
        "service_area":"服务范围",
        "service_obj":"服务对象",
        "network":"网络性质",
        "sys_interconnect":"系统互联情况",
        "safety_num":33,
        "domestic_safety_num":44,
        "network_num":22,
        "domestic_network_num":111,
        "operate_sys_num":555,
        "domestic_operate_sys_num":222,
        "database_num":222,
        "domestic_database_num":111,
        "server_num":11,
        "domestic_server_num":5,
        "rank_evaluation":true,
        "risk_assessment":false,
        "disaster_recover":false,
        "emergency_response":false,
        "sys_integration":true,
        "security_advisory":true,
        "security_train":false,
        "evaluate_firm_name":"安恒信息",
        "put_into_time":"2020-5-10",
        "business_info_level":3,
        "sys_service_level":4,
        "info_sys_level":2,
        "rank_time":"2020-6-3",
        "expert_review":false,
        "competent_authority_name":"大数据",
        "sys_rate_report":false
    },
    "meta":{
        "msg":"修改成功",
        "status":200
    }
}
```

