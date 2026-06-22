---
title: "服务配置规范"
path: "tech/guidance/configuration"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:08.206Z"
---
# 服务配置规范

在现代分布式系统架构中，服务配置管理是确保系统可维护性、可扩展性和稳定性的核心环节。本文将深入探讨服务配置的各个方面，从基础概念到高级实践，帮助开发团队建立完善的配置管理体系。

## 一、配置管理概述

### 1.1 什么是服务配置

服务配置是指影响应用程序运行时行为的所有外部化参数和设置。与代码不同，配置可以在不重新编译或重新部署的情况下进行修改，从而使系统具备更强的适应性和灵活性。

配置的本质特征包括：
- **可变性**：配置可以在运行时或部署时修改
- **环境相关性**：不同环境（开发、测试、生产）需要不同的配置值
- **敏感性**：部分配置包含敏感信息，需要特殊保护
- **版本关联**：配置与代码版本需要保持兼容性

### 1.2 配置管理的重要性

良好的配置管理实践能够带来以下收益：

**可维护性提升**
- 集中管理配置，避免分散在代码各处
- 统一配置格式和命名规范，降低理解成本
- 清晰的配置文档，便于新成员快速上手

**部署灵活性**
- 同一套代码可以在不同环境运行
- 支持蓝绿部署、金丝雀发布等高级部署策略
- 快速响应业务变化，无需重新构建

**安全性保障**
- 敏感配置与业务代码分离
- 细粒度访问控制，限制配置查看和修改权限
- 审计日志记录配置变更历史

**故障隔离能力**
- 配置错误可以快速回滚
- 限流、熔断等保护机制通过配置动态调整
- 问题定位时，配置信息一目了然

## 二、配置分类体系

### 2.1 按环境维度分类

#### 2.1.1 环境特定配置

不同环境需要不同的配置值，典型包括：

| 配置项 | 开发环境 | 测试环境 | 生产环境 |
|---------|---------|---------|
| 数据库连接 | localhost:3306 | test-db.internal:3306 | prod-db.internal:3306 |
| 日志级别 | DEBUG | INFO | WARN |
| 缓存策略 | 无缓存/本地缓存 | TTL 5分钟 | TTL 1小时 |
| 外部服务调用 | Mock服务 | 沙箱环境 | 生产环境 |

**最佳实践**：使用环境变量或配置中心的环境隔离功能，确保配置值与环境正确匹配。

#### 2.1.2 跨区域配置

全球化部署的系统需要考虑：
- 数据中心位置（Region）
- 合规要求（GDPR、数据驻留）
- 语言与时区设置
- 本地化资源路径

### 2.2 按敏感程度分类

#### 2.2.1 非敏感配置

可以明文存储、版本控制的配置：
- 功能开关（Feature Flags）
- 业务参数（分页大小、超时间）
- UI主题、颜色等外观配置
- 性能参数（线程池大小、连接池配置）

#### 2.2.2 敏感配置

需要特殊保护的配置信息：
- 数据库密码、API Key、证书
- 加密密钥、签名密钥
- 第三方服务认证信息
- 个人身份信息（PII）相关配置

**处理原则**：
1 绝不提交到版本控制系统
2. 使用密钥管理服务（KMS）或配置中心加密存储
3. 内存中解密，避免落盘
4. 定期轮换，限制泄露影响范围

### 2.3 按变更频率分类

#### 2.3.1 静态配置

变更频率低，通常随版本发布：
- 服务端口号、协议类型
- 框架特定设置（Spring Boot 的 server.port）
- 基础架构参数

#### 2.3.2 动态配置

需要在运行时调整，无需重启：
- 日志级别动态调整
- 流控阈值（QPS限制）
- 功能开关（灰度发布）
- 业务规则（折扣率、审核阈值）

**技术实现**：配置中心推送、轮询、监听文件变更等机制

## 三、配置存储方案

### 3.1 本地文件配置

#### 3.1.1 配置文件格式选择

