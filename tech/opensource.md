---
title: "开源项目"
path: "tech/opensource"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:11.671Z"
---
# 开源项目

开源软件和工具的使用文档与参考手册。

## 目录

- [Apache HTTP Server](#apache-http-server)
- [RabbitMQ vs Kafka](#rabbitmq-vs-kafka)
- [ElasticSearch](#elasticsearch)
- [Prometheus](#prometheus)
- [Grafana](#grafana)
- [InfluxDB](#influxdb)
- [Docker](#docker)
- [Kubernetes](#kubernetes)
- [GitLab](#gitlab)
- [Gradle](#gradle)
- [Maven](#maven)
- [Jupyter Notebook](#jupyter-notebook)
- [SSL/TLS 证书管理](#ssltls-证书管理)
- [Debian 基线配置](#debian-基线配置)
- [Grimoire](#grimoire)
- [OpenSearch](#opensearch)

---

## Apache HTTP Server

Apache HTTP Server（简称 Apache 或 httpd）是世界上最流行的 Web 服务器软件之一，由 Apache 软件基金会开发和维护。

### 核心特性

- **模块化架构**：通过动态共享对象（DSO）加载模块，灵活扩展功能
- **多处理模块（MPM）**：支持 prefork、worker、event 等多种进程模型
- **虚拟主机**：基于名称或 IP 的虚拟主机配置
- **URL 重写**：强大的 mod_rewrite 模块支持复杂路由规则
- **认证与授权**：支持 Basic、Digest、LDAP 等多种认证方式
- **SSL/TLS**：通过 mod_ssl 提供 HTTPS 支持
- **代理功能**：正向/反向代理、负载均衡

### Apache vs Debian Apache2

在 Debian/Ubuntu 系统中，Apache 软件包名为 `apache2`，配置文件结构有所不同：

| 方面 | 上游 Apache | Debian apache2 |
|------|-----------|----------------|
| 主配置 | `httpd.conf` | `apache2.conf` |
| 站点配置 | 直接编辑主配置 | `sites-available/` + `sites-enabled/` |
| 模块配置 | 直接编辑主配置 | `mods-available/` + `mods-enabled/` |
| 启动命令 | `apachectl` | `systemctl apache2` |
| 默认文档根 | `/usr/local/apache2/htdocs` | `/var/www/html` |
| 用户/组 | 编译时指定 | `www-data:www-data` |

### 常用配置示例

```apache
# 虚拟主机配置
<VirtualHost *:80>
    ServerName example.com
    DocumentRoot /var/www/example
    
    <Directory /var/www/example>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
    
    ErrorLog ${APACHE_LOG_DIR}/example_error.log
    CustomLog ${APACHE_LOG_DIR}/example_access.log combined
</VirtualHost>

# SSL 配置
<VirtualHost *:443>
    ServerName secure.example.com
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/example.crt
    SSLCertificateKeyFile /etc/ssl/private/example.key
</VirtualHost>

# 反向代理
ProxyPass /api http://backend:8080/api
ProxyPassReverse /api http://backend:8080/api
```

### 性能优化

```apache
# 启用压缩
LoadModule deflate_module modules/mod_deflate.so
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/html text/css application/javascript
</IfModule>

# 启用缓存
LoadModule expires_module modules/mod_expires.so
<IfModule mod_expires.c>
    ExpiresActive On
    ExpiresByType image/jpeg "access plus 1 month"
</IfModule>

# MPM Event 配置（推荐高并发场景）
<IfModule mpm_event_module>
    StartServers 4
    MinSpareThreads 25
    MaxSpareThreads 75
    ThreadLimit 64
    ThreadsPerChild 25
    MaxRequestWorkers 400
    MaxConnectionsPerChild 0
</IfModule>
```

---

## RabbitMQ vs Kafka

RabbitMQ 和 Apache Kafka 是两种广泛使用的消息中间件，但设计理念和适用场景有显著差异。

### 架构对比

| 特性 | RabbitMQ | Apache Kafka |
|------|----------|--------------|
| **设计模式** | 传统消息队列（MQ） | 分布式流处理平台 |
| **消息模型** | 队列（点对点）、发布/订阅 | 发布/订阅（分区日志） |
| **消息持久化** | 可选（内存/磁盘） | 强制持久化（磁盘） |
| **消息顺序** | 单队列内有序 | 分区内有序 |
| **吞吐量** | 万级/秒 | 百万级/秒 |
| **消息回溯** | 消费即删除 | 保留策略可配置 |
| **协议支持** | AMQP、MQTT、STOMP、HTTP | 自定义协议（TCP） |
| **集群模式** | 镜像队列、联邦 | 分区复制、ISR |
| **延迟消息** | 原生支持（死信交换机） | 需自行实现 |

### 适用场景

**选择 RabbitMQ 当：**
- 需要复杂路由（Topic、Headers、Direct、Fanout）
- 需要消息优先级和延迟投递
- 需要 RPC 模式（请求-响应）
- 消息量不大但需要高可靠性
- 需要多协议支持

**选择 Kafka 当：**
- 需要处理海量数据流（日志、事件、指标）
- 需要消息回溯和重放能力
- 需要实时流处理（与 Kafka Streams/Flink 集成）
- 需要高吞吐量持久化存储
- 构建事件溯源系统

### RabbitMQ 核心概念

```
Producer → Exchange → [Binding] → Queue → Consumer
```

- **Exchange**：接收消息并根据路由规则分发
  - `direct`：精确匹配 routing key
  - `topic`：模式匹配（`order.*`、`payment.#`）
  - `fanout`：广播到所有绑定队列
  - `headers`：基于消息头属性匹配
- **Queue**：消息存储容器
- **Binding**：Exchange 和 Queue 之间的关联规则
- **Dead Letter Exchange**：处理无法投递的消息

### Kafka 核心概念

```
Producer → Topic(Partition 0, Partition 1...) → Consumer Group
```

- **Topic**：消息分类，逻辑概念
- **Partition**：Topic 的物理分片，保证分区有序
- **Offset**：消息在分区中的唯一标识
- **Consumer Group**：组内消费者共同消费一个 Topic
- **Replication Factor**：副本数，保证高可用
- **ISR（In-Sync Replicas）**：同步副本集合

### 性能基准参考

| 场景 | RabbitMQ | Kafka |
|------|----------|-------|
| 单节点吞吐量 | 10K-50K msg/s | 100K-1M msg/s |
| 延迟（空载） | 1ms | 2-5ms |
| 延迟（满载） | 10-100ms | 5-20ms |
| 消息保留 | 消费后删除 | 默认 7 天，可配置 |

---

## ElasticSearch

ElasticSearch 是一个基于 Lucene 的分布式搜索和分析引擎，广泛应用于全文搜索、日志分析、指标监控等场景。

### 核心概念

- **Index**：类似数据库，是文档的集合
- **Document**：一条记录，JSON 格式
- **Mapping**：定义文档字段类型（类似 Schema）
- **Shard**：索引的分片，分布在不同节点
- **Replica**：分片的副本，提供容错和读扩展
- **Node 类型**：
  - Master：管理集群状态
  - Data：存储数据
  - Ingest：预处理文档
  - Coordinating：路由请求

### 查询 DSL 示例

```json
// 全文搜索
{
  "query": {
    "multi_match": {
      "query": "分布式系统",
      "fields": ["title^3", "content", "tags"],
      "type": "best_fields"
    }
  },
  "highlight": {
    "fields": {
      "content": {}
    }
  }
}

// 聚合分析
{
  "aggs": {
    "status_stats": {
      "terms": {
        "field": "status"
      },
      "aggs": {
        "avg_response_time": {
          "avg": {
            "field": "response_time"
          }
        }
      }
    }
  }
}
```

### 集群健康检查

```bash
# 查看集群健康状态
curl -X GET "localhost:9200/_cluster/health?pretty"

# 查看索引状态
curl -X GET "localhost:9200/_cat/indices?v"

# 查看节点信息
curl -X GET "localhost:9200/_cat/nodes?v"

# 强制合并段（维护操作）
curl -X POST "localhost:9200/my-index/_forcemerge?max_num_segments=1"
```

### 性能优化建议

1. **Mapping 优化**：
   - 明确字段类型，避免动态映射
   - 对不需要搜索的字段设置 `"index": false`
   - 对不需要聚合的字段设置 `"doc_values": false`

2. **索引策略**：
   - 按时间滚动索引（`logs-2024.01.01`）
   - 设置合理的分片数（每分片 20-50GB）
   - 使用索引模板统一配置

3. **查询优化**：
   - 使用 `filter` 上下文替代 `must`（可缓存）
   - 避免深度分页，使用 `search_after`
   - 限制返回字段 `_source`

---

## Prometheus

Prometheus 是云原生时代最流行的监控和告警工具，采用拉取（Pull）模式采集指标。

### 核心组件

- **Prometheus Server**：指标采集和存储
- **Exporter**：将第三方系统指标转换为 Prometheus 格式
- **Alertmanager**：告警路由、分组、抑制
- **Pushgateway**：支持短生命周期任务的推送

### 数据模型

```
metric_name{label1="value1", label2="value2"} value timestamp
```

- **Counter**：单调递增计数器（请求数、错误数）
- **Gauge**：可增可减的瞬时值（温度、内存使用）
- **Histogram**：采样分布（请求延迟分桶）
- **Summary**：类似 Histogram，但计算滑动时间窗口内的分位数

### PromQL 常用查询

```promql
# 瞬时向量选择器
http_requests_total{job="api", status="200"}

# 范围向量（过去5分钟）
http_requests_total[5m]

# 聚合操作
sum(rate(http_requests_total[5m])) by (job)

# 计算错误率
sum(rate(http_requests_total{status=~"5.."}[5m])) 
  / sum(rate(http_requests_total[5m]))

# 百分位数
histogram_quantile(0.99, 
  sum(rate(http_request_duration_seconds_bucket[5m])) by (le))

# 同比（与1天前比较）
http_requests_total - http_requests_total offset 1d
```

### 告警规则示例

```yaml
groups:
  - name: api_alerts
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m])) 
            / sum(rate(http_requests_total[5m])) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value | humanizePercentage }}"

      - alert: ServiceDown
        expr: up{job="api"} == 0
        for: 1m
        labels:
          severity: critical
```

### 高可用架构

```
┌─────────────┐     ┌─────────────┐
│ Prometheus  │◄────┤  Exporters  │
│  (Primary)  │     │  (Node, App)│
└──────┬──────┘     └─────────────┘
       │
       ▼
┌─────────────┐     ┌─────────────┐
│  Thanos/    │────►│  Grafana    │
│ Cortex      │     │  (可视化)    │
│ (长期存储)   │     └─────────────┘
└─────────────┘
```

---

## Grafana

Grafana 是开源的可视化和分析平台，支持多种数据源，是监控系统的标准可视化层。

### 支持的数据源

| 数据源 | 适用场景 |
|--------|----------|
| Prometheus | 指标监控 |
| ElasticSearch | 日志分析 |
| InfluxDB | 时序数据 |
| MySQL/PostgreSQL | 业务数据 |
| Loki | 日志聚合 |
| Jaeger/Tempo | 链路追踪 |

### 面板类型选择

- **Time Series**：时序数据，支持多 Y 轴、告警阈值线
- **Stat**：单值展示，带颜色阈值
- **Gauge**：仪表盘样式
- **Table**：表格数据，支持排序、筛选
- **Heatmap**：热力图，展示分布密度
- **Logs**：日志流，支持高亮和过滤
- **Node Graph**：拓扑图，展示服务依赖

### 变量与模板

```sql
-- 数据源变量
$prometheus

-- 查询变量（动态下拉）
label_values(kube_pod_info, namespace)

-- 级联变量
label_values(kube_pod_info{namespace="$namespace"}, pod)

-- 在查询中使用
sum(rate(container_cpu_usage_seconds_total{namespace="$namespace", pod="$pod"}[5m]))
```

### 告警配置

Grafana 8.0+ 引入统一告警系统：

```yaml
# 告警规则（Provisioning）
apiVersion: 1
contactPoints:
  - orgId: 1
    name: 'slack-alerts'
    receivers:
      - uid: 'slack'
        type: slack
        settings:
          url: 'https://hooks.slack.com/...'

policies:
  - orgId: 1
    receiver: 'slack-alerts'
    group_by: ['alertname', 'grafana_folder', 'job']
```

---

## InfluxDB

InfluxDB 是专为时序数据设计的数据库，在 IoT、监控、金融等领域广泛应用。

### 版本差异

| 特性 | InfluxDB 1.x | InfluxDB 2.x/3.x |
|------|-------------|------------------|
| 查询语言 | InfluxQL | Flux / InfluxQL |
| 集成 | TICK Stack | 内置 UI、任务、告警 |
| 存储引擎 | TSM | IOx (Apache Arrow) |
| 性能 | 百万级写入/秒 | 千万级写入/秒 |

### InfluxQL 示例

```sql
-- 基本查询
SELECT mean("value") FROM "temperature" 
WHERE "location" = 'room1' 
AND time > now() - 1h 
GROUP BY time(5m)

-- 连续查询（降采样）
CREATE CONTINUOUS QUERY "cq_5m" ON "mydb"
BEGIN
  SELECT mean("value") INTO "mydb"."rp_5m"."temperature"
  FROM "mydb"."autogen"."temperature"
  GROUP BY time(5m)
END

-- 保留策略
CREATE RETENTION POLICY "rp_7d" ON "mydb" 
DURATION 7d REPLICATION 1 DEFAULT
```

### 与 Prometheus 对比

| 场景 | InfluxDB | Prometheus |
|------|----------|------------|
| 长期存储 | ✅ 内置 | 需 Thanos/Cortex |
| 高基数数据 | ✅ 支持标签 | 基数过高影响性能 |
| 告警能力 | ✅ 内置 Kapacitor | 需 Alertmanager |
| 生态集成 | TICK Stack | Kubernetes 原生 |
| 查询灵活性 | InfluxQL/Flux | PromQL |

---

## Docker

Docker 是容器化技术的标准，实现了应用及其依赖的打包和隔离运行。

### 核心概念

- **Image**：只读模板，分层存储（UnionFS）
- **Container**：镜像的运行实例
- **Volume**：持久化数据存储
- **Network**：容器间通信（bridge、host、overlay）
- **Dockerfile**：镜像构建脚本

### Dockerfile 最佳实践

```dockerfile
# 使用多阶段构建减小镜像
FROM golang:1.21 AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o server

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/server .
CMD ["./server"]

# 安全实践
USER nonroot
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost:8080/health || exit 1
```

### Docker Compose 编排

```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - DB_HOST=db
    depends_on:
      db:
        condition: service_healthy
    deploy:
      replicas: 2
      resources:
        limits:
          cpus: '0.5'
          memory: 512M

  db:
    image: postgres:15-alpine
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  pgdata:
```

### 安全基线

1. **镜像安全**：
   - 使用官方基础镜像或 distroless
   - 定期扫描漏洞（`docker scan` 或 Trivy）
   - 最小化镜像层数

2. **运行时安全**：
   - 不以 root 运行容器
   - 限制容器资源（CPU/内存）
   - 使用只读文件系统 `--read-only`
   - 禁用特权模式 `--privileged=false`

3. **网络安全**：
   - 默认使用 bridge 网络
   - 暴露最小端口
   - 使用 TLS 加密通信

---

## Kubernetes

Kubernetes（K8s）是容器编排平台的事实标准，提供自动化部署、扩展和管理容器化应用的能力。

### 核心资源对象

| 资源 | 用途 |
|------|------|
| Pod | 最小部署单元，包含一个或多个容器 |
| Deployment | 声明式管理 Pod 副本 |
| StatefulSet | 有状态应用（数据库、消息队列） |
| DaemonSet | 每个节点运行一个 Pod（日志采集、监控） |
| Service | 服务发现和负载均衡 |
| Ingress | HTTP/HTTPS 路由 |
| ConfigMap/Secret | 配置和敏感数据管理 |
| PersistentVolume | 持久化存储 |

### kubectl 常用命令

```bash
# 资源管理
kubectl get pods -o wide --all-namespaces
kubectl describe pod <pod-name>
kubectl logs <pod-name> --previous  # 查看崩溃前日志
kubectl exec -it <pod-name> -- /bin/sh

# 调试
kubectl port-forward svc/my-service 8080:80
kubectl top pod --sort-by=cpu
kubectl debug <pod-name> -it --image=busybox --target=my-app

# 高级操作
kubectl apply -f manifest.yaml --dry-run=client
kubectl rollout status deployment/my-app
kubectl rollout undo deployment/my-app
kubectl scale deployment my-app --replicas=5

# 资源配额
kubectl get resourcequota -n my-namespace
kubectl top node
```

### Helm 包管理

```bash
# 添加仓库
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# 安装 Chart
helm install my-release bitnami/postgresql \
  --set auth.postgresPassword=secret \
  --set persistence.size=10Gi

# 自定义 values
helm upgrade my-release bitnami/postgresql -f custom-values.yaml

# 模板调试
helm template my-release ./my-chart --debug
```

---

## GitLab

GitLab 是完整的 DevOps 平台，提供代码托管、CI/CD、项目管理等功能。

### CI/CD 核心概念

- **Pipeline**：完整的 CI/CD 流程
- **Stage**：Pipeline 的阶段（build、test、deploy）
- **Job**：Stage 中的具体任务
- **Runner**：执行 Job 的代理

### .gitlab-ci.yml 示例

```yaml
stages:
  - build
  - test
  - deploy

variables:
  DOCKER_REGISTRY: registry.gitlab.com
  IMAGE_TAG: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA

build:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker build -t $IMAGE_TAG .
    - docker push $IMAGE_TAG
  only:
    - main

test:
  stage: test
  image: $IMAGE_TAG
  script:
    - pytest --cov=app --cov-report=xml
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage.xml

deploy:
  stage: deploy
  image: bitnami/kubectl:latest
  script:
    - kubectl set image deployment/app app=$IMAGE_TAG
  environment:
    name: production
    url: https://app.example.com
  only:
    - main
```

### API 使用

```bash
# 获取项目信息
curl -H "PRIVATE-TOKEN: <token>" \
  "https://gitlab.example.com/api/v4/projects/42"

# 创建合并请求
curl -X POST -H "PRIVATE-TOKEN: <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "source_branch": "feature/new-api",
    "target_branch": "main",
    "title": "Add new API endpoint",
    "description": "Implements user authentication"
  }' \
  "https://gitlab.example.com/api/v4/projects/42/merge_requests"
```

---

## Gradle

Gradle 是现代化的构建工具，采用基于 Groovy/Kotlin DSL 的配置方式，支持增量构建和构建缓存。

### 核心概念

- **Project**：构建的基本单元
- **Task**：可执行的操作（编译、测试、打包）
- **Plugin**：扩展构建功能
- **Dependency**：外部依赖管理
- **Configuration**：依赖配置（implementation、testImplementation）

### build.gradle.kts 示例

```kotlin
plugins {
    java
    application
    id("org.springframework.boot") version "3.2.0"
    id("io.spring.dependency-management") version "1.1.4"
}

group = "com.example"
version = "1.0.0"

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    
    runtimeOnly("org.postgresql:postgresql")
    
    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testImplementation("org.testcontainers:junit-jupiter:1.19.0")
    testImplementation("org.testcontainers:postgresql:1.19.0")
}

tasks.test {
    useJUnitPlatform()
    testLogging {
        events("passed", "skipped", "failed")
    }
}

// 自定义任务
tasks.register<Zip>("packageDist") {
    from(tasks.bootJar)
    from("src/main/resources/config")
    archiveFileName.set("${project.name}-${version}.zip")
}
```

### 性能优化

```bash
# 启用构建缓存
gradle build --build-cache

# 并行构建
gradle build --parallel

# 配置守护进程
org.gradle.daemon=true
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configureondemand=true
```

---

## Maven

Maven 是 Java 项目的主流构建工具，采用声明式配置和约定优于配置的理念。

### 核心概念

- **POM（Project Object Model）**：项目配置中心文件
- **Lifecycle**：构建生命周期（clean、default、site）
- **Phase**：生命周期阶段（compile、test、package）
- **Goal**：插件的具体任务
- **Repository**：依赖仓库（本地、中央、私有）

### pom.xml 示例

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>my-service</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <version>3.2.0</version>
        </dependency>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.10.0</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <version>3.2.0</version>
            </plugin>
            <plugin>
                <groupId>org.jacoco</groupId>
                <artifactId>jacoco-maven-plugin</artifactId>
                <version>0.8.11</version>
                <executions>
                    <execution>
                        <goals>
                            <goal>prepare-agent</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>report</id>
                        <phase>test</phase>
                        <goals>
                            <goal>report</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

### 多模块项目

```xml
<!-- 父 POM -->
<modules>
    <module>common</module>
    <module>service-api</module>
    <module>service-impl</module>
</modules>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.example</groupId>
            <artifactId>common</artifactId>
            <version>${project.version}</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

---

## Jupyter Notebook

Jupyter Notebook 是交互式计算环境，支持代码、文档、可视化的混合编排。

### 核心特性

- **交互式执行**：逐 Cell 运行，即时查看结果
- **多语言支持**：通过 Kernel 支持 Python、R、Julia、Scala 等
- **富媒体展示**：内嵌图表、图片、视频、LaTeX 公式
- **文档化**：Markdown 单元格编写说明文档
- **可复现**：保存完整执行状态和输出

### 魔法命令

```python
# 性能分析
%timeit sum(range(10000))

# 内存分析
%memit large_operation()

# 加载外部代码
%load script.py

# 环境信息
%env
%pwd
%ls

# 调试
%debug
%pdb on
```

### 最佳实践

1. **代码组织**：
   - 使用函数封装重复逻辑
   - 将工具函数提取到独立模块
   - 使用 `%run utils.py` 加载

2. **版本控制**：
   - 使用 Jupytext 将 `.ipynb` 转换为 `.py` 或 `.md`
   - 清理输出后提交：`jupyter nbconvert --clear-output`
   - 使用 nbstripout 钩子自动清理

3. **生产化**：
   - 使用 Papermill 参数化执行
   - 转换为脚本：`jupyter nbconvert --to script`
   - 使用 Voilà 部署为 Dashboard

---

## SSL/TLS 证书管理

SSL/TLS 证书是 HTTPS 通信的基础，正确管理证书对安全至关重要。

### 证书类型

| 类型 | 验证级别 | 适用场景 |
|------|----------|----------|
| DV（域名验证） | 低 | 个人网站、博客 |
| OV（组织验证） | 中 | 企业官网 |
| EV（扩展验证） | 高 | 金融、电商 |
| Wildcard | - | 同一域名下所有子域 |
| SAN（多域名） | - | 多个不同域名 |

### Let's Encrypt 自动化

```bash
# 使用 Certbot
sudo certbot certonly --standalone -d example.com -d www.example.com

# 自动续期（systemd timer）
sudo systemctl enable certbot.timer
sudo systemctl start certbot.timer

# Nginx 集成
sudo certbot --nginx -d example.com
```

### 证书格式转换

```bash
# PEM to PFX
openssl pkcs12 -export -out cert.pfx \
  -inkey private.key -in certificate.crt -certfile ca.crt

# PFX to PEM
openssl pkcs12 -in cert.pfx -out cert.pem -nodes

# 查看证书信息
openssl x509 -in certificate.crt -text -noout
openssl s_client -connect example.com:443 -servername example.com
```

### 安全基线

1. **协议版本**：禁用 SSLv2/v3、TLS 1.0/1.1，仅启用 TLS 1.2+
2. **密码套件**：优先使用 ECDHE + AES-GCM，禁用 RC4、DES
3. **HSTS**：启用 HTTP Strict Transport Security
4. **证书透明度**：监控 CT Logs 发现伪造证书
5. **自动化**：使用 ACME 协议自动续期，避免过期

---

## Debian 基线配置

Debian 系统安全基线是服务器部署的基础要求。

### 初始配置清单

```bash
# 1. 系统更新
sudo apt update && sudo apt upgrade -y
sudo apt install -y unattended-upgrades

# 2. 时区配置
sudo timedatectl set-timezone Asia/Shanghai
sudo apt install -y ntp

# 3. 防火墙
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable

# 4. SSH 加固
sudo sed -i 's/#PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
sudo sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo sed -i 's/#MaxAuthTries 6/MaxAuthTries 3/' /etc/ssh/sshd_config
sudo systemctl restart sshd

# 5.  fail2ban
sudo apt install -y fail2ban
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
sudo systemctl enable fail2ban

# 6. 日志审计
sudo apt install -y auditd
sudo auditctl -w /etc/passwd -p wa -k identity_changes
```

### 磁盘管理

```bash
# LVM 基础操作
sudo pvcreate /dev/sdb
sudo vgcreate vg_data /dev/sdb
sudo lvcreate -L 100G -n lv_app vg_data
sudo mkfs.ext4 /dev/vg_data/lv_app

# 挂载配置
sudo mkdir /app
sudo mount /dev/vg_data/lv_app /app
echo '/dev/vg_data/lv_app /app ext4 defaults 0 2' | sudo tee -a /etc/fstab

# 磁盘监控
df -h
lsblk
sudo lvs
sudo vgs
```

---

## Grimoire

Grimoire 是开源项目健康度分析平台，基于 CHAOSS 指标评估社区和项目状态。

### 核心指标

| 类别 | 指标 | 说明 |
|------|------|------|
| **代码开发** | 提交频率 | 代码变更活跃度 |
| | 代码审查 | PR/MR 审查参与度 |
| **问题处理** | 问题响应时间 | Bug/Feature 处理效率 |
| | 问题解决率 | 关闭/创建比率 |
| **社区** | 贡献者多样性 | 新/老贡献者比例 |
| |  elephant factor | 50% 贡献由多少开发者完成 |
| **治理** | 决策透明度 | 公开讨论比例 |

### 数据源集成

```yaml
# projects.json
{
  "projects": {
    "my-project": {
      "git": ["https://github.com/org/repo.git"],
      "github": ["https://github.com/org/repo"],
      "gitlab:issue": ["https://gitlab.com/org/repo"]
    }
  }
}
```

### 可视化面板

GrimoireLab 提供 Kibana 预配置面板：
- **Overview**：项目整体健康度
- **Git**：代码提交、贡献者分析
- **GitHub Issues/PR**：问题处理效率
- **Community**：贡献者增长、留存

---

## OpenSearch

OpenSearch 是 ElasticSearch 的开源分支，由 AWS 主导维护，保持完全开源协议。

### 与 ElasticSearch 差异

| 方面 | OpenSearch | ElasticSearch 7.x+ |
|------|-----------|-------------------|
| 许可证 | Apache 2.0 | SSPL/Elastic |
| 安全功能 | 开源内置 | X-Pack 商业版 |
| 告警 | 开源内置 | Watcher 商业版 |
| 机器学习 | 开源插件 | X-Pack ML 商业版 |
| 兼容性 | 兼容 ES 7.10 | 后续版本不兼容 |

### 部署模式

```yaml
# docker-compose.yml
version: '3'
services:
  opensearch:
    image: opensearchproject/opensearch:2.11.0
    environment:
      - discovery.type=single-node
      - plugins.security.disabled=true  # 开发环境禁用安全
      - "OPENSEARCH_JAVA_OPTS=-Xms512m -Xmx512m"
    ports:
      - 9200:9200
    volumes:
      - opensearch-data:/usr/share/opensearch/data

  dashboards:
    image: opensearchproject/opensearch-dashboards:2.11.0
    ports:
      - 5601:5601
    environment:
      - 'OPENSEARCH_HOSTS=["http://opensearch:9200"]'

volumes:
  opensearch-data:
```

---

## 选型决策矩阵

| 需求场景 | 推荐方案 | 备选方案 |
|----------|----------|----------|
| Web 服务器 | Nginx | Apache |
| 消息队列（低延迟） | RabbitMQ | NATS |
| 消息队列（高吞吐） | Kafka | Pulsar |
| 搜索引擎 | ElasticSearch | OpenSearch |
| 日志分析 | ELK/EFK | Loki + Grafana |
| 指标监控 | Prometheus + Grafana | InfluxDB + Grafana |
| 容器编排 | Kubernetes | Docker Swarm |
| CI/CD | GitLab CI | GitHub Actions |
| Java 构建 | Maven | Gradle |
| 数据科学 | Jupyter + Python | RStudio |
| 证书管理 | Let's Encrypt | 商业 CA |

---

## 参考资源

- [Apache HTTP Server 文档](https://httpd.apache.org/docs/)
- [RabbitMQ 官方文档](https://www.rabbitmq.com/documentation.html)
- [Apache Kafka 文档](https://kafka.apache.org/documentation/)
- [ElasticSearch 指南](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- [Prometheus 文档](https://prometheus.io/docs/)
- [Grafana 文档](https://grafana.com/docs/)
- [Docker 文档](https://docs.docker.com/)
- [Kubernetes 文档](https://kubernetes.io/docs/)
- [GitLab CI/CD 文档](https://docs.gitlab.com/ee/ci/)
- [Gradle 用户指南](https://docs.gradle.org/current/userguide/userguide.html)
- [Maven 文档](https://maven.apache.org/guides/)
- [Jupyter 文档](https://docs.jupyter.org/)
- [OpenSearch 文档](https://opensearch.org/docs/)

