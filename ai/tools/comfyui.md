---
title: "ComfyUI：节点式 AI 图像生成工作流"
path: "ai/tools/comfyui"
locale: "zh"
version: 1
publishedAt: "2026-06-21T11:58:44.077Z"
---
# ComfyUI：节点式 AI 图像生成工作流

## 概述

ComfyUI 是目前最强大、最模块化的扩散模型图形界面和后端引擎。它采用节点图（Node Graph）/流程图（Flowchart）接口，让用户无需编写代码即可创建和实验复杂的 AI 生成工作流。ComfyUI 最初作为 Stable Diffusion 的可视化编排工具诞生，如今已发展成为支持图像、视频、3D 模型、音频等多种模态的通用 AI 创作引擎。

ComfyUI 由 comfyanonymous 开发并于 2023 年初开源，托管在 GitHub 的 [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) 组织下，拥有超过 70,000 颗星标和庞大的社区生态。它遵循周发布周期（约每 2 周一个主要稳定版本），保持与最新开源模型的高度同步。

## 核心架构

### 节点图（Node Graph）接口

ComfyUI 的核心创新在于其节点图接口。每个节点代表 AI pipeline 中的一个独立功能单元——加载模型、编写提示词、采样、解码、后处理等。节点之间通过连接线传递数据，形成一个完整的执行流程图。

**基本节点类型：**

| 节点类型 | 功能 | 示例 |
|---------|------|------|
| **Checkpoint Loader** | 加载 Stable Diffusion 模型 | 加载 SDXL、SD3.5、Flux 等 |
| **CLIP Text Encode** | 将文本提示词编码为向量 | 正面/负面提示词 |
| **KSampler** | 执行采样步骤 | 设置步数、CFG、采样器类型 |
| **VAE Decode** | 将潜在表示解码为图像 | 将 latents 转为 RGB 图像 |
| **VAE Encode** | 将图像编码为潜在表示 | 用于 img2img |
| **VAE Loader** | 加载 VAE 模型 | 选择专用 VAE |
| **Preview Image** | 显示生成的图像 | 实时预览输出 |
| **Save Image** | 保存生成的图像到磁盘 | PNG/WebP 格式输出 |

**工作流执行机制：**

ComfyUI 采用异步队列系统（Asynchronous Queue System）管理工作流执行。当用户提交一个工作流时，系统会自动分析节点间的依赖关系，只重新执行发生变更的部分，大大提升了迭代效率。

```python
# 工作流执行的核心思想
# 1. 解析节点图的 DAG（有向无环图）
# 2. 识别发生变更的节点路径
# 3. 仅重新执行变更路径上的节点
# 4. 缓存未变部分的结果
```

### 智能内存管理

ComfyUI 的突出优势之一是其智能内存管理机制。它能够自动在模型执行过程中进行智能卸载（smart offloading），使得低至 1GB VRAM 的 GPU 也能够运行大型模型。具体优化包括：

- **模型按需加载**：只在需要时加载模型到 GPU 显存
- **执行后自动卸载**：节点执行完毕后自动将模型移出显存
- **CPU-GPU 协同**：在显存不足时自动切换到 CPU 计算（--cpu 模式）
- **模型权重精度控制**：支持 fp16、fp32 等多种精度

### 支持的操作系统与 GPU

ComfyUI 支持所有主流操作系统和 GPU 类型：

- **操作系统**：Windows、Linux、macOS（原生与桌面应用版本）
- **GPU**：NVIDIA CUDA、AMD ROCm、Intel Arc、Apple Silicon (MPS)、Ascend NPU
- **无 GPU 模式**：`--cpu` 参数可在纯 CPU 环境下运行（速度较慢）

## 支持的模型生态

ComfyUI 是当前支持模型最广泛的 AI 创作工具，覆盖图像、视频、音频和 3D 领域。

### 图像模型

| 模型家族 | 版本系列 | 特点 |
|---------|---------|------|
| **Stable Diffusion** | SD1.x, SD2.x, SDXL | 经典开源文生图模型 |
| **SD3 / SD3.5** | Stability AI 最新系列 | 高理解力、MMDiT 架构 |
| **Flux / Flux 2** | Black Forest Labs | 顶级图像质量、超逼真 |
| **Stable Cascade** | Stability AI | 三阶段级联生成架构 |
| **PixArt / PixArt Sigma** | 华为 | 高效 Transformer 架构 |
| **AuraFlow** | Fal.ai | 开源流匹配模型 |
| **HunyuanDiT / Hunyuan Image 2.1** | 腾讯 | 中文优化 DiT 模型 |
| **Lumina Image 2.0** | Alpha-VLLM | 新一代高质量图像生成 |
| **HiDream / HiDream E1.1** | HiDream.AI | 高分辨率图像编辑 |
| **Qwen Image** | 阿里巴巴 | Qwen 大模型视觉扩展 |

