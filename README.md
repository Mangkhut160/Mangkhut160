# Xiwen Chen

<p align="right">
  <a href="#english">English</a> | <a href="#中文">中文</a>
</p>

<a id="english"></a>
<details open>
<summary><strong>English</strong></summary>

Shanghai Jiao Tong University · M.Sc. candidate working on **multimodal LLMs**, **alignment**, **agent systems**, and **applied RAG**.

I like projects where the engineering is real: training pipelines that actually run, evaluation harnesses that actually fail, agents that actually break. Most of my repos are end-to-end — data prep, training / launch script, eval, and a short README that explains the trade-offs.

## Currently

- 🔭 Building a full SFT → DPO pipeline on Qwen2.5 / Qwen3 for instruction-following preference data.
- 🌱 Studying GRPO and process-reward signals on top of VLMs.
- 👀 Open to **2027 full-time roles in LLM / multimodal / agent engineering** (大厂 / 外企都看).

## Project Portfolio — grouped by interview focus

### 🎯 Multimodal & Vision-Language Models

| Project | What it shows |
|---|---|
| [qwen2.5-vl-textvqa-grounding-finetuning](https://github.com/Mangkhut160/qwen2.5-vl-textvqa-grounding-finetuning) | Industrial Qwen2.5-VL SFT pipeline: DeepSpeed ZeRO configs (4-GPU / 8-GPU), multimodal `DataCollator`, data conversion, inference notebook, and model-merge helper. |
| [TinyLLaVA-Qwen3-main](https://github.com/Mangkhut160/TinyLLaVA-Qwen3-main) | Built a VLM **from scratch** by combining Qwen3-0.6B with CLIP-ViT-B/16 in LLaVA style, <5M trainable params, trainable on a single 16GB GPU. |
| [qwen2.5-vl-lora-finetuning](https://github.com/Mangkhut160/qwen2.5-vl-lora-finetuning) | LoRA / PEFT workflow for Qwen2.5-VL: dataset preprocessing, launch scripts, exploratory notebook. |
| [ecommerce-multimodal-intent-classification](https://github.com/Mangkhut160/ecommerce-multimodal-intent-classification) | Real-world multimodal intent classification for e-commerce customer support (Swift SFT, prompt templates, image corpus). |
| [swift_sft_vl](https://github.com/Mangkhut160/swift_sft_vl) | ms-swift multimodal SFT recipes and data-format reference. |

### 🎯 Alignment & Fine-tuning

| Project | What it shows |
|---|---|
| [qwen_dpo](https://github.com/Mangkhut160/qwen_dpo) | End-to-end **SFT → DPO** pipeline on Qwen2.5 / Qwen3, with preference-pair cleaning, β / lr sweeps, and a head-to-head eval report (raw vs DPO). |
| [battery-audit-prototype](https://github.com/Mangkhut160/battery-audit-prototype) | Staged multimodal SFT + GRPO-style data preparation pipeline. |

### 🎯 Agent Systems

| Project | What it shows |
|---|---|
| [agent-learning](https://github.com/Mangkhut160/agent-learning) | Hand-written ReAct, Plan-and-Solve, Reflection; framework demos on AutoGen, AgentScope, LangGraph; ships a custom `HelloAgents` package for cross-paradigm comparison. |
| [openclaw-browser-search](https://github.com/Mangkhut160/openclaw-browser-search) | Self-built browser-automation agent (CDP-style snapshot / ref protocol, no external search APIs, JS-capable). |
| [sjtu-agent](https://github.com/Mangkhut160/sjtu-agent) | Campus assistant agent with MCP server + multi-bot fan-out (Feishu / Telegram / WeChat / QQ), deployed and used in production by SJTU peers. *(Maintained fork; I own the deployment & Bot integrations.)* |

### 🎯 Retrieval, RAG & Application

| Project | What it shows |
|---|---|
| [RAG-for-Medical-QA](https://github.com/Mangkhut160/RAG-for-Medical-QA) | Medical QA over a Neo4j knowledge graph with hybrid NER, intent routing, and LoRA-tuned NL2Cypher generation. |
| [RAG-for-Automotive](https://github.com/Mangkhut160/RAG-for-Automotive) | Multi-stage retrieval + multimodal image understanding + KG enhancement for the automotive domain. |
| [rag-experiments](https://github.com/Mangkhut160/rag-experiments) | RAG ablations and chunking / rerank / hybrid-retrieval comparisons. |
| [social-eval-pilot](https://github.com/Mangkhut160/social-eval-pilot) | AI-assisted humanities paper evaluation: multi-model scoring, reliability checks, expert-review workflow. |

## Stack

| Layer | Tools | Depth |
|---|---|---|
| **Training** | PyTorch · Transformers · PEFT / LoRA · DeepSpeed (ZeRO-1/2) · ms-swift · Accelerate | daily |
| **Data & Eval** | HuggingFace Datasets · Weights & Biases · custom eval scripts · CSV / JSONL pipelines | daily |
| **Retrieval** | FAISS · Neo4j (Cypher) · hybrid BM25 + dense | regular |
| **Serving** | vLLM · Ollama · FastAPI · Streamlit | regular |
| **Agents** | LangGraph · AutoGen · AgentScope · custom MCP servers | regular |
| **Infra** | Linux · Bash · GitHub Actions · multi-GPU launch scripts | daily |

## How I work

- **Reproducibility first**: every training repo ships configs, launch scripts, and an eval path — no "it worked on my machine" notebooks.
- **Read the loss curves**: if I can't show a training curve, I don't call it done.
- **Prefer boring infra**: I reach for vLLM / DeepSpeed before writing custom CUDA.
- **Honest about depth**: code I understand deeply lives in `qwen2.5-vl-textvqa-grounding-finetuning`, `qwen_dpo`, and `agent-learning`. Other repos are learning-log quality.

</details>

<a id="中文"></a>
<details>
<summary><strong>中文</strong></summary>

上海交通大学 · 硕士在读，做 **多模态大模型**、**对齐**、**Agent 系统** 和 **应用型 RAG**。

我更喜欢"工程是真的"的工程: 训练流水线真的能跑、评测脚本真的会报错、Agent 真的会挂掉。我的仓库基本是端到端的 —— 数据准备、训练/启动脚本、评估、一份小 README 说明取舍。

## 近期在做的事

- 🔭 在 Qwen2.5 / Qwen3 上搭完整的 **SFT → DPO** 流水线，验证偏好数据对指令跟随的提升。
- 🌱 在 VLM 上研究 GRPO 和过程奖励信号。
- 👀 找 **2027 校招 / 实习: LLM / 多模态 / Agent 工程方向** (大厂 / 外企都看)。

## 项目作品集 —— 按面试维度归类

### 🎯 多模态与视觉语言模型

| 项目 | 体现的能力 |
|---|---|
| [qwen2.5-vl-textvqa-grounding-finetuning](https://github.com/Mangkhut160/qwen2.5-vl-textvqa-grounding-finetuning) | 工业级 Qwen2.5-VL SFT 流水线: DeepSpeed ZeRO 配置 (4卡/8卡)、多模态 `DataCollator`、数据转换、推理 notebook、模型合并脚本。 |
| [TinyLLaVA-Qwen3-main](https://github.com/Mangkhut160/TinyLLaVA-Qwen3-main) | **从零搭一个 VLM**: Qwen3-0.6B + CLIP-ViT-B/16 + LLaVA 范式 projector，可训练参数 <5M，16G 单卡就能跑。 |
| [qwen2.5-vl-lora-finetuning](https://github.com/Mangkhut160/qwen2.5-vl-lora-finetuning) | Qwen2.5-VL 的 LoRA / PEFT 工作流: 数据预处理、启动命令、探索 notebook。 |
| [ecommerce-multimodal-intent-classification](https://github.com/Mangkhut160/ecommerce-multimodal-intent-classification) | 电商客服多模态意图分类 (Swift SFT + prompt 模板 + 图像语料)。 |
| [swift_sft_vl](https://github.com/Mangkhut160/swift_sft_vl) | ms-swift 多模态 SFT 配方与数据格式参考。 |

### 🎯 对齐与微调

| 项目 | 体现的能力 |
|---|---|
| [qwen_dpo](https://github.com/Mangkhut160/qwen_dpo) | Qwen2.5/Qwen3 上 **端到端 SFT → DPO** 流水线: 偏好对清洗、β/lr 搜索、原始 vs DPO 对比评估报告。 |
| [battery-audit-prototype](https://github.com/Mangkhut160/battery-audit-prototype) | 分阶段多模态 SFT + GRPO 风格数据准备流水线。 |

### 🎯 Agent 系统

| 项目 | 体现的能力 |
|---|---|
| [agent-learning](https://github.com/Mangkhut160/agent-learning) | 手写 ReAct、Plan-and-Solve、Reflection；AutoGen、AgentScope、LangGraph 框架 demo；自研 `HelloAgents` 包做横向对比。 |
| [openclaw-browser-search](https://github.com/Mangkhut160/openclaw-browser-search) | 自建浏览器自动化 Agent (CDP 风格 snapshot/ref 协议，无外部搜索 API，可执行 JS)。 |
| [sjtu-agent](https://github.com/Mangkhut160/sjtu-agent) | 校园助手 Agent: MCP server + 多 Bot 分发 (飞书/Telegram/微信/QQ)，已在 SJTU 学生间实际投入使用。 *(基于开源维护，我负责部署与 Bot 集成)* |

### 🎯 检索、RAG 与应用

| 项目 | 体现的能力 |
|---|---|
| [RAG-for-Medical-QA](https://github.com/Mangkhut160/RAG-for-Medical-QA) | 基于 Neo4j 知识图谱的医疗问答，混合 NER + 意图路由 + LoRA 微调的 NL2Cypher 生成。 |
| [RAG-for-Automotive](https://github.com/Mangkhut160/RAG-for-Automotive) | 多阶段检索 + 多模态图像理解 + KG 增强的汽车领域问答。 |
| [rag-experiments](https://github.com/Mangkhut160/rag-experiments) | RAG 实验对比: chunking / rerank / 混合检索。 |
| [social-eval-pilot](https://github.com/Mangkhut160/social-eval-pilot) | AI 辅助人文社科论文评审: 多模型打分、可靠性检查、专家复核流程。 |

## 技术栈

| 层 | 工具 | 熟练度 |
|---|---|---|
| **训练** | PyTorch · Transformers · PEFT / LoRA · DeepSpeed (ZeRO-1/2) · ms-swift · Accelerate | 日常 |
| **数据与评估** | HuggingFace Datasets · Weights & Biases · 自定义评估脚本 · CSV/JSONL 流水线 | 日常 |
| **检索** | FAISS · Neo4j (Cypher) · 混合 BM25 + dense | 经常 |
| **服务化** | vLLM · Ollama · FastAPI · Streamlit | 经常 |
| **Agent** | LangGraph · AutoGen · AgentScope · 自研 MCP server | 经常 |
| **工程基建** | Linux · Bash · GitHub Actions · 多卡启动脚本 | 日常 |

## 我的工作风格

- **可复现优先**: 每个训练仓库都带配置、启动脚本、评估路径 —— 不要"在我机器上能跑"的 notebook。
- **看 Loss 曲线说话**: 没有训练曲线不叫做完。
- **优先用成熟的轮子**: vLLM / DeepSpeed 够用就先上，不自己写 CUDA。
- **诚实标深度**: 我真正吃透的代码在 `qwen2.5-vl-textvqa-grounding-finetuning`、`qwen_dpo`、`agent-learning`，其他仓库是学习记录水平。

</details>