---
title: "HTTP请求中Header与Body的设计规范与最佳实践"
path: "tech/api/header-vs"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:07.742Z"
---
# HTTP请求中Header与Body的设计规范与最佳实践

## 目录

1. [基本概念与区别](#一基本概念与区别)
2. [数据归属决策](#二数据归属决策)
3. [RESTful API设计规范](#三restful-api设计规范)
4. [常见Header字段详解](#四常见header字段详解)
5. [Body设计规范](#五body设计规范)
6. [支付系统实际案例](#六支付系统实际案例)
7. [常见错误与最佳实践](#七常见错误与最佳实践)
8. [总结](#八总结)

---

## 一、基本概念与区别

### 1.1 什么是HTTP Header

HTTP Header是HTTP请求和响应的元数据部分，位于请求/响应行的下方、空行之上。Header以键值对的形式存在，用于传递关于请求或响应的附加信息，而不是实际传输的业务数据。

**Header的结构特点：**
- 格式为 `Header-Name: Header-Value`
- 大小写不敏感（但建议使用首字母大写的驼峰命名）
- 每个Header占据一行
- 多个相同名称的Header可以合并（用逗号分隔值）

```http
GET /api/users/123 HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
Content-Type: application/json
X-Request-ID: 550e8400-e29b-41d4-a716-446655440000
```

### 1.2 什么是HTTP Body

HTTP Body是HTTP消息的实际内容部分，位于Header之后的空行下方。Body承载的是实际的业务数据，如用户提交的信息、服务器返回的资源内容等。

**Body的结构特点：**
- 位于Header之后的空行下方
- 可选（GET、DELETE等请求通常没有Body）
- 格式由`Content-Type` Header决定
- 可以包含任意类型的数据（文本、二进制、JSON、XML等）

```http
POST /api/orders HTTP/1.1
Host: api.example.com
Content-Type: application/json
Content-Length: 156

{
  "productId": "SKU-12345",
  "quantity": 2,
  "shippingAddress": {
    "street": "123 Main St",
    "city": "Shanghai",
    "zipCode": "200000"
  }
}
```

### 1.3 Header与Body的核心区别

| 维度 | Header | Body |
|------|--------|------|
| **本质** | 元数据（Metadata） | 业务数据（Payload） |
| **作用** | 描述消息本身 | 传递业务内容 |
| **大小限制** | 通常8KB-16KB | 理论上无限制（受服务器配置约束） |
| **可见性** | 被中间件、代理服务器读取 | 通常只被端点服务器处理 |
| **缓存** | 参与缓存策略决策 | 被缓存的内容本身 |
| **安全处理** | 常被日志记录 | 敏感数据应避免明文记录 |
| **编码** | 必须是ASCII文本 | 可以是任意二进制数据 |
| **结构** | 扁平键值对 | 根据格式可层级嵌套 |

### 1.4 HTTP消息的整体结构

理解Header与Body的关系，需要放在完整的HTTP消息结构中来看：

```
┌─────────────────────────────────────────────────────────────┐
│                      HTTP Request/Response                   │
├─────────────────────────────────────────────────────────────┤
│  Request Line / Status Line                                  │
│  GET /api/users HTTP/1.1                                     │
├─────────────────────────────────────────────────────────────┤
│  Headers (Metadata)                                          │
│  Host: api.example.com                                       │
│  Content-Type: application/json                              │
│  Authorization: Bearer token                                 │
│  ...                                                         │
├─────────────────────────────────────────────────────────────┤
│  Empty Line (\r\n)                                           │
├─────────────────────────────────────────────────────────────┤
│  Body (Payload)                                              │
│  {"name": "John", "age": 30}                                 │
└─────────────────────────────────────────────────────────────┘
```

这种分层设计体现了**关注点分离**原则：Header关注"如何传输和处理消息"，Body关注"传输什么内容"。

---

## 二、数据归属决策

### 2.1 应该放在Header中的数据

#### 2.1.1 认证与授权信息

认证信息通常放在Header中，因为：
- 便于中间件统一拦截和验证
- 与业务数据解耦
- 支持多种认证机制（Bearer Token、Basic Auth、API Key等）

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Authorization: Basic dXNlcjpwYXNzd29yZA==
X-API-Key: sk_live_1234567890abcdef
```

#### 2.1.2 内容协商信息

客户端告诉服务器它希望接收什么样的响应：

```http
Accept: application/json                    # 期望JSON格式
Accept-Language: zh-CN,en-US;q=0.9         # 首选中文，其次是英文
Accept-Encoding: gzip, deflate, br         # 支持的压缩算法
```

#### 2.1.3 消息元数据

描述消息本身的信息：

```http
Content-Type: application/json; charset=utf-8   # Body的格式和编码
Content-Length: 1024                            # Body的字节长度
Content-Encoding: gzip                          # Body的压缩方式
Last-Modified: Wed, 21 Oct 2025 07:28:00 GMT   # 资源最后修改时间
```

#### 2.1.4 请求上下文信息

帮助服务器处理请求的上下文：

```http
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)
Referer: https://www.example.com/previous-page
X-Forwarded-For: 192.168.1.1, 10.0.0.1      # 经过代理后的原始IP
X-Request-ID: 550e8400-e29b-41d4-a716-...   # 请求追踪ID
```

#### 2.1.5 缓存控制信息

控制缓存策略：

```http
Cache-Control: no-cache, no-store, must-revalidate
ETag: "33a64df5"                            # 资源版本标识
If-None-Match: "33a64df5"                   # 条件请求
```

#### 2.1.6 安全相关Header

增强安全性的Header：

```http
X-Content-Type-Options: nosniff              # 禁止MIME嗅探
X-Frame-Options: DENY                        # 禁止嵌入iframe
Strict-Transport-Security: max-age=31536000  # 强制HTTPS
```

### 2.2 应该放在Body中的数据

#### 2.2.1 业务实体数据

核心的业务对象信息必须放在Body中：

```json
{
  "orderId": "ORD-2025-001",
  "customer": {
    "id": "CUST-12345",
    "name": "张三"
  },
  "items": [
    {"productId": "SKU-001", "quantity": 2, "price": 99.99}
  ],
  "totalAmount": 199.98
}
```

#### 2.2.2 复杂结构化数据

层级嵌套的数据结构适合放在Body：

```json
{
  "company": {
    "name": "Example Corp",
    "departments": [
      {
        "name": "Engineering",
        "teams": [
          {"name": "Backend", "members": 15},
          {"name": "Frontend", "members": 10}
        ]
      }
    ]
  }
}
```

#### 2.2.3 大文本或二进制数据

文件上传、图片等二进制内容：

```http
POST /api/uploads HTTP/1.1
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary

------WebKitFormBoundary
Content-Disposition: form-data; name="file"; filename="document.pdf"
Content-Type: application/pdf

[二进制PDF数据]
------WebKitFormBoundary--
```

#### 2.2.4 批量操作数据

批量创建、更新、删除的数据：

```json
{
  "operations": [
    {"action": "create", "data": {...}},
    {"action": "update", "data": {...}},
    {"action": "delete", "data": {...}}
  ]
}
```

### 2.3 决策流程图

```
开始
│
├─ 这是描述消息如何被处理的信息？ ──┬─是──► 放入Header
│                                  │
│                                  └─否─┐
│                                       │
└─ 这是认证/授权信息？ ──────────────┬─是──► 放入Header
                                   │
                                   └─否─┐
                                        │
└─ 这是内容协商信息？ ──────────────┬─是──► 放入Header
                                  │
                                  └─否─┐
                                       │
└─ 这是业务数据/实体信息？ ─────────┬─是──► 放入Body
                                  │
                                  └─否─┐
                                       │
└─ 这是复杂结构化数据？ ────────────┬─是──► 放入Body
                                  │
                                  └─否──► 根据具体情况判断
```

### 2.4 常见误区与边界情况

#### 误区1：将所有参数都放Header

**错误做法：**
```http
GET /api/orders HTTP/1.1
X-Order-Id: ORD-12345
X-Customer-Id: CUST-67890
X-Start-Date: 2025-01-01
```

**正确做法：**
```http
GET /api/orders?orderId=ORD-12345&customerId=CUST-67890&startDate=2025-01-01 HTTP/1.1
```

**原则：** 查询参数属于URL的一部分，不要滥用Header。

#### 误区2：在Header中传递大量数据

**错误做法：**
```http
POST /api/orders HTTP/1.1
X-Order-Data: {"items":[{"id":"1","name":"Product A","description":"Very long description..."}]}
```

**正确做法：**
```http
POST /api/orders HTTP/1.1
Content-Type: application/json

{"items":[{"id":"1","name":"Product A","description":"Very long description..."}]}
```

**原则：** Header有大小限制（通常8-16KB），大数据量应放Body。

#### 误区3：敏感信息放URL或Header

**错误做法：**
```http
GET /api/users?password=secret123 HTTP/1.1
```

或
```http
POST /api/login HTTP/1.1
X-Password: secret123
```

**正确做法：**
```http
POST /api/login HTTP/1.1
Content-Type: application/json

{"username":"john","password":"secret123"}
```

**原则：** URL会被记录在服务器日志、浏览器历史中；敏感数据应加密后放在Body中传输。

---

## 三、RESTful API设计规范

### 3.1 Header在RESTful设计中的作用

RESTful API强调资源的表述和状态转移，Header在这一架构中扮演重要角色：

#### 3.1.1 资源表述协商

客户端通过Header声明可接受的资源表述格式：

```http
GET /api/users/123 HTTP/1.1
Accept: application/json
Accept: application/xml
Accept: application/hal+json
```

服务器根据Accept Header返回对应格式，并通过`Content-Type`告知实际返回的格式：

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id": 123, "name": "John Doe"}
```

#### 3.1.2 状态码配合Header

RESTful API通过状态码和Header共同表达结果：

```http
HTTP/1.1 201 Created
Location: /api/users/123          # 新资源的URL
Content-Type: application/json

{"id": 123, "name": "John Doe"}
```

```http
HTTP/1.1 204 No Content
ETag: "abc123"                     # 资源版本
```

### 3.2 标准RESTful Header使用模式

#### 3.2.1 资源定位与链接

```http
HTTP/1.1 200 OK
Link: </api/users?page=2>; rel="next", </api/users?page=10>; rel="last"
```

#### 3.2.2 条件请求（乐观锁）

```http
# 客户端获取资源时记录版本
GET /api/users/123 HTTP/1.1

HTTP/1.1 200 OK
ETag: "33a64df5"
Last-Modified: Wed, 21 Oct 2025 07:28:00 GMT

# 更新时携带版本信息，防止冲突
PUT /api/users/123 HTTP/1.1
If-Match: "33a64df5"
If-Unmodified-Since: Wed, 21 Oct 2025 07:28:00 GMT

HTTP/1.1 412 Precondition Failed   # 如果资源已被修改
```

#### 3.2.3 分页信息

```http
HTTP/1.1 200 OK
X-Total-Count: 1000
X-Page-Size: 20
X-Current-Page: 1
X-Total-Pages: 50
Link: </api/users?page=2>; rel="next"
```

### 3.3 自定义Header的命名规范

当需要自定义Header时，应遵循以下规范：

#### 3.3.1 命名格式

- 使用 `X-` 前缀表示自定义Header（虽然RFC 6648已废弃此约定，但实践中仍广泛使用）
- 或者使用特定厂商前缀，如 `X-Company-`
- 多单词用连字符分隔，首字母大写

**推荐格式：**
```http
X-Request-ID: uuid
X-Client-Version: 1.2.3
X-API-Version: v2
X-Correlation-ID: abc123
```

#### 3.3.2 避免冲突

- 不要与标准Header重名
- 不要使用通用的 `X-Custom-*` 命名
- 在公司/组织内统一命名规范

### 3.4 API版本控制

#### 3.4.1 方案对比

| 方案 | 示例 | 优点 | 缺点 |
|------|------|------|------|
| URL路径 | `/v2/users` | 直观，易于缓存 | URL变化，不符合REST原则 |
| Header | `API-Version: v2` | URL稳定 | 需要文档说明 |
| Accept Header | `Accept: application/vnd.api.v2+json` | 符合HTTP语义 | 复杂，学习成本高 |
| 自定义Header | `X-API-Version: v2` | 简单清晰 | 非标准做法 |

#### 3.4.2 Header版本控制实践

```http
GET /api/users HTTP/1.1
X-API-Version: 2.0
Accept: application/json
```

或

```http
GET /api/users HTTP/1.1
Accept: application/vnd.company.api.v2+json
```

---

## 四、常见Header字段详解

### 4.1 内容类型相关Header

#### 4.1.1 Content-Type

**作用：** 指示Body的媒体类型和编码

**常见值：**
- `application/json` - JSON数据
- `application/xml` - XML数据
- `application/x-www-form-urlencoded` - 表单数据
- `multipart/form-data` - 多部分表单（含文件上传）
- `text/plain` - 纯文本
- `text/html` - HTML文档
- `application/octet-stream` - 二进制流

**带参数的用法：**
```http
Content-Type: application/json; charset=utf-8
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary
```

#### 4.1.2 Accept

**作用：** 客户端声明可接受的响应格式

**质量因子（q值）：**
```http
Accept: text/html, application/xhtml+xml, application/xml;q=0.9, */*;q=0.8
```

表示：
1. 首选 `text/html`
2. 其次 `application/xhtml+xml`
3. 再次 `application/xml`（权重0.9）
4. 最后任何类型 `*/*`（权重0.8）

#### 4.1.3 Accept-Charset / Accept-Encoding / Accept-Language

```http
Accept-Charset: utf-8, iso-8859-1;q=0.5
Accept-Encoding: gzip, deflate, br
Accept-Language: zh-CN,zh;q=0.9,en;q=0.8
```

### 4.2 认证授权相关Header

#### 4.2.1 Authorization

**Bearer Token（JWT等）：**
```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Basic Auth：**
```http
Authorization: Basic base64(username:password)
# 示例：Authorization: Basic YWRtaW46c2VjcmV0
```

**Digest Auth：**
```http
Authorization: Digest username="admin", realm="", nonce="...", uri="/api", response="..."
```

#### 4.2.2 WWW-Authenticate

服务器要求客户端认证：

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer realm="api", error="invalid_token", error_description="Token expired"
```

#### 4.2.3 Proxy-Authorization / Proxy-Authenticate

用于代理服务器认证，格式与Authorization相同。

### 4.3 请求追踪与日志相关Header

#### 4.3.1 X-Request-ID / X-Correlation-ID

**作用：** 分布式系统中追踪请求链路

```http
X-Request-ID: 550e8400-e29b-41d4-a716-446655440000
X-Correlation-ID: abc-123-def-456
```

**最佳实践：**
- 在API网关处生成Request ID
- 在整个调用链中传递
- 记录到日志中便于排查问题
- 返回给客户端便于反馈问题

#### 4.3.2 X-Forwarded-For

**作用：** 获取客户端真实IP（经过反向代理）

```http
X-Forwarded-For: client, proxy1, proxy2
# 示例：X-Forwarded-For: 203.0.113.195, 70.41.3.18, 150.172.238.178
```

**注意：** 第一个IP是原始客户端IP，后面的都是代理IP。

#### 4.3.3 X-Forwarded-Proto / X-Forwarded-Host

```http
X-Forwarded-Proto: https          # 原始协议
X-Forwarded-Host: www.example.com  # 原始Host
X-Forwarded-Port: 443             # 原始端口
```

### 4.4 缓存控制Header

#### 4.4.1 Cache-Control

**请求指令：**
```http
Cache-Control: no-cache          # 强制重新验证
Cache-Control: no-store          # 不存储任何版本
Cache-Control: max-age=3600      # 最大有效时间（秒）
Cache-Control: only-if-cached    # 只接受缓存副本
```

**响应指令：**
```http
Cache-Control: public            # 可被任何缓存存储
Cache-Control: private           # 只被浏览器缓存
Cache-Control: no-cache          # 必须先验证
Cache-Control: no-store          # 不缓存
Cache-Control: max-age=3600      # 缓存1小时
Cache-Control: s-maxage=3600     # CDN共享缓存时间
Cache-Control: must-revalidate   # 过期后必须重新验证
Cache-Control: immutable         # 内容永不变（用于带hash的静态资源）
```

**组合使用：**
```http
Cache-Control: public, max-age=31536000, immutable
```

#### 4.4.2 ETag / If-Match / If-None-Match

**ETag生成：**
```http
HTTP/1.1 200 OK
ETag: "686897696a7c876b7e"      # 强验证
ETag: W/"686897696a7c876b7e"     # 弱验证（W/前缀）
```

**条件请求：**
```http
GET /api/users/123 HTTP/1.1
If-None-Match: "686897696a7c876b7e"

HTTP/1.1 304 Not Modified       # 资源未变化，返回空Body
```

#### 4.4.3 Last-Modified / If-Modified-Since

```http
HTTP/1.1 200 OK
Last-Modified: Wed, 21 Oct 2025 07:28:00 GMT

GET /api/users/123 HTTP/1.1
If-Modified-Since: Wed, 21 Oct 2025 07:28:00 GMT

HTTP/1.1 304 Not Modified
```

### 4.5 安全相关Header

#### 4.5.1 Content-Security-Policy (CSP)

**作用：** 防止XSS攻击，限制资源加载来源

```http
Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline' cdn.example.com; img-src *; style-src 'self' 'unsafe-inline'
```

#### 4.5.2 Strict-Transport-Security (HSTS)

**作用：** 强制浏览器使用HTTPS

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

#### 4.5.3 X-Content-Type-Options

**作用：** 禁止浏览器MIME嗅探

```http
X-Content-Type-Options: nosniff
```

#### 4.5.4 X-Frame-Options

**作用：** 防止点击劫持

```http
X-Frame-Options: DENY              # 完全禁止嵌入
X-Frame-Options: SAMEORIGIN        # 只允许同源嵌入
X-Frame-Options: ALLOW-FROM https://example.com
```

#### 4.5.5 X-XSS-Protection

**作用：** 启用浏览器XSS过滤器（现代浏览器已弃用，推荐用CSP）

```http
X-XSS-Protection: 1; mode=block
```

### 4.6 CORS相关Header

#### 4.6.1 简单请求与预检请求

**简单请求：**
```http
GET /api/data HTTP/1.1
Origin: https://example.com
```

**预检请求（OPTIONS）：**
```http
OPTIONS /api/data HTTP/1.1
Origin: https://example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: X-Custom-Header
```

#### 4.6.2 响应Header

```http
Access-Control-Allow-Origin: https://example.com      # 或 *
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Allow-Credentials: true               # 允许携带Cookie
Access-Control-Max-Age: 86400                        # 预检结果缓存时间
Access-Control-Expose-Headers: X-Total-Count         # 允许客户端读取的Header
```

---

## 五、Body设计规范

### 5.1 Body格式的选择

#### 5.1.1 JSON（最常用）

**适用场景：**
- RESTful API
- 前后端分离应用
- 移动端API
- 微服务间通信

**优点：**
- 易于阅读和调试
- 解析库丰富
- 支持复杂嵌套结构
- 与JavaScript天然契合

**缺点：**
- 相比二进制格式，体积较大
- 不支持注释（JSON5支持但非标准）
- 没有日期类型

```json
{
  "user": {
    "id": 123,
    "name": "John Doe",
    "email": "john@example.com",
    "roles": ["admin", "editor"],
    "metadata": {
      "createdAt": "2025-01-15T08:30:00Z",
      "lastLogin": "2025-03-22T10:15:00Z"
    }
  }
}
```

#### 5.1.2 XML

**适用场景：**
- 传统企业系统集成（SOAP）
- 需要严格Schema验证的场景
- 配置文件（Spring等）

**优点：**
- 严格的Schema定义（XSD）
- 支持命名空间
- 更好的工具支持（XPath、XSLT）

**缺点：**
- 冗长，体积大
- 解析复杂度高
- 现代Web API较少使用

```xml
<?xml version="1.0" encoding="UTF-8"?>
<user>
  <id>123</id>
  <name>John Doe</name>
  <email>john@example.com</email>
  <roles>
    <role>admin</role>
    <role>editor</role>
  </roles>
</user>
```

#### 5.1.3 Form-data (application/x-www-form-urlencoded)

**适用场景：**
- 传统表单提交
- OAuth令牌请求
- 简单的键值对数据

```
name=John+Doe&email=john%40example.com&age=30
```

#### 5.1.4 Multipart Form-data

**适用场景：**
- 文件上传
- 同时传输文件和表单数据

```http
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary

------WebKitFormBoundary
Content-Disposition: form-data; name="name"

John Doe
------WebKitFormBoundary
Content-Disposition: form-data; name="file"; filename="avatar.jpg"
Content-Type: image/jpeg

[二进制图片数据]
------WebKitFormBoundary--
```

#### 5.1.5 Protocol Buffers / MessagePack

**适用场景：**
- 高性能内部服务通信
- 带宽敏感场景
- 存储空间优化

**优点：**
- 二进制格式，体积小
- 解析速度快
- 强类型，自动生成代码

**缺点：**
- 人类不可读
- 需要Schema定义
- 调试困难

### 5.2 JSON Body设计规范

#### 5.2.1 命名规范

**键命名：**
```json
// ✅ 推荐：camelCase（JavaScript风格）
{
  "firstName": "John",
  "lastName": "Doe",
  "createdAt": "2025-01-01"
}

// ✅ 可接受：snake_case（Python/Ruby风格）
{
  "first_name": "John",
  "last_name": "Doe",
  "created_at": "2025-01-01"
}

// ❌ 避免：kebab-case（JSON键中不常见）
{
  "first-name": "John"
}
```

**团队内部应统一风格。**

#### 5.2.2 日期和时间格式

**ISO 8601格式（推荐）：**
```json
{
  "createdAt": "2025-03-22T13:30:00Z",        # UTC时间
  "createdAt": "2025-03-22T13:30:00+08:00",   # 带时区
  "dateOnly": "2025-03-22"                    # 仅日期
}
```

**Unix时间戳（备选）：**
```json
{
  "createdAt": 1711113000                     # 秒级
  "createdAt": 1711113000000                  # 毫秒级（带说明）
}
```

#### 5.2.3 空值处理

```json
{
  // ✅ 显式null
  "middleName": null,
  
  // ✅ 空数组
  "tags": [],
  
  // ✅ 空对象
  "metadata": {},
  
  // ❌ 避免：缺少字段（除非真的可选）
  "middleName": undefined  // JSON不支持undefined
}
```

#### 5.2.4 嵌套深度控制

**推荐：** 最多3-4层嵌套

```json
// ✅ 良好的层次结构
{
  "order": {
    "id": "ORD-001",
    "customer": {
      "id": "CUST-001",
      "address": {
        "city": "Shanghai"
      }
    }
  }
}

// ❌ 过深的嵌套，难以维护
{
  "a": {
    "b": {
      "c": {
        "d": {
          "e": {
            "f": "too deep"
          }
        }
      }
    }
  }
}
```

#### 5.2.5 集合返回格式

```json
// ✅ 推荐：包装对象，便于扩展
{
  "data": [
    {"id": 1, "name": "Item 1"},
    {"id": 2, "name": "Item 2"}
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 100,
    "totalPages": 5
  }
}

// ❌ 避免：直接返回数组
[
  {"id": 1, "name": "Item 1"},
  {"id": 2, "name": "Item 2"}
]
```

### 5.3 错误响应Body设计

#### 5.3.1 RFC 7807 (Problem Details)

标准错误格式：

```json
{
  "type": "https://api.example.com/errors/insufficient-funds",
  "title": "Insufficient Funds",
  "status": 402,
  "detail": "Your current balance is 30, but the operation costs 50.",
  "instance": "/transactions/550e8400-e29b-41d4-a716-446655440000",
  "balance": 30,
  "accounts": ["/accounts/12345", "/accounts/67890"]
}
```

**字段说明：**
- `type`：错误类型的URI标识
- `title`：简短可读的错误描述
- `status`：HTTP状态码
- `detail`：详细的人类可读说明
- `instance`：具体错误实例的URI

#### 5.3.2 简化错误格式

```json
{
  "error": {
    "code": "INVALID_PAYMENT_METHOD",
    "message": "The provided payment method has expired.",
    "details": [
      {
        "field": "paymentMethod.expiryDate",
        "issue": "EXPIRED",
        "description": "Card expired on 2025-01-01"
      }
    ]
  }
}
```

### 5.4 请求Body设计

#### 5.4.1 创建资源

```json
POST /api/users
Content-Type: application/json

{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "securePassword123",
  "profile": {
    "firstName": "John",
    "lastName": "Doe",
    "dateOfBirth": "1990-05-15"
  }
}
```

#### 5.4.2 批量操作

```json
POST /api/users/batch
Content-Type: application/json

{
  "operations": [
    {
      "action": "create",
      "data": {"username": "user1", "email": "user1@example.com"}
    },
    {
      "action": "update",
      "id": "user-2",
      "data": {"email": "newemail@example.com"}
    },
    {
      "action": "delete",
      "id": "user-3"
    }
  ]
}
```

#### 5.4.3 部分更新（PATCH）

**JSON Patch格式：**
```json
PATCH /api/users/123
Content-Type: application/json-patch+json

[
  {"op": "replace", "path": "/email", "value": "new@example.com"},
  {"op": "add", "path": "/tags/-", "value": "premium"},
  {"op": "remove", "path": "/oldField"}
]
```

**JSON Merge Patch格式：**
```json
PATCH /api/users/123
Content-Type: application/merge-patch+json

{
  "email": "new@example.com",
  "tags": ["premium"],
  "oldField": null
}
```

**简化PATCH（最常用）：**
```json
PATCH /api/users/123
Content-Type: application/json

{
  "email": "new@example.com",
  "tags": ["premium"]
}
```

---

## 六、支付系统实际案例

### 6.1 支付请求完整示例

#### 6.1.1 发起支付

```http
POST /api/v2/payments HTTP/1.1
Host: api.payment-gateway.com
Content-Type: application/json
Content-Length: 567
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
X-Request-ID: pay-req-550e8400-e29b-41d4-a716-446655440000
X-Merchant-ID: MERCHANT-123456
X-Timestamp: 2025-03-22T13:30:00Z
X-Signature: sha256=8f7d88d7a87f8d8a7f8d7a8f...
Idempotency-Key: idem-abc123def456

{
  "amount": {
    "value": "99.99",
    "currency": "CNY"
  },
  "order": {
    "orderId": "ORDER-2025-001",
    "description": "Premium Subscription - Monthly",
    "items": [
      {
        "sku": "SUB-PREMIUM-MONTHLY",
        "name": "Premium Subscription",
        "quantity": 1,
        "unitPrice": "99.99"
      }
    ]
  },
  "payer": {
    "payerId": "USER-123456",
    "paymentMethod": {
      "type": "credit_card",
      "card": {
        "number": "4111111111111111",
        "expiryMonth": "12",
        "expiryYear": "2027",
        "cvv": "123",
        "holderName": "John Doe"
      }
    }
  },
  "notifyUrl": "https://merchant.example.com/webhooks/payment",
  "returnUrl": "https://merchant.example.com/payment/success",
  "riskData": {
    "ipAddress": "203.0.113.42",
    "deviceFingerprint": "fp-abc123",
    "geoLocation": {
      "country": "CN",
      "city": "Shanghai"
    }
  }
}
```

**Header说明：**

| Header | 说明 | 作用 |
|--------|------|------|
| `Authorization` | Bearer Token | 商户身份认证 |
| `X-Request-ID` | 唯一请求ID | 追踪和日志记录 |
| `X-Merchant-ID` | 商户标识 | 路由到正确的商户账户 |
| `X-Timestamp` | 请求时间戳 | 防重放攻击、请求时效验证 |
| `X-Signature` | 请求签名 | 确保请求完整性 |
| `Idempotency-Key` | 幂等键 | 防止重复处理 |

#### 6.1.2 支付响应

```http
HTTP/1.1 201 Created
Content-Type: application/json
Content-Length: 892
X-Request-ID: pay-req-550e8400-e29b-41d4-a716-446655440000
X-Transaction-ID: TXN-9876543210
X-Processing-Time: 245
Location: /api/v2/payments/PAY-abc123def456

{
  "paymentId": "PAY-abc123def456",
  "transactionId": "TXN-9876543210",
  "status": "PROCESSING",
  "amount": {
    "value": "99.99",
    "currency": "CNY"
  },
  "merchant": {
    "merchantId": "MERCHANT-123456",
    "orderId": "ORDER-2025-001"
  },
  "payer": {
    "payerId": "USER-123456",
    "maskedCardNumber": "411111******1111"
  },
  "timeline": {
    "createdAt": "2025-03-22T13:30:00.123Z",
    "expiresAt": "2025-03-22T13:45:00Z"
  },
  "nextAction": {
    "type": "3DS_AUTHENTICATION",
    "redirectUrl": "https://3ds.bank.com/authenticate?token=xyz",
    "fallbackUrl": "https://api.payment-gateway.com/3ds/callback"
  },
  "metadata": {
    "gatewayReference": "GW-ref-12345",
    "riskScore": 25,
    "riskLevel": "LOW"
  }
}
```

### 6.2 查询支付状态

```http
GET /api/v2/payments/PAY-abc123def456 HTTP/1.1
Host: api.payment-gateway.com
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
X-Request-ID: query-req-550e8400-e29b-41d4-a716-446655440000
X-Merchant-ID: MERCHANT-123456
Accept: application/json

HTTP/1.1 200 OK
Content-Type: application/json
X-Request-ID: query-req-550e8400-e29b-41d4-a716-446655440000
Cache-Control: private, max-age=5

{
  "paymentId": "PAY-abc123def456",
  "status": "COMPLETED",
  "amount": {
    "value": "99.99",
    "currency": "CNY"
  },
  "timeline": {
    "createdAt": "2025-03-22T13:30:00.123Z",
    "authorizedAt": "2025-03-22T13:30:05.456Z",
    "capturedAt": "2025-03-22T13:30:10.789Z",
    "completedAt": "2025-03-22T13:30:10.789Z"
  },
  "transactions": [
    {
      "transactionId": "TXN-9876543210",
      "type": "AUTHORIZATION",
      "amount": "99.99",
      "status": "SUCCESS",
      "processorResponse": {
        "code": "00",
        "message": "Approved"
      }
    },
    {
      "transactionId": "TXN-9876543211",
      "type": "CAPTURE",
      "amount": "99.99",
      "status": "SUCCESS"
    }
  ]
}
```

### 6.3 Webhook通知

```http
POST /webhooks/payment HTTP/1.1
Host: merchant.example.com
Content-Type: application/json
X-Webhook-ID: wh-550e8400-e29b-41d4-a716-446655440000
X-Event-Type: payment.completed
X-Signature: sha256=7d8f9a8b7c6d5e4f3a2b1c0d9e8f7a6b...
User-Agent: PaymentGateway-Webhook/2.0

{
  "eventId": "EVT-2025-001",
  "eventType": "payment.completed",
  "timestamp": "2025-03-22T13:30:10.789Z",
  "data": {
    "paymentId": "PAY-abc123def456",
    "merchantId": "MERCHANT-123456",
    "orderId": "ORDER-2025-001",
    "status": "COMPLETED",
    "amount": {
      "value": "99.99",
      "currency": "CNY"
    },
    "completedAt": "2025-03-22T13:30:10.789Z"
  }
}
```

### 6.4 退款请求

```http
POST /api/v2/payments/PAY-abc123def456/refunds HTTP/1.1
Host: api.payment-gateway.com
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
X-Request-ID: refund-req-550e8400-e29b-41d4-a716-446655440000
Idempotency-Key: idem-refund-001

{
  "amount": {
    "value": "99.99",
    "currency": "CNY"
  },
  "reason": "Customer request",
  "referenceId": "REFUND-2025-001",
  "notifyUrl": "https://merchant.example.com/webhooks/refund"
}

HTTP/1.1 202 Accepted
Content-Type: application/json
X-Request-ID: refund-req-550e8400-e29b-41d4-a716-446655440000
Location: /api/v2/refunds/REF-xyz789abc

{
  "refundId": "REF-xyz789abc",
  "paymentId": "PAY-abc123def456",
  "status": "PENDING",
  "amount": {
    "value": "99.99",
    "currency": "CNY"
  },
  "reason": "Customer request",
  "referenceId": "REFUND-2025-001",
  "estimatedCompletion": "2025-03-22T15:30:00Z"
}
```

### 6.5 批量查询

```http
POST /api/v2/payments/batch-query HTTP/1.1
Host: api.payment-gateway.com
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
X-Request-ID: batch-query-550e8400-e29b-41d4-a716-446655440000

{
  "paymentIds": [
    "PAY-abc123def456",
    "PAY-ghi789jkl012",
    "PAY-mno345pqr678"
  ]
}

HTTP/1.1 200 OK
Content-Type: application/json
X-Request-ID: batch-query-550e8400-e29b-41d4-a716-446655440000

{
  "results": [
    {
      "paymentId": "PAY-abc123def456",
      "status": "COMPLETED",
      "amount": {"value": "99.99", "currency": "CNY"}
    },
    {
      "paymentId": "PAY-ghi789jkl012",
      "status": "FAILED",
      "error": {"code": "INSUFFICIENT_FUNDS", "message": "..."}
    },
    {
      "paymentId": "PAY-mno345pqr678",
      "status": "NOT_FOUND"
    }
  ],
  "summary": {
    "total": 3,
    "succeeded": 1,
    "failed": 1,
    "notFound": 1
  }
}
```

### 6.6 支付系统Header设计原则

基于以上案例，总结支付系统的Header设计原则：

#### 6.6.1 安全性Header

1. **认证Header**：`Authorization`用于身份验证
2. **签名Header**：`X-Signature`确保请求完整性
3. **时间戳Header**：`X-Timestamp`防止重放攻击
4. **幂等性Header**：`Idempotency-Key`保证操作幂等

#### 6.6.2 追踪Header

1. **请求ID**：`X-Request-ID`贯穿整个调用链
2. **交易ID**：`X-Transaction-ID`标识具体交易
3. **商户ID**：`X-Merchant-ID`用于路由和权限

#### 6.6.3 性能Header

1. **处理时间**：`X-Processing-Time`记录服务器处理耗时
2. **缓存控制**：合理使用`Cache-Control`避免重复查询

---

## 七、常见错误与最佳实践

### 7.1 Header常见错误

#### 7.1.1 错误：滥用Header传递业务数据

```http
❌ 错误示例
POST /api/orders HTTP/1.1
X-Product-Id: SKU-12345
X-Quantity: 2
X-Customer-Id: CUST-67890
```

**问题：**
- Header有大小限制
- 不利于日志脱敏
- 不符合HTTP语义

**正确做法：**
```http
✅ 正确示例
POST /api/orders HTTP/1.1
Content-Type: application/json

{
  "productId": "SKU-12345",
  "quantity": 2,
  "customerId": "CUST-67890"
}
```

#### 7.1.2 错误：Header名称不规范

```http
❌ 错误示例
content-type: application/json           # 小写
x_api_key: secret123                     # 下划线
X-custom-header: value                   # 不规范命名
```

**正确做法：**
```http
✅ 正确示例
Content-Type: application/json           # 首字母大写，连字符分隔
X-API-Key: secret123                     # 连字符分隔
X-Custom-Header: value                   # 规范命名
```

#### 7.1.3 错误：敏感信息放URL或Header

```http
❌ 错误示例
GET /api/payments?creditCard=4111111111111111 HTTP/1.1
```

```http
❌ 错误示例
POST /api/login HTTP/1.1
X-Password: mySecretPassword
```

**问题：**
- URL会被记录在服务器日志
- Header可能被代理服务器记录
- 明文传输安全风险

**正确做法：**
```http
✅ 正确示例
POST /api/login HTTP/1.1
Content-Type: application/json

{
  "username": "john",
  "password": "mySecretPassword"
}
```

#### 7.1.4 错误：Content-Type与Body不匹配

```http
❌ 错误示例
POST /api/users HTTP/1.1
Content-Type: application/json

name=John&age=30           # 实际是form格式
```

**正确做法：**
```http
✅ 正确示例
POST /api/users HTTP/1.1
Content-Type: application/x-www-form-urlencoded

name=John&age=30
```

或

```http
✅ 正确示例
POST /api/users HTTP/1.1
Content-Type: application/json

{"name": "John", "age": 30}
```

### 7.2 Body常见错误

#### 7.2.1 错误：JSON格式不规范

```json
❌ 错误示例
{
  name: "John",           // 缺少引号
  age: 30,                // 末尾多余逗号（某些解析器不接受）
}
```

**正确做法：**
```json
✅ 正确示例
{
  "name": "John",
  "age": 30
}
```

#### 7.2.2 错误：日期格式不统一

```json
❌ 错误示例
{
  "createdAt": "2025-03-22 13:30:00",    // 非标准格式
  "updatedAt": 1711113000,                // Unix时间戳
  "deletedAt": "03/22/2025"               // 另一种格式
}
```

**正确做法：**
```json
✅ 正确示例
{
  "createdAt": "2025-03-22T13:30:00Z",
  "updatedAt": "2025-03-22T13:45:00Z",
  "deletedAt": "2025-03-23T10:00:00Z"
}
```

#### 7.2.3 错误：返回裸数组

```json
❌ 错误示例
[
  {"id": 1, "name": "Item 1"},
  {"id": 2, "name": "Item 2"}
]
```

**问题：**
- 无法扩展（添加分页、元数据）
- 某些HTTP客户端处理困难

**正确做法：**
```json
✅ 正确示例
{
  "data": [
    {"id": 1, "name": "Item 1"},
    {"id": 2, "name": "Item 2"}
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 100
  }
}
```

#### 7.2.4 错误：错误响应格式不一致

```json
❌ 错误示例 - 错误1
{
  "error": "Invalid input"
}
```

```json
❌ 错误示例 - 错误2
{
  "message": "User not found",
  "code": 404
}
```

```json
❌ 错误示例 - 错误3
{
  "errors": [
    {"field": "email", "message": "Invalid email"}
  ]
}
```

**正确做法：** 统一错误格式
```json
✅ 正确示例
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Input validation failed",
    "details": [
      {"field": "email", "message": "Invalid email format"}
    ]
  }
}
```

### 7.3 最佳实践总结

#### 7.3.1 Header最佳实践

1. **保持Header小而精**：只放元数据，业务数据放Body
2. **命名规范化**：使用连字符分隔，首字母大写
3. **善用标准Header**：优先使用标准Header，自定义Header加`X-`前缀
4. **注意大小限制**：Header总大小通常限制在8KB-16KB
5. **敏感信息保护**：避免在Header中传递敏感信息
6. **一致性**：团队内统一Header命名和使用规范

#### 7.3.2 Body最佳实践

1. **选择合适的格式**：API优先JSON，需要Schema验证可考虑XML
2. **统一命名风格**：camelCase或snake_case，团队内统一
3. **使用ISO 8601日期格式**：便于解析和时区处理
4. **包装返回数据**：不要直接返回裸数组，便于扩展
5. **统一错误格式**：遵循RFC 7807或团队自定义规范
6. **限制嵌套深度**：最多3-4层，保持可读性
7. **明确空值处理**：使用`null`或空数组，避免undefined

#### 7.3.3 安全性最佳实践

1. **HTTPS强制**：生产环境强制HTTPS
2. **认证信息保护**：Token放Header，不在URL中传递
3. **敏感数据加密**：密码、信用卡号等绝不明文传输
4. **签名验证**：重要操作使用请求签名
5. **幂等性设计**：关键接口支持幂等性
6. **输入验证**：严格验证Header和Body内容
7. **日志脱敏**：避免在日志中记录敏感信息

#### 7.3.4 性能最佳实践

1. **合理使用缓存**：利用`Cache-Control`、`ETag`等
2. **压缩传输**：启用`gzip`、`br`压缩
3. **控制Body大小**：大数据量考虑分页或流式传输
4. **减少Header冗余**：不要重复传递相同信息
5. **使用Keep-Alive**：复用TCP连接

### 7.4 调试技巧

#### 7.4.1 使用curl测试

```bash
# 查看完整的请求和响应

# GET请求
curl -v https://api.example.com/users \
  -H "Accept: application/json" \
  -H "Authorization: Bearer token"

# POST JSON
curl -v https://api.example.com/users \
  -X POST \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer token" \
  -d '{"name": "John", "email": "john@example.com"}'

# 保存响应到文件
curl https://api.example.com/users -o response.json
```

#### 7.4.2 使用浏览器开发者工具

1. **Network面板**：查看所有请求和响应
2. **Headers标签**：查看Request和Response Header
3. **Preview/Response标签**：查看格式化后的Body
4. **Copy as cURL**：复制请求为curl命令

#### 7.4.3 使用Postman/Insomnia

1. 创建Collection管理API
2. 使用Environment管理变量（baseUrl、token等）
3. 设置Pre-request Script动态生成Header
4. 使用Tests验证响应

---

## 八、总结

### 8.1 核心要点回顾

1. **Header是元数据，Body是业务数据**
   - Header描述"如何传输和处理消息"
   - Body承载"传输什么内容"

2. **数据归属决策**
   - 认证、缓存、内容协商信息 → Header
   - 业务实体、复杂结构、大文本 → Body

3. **RESTful API设计**
   - 善用标准Header（Accept、Content-Type、Authorization等）
   - 自定义Header遵循命名规范
   - 考虑版本控制策略

4. **常见Header熟练掌握**
   - 内容类型：Content-Type、Accept
   - 认证授权：Authorization、WWW-Authenticate
   - 缓存控制：Cache-Control、ETag、Last-Modified
   - 安全相关：CSP、HSTS、X-Frame-Options

5. **Body设计规范**
   - API优先使用JSON
   - 统一日期格式（ISO 8601）
   - 包装返回数据（不要裸数组）
   - 统一错误响应格式

6. **安全性不可忽视**
   - 敏感信息绝不明文传输
   - HTTPS是生产环境标配
   - 重要操作使用签名验证

### 8.2 决策速查表

| 数据类型 | 推荐位置 | 示例 |
|----------|----------|------|
| 认证Token | Header | `Authorization: Bearer xxx` |
| API Key | Header | `X-API-Key: xxx` |
| 请求追踪ID | Header | `X-Request-ID: uuid` |
| 客户端信息 | Header | `User-Agent`、`X-Forwarded-For` |
| 内容格式声明 | Header | `Content-Type`、`Accept` |
| 业务实体ID | URL Path | `/api/users/123` |
| 过滤条件 | URL Query | `?status=active&page=1` |
| 业务对象数据 | Body | `{"name": "John", ...}` |
| 批量数据 | Body | `{"items": [...]}` |
| 文件内容 | Body (multipart) | `Content-Type: multipart/form-data` |

### 8.3 持续学习资源

1. **官方规范**
   - [RFC 7230-7235](https://tools.ietf.org/html/rfc7230) - HTTP/1.1规范
   - [RFC 7540](https://tools.ietf.org/html/rfc7540) - HTTP/2规范
   - [RFC 7807](https://tools.ietf.org/html/rfc7807) - Problem Details

2. **推荐书籍**
   - 《RESTful Web APIs》by Leonard Richardson
   - 《HTTP权威指南》by David Gourley

3. **在线资源**
   - [MDN Web Docs - HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
   - [Postman Learning Center](https://learning.postman.com/)

---

*本文档旨在帮助开发者理解HTTP Header与Body的设计原则，规范API开发实践。如有问题或建议，欢迎反馈。*

**文档版本：** 2.0  
**最后更新：** 2025-03-22  
**作者：** Hugo Knowledge Base
