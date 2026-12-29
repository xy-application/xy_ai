# 🤖 官方 AI 视觉与智能推理套件 (AI Vision & Inference Suite)

[![Plugin Version](https://img.shields.io/badge/version-0.57.1-blue.svg)](manifest.json)
[![Group](https://img.shields.io/badge/group-AI-purple.svg)](#)
[![Platform](https://img.shields.io/badge/platform-All-green.svg)](#)
[![License](https://img.shields.io/badge/license-Freeware-brightgreen.svg)](#)
[![Discord](https://img.shields.io/discord/832082456727257118?label=Discord&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/g5Fh3FtfGx)

专为桌面自动化、RPA 智能体（Agent）及工业质检场景打造的本地 AI 推理旗舰套件。深度融合本地端侧大模型运行时、全局线程安全模型单例池 (Model Pool) 与多模态视觉定位引擎，提供零云端依赖的端到端文本与多模态智能：涵盖端侧 LLM 对话服务、行业预置 Prompt 模版库、端到端 OCR 文字检测与条件查找、异步视觉等待守卫、复杂结构化表格解析、意图驱动 UI 定位，以及实时目标检测与图像分类。

---

## 📖 简介 (Overview)

`xy_ai` 为流程自动化赋予了新一代“眼脑协同”的本地多模态感知能力：
- **端侧大语言模型服务与模版库 (`OpenAiService`)**：
  - 支持直接运行本地大模型权重（如 Qwen 2.5、DeepSeek-R1、Llama 3.2）或远程 OpenAI 端点。
  - **多模态 Vision 支持**：原生检测 Prompt 中的图片文件路径或 Base64 编码，构建标准 OpenAI `image_url` 多模态 payload。
  - **行业预置 Prompt 模版库**：预置 `invoice_parser`（发票票据结构化提取）、`contract_audit`（合同条款风险审查）、`data_cleaning`（表单清洗与规范）、`log_diagnostics`（系统日志与堆栈诊断）、`ui_extraction`（网页与界面文本提取），开箱即用。
- **全局模型显存/内存缓存池 (Model Pool)**：
  - 在底层绑定层实现静态单例共享模型池 (`Arc<dyn OcrEngineTrait>`)，避免高频 OCR/视觉动作反复初始化装载权重，显著降低 CPU/GPU 内存抖动。
- **全链路 OCR 与视觉定位体系**：
  - **通用文字识别 (`OcrGeneral`)**：内置高精度文字检测、角度分类与字符识别完整流水线，输出带置信度的行级文字与包围框。
  - **条件文字查找 (`OcrFindText`)**：在图像或全屏中依据包含、完全、正则或模糊匹配检索关键字，直接回传布尔判断与中心点击坐标。
  - **视觉条件等待 (`VisualWait`)**：周期性轮询屏幕指定 ROI 区域，等待文字或视觉元素动态出现/消失，50ms 级响应时间切片支持快速取消。
  - **结构化表格还原 (`OcrTable`)**：内置智能表格结构分析与解析引擎，自动解析行列拓扑并导出为 Markdown、JSON 或 HTML 数据。
- **意图驱动的多模态视觉定位 (`Florence2`)**：
  - 引入先进的多模态视觉定位大模型，支持自然语言短语定位（例如：“点击右上角关闭按钮”或“确认支付”）。
- **通用检测与分类 (`ObjectDetection`, `ImageClassification`)**：
  - 基于结构化 Tag 配置文件的高性能目标定位与场景类别判定。

---

## ✨ 核心特性 (Features)

- **100% 本地端侧运行，隐私零外泄**：无论是 LLM 文本生成还是视觉模型推理，全部依靠本机算力驱动，满足政企内外网隔离环境的严格合规要求。
- **全局线程安全 Model Pool**：模型示例单例常驻，高频轮询耗时降低至近乎零初始化延迟。
- **预置行业级 Prompt 模版库**：提供票据提取、合同风险审查、日志诊断等预置 Prompt，大幅降低非技术人员编排门槛。
- **意图驱动自动化 (Natural Language Grounding)**：告别脆弱的绝对像素坐标与选择器绑定，直接用自然语言短语指挥流程点击目标。

---

## 🛠️ 动作指令全景速查 (Action Catalog)

| 动作标识 (Tag) | 功能名称 | 引擎底座 | 描述 | 输出类型 |
| :--- | :--- | :--- | :--- | :--- |
| `OpenAiService` | 本地模型服务与推理 | 本地大模型引擎 | 启停本地大模型服务或发起 Prompt 推理，支持 Vision 多模态与行业 Prompt 模版 | `string` |
| `OcrGeneral` | 通用文字识别 | 高精度 OCR 引擎 | 端到端文本检测、方向校正与字符识别，输出文本行与外接坐标框 | `string` |
| `OcrFindText` | 文字查找定位 | 高精度 OCR 引擎 | 查找指定文本关键字，输出是否存在 (bool)、中心坐标点与包围框 | `boolean` |
| `VisualWait` | 视觉条件等待 | 视觉/OCR 轮询 | 周期性等待屏幕/区域中文字或元素的出现与消失，带 50ms 中断检测 | `boolean` |
| `OcrTable` | 表格结构提取 | 智能表格解析引擎 | 提取图片中的复杂表格并结构化输出为 Markdown、JSON 或 HTML | `string` |
| `Florence2` | 多模态视觉定位与解析 | 多模态视觉定位引擎 | 自然语言短语意图定位屏幕 UI 元素、密集目标检测与界面描述 | `string` |
| `ObjectDetection` | 通用目标检测 | 高性能目标检测引擎 | 基于深度学习模型进行全画面实时目标定位与分类 | `string` |
| `ImageClassification`| 图像通用分类 | 通用图像分类模型 | 深度神经网络图像类别预测，支持概率分布输出 | `string` |

---

## 📚 详细参数说明与使用参考 (Detailed Reference)

### 1. 本地大模型服务与推理 (Local LLM & OpenAI Gateway)

#### `OpenAiService` - 本地模型服务与推理
- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 预设推荐值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | `action` | 操作模式 | `string` | `chat` | `chat`, `start_server`, `stop_server`, `status` | `chat`: 单次对话推理；`start_server`: 启动常驻后台 HTTP 服务 |
  | `model_name` | 模型标识 | `string` | `qwen2.5:7b` | `qwen2.5:7b`, `deepseek-r1:1.5b`, `llama-3.2:3b` | 模型名称标识 |
  | `model_path` | 本地大模型路径 | `FilePicker` | `""` | - | 本地大模型权重的绝对路径 |
  | `port` | 服务监听端口 | `number` | `11434` | `11434`, `8000`, `11888` | 对外暴露的标准 OpenAI 兼容 HTTP 服务端口 |
  | `prompt` | 用户提示词 (Prompt) | `string` | `""` | - | 用户输入的主提示词或任务指令，支持传入图片路径/ Base64 触发 Vision 多模态 |
  | `system_prompt` | 系统提示词 (System) | `string` | `You are a helpful assistant.` | `invoice_parser`, `contract_audit`, `data_cleaning`, `log_diagnostics` | 约束大模型角色行为准则的 System 提示词，支持行业预置模版关键词 |
  | `temperature` | 采样温度 | `real` | `0.7` | `0.2`, `0.7`, `1.0` | 控制模型输出的发散度与确定性 |
  | `json_schema` | 结构化输出模式 (Schema)| `string` | `""` | - | JSON 模式规范，强制输出严格遵循的结构化对象 |
- **输出类型：** `string`（大模型生成的回答内容或服务状态描述）

---

## 📦 插件清单定义 (Manifest Reference)

```json
{
  "plugin_id": "xy_ai",
  "name": "官方 AI 视觉与智能推理套件 (AI Vision & Inference Suite)",
  "version": "0.52.0",
  "group": "AI",
  "group_icon": "🤖",
  "description": "提供本地模型服务与 OpenAI 接口，以及通用文字识别、条件文字查找、视觉等待、意图定位与目标检测等能力",
  "actions": [...]
}
```

---

## 📄 许可证 (License)

本插件遵循免费专有许可协议 (Freeware)。供 小友+ 用户免费下载与使用，未经官方书面授权，严禁对二进制文件进行逆向工程、反编译或二次打包转售。
