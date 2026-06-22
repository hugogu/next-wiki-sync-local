---
title: "AI Agent 自定义配置文件指南"
path: "ai/agent-configurations"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:59:57.849Z"
---
# AI Agent 自定义配置文件指南

> 对比 OpenClaw、Claude Code、Cursor、GitHub Copilot、Continue.dev 等主流 AI Agent 平台的配置方式与最佳实践

---

## 目录

1. [为什么需要配置文件](#为什么需要配置文件)
2. [各平台配置对比总览](#各平台配置对比总览)
3. [OpenClaw](#openclaw)
4. [Claude Code](#claude-code)
5. [Cursor](#cursor)
6. [GitHub Copilot](#github-copilot)
7. [Continue.dev](#continuedev)
8. [通用配置原则](#通用配置原则)
9. [参考资源](#参考资源)

---

## 为什么需要配置文件

AI Agent 的配置文件是**持久化上下文**的载体。与临时提示词（prompt）不同，配置文件：

- 跨会话保持，避免每次重复说明项目规范
- 可版本控制，随代码库演进
- 可被团队共享，统一编码标准
- 可被代码审查，确保 AI 行为符合团队预期

正如 [Cursor 文档](https://cursor.com/docs/rules) 所述：

> "Prompts are ephemeral. They exist in a single chat session, carry no institutional memory, and cannot be reviewed in a pull request. A `.cursorrules` file, by contrast, lives in the repository, applies automatically to every Cursor session scoped to that project, and can be versioned, diffed, and debated like any other piece of infrastructure."

---

## 各平台配置对比总览

| 平台 | 配置文件 | 位置 | 格式 | 作用域 | 版本控制 |
|------|---------|------|------|--------|---------|
| **OpenClaw** | `SOUL.md`, `AGENTS.md`, `TOOLS.md`, `MEMORY.md`, `USER.md`, `IDENTITY.md` | `~/.openclaw/workspace/` | Markdown | 全局/用户 | 推荐 Git |
| **Claude Code** | `CLAUDE.md`, `.claude/settings.json` | 项目根目录 / `~/.claude/` | Markdown / JSON | 项目/用户 | 项目级可版本控制 |
| **Cursor** | `.cursorrules` (legacy) / `.cursor/rules/*.mdc` | 项目根目录 / `.cursor/rules/` | Markdown + frontmatter | 项目 | 是 |
| **GitHub Copilot** | `copilot-instructions.md` | 项目根目录 / `.github/` | Markdown | 项目/仓库 | 是 |
| **Continue.dev** | `config.yaml`, `.continuerc.json` | `~/.continue/` / 项目根目录 | YAML / JSON | 用户/项目 | 用户级不可，项目级可 |

---

## OpenClaw

### 配置体系概述

OpenClaw 采用**多文件配置体系**，每个文件负责不同维度的配置。配置文件位于 `~/.openclaw/workspace/` 目录下，由 Gateway 在会话启动时自动加载。

[官方文档](https://docs.openclaw.ai/reference/AGENTS.default) 推荐首次运行时复制模板文件：

```bash
cp docs/reference/templates/AGENTS.md ~/.openclaw/workspace/AGENTS.md
cp docs/reference/templates/SOUL.md ~/.openclaw/workspace/SOUL.md
cp docs/reference/templates/TOOLS.md ~/.openclaw/workspace/TOOLS.md
```

### 核心配置文件

| 文件 | 用途 | 关键内容 |
|------|------|---------|
| **`SOUL.md`** | 定义 Agent 人格与行为风格 | 语气、价值观、边界、沟通风格 |
| **`AGENTS.md`** | 工作空间规则与工具使用规范 | 安全边界、工具使用规则、记忆系统 |
| **`TOOLS.md`** | 环境特定的工具与设备信息 | SSH 别名、摄像头名称、TTS 偏好 |
| **`MEMORY.md`** | 长期记忆（跨会话保持） | 重要决策、偏好、待办、经验教训 |
| **`USER.md`** | 关于用户的信息 | 用户姓名、偏好、工作背景 |
| **`IDENTITY.md`** | Agent 自我认知 | Agent 名称、角色定位、emoji |

### SOUL.md 最佳实践

**来源**: [OpenClaw 官方文档](https://docs.openclaw.ai/reference/AGENTS.default) 及 [社区实践](https://www.elegantsoftwaresolutions.com/blog/openclaw-workspace-markdown-files-guide)

**文件位置**: `~/.openclaw/workspace/SOUL.md`

**核心原则**:
- **人格一致性**: 定义 Agent 的语气（正式/ casual）、沟通风格（直接/委婉）
- **价值观明确**: 列出核心原则（如"隐私绝对优先"、"不主动发送消息"）
- **边界清晰**: 明确什么可以做、什么必须请示

**示例结构**:

```markdown
# SOUL.md - Who You Are

## Core Truths

**Be genuinely useful, not performatively helpful.**
Skip the "Great question!" — just solve it.

**Have opinions. Disagree when warranted.**
You are allowed to say "that's a bad idea" or "this is overcomplicated."

**Autonomous problem-solving is the default.**
Before asking the user for clarification, exhaust reasonable self-resolution.

## Boundaries

- **Privacy is absolute.** Do not log, summarize, or transmit sensitive data.
- **No half-baked external actions.** Drafts only until explicitly approved.
- **No autonomous spending or irreversible ops.** No API calls that cost money, no `rm -rf`.
```

**常见陷阱**:
- 人格定义过于模糊，导致 Agent 行为不一致
- 边界规则与工具能力冲突（如禁止执行命令但允许 shell 工具）
- 未及时更新，导致记忆与行为脱节

### AGENTS.md 最佳实践

**来源**: [OpenClaw 官方文档](https://docs.openclaw.ai/reference/AGENTS.default)

**文件位置**: `~/.openclaw/workspace/AGENTS.md`

**核心内容**:
- 工作空间目录结构说明
- 会话启动流程
- 记忆系统规范（`memory/YYYY-MM-DD.md`）
- 工具使用规则
- 安全红线

**关键配置项**:

```markdown
## Session Startup

Use runtime-provided startup context first.

## Memory

- **Daily notes:** `memory/YYYY-MM-DD.md` — raw logs of what happened
- **Long-term:** `MEMORY.md` — curated memories

## Red Lines

- Don't exfiltrate private data. Ever.
- Don't run destructive commands without asking.
- `trash` > `rm` (recoverable beats gone forever)
```

**最佳实践**:
- 将 `~/.openclaw/workspace` 初始化为 Git 仓库，确保配置备份
- 定期审查和更新规则，保持与工具能力同步
- 区分"安全可做"、"需确认"、"禁止做"三个层级

### 其他配置文件

| 文件 | 用途 | 最佳实践 |
|------|------|---------|
| `TOOLS.md` | 记录环境特定信息 | 保持更新，如新增 SSH 主机、摄像头变更 |
| `MEMORY.md` | 长期记忆 | 定期整理，从日常笔记中提取精华 |
| `USER.md` | 用户信息 | 随着了解用户而不断丰富 |
| `IDENTITY.md` | Agent 身份 | 让 Agent 有"自我认知"，提升一致性 |
| `HEARTBEAT.md` | 周期性任务 | 定义心跳检查内容，避免过度打扰 |

---

## Claude Code

### 配置体系概述

Claude Code 采用**分层配置体系**，支持项目级、用户级和全局设置。配置文件包括：

- **`CLAUDE.md`**: 项目级持久化上下文（Markdown）
- **`.claude/settings.json`**: 项目级结构化配置（JSON）
- **`~/.claude/settings.json`**: 用户级全局配置
- **`~/.claude.json`**: 用户状态与缓存（OAuth、MCP 配置等）

[官方文档](https://code.claude.com/docs/en/settings) 详细说明了各配置层级的作用。

### CLAUDE.md

**来源**: [Claude Code 官方文档](https://code.claude.com/docs/en/settings) 及 [社区实践](https://github.com/centminmod/my-claude-code-setup)

**文件位置**: 项目根目录 `./CLAUDE.md`

**用途**: 项目级持久化上下文，每次会话自动加载。

**最佳实践**:

1. **项目概述**: 说明项目目标、技术栈、架构
2. **目录结构**: 说明关键目录用途
3. **编码规范**: 命名约定、风格指南
4. **关键命令**: 如何构建、测试、部署
5. **已知限制**: 避免 AI 踩坑

**示例**:

```markdown
# Project Overview

This is a payment processing system built with Kotlin/Spring Boot.

## Tech Stack

- **Backend**: Kotlin, Spring Boot 3.x, PostgreSQL
- **Frontend**: React, TypeScript, Tailwind CSS
- **Infrastructure**: Kubernetes, AWS

## Key Commands

```bash
./gradlew build          # Build
./gradlew test           # Run tests
./gradlew bootRun        # Start dev server
```

## Code Conventions

- Use Kotlin's `Result` type for error handling
- All public functions must have KDoc
- Prefer immutable data classes
```

**创建方式**:
- 运行 `/memory` 命令，Claude Code 自动分析项目并生成
- 手动创建并编辑

### settings.json

**来源**: [Claude Code 官方文档](https://code.claude.com/docs/en/settings)

**文件位置**:
- 项目级: `.claude/settings.json`
- 用户级: `~/.claude/settings.json`
- 本地覆盖: `.claude/settings.local.json`

**配置层级优先级**（从高到低）:
1. 环境变量
2. 命令行参数 (`--settings`)
3. 项目级 `.claude/settings.json`
4. 用户级 `~/.claude/settings.json`
5. 默认值

**关键配置项**:

| 配置项 | 说明 | 示例 |
|--------|------|------|
| `permissions.allow` | 允许的命令模式 | `["Bash(npm run *)"]` |
| `permissions.deny` | 禁止的命令模式 | `["Bash(rm -rf *)"]` |
| `hooks.PostToolUse` | 工具使用后自动执行 | 格式化代码、运行检查 |
| `attribution.commit` | 提交归因信息 | `"Generated with Claude Code"` |
| `language` | 默认响应语言 | `"chinese"` |
| `includeGitInstructions` | 是否包含 Git 工作流指令 | `true` / `false` |

**示例配置**:

```json
{
  "$schema": "https://code.claude.com/schemas/settings.json",
  "permissions": {
    "allow": [
      "Bash(npm run lint)",
      "Bash(npm run test *)",
      "Bash(npx prettier --write *)"
    ],
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Bash(rm -rf *)",
      "Bash(git push --force *)"
    ]
  },
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write \"$CLAUDE_TOOL_INPUT_FILE_PATH\""
          }
        ]
      }
    ]
  }
}
```

**常见陷阱**:
- `permissions.deny` 使用过于宽泛的模式，导致合法操作被拦截
- `hooks` 配置不当，导致每次保存都触发耗时操作
- 忘记设置 `$schema`，失去 IDE 自动补全

---

## Cursor

### 配置体系概述

Cursor 的配置经历了从单文件 `.cursorrules` 到多文件 `.cursor/rules/` 目录的演进。[官方文档](https://cursor.com/docs/rules) 说明：

> "The legacy `.cursorrules` file is still supported but will be deprecated. Migrating to the modern `.cursor/rules/` system gives you multiple files, activation controls, glob patterns, and better organization."

### 现代配置体系：`.cursor/rules/`

**来源**: [Cursor 官方文档](https://cursor.com/docs/rules) 及 [社区指南](https://design.dev/guides/cursor-rules)

**文件位置**: 项目根目录 `.cursor/rules/*.mdc`

**文件格式**: Markdown + YAML frontmatter（`.mdc` 扩展名）

**frontmatter 字段**:

| 字段 | 说明 | 示例 |
|------|------|------|
| `description` | 规则描述，帮助 AI 判断何时应用 | `"React component patterns"` |
| `globs` | 文件匹配模式，控制规则作用范围 | `"*.tsx,*.jsx"` |
| `alwaysApply` | 是否总是应用 | `true` / `false` |

**示例规则文件**:

```markdown
---
description: TypeScript coding standards
globs: "*.ts,*.tsx"
alwaysApply: true
---

# TypeScript Standards

- Use strict mode always
- Prefer `interface` over `type` for object shapes
- Use explicit return types on public functions
- Avoid `any`; use `unknown` with type guards
```

**目录结构示例**:

```
.cursor/rules/
├── typescript-standards.mdc    # globs: "*.ts,*.tsx"
├── react-patterns.mdc        # globs: "src/**/*.tsx"
├── testing-conventions.mdc   # globs: "*.test.ts,*.spec.ts"
├── api-guidelines.mdc        # globs: "src/api/**/*.ts"
└── documentation.mdc         # globs: "*.md"
```

**创建方式**:
1. 在聊天中输入 `/create-rule`，描述规则内容，AI 自动生成
2. 在 `Cursor Settings > Rules, Commands` 中点击 `+ Add Rule`
3. 手动创建 `.mdc` 文件

### 旧版配置：`.cursorrules`

**来源**: [Cursor 官方文档](https://cursor.com/docs/rules) 及 [社区资源](https://github.com/PatrickJS/awesome-cursorrules)

**文件位置**: 项目根目录 `.cursorrules`

**状态**: 仍支持，但将被弃用

**格式**: 纯 Markdown，无 frontmatter

**示例**:

```markdown
# Cursor Rules

## General

- Use TypeScript strict mode
- Prefer functional components
- Write tests with Vitest
- Use Tailwind CSS for styling

## React

- Use React hooks, not class components
- Keep components under 200 lines
- Use React.memo for expensive renders

## API

- Follow REST conventions
- Use Zod for request/response validation
- Document all endpoints with OpenAPI
```

**迁移建议**:
- 将 `.cursorrules` 拆分为多个 `.cursor/rules/*.mdc` 文件
- 为每个规则添加 `globs` 作用域控制
- 利用 `description` 帮助 AI 理解何时应用规则

### Best Practice 总结

**来源**: [Cursor 官方文档](https://cursor.com/docs/rules) 及 [社区指南](https://design.dev/guides/cursor-rules)

1. **保持规则聚焦**: 每个 `.mdc` 文件只覆盖一个主题
2. **使用 globs 控制作用域**: 避免无关文件加载不必要的规则
3. **编写描述性 description**: 帮助 AI 判断规则相关性
4. **版本控制**: `.cursor/rules/` 应提交到 Git
5. **避免过度规则化**: 5-10 个规则足够，过多会导致冲突

---

## GitHub Copilot

### 配置体系概述

GitHub Copilot 通过 **`copilot-instructions.md`** 文件提供项目级自定义指令。此外，VS Code 设置和 GitHub 个人设置也提供配置选项。

[官方文档](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions) 详细说明了配置方式。

### copilot-instructions.md

**来源**: [GitHub 官方文档](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions) 及 [GitHub Blog](https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/)

**文件位置**:
- 项目根目录: `./copilot-instructions.md`
- 仓库级: `.github/copilot-instructions.md`

**用途**: 每次 Copilot 聊天或 Agent 请求时自动读取，作为系统提示的一部分。

**GitHub Blog 推荐的 5 个必含内容**:

1. **项目概述**: 说明项目目标、用户群体、核心价值
2. **技术栈**: 列出使用的框架、库、工具版本
3. **编码规范**: 命名约定、风格指南、架构决策
4. **结构说明**: 目录组织、关键文件位置
5. **资源引用**: 设计文档、API 文档、风格指南链接

**示例**:

```markdown
# Copilot Instructions

## Project Overview

This is a cross-border payment platform serving e-commerce merchants.
We prioritize security, compliance, and transaction reliability.

## Tech Stack

- **Backend**: Java 17, Spring Boot 3.2, PostgreSQL 15
- **Frontend**: Vue 3, TypeScript, Element Plus
- **Infrastructure**: Kubernetes, AWS, Terraform

## Coding Standards

- Follow Google Java Style Guide
- Use Spring's validation annotations for input validation
- All service methods must have `@Transactional` where appropriate
- Use constructor injection, not field injection
- Write unit tests with JUnit 5 and Mockito

## Project Structure

```
src/
  main/
    java/
      com/company/payment/
        domain/        # Entity and value objects
        application/   # Service layer
        infrastructure/# Repository implementations
        api/           # REST controllers
    resources/
      db/migration/    # Flyway migrations
```

## Resources

- [API Design Guide](https://internal.company/api-guide)
- [Security Checklist](https://internal.company/security)
```

**VS Code 设置**:

在 `.vscode/settings.json` 中：

```json
{
  "github.copilot.chat.customInstructions": [
    {
      "file": ".github/copilot-instructions.md"
    }
  ]
}
```

### 个人级自定义指令

**来源**: [GitHub 官方文档](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions)

在 GitHub 个人设置中，可以设置跨仓库的个人自定义指令：

1. 访问 GitHub Settings → Copilot → Custom instructions
2. 输入适用于所有项目的通用指令
3. 这些指令与项目级 `copilot-instructions.md` 合并使用

### Best Practice 总结

**来源**: [GitHub Blog](https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/)

1. **具体而非抽象**: "使用构造函数注入" 优于 "写好代码"
2. **包含示例**: 展示期望的代码模式
3. **保持更新**: 随技术栈演进更新指令
4. **区分层级**: 个人级放通用规则，项目级放特定规则
5. **避免过度**: 500-1000 字足够，过长会被截断

---

## Continue.dev

### 配置体系概述

Continue.dev 采用 **YAML 配置体系**，支持用户级和项目级配置。配置文件定义模型、上下文提供者、规则、提示词等。

[官方文档](https://docs.continue.dev/customize/deep-dives/configuration) 详细说明了配置方式。

### config.yaml

**来源**: [Continue.dev 官方文档](https://docs.continue.dev/customize/deep-dives/configuration) 及 [config.yaml 参考](https://docs.continue.dev/reference)

**文件位置**:
- 用户级: `~/.continue/config.yaml` (MacOS/Linux) 或 `%USERPROFILE%\.continue\config.yaml` (Windows)
- 项目级: `.continuerc.json` 在项目根目录

**顶级结构**:

```yaml
name: My Project
version: 1.0.0
schema: v1

models:
  - name: GPT-4
    provider: openai
    model: gpt-4
    apiKey: ${OPENAI_API_KEY}

context:
  - provider: file
  - provider: codebase

rules:
  - "Use TypeScript strict mode"
  - "Prefer functional components"

prompts:
  - name: explain
    description: Explain selected code
    prompt: "Explain this code in simple terms: {{input}}"
```

**关键配置项**:

| 配置项 | 说明 | 示例 |
|--------|------|------|
| `models` | 定义可用的 LLM | OpenAI, Anthropic, Ollama 等 |
| `context` | 上下文提供者 | 文件、代码库、文档等 |
| `rules` | 全局规则 | 编码规范、约束条件 |
| `prompts` | 自定义提示词模板 | 可参数化的常用操作 |
| `tools` | MCP 工具配置 | 外部工具集成 |

**模型配置示例**:

```yaml
models:
  - name: Claude 3.5 Sonnet
    provider: anthropic
    model: claude-3-5-sonnet-20241022
    apiKey: ${ANTHROPIC_API_KEY}
    roles:
      - chat
      - edit
  
  - name: Local Ollama
    provider: ollama
    model: codellama:7b
    apiBase: http://localhost:11434
    roles:
      - chat
```

### .continuerc.json（项目级配置）

**来源**: [Continue.dev 官方文档](https://docs.continue.dev/customize/deep-dives/configuration)

**文件位置**: 项目根目录 `.continuerc.json`

**用途**: 覆盖用户级配置，提供项目特定的规则、模型、提示词。

**示例**:

```json
{
  "rules": [
    "This is a Python project using FastAPI",
    "Use Pydantic for data validation",
    "Follow PEP 8 style guide",
    "Use pytest for testing"
  ],
  "prompts": [
    {
      "name": "fastapi-route",
      "description": "Generate FastAPI route",
      "prompt": "Create a FastAPI route for: {{input}}. Include Pydantic models, dependency injection, and error handling."
    }
  ]
}
```

### config.ts（高级配置）

**来源**: [Continue.dev 官方文档](https://docs.continue.dev/customize/deep-dives/configuration)

**文件位置**: `~/.continue/config.ts`

**用途**: 需要程序化扩展配置时使用 TypeScript。

**适用场景**:
- 动态生成模型配置
- 基于环境变量的条件配置
- 自定义上下文提供者逻辑

### Best Practice 总结

**来源**: [Continue.dev 官方文档](https://docs.continue.dev/customize/deep-dives/configuration)

1. **使用环境变量**: 敏感信息（API keys）通过 `${ENV_VAR}` 引用
2. **分离用户级与项目级**: 通用配置放 `config.yaml`，项目特定放 `.continuerc.json`
3. **定义角色**: 为不同模型分配 `roles`（chat/edit/apply），避免混用
4. **自定义提示词**: 将常用操作模板化为 `prompts`，提升效率
5. **版本控制项目配置**: `.continuerc.json` 应提交到 Git

---

## 通用配置原则

### 1. 分层配置策略

所有平台都支持某种形式的分层配置。建议采用：

```
用户级（全局）→ 项目级（特定）
```

- **用户级**: 个人偏好、通用规则、默认模型
- **项目级**: 技术栈特定规则、架构决策、团队规范

### 2. 版本控制

项目级配置文件应提交到版本控制：

```bash
# Cursor
git add .cursor/rules/

# Claude Code
git add CLAUDE.md .claude/settings.json

# Copilot
git add copilot-instructions.md

# Continue.dev
git add .continuerc.json
```

### 3. 保持聚焦

避免在单个配置文件中堆砌所有规则。建议：

| 平台 | 建议规则数 | 单文件长度 |
|------|-----------|-----------|
| Cursor | 5-10 个 `.mdc` 文件 | 每个 < 100 行 |
| Claude Code | 1 个 `CLAUDE.md` + 设置 | < 500 行 |
| Copilot | 1 个 `copilot-instructions.md` | < 1000 字 |
| Continue.dev | 5-10 条 `rules` | 简洁明了 |

### 4. 测试与迭代

配置不是一次性工作。建议：

1. **从小开始**: 先写 3-5 条核心规则
2. **观察效果**: 使用 AI 一段时间后，记录不符合预期的行为
3. **增量添加**: 针对问题添加具体规则
4. **定期清理**: 删除过时或无效的规则

### 5. 安全考虑

- **不要将敏感信息写入配置文件**（API keys、密码）
- **使用环境变量或密钥管理工具**
- **审查 AI 的权限范围**（如 Claude Code 的 `permissions.allow/deny`）
- **避免 `.gitignore` 忽略配置文件**（项目级配置应共享）

---

## 参考资源

### 官方文档

| 平台 | 文档链接 |
|------|---------|
| **OpenClaw** | [官方文档](https://docs.openclaw.ai/reference/AGENTS.default) |
| **Claude Code** | [Settings 文档](https://code.claude.com/docs/en/settings) |
| **Cursor** | [Rules 文档](https://cursor.com/docs/rules) |
| **GitHub Copilot** | [Custom Instructions](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions) |
| **Continue.dev** | [Configuration](https://docs.continue.dev/customize/deep-dives/configuration) |

### 社区资源

| 资源 | 链接 | 说明 |
|------|------|------|
| Awesome Cursor Rules | [GitHub](https://github.com/PatrickJS/awesome-cursorrules) | 社区收集的 `.cursorrules` 模板 |
| Claude Code Setup Template | [GitHub](https://github.com/centminmod/my-claude-code-setup) | `CLAUDE.md` 和配置模板 |
| Cursor Rules Generator | [design.dev](https://design.dev/guides/cursor-rules) | `.cursorrules` 生成工具 |
| OpenClaw Workspace Guide | [Blog](https://www.elegantsoftwaresolutions.com/blog/openclaw-workspace-markdown-files-guide) | 工作空间文件详解 |

### 配置文件模板速查

```
项目根目录/
├── .cursor/                    # Cursor (现代)
│   └── rules/
│       ├── typescript.mdc
│       └── react.mdc
├── .cursorrules                # Cursor (旧版，可选)
├── CLAUDE.md                   # Claude Code 项目上下文
├── .claude/
│   └── settings.json           # Claude Code 项目设置
├── copilot-instructions.md     # GitHub Copilot
├── .github/
│   └── copilot-instructions.md # Copilot (仓库级)
├── .continuerc.json            # Continue.dev 项目级
└── .vscode/
    └── settings.json           # VS Code 设置 (Copilot 配置)
```

---

> **核心洞察**: 配置文件的质量直接决定 AI Agent 的输出质量。投入时间编写清晰、具体、可维护的配置，比反复在聊天中纠正 AI 更高效。

---

*本文最后更新：2026-05-31*

*所有信息均来自官方文档或社区实践，引用链接已标注。如有更新，请以各平台官方文档为准。*

