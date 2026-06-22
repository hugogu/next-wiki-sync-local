---
title: "Ollama"
path: "ai/frameworks/ollama"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:38.614Z"
---
# Ollama：本地大模型部署与管理工具

> Ollama 是目前最流行的本地大模型运行工具，它以极简的 CLI 和 REST API 封装了底层推理引擎的复杂性，让开发者能够在消费级硬件上快速部署和运行开源 LLM。

## 一、Ollama 概述

### 1.1 什么是 Ollama

Ollama 是一个开源的本地大模型管理工具，由社区维护（2026年初已突破 90,000 GitHub Stars），其核心理念是让用户能够像使用 Docker 一样方便地管理本地 LLM。它封装了 llama.cpp 作为底层推理引擎，提供统一的下载、配置、运行和管理接口。

### 1.2 为什么选择 Ollama

| 优势 | 说明 |
|------|------|
| **数据隐私** | 所有推理在本地完成，数据不出设备 |
| **零成本** | 无按 token 计费，适合实验和开发 |
| **离线可用** | 模型下载后完全离线运行 |
| **简单易用** | 一行命令即可运行模型 |
| **模型生态** | 原生支持数百种开源模型，包括 Llama、Gemma、Qwen、DeepSeek 等 |
| **OpenAI 兼容** | 提供 OpenAI 兼容 API，可无缝替换云服务 |
| **跨平台** | 支持 macOS、Windows、Linux，包括 Apple Silicon |

### 1.3 适用场景

- **AI 辅助编程**：在 IDE 中集成本地代码补全和代码审查
- **RAG 应用开发**：结合 LangChain/LlamaIndex 构建本地知识库问答系统
- **原型验证**：快速测试不同模型在特定任务上的效果
- **数据敏感场景**：金融、医疗、政务等对数据隐私有严格要求的领域
- **离线环境**：无互联网连接的内网生产环境
- **教育与研究**：学习和实验 LLM 的运行机制

## 二、安装与基础配置

### 2.1 跨平台安装

**macOS（推荐）**

```bash
# 使用 Homebrew 安装
brew install --cask ollama

# 或直接下载安装包
# 访问 https://ollama.com/download 下载 macOS 版本
```

**Linux**

```bash
# 一键安装脚本（推荐）
curl -fsSL https://ollama.com/install.sh | sh

# 安装完成后，启动服务
ollama serve
```

**Windows**

```bash
# 下载 Windows 安装包
# 访问 https://ollama.com/download/Windows
# 安装后 Ollama 会自动在后台运行
```

### 2.2 验证安装

```bash
# 查看版本
ollama --version

# 检查服务状态
ollama serve

# 列出已下载的模型
ollama list
```

### 2.3 环境变量配置

| 环境变量 | 说明 | 默认值 |
|----------|------|--------|
| `OLLAMA_HOST` | 监听地址 | `127.0.0.1:11434` |
| `OLLAMA_MODELS` | 模型存储路径 | `~/.ollama/models` |
| `OLLAMA_NUM_PARALLEL` | 并行请求数 | 取决于 GPU |
| `OLLAMA_MAX_LOADED_MODELS` | 最多同时加载的模型数 | 1 |
| `OLLAMA_KEEP_ALIVE` | 模型卸载前的空闲时间 | 5m |
| `OLLAMA_DEBUG` | 调试模式 | false |

**配置示例：**

```bash
# 允许外部访问（注意安全）
export OLLAMA_HOST=0.0.0.0:11434

# 多模型并行加载
export OLLAMA_NUM_PARALLEL=4
export OLLAMA_MAX_LOADED_MODELS=3

# 模型保持活跃更长时间
export OLLAMA_KEEP_ALIVE=30m
```

## 三、基础使用方法

### 3.1 模型管理

**拉取模型（下载）**

