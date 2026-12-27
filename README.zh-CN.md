# Awesome Local AI

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-local-ai/actions/workflows/validate.yml/badge.svg)

> 在自己的硬件上运行、部署、微调和构建 AI 应用。

云 API 很方便，但延迟、成本、隐私或离线需求会让人重新考虑本地运行。本清单梳理在笔记本、工作站、服务器和边缘设备上运行 LLM、语音与多模态模型的开源栈。

条目按职责分组：推理运行时、用户界面、端侧部署和本地训练。Star 数是 2026-12-26 的热度快照，不是性能排名。选型时请按模型支持、硬件后端和许可证核对。

**快照日期 2026-12-26** · **39 个条目** · **4 个分节** · **39 个 GitHub 仓库**

## 按约束选型

| 你需要什么 | 从这里开始 |
| --- | --- |
| 在笔记本上以最少配置跑模型 | [Ollama](https://github.com/ollama/ollama) |
| 在 NVIDIA GPU 上服务高并发请求 | [vLLM](https://github.com/vllm-project/vllm) |
| 结构化输出与 Agent 场景的高吞吐服务 | [SGLang](https://github.com/sgl-project/sglang) |
| 给本地或托管模型加一个消费级界面 | [Open WebUI](https://github.com/open-webui/open-webui) |
| Apple 芯片上的推理 | [MLX LM](https://github.com/ml-explore/mlx-lm) |
| 单张家用 GPU 微调模型 | [Unsloth](https://github.com/unslothai/unsloth) |
| 离线语音转文字 | [whisper.cpp](https://github.com/ggml-org/whisper.cpp) |
| 在浏览器里运行 LLM | [WebLLM](https://github.com/mlc-ai/web-llm) |

## AI Builder 系列

本清单是 AI Builder 十三个合集之一，从本地运行、协议、技能、Harness 与生成式界面，到创作生产、推理、记忆、上下文、评测、合成数据、时间序列与自主科研，覆盖构建 AI 系统的主要层：

| 合集 | 关注点 |
| --- | --- |
| [Agent 记忆](https://github.com/Serennity007/awesome-agent-memory) | 记忆层、时序图谱、基准与论文 |
| [Agent 评测](https://github.com/Serennity007/awesome-agent-evals) | Agent 基准、评测框架与可观测性工具 |
| [本地 AI](https://github.com/Serennity007/awesome-local-ai) | 推理运行时、桌面应用、端侧部署与本地微调 |
| [LLM 推理](https://github.com/Serennity007/awesome-llm-reasoning) | 开源推理模型、RLVR 后训练、推理时计算与基准 |
| [AI 科学家](https://github.com/Serennity007/awesome-ai-scientists) | 自主科研系统、深度研究与科研 Agent |
| [合成数据](https://github.com/Serennity007/awesome-synthetic-data) | 数据生成、治理、开放数据集与表格/医疗模拟 |
| [Agent 协议](https://github.com/Serennity007/awesome-agent-protocols) | MCP、A2A、ACP、AG-UI、AP2 规范、SDK 与框架 |
| [时间序列基础模型](https://github.com/Serennity007/awesome-time-series-foundation-models) | 预训练预测模型、概率基线、工具库与基准 |
| [Agent Skills](https://github.com/Serennity007/awesome-agent-skill-packs) | 工程、设计、科研、安全与知识工作的 SKILL.md 技能包 |
| [Agent Harness](https://github.com/Serennity007/awesome-agent-harnesses) | 编码 Agent 运行时、集群、远程控制、护栏与 DeepSeek Harness 生态 |
| [上下文工程](https://github.com/Serennity007/awesome-context-engineering) | token 压缩、持久上下文、代码库图谱、检索与规格驱动工作流 |
| [生成式 UI](https://github.com/Serennity007/awesome-generative-ui) | Agent 前端、生成式 UI 协议、设计工程组件与 AI 设计工作台 |
| [AI 创作生产](https://github.com/Serennity007/awesome-ai-creative-production) | Agent 视频流水线、代码驱动影视工艺、生成式视频/音频模型与创作运行时 |

## 目录

- [本地推理引擎与运行时](#本地推理引擎与运行时)
- [桌面应用与自托管界面](#桌面应用与自托管界面)
- [端侧、浏览器与边缘部署](#端侧浏览器与边缘部署)
- [本地微调与适配](#本地微调与适配)
- [收录原则](#收录原则)

## 本地推理引擎与运行时

在自己的硬件上加载权重、生成 token 或向量表示的推理引擎。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Ollama](https://github.com/ollama/ollama) | 模型运行器与本地 API，提供简单的 pull/run 命令和较大的模型库。 | 191.4k |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | 基于 GGML/GGUF 的 C/C++ LLM 推理栈，量化支持广，覆盖 CPU、Metal、CUDA、Vulkan 后端。 | 140.8k |
| [vLLM](https://github.com/vllm-project/vllm) | 使用 PagedAttention 与连续批处理的高吞吐服务引擎，适合本地 GPU 服务器。 | 99.6k |
| [SGLang](https://github.com/sgl-project/sglang) | 面向 LLM 与多模态模型的高性能服务框架，支持 RadixAttention 前缀缓存与结构化输出。 | 40.2k |
| [LocalAI](https://github.com/mudler/LocalAI) | 兼容 OpenAI API 的本地推理引擎，覆盖文本、视觉、语音、图像与视频模型，可不依赖 GPU。 | 51.2k |
| [KoboldCpp](https://github.com/LostRuins/koboldcpp) | 单文件 GGUF 运行器，内置 KoboldAI 界面，常用于本地创意写作。 | 12.6k |
| [MLC LLM](https://github.com/mlc-ai/mlc-llm) | 通过 ML 编译实现通用 LLM 部署，面向多种 GPU 与移动端后端。 | 23.6k |
| [MLX](https://github.com/ml-explore/mlx) | Apple 的数组与机器学习框架，针对 Apple 芯片统一内存优化。 | 29.6k |
| [MLX LM](https://github.com/ml-explore/mlx-lm) | 用 MLX 运行、量化和微调 LLM，提供 CLI 与兼容 OpenAI 的服务器。 | 8.1k |
| [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) | NVIDIA 的 Python API 与运行时，基于 TensorRT 优化 LLM 推理，包含量化与多 GPU 内核。 | 15.4k |
| [Exo](https://github.com/exo-explore/exo) | 点对点协调日常设备的算力与内存，跨设备集群运行模型。 | 49.0k |
| [Triton Inference Server](https://github.com/triton-inference-server/server) | 面向云与边缘的推理服务器，支持多种机器学习框架和后端。 | 11.2k |

## 桌面应用与自托管界面

构建在本地运行时之上的界面，或可混合本地与托管模型的应用。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Open WebUI](https://github.com/open-webui/open-webui) | 可扩展的自托管 AI 界面，支持 Ollama 与兼容 OpenAI 的 API，含 RAG、工具与多用户工作区。 | 162.1k |
| [Jan](https://github.com/janhq/jan) | 开源的桌面聊天客户端替代品，可在本机离线运行。 | 46.9k |
| [Text Generation WebUI](https://github.com/oobabooga/textgen) | 本地 LLM 桌面应用，支持文本、视觉与工具调用，并提供兼容 OpenAI/Anthropic 的 API。 | 47.8k |
| [GPT4All](https://github.com/nomic-ai/gpt4all) | 面向消费级硬件的长期本地 LLM 桌面应用；作为基础设施采用前先核对其更新节奏。 | 77.3k |
| [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) | 本地优先的桌面与服务器工作区，把文档变成私有 RAG 对话和 Agent。 | 69.6k |
| [LibreChat](https://github.com/LibreChat-AI/LibreChat) | 自托管多模型聊天平台，含 Agent、MCP、Artifacts、网页搜索、记忆与多用户管理。 | 48.6k |
| [LobeHub](https://github.com/lobehub/lobehub) | 可自托管的 AI 工作台，用于在聊天界面之外构建和运行 Agent 团队。 | 86.9k |
| [Khoj](https://github.com/khoj-ai/khoj) | 私有 AI 第二大脑，可用本地或托管 LLM 基于文档与网页回答问题。 | 38.5k |
| [LM Studio CLI](https://github.com/lmstudio-ai/lms) | LM Studio 本地模型运行时的命令行接口，适合脚本化本地推理。 | 5.5k |
| [Dify](https://github.com/langgenius/dify) | 可自托管的工作台，用多种模型供应商和工具搭建 Agent 工作流与 RAG 管线。 | 163.7k |
| [RAGFlow](https://github.com/infiniflow/ragflow) | 自托管 RAG 引擎，提供深度文档理解与面向私有知识库的 Agent 能力。 | 95.9k |
| [SillyTavern](https://github.com/SillyTavern/SillyTavern) | 面向高级用户的本地/远程 LLM 前端，提供角色卡、提示模板与扩展。 | 37.1k |
| [llama.vscode](https://github.com/ggml-org/llama.vscode) | 基于 llama.cpp 的 VS Code 扩展，提供本地 LLM 辅助代码与文本补全。 | 1.6k |

## 端侧、浏览器与边缘部署

把推理带到手机、浏览器、嵌入式设备和离线语音场景的运行时与示例。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [LiteRT](https://github.com/google-ai-edge/LiteRT) | Google 的端侧机器学习与 GenAI 部署框架，TensorFlow Lite 的继任者。 | 3.8k |
| [MediaPipe](https://github.com/google-ai-edge/mediapipe) | 跨平台可定制的 ML 方案，用于移动与边缘设备上的实时和流式媒体处理。 | 38.3k |
| [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery) | 在手机上体验端侧机器学习与 GenAI 用例的示例应用。 | 25.9k |
| [WebLLM](https://github.com/mlc-ai/web-llm) | 基于 WebGPU 与 WebAssembly 的高性能浏览器内 LLM 推理引擎。 | 19.5k |
| [ExecuTorch](https://github.com/pytorch/executorch) | 面向移动、嵌入式和边缘硬件的 PyTorch 端侧推理运行时。 | 5.3k |
| [MNN](https://github.com/alibaba/MNN) | 阿里巴巴的轻量推理引擎，支持端侧 LLM 与边缘 AI。 | 16.9k |
| [ncnn](https://github.com/Tencent/ncnn) | 针对移动平台优化的高性能神经网络推理框架。 | 24.3k |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | Whisper 的 C/C++ 移植，在 CPU 及多种加速器上离线语音识别。 | 56.5k |
| [Candle](https://github.com/huggingface/candle) | 极简 Rust 机器学习框架，提供 LLM、向量与多模态示例。 | 21.6k |

## 本地微调与适配

在自己的 GPU 或工作站上适配开源权重，而不是从头训练。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Unsloth](https://github.com/unslothai/unsloth) | 以优化内核实现省显存的 LLM 与扩散模型微调和本地运行。 | 85.3k |
| [Axolotl](https://github.com/axolotl-ai-cloud/axolotl) | 配置驱动的微调工具包，支持多种开源模型与 LoRA、全参微调等方法。 | 12.8k |
| [PEFT](https://github.com/huggingface/peft) | 参数高效微调库，提供 LoRA、Prefix Tuning 等适配器并与 Transformers 集成。 | 22.1k |
| [TRL](https://github.com/huggingface/trl) | 用 SFT、DPO、GRPO 等强化学习方法训练和对齐 Transformer 模型。 | 20.1k |
| [LlamaFactory](https://github.com/hiyouga/LlamaFactory) | 统一微调框架，覆盖 100+ LLM 与 VLM，提供 Web UI 和高效训练配方。 | 76.7k |

## 收录原则

- 本地部署是一种架构选择，不是安全保证。模型文件、插件和下载的代码仍需信任边界。
- 按硬件选运行时：个人电脑看 llama.cpp/MLX，GPU 服务器看 vLLM/SGLang/TensorRT-LLM，端侧看 LiteRT/ExecuTorch/MNN。
- 用自己的提示词长度实测首 token 延迟、解码吞吐和峰值内存。
- 下载模型前核对量化格式与许可证；量化权重是用质量换内存的取舍。

## 参与贡献

每个 PR 只加一个项目。给出规范仓库、支持的模型类型、硬件后端和一条实际限制。优先收录仍响应 issue 或维护状态清楚的项目。

提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，并运行 `python scripts/build.py --check` 与 `python -m unittest discover -s tests -v`。

## License

MIT — see [LICENSE](LICENSE).