| 格式 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| YAML | 可读性强，支持注释 | 解析稍慢，缩进敏感 | 复杂配置、Kubernetes |
| JSON | 通用，解析快 | 不支持注释 | API 交互、前端配置 |
| TOML | 类型安全，明确 | 生态相对小 | Rust、Python 项目 |
| Properties | Java 生态原生支持 | 层级表达弱 | Java 应用 |
| INI | 简单直观 | 功能有限 | 遗留系统 |

#### 3.1.2 文件组织建议
```
tree
config/
├── application.yml          # 基础配置
├── application-{env}.yml   # 环境特定（gitignore）
├── application-local.yml         # 本地开发（gitignore）
└── META-INF/
    └── additional-spring-configuration-metadata.json  # IDE 智能提示
```

**关键原则**：
- 基础配置包含默认值
- 环境配置覆盖特定值
- 本地配置用于开发调试，不提交版本控制

### 3.2 环境变量配置

#### 3.2.1 12-Factor App 原则

云原生应用推荐将配置存储在环境变量中：

```bash
# 数据库配置
export DB_HOST=postgres.internal
export DB_PORT=5432
export DB_NAME=orderservice
export DB_USER=order_app
export DB_PASSWORD=<从密钥服务获取>

# 服务发现
export CONSUL_HOST=consul.internal
export CONSUL_PORT=8500

# 应用特定
export ORDER_SERVICE_TIMEOUT=5000
export ORDER_SERVICE_RETRY=3
```

#### 3.2.2 环境变量命名规范

- 使用大写字母和下划线
- 采用 `{SERVICE}_{COMPONENT}_{PROPERTY}` 格式
- 布尔值使用 `true`/`false` 或 `1`/`0`
- 列表值使用逗号分隔或编号后缀

### 3.3 配置中心方案

#### 3.3.1 主流配置中心对比

| 特性 | Apollo | Nacos | Consul | Spring Cloud Config |
|------|--------|-------|--------|---------------------|
| 配置管理 | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐ |
| 服务发现 | ⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐ |
| 实时推送 | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐ |
| 灰度发布 | ⭐⭐⭐ | ⭐⭐ | ⭐ | ⭐ |
| 权限控制 | ⭐⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐ |
| 多环境 | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐ |

#### 3.3.2 Apollo 深度实践

**架构组件**：
- Config Service：提供配置读取接口
- Admin Service：提供配置管理接口
- Portal：可视化管理界面
- Client：客户端集成

**核心特性**：
```yaml
# 命名空间（Namespace）隔离
application:  # 默认命名空间
  db.host: localhost
  cache.ttl: 300

# 私有命名空间
middleware:
  redis.cluster: redis-cluster.internal
  kafka.brokers: kafka-1:9092,kafka-2:9092

# 公共命名空间（跨应用共享）
platform:
  logging.pattern: "%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n"
```

**灰度发布配置**：
```java
@ApolloConfigChangeListener
public void onChange(ConfigChangeEvent event) {
    for (String key : event.changedKeys()) {
        ConfigChange change = event.getChange(key);
        log.info("配置变更 - key: {}, old: {}, new: {}",
            key, change.getOldValue(), change.getNewValue());
        
        // 热更新处理
        if (key.equals("cache.ttl")) {
            cacheManager.updateDefaultTtl(
                Integer.parseInt(change.getNewValue())
            );
        }
    }
}
```

### 3.4 密钥管理服务

#### 3.4.1 云厂商 KMS 方案

**AWS Secrets Manager**：
```python
import boto3
from botocore.exceptions import ClientError

def get_secret(secret_name):
    client = boto3.client('secretsmanager')
    try:
        response = client.get_secret_value(SecretId=secret_name)
        return response['SecretString']
    except ClientError as e:
        logger.error(f"获取密钥失败: {e}")
        raise

# 使用示例
db_password = get_secret("prod/order-service/db-password")
```

