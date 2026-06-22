---
title: "OpenClaw：开源 AI 代理平台"
path: "ai/tools/openclaw"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:45.073Z"
---
# OpenClaw 完整依赖与配置指南

> **版本**: 2026.6.x (基于最新稳定版 v2026.6.1)
> **适用范围**: 自托管部署（Linux / macOS / Windows WSL2）
> **更新日期**: 2026-06-08

---

## 一、核心运行时依赖（必须安装）

### 1.1 Node.js 运行时

OpenClaw 是基于 TypeScript/Node.js 的 AI 代理平台，**Node.js 是最核心的依赖**。

| 要求 | 版本 | 说明 |
|------|------|------|
| **最低版本** | Node.js >= 22.14 | 2026.3.24+ 版本将最低要求从 22.19 降至 22.14 |
| **推荐版本** | Node.js 24.x LTS | 官方推荐，性能最佳 |
| **包管理器** | npm 10+ 或 pnpm 8+ | pnpm 是官方推荐的包管理器 |

**安装方式**:

```bash
# 使用 NodeSource 仓库安装 Node.js 24 (推荐)
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install -y nodejs

# 或使用 nvm 管理 Node 版本
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
nvm install 24
nvm use 24
nvm alias default 24

# 验证安装
node --version # 应显示 v24.x.x
npm --version # 应显示 10.x.x
```

### 1.2 系统基础工具

| 工具 | 用途 | 安装命令 (Ubuntu/Debian) |
|------|------|-------------------------|
| `git` | 克隆仓库、技能版本控制 | `sudo apt install git` |
| `build-essential` | 编译原生 Node.js 模块 | `sudo apt install build-essential` |
| `python3` | 部分技能和沙箱工具依赖 | `sudo apt install python3 python3-pip` |
| `curl` / `wget` | 下载脚本和资源 | `sudo apt install curl wget` |

### 1.3 OpenClaw 主程序

```bash
# 方式一：官方安装脚本（推荐）
curl -fsSL https://openclaw.ai/install.sh | bash

# 方式二：npm 全局安装
npm install -g openclaw@latest

# 方式三：Docker 部署（生产环境推荐）
docker pull openclaw/openclaw:latest

# 验证安装
openclaw --version # 应显示 2026.6.1 或更新版本
which openclaw
```

---

## 二、强烈推荐的依赖（生产环境必备）

### 2.1 Docker 引擎

**用途**: 代理沙箱隔离、安全执行环境、网关容器化部署

从 2026.3.31 版本开始，OpenClaw 的 **Docker 沙箱** 是推荐的安全执行模式，特别是多用户或远程访问场景。

```bash
# 安装 Docker Engine
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker

# 验证 Docker
docker --version
docker run hello-world

# Docker Compose v2 (必需，用于多容器编排)
docker compose version
```

**配置建议**:

```json
// ~/.openclaw/openclaw.json
{
 "agents": {
 "defaults": {
 "sandbox": {
 "mode": "non-main",
 "backend": "docker"
 }
 }
 }
}
```

> **安全提示**: 从 2026.3.31 版本起，沙箱默认允许 `bash`, `process`, `read`, `write`, `edit` 等基础工具；**默认禁止** `browser`, `canvas`, `nodes`, `cron`, `discord`, `gateway` 等高权限工具。

### 2.2 Docker 镜像（沙箱专用）

OpenClaw 使用专门的 Docker 镜像作为沙箱环境，首次启用沙箱时会自动拉取。

```bash
# 手动预拉取沙箱镜像（可选，加速首次使用）
docker pull openclaw/sandbox:latest

# 查看沙箱镜像状态
openclaw doctor --deep # 会检查 sandbox 镜像完整性
```

---

## 三、AI 模型提供商依赖（功能核心）

OpenClaw 本身不包含 AI 模型，需要连接外部模型提供商。**至少配置一个提供商**才能使用。

### 3.1 主流云提供商（至少选其一）