```bash
# 拉取默认版本（通常为 Q4_K_M 量化）
ollama pull llama3.2

# 拉取指定参数量的模型
ollama pull llama3.1:8b
ollama pull llama3.1:70b

# 拉取指定量化精度
ollama pull llama3.2:1b-q4_K_M
ollama pull deepseek-r1:7b-q8_0

# 从 Hugging Face 直接拉取 GGUF 模型
ollama pull hf.co/bartowski/Llama-3.2-3B-Instruct-GGUF:Q4_K_M
```

**运行模型**

```bash
# 最简运行（如果未下载会自动拉取）
ollama run llama3.2

# 指定参数运行
ollama run deepseek-r1:7b --temperature 0.7 --top-p 0.9

# 单次询问（非交互模式）
ollama run llama3.2 "请用中文解释什么是注意力机制"
```

**模型管理命令**

```bash
# 列出本地所有模型
ollama list

# 查看运行中的模型
ollama ps

# 查看模型详细配置
ollama show llama3.2

# 查看 Modelfile
ollama show --modelfile llama3.2

# 复制模型
ollama cp llama3.2 my-llama

# 删除模型
ollama rm llama3.2
```

### 3.2 交互式使用

```bash
ollama run llama3.2
```

进入交互模式后，可以：
- 直接输入对话内容
- 使用 `/` 命令：`/help`, `/show`, `/load`, `/save`, `/clear`
- 多轮对话自动维护上下文
- `Ctrl+D` 或 `/bye` 退出

**实用技巧：**

```bash
# 设置系统提示词
ollama run llama3.2
>>> /set system "你是一位资深软件架构师，请用中文回答技术问题。"
>>> 请解释微服务架构的优缺点
```

### 3.3 支持的模型生态

Ollama 官方库支持超过 200+ 模型，包括主流系列：

| 系列 | 代表模型 | 参数量范围 |
|------|----------|-----------|
| **Llama** | Llama 3.2, 3.1, 3 | 1B ~ 405B |
| **Qwen** | Qwen 3.5, 2.5 | 0.5B ~ 72B |
| **DeepSeek** | DeepSeek-R1, V3 | 1.5B ~ 671B |
| **Gemma** | Gemma 4, 3, 2 | 2B ~ 27B |
| **Mistral** | Mistral Large 3, Nemo | 7B ~ 675B |
| **Phi** | Phi-4, 3 | 2B ~ 14B |
| **Command R** | Cohere Command R+ | 35B ~ 104B |
| **GLM** | GLM-5.1 | 4B ~ 130B |
| **Kimi** | Kimi K2.5/K2.6 | 7B ~ 32B |

此外，Hugging Face 上有超过 45,000 个 GGUF 格式的模型可供 Ollama 直接使用。

## 四、REST API 详解

### 4.1 基础 API

Ollama 默认在 `http://localhost:11434` 提供 REST API。

**生成文本：**

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "llama3.2",
  "prompt": "为什么深度学习需要大量数据？",
  "stream": false
}'
```

**聊天对话：**

```bash
curl http://localhost:11434/api/chat -d '{
  "model": "llama3.2",
  "messages": [
    {"role": "system", "content": "你是一位 AI 专家。"},
    {"role": "user", "content": "请解释 Transformer 的核心创新"}
  ],
  "stream": false
}'
```

### 4.2 OpenAI 兼容 API

Ollama 从早期版本起就提供了 `/v1/` 前缀的 OpenAI 兼容接口：

**聊天补全（兼容 OpenAI SDK）：**

```bash
curl http://localhost:11434/v1/chat/completions -d '{
  "model": "llama3.2",
  "messages": [
    {"role": "user", "content": "Python 列表推导式怎么写？"}
  ]
}'
```

**在 Python 中使用 OpenAI SDK：**

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:11434/v1",  # Ollama 本地地址
    api_key="ollama"  # Ollama 不验证 key，但需要传值
)

response = client.chat.completions.create(
    model="llama3.2",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "什么是微服务架构？"}
    ]
)

print(response.choices[0].message.content)
```