**阿里云 KMS**：
```java
@Configuration
public class KmsConfig {
    
    @Value("${aliyun.kms.region}")
    private String region;
    
    @Bean
    public Client kmsClient() throws Exception {
        Config config = new Config()
            .setAccessKeyId(System.getenv("ALIBABA_CLOUD_ACCESS_KEY_ID"))
            .setAccessKeySecret(System.getenv("ALIBABA_CLOUD_ACCESS_KEY_SECRET"));
        return new Client(config);
    }
    
    @Bean
    public String dbPassword(Client kmsClient) throws Exception {
        GetSecretValueRequest request = new GetSecretValueRequest()
            .setSecretName("prod-order-db-password");
        GetSecretValueResponse response = kmsClient.getSecretValue(request);
        return response.getSecretData();
    }
}
```

#### 3.4.2 HashiCorp Vault 方案

**动态凭据（数据库）**：
```hcl
# Vault 策略配置
path "database/creds/order-service" {
  capabilities = ["read"]
}

# 数据库连接配置
vault write database/config/order-postgres \
    plugin_name=postgresql-database-plugin \
    allowed_roles="order-service" \
    connection_url="postgresql://{{username}}:{{password}}@postgres.internal:5432/orders" \
    username="vaultadmin" \
    password="<admin-password>"

# 角色配置（动态凭据）
vault write database/roles/order-service \
    db_name=order-postgres \
    creation_statements="CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}'; \
        GRANT SELECT, INSERT, UPDATE ON ALL TABLES IN SCHEMA public TO \"{{name}}\";" \
    default_ttl="1h" \
    max_ttl="24h"
```

**Spring Boot 集成**：
```yaml
spring:
  cloud:
    vault:
      uri: https://vault.internal:8200
      authentication: KUBERNETES
      kubernetes:
        role: order-service
        service-account-token-file: /var/run/secrets/kubernetes.io/serviceaccount/token
      
spring.datasource:
  url: jdbc:postgresql://postgres.internal:5432/orders
  username: ${vault.database.credentials.order-service.username}
  password: ${vault.database.credentials.order-service.password}
```

## 四、配置设计原则

### 4.1 DRY 原则（Don't Repeat Yourself）

**反模式示例**：
```yaml
# 不好的做法：每个服务重复配置
service-a:
  db:
    host: postgres.internal
    port: 5432
    pool:
      min: 5
      max: 20

service-b:
  db:
    host: postgres.internal  # 重复
    port: 5432               # 重复
    pool:
      min: 5                 # 重复
      max: 20                # 重复
```

**正确做法**：
```yaml
# 公共配置（platform 命名空间）
platform:
  database:
    defaults:
      host: postgres.internal
      port: 5432
      pool:
        min: 5
        max: 20

# 服务特定配置
service-a:
  db:
    database: service_a_db
    # 继承默认值，只覆盖特定项
    pool:
      max: 30  # 覆盖最大连接数

service-b:
  db:
    database: service_b_db
    # 完全继承默认值
```

### 4.2 单一职责原则

每个配置项应该只负责一个明确的职责：

```yaml
# 不好的做法：一个配置控制多个行为
feature:
  mode: aggressive  # 这到底控制什么？

# 好的做法：每个配置独立明确
features:
  caching:
    enabled: true
    strategy: write-through
  retry:
    enabled: true
    max-attempts: 3
  circuit-breaker:
    enabled: true
    threshold: 50
```

### 4.3 显式优于隐式

配置应该明确表达意图，避免魔法默认值：

```yaml
# 不好的做法：依赖框架默认值
server:
  port: 8080  # 这是默认的，但读者不知道

# 好的做法：显式声明
server:
  port: 8080  # 明确指定服务端口
  tomcat:
    threads:
      max: 200    # 明确最大线程数，而非使用默认的200
      min-spare: 10
```

### 4.4 防御性配置

为配置提供合理的默认值和边界检查：

```java
@ConfigurationProperties(prefix = "http.client")
@Data
public class HttpClientProperties {
    
    @Min(100)
    @Max(30000)
    private int connectTimeout = 5000;  // 默认5秒
    
    @Min(100)
    @Max(60000)
    private int readTimeout = 10000;      // 默认10秒
    
    @Min(1)
    @Max(10)
    private int maxRetries = 3;
    
    @DecimalMin("0.1")
    @DecimalMax("10.0")
    private double backoffMultiplier = 2.0;  // 指数退避倍数
}
```