### 视频模型

ComfyUI 是目前最流行的 AI 视频生成平台之一，支持的视频模型包括：

| 模型 | 特点 | 开发者 |
|------|------|--------|
| **Stable Video Diffusion** | 图像转视频、视频帧插值 | Stability AI |
| **Hunyuan Video / Hunyuan Video 1.5** | 高画质长视频、中文优化 | 腾讯 |
| **Wan 2.1 / Wan 2.2** | 高质量文本到视频 | 阿里巴巴 |
| **Mochi** | 开源视频生成 | Genmo |
| **LTX-Video** | 快速轻量级视频生成 | Lightricks |

### 音频模型

- **Stable Audio**：Stability AI 的文本到音频生成模型
- **ACE Step**：阿里巴巴的音效生成模型

### 3D 模型

- **Hunyuan3D 2.0**：腾讯的文本/图像到 3D 模型生成

### 图像编辑模型

- **Omnigen 2**：全能图像编辑
- **Flux Kontext**：上下文感知图像编辑
- **Qwen Image Edit**：基于指令的图像编辑

## 核心功能详解

### 1. 节点化工作流

ComfyUI 的节点接口提供了前所未有的灵活性和可见性：

- **完全可视化**：每个处理步骤清晰可见，每个参数都能精确控制
- **复用与分享**：工作流可以保存为 JSON 文件，也可以从生成的 PNG/WebP 文件中提取
- **条件分支**：支持根据条件执行不同路径的复杂工作流
- **分层设计**：从简单的文生图到复杂的多模型协作流水线

### 2. 高级图像处理

**区域组合（Area Composition）：**
支持在图像的不同区域使用不同的提示词，实现精确的布局控制。用户可以通过区域掩码指定每个区域的内容，适合复杂构图。

**修复与扩展（Inpainting & Outpainting）：**
内置完整的修复支持，兼容常规修复模型和专用修复模型（如 SD1.x Inpaint、SDXL Inpaint 等）。

**超分辨率（Upscaling）：**
支持多种超分模型：
- ESRGAN 系列（ESRGAN、Real-ESRGAN）
- SwinIR / Swin2SR
- 自定义超分模型

### 3. 条件控制

**ControlNet 与 T2I-Adapter：**
全面的 ControlNet 支持，包括：
- Canny 边缘检测控制
- Depth（深度图）控制
- Pose（姿态）控制
- Scribble（草图）控制
- IP-Adapter（图像提示适配器）
- 自定义 ControlNet 模型

**LoRA 与微调：**
原生支持 LoRA（Low-Rank Adaptation）：
- 常规 LoRA
- LoCON（LoRA with CP decomposition）
- LoHA（LoRA with Hadamard product）
- 同时加载多个 LoRA 并控制权重
- 权重合并与分层控制

### 4. 模型合并（Model Merging）

内置模型合并功能，支持：
- 加权求和合并
- 插值合并
- Block-wise 合并
- 多模型混合

### 5. 高级采样技术

支持的采样器类型覆盖主流算法：
- DDIM、PLMS
- DPM++ 系列（DPM++ 2M、DPM++ 2S Karras 等）
- Euler / Euler Ancestral
- LCM（Latent Consistency Models）
- 支持 CFG 缩放、调度器选择等精细控制

### 6. 嵌入与文本反转（Embeddings / Textual Inversion）

加载和使用自定义 embeddings 进行风格化控制。

### 7. API 模式

ComfyUI 提供完整的 API 端点，可无缝集成到生产管线中：

```python
import requests
import json

# 通过 API 提交工作流
workflow = {
    "prompt": ...,
    "client_id": "my_app"
}
response = requests.post(
    "http://localhost:8188/prompt",
    json=workflow
)
```

## 自定义节点生态

ComfyUI 最强大的优势之一是其高度活跃的自定义节点生态系统。截至 2025 年，社区已开发数千个自定义节点，极大扩展了 ComfyUI 的功能边界。

### 核心自定义节点

| 节点包 | 功能描述 |
|--------|---------|
| **ComfyUI-Manager** | 节点管理器：一键安装/删除/更新/禁用自定义节点，提供节点搜索、依赖解析、版本检测 |
| **ComfyUI Impact Pack** | 图像编辑与处理工具集，提供更丰富的后处理节点 |
| **ComfyUI Workflow Component Pack** | 工作流组件集，简化复杂工作流构建 |
| **rgthree's ComfyUI Nodes** | 常用实用节点，如路由、选择器、条件控制 |
| **Efficiency Nodes** | 高效节点集，减少工作流中的冗余连接 |
| **WAS Node Suite** | 全面的工具节点套件，涵盖图像处理、文本处理等 |