**兼容的 API 进阶用法：**

```python
# 流式输出
stream = client.chat.completions.create(
    model="deepseek-r1:7b",
    messages=[{"role": "user", "content": "写一个快速排序算法"}],
    stream=True
)

for chunk in stream:
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")
```

### 4.3 管理 API

**列出本地模型：**

```bash
curl http://localhost:11434/api/tags
```

**查看模型信息：**

```bash
curl http://localhost:11434/api/show -d '{"model": "llama3.2"}'
```

**生成 Embedding：**

```bash
curl http://localhost:11434/api/embed -d '{
  "model": "nomic-embed-text",
  "input": "嵌入式向量表示用于语义搜索"
}'
```

**流式输出的 Python 实现：**

```python
import requests
import json

response = requests.post(
    "http://localhost:11434/api/chat",
    json={
        "model": "llama3.2",
        "messages": [{"role": "user", "content": "讲个笑话"}],
        "stream": True
    },
    stream=True
)

for line in response.iter_lines():
    if line:
        data = json.loads(line)
        if data.get("done"):
            print(f"\n\n总耗时: {data['total_duration']/1e9:.2f}s")
        else:
            print(data["message"]["content"], end="")
```

### 4.4 API 参数详解

| 参数 | 类型 | 说明 | 默认值 |
|------|------|------|--------|
| `model` | string | 模型名称 | 必填 |
| `messages` | array | 对话消息列表 | - |
| `prompt` | string | 生成提示词 | - |
| `stream` | bool | 是否流式输出 | true |
| `options` | object | 模型参数（temperature, top_p 等） | - |
| `format` | string | 输出格式（如 "json"） | - |
| `keep_alive` | string | 保持模型活跃时间 | "5m" |
| `raw` | bool | 是否使用原始格式 | false |

**设置模型参数的示例：**

```python
response = requests.post(
    "http://localhost:11434/api/chat",
    json={
        "model": "llama3.2",
        "messages": [{"role": "user", "content": "写一首关于春天的诗"}],
        "options": {
            "temperature": 0.9,
            "top_p": 0.95,
            "num_ctx": 8192,
            "repeat_penalty": 1.2
        }
    }
)
```

## 五、Modelfile 与自定义模型

Modelfile 是 Ollama 的核心概念之一，相当于 Dockerfile 之于 Docker。它定义了模型的来源、参数、提示词模板等。

### 5.1 Modelfile 基本结构

```dockerfile
# FROM (必填)：基础模型来源
FROM llama3.2

# PARAMETER：模型运行参数
PARAMETER temperature 0.7
PARAMETER top_p 0.9
PARAMETER num_ctx 8192
PARAMETER repeat_penalty 1.1

# TEMPLATE：提示词模板（Go 模板语法）
TEMPLATE """{{ if .System }}<|start_header_id|>system<|end_header_id|>

{{ .System }}<|eot_id|>{{ end }}{{ if .Prompt }}<|start_header_id|>user<|end_header_id|>

{{ .Prompt }}<|eot_id|>{{ end }}<|start_header_id|>assistant<|end_header_id|>

{{ .Response }}<|eot_id|>"""

# SYSTEM：系统提示词
SYSTEM 你是一位资深的 Python 开发工程师，擅长编写高质量、可维护的代码。
```

### 5.2 常见 Modelfile 参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `num_ctx` | int | 2048 | 上下文窗口大小 |
| `temperature` | float | 0.8 | 创造力（越高越随机） |
| `top_k` | int | 40 | 候选 token 数量 |
| `top_p` | float | 0.9 | 核采样阈值 |
| `repeat_penalty` | float | 1.1 | 重复惩罚强度 |
| `seed` | int | 0 | 随机种子（0=随机） |
| `num_predict` | int | -1 | 最大生成 token 数 |
| `stop` | string | - | 停止序列（可多个） |
| `repeat_last_n` | int | 64 | 重复检测窗口 |
| `tfs_z` | float | 1.0 | 尾采样参数 |
| `mirostat` | int | 0 | Mirostat 采样模式 |
| `mirostat_tau` | float | 5.0 | Mirostat 目标困惑度 |
| `mirostat_eta` | float | 0.1 | Mirostat 学习率 |