### 4.5 配置验证策略

**启动时验证**：
```java
@Component
public class ConfigValidator implements CommandLineRunner {
    
    @Autowired
    private DatabaseProperties dbProps;
    
    @Override
    public void run(String... args) {
        // 验证数据库连接
        try (Connection conn = DriverManager.getConnection(
                dbProps.getUrl(), 
                dbProps.getUsername(), 
                dbProps.getPassword())) {
            logger.info("数据库连接验证成功");
        } catch (SQLException e) {
            throw new IllegalStateException("数据库配置无效", e);
        }
        
        // 验证外部服务可达性
        validateExternalServices();
    }
}
```

**运行时监控**：
```java
@Component
public class ConfigHealthIndicator implements HealthIndicator {
    
    @Override
    public Health health() {
        Map<String, Object> details = new HashMap<>();
        
        // 检查配置新鲜度
        long lastRefresh = configService.getLastRefreshTime();
        long staleThreshold = TimeUnit.MINUTES.toMillis(5);
        
        if (System.currentTimeMillis() - lastRefresh > staleThreshold) {
            details.put("config_freshness", "STALE");
            return Health.down()
                .withDetails(details)
                .withDetail("reason", "配置可能已过期")
                .build();
        }
        
        details.put("config_freshness", "FRESH");
        return Health.up().withDetails(details).build();
    }
}
```

## 五、配置安全实践

### 5.1 密钥管理生命周期

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   创建      │ -> │   分发      │ -> │   使用      │ -> │   轮换      │
│  Generation │    │ Distribution│    │   Usage     │    │  Rotation   │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
       │                  │                  │                  │
       ▼                  ▼                  ▼                  ▼
  - 强随机生成        - 加密传输         - 内存存储         - 定期自动
  - 长度足够          - 最小权限         - 不记录日志       - 紧急手动
  - 符合复杂度        - 访问审计         - 用完即焚         - 版本兼容
```

### 5.2 配置加密方案

**对称加密（应用层）**：
```java
@Component
public class EncryptedPropertyResolver {
    
    @Value("${encryption.key}")
    private String encryptionKey;
    
    public String resolve(String encryptedValue) {
        if (!encryptedValue.startsWith("ENC(")) {
            return encryptedValue;
        }
        
        String cipherText = encryptedValue.substring(4, encryptedValue.length() - 1);
        return decrypt(cipherText, encryptionKey);
    }
    
    private String decrypt(String cipherText, String key) {
        // 使用 AES-GCM 解密
        byte[] decoded = Base64.getDecoder().decode(cipherText);
        // ... 解密逻辑
        return new String(plainText, StandardCharsets.UTF_8);
    }
}

// 配置使用
spring:
  datasource:
    password: ENC(AbCdEfGhIjKlMnOpQrStUvWxYz123456)
```

**配置中心加密（推荐）**：
```yaml
# Apollo 加密配置
# 在 Portal 中标记为加密，Client 自动解密
mysql.password: ENC(加密后的密文)

# 或者使用密钥引用
mysql.password: ${KMS:prod/mysql/password}
```

### 5.3 配置访问控制

**基于角色的访问控制（RBAC）**：
```yaml
# Apollo 权限配置示例
permissions:
  - role: DEVELOPER
    scope: application
    permissions: [READ, MODIFY]
    environments: [DEV, TEST]
    
  - role: OPERATOR
    scope: application
    permissions: [READ, MODIFY, PUBLISH]
    environments: [STAGING, PROD]
    
  - role: AUDITOR
    scope: application
    permissions: [READ]
    environments: [DEV, TEST, STAGING, PROD]
    
  - role: ADMIN
    scope: application
    permissions: [READ, MODIFY, PUBLISH, DELETE, MANAGE_PERMISSIONS]
    environments: [DEV, TEST, STAGING, PROD]