### ComfyUI-Manager 详解

ComfyUI-Manager 是安装 ComfyUI 后最优先推荐安装的自定义节点。核心功能：

1. **节点搜索与安装**：内置搜索界面，可浏览和安装社区节点
2. **依赖自动解析**：自动处理节点所需 Python 依赖
3. **节点更新检测**：检测已安装节点的可用更新
4. **缺失节点检测**：加载共享工作流时自动识别缺失节点并提供安装建议
5. **模型下载**：内置模型下载中心

在 ComfyUI Desktop 版本中，ComfyUI-Manager 已默认集成安装。

### 自定义节点开发

ComfyUI 提供了清晰的自定义节点开发文档，开发者可以通过 Python 创建自己的节点：

```python
# 自定义节点示例
class MyCustomNode:
    @classmethod
    def INPUT_TYPES(s):
        return {
            "required": {
                "input_images": ("IMAGE",),
                "intensity": ("FLOAT", {
                    "default": 1.0,
                    "min": 0.0,
                    "max": 10.0,
                    "step": 0.1
                }),
            }
        }
    
    RETURN_TYPES = ("IMAGE",)
    FUNCTION = "process"
    CATEGORY = "custom/image"
    
    def process(self, input_images, intensity):
        # 自定义处理逻辑
        return (processed_images,)
```

## 安装与配置

### 桌面版（推荐）

ComfyUI Desktop 提供 Windows 和 macOS 的图形化安装程序，一键安装，内置 ComfyUI-Manager。

- **Windows**：下载 `.exe` 安装包
- **macOS**：下载 `.dmg` 安装包

### 便携版（Portable）

适用于 Linux 和需要手动控制的用户：

```bash
# Linux 安装
git clone https://github.com/Comfy-Org/ComfyUI.git
cd ComfyUI
pip install -r requirements.txt
python main.py

# 指定额外模型路径
# 编辑 extra_model_paths.yaml 配置搜索路径
```

### 云端版本

对于没有本地 GPU 的用户，ComfyUI 提供官方付费云版本，以及多种第三方云服务：

- **Shakker AI**：在线 ComfyUI 工作流管理器，无需本地部署
- **Replicate**：云端 API 部署
- **RunPod / Vast.ai**：GPU 云实例部署

## 工作流示例

### 示例 1：基础文生图

最简单的 ComfyUI 工作流：

1. **Checkpoint Loader** → 加载 SDXL 模型
2. **CLIP Text Encode**（正面提示词）→ 输入"a beautiful mountain landscape, photorealistic"
3. **CLIP Text Encode**（负面提示词）→ 输入"blurry, low quality, distorted"
4. **KSampler** → 连接模型和提示词输出，设置步数 20、CFG 7.5
5. **VAE Decode** → 连接 KSampler 输出
6. **Preview Image** / **Save Image** → 输出结果

### 示例 2：ControlNet 深度图控制

适合保持人物姿态一致性的工作流：

1. 加载基础模型
2. 加载深度 ControlNet 模型
3. 输入参考图片 → 提取深度图
4. **ControlNet Apply** → 连接深度图和采样器
5. 编写提示词和负面提示词
6. 采样 → VAE Decode → 输出

### 示例 3：IP-Adapter 风格一致性

在多帧生成或系列图像中保持统一风格：

1. 加载基础模型
2. 加载 IP-Adapter 模型
3. 输入风格参考图
4. IP-Adapter 提取风格嵌入
5. 将风格嵌入注入采样过程
6. 生成与参考图风格一致的新图像

### 示例 4：Hires Fix（高清修复）

低分辨率快速生成 → 高分辨率精细修复的两阶段工作流：

1. 第一阶段：低分辨率（512×512）快速采样
2. 图像放大（Upscale by 2x）
3. 第二阶段：高分辨率（1024×1024）精细修复采样
4. 可结合 ControlNet tile 进行细节增强

### 示例 5：文生视频（Wan 2.1）

使用 Wan 2.1 模型生成视频：

1. 加载 Wan 2.1 视频模型
2. CLIP Text Encode 输入视频描述
3. 设置视频参数（帧数、分辨率、种子）
4. 执行采样生成视频帧序列
5. 输出 MP4 或 GIF

## 与其他工具对比