### 5.3 创建自定义模型

**场景一：代码审查助手**

```dockerfile
# Modelfile.codereview
FROM llama3.2

PARAMETER temperature 0.2
PARAMETER top_p 0.8
PARAMETER num_ctx 16384

SYSTEM 你是一位资深代码审查专家。请严格审查代码，指出以下问题：
1. 安全漏洞和注入风险
2. 性能瓶颈
3. 代码规范和最佳实践
4. 可维护性问题
5. 潜在的错误边界情况

审查结果请用中文输出，按严重程度排序。
```

```bash
# 创建模型
ollama create codereview -f Modelfile.codereview

# 使用
ollama run codereview
```

**场景二：中文写作助手**

```dockerfile
FROM qwen2.5:7b

PARAMETER temperature 0.8
PARAMETER top_p 0.9
PARAMETER num_ctx 8192

SYSTEM 你是一位中文写作专家，擅长各类文体写作。
你的回复必须使用流畅、优美、地道的中文。
避免翻译腔，保持自然的口吻。
```

### 5.4 从 GGUF 文件导入模型

```bash
# 1. 下载 GGUF 模型文件
wget https://huggingface.co/bartowski/Mistral-7B-Instruct-v0.3-GGUF/resolve/main/Mistral-7B-Instruct-v0.3-Q4_K_M.gguf

# 2. 创建 Modelfile
cat > Modelfile.mistral << 'EOF'
FROM ./Mistral-7B-Instruct-v0.3-Q4_K_M.gguf

PARAMETER temperature 0.7
PARAMETER top_p 0.9
PARAMETER num_ctx 4096

TEMPLATE """[INST] {{ .System }}
{{ .Prompt }} [/INST]"""

SYSTEM 你是一个有用的 AI 助手。
EOF

# 3. 创建模型
ollama create my-mistral -f Modelfile.mistral

# 4. 运行
ollama run my-mistral
```

### 5.5 模型量化

Ollama 支持从 FP16/FP32 模型直接量化为 GGUF 格式：

```bash
# 1. 准备 FP16 模型 Modelfile
cat > Modelfile.quant << 'EOF'
FROM /path/to/your-model-f16.gguf
EOF

# 2. 量化为 Q4_K_M
ollama create my-quantized-model --quantize q4_K_M -f Modelfile.quant
```

**支持的量化级别：**

| 级别 | 位宽 | 内存节省 | 质量影响 | 推荐场景 |
|------|------|---------|---------|---------|
| `q8_0` | 8-bit | ~50% | 极小 | 高质量需求 |
| `q6_K` | 6-bit | ~60% | 很小 | 平衡方案 |
| `q5_K_M` | 5-bit | ~65% | 较小 | **推荐首选** |
| `q5_K_S` | 5-bit | ~65% | 稍小 | 资源受限 |
| `q4_K_M` | 4-bit | ~75% | 可接受 | **默认值** |
| `q4_K_S` | 4-bit | ~75% | 略低 | 快速部署 |
| `q3_K_M` | 3-bit | ~80% | 明显 | 超低资源 |
| `q2_K` | 2-bit | ~85% | 严重 | 边缘设备 |

**量化选择建议：**
- 代码生成/数学推理：使用 `q5_K_M` 或 `q8_0`
- 通用对话/摘要：`q4_K_M` 性价比最高
- 超大模型（70B+）：可接受 `q3_K_M`，质量仍可接受
- 个人经验：Q5_K_M 在内存占用增加仅 20% 的情况下，质量明显优于 Q4_K_M

## 六、编程语言集成

### 6.1 Python 集成

**使用官方 Python 库：**

```bash
pip install ollama
```

```python
import ollama

# 基础用法
response = ollama.chat(model='llama3.2', messages=[
    {'role': 'user', 'content': '为什么天空是蓝色的？'},
])
print(response['message']['content'])

# 流式输出
stream = ollama.chat(
    model='llama3.2',
    messages=[{'role': 'user', 'content': '写一首关于 AI 的诗'}],
    stream=True,
)

for chunk in stream:
    print(chunk['message']['content'], end='')
```

**结合 LangChain：**

```bash
pip install langchain-ollama
```

```python
from langchain_ollama import ChatOllama
from langchain_core.prompts import ChatPromptTemplate

# 初始化 LLM
llm = ChatOllama(
    model="llama3.2",
    temperature=0.7,
    num_predict=1024,
)

# 构建 RAG 链
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一位技术文档专家。请基于以下上下文回答问题。"),
    ("user", "上下文：{context}\n\n问题：{question}")
])

chain = prompt | llm

result = chain.invoke({
    "context": "Ollama 是一个开源的本地大模型运行工具，封装了 llama.cpp 作为底层推理引擎。",
    "question": "Ollama 的底层推理引擎是什么？"
})

print(result.content)
```

**Embedding 生成：**

```python
import ollama

# 生成文本 Embedding
response = ollama.embed(
    model="nomic-embed-text",
    input=["Ollama 是一个本地大模型运行工具"]
)

print(response['embeddings'][0][:5])  # 打印前5个维度
```

### 6.2 JavaScript/TypeScript 集成

```bash
npm install ollama
```

```javascript
import ollama from 'ollama';

const response = await ollama.chat({
  model: 'llama3.2',
  messages: [{ role: 'user', content: '什么是 REST API？' }],
});

console.log(response.message.content);

// 流式响应
const stream = await ollama.chat({
  model: 'llama3.2',
  messages: [{ role: 'user', content: '写一个冒泡排序' }],
  stream: true,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.message.content);
}
```

### 6.3 LangChain 与 RAG 完整示例

```python
from langchain_ollama import ChatOllama, OllamaEmbeddings
from langchain_community.vectorstores import Chroma
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain.chains import RetrievalQA
from langchain_community.document_loaders import TextLoader

# 1. 加载文档
loader = TextLoader("knowledge.txt")
documents = loader.load()

# 2. 文本分块
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=50
)
texts = text_splitter.split_documents(documents)

# 3. 生成 Embedding 并存入向量库
embeddings = OllamaEmbeddings(model="nomic-embed-text")
vectorstore = Chroma.from_documents(texts, embeddings)

# 4. 构建 RAG 问答链
llm = ChatOllama(model="llama3.2", temperature=0)
qa_chain = RetrievalQA.from_chain_type(
    llm=llm,
    retriever=vectorstore.as_retriever(search_kwargs={"k": 3})
)

# 5. 执行问答
result = qa_chain.invoke({"query": "文档中提到了哪些关键技术？"})
print(result["result"])
```

### 6.4 LlamaIndex 集成

```python
from llama_index.llms.ollama import Ollama
from llama_index.embeddings.ollama import OllamaEmbedding
from llama_index.core import VectorStoreIndex, SimpleDirectoryReader

# 加载文档
documents = SimpleDirectoryReader("./data").load_data()

# 初始化 Embedding 和 LLM
embed_model = OllamaEmbedding(model_name="nomic-embed-text")
llm = Ollama(model="llama3.2", request_timeout=60.0)

# 构建索引
index = VectorStoreIndex.from_documents(
    documents,
    embed_model=embed_model
)

# 查询
query_engine = index.as_query_engine(llm=llm)
response = query_engine.query("Ollama 有哪些主要功能？")
print(response)
```

## 七、高级部署与 Docker

### 7.1 Docker 部署

```bash
# 运行 Ollama 容器
docker run -d --gpus all \
  -v ollama:/root/.ollama \
  -p 11434:11434 \
  --name ollama \
  ollama/ollama

# 进入容器拉取模型
docker exec -it ollama ollama pull llama3.2

# 或使用 Docker Compose
```