```

**审批流程**：
```yaml
# 生产环境变更审批
approval_flow:
  prod-modification:
    require_approval: true
    approvers: [tech-lead, ops-manager]
    min_approvers: 1
    auto_publish: false
    
  prod-sensitive:  # 敏感配置（密码、密钥）
    require_approval: true
    approvers: [security-team, ops-manager]
    min_approvers: 2
    auto_publish: false
    require_reason: true
```

### 5.4 配置审计与合规

**审计日志要素**：
```json
{
  "timestamp": "2024-01-15T09:30:00Z",
  "event_type": "CONFIG_MODIFIED",
  "user": "zhangsan@company.com",
  "ip_address": "10.0.1.100",
  "application": "order-service",
  "namespace": "application",
  "key": "db.connection.timeout",
  "old_value": "5000",
  "new_value": "10000",
  "reason": "应对数据库性能波动，延长超时时间",
  "ticket_id": "OPS-2024-0115-001"
}
```

**合规检查清单**：
- [ ] 所有生产配置变更都有审批记录
- [ ] 敏感配置访问有明确授权
- [ ] 配置审计日志保留至少 1 年
- [ ] 定期审查配置权限分配
- [ ] 离职人员配置权限及时回收
- [ ] 密钥轮换周期符合安全策略

## 六、动态配置与热更新

### 6.1 热更新机制设计

**推送模式（Push）**：
```java
@Service
public class ConfigPushSubscriber {
    
    @ApolloConfigChangeListener(
        interestedKeys = {"cache.ttl", "cache.max-size"}
    )
    public void onCacheConfigChange(ConfigChangeEvent event) {
        ConfigChange ttlChange = event.getChange("cache.ttl");
        if (ttlChange != null) {
            long newTtl = Long.parseLong(ttlChange.getNewValue());
            cacheManager.updateDefaultTtl(Duration.ofSeconds(newTtl));
            logger.info("缓存 TTL 已更新为 {} 秒", newTtl);
        }
        
        ConfigChange sizeChange = event.getChange("cache.max-size");
        if (sizeChange != null) {
            int newSize = Integer.parseInt(sizeChange.getNewValue());
            cacheManager.updateMaxSize(newSize);
            logger.info("缓存最大容量已更新为 {}", newSize);
        }
    }
}
```

**拉取模式（Pull）**：
```java
@Component
public class ConfigRefreshScheduler {
    
    @Scheduled(fixedDelay = 30000)  // 30秒检查一次
    public void refreshConfig() {
        ConfigSnapshot snapshot = configClient.pullLatest();
        if (snapshot.getVersion() > currentVersion) {
            applyConfigChanges(snapshot);
            currentVersion = snapshot.getVersion();
        }
    }
}
```

### 6.2 线程安全的热更新

```java
public class ThreadSafeConfigHolder<T> {
    
    private volatile T config;
    private final ReadWriteLock lock = new ReentrantReadWriteLock();
    
    public T get() {
        // 读操作不需要加锁，volatile 保证可见性
        return config;
    }
    
    public void update(T newConfig) {
        lock.writeLock().lock();
        try {
            // 验证新配置
            validate(newConfig);
            
            // 原子更新
            this.config = newConfig;
            
            // 通知监听器
            notifyListeners(newConfig);
        } finally {
            lock.writeLock().unlock();
        }
    }
    
    private void validate(T config) {
        // 配置验证逻辑
        if (config == null) {
            throw new IllegalArgumentException("配置不能为空");
        }
    }
}
```

### 6.3 配置变更的优雅降级

```java
@Component
public class GracefulConfigTransition {
    
    public void applyRateLimitChange(RateLimitConfig newConfig) {
        RateLimiter oldLimiter = currentLimiter;
        
        try {
            // 1. 创建新的限流器
            RateLimiter newLimiter = RateLimiter.builder()
                .qps(newConfig.getQps())
                .burstCapacity(newConfig.getBurst())
                .build();
            
            // 2. 预热新限流器
            newLimiter.warmup();
            
            // 3. 原子切换
            currentLimiter = newLimiter;
            
            // 4. 优雅关闭旧限流器
            oldLimiter.shutdownGracefully(Duration.ofSeconds(30));
            
        } catch (Exception e) {
            // 回滚：保持旧配置运行
            logger.error("配置切换失败，保持原有配置", e);
            alertService.sendAlert("配置热更新失败", e);
        }
    }
}
```

## 七、配置测试策略

### 7.1 配置单元测试

```java
@SpringBootTest
@TestPropertySource(properties = {
    "http.client.connect-timeout=3000",
    "http.client.read-timeout=8000"
})
class HttpClientPropertiesTest {
    
    @Autowired
    private HttpClientProperties properties;
    
    @Test
    void shouldLoadCustomTimeoutValues() {
        assertEquals(3000, properties.getConnectTimeout());
        assertEquals(8000, properties.getReadTimeout());
    }
    
    @Test
    void shouldUseDefaultRetryValues() {
        assertEquals(3, properties.getMaxRetries());  // 默认值
        assertEquals(2.0, properties.getBackoffMultiplier(), 0.01);
    }
}
```

### 7.2 配置集成测试

```java
@SpringBootTest
@ActiveProfiles("integration-test")
class DatabaseConfigIntegrationTest {
    
    @Autowired
    private DataSource dataSource;
    
    @Test
    void shouldConnectToTestDatabase() throws SQLException {
        try (Connection conn = dataSource.getConnection()) {
            assertTrue(conn.isValid(5));
            
            DatabaseMetaData metaData = conn.getMetaData();
            assertTrue(metaData.getDatabaseProductName()
                .toLowerCase().contains("postgresql"));
        }
    }
    
    @Test
    void shouldRespectConnectionPoolLimits() {
        HikariDataSource hikari = (HikariDataSource) dataSource;
        assertEquals(5, hikari.getMinimumIdle());
        assertEquals(20, hikari.getMaximumPoolSize());
    }
}
```

### 7.3 配置契约测试

```java
// 验证配置与代码的兼容性
public class ConfigContractTest {
    
    @Test
    void shouldHaveAllRequiredConfigKeys() {
        Set<String> requiredKeys = Set.of(
            "server.port",
            "spring.datasource.url",
            "spring.datasource.username",
            "spring.datasource.password",
            "logging.level.root"
        );
        
        ConfigSchema schema = loadProductionSchema();
        
        for (String key : requiredKeys) {
            assertTrue(schema.hasKey(key), 
                "缺少必需配置项: " + key);
        }
    }
    
    @Test
    void shouldHaveValidConfigTypes() {
        ConfigSchema schema = loadProductionSchema();
        
        assertEquals("integer", schema.getType("server.port"));
        assertEquals("string", schema.getType("spring.datasource.url"));
        assertEquals("string", schema.getType("logging.level.root"));
    }
}
```

## 八、多环境配置管理

### 8.1 环境矩阵设计

```
┌─────────────────────────────────────────────────────────────────┐
│                        环境矩阵                                  │
├─────────────┬─────────────┬─────────────┬─────────────┬─────────┤
│    维度      │    本地      │    开发      │    测试      │   生产   │
├─────────────┼─────────────┼─────────────┼─────────────┼─────────┤
│ 数据隔离     │ 本地Docker   │ 共享实例    │ 独立实例    │ 主从集群 │
│ 外部依赖     │ Mock/本地    │ 沙箱环境    │ 预发布环境  │ 生产环境 │
│ 日志级别     │ DEBUG       │ DEBUG       │ INFO        │ WARN    │
│ 监控告警     │ 关闭         │ 仅错误       │ 全量        │ 全量+值班│
│ 配置来源     │ 本地文件     │ Apollo DEV  │ Apollo TEST │ Apollo  │
│             │             │             │             │ PROD    │
│ 调试功能     │ 全开         │ 全开         │ 部分开启    │ 关闭    │
│ 性能配置     │ 最小化       │ 中等         │ 接近生产    │ 生产规格 │
└─────────────┴─────────────┴─────────────┴─────────────┴─────────┘
```

### 8.2 环境配置模板

```yaml
# application.yml - 基础配置（所有环境共享）
server:
  port: 8080
  tomcat:
    threads:
      max: 200
      min-spare: 10

