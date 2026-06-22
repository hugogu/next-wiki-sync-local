---
title: "REST API 设计规范"
path: "tech/guidance/api"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:09.218Z"
---
# REST API 设计规范

> 设计良好的 API 需要的考量点。本文从设计原则、URL 规范、HTTP 语义、状态码、版本控制、安全认证、请求响应格式、错误处理、Spring 框架实践等多个维度，系统阐述 REST API 的设计规范与最佳实践。

---

## 一、设计原则

### 1.1 设计一致

API 设计的一致性是全公司范围内接口可用性的基石。一致性不仅体现在命名和格式上，更体现在设计理念和行为约定上。

#### 1.1.1 实体的划分原则及粒度一致

资源（实体）的划分是 REST API 设计的核心。以下设计考量点并没有绝对的优劣之分，但必须在组织内部事先统一约定：

| 考量点 | 选项 A | 选项 B | 说明 |
|--------|--------|--------|------|
| 资源层级 | 最多一层扁平结构 | 允许多层嵌套 | 扁平结构更简单，嵌套结构更直观 |
| 资源粒度 | 粗粒度（聚合根） | 细粒度（独立实体） | 粗粒度减少请求次数，细粒度更灵活 |
| 权限粒度 | 与资源粒度一致 | 独立权限模型 | 一致时更简单，独立时更灵活 |

**关键决策点：**
- **资源层级限制**：是否最多一层或允许 N 层嵌套？例如 `/users/123/orders/456/items` vs `/items?userId=123&orderId=456`
- **资源粒度定义**：什么样的数据可以独立成自己的资源？例如，订单中的收货地址是订单的属性还是独立的地址资源？
- **权限控制粒度**：权限控制的粒度是否与资源的粒度保持一致？例如，能否只授权访问某个订单的部分字段？

#### 1.1.2 同类接口间风格与理念保持一致

在同一个组织或产品线内，所有 API 应遵循统一的设计风格：

- **数据结构是否平坦化**：选择扁平化结构还是嵌套结构，并在全公司保持一致
- **数据结构是否支持资源导航**：响应中是否包含关联资源的链接（HATEOAS）
- **业务动作的表达机制**：使用 HTTP Method（PUT/POST/PATCH）还是 URL 上的动词（`/cancel`、`/approve`）
- **API 行为是否包括自动化决策**：还是所求即所得（WYSIWYG）
- **数据复制 vs ID 关联**：什么情况下复制数据，什么情况下仅使用 ID 关联

### 1.2 行为确定性

在确定的输入及上下文中，保证执行结果的可预测性。

> **特殊情形示例**：账户关闭。从法律上讲，关户前确定的交易，依然有履约责任。因此即使账户已关闭，历史交易查询接口仍应返回有效数据。

**确定性原则：**
- 相同的请求参数在相同的上下文中必须产生相同的结果
- 接口的副作用必须明确文档化
- 边界条件（空值、极值、并发）的行为必须可预测

### 1.3 宽进严出

#### 1.3.1 宽进

- 对输入数据保持宽容，接受合理的变体格式
- 支持常见的日期格式、编码方式、空白字符处理
- 在可能的情况下自动修正轻微的错误（如大小写不敏感的枚举值）

#### 1.3.2 严出

- **返回给用户的数据，应当具有明确的用途**。没有明确用途的数据不要出现在响应体当中。每一个字段都应有清晰的业务含义和消费方。
- **同类同语义数据的格式化方式，在全公司范围内保持一致**。如避免同时存在 `2023-03-23T00:00:00.000Z` 和 `2023-03-23T00:00:00.000+0000` 两种格式不同但含义相同的序列化方式。
- **对外接口的所有字段的命名风格，在全公司保持一致**。统一使用 camelCase 或 snake_case，不要混用。

---

## 二、URL 规范

### 2.1 基本格式

- **全部小写**：`/api/users` ✅，`/api/Users` ❌
- **使用连字符 `-` 而非下划线 `_`**：`/api/user-profiles` ✅，`/api/user_profiles` ❌
- **使用名词而非动词**：`/api/orders` ✅，`/api/getOrders` ❌
- **使用复数形式**：`/api/users` ✅，`/api/user` ❌

> [^1]: https://magenticians.com/dash-or-underscore-preferred-in-urls

### 2.2 URL 结构示例

```
https://api.example.com/v1/users/{userId}/orders/{orderId}
\___/   \_____________/\_/\____/\______/\_____/\______/
  |           |          |   |      |      |      |
协议       域名        版本 资源   资源ID  子资源  子资源ID
```

### 2.3 资源层级设计

**扁平结构（推荐）：**
```
GET /orders?userId=123&status=pending
GET /order-items?orderId=456
```

**嵌套结构（谨慎使用）：**
```
GET /users/123/orders/456/items
```

**嵌套层数建议不超过 2 层**，过深的嵌套会导致 URL 冗长、缓存效率降低、权限控制复杂。

---

## 三、HTTP 语义与 Method 使用

### 3.1 HTTP Method 语义

| Method | 语义 | 幂等性 | 安全性 | 典型用途 |
|--------|------|--------|--------|----------|
| GET | 获取资源 | ✅ 幂等 | ✅ 安全 | 查询数据 |
| POST | 创建资源 | ❌ 非幂等 | ❌ 不安全 | 创建新资源 |
| PUT | 全量更新 | ✅ 幂等 | ❌ 不安全 | 替换整个资源 |
| PATCH | 部分更新 | ❌ 非幂等 | ❌ 不安全 | 修改部分字段 |
| DELETE | 删除资源 | ✅ 幂等 | ❌ 不安全 | 删除资源 |
| HEAD | 获取元数据 | ✅ 幂等 | ✅ 安全 | 检查资源是否存在 |
| OPTIONS | 获取支持的方法 | ✅ 幂等 | ✅ 安全 | CORS 预检请求 |

### 3.2 业务动作的表达

对于不适合用标准 HTTP Method 表达的业务动作，有两种主流方案：

**方案一：URL 动词（推荐用于简单动作）**
```
POST /orders/{id}/cancel
POST /orders/{id}/approve
POST /orders/{id}/refund
```

**方案二：状态机驱动（推荐用于复杂业务）**
```
PATCH /orders/{id}
Body: { "status": "CANCELLED", "reason": "用户取消" }
```

**选择建议：**
- 简单动作（取消、审批）→ URL 动词
- 复杂状态流转 → PATCH 更新状态字段
- 始终记录操作日志和变更原因

---

## 四、状态码规范

### 4.1 常用状态码

| 状态码 | 含义 | 使用场景 |
|--------|------|----------|
| 200 OK | 请求成功 | GET、PUT、PATCH 成功 |
| 201 Created | 创建成功 | POST 创建资源成功 |
| 204 No Content | 成功但无返回体 | DELETE 成功、PUT 更新成功 |
| 400 Bad Request | 请求参数错误 | 参数校验失败、JSON 格式错误 |
| 401 Unauthorized | 未认证 | 缺少认证信息或认证失败 |
| 403 Forbidden | 无权限 | 认证通过但无权访问 |
| 404 Not Found | 资源不存在 | URL 错误或资源已删除 |
| 409 Conflict | 资源冲突 | 重复创建、并发修改冲突 |
| 422 Unprocessable Entity | 语义错误 | 业务规则校验失败 |
| 429 Too Many Requests | 限流 | 请求频率超过限制 |
| 500 Internal Server Error | 服务器错误 | 未预期的异常 |
| 502 Bad Gateway | 网关错误 | 下游服务不可用 |
| 503 Service Unavailable | 服务不可用 | 系统维护或过载 |

### 4.2 状态码使用原则