**Docker Compose 配置：**

```yaml
version: '3.8'

services:
  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    ports:
      - "11434:11434"
    volumes:
      - ollama_data:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    restart: unless-stopped
    environment:
      - OLLAMA_NUM_PARALLEL=4
      - OLLAMA_KEEP_ALIVE=24h

volumes:
  ollama_data:
```

**在容器启动时预加载模型：**

```dockerfile
FROM ollama/ollama

# 在构建时预拉取模型
RUN ollama serve & \
    sleep 5 && \
    ollama pull llama3.2 && \
    ollama pull nomic-embed-text
```

### 7.2 GPU 配置

**NVIDIA GPU：**

```bash
# 查看 GPU 状态
nvidia-smi

# 确保驱动版本 >= 525（推荐 550+）
# 设置模型加载的 GPU 层数
export OLLAMA_GPU_LAYERS=35
```

**AMD GPU（仅 Linux）：**

```bash
# 需要 ROCm 6.x
# 在 Docker 中运行
docker run -d --device=/dev/kfd --device=/dev/dri \
  -v ollama:/root/.ollama \
  -p 11434:11434 \
  --name ollama \
  ollama/ollama:rocm
```

**Apple Silicon（M1/M2/M3/M4）：**

macOS 系统自动提供 Metal GPU 加速，无需额外配置。Ollama 对 Apple Silicon 有 MLX 优化，推理性能优秀。

### 7.3 生产环境部署

**Nginx 反向代理与安全加固：**

```nginx
limit_req_zone $binary_remote_addr zone=llm_limit:10m rate=30r/m;

upstream ollama_backend {
    server localhost:11434;
}

server {
    listen 443 ssl;
    server_name llm.internal.example.com;

    ssl_certificate /etc/ssl/certs/llm.crt;
    ssl_certificate_key /etc/ssl/private/llm.key;

    location /v1/ {
        auth_basic "LLM API";
        auth_basic_user_file /etc/nginx/.htpasswd;
        limit_req zone=llm_limit burst=10 nodelay;

        # 映射 OpenAI 兼容路径到 Ollama 原生端点
        rewrite ^/v1/chat/completions$ /api/chat break;
        rewrite ^/v1/embeddings$ /api/embed break;

        proxy_pass http://ollama_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;

        # 支持流式响应
        proxy_buffering off;
        proxy_set_header Connection '';
        chunked_transfer_encoding on;
    }

    location /api/ {
        # 管理 API 限制访问
        allow 10.0.0.0/8;
        allow 172.16.0.0/12;
        deny all;
        proxy_pass http://ollama_backend;
    }
}
```

**系统服务配置（systemd）：**

```bash
# /etc/systemd/system/ollama.service
[Unit]
Description=Ollama Service
After=network-online.target

[Service]
ExecStart=/usr/local/bin/ollama serve
User=ollama
Group=ollama
Restart=always
RestartSec=3
Environment="OLLAMA_HOST=127.0.0.1:11434"
Environment="OLLAMA_NUM_PARALLEL=4"
Environment="OLLAMA_KEEP_ALIVE=24h"

[Install]
WantedBy=multi-user.target
```

## 八、性能优化

### 8.1 内存管理

```bash
# 查看模型内存占用
ollama ps

# 设置并发请求数
export OLLAMA_NUM_PARALLEL=2

# 调整上下文窗口（影响显存使用）
# 8K 上下文: Q4_K_M 的 7B 模型约需 6-8GB
# 32K 上下文: 同样模型约需 12-16GB
```

**不同模型的近似内存需求（Q4_K_M 量化）：**

| 模型 | 参数量 | 最小 RAM | 推荐 RAM | 8K 上下文 |
|------|--------|---------|---------|----------|
| Llama 3.2 | 1B | 1GB | 2GB | 3GB |
| Qwen 2.5 | 7B | 4GB | 8GB | 8GB |
| Llama 3.1 | 8B | 5GB | 8GB | 10GB |
| DeepSeek-R1 | 14B | 8GB | 16GB | 16GB |
| Qwen 2.5 | 32B | 18GB | 24GB | 28GB |
| Llama 3.1 | 70B | 38GB | 48GB | 52GB |

### 8.2 Flash Attention 加速

Ollama 底层 llama.cpp 已集成 Flash Attention，可在支持的 GPU 上自动启用。如需强制：

```bash
# 在命令行中启用 Flash Attention
OLLAMA_FLASH_ATTENTION=1 ollama run llama3.2
```

### 8.3 推理性能调优

```bash
# 减少 GPU 层数以降低显存
export OLLAMA_GPU_LAYERS=20

# 增加批处理大小
export OLLAMA_BATCH_SIZE=512

# 调整线程数（CPU 推理）
export OLLAMA_NUM_THREAD=8
```

**Python API 性能最佳实践：**

```python
import ollama

# 1. 使用 keep_alive 保持模型在内存中
ollama.chat(model='llama3.2', messages=[...], options={'keep_alive': '30m'})

# 2. 批量请求时使用并发
import asyncio
import aiohttp

async def query_model(session, prompt):
    async with session.post(
        "http://localhost:11434/api/generate",
        json={"model": "llama3.2", "prompt": prompt, "stream": False}
    ) as resp:
        return await resp.json()

async def batch_query(prompts):
    async with aiohttp.ClientSession() as session:
        tasks = [query_model(session, p) for p in prompts]
        return await asyncio.gather(*tasks)
```

## 九、与同类工具对比

| 特性 | Ollama | vLLM | LM Studio | llama.cpp | LocalAI |
|------|--------|------|-----------|-----------|---------|
| **易用性** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ |
| **推理吞吐** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| **生产就绪** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| **GPU 利用** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ |
| **模型格式** | GGUF | AWQ/GPTQ/FP8 | GGUF | GGUF | GGUF |
| **OpenAI 兼容** | ✅ | ✅ | ✅ | ❌ | ✅ |
| **UI 界面** | ❌ (CLI) | ❌ (CLI) | ✅ | ❌ (CLI) | ✅ |
| **连续批处理** | ❌ 基础 | ✅ PagedAttention | ❌ | ❌ 基础 | ❌ |
| **Docker 支持** | ✅ | ✅ | ❌ | ✅ | ✅ |
| **社区生态** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |

**选型建议：**
- **Ollama**：开发原型、个人使用、快速实验的最佳选择
- **vLLM**：高吞吐生产环境、多用户并发服务
- **LM Studio**：需要 GUI、非技术用户
- **llama.cpp**：极致性能调优、嵌入式设备
- **LocalAI**：需要完整 OpenAI 生态替代方案

## 十、常见问题与故障排除

### 10.1 GPU 未检测到

```bash
# 检查 NVIDIA 驱动
nvidia-smi

# 确保驱动版本 >= 525
# 检查 CUDA 版本是否匹配
nvcc --version

# 重启 Ollama 服务
systemctl restart ollama
```

### 10.2 推理速度慢

```bash
# 1. 检查是否使用了 GPU
ollama ps  # 显示 GPU 使用情况

# 2. 尝试更小的量化版本
ollama pull llama3.2:1b-q4_0  # 更小更快

# 3. 减少上下文窗口
# 在 Modelfile 中设置 num_ctx 4096

# 4. 检查系统资源
htop  # CPU 和内存使用
nvidia-smi  # GPU 使用率
```

### 10.3 模型输出的质量问题

```bash
# 1. 调整 temperature
ollama run llama3.2 --temperature 0.3  # 更确定性的输出

# 2. 使用更大量化精度
ollama pull llama3.2:q5_K_M  # Q5 质量优于 Q4

# 3. 增加上下文窗口
ollama run llama3.2 --num-ctx 8192

# 4. 检查 Modelfile 中的 SYSTEM 提示
ollama show --modelfile llama3.2
```