spring:
  application:
    name: order-service
  
  jackson:
    serialization:
      write-dates-as-timestamps: false
      write-null-map-values: false

logging:
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n"

---
# application-dev.yml - 开发环境
spring:
  config:
    activate:
      on-profile: dev
  
  datasource:
    url: jdbc:postgresql://localhost:5432/order_dev
    username: dev_user
    password: dev_password
    
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true

logging:
  level:
    root: DEBUG
    com.company.orderservice: DEBUG

features:
  mock-payment: true
  debug-endpoints: true

---
# application-test.yml - 测试环境
spring:
  config:
    activate:
      on-profile: test
  
  datasource:
    url: jdbc:postgresql://test-db.internal:5432/order_test
    username: ${TEST_DB_USER}
    password: ${TEST_DB_PASSWORD}
    
  jpa:
    hibernate:
      ddl-auto: validate

logging:
  level:
    root: INFO

features:
  mock-payment: true
  debug-endpoints: false

---
# application-prod.yml - 生产环境
spring:
  config:
    activate:
      on-profile: prod
  
  datasource:
    url: jdbc:postgresql://prod-db.internal:5432/order_prod
    username: ${DB_USER}
    password: ${DB_PASSWORD}
    hikari:
      minimum-idle: 10
      maximum-pool-size: 50
      connection-timeout: 30000
      
  jpa:
    hibernate:
      ddl-auto: none

logging:
  level:
    root: WARN
    com.company.orderservice: INFO
  
  appenders:
    - type: file
      path: /var/log/order-service/app.log
      pattern: "%d{ISO8601} [%thread] %-5level %logger{36} - %msg%n"

features:
  mock-payment: false
  debug-endpoints: false

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  metrics:
    export:
      prometheus:
        enabled: true
```

### 8.3 配置差异管理

```yaml
# 使用配置中心的环境隔离
# Apollo 命名空间设计

# application（默认命名空间）- 所有环境共享
server.port: 8080
spring.application.name: order-service

# application-dev（开发环境覆盖）
spring.datasource.url: jdbc:postgresql://localhost:5432/order_dev
logging.level.root: DEBUG

# application-test（测试环境覆盖）
spring.datasource.url: jdbc:postgresql://test-db.internal:5432/order_test
logging.level.root: INFO

# application-prod（生产环境覆盖）
spring.datasource.url: jdbc:postgresql://prod-db.internal:5432/order_prod
logging.level.root: WARN
```

## 九、配置监控与告警

### 9.1 配置健康检查

```java
@Component
public class ConfigHealthIndicators {
    
    @Component
    public static class ApolloHealthIndicator implements HealthIndicator {
        
        @Autowired
        private Config config;
        
        @Override
        public Health health() {
            if (config.getPropertyNames().isEmpty()) {
                return Health.down()
                    .withDetail("reason", "未获取到任何配置")
                    .build();
            }
            
            return Health.up()
                .withDetail("config_count", config.getPropertyNames().size())
                .withDetail("last_refresh", config.getLastRefreshTime())
                .build();
        }
    }
    
    @Component
    public static class RequiredConfigHealthIndicator implements HealthIndicator {
        
        @Value("${required.config.keys:}")
        private List<String> requiredKeys;
        
        @Autowired
        private Environment env;
        
        @Override
        public Health health() {
            List<String> missingKeys = requiredKeys.stream()
                .filter(key -> !env.containsProperty(key))
                .collect(Collectors.toList());
            
            if (!missingKeys.isEmpty()) {
                return Health.down()
                    .withDetail("missing_keys", missingKeys)
                    .build();
            }
            
            return Health.up()
                .withDetail("checked_keys", requiredKeys.size())
                .build();
        }
    }
}
```

### 9.2 配置变更告警

```java
@Component
public class ConfigChangeAlerter {
    
