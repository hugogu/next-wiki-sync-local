---
title: "ElasticSearch参考"
path: "tech/man/elasticsearch"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:13.868Z"
---
# ElasticSearch 完全参考手册

> 本文档覆盖 ElasticSearch 核心概念、查询语法、聚合分析、集群运维及性能调优，适用于开发工程师、SRE 及数据分析师日常查阅。

---

## 目录

1. [ElasticSearch 核心概念](#1-elasticsearch-核心概念)
2. [索引与映射管理](#2-索引与映射管理)
3. [基础查询 DSL](#3-基础查询-dsl)
4. [聚合分析（Aggregations）](#4-聚合分析aggregations)
5. [高级查询技巧](#5-高级查询技巧)
6. [集群运维与监控](#6-集群运维与监控)
7. [性能调优实践](#7-性能调优实践)
8. [常见问题与踩坑记录](#8-常见问题与踩坑记录)

---

## 1. ElasticSearch 核心概念

### 1.1 架构概览

ElasticSearch（简称 ES）是一个基于 Apache Lucene 构建的分布式搜索与分析引擎，其核心设计目标包括：

- **近实时搜索（Near Real-Time）**：文档索引后 1 秒内即可被搜索到
- **分布式与高可用**：自动分片（Shard）与副本（Replica）机制
- **Schema-Free**：支持动态映射，同时允许精确控制字段类型
- **RESTful API**：完整的 HTTP JSON 接口，易于集成

| 核心术语 | 类比（关系型数据库） | 说明 |
|---------|-------------------|------|
| Index | Database | 逻辑命名空间，包含一组相似文档 |
| Type | Table | ES 7.x 后已废弃，一个 Index 仅一个 `_doc` |
| Document | Row | 一条 JSON 记录，搜索的最小单元 |
| Field | Column | 文档中的键值对 |
| Mapping | Schema | 定义字段类型、分词器、是否索引等 |
| Shard | Partition | 物理分片，Index 的数据子集 |
| Replica | Replica Set | Shard 的副本，提供读扩展与故障恢复 |

### 1.2 倒排索引原理

ES 的核心搜索效率来源于**倒排索引（Inverted Index）**：

```
文档集合：
  Doc1: "ElasticSearch is powerful"
  Doc2: "ElasticSearch is fast"
  Doc3: "Lucene powers ElasticSearch"

倒排索引：
  elasticsearch -> [Doc1, Doc2, Doc3]
  powerful      -> [Doc1]
  fast          -> [Doc2]
  lucene        -> [Doc3]
  powers        -> [Doc3]
```

**关键机制**：
- **分词（Analysis）**：将文本拆分为 Term，经过小写化、去停用词等处理
- **Term Dictionary + Posting List**：Term 到文档 ID 列表的映射
- **FST（Finite State Transducer）**：压缩 Term Dictionary，加速前缀匹配

### 1.3 分布式架构要点

```
┌─────────────────────────────────────────┐
│              Cluster                      │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐   │
│  │ Node 1  │  │ Node 2  │  │ Node 3  │   │
│  │ [P0,R1] │  │ [P1,R0] │  │ [P2,R0]│   │
│  └─────────┘  └─────────┘  └─────────┘   │
└─────────────────────────────────────────┘

P = Primary Shard, R = Replica Shard
```

**分片分配策略**：
- 主分片数在索引创建时确定，**不可动态修改**（需 Reindex）
- 副本分片数可随时调整，用于水平扩展读性能
- 默认 5 主分片 + 1 副本（ES 7.x 后改为 1 主 + 1 副本）

---

## 2. 索引与映射管理

### 2.1 创建索引与映射

```json
PUT /products
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1,
    "analysis": {
      "analyzer": {
        "custom_ik": {
          "tokenizer": "ik_max_word",
          "filter": ["lowercase"]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "name": {
        "type": "text",
        "analyzer": "custom_ik",
        "fields": {
          "keyword": {
            "type": "keyword",
            "ignore_above": 256
          }
        }
      },
      "price": {
        "type": "float"
      },
      "category": {
        "type": "keyword"
      },
      "created_at": {
        "type": "date",
        "format": "yyyy-MM-dd HH:mm:ss||epoch_millis"
      },
      "tags": {
        "type": "keyword"
      }
    }
  }
}
```

**关键设计原则**：
- **Text vs Keyword**：`text` 用于全文搜索（会被分词），`keyword` 用于精确匹配、排序、聚合
- **多字段（Multi-Field）**：同一字段同时支持全文搜索和精确过滤，如 `name` 和 `name.keyword`
- **动态模板**：控制未预定义字段的自动映射行为，防止字段爆炸

### 2.2 索引生命周期管理（ILM）

```json
PUT _ilm/policy/logs_policy
{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "rollover": {
            "max_size": "50GB",
            "max_age": "30d"
          }
        }
      },
      "warm": {
        "min_age": "7d",
        "actions": {
          "shrink": {
            "number_of_shards": 1
          },
          "forcemerge": {
            "max_num_segments": 1
          }
        }
      },
      "cold": {
        "min_age": "30d",
        "actions": {
          "freeze": {}
        }
      },
      "delete": {
        "min_age": "90d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

---

## 3. 基础查询 DSL

### 3.1 URI 搜索（简单场景）

```
GET /git/_search?q=author_name:"Hugo Gu"
```

URI 搜索适合快速调试，但功能有限，生产环境推荐使用 Request Body 查询。

### 3.2 Request Body 查询

```json
GET /git/_search
{
  "size": 0,
  "query": {
    "term": {
      "author_name": "Hugo Gu"
    }
  },
  "aggregations": {
    "avg_files": {
      "avg": {
        "field": "files"
      }
    }
  }
}
```

### 3.3 常用查询类型速查

| 查询类型 | 用途 | 示例 |
|---------|------|------|
| `match` | 全文搜索，会分词 | `{ "match": { "title": "elasticsearch" } }` |
| `term` | 精确匹配，不分词 | `{ "term": { "status": "published" } }` |
| `range` | 范围查询 | `{ "range": { "age": { "gte": 18, "lte": 60 } } }` |
| `bool` | 组合查询 | `must`, `should`, `must_not`, `filter` |
| `wildcard` | 通配符 | `{ "wildcard": { "name": "elasti*" } }` |
| `prefix` | 前缀匹配 | `{ "prefix": { "name": "elas" } }` |
| `exists` | 字段存在性 | `{ "exists": { "field": "email" } }` |

### 3.4 Bool 查询详解

```json
{
  "query": {
    "bool": {
      "must": [
        { "match": { "title": "elasticsearch" } },
        { "range": { "date": { "gte": "2024-01-01" } } }
      ],
      "should": [
        { "match": { "tag": "tutorial" } },
        { "match": { "tag": "guide" } }
      ],
      "must_not": [
        { "match": { "status": "deleted" } }
      ],
      "filter": [
        { "term": { "category": "tech" } }
      ]
    }
  }
}
```

**关键区别**：
- `must` / `should` / `must_not`：参与相关性评分（_score）
- `filter`：不评分，结果被缓存，**性能更高**，适合精确过滤条件

---

## 4. 聚合分析（Aggregations）

聚合是 ES 最强大的功能之一，支持从简单统计到复杂数据分析。

### 4.1 聚合类型概览

| 类型 | 用途 | 示例 |
|------|------|------|
| `metric` | 数值计算 | `avg`, `sum`, `max`, `min`, `stats`, `cardinality` |
| `bucket` | 分组统计 | `terms`, `date_histogram`, `range`, `filters` |
| `pipeline` | 基于聚合结果再计算 | `derivative`, `moving_avg`, `bucket_selector` |

### 4.2 完整聚合查询示例

以下是一个生产级聚合查询，用于分析代码仓库的提交趋势（源自原内容中的 GrimoireLab 场景）：

```json
GET /git/_search
{
  "aggs": {
    "commits_over_time": {
      "date_histogram": {
        "field": "grimoire_creation_date",
        "calendar_interval": "30d",
        "time_zone": "Asia/Shanghai",
        "min_doc_count": 1
      },
      "aggs": {
        "unique_authors": {
          "cardinality": {
            "field": "author_uuid",
            "precision_threshold": 3000
          }
        },
        "total_lines_added": {
          "sum": {
            "field": "lines_added"
          }
        },
        "total_lines_removed": {
          "sum": {
            "field": "lines_removed"
          }
        }
      }
    }
  },
  "size": 0,
  "query": {
    "bool": {
      "must": [
        {
          "query_string": {
            "query": "*",
            "analyze_wildcard": true,
            "default_field": "*"
          }
        },
        {
          "range": {
            "grimoire_creation_date": {
              "gte": "2016-03-06",
              "lte": "2023-03-06",
              "format": "epoch_millis"
            }
          }
        }
      ]
    }
  },
  "timeout": "30000ms"
}
```

### 4.3 聚合结果解析

```json
{
  "aggregations": {
    "commits_over_time": {
      "buckets": [
        {
          "key_as_string": "2023-01-01",
          "key": 1672531200000,
          "doc_count": 150,
          "unique_authors": {
            "value": 12
          },
          "total_lines_added": {
            "value": 45000
          },
          "total_lines_removed": {
            "value": 12000
          }
        }
      ]
    }
  }
}
```

### 4.4 嵌套聚合与 Pipeline 聚合

```json
{
  "aggs": {
    "by_category": {
      "terms": {
        "field": "category"
      },
      "aggs": {
        "avg_price": {
          "avg": {
            "field": "price"
          }
        },
        "price_stats": {
          "stats": {
            "field": "price"
          }
        },
        "moving_avg_price": {
          "moving_avg": {
            "buckets_path": "avg_price",
            "window": 5,
            "model": "linear"
          }
        }
      }
    }
  }
}
```

---

## 5. 高级查询技巧

### 5.1 Script Fields（脚本字段）

当需要动态计算字段值时使用，支持 Painless 脚本语言：

```json
{
  "script_fields": {
    "inverted_lines_removed": {
      "script": {
        "source": "return doc['lines_removed'].value * -1",
        "lang": "painless"
      }
    },
    "contribution_ratio": {
      "script": {
        "source": """
          double added = doc['lines_added'].value;
          double removed = doc['lines_removed'].value;
          if (removed == 0) return added;
          return added / removed;
        """,
        "lang": "painless"
      }
    }
  }
}
```

**Painless 脚本注意事项**：
- 默认沙箱环境，无法访问文件系统或网络
- 数组访问使用 `doc['field']` 返回的是 `List`，需用 `.value` 获取单值
- 复杂计算建议预处理入库，避免运行时脚本开销

### 5.2 DocValue Fields

用于格式化返回日期字段，避免默认的 epoch_millis 格式：

```json
{
  "docvalue_fields": [
    {
      "field": "author_date",
      "format": "yyyy-MM-dd HH:mm:ss"
    },
    {
      "field": "commit_date",
      "format": "date_time"
    }
  ]
}
```

### 5.3 高亮搜索

```json
{
  "query": {
    "match": {
      "content": "elasticsearch"
    }
  },
  "highlight": {
    "fields": {
      "content": {
        "fragment_size": 150,
        "number_of_fragments": 3,
        "pre_tags": ["<mark>"],
        "post_tags": ["</mark>"]
      }
    }
  }
}
```

### 5.4 搜索模板（Search Template）

将常用查询参数化，便于复用：

```json
POST _scripts/author_search
{
  "script": {
    "lang": "mustache",
    "source": {
      "query": {
        "bool": {
          "must": [
            { "term": { "author_name": "{{author_name}}" } },
            { "range": { "grimoire_creation_date": { "gte": "{{start_date}}", "lte": "{{end_date}}" } } }
          ]
        }
      }
    }
  }
}

GET /git/_search/template
{
  "id": "author_search",
  "params": {
    "author_name": "Hugo Gu",
    "start_date": "2023-01-01",
    "end_date": "2023-12-31"
  }
}
```

---

## 6. 集群运维与监控

### 6.1 集群健康检查

```bash
# 集群健康状态
GET _cluster/health

# 节点列表与资源使用
GET _cat/nodes?v

# 分片分配情况
GET _cat/shards?v

# 索引统计
GET _cat/indices?v

# 集群统计
GET _cluster/stats
```

### 6.2 常用 CAT API

| API | 用途 |
|-----|------|
| `GET _cat/health` | 集群健康（green/yellow/red） |
| `GET _cat/nodes` | 节点信息、负载、内存 |
| `GET _cat/indices` | 索引列表、文档数、存储大小 |
| `GET _cat/shards` | 分片分配、 relocating 状态 |
| `GET _cat/segments` | 段信息，用于 force merge 决策 |
| `GET _cat/pending_tasks` | 主节点待处理任务 |
| `GET _cat/thread_pool` | 线程池状态，发现拒绝请求 |

### 6.3 集群配置管理

```json
# 动态调整副本数
PUT /my_index/_settings
{
  "number_of_replicas": 2
}

# 集群级设置
PUT _cluster/settings
{
  "transient": {
    "cluster.routing.allocation.disk.watermark.low": "85%",
    "cluster.routing.allocation.disk.watermark.high": "90%"
  }
}
```

---

## 7. 性能调优实践

### 7.1 写入优化

| 策略 | 配置 | 效果 |
|------|------|------|
| 批量写入 | `bulk` API，每批 5-15MB | 减少网络往返 |
| 刷新间隔 | `index.refresh_interval: "30s"` | 降低刷新频率，提升吞吐 |
| 副本数 | 写入时设为 0，完成后恢复 | 减少复制开销 |
| 禁用 _all | `"index.query.default_field": "*"` | 避免 _all 字段索引开销 |
| 使用自增 ID | 避免随机 ID 导致的频繁分段 | 减少合并压力 |

```json
PUT /logs/_settings
{
  "index": {
    "refresh_interval": "30s",
    "number_of_replicas": 0,
    "translog.durability": "async"
  }
}
```

### 7.2 查询优化

| 策略 | 说明 |
|------|------|
| 使用 `filter` 替代 `must` | 不评分 + 缓存 = 更快 |
| 避免深度分页 | `from: 10000` 性能极差，使用 `search_after` |
| 控制返回字段 | `_source: ["title", "date"]` 减少 IO |
| 预加载 Fielddata | 对聚合字段启用 `eager_global_ordinals` |
| 使用 Routing | 按用户 ID 路由，减少查询分片数 |

### 7.3 深度分页解决方案

```json
// 首次查询
GET /products/_search
{
  "size": 100,
  "query": { "match_all": {} },
  "sort": [
    { "price": "asc" },
    { "_id": "asc" }
  ]
}

// 后续查询使用 search_after
GET /products/_search
{
  "size": 100,
  "query": { "match_all": {} },
  "search_after": [29.99, "product_12345"],
  "sort": [
    { "price": "asc" },
    { "_id": "asc" }
  ]
}
```

---

## 8. 常见问题与踩坑记录

### 8.1 字段类型冲突

**问题**：同一索引中，某字段在不同文档中被推断为 `text` 和 `long`，导致后续写入失败。

**解决**：
```json
PUT /my_index
{
  "mappings": {
    "dynamic": "strict",
    "properties": {
      "count": { "type": "integer" }
    }
  }
}
```

或使用动态模板：
```json
{
  "mappings": {
    "dynamic_templates": [
      {
        "strings_as_keywords": {
          "match_mapping_type": "string",
          "mapping": {
            "type": "keyword",
            "ignore_above": 256
          }
        }
      }
    ]
  }
}
```

### 8.2 分片数量不合理

**问题**：索引只有 1 个主分片，数据量增大后无法水平扩展。

**解决**：
- 预估数据量：每分片 20-50GB 为宜
- 使用 Split API（ES 6.x+）或 Reindex API 调整分片数
- 时间序列数据按时间滚动索引（ILM + Rollover）

### 8.3 内存溢出（OOM）

**常见原因**：
- 聚合字段基数过高（如按用户 ID 聚合，用户量百万级）
- Fielddata 加载过大文本字段
- 深度聚合嵌套层级过多

**解决**：
- 使用 `cardinality` 的 `precision_threshold` 控制精度
- 对高基数字段使用 `keyword` 而非 `text`
- 限制 `indices.fielddata.cache.size: "30%"`

### 8.4 脑裂（Split-Brain）

**问题**：网络分区导致多个节点认为自己是 Master。

**解决**：
```yaml
# elasticsearch.yml
discovery.zen.minimum_master_nodes: 2  # ES 6.x
# 或 ES 7.x+ 使用：
cluster.initial_master_nodes: ["node-1", "node-2", "node-3"]
```

### 8.5 写入拒绝（Bulk Rejections）

**诊断**：
```bash
GET _cat/thread_pool/write?v
# 查看 rejected 列是否持续增长
```

**解决**：
- 降低写入并发 / 增加批量大小
- 增加节点或升级硬件
- 检查是否有长时间运行的查询占用资源

---

## 附录：快速参考卡

### A. 常用 HTTP 端点

| 操作 | 方法 + 端点 |
|------|------------|
| 创建索引 | `PUT /index_name` |
| 删除索引 | `DELETE /index_name` |
| 索引文档 | `POST /index/_doc` 或 `PUT /index/_doc/{id}` |
| 获取文档 | `GET /index/_doc/{id}` |
| 更新文档 | `POST /index/_update/{id}` |
| 删除文档 | `DELETE /index/_doc/{id}` |
| 搜索 | `GET /index/_search` |
| 批量操作 | `POST /_bulk` |

### B. 集群状态含义

| 状态 | 含义 |
|------|------|
| **green** | 所有主分片和副本分片都正常分配 |
| **yellow** | 所有主分片正常，但至少一个副本未分配 |
| **red** | 至少一个主分片未分配，数据可能丢失 |

### C. 版本兼容性注意

| 版本 | 关键变化 |
|------|---------|
| 5.x → 6.x | 单索引单 Type，移除 _all 字段 |
| 6.x → 7.x | 默认 1 主分片，移除 Type，引入 ILM |
| 7.x → 8.x | 移除 Mapping Types，Security 默认开启 |

---

> **维护说明**：本文档基于 ElasticSearch 7.x/8.x 版本编写，部分 API 在旧版本中可能有所不同。建议定期查阅 [官方文档](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html) 获取最新信息。

