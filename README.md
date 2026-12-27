# Awesome Local AI

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-local-ai/actions/workflows/validate.yml/badge.svg)

> Run, serve, adapt and build with AI models on hardware you control.

Cloud APIs are convenient until latency, cost, privacy or offline use gets in the way. This list maps the open-source stack for running LLMs, speech and multimodal models on laptops, workstations, servers and edge devices.

Entries are grouped by the job they do: inference runtimes, user interfaces, on-device deployment and local training. Star counts are a 2026-12-26 snapshot, not a benchmark. Check model support, hardware backend and license for your own workload.

**Snapshot 2026-12-26** · **39 entries** · **4 sections** · **39 GitHub repositories**

## Pick by constraint

| What you need | Start with |
| --- | --- |
| Run a model on a laptop with the least setup | [Ollama](https://github.com/ollama/ollama) |
| Serve many concurrent requests on NVIDIA GPUs | [vLLM](https://github.com/vllm-project/vllm) |
| High-throughput serving with structured/agent workloads | [SGLang](https://github.com/sgl-project/sglang) |
| Consumer UI over local or hosted models | [Open WebUI](https://github.com/open-webui/open-webui) |
| Apple silicon inference | [MLX LM](https://github.com/ml-explore/mlx-lm) |
| Fine-tune a model on a single consumer GPU | [Unsloth](https://github.com/unslothai/unsloth) |
| Run speech-to-text offline | [whisper.cpp](https://github.com/ggml-org/whisper.cpp) |
| Run an LLM inside the browser | [WebLLM](https://github.com/mlc-ai/web-llm) |

## The AI Builder series

This list is one of thirteen AI Builder collections, covering the layers of building AI systems from local runtimes, skills, harnesses and generative interfaces to creative production, memory, evaluation, time series and autonomous research:

| Collection | Focus |
| --- | --- |
| [Agent Memory](https://github.com/Serennity007/awesome-agent-memory) | Memory layers, temporal graphs, benchmarks and papers |
| [Agent Evals](https://github.com/Serennity007/awesome-agent-evals) | Agent benchmarks, evaluation frameworks and observability |
| [Local AI](https://github.com/Serennity007/awesome-local-ai) | Inference runtimes, desktop apps, on-device deployment and local tuning |
| [LLM Reasoning](https://github.com/Serennity007/awesome-llm-reasoning) | Open reasoning models, RLVR, inference-time compute and benchmarks |
| [AI Scientists](https://github.com/Serennity007/awesome-ai-scientists) | Autonomous research systems, deep research and scientific agents |
| [Synthetic Data](https://github.com/Serennity007/awesome-synthetic-data) | Generation, curation, open datasets and tabular/health simulation |
| [Agent Protocols](https://github.com/Serennity007/awesome-agent-protocols) | MCP, A2A, ACP, AG-UI, AP2 specifications, SDKs and frameworks |
| [Time Series Foundation Models](https://github.com/Serennity007/awesome-time-series-foundation-models) | Pretrained forecasters, probabilistic baselines, libraries and benchmarks |
| [Agent Skills](https://github.com/Serennity007/awesome-agent-skill-packs) | SKILL.md packs for engineering, design, research, security and knowledge work |
| [Agent Harnesses](https://github.com/Serennity007/awesome-agent-harnesses) | Coding-agent runtimes, fleets, remote control, guardrails and DeepSeek Harness ecosystem |
| [Context Engineering](https://github.com/Serennity007/awesome-context-engineering) | Token compression, persistent context, codebase graphs, retrieval and spec-driven workflows |
| [Generative UI](https://github.com/Serennity007/awesome-generative-ui) | Agent frontends, generative UI protocols, design-engineering components and AI design workspaces |
| [AI Creative Production](https://github.com/Serennity007/awesome-ai-creative-production) | Agentic video pipelines, code-driven film craft, generative video/audio models and creative runtimes |

## Contents

- [Local inference engines and runtimes](#local-inference-engines-and-runtimes)
- [Desktop apps and self-hosted interfaces](#desktop-apps-and-self-hosted-interfaces)
- [On-device, browser and edge deployment](#on-device-browser-and-edge-deployment)
- [Local fine-tuning and adaptation](#local-fine-tuning-and-adaptation)
- [Curation notes](#curation-notes)

## Local inference engines and runtimes

Execution engines that load weights and generate tokens or embeddings on your own hardware.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Ollama](https://github.com/ollama/ollama) | Model runner and local API with simple model pull/run commands and a large curated model library. | 191.4k |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | C/C++ LLM inference over the GGML/GGUF stack; broad quantization support and CPU, Metal, CUDA, Vulkan backends. | 140.8k |
| [vLLM](https://github.com/vllm-project/vllm) | High-throughput serving engine using paged attention and continuous batching for local GPU servers. | 99.6k |
| [SGLang](https://github.com/sgl-project/sglang) | High-performance serving framework for LLMs and multimodal models, with RadixAttention prefix caching and structured-output support. | 40.2k |
| [LocalAI](https://github.com/mudler/LocalAI) | Drop-in OpenAI-compatible local inference engine covering text, vision, voice, image and video models without requiring a GPU. | 51.2k |
| [KoboldCpp](https://github.com/LostRuins/koboldcpp) | Single-file GGUF runner with a bundled KoboldAI interface; popular for local creative-writing setups. | 12.6k |
| [MLC LLM](https://github.com/mlc-ai/mlc-llm) | Universal LLM deployment through ML compilation, targeting many GPU and mobile backends. | 23.6k |
| [MLX](https://github.com/ml-explore/mlx) | Array and ML framework from Apple optimized for unified memory on Apple silicon. | 29.6k |
| [MLX LM](https://github.com/ml-explore/mlx-lm) | Run, quantize and fine-tune LLMs with MLX, with an OpenAI-compatible server and CLI. | 8.1k |
| [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) | NVIDIA's Python API and runtimes for optimized LLM inference on TensorRT, including quantized and multi-GPU kernels. | 15.4k |
| [Exo](https://github.com/exo-explore/exo) | Run models across a cluster of everyday devices by coordinating compute and memory peer to peer. | 49.0k |
| [Triton Inference Server](https://github.com/triton-inference-server/server) | Optimized cloud and edge inferencing server supporting multiple ML frameworks and model backends. | 11.2k |

## Desktop apps and self-hosted interfaces

User-facing applications that sit on top of local runtimes or let you mix local and hosted model providers.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Open WebUI](https://github.com/open-webui/open-webui) | Extensible self-hosted AI interface for Ollama and OpenAI-compatible APIs, with RAG, tools and multi-user workspaces. | 162.1k |
| [Jan](https://github.com/janhq/jan) | Open-source desktop alternative to hosted chat clients that can run offline on your computer. | 46.9k |
| [Text Generation WebUI](https://github.com/oobabooga/textgen) | Desktop app for local LLMs with text, vision and tool-calling support plus OpenAI/Anthropic-compatible APIs. | 47.8k |
| [GPT4All](https://github.com/nomic-ai/gpt4all) | Long-running desktop app for running local LLMs on consumer hardware; check current release cadence before standardizing on it. | 77.3k |
| [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) | Local-first desktop and server workspace that turns documents into private RAG chats and agents. | 69.6k |
| [LibreChat](https://github.com/LibreChat-AI/LibreChat) | Self-hosted multi-model chat platform with agents, MCP, artifacts, web search, memory and multi-user access. | 48.6k |
| [LobeHub](https://github.com/lobehub/lobehub) | Self-hostable AI workspace for building and running agent teams alongside chat interfaces. | 86.9k |
| [Khoj](https://github.com/khoj-ai/khoj) | Private AI second brain that answers from your documents and the web using local or hosted LLMs. | 38.5k |
| [LM Studio CLI](https://github.com/lmstudio-ai/lms) | Command-line interface for LM Studio's local model runtime, useful for scripting local inference. | 5.5k |
| [Dify](https://github.com/langgenius/dify) | Self-hostable workspace for building agentic workflows and RAG pipelines with many model providers and tools. | 163.7k |
| [RAGFlow](https://github.com/infiniflow/ragflow) | Self-hosted RAG engine with deep document understanding and agent capabilities over private knowledge bases. | 95.9k |
| [SillyTavern](https://github.com/SillyTavern/SillyTavern) | Power-user frontend for local and remote LLM backends, with character cards, prompt templates and extensions. | 37.1k |
| [llama.vscode](https://github.com/ggml-org/llama.vscode) | VS Code extension for local LLM-assisted code and text completion backed by llama.cpp. | 1.6k |

## On-device, browser and edge deployment

Runtimes and demos that bring inference to phones, browsers, embedded devices and offline speech.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [LiteRT](https://github.com/google-ai-edge/LiteRT) | Google's on-device ML and GenAI deployment framework and successor to TensorFlow Lite. | 3.8k |
| [MediaPipe](https://github.com/google-ai-edge/mediapipe) | Cross-platform customizable ML solutions for live and streaming media on mobile and edge devices. | 38.3k |
| [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery) | Hands-on gallery for running on-device ML and GenAI use cases locally on a phone. | 25.9k |
| [WebLLM](https://github.com/mlc-ai/web-llm) | High-performance in-browser LLM inference engine using WebGPU and WebAssembly. | 19.5k |
| [ExecuTorch](https://github.com/pytorch/executorch) | PyTorch on-device inference runtime for mobile, embedded and edge hardware. | 5.3k |
| [MNN](https://github.com/alibaba/MNN) | Lightweight inference engine from Alibaba for on-device LLMs and edge AI. | 16.9k |
| [ncnn](https://github.com/Tencent/ncnn) | High-performance neural network inference framework optimized for mobile platforms. | 24.3k |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | C/C++ port of Whisper for offline speech recognition on CPUs and diverse accelerators. | 56.5k |
| [Candle](https://github.com/huggingface/candle) | Minimalist Rust ML framework with LLM, embedding and multimodal examples. | 21.6k |

## Local fine-tuning and adaptation

Tools for adapting open weights on your own GPUs or workstation instead of training from scratch.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Unsloth](https://github.com/unslothai/unsloth) | Memory-efficient fine-tuning and local running of LLMs and diffusion models with optimized kernels. | 85.3k |
| [Axolotl](https://github.com/axolotl-ai-cloud/axolotl) | Config-driven fine-tuning toolkit for many open models and training methods, including LoRA and full fine-tuning. | 12.8k |
| [PEFT](https://github.com/huggingface/peft) | Parameter-efficient fine-tuning library with LoRA, prefix tuning and related adapters integrated into Transformers. | 22.1k |
| [TRL](https://github.com/huggingface/trl) | Train and align transformer models with SFT, DPO, GRPO and other reinforcement-learning methods. | 20.1k |
| [LlamaFactory](https://github.com/hiyouga/LlamaFactory) | Unified fine-tuning framework covering 100+ LLMs and VLMs with a web UI and efficient training recipes. | 76.7k |

## Curation notes

- Local is a deployment choice, not a security guarantee. Model files, plugins and downloaded code still need trust boundaries.
- Pick the runtime for the hardware: llama.cpp/MLX for personal machines, vLLM/SGLang/TensorRT-LLM for GPU servers, LiteRT/ExecuTorch/MNN for edge.
- Measure time-to-first-token, decode throughput and peak memory on your own prompt lengths.
- Check quantization format and license before downloading a model; quantized weights can trade quality for memory.

## Contributing

One project per PR. Give the canonical repository, the model types it runs, the hardware backends it supports and one practical limitation. We prefer projects that still accept issues or have clear maintenance status.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR, then run `python scripts/build.py --check` and `python -m unittest discover -s tests -v`.

## License

MIT — see [LICENSE](LICENSE).
