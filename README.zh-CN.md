# Awesome AMD Strix Halo（AMD Strix Halo 精选列表） [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md) | 简体中文

> 精选的 AMD Strix Halo 及其统一内存 Ryzen AI 机器 LLM 推理引擎、工具、指南与资源列表。

**可搜索站点：** [jwmoss.github.io/awesome-strix-halo](https://jwmoss.github.io/awesome-strix-halo/)

Strix Halo 是 AMD 的桌面 APU 系列（`gfx1151`）：Ryzen AI Max 385、Max+ 390 和 Max+ 395，配备 Radeon 8050S（32 CU）或 8060S（40 CU）RDNA 3.5 iGPU，以及最高 128 GB LPDDR5X-8000 统一内存（GPU 通过 GTT 寻址），旁边还有 XDNA 2 NPU。不同配置在内存（32、64 或 128 GB）、CPU 核心数（8、12 或 16）、iGPU（32 或 40 CU）和固件 UMA/GTT 设置上不同，因此列表中的数字属于作者注明的配置。机器包括 Framework Desktop、AMD Ryzen AI Halo 开发机、GMKtec EVO-X2、Bosgame M5、Minisforum MS-S1 MAX、ASUS ROG Flow Z13 和 GEEKOM A9 Mega。社区为这颗芯片做出了异常多的从零引擎；本列表连同作者发布的证据一起收录。

**平台要点：** `x86_64` · `gfx1151` · `RDNA 3.5, 32–40 CU` · `~250 GB/s LPDDR5X-8000` · `32 / 64 / 128 GB 统一内存` · `XDNA 2 NPU` · `USB4 / Thunderbolt`

条目必须在其 README 中写明 Strix Halo、Ryzen AI Max、Radeon 8050S/8060S 或 `gfx1151`，或发布在该硬件上测得的结果。仅仅能在这里运行的通用 ROCm 或 LLM 工具不收录。注：维护者（jwmoss）在下方列出了自己的项目（owl、strixhalo-doctor）；它们与其它条目遵循相同标准。

## 目录

- [官方与平台](#官方与平台)
- [安装与配置](#安装与配置)
- [推理引擎](#推理引擎)
  - [Strix Halo 引擎](#strix-halo-引擎)
  - [llama.cpp 分支与构建](#llamacpp-分支与构建)
  - [vLLM 与 SGLang](#vllm-与-sglang)
  - [Strix Halo 上的跨平台引擎](#strix-halo-上的跨平台引擎)
- [多机与混合部署](#多机与混合部署)
- [微调](#微调)
- [量化、模型与扩展](#量化模型与扩展)
- [基准测试](#基准测试)
- [服务栈与控制平面](#服务栈与控制平面)
- [图像与媒体生成](#图像与媒体生成)
- [音频与语音](#音频与语音)
- [工具与监控](#工具与监控)
- [操作系统与容器](#操作系统与容器)
- [社区与资源](#社区与资源)
- [贡献者](#贡献者)
- [参与贡献](#参与贡献)

## 官方与平台

- [lemonade-sdk/lemonade](https://github.com/lemonade-sdk/lemonade) - AMD 支持的本地方 AI 服务器，将 Radeon GPU 与 XDNA 2 NPU 后端统一到一个模型目录和 OpenAI 兼容 API。
- [ROCm/hrx-system](https://github.com/ROCm/hrx-system) - AMD 的 Loom 编译器与 loom-serve 引擎，面向 CPU、GPU 和 NPU，提供微秒级 JIT，Strix Halo 内核以源码形式随模型包发布。
- [ROCm/TheRock](https://github.com/ROCm/TheRock) - AMD 从源码构建 ROCm 的构建系统，是在新消费级芯片上获得 gfx1151 的 HIP、PyTorch 和 Triton 组件的路径。

## 安装与配置

- [burrellka/MyStrixHaloSetup](https://github.com/burrellka/MyStrixHaloSetup) - 两天搞定的 Linux Mint 与 Ubuntu 24.04 指南：128 GB 配置可用约 120 GB 内存，NPU 与 GPU 并行，两个引擎共用一个 API。
- [Graphene-Lab/Ryzen-AI-Max-395-SUPERFAST](https://github.com/Graphene-Lab/Ryzen-AI-Max-395-SUPERFAST) - 无人值守的 Fedora 44 安装器，带四个调优配置，其中 122B MoE 在单机上达到 25 至 28 tok/s。
- [hellas-ai/nix-strix-halo](https://github.com/hellas-ai/nix-strix-halo) - Nix flake 工作区，为 gfx1151 打包 ML 库，使用 ROCm 10.2.0 与 TheRock 发布的 Python wheels。
- [hogeheer499-commits/strix-halo-guide](https://github.com/hogeheer499-commits/strix-halo-guide) - 有原始日志佐证的指南：在 Radeon 与 NPU 上跑 Qwen4、MTP 草稿深度、Ollama 与 llama.cpp 配方，以及跨 OEM 数据。
- [mritzco/strixhalo-recipes](https://github.com/mritzco/strixhalo-recipes) - 可复现的 llama.cpp 服务配方登记库，包含脚本、原始测量数据，以及面向 Strix Halo 级 Linux 机器的贡献流程。
- [paolino/dwarfstar-nix](https://github.com/paolino/dwarfstar-nix) - 为 gfx1151 构建 DwarfStar ROCm 后端的 Nix flake，让 NixOS 主机跳过手动安装 ROCm。
- [sypherin/strix-halo-setup](https://github.com/sypherin/strix-halo-setup) - 带各模型数据的舰队切换配置记录：Arete-27B 在 ROCmFPX 上 45.2 tok/s，Qwen3.8-Flash-Next 在 halogen 上 72.0 tok/s。
- [valentijnvenus/localAIonStrixHalo](https://github.com/valentijnvenus/localAIonStrixHalo) - 面向 Minisforum MS-S1 Max（Ryzen AI Max+ 395）的五部分、45 章本地 AI 指南，覆盖 ROCm 与 128 GB 统一内存。

## 推理引擎

llama.cpp, Ollama, vLLM and SGLang all landed `gfx1151` paths upstream. The entries below are the Strix-specific forks, engines, images and plugins that went beyond them.

### Strix Halo 引擎

- [1bit-MONSTER/engine](https://github.com/1bit-MONSTER/engine) - 模型无关引擎，通过 AMD HRX 运行时在 GPU 上服务、通过自有运行时在 XDNA 2 NPU 上服务，以可启动镜像和 Lemonade 后端发布。
- [BlackRiver-AI/DeepRiver-Flash-Server](https://github.com/BlackRiver-AI/DeepRiver-Flash-Server) - Gufo 补丁系列，在 128 GB 上运行完整 DeepSeek V4.1 Flash 1214 检查点：全部 384 个专家、1M 上下文、103 GiB SSD 常驻 Engram 表。
- [Cheblan/faf](https://github.com/Cheblan/faf) - 为并发编码代理打造的 HIP 引擎，服务 Qwen4-35B-A3B、Qwen3.8-Flash-Next 和 Mistral 5 Nano，支持 1M token 槽位和 Responses API。
- [gufo-org/gufo](https://github.com/gufo-org/gufo) - 面向统一内存 Ryzen AI 机器的开放引擎，在 gfx1151 上用单个二进制服务文本、视觉、语音和图像模型，支持扩展和 USB4 双机模式。
- [haloforge-labs/bubo](https://github.com/haloforge-labs/bubo) - Gufo 的原生 Windows 分支，使用 AMD HIP，针对 96 至 128 GB 的 Strix Halo 笔记本调优，支持 200k token 上下文。
- [HawgAuto/DeepStrix](https://github.com/HawgAuto/DeepStrix) - 未量化的 DeepSeek-V4.1-Flash 763B，通过 libiree 在 GPU 和 NPU 上从 NVMe 流式读取专家，不链接 HIP、HSA 或 XRT。
- [Heretek-AI/chlorine-server](https://github.com/Heretek-AI/chlorine-server) - 根据行为记录对闭源 halogen 0.1.3 引擎进行的 AGPL 净室重建，在相同权重上贪心输出逐 token 一致。
- [hon6/hon6-qwen4-inference](https://github.com/hon6/hon6-qwen4-inference) - llama.cpp 分支加手写 HIP 解码器，面向 Qwen4-35B-A3B，报告 prefill 与 Gufo 相当、decode 高于 halogen。
- [hyukudan/strix-halo-engine-lab](https://github.com/hyukudan/strix-halo-engine-lab) - C++ 引擎实验室，支持 Qwen、DeepSeek、GLM、MiniMax 和 Nemotron 模型，可单机或 USB4 双机运行。
- [IIIIIllllIIIIIlllll/Qwenox](https://github.com/IIIIIllllIIIIIlllll/Qwenox) - 面向 Ryzen AI Max 395 的推理框架，支持 Linux 和 Windows，仅支持 Qwen3.8-Flash-Next，作为学习参考。
- [jaedync/crucible-strix-halo](https://github.com/jaedync/crucible-strix-halo) - C++/HIP 与 Rust 引擎：Qwen4 单流 126 tok/s，GLM-5.3-Flash 与 DSpark 草稿的 DeepSeek 支持 1M 上下文，并提供 Anthropic API。
- [julianmb/halofpx](https://github.com/julianmb/halofpx) - Lemonade 风格多模型服务器，采用 RDNA 3.5 Wave64 与 ROCmFPX 内核，可热切换 Nemotron、Ornith 和 DeepSeek V4 构建。
- [kingjones30/superroc](https://github.com/kingjones30/superroc) - GGUF 引擎，服务 4-bit ROCmFP4 构建，支持 MTP 与 DSpark 草稿和视觉，提供 OpenAI 与 Anthropic 兼容 API。
- [mavizao/napkin](https://github.com/mavizao/napkin) - 面向 Windows 11 和 Linux 的原生引擎，利用单芯片的 GPU、NPU 和共享内存，提供 OpenAI 与 Anthropic 端点。
- [mikealanni/strix-halo-pipeline](https://github.com/mikealanni/strix-halo-pipeline) - Python 流水线，同时在 XDNA 2 NPU 与 RDNA 3.5 iGPU 上运行模型，并暴露一个 OpenAI 兼容端点。
- [mrsirg97-rgb/libosmos](https://github.com/mrsirg97-rgb/libosmos) - C 与 HIP 引擎，从 SSD 流式读取路由专家，支持最多 1M 上下文，单会话或十六个代理时输出均为 0-ULP 位精确。
- [otheru-ai/ember](https://github.com/otheru-ai/ember) - 只为 gfx1151 和 DeepSeek-V4-Flash 构建的引擎，协同调优 CPU、GPU、统一内存和可选的 XDNA 2 NPU 路径。
- [peonist-ai/halogen-flash-server](https://github.com/peonist-ai/halogen-flash-server) - 为一个 GPU 和一个模型系列编写的引擎：Qwen3.8-Flash-Next 代码解码 100 tok/s，代理首 token 1.2 秒，闭源且受 EULA 约束的镜像。
- [shawnshekari/strixite](https://github.com/shawnshekari/strixite) - 从零编写的 HIP 引擎，Qwen4-35B-A3B 8-bit 在 32k 到 480k 上下文保持约 70 tok/s 解码，每机两个 512k 槽位。
- [shisa-ai/hipEngine](https://github.com/shisa-ai/hipEngine) - HIP 优先的服务器，不依赖 PyTorch，针对 RDNA 3 和 RDNA 3.5 调优，支持连续批处理、共享 KV 池和前缀缓存。
- [spule-dev/spule](https://github.com/spule-dev/spule) - 独立 EXL3 引擎，可在单机运行 95B 模型，或在 USB4 TP=2 双机上运行 422B 模型，运行时不需要 Python、PyTorch 或 hipBLAS。
- [strigid-ai/strigid](https://github.com/strigid-ai/strigid) - Gufo 的净室分支，面向 Mistral 5 Nano 95B：贪心解码 119 至 158 tok/s，8 用户合计 214 tok/s，原生视觉并常驻图像模型。
- [tsaipifong/whirl-llm](https://github.com/tsaipifong/whirl-llm) - Windows C++/HIP 引擎，只需 AMD 驱动，在 Radeon 8060S 上各提示长度均测得领先 llama.cpp b11960。
- [VincentBailly/taranis](https://github.com/VincentBailly/taranis) - 完全开放的引擎与调优 HIP/ROCr 运行时，面向 Qwen3.8-Flash-Next，在 Strix Halo 上解码比原版 llama.cpp 快 89%。

### llama.cpp 分支与构建

- [Aristo94/GSQHalo.cpp](https://github.com/Aristo94/GSQHalo.cpp) - 运行 Qwen3.8-Flash-Next GSQ-RCO 量化的 llama.cpp 分支，ROCm prefill 更快并支持 MTP 草稿。
- [ciru-ai/Qwen3.8-Flash-CIRU-STRIX-IU4](https://github.com/ciru-ai/Qwen3.8-Flash-CIRU-STRIX-IU4) - 面向 Strix Halo 上 Qwen3.8-Flash-Next 的 CIRU llama.cpp 运行时与量化包。
- [daimonionnn/amd-rocmfpx-for-win](https://github.com/daimonionnn/amd-rocmfpx-for-win) - ROCmFPX llama.cpp 分支的唯一 Windows 构建，PowerShell 栈，包含经测量的生产配置和被否决的调优思路。
- [hec-ovi/llama-vulkan-strix](https://github.com/hec-ovi/llama-vulkan-strix) - Docker Compose 通过 Vulkan 在 gfx1151 上服务量化与去审查的 Qwen、Gemma 和 Laguna GGUF。
- [Lychee-Technology/llama-cpp-for-strix-halo](https://github.com/Lychee-Technology/llama-cpp-for-strix-halo) - 为 gfx1151 提供 CI 构建的上游 llama.cpp 二进制，包含 ROCm HIP、Zen 5 目标优化和 GGML_HIP_UMA 统一内存标志。
- [Nathanw1014/strix-halo-llamacpp](https://github.com/Nathanw1014/strix-halo-llamacpp) - 包含 Flash-Attention 与 MoE-prefill 修复及当前 Mesa 的 llama.cpp 构建，并有证据包把每项加速追溯到原始运行。
- [pwilkin/strix-halo](https://github.com/pwilkin/strix-halo) - 固定版本的 Qwen3.8-27B 栈：自定义 ROCr 与 HIP、带 UMA 调度环的 llama.cpp 分支、IQ4_XS 权重和 DFlash2 sidecar。
- [rulith-dev/rulith-inference](https://github.com/rulith-dev/rulith-inference) - Windows 安装器与修改了 217 个文件的 llama.cpp，以桌面应用或 OpenAI API 服务四个模型，草稿加速最高 69 tok/s。

### vLLM 与 SGLang

- [asf0/libstrix](https://github.com/asf0/libstrix) - vLLM 插件，无需改源码即可换入 gfx1151 HIP 内核和可选 XDNA 2 prefill 路径：64k 下 prefill 快 11 至 31 倍。
- [charlie12345/vLLM-AMD](https://github.com/charlie12345/vLLM-AMD) - 树外 vLLM 插件，加入 RDNA 3.5 WMMA 内核和双 USB4 TP=2 传输，可在一到两台机器上运行 400B 至 600B MoE 模型。
- [hec-ovi/vllm-awq4-qwen](https://github.com/hec-ovi/vllm-awq4-qwen) - AWQ-INT4 Qwen 3.6-27B 加 DFlash 草稿的 Docker 配方：单流峰值 24.8 tok/s，支持视觉与工具，256K 上下文。
- [JeremiahM37/strix-halo-sglang](https://github.com/JeremiahM37/strix-halo-sglang) - 面向 gfx1151 的 SGLang Docker 镜像，因为 AMD 的 `rocm/sgl-dev` 只面向数据中心，八路并发达到 Ollama 的 4.76 倍。
- [kyuz0/amd-strix-halo-vllm-toolboxes](https://github.com/kyuz0/amd-strix-halo-vllm-toolboxes) - 跟踪稳定 ROCm 和当前 vLLM 版本的 vLLM 容器，兼容 toolbx，通过 AI Toolbox Cockpit 安装。

### Strix Halo 上的跨平台引擎

Engines built for several architectures that document Strix Halo support with measured numbers.

- [antirez/ds4](https://github.com/antirez/ds4) - DwarfStar 的紧凑 C 引擎，面向 DeepSeek V4、GLM 5.3 和 Qwen4，在 gfx1151 上以 Metal、CUDA 和 ROCm 构建。
- [Atlas-Inf/atlas](https://github.com/Atlas-Inf/atlas) - 无依赖的纯 Rust 引擎，已验证 GB10 与 gfx1151 目标，提供一条命令的 OpenAI 端点。
- [mw00/project-maya](https://github.com/mw00/project-maya) - 在 NVIDIA、AMD 和 Intel Arc 上跨 VRAM、RAM 和 NVMe 流式运行的 MoE 运行时：USB4 双机 1M 上下文 36.5 tok/s。
- [Niko1221/Strata](https://github.com/Niko1221/Strata) - 一键引擎与桌面应用，支持 Windows、Linux 和 Mac，在该 GPU 上提供 DFlash2 草稿和原生紧凑量化。
- [vcruz305/exllamav3-amd](https://github.com/vcruz305/exllamav3-amd) - ExLlamaV3 的 RDNA 3.5 移植：WMMA GEMV 内核、分组 MoE、int8 mixer 和 MTP，在 Strix Halo 上 41 tok/s。
- [warpfront/hipfire](https://github.com/warpfront/hipfire) - RDNA 原生 Rust 引擎，贡献者测得 Strix Halo 上 Qwen3.8-27B 解码 135.3 tok/s。
- [Yamz-Labs/kyojin](https://github.com/Yamz-Labs/kyojin) - 基于 ExLlamaV3 的引擎与模型包，可运行 100 GB 级模型：Qwen3.8-Flash-Next 53 tok/s，并有并行 RTX 与 MLX 路径。

## 多机与混合部署

Two Strix Halo boxes join over USB4 or Thunderbolt, or a Radeon dGPU augments the iGPU through PCIe, OCuLink or a dock.

- [asf0/radiance-strix-egpu](https://github.com/asf0/radiance-strix-egpu) - Radiance 分支，在 iGPU 旁加入辅助 R9700：Qwen3.8-Flash-Next 拆分到两张卡，113 GiB 全驻留，解码约 117 tok/s。
- [ayysasha/Strix-halo-dual-optimized](https://github.com/ayysasha/Strix-halo-dual-optimized) - USB4 双机 TP=2 vLLM 配方，使用调优的融合 MoE Triton 配置和单飞行策略，互连延迟降低约 8 倍。
- [DasDigitaleMomentum/strix-halo-cuda-combined-toolbox](https://github.com/DasDigitaleMomentum/strix-halo-cuda-combined-toolbox) - Distrobox 容器，在单个构建中同时包含 llama.cpp 的 ROCm 和 CUDA 后端，可与 NVIDIA 显卡做双 GPU 张量拆分。
- [hyukudan/strix-halo-usb4-driver](https://github.com/hyukudan/strix-halo-usb4-driver) - Linux 7.3 补丁系列，把两台机器原生的 AMD USB4 控制器变成用于分布式推理的 DMA 互连。
- [jyatesdotdev/strix-rdma](https://github.com/jyatesdotdev/strix-rdma) - 基于 Thunderbolt NHI DMA 环的两主机通用 RDMA 传输，与工作负载无关，带 CI 测试。
- [pepuscz/strix-halo-llm](https://github.com/pepuscz/strix-halo-llm) - BOSGAME M5 上六个模型的实测配方，其中三个通过两张 OCuLink RX 7900 XTX 在真实代码提示上提升到 39 至 61 tok/s。
- [Shoestring-dev/StrixFold](https://github.com/Shoestring-dev/StrixFold) - TensorFold HIP 后端与 Strix 内核，通过 USB4 或 RDMA 将 DeepSeek-V4.1-Flash 拆分到两台机器：双机代码 77.1 tok/s。
- [sixvolts/llama-halo-hybrid](https://github.com/sixvolts/llama-halo-hybrid) - llama.cpp 分支，通过 PCIe、OCuLink 或 USB4 把 120B+ MoE 模型拆分到 APU 和附加 Radeon 上，附各显卡启动配方。
- [sybil-solutions/framework-research](https://github.com/sybil-solutions/framework-research) - 多月研究日志，在 Framework Desktop 与 RTX 3090 上通过 llama.cpp RPC 运行，共 34 个编号任务。
- [wkljohn/ds4-strix-halo-tp-odinlink](https://github.com/wkljohn/ds4-strix-halo-tp-odinlink) - ds4 分支，以 TP=2 通过 OdinLink USB4/TB5 RDMA、RoCE v2 或原生 InfiniBand 运行 153 GiB Q4_K DeepSeek V4 Flash。

## 微调

- [1ordo/strix-halo-unsloth](https://github.com/1ordo/strix-halo-unsloth) - 面向 gfx1151 的 PyTorch 与 Unsloth 安装配方，固定内核 6.17.8 与 ROCm 7.1。
- [h34v3nzc0dex/strix-halo-llm-finetune-guide](https://github.com/h34v3nzc0dex/strix-halo-llm-finetune-guide) - 补丁与调优指南，让 128 GB 单机上的多日 27B+ 微调可运行，并附进程外评估编排器。
- [kyuz0/amd-strix-halo-llm-finetuning](https://github.com/kyuz0/amd-strix-halo-llm-finetuning) - 用于 Ryzen AI 395+ 上 LLM 微调的工具箱容器镜像，属于 Strix Halo AI Toolboxes 项目。
- [t-sinclair2500/unsloth_studio_rocm_Halo_Strix](https://github.com/t-sinclair2500/unsloth_studio_rocm_Halo_Strix) - 在 Linux 上使用 ROCm 进行 LoRA 与 QLoRA 训练的 Unsloth Studio 上手文档。

## 量化、模型与扩展

- [boomskats/gufochonk](https://github.com/boomskats/gufochonk) - Mistral 5 Nano 的 Gufo 扩展，保留 MXFP4 专家与 Q8_0 稠密权重，支持 MTP 深度 3 和 Pixtral 视觉：解码 41.4 tok/s。
- [ciru-ai/Inkling-2-Mini-CIRU-Halo-Agent-gfx1151](https://github.com/ciru-ai/Inkling-2-Mini-CIRU-Halo-Agent-gfx1151) - Inkling 2 Mini 重打包，为调优的 ROCm vLLM 运行时适配专家，并支持 DSpark 草稿。
- [franzmoca/ds41-gufo-extension](https://github.com/franzmoca/ds41-gufo-extension) - Gufo 扩展，加入 DeepSeek V4.1 Flash，支持 DSpark 草稿、视觉、工具调用和 SSD 专家流式读取。
- [franzmoca/hy4-gufo-extension](https://github.com/franzmoca/hy4-gufo-extension) - 面向腾讯 Hy4.1 和 Hy4 Flash 的 Gufo 扩展：GGUF 与 EXL3 包，支持 DFly2 草稿、视觉和工具调用。
- [headbouyJB/inkling2-gufo](https://github.com/headbouyJB/inkling2-gufo) - 通过 HIP 内核在 gfx1151 上运行 Inkling 2 Mini 的 Gufo 扩展。
- [julianmb/ds4fa](https://github.com/julianmb/ds4fa) - 在 gfx1151 上通过 ROCmFPX 和 DSpark 运行 DeepSeek V4 Flash 284B：解码最高 32 tok/s，prefill 约 250 tok/s。
- [julianmb/haloq38flash](https://github.com/julianmb/haloq38flash) - Qwen3.8-Flash-Next 91 GiB 量化，带 4-bit n-gram 表，SSD 流式读取到 262k 上下文，MTP 解码 56 tok/s。
- [julianmb/q38rocm](https://github.com/julianmb/q38rocm) - Qwen 3.8 27B 的 4.26 bpw ROCmFP4_FAST GGUF：在 Mesa RADV Wave64 上配合 MTP 达到 36 tok/s。
- [kingjones30/strix-halo-quant-lab](https://github.com/kingjones30/strix-halo-quant-lab) - ROCmFP4 4-bit 量化实验室，发布大模型量化的实测基准表。
- [KyaniteLabs/qwen38-27b-strix-halo](https://github.com/KyaniteLabs/qwen38-27b-strix-halo) - 在 1400 美元机器上冻结的 Qwen3.8-27B 最优配置，262k 上下文检索精确，并修复视觉塔。

## 基准测试

- [aic0d3r/local-ai-harness](https://github.com/aic0d3r/local-ai-harness) - 安装引擎、在你的机器上测量并一条命令切换：halogen、gufo、osmos、CIRU、Strata、Maya 和 Kyojin 路线，均附实测数字。
- [botAGI/agmind-bench](https://github.com/botAGI/agmind-bench) - 可复现的 llama.cpp 基准框架，将该 APU 与 NVIDIA DGX Spark 对比。
- [botAGI/strix-halo-llm-benchmarks](https://github.com/botAGI/strix-halo-llm-benchmarks) - Radeon 8060S 配 128 GB 统一内存的 llama.cpp Vulkan 与 ROCm 实测数据。
- [GEEKOMOfficial/geekom-a9-mega-local-llm-benchmarks](https://github.com/GEEKOMOfficial/geekom-a9-mega-local-llm-benchmarks) - 厂商在 A9 Mega（Ryzen AI Max+ 395 与 388）上的 100 次可复现 llama.cpp 基准记录。
- [huppiflupp/strix-halo-llm-speeds](https://github.com/huppiflupp/strix-halo-llm-speeds) - 作者在 128 GB Max+ 395 上测过的所有 LLM 速度汇总，包括生成和提示 token 每秒。
- [sudoingX/qwen4-35b-mtp](https://github.com/sudoingX/qwen4-35b-mtp) - 对 Qwen4-35B-A3B GGUF 内置 MTP 头的成对 A/B 测试：在三类硬件上解码提升 1.45 至 1.71 倍，包括本机完整 1M 窗口。
- [tomasreminek/strix-halo](https://github.com/tomasreminek/strix-halo) - 带冻结 CSV、日志和补丁的实测配方：DeepSeek V4.1 Flash 1214 解码 29.4 至 34.8 tok/s，支持 1M token 上下文。

## 服务栈与控制平面

- [apellegr/Strix-Halo-Models](https://github.com/apellegr/Strix-Halo-Models) - 服务器工具包，含 38 个预调优模型配置和基准：Qwen3 Coder 30B MoE 70 tok/s，GPT-OSS 120B 51 tok/s。
- [botAGI/AGmind64](https://github.com/botAGI/AGmind64) - 已完成的单命令自托管栈，面向 Strix Halo：本地 OpenAI 兼容 LLM、嵌入、RAG、可观测性和 SSO。
- [botAGI/strix-halo-multislot](https://github.com/botAGI/strix-halo-multislot) - 多槽位服务配方与诚实基准，在 llama.cpp Vulkan 上 32 路并发合计 236 tok/s。
- [Hal0ai/hal0](https://github.com/Hal0ai/hal0) - 自托管平台，把 128 GB 机器变成私有 OpenAI 兼容设备：后端槽位、网关，以及基于 FastAPI 和 systemd 的 Vue 界面。
- [jaedync/crucible-kiln](https://github.com/jaedync/crucible-kiln) - 面向 Crucible 机器的实时仪表盘与 OpenAI 网关，从 systemd 日志读取引擎进度。
- [jwmoss/owl](https://github.com/jwmoss/owl) - NixOS 模块，以 systemd 服务运行 halogen、Gufo 和 Maya，一次一个模型，带 GPU 内存预检和 SHA 校验权重。
- [ztobs/strix-halo-llm-stack](https://github.com/ztobs/strix-halo-llm-stack) - 基于 llama-swap 的前端，把 Lemonade 的 llama.cpp 构建与 Gufo 放到一个端点和目录后，并提供模型与密钥 TUI。

## 图像与媒体生成

- [bkpaine1/AMD-Strix-Halo-AI-Guide](https://github.com/bkpaine1/AMD-Strix-Halo-AI-Guide) - 基于 ComfyUI 和 TheRock 的 LTX-2 音视频生成指南：128 GB 上约 10 分钟生成 10 秒带语音视频。
- [ciru-ai/ComfyUI-CiruImageAccelerator](https://github.com/ciru-ai/ComfyUI-CiruImageAccelerator) - ComfyUI 节点，用针对 gfx1151 的打包注意力路径预测 Qwen Image 2.1 Turbo 去噪输出，减少采样步数。
- [hec-ovi/comfyui-strix-docker](https://github.com/hec-ovi/comfyui-strix-docker) - Ubuntu 26.04 上的 ComfyUI 容器，使用 uv 管理 Python 并固定 TheRock 栈。
- [hec-ovi/text-to-3D-skill](https://github.com/hec-ovi/text-to-3D-skill) - 文本到 GLB 流水线，将 FLUX.2 klein 与仅 Vulkan 的 TRELLIS.2 引擎配对运行在集成 GPU 上。
- [IgnatBeresnev/comfyui-gfx1151](https://github.com/IgnatBeresnev/comfyui-gfx1151) - 在 gfx1151 上带 PyTorch 与 flash-attention 的 Docker 化 ComfyUI，基于 AMD 预览版 wheels。
- [kyuz0/amd-strix-halo-comfyui-toolboxes](https://github.com/kyuz0/amd-strix-halo-comfyui-toolboxes) - 完整 ROCm 的 ComfyUI 容器，在 64 至 128 GB 机器上提供经验证的 Flux、Wan 和 Hunyuan 图像与视频工作流。
- [kyuz0/amd-strix-halo-image-video-toolboxes](https://github.com/kyuz0/amd-strix-halo-image-video-toolboxes) - 面向 gfx1151 的图像与视频生成工具箱容器集，属于 Strix Halo AI Toolboxes 项目。
- [Legendofzaday/halodiffuse](https://github.com/Legendofzaday/halodiffuse) - Rust 与 Vulkan 扩散运行器，附 SD 3.5 Large Turbo 和 Z-Image-Turbo 基准表。
- [pccr10001/comfyui-gfx1151-fa](https://github.com/pccr10001/comfyui-gfx1151-fa) - 带 Flash Attention 的 Docker Compose ComfyUI 构建，面向 gfx1151 上的 Ryzen AI Max+ 395。
- [zacharydenton/h3-hrx](https://github.com/zacharydenton/h3-hrx) - 在 Loom 内核上用 Rust 实现 MiniMax H3 图像、视频和音频生成：128 GB 上 5 秒 1344x768 带音频片段约 32 分钟。

## 音频与语音

- [julianmb/npuhalo-speech](https://github.com/julianmb/npuhalo-speech) - 在 50 TOPS XDNA 2 NPU 上运行 Whisper-v3-turbo，配合 pyannote 说话人分离、OpenAI 兼容服务器和浏览器工作室。
- [shawnshekari/navi-tts](https://github.com/shawnshekari/navi-tts) - 纯 HIP 的 Qwen3-TTS 引擎，在该 APU 上测得首音频 98 毫秒，提供 OpenAI 与 XTTS 方言 API。

## 工具与监控

- [boxwrench/xdna-top](https://github.com/boxwrench/xdna-top) - Linux 终端监控器，记录 GPU 内存使用以及每进程 NPU 提交与完成。
- [ianbarber/strix-halo-skills](https://github.com/ianbarber/strix-halo-skills) - Claude Code 技能，在官方 wheels 不可用的 gfx1151 上安装 PyTorch。
- [jwmoss/strixhalo-doctor](https://github.com/jwmoss/strixhalo-doctor) - 只读诊断 CLI，将系统、GPU 和容器信号转成可能原因与证据。
- [LaurentZuijdwijk/bosgame-m5-gnome-extension](https://github.com/LaurentZuijdwijk/bosgame-m5-gnome-extension) - Bosgame M5 的 GNOME 顶栏功率等级指示器。
- [lhl/amdtop](https://github.com/lhl/amdtop) - 基于 amdgpu_top 的 TUI 前端，增加 XDNA 2 NPU 遥测，风格类似 nvitop。
- [loom-fun/loom-skills](https://github.com/loom-fun/loom-skills) - 让 Claude、Codex 或 Pi 编写并服务 gfx1151 上 Loom 模型程序的代理技能。
- [mattkeenan/zenpower5](https://github.com/mattkeenan/zenpower5) - 内核驱动，通过 SVI2 和 RAPL 在 sysfs 暴露 Zen 5 温度、电压、电流和功率。
- [nathanmarlor/strix-halo-fan-control](https://github.com/nathanmarlor/strix-halo-fan-control) - 迷你主机 EC 风扇直接控制，在 Bosgame M5 上验证，解决持续负载降频。
- [netpub/strix-halo-dashboard](https://github.com/netpub/strix-halo-dashboard) - 面向 Fedora 与 Podman quadlet 主机上 llama-server 的自托管仪表盘。
- [raimondomartire/ms-s1-max-fans-control](https://github.com/raimondomartire/ms-s1-max-fans-control) - Minisforum MS-S1 MAX 的 Linux 风扇控制。
- [woct0rdho/rdna35-isa-markdown](https://github.com/woct0rdho/rdna35-isa-markdown) - 转为 Markdown 的 RDNA 3.5 指令集手册，便于 AI 检索。

## 操作系统与容器

- [gufo-org/toolboxes](https://github.com/gufo-org/toolboxes) - 从固定 Nix flake 推导构建的可复现 Docker 与 Podman 镜像，面向 gfx1151 和 XDNA 2，以专用非 root 用户运行。
- [jonah-malone/strix-halo-proxmox](https://github.com/jonah-malone/strix-halo-proxmox) - 在此平台上构建带 GPU 直通 Proxmox VM 的 Ansible 与 Terraform 流水线。
- [kyuz0/amd-strix-halo-gfx1151-toolboxes](https://github.com/kyuz0/amd-strix-halo-gfx1151-toolboxes) - Strix Halo AI Toolboxes 容器家族索引及中央主机安装指南。
- [kyuz0/amd-strix-halo-toolboxes](https://github.com/kyuz0/amd-strix-halo-toolboxes) - 为 gfx1151 预构建的 Vulkan 与 ROCm llama.cpp 容器，通过 AI Toolbox Cockpit 安装更新。
- [kyuz0/strix-halo-ds4-toolbox](https://github.com/kyuz0/strix-halo-ds4-toolbox) - 面向 gfx1151 上 antirez 的 ds4 DeepSeek V4 Flash 引擎的预构建容器，通过 AI Toolbox Cockpit 安装。

## 社区与资源

- [1337hero/awesome-rdna](https://github.com/1337hero/awesome-rdna) - 姊妹精选列表，收录 AMD RDNA 显卡（RX 7000 到本 APU）的 AI 与 LLM 工具。
- [r/StrixHalo](https://www.reddit.com/r/StrixHalo/) - 社区 subreddit，本列表多数引擎在此首次发布，含基准与排障。
- [Strix Halo HomeLab wiki](https://github.com/kyuz0/strixhalo-homelab) - 社区 wiki，覆盖 Ryzen AI MAX 系统的硬件、操作系统和 AI 设置。
- [Strix Halo Stars](https://strix-halo-stars.com/) - 采访为该平台开发软件的人，包括 AMD 的 Lemonade 团队。

## 贡献者

感谢所有贡献条目、修复和评审的人。见[贡献者图表](https://github.com/jwmoss/awesome-strix-halo/graphs/contributors)。

## 参与贡献

欢迎贡献。提交 pull request 前请阅读[贡献指南](contributing.md)。本项目遵循[行为准则](code-of-conduct.md)。