### 10.4 API 连接失败

```bash
# 确保服务正在运行
curl http://localhost:11434/api/tags

# 检查端口占用
ss -tlnp | grep 11434

# 检查日志
journalctl -u ollama -n 50
```

### 10.5 curl: (56) Recv failure 问题

如果遇到 `curl: (56) Recv failure: Connection reset by peer`（常见于非流式请求超时），可以：

```bash
# 1. 增加超时时间
curl --max-time 120 http://localhost:11434/api/generate -d '{...}'

# 2. 启用流式响应（默认开启）
curl http://localhost:11434/api/generate -d '{"model":"llama3.2","prompt":"hello","stream":true}'

# 3. 减少请求 token 数
curl ... -d '{"model":"llama3.2","prompt":"hello","options":{"num_predict":512}}'
```

### 10.6 Docker 中 GPU 不可用

```bash
# 确保安装了 nvidia-container-toolkit
sudo apt-get install -y nvidia-container-toolkit
sudo systemctl restart docker

# 验证 GPU 挂载
docker run --rm --gpus all nvidia/cuda:12.0-base nvidia-smi
```

## 十一、安全与最佳实践

### 11.1 安全部署清单

- ❗ 不要将 Ollama API 直接暴露在公网
- 🔒 使用 Nginx 反向代理 + HTTP Basic Auth / JWT
- 🌐 仅绑定内部 IP（`127.0.0.1` 或内网地址）
- ⏱ 配置请求限流（rate limiting）
- 📋 记录 API 访问日志
- 🔄 定期更新 Ollama 版本

### 11.2 生产环境配置建议

```bash
# 每次最多并行处理 2 个请求
export OLLAMA_NUM_PARALLEL=2

# 最多同时加载 2 个模型
export OLLAMA_MAX_LOADED_MODELS=2

# 模型保持活跃 24 小时
export OLLAMA_KEEP_ALIVE=24h

# 绑定内网地址
export OLLAMA_HOST=192.168.1.100:11434
```

### 11.3 模型更新策略

```bash
# 查看本地模型版本
ollama list

# 拉取模型更新（覆盖本地）
ollama pull llama3.2

# 对比不同版本
ollama run llama3.2 "测试提示词"

# 保留旧版本副本后更新
ollama cp llama3.2 llama3.2-backup
ollama pull llama3.2
```

### 11.4 Docker 资源限制

```yaml
# docker-compose.yml 中的资源限制
services:
  ollama:
    deploy:
      resources:
        limits:
          cpus: '8'
          memory: 16G
        reservations:
          cpus: '4'
          memory: 8G
```

## 十二、总结与展望

Ollama 已经成为本地 LLM 部署的事实标准工具。它的核心价值在于将复杂的推理引擎抽象为极简的命令行接口和 REST API，让开发者无需关心底层实现即可快速使用和实验各种开源模型。

**核心优势总结：**
- 一行命令即可运行主流开源模型
- OpenAI 兼容 API 方便迁移
- Modelfile 机制灵活定制模型行为
- 强大的社区和模型生态
- 从开发到生产的平滑过渡路径

**2026 年生态发展：**
- 原生 Kimi CLI 集成（`ollama launch kimi`）
- 对 Gemma 4、Kimi K2.6、Qwen 3.5 等最新模型的支持
- Hugging Face GGUF 直接引用（超过 45K 可选模型）
- Agent 工作流支持（Hermes Agent 等）
- 更完善的 GPU 利用和推理加速

对于需要快速上手本地 LLM 的开发者来说，Ollama 是无可争议的第一选择。将其用于原型验证、个人助手、本地 RAG 系统等场景，可以大幅降低 AI 应用开发的门槛。

---

> 此页面为 [AI 知识体系](/ai/index) 的一部分。