- **不要使用 200 包装错误**：错误响应应返回对应的状态码，不要在 200 的 body 中返回错误信息
- **401 vs 403 区分清楚**：401 是"未登录"，403 是"已登录但无权访问"
- **400 vs 422 区分清楚**：400 是格式错误，422 是语义错误（如余额不足）

---

## 五、版本控制

### 5.1 版本策略

**URL 路径版本（推荐）：**
```
/api/v1/users
/api/v2/users
```

**请求头版本：**
```
Accept: application/vnd.example.v1+json
```

**查询参数版本（不推荐）：**
```
/api/users?version=2
```

### 5.2 版本演进原则

- **向后兼容的变更**：不需要升级版本号（新增可选字段、新增接口）
- **破坏性变更**：必须升级版本号（删除字段、修改字段类型、改变行为）
- **维护周期**：同时维护的版本数不超过 2 个，旧版本需有明确的弃用计划

---

## 六、请求与响应格式

### 6.1 请求格式

**Content-Type：**
- `application/json`：标准 JSON 请求
- `application/x-www-form-urlencoded`：表单提交（仅用于简单场景）
- `multipart/form-data`：文件上传

**请求体规范：**
```json
{
  "fieldName": "value",
  "nestedObject": {
    "subField": "subValue"
  },
  "arrayField": ["item1", "item2"]
}
```

### 6.2 响应格式

**标准成功响应：**
```json
{
  "id": "12345",
  "name": "张三",
  "email": "zhangsan@example.com",
  "createdAt": "2023-03-23T08:00:00.000Z",
  "updatedAt": "2023-03-23T08:00:00.000Z"
}
```

**列表响应（带分页）：**
```json
{
  "data": [
    {"id": "1", "name": "Item 1"},
    {"id": "2", "name": "Item 2"}
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 100,
    "totalPages": 5
  }
}
```

**错误响应：**
```json
{
  "error": {
    "code": "INVALID_PARAMETER",
    "message": "请求参数格式错误",
    "details": [
      {
        "field": "email",
        "issue": "格式不正确",
        "suggestion": "请使用有效的邮箱地址"
      }
    ],
    "requestId": "req-202303230001",
    "timestamp": "2023-03-23T08:00:00.000Z"
  }
}
```

### 6.3 日期时间格式

**统一使用 ISO 8601 格式：**
```
2023-03-23T08:00:00.000Z      # UTC 时间（推荐）
2023-03-23T08:00:00.000+08:00 # 带时区偏移
```

**严禁混用以下格式：**
```
2023-03-23 08:00:00           # 无 T 分隔符
2023/03/23 08:00:00           # 斜杠分隔
1679558400000                 # Unix 时间戳（毫秒）
```

### 6.4 字段命名规范

| 风格 | 示例 | 适用场景 |
|------|------|----------|
| camelCase | `userName`, `createdAt` | JavaScript/TypeScript 项目 |
| snake_case | `user_name`, `created_at` | Python/Ruby 项目 |
| PascalCase | `UserName` | 仅用于枚举值或类型名 |

**原则：全公司统一一种风格，不要混用。**

---

## 七、错误处理规范

### 7.1 错误响应结构

每个错误响应必须包含：
- `code`：机器可读的错误码（用于程序处理）
- `message`：人类可读的错误描述（用于展示）
- `requestId`：请求唯一标识（用于排查）
- `timestamp`：错误发生时间

可选字段：
- `details`：详细错误信息（字段级校验错误）
- `suggestion`：修复建议
- `documentation`：相关文档链接

### 7.2 错误码设计

**分层错误码结构：**
```
[模块][层级][序号]

示例：
AUTH001  - 认证模块，参数错误
AUTH002  - 认证模块，Token 过期
ORDER101 - 订单模块，库存不足
ORDER102 - 订单模块，价格变动
```

### 7.3 常见错误场景

| 场景 | HTTP 状态码 | 错误码 | 处理建议 |
|------|-------------|--------|----------|
| 参数缺失 | 400 | `INVALID_PARAMETER` | 返回缺失字段列表 |
| 参数格式错误 | 400 | `INVALID_FORMAT` | 返回正确格式示例 |
| 认证失败 | 401 | `AUTHENTICATION_FAILED` | 引导重新登录 |
| 权限不足 | 403 | `ACCESS_DENIED` | 说明所需权限 |
| 资源不存在 | 404 | `RESOURCE_NOT_FOUND` | 提供相似资源建议 |
| 资源冲突 | 409 | `RESOURCE_CONFLICT` | 返回冲突详情 |
| 业务规则违反 | 422 | `BUSINESS_RULE_VIOLATION` | 说明违反的规则 |
| 限流 | 429 | `RATE_LIMIT_EXCEEDED` | 返回重试时间 |
| 服务内部错误 | 500 | `INTERNAL_ERROR` | 记录日志，返回 requestId |

---

## 八、安全与认证

### 8.1 认证方式

| 方式 | 适用场景 | 说明 |
|------|----------|------|
| API Key | 内部服务、低风险接口 | 简单但安全性较低 |
| OAuth 2.0 | 第三方接入、用户授权 | 行业标准，支持多种授权模式 |
| JWT | 微服务间调用、无状态认证 | 自包含，但无法主动失效 |
| mTLS | 高安全性要求 | 双向证书认证 |

### 8.2 安全最佳实践

- **强制 HTTPS**：所有 API 必须启用 TLS，禁止明文 HTTP
- **敏感信息**：密码、Token、密钥禁止出现在 URL 参数中
- **输入校验**：所有输入必须校验长度、类型、格式，防止注入攻击
- **输出编码**：防止 XSS，对用户输入的内容进行编码
- **限流熔断**：实现速率限制和熔断机制，防止滥用和级联故障
- **审计日志**：记录所有敏感操作的请求方、时间、结果

### 8.3 CORS 配置

```
Access-Control-Allow-Origin: https://trusted-domain.com
Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 86400
```

**原则：**
- 不要配置 `Access-Control-Allow-Origin: *` 用于生产环境
- 预检请求（OPTIONS）缓存时间合理设置

---

## 九、分页与过滤

### 9.1 分页策略

**偏移量分页（推荐用于常规列表）：**
```
GET /api/users?page=1&pageSize=20
```

**游标分页（推荐用于大数据量、实时数据）：**
```
GET /api/users?cursor=eyJpZCI6MTIzfQ==&limit=20
```

**键集分页（推荐用于排序稳定的场景）：**
```
GET /api/users?lastId=123&limit=20
```

### 9.2 过滤与排序

**过滤：**
```
GET /api/users?status=active&role=admin
GET /api/users?createdAt[gte]=2023-01-01&createdAt[lte]=2023-12-31
```

**排序：**
```
GET /api/users?sort=-createdAt,+name
# - 表示降序，+ 表示升序
```

**字段选择：**
```
GET /api/users?fields=id,name,email
```

---

## 十、基于 Spring 框架的实践

### 10.1 具体优于宽泛

在 Spring 框架中，使用具体的类型可以让框架帮我们完成更多的工作，减少样板代码，提高类型安全性。

#### 宽泛的类型（不推荐）

```kotlin
fun call(@PathVariable("date") dateStr: String): ResponseEntity<String> {
    val formatter = SimpleDateFormat("yyyyMMdd")
    val date = formatter.parse(dateStr)
    return ResponseEntity(date.toString(), HttpStatus.OK)
}
```

**问题：**
- 手动解析日期，容易出错
- 错误处理不统一
- 返回类型宽泛，调用方无法明确知道返回结构
- 格式转换逻辑侵入业务代码

#### 具体的类型（推荐）

```kotlin
fun call(@PathVariable @DateTimeFormat(pattern = "yyyyMMdd") date: LocalDate): String {
    return date.toString()
}
```