    @ApolloConfigChangeListener
    public void onChange(ConfigChangeEvent event) {
        for (String key : event.changedKeys()) {
            ConfigChange change = event.getChange(key);
            
            // 敏感配置变更立即告警
            if (isSensitiveKey(key)) {
                alertService.sendHighPriorityAlert(
                    "敏感配置变更",
                    String.format("配置项 %s 已被修改", key),
                    Map.of(
                        "key", key,
                        "operator", getCurrentUser(),
                        "timestamp", Instant.now()
                    )
                );
            }
            
            // 记录所有变更到审计日志
            auditService.logConfigChange(
                key, 
                change.getOldValue(), 
                change.getNewValue()
            );
        }
    }
    
    private boolean isSensitiveKey(String key) {
        return key.matches(".*(password|secret|key|token|credential).*");
    }
}
```

### 9.3 配置漂移检测

```python
# 定期检测配置漂移
import json
from datetime import datetime, timedelta

class ConfigDriftDetector:
    
    def __init__(self, apollo_client, git_client):
        self.apollo = apollo_client
        self.git = git_client
    
    def detect_drift(self, app_id, env):
        """检测代码配置与运行配置的差异"""
        
        # 获取代码中的配置模板
        code_config = self.load_config_from_code(app_id)
        
        # 获取 Apollo 中的实际配置
        runtime_config = self.apollo.get_config(app_id, env)
        
        drift_report = {
            'timestamp': datetime.now().isoformat(),
            'application': app_id,
            'environment': env,
            'differences': []
        }
        
        # 检查代码中有但运行时没有的配置
        for key in code_config:
            if key not in runtime_config:
                drift_report['differences'].append({
                    'type': 'MISSING_IN_RUNTIME',
                    'key': key,
                    'expected_value': code_config[key]
                })
        
        # 检查值差异
        for key in code_config:
            if key in runtime_config:
                if code_config[key] != runtime_config[key]:
                    drift_report['differences'].append({
                        'type': 'VALUE_MISMATCH',
                        'key': key,
                        'expected': code_config[key],
                        'actual': runtime_config[key]
                    })
        
        if drift_report['differences']:
            self.send_drift_alert(drift_report)
        
        return drift_report
```

## 十、配置管理最佳实践总结

### 10.1 配置设计 checklist

- [ ] 配置项命名遵循统一的命名规范
- [ ] 敏感配置已加密或引用密钥管理服务
- [ ] 配置有合理的默认值
- [ ] 配置变更可以在不重启服务的情况下生效（如需要）
- [ ] 配置有明确的文档说明
- [ ] 配置值有边界验证
- [ ] 不同环境的配置已正确隔离
- [ ] 配置变更需要审批流程（生产环境）

### 10.2 常见反模式

| 反模式 | 问题 | 解决方案 |
|--------|------|----------|
| 配置硬编码 | 无法灵活调整 | 外部化所有可变参数 |
| 配置过于分散 | 难以统一管理 | 使用配置中心集中管理 |
| 明文存储密钥 | 安全风险 | 使用 KMS/Vault 管理 |
| 缺少配置验证 | 启动失败或运行时错误 | 启动时验证配置有效性 |
| 配置与代码版本不匹配 | 兼容性问题 | 配置版本化，与代码一起发布 |
| 缺少配置文档 | 理解成本高 | 维护配置文档和示例 |
| 配置权限过宽 | 误操作风险 | 实施最小权限原则 |

### 10.3 演进路线图

```
阶段 1: 基础配置管理
├── 配置文件外部化
├── 环境变量支持
└── 基础文档

阶段 2: 配置中心引入
├── Apollo/Nacos 部署
├── 配置热更新
├── 权限控制
└── 审计日志

阶段 3: 高级配置能力
├── 动态配置推送
├── 灰度发布支持
├── 配置模板化
└── 自动化验证

阶段 4: 智能化配置
├── 配置推荐
├── 异常检测
├── 自动回滚
└── 成本优化建议
```

---

服务配置规范是一个持续演进的过程。随着系统规模的增长和业务复杂度的提升，配置管理策略也需要相应调整。关键在于建立适合团队规模和业务特点的配置管理体系，并在实践中不断优化完善。