| 提供商 | 用途 | 所需凭证 | 安装插件 |
|--------|------|----------|----------|
| **Anthropic Claude** | 主力模型、Agent 推理 | Anthropic API Key | 内置 |
| **OpenAI** | GPT 系列、Codex 编程 | OpenAI API Key / OAuth | 内置 |
| **Google Gemini** | 多模态、语音实时通话 | Google AI Studio API Key | 内置 |
| **xAI Grok** | 推理、搜索 | xAI API Key | 内置 (2026.3.28+) |
| **MiniMax** | 中文场景、语音合成 | MiniMax API Key | 内置 (2026.6.1+) |

**配置方式**:

```bash
# 交互式配置（推荐）
openclaw onboard
# 按提示选择提供商并输入 API Key

# 或命令行直接配置
openclaw config set agents.defaults.model.primary "anthropic/claude-sonnet-4"
openclaw config set models.providers.anthropic.apiKey "sk-ant-api03-..."
```

### 3.2 本地模型提供商（可选，私有化部署）

| 提供商 | 用途 | 额外安装 | 适用场景 |
|--------|------|----------|----------|
| **Ollama** | 本地 LLM 推理 | [Ollama](https://ollama.ai) | 隐私敏感、离线环境 |
| **LM Studio** | 本地模型管理 | [LM Studio](https://lmstudio.ai) | 开发者友好 |
| **vLLM** | 高性能本地推理 | vLLM Python 包 | 高并发场景 |
| **SGLang** | 结构化生成 | SGLang Python 包 | 结构化输出 |

```bash
# 安装 Ollama（macOS/Linux）
curl -fsSL https://ollama.ai/install.sh | sh

# 拉取常用模型
ollama pull llama3:8b
ollama pull qwen2.5:14b

# 配置 OpenClaw 使用 Ollama
openclaw config set models.providers.ollama.baseUrl "http://localhost:11434"
openclaw config set agents.defaults.model.primary "ollama/llama3:8b"
```

### 3.3 专用提供商插件（按需安装）

从 2026.5.12 版本起，多个提供商被移出核心包，**需要手动安装**:

```bash
# Amazon Bedrock（企业 AWS 环境）
openclaw plugins install @openclaw/bedrock

# Anthropic Vertex（Google Cloud）
openclaw plugins install @openclaw/vertex

# NVIDIA 提供商（2026.4.29 新增）
openclaw plugins install @openclaw/nvidia

# GitHub Copilot / OpenAI Codex（编程辅助）
openclaw plugins install @openclaw/copilot
openclaw plugins install @openclaw/codex

# OpenRouter（统一多提供商路由）
openclaw plugins install @openclaw/openrouter

# 其他社区提供商
openclaw plugins install @openclaw/fireworks # Fireworks AI
openclaw plugins install @openclaw/qwen # 通义千问
openclaw plugins install @openclaw/together # Together AI
```

---

## 四、通信通道依赖（按需安装）

OpenClaw 的核心价值之一是通过多种通信渠道与用户交互。从 2026.5.12 版本起，**通道插件需要单独安装**。

### 4.1 即时通讯通道

| 通道 | 安装命令 | 额外依赖 | 用途 |
|------|----------|----------|------|
| **Telegram** | `openclaw plugins install @openclaw/telegram` | Bot Token (@BotFather 申请) | 个人/群组使用 |
| **Discord** | `openclaw plugins install @openclaw/discord` | Bot Application Token | 社区/团队 |
| **WhatsApp** | `openclaw plugins install @openclaw/whatsapp` | 手机扫码配对 | 主流用户 |
| **Slack** | `openclaw plugins install @openclaw/slack` | Slack App Token | 企业协作 |
| **iMessage** | 内置（macOS 专用） | Apple ID | Apple 生态 |
| **Microsoft Teams** | `openclaw plugins install @openclaw/teams` | Teams App 注册 | 企业 Microsoft 生态 |
| **Matrix** | `openclaw plugins install @openclaw/matrix` | Matrix 账号 | 去中心化通信 |
| **Feishu (飞书)** | `openclaw plugins install @openclaw/feishu` | 飞书应用凭证 | 国内团队 |
| **LINE** | `openclaw plugins install @openclaw/line` | LINE Channel Token | 日本/东南亚 |
| **IRC** | `openclaw plugins install @openclaw/irc` | IRC 服务器地址 | 开发者社区 |
| **Zalo** | `openclaw plugins install @openclaw/zalo` | Zalo OA Token | 越南市场 |

### 4.2 实时语音/视频通道（高级功能）

| 通道 | 安装命令 | 额外依赖 | 用途 |
|------|----------|----------|------|
| **Voice Call (电话)** | `openclaw plugins install @openclaw/voice-call` | Twilio 账号+号码 | AI 接电话 (2026.4.24+) |
| **Google Meet** | `openclaw plugins install @openclaw/google-meet` | Google Workspace | AI 参加会议 |
| **Twilio Realtime** | 随 Voice Call 安装 | Twilio + Gemini Live | 实时语音对话 |

**Twilio 语音通话成本参考**（2026.4 数据）:

| 项目 | 单价 | 月均（30 通，平均 90 秒） |
|------|------|----------------------|
| Twilio 号码月租 | $1.15/月 | $1.15 |
| 接听费用 | $0.0085/分钟 | ~$0.38 |
| Gemini Live 实时音频 | ~$0.50/分钟 | ~$22.50 |
| Agent Consult (3次/通) | ~$0.015/次 | ~$1.35 |
| **总计** | - | **~$26/月** |

---

## 五、网络与搜索工具依赖

### 5.1 网页搜索提供商（至少选一个）

| 搜索提供商 | 安装命令 | 所需凭证 | 特点 |
|------------|----------|----------|------|
| **Tavily** | 内置 | TAVILY_API_KEY | AI 优化搜索，推荐 |
| **Perplexity** | 内置 | PERPLEXITY_API_KEY | 结构化结果，支持筛选 |
| **Exa** | 内置 (2026.3.22+) | EXA_API_KEY | 语义搜索 |
| **Firecrawl** | 内置 (2026.3.22+) | FIRECRAWL_API_KEY | 网页抓取 |
| **xAI x_search** | 内置 (2026.3.28+) | XAI_API_KEY | Grok 搜索 |
| **Yandex** | 社区插件 | YC_API_KEY | 俄语/东欧市场 |

```bash
# 配置搜索提供商
openclaw config set tools.web.search.provider "tavily"
openclaw config set tools.web.search.apiKey "tvly-..."

# 或在 onboarding 时选择
openclaw onboard --web-search-provider tavily
```

### 5.2 浏览器自动化（可选但强烈推荐）

用于网页浏览、数据抓取、表单填写等任务。

| 工具 | 安装 | 用途 |
|------|------|------|
| **Chromium** | `sudo apt install chromium-browser` 或 `npx playwright install chromium` | Headless 浏览器自动化 |
| **Playwright** | `npm install -g playwright` | 浏览器控制框架 |

```bash
# Ubuntu/Debian
sudo apt install chromium-browser

# macOS
brew install chromium

# 验证安装
chromium --version
```

---

## 六、媒体处理依赖（按需安装）

### 6.1 图像/视频/音频处理

| 工具 | 安装命令 | 用途 |
|------|----------|------|
| **ffmpeg** | `sudo apt install ffmpeg` | 音视频转码、处理 |
| **ImageMagick** | `sudo apt install imagemagick` | 图像处理 |
| **ComfyUI** | `openclaw plugins install @openclaw/comfy` | 本地 AI 图像/视频生成工作流 |

### 6.2 媒体生成提供商插件（按需）

```bash
# 图像生成
openclaw plugins install @openclaw/fal # Fal.ai (Seedance 2.0 视频)
openclaw plugins install @openclaw/stability # Stability AI
openclaw plugins install heygen-com/openclaw-plugin-heygen # HeyGen 数字人视频

# 音乐生成
openclaw plugins install @openclaw/mini-max-tts # MiniMax TTS (2026.6.1+)
```

---

## 七、监控与可观测性依赖（生产环境强烈建议）

### 7.1 内置 OpenTelemetry 支持

OpenClaw 原生支持通过 OTLP 导出遥测数据（追踪、指标、日志）。

| 组件 | 安装 | 用途 |
|------|------|------|
| **OTel Collector** | `docker pull otel/opentelemetry-collector` | 接收和处理遥测数据 |
| **Prometheus** | `docker pull prom/prometheus` | 指标存储和查询 |
| **Grafana** | `docker pull grafana/grafana` | 可视化仪表盘和告警 |

```bash
# docker-compose.yml 示例
version: '3'
services:
 otel-collector:
 image: otel/opentelemetry-collector:latest
 ports:
 - "4317:4317" # OTLP gRPC
 - "4318:4318" # OTLP HTTP
 volumes:
 - ./otel-config.yaml:/etc/otelcol/config.yaml

 prometheus:
 image: prom/prometheus:latest
 ports:
 - "9090:9090"
 volumes:
 - ./prometheus.yml:/etc/prometheus/prometheus.yml

 grafana:
 image: grafana/grafana:latest
 ports:
 - "3000:3000"
```

**OpenClaw 配置**:

```json
{
 "diagnostics": {
 "enabled": true,
 "otlpEndpoint": "http://otel-collector:4317",
 "traceSamplingRate": 1.0,
 "metricsIntervalSeconds": 15
 }
}
```

### 7.2 关键告警指标

| 告警项 | 阈值建议 | 说明 |
|--------|----------|------|
| 日 Token 花费 | > 120% 7 日均值 | 防止费用失控 |
| P95 延迟 | > 5 秒持续 10 分钟 | 服务质量下降 |
| 错误率 | > 5% 持续 15 分钟 | 服务异常 |
| 上下文窗口填充率 | > 90% | 模型开始丢失上下文 |

---

## 八、记忆系统依赖（高级功能）

OpenClaw 的记忆系统使其能够持久化知识和对话上下文。

### 8.1 记忆系统组件

| 组件 | 安装/启用 | 用途 |
|------|----------|------|
| **Active Memory** | `openclaw plugins enable memory` | 对话级主动记忆 |
| **Memory Wiki** | `openclaw plugins install @openclaw/memory-wiki` | 持久化知识库 (Obsidian 集成) |
| **Qdrant/Milvus** | Docker 部署 | 向量数据库，语义搜索后端 |

### 8.2 Memory Wiki 配置（可选）

```json
{
 "plugins": {
 "entries": {
 "memory-wiki": {
 "enabled": true,
 "config": {
 "vaultMode": "bridge",
 "vault": {
 "path": "~/.openclaw/wiki/main",
 "renderMode": "obsidian"
 },
 "obsidian": {
 "enabled": true,
 "vaultName": "OpenClaw Wiki"
 }
 }
 }
 }
 }
}
```

---

## 九、安全与访问控制依赖

### 9.1 安全基础（所有部署必须）

| 组件 | 配置 | 说明 |
|------|------|------|
| **Gateway 认证** | `gateway.auth.mode`: `token` 或 `password` | 2026.1.29+ 强制要求，不可关闭 |
| **防火墙 (UFW)** | `sudo apt install ufw` | 仅开放必要端口 |
| **SSL/TLS** | Let's Encrypt / 自签名证书 | 加密通信 |
| **Tailscale** | `curl -fsSL https://tailscale.com/install.sh \| sh` | 安全远程访问，替代公网暴露 |

### 9.2 安全配置示例

```json
{
 "gateway": {
 "host": "127.0.0.1",
 "port": 18789,
 "auth": {
 "mode": "token",
 "token": "your-secure-random-token"
 }
 },
 "agents": {
 "defaults": {
 "sandbox": {
 "mode": "non-main"
 }
 }
 }
}
```

### 9.3 高安全环境额外建议

| 措施 | 实现方式 |
|------|----------|
| 专用设备/VPS | 不在主力工作机上运行 |
| 独立身份 | 专用 Apple ID / Google 账号 / API Key |
| 最小权限 API Token | 为每个服务创建专用 Key，限制权限 |
| Secret 管理 | HashiCorp Vault / Doppler / 1Password Secret Reference |
| 文件系统隔离 | 配置 `deny` 列表阻止访问敏感目录 |
| 操作审批 | 开启 `consent` 模式，危险操作需人工确认 |

---

## 十、开发环境依赖（Skill Workshop / 插件开发）

### 10.1 Skill Workshop（2026.6.1+ 核心功能）

Skill Workshop 是 OpenClaw 的受控技能开发框架，**无需额外安装**，但需要了解其工作流。

```bash
# 查看提案列表
openclaw skills workshop list --status pending

# 创建技能提案
openclaw skill workshop propose-create \
 --name "data_analyzer" \
 --description "CSV 数据分析工具" \
 --proposal ./PROPOSAL.md

# 审批流程
openclaw skill workshop apply --proposal-id skill_abc123
openclaw skill workshop reject --proposal-id skill_def456 --reason "配置不当"
```

### 10.2 插件开发 SDK

```bash
# 插件开发需要以下工具
npm install -g typescript # TypeScript 编译器
npm install -g @openclaw/sdk # OpenClaw App SDK（外部应用集成）

# 插件运行时导入路径
import { definePluginEntry } from "openclaw/plugin-sdk/plugin-entry";
import { defineChannelPluginEntry } from "openclaw/plugin-sdk/channel-core";
```

---

## 十一、系统维护工具

### 11.1 内置诊断工具

```bash
# 全面健康检查
openclaw doctor

# 自动修复问题
openclaw doctor --fix

# 深度检查（含 OAuth 状态、通道状态等）
openclaw doctor --deep

# 验证配置
openclaw doctor --check-config

# 检查技能依赖
clawmesh skills doctor
```

### 11.2 定期维护命令

```bash
# 更新 OpenClaw
openclaw update # 稳定版
openclaw update --channel beta # 测试版

# 检查版本
openclaw --version

# 查看服务状态
openclaw status

# 重启网关
openclaw gateway restart

# 查看日志
journalctl -u openclaw-gateway -f # systemd 安装
openclaw logs # 直接运行
```

---

## 十二、完整依赖清单总结

### 最小可用安装（个人本地使用）

| # | 依赖项 | 必须/推荐 | 说明 |
|---|--------|----------|------|
| 1 | Node.js >= 22.14 | **必须** | 运行时核心 |
| 2 | npm / pnpm | **必须** | 包管理器 |
| 3 | Git | **必须** | 版本控制 |
| 4 | build-essential | **必须** | 原生模块编译 |
| 5 | 至少一个 AI 提供商 API Key | **必须** | 模型推理 |
| 6 | Docker | 强烈推荐 | 沙箱隔离 |

### 生产环境完整安装

| # | 依赖项 | 必须/推荐 | 说明 |
|---|--------|----------|------|
| 1-6 | 以上所有基础依赖 | **必须** | 基础运行 |
| 7 | Docker + Docker Compose | **必须** | 沙箱 + 容器编排 |
| 8 | 多个 AI 提供商 | 推荐 | 冗余和专用场景 |
| 9 | 通信通道插件（1-3 个） | 推荐 | Telegram/Discord/Slack |
| 10 | 搜索提供商 | 推荐 | Tavily / Perplexity |
| 11 | Chromium | 推荐 | 浏览器自动化 |
| 12 | OTel + Prometheus + Grafana | 强烈推荐 | 监控可观测性 |
| 13 | Tailscale / VPN | 推荐 | 安全远程访问 |
| 14 | UFW / 防火墙 | **必须** | 网络安全 |
| 15 | SSL 证书 | **必须** | 加密通信 |
| 16 | ffmpeg | 按需 | 媒体处理 |
| 17 | Obsidian（Memory Wiki） | 可选 | 知识库管理 |

---

## 十三、配置优先级建议

### 第一阶段：基础运行（必做）

1. 安装 Node.js 24 + npm/pnpm
2. 安装 OpenClaw (`npm install -g openclaw@latest`)
3. 运行 `openclaw onboard` 配置首个 AI 提供商
4. 安装 Docker 并启用沙箱模式
5. 配置 Gateway 认证（token 或 password）
6. 绑定到 localhost (`127.0.0.1`)

### 第二阶段：通道集成（按需）

7. 安装并配置通信通道（Telegram/Discord/Slack）
8. 配置 DM 策略（`pairing` / `allowlist` / `open`）
9. 安装搜索提供商插件
10. 安装 Chromium（如需浏览器自动化）

### 第三阶段：生产强化（生产环境）

11. 配置监控（OTel + Prometheus + Grafana）
12. 配置防火墙（UFW）和 SSL
13. 安装 Tailscale 替代公网暴露
14. 配置 Secret 管理（Vault / SecretRef）
15. 启用 Skill Workshop 治理
16. 配置 cron 作业自动化
17. 设置告警规则

---

## 十四、常见故障排查

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| `SyntaxError: Unexpected token` | Node.js 版本过低 | 升级到 Node 22.14+ |
| `sharp build error` | 缺少 build-essential | `sudo apt install build-essential` |
| `Module not found` | 插件依赖缺失 | `openclaw doctor --fix` |
| Gateway 无法启动 | 端口占用 | 检查端口 `lsof -i :18789` |
| 沙箱启动失败 | Docker 未安装/未启动 | 安装 Docker 并加入 docker 组 |
| 高内存占用 | 模型过大或并发过多 | 使用更小的模型或减少并发 |
| API Key 无效 | 密钥过期或额度不足 | 检查密钥状态和账单 |
| 技能依赖缺失 | 缺少 Python 包或系统工具 | 查看技能 manifest.yaml，安装缺失项 |

---

## 十五、版本升级注意事项

### 升级前检查

```bash
# 1. 备份配置
cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.json.backup

# 2. 运行 doctor 检查
openclaw doctor --deep

# 3. 查看 changelog
openclaw changelog

# 4. 升级
openclaw update

# 5. 运行自动修复
openclaw doctor --fix

# 6. 重启网关
openclaw gateway restart
```

### 近期重要变更（2026 年）

| 版本 | 变更 | 影响 |
|------|------|------|
| 2026.6.1 | Skill Workshop 正式发布 | 技能需要审批流程 |
| 2026.5.12 | 多个插件移出核心包 | 需要手动安装 bedrock/vertex/slack 等 |
| 2026.4.29 | NVIDIA 提供商接入 | GPU 加速选项 |
| 2026.4.24 | Voice Call 电话功能 | 需要 Twilio 配置 |
| 2026.4.10 | Codex 提供商内置 | 编程助手优化 |
| 2026.3.31 | 插件架构重构 | 插件外部化，独立安装/更新 |
| 2026.3.28 | xAI Grok 内置 | 新增搜索提供商 |
| 2026.3.24 | OpenAI 兼容网关 | 支持 /v1/models 和 /v1/embeddings |
| 2026.3.22 | ClawHub 原生安装 | 插件生态扩展 |
| 2026.1.29 | 强制 Gateway 认证 | 安全漏洞修复 (CVE-2026-25253) |

---

> **文档说明**: 本指南基于 OpenClaw 官方文档、GitHub Releases Changelog 及社区最佳实践整理。OpenClaw 发展非常迅速，建议定期运行 `openclaw doctor` 和 `openclaw update` 保持最新，并关注 [官方文档](https://docs.openclaw.ai) 获取最新变更。