**优势：**
- Spring 自动完成日期解析和格式校验
- 类型安全，编译期就能发现问题
- 错误处理统一由框架完成
- 代码更简洁，聚焦业务逻辑

### 10.2 Spring 注解最佳实践

**请求参数绑定：**
```kotlin
@GetMapping("/users/{userId}")
fun getUser(
    @PathVariable userId: UUID,
    @RequestParam(required = false) includeDeleted: Boolean = false
): UserDTO {
    return userService.findById(userId, includeDeleted)
}
```

**请求体校验：**
```kotlin
@PostMapping("/users")
fun createUser(
    @RequestBody @Valid request: CreateUserRequest
): ResponseEntity<UserDTO> {
    val user = userService.create(request)
    return ResponseEntity.status(HttpStatus.CREATED).body(user)
}
```

**分页参数：**
```kotlin
@GetMapping("/users")
fun listUsers(
    @PageableDefault(size = 20, sort = ["createdAt"], direction = Sort.Direction.DESC)
    pageable: Pageable
): Page<UserDTO> {
    return userService.findAll(pageable)
}
```

### 10.3 统一响应封装

```kotlin
@RestControllerAdvice
class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException::class)
    fun handleValidationException(ex: MethodArgumentNotValidException): ResponseEntity<ErrorResponse> {
        val details = ex.bindingResult.fieldErrors.map {
            FieldErrorDetail(it.field, it.defaultMessage ?: "Invalid value")
        }
        return ResponseEntity.badRequest().body(
            ErrorResponse(
                code = "INVALID_PARAMETER",
                message = "请求参数校验失败",
                details = details
            )
        )
    }

    @ExceptionHandler(BusinessException::class)
    fun handleBusinessException(ex: BusinessException): ResponseEntity<ErrorResponse> {
        return ResponseEntity.status(ex.statusCode).body(
            ErrorResponse(
                code = ex.errorCode,
                message = ex.message ?: "业务处理失败"
            )
        )
    }
}
```

---

## 十一、文档与监控

### 11.1 API 文档

- **OpenAPI (Swagger)**：所有对外 API 必须提供 OpenAPI 规范文档
- **文档内容**：接口描述、参数说明、响应示例、错误码、权限要求
- **文档同步**：代码变更时文档必须同步更新，禁止文档与实现不一致

### 11.2 监控指标

| 指标 | 说明 | 告警阈值 |
|------|------|----------|
| 请求量 (QPS) | 每秒请求数 | 根据容量规划 |
| 响应时间 (P99) | 99% 分位响应时间 | > 500ms |
| 错误率 | 5xx 错误占比 | > 0.1% |
| 饱和度 | CPU/内存/连接池使用率 | > 80% |

### 11.3 日志规范

- 每个请求必须记录 `requestId`，便于全链路追踪
- 敏感字段（密码、Token）必须脱敏
- 错误日志必须包含堆栈信息和上下文

---

## 十二、 checklist

### 12.1 设计阶段

- [ ] 资源划分和粒度已明确
- [ ] URL 命名符合规范（小写、连字符、复数）
- [ ] HTTP Method 使用正确
- [ ] 状态码选择恰当
- [ ] 版本策略已确定
- [ ] 错误码结构已设计
- [ ] 安全认证方案已确认

### 12.2 实现阶段

- [ ] 输入校验完整（长度、类型、格式、范围）
- [ ] 响应格式统一（成功/错误）
- [ ] 日期时间格式统一
- [ ] 字段命名风格统一
- [ ] 分页参数实现正确
- [ ] 限流熔断已配置
- [ ] 审计日志已记录

### 12.3 发布阶段

- [ ] OpenAPI 文档已更新
- [ ] 接口测试用例完整（正常/异常场景）
- [ ] 性能基准测试通过
- [ ] 安全扫描通过
- [ ] 向下兼容性已验证（如适用）

---

## 引用

[^1]: https://magenticians.com/dash-or-underscore-preferred-in-urls - URL 中使用连字符还是下划线的讨论