| 特性 | ComfyUI | AUTOMATIC1111 WebUI | Fooocus |
|------|---------|-------------------|---------|
| **界面类型** | 节点图 | 传统 UI 标签页 | 极简式 |
| **学习曲线** | 中等偏高 | 低 | 极低 |
| **灵活性** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| **性能优化** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| **可重复性** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **工作流分享** | JSON/嵌入PNG | 图片信息 | 一键配置 |
| **自定义节点** | 数千个 | 数百个 | 有限 |
| **低显存支持** | 1GB+ | 4GB+ 推荐 8GB+ | 4GB+ |
| **大模型支持** | 最广泛 | 广泛 | 有限 |

**选择建议：**

- **ComfyUI** 适合：专业创作者、研究者、需要精细控制的高级用户、批处理和自动化场景
- **AUTOMATIC1111** 适合：初学者、偏好传统界面、不需要复杂管线的用户
- **Fooocus** 适合：完全不想学习参数、追求开箱即用的用户

## 性能优化技巧

### 1. CPU/GPU 配置

```bash
# 常见启动参数
python main.py --highvram           # 保持模型常驻显存（速度优先）
python main.py --normalvram         # 自动管理显存（默认）
python main.py --lowvram            # 低显存模式（每次卸载模型）
python main.py --novram             # 完全不用显存（CPU 模式）
python main.py --cpu                # 纯 CPU 运行
python main.py --force-fp16         # 强制 fp16 精度
python main.py --preview-method auto # 使用更快的潜空间预览
```

### 2. 工作流优化

- **减少不必要的节点**：简洁的工作流执行更快
- **使用批量处理**：相同参数多张图片一次处理
- **控制采样步数**：从 20 步开始，逐步增加
- **选择高效的采样器**：DPM++ 2M Karras 快于 DDIM
- **利用缓存机制**：修改分支不影响未变部分

### 3. 模型选择

- **使用蒸馏模型**：LCM、Turbo 等可以实现 2-4 步生成
- **选择合适的精度**：fp16 在大部分场景下质量足够
- **模型卸载与加载**：使用 `--lowvram` 在低显存环境下运行

## 常见问题与排错

### 工作流加载后节点变红

- **原因**：缺少自定义节点或模型
- **解决**：使用 ComfyUI-Manager 的"缺失节点检测"功能自动安装

### OOM（显存不足）

- **原因**：模型过大或分辨率过高
- **解决**：启用 `--lowvram` 模式，降低分辨率，使用 fp16

### 生成黑色图像

- **原因**：VAE 与模型不匹配或采样参数不当
- **解决**：确认 VAE 与 Checkpoint 兼容，降低 CFG Scale

### 节点连接错误

- **原因**：节点间数据类型不匹配
- **解决**：检查输出/输入类型（IMAGE vs LATENT vs CONDITIONING）

## 最佳实践

### 工作流管理

1. **命名规范**：为工作流和节点起有意义的名称
2. **分组整理**：使用 Reroute 节点保持整洁
3. **注释说明**：添加文本节点解释复杂逻辑
4. **版本控制**：保存工作流的多个版本

### 质量提升

1. **Hires Fix**：永远采用两阶段生成策略
2. **ControlNet**：视觉参考优于纯提示词控制
3. **多 LoRA 融合**：小心控制权重分配
4. **负面提示词**：始终保持有效的负面提示词
5. **种子固定**：迭代时固定种子以便对比

### 生产环境部署

1. **API 模式**：集成到自动化管线中
2. **Docker 部署**：使用官方 Docker 镜像确保环境一致性
3. **负载均衡**：多 GPU 实例 + 消息队列
4. **结果缓存**：相同输入跳过重生成

## 社区与资源

- **GitHub 仓库**：[Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)
- **官方文档**：[docs.comfy.org](https://docs.comfy.org)
- **工作流示例**：[comfyanonymous.github.io/ComfyUI_examples](https://comfyanonymous.github.io/ComfyUI_examples/)
- **社区工作流**：[comfy.org/workflows](https://comfy.org/workflows)
- **ComfyUI-Manager**：[Comfy-Org/ComfyUI-Manager](https://github.com/Comfy-Org/ComfyUI-Manager)
- **Reddit 讨论**：[r/comfyui](https://reddit.com/r/comfyui)

## 总结与展望

ComfyUI 已成为 AI 视觉创作领域的事实标准工具之一。其节点图架构提供了无与伦比的灵活性和控制力，而庞大的开源社区则确保了与最新模型和技术的同步。

**未来趋势：**

1. **多模态融合**：图像、视频、音频、3D 的跨模态工作流
2. **实时生成**：借助 LCM Turbo 等实现实时交互式生成
3. **Agent 化**：AI Agent 自动设计最优工作流
4. **生产级部署**：云原生部署方案日益成熟
5. **App Mode**：将复杂工作流封装为简易用户界面

对于追求质量、控制力和可复现性的 AI 创作者而言，ComfyUI 是当前最强大、最值得投入时间学习的工具。

