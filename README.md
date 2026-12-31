<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="100%" alt="unamedkr — Local AI, LLM systems, GPU kernels">
  </picture>
</p>

<p align="center">
  <a href="https://quantumai.kr"><img src="https://img.shields.io/badge/QuantumAI-quantumai.kr-2563eb?style=for-the-badge&logoColor=white" alt="quantumai.kr"></a>
  <a href="https://h3lab.kr"><img src="https://img.shields.io/badge/H3LAB-h3lab.kr-7c3aed?style=for-the-badge" alt="h3lab.kr"></a>
  <a href="https://github.com/ailab-kr"><img src="https://img.shields.io/badge/AI%20Lab-ailab--kr-06b6d4?style=for-the-badge&logo=github&logoColor=white" alt="ailab-kr"></a>
  <a href="https://github.com/quantumaikr"><img src="https://img.shields.io/badge/GitHub-quantumaikr-24292f?style=for-the-badge&logo=github&logoColor=white" alt="quantumaikr"></a>
</p>

<p align="center">
  내 PC에서 돌아가는 LLM 엔진, 필요한 정보를 스스로 찾아 답하는 모델, 어떤 GPU에서나 도는 CUDA를 연구하고 만듭니다.<br>
  <sub>Local LLM inference · models that learn where to look · CUDA on any chip</sub>
</p>

<h3 align="center">🚀 Projects</h3>

<p align="center">
  <a href="https://github.com/ailab-kr/hexa"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-hexa-dark.svg"><img src="assets/card-hexa-light.svg" width="420" alt="Hexa"></picture></a>
  <a href="https://github.com/ailab-kr/scanning"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-scanning-dark.svg"><img src="assets/card-scanning-light.svg" width="420" alt="Scanning"></picture></a>
</p>
<p align="center">
  <a href="https://github.com/quantumaikr/quant.cpp"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-quant-cpp-dark.svg"><img src="assets/card-quant-cpp-light.svg" width="420" alt="quant.cpp"></picture></a>
  <a href="https://github.com/quantumaikr/KoreanLM"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-koreanlm-dark.svg"><img src="assets/card-koreanlm-light.svg" width="420" alt="KoreanLM"></picture></a>
</p>
<p align="center">
  <a href="https://github.com/ailab-kr/opengpu"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-opengpu-dark.svg"><img src="assets/card-opengpu-light.svg" width="420" alt="OpenGPU"></picture></a>
  <a href="https://github.com/quantumaikr/quantumrag"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-quantumrag-dark.svg"><img src="assets/card-quantumrag-light.svg" width="420" alt="QuantumRAG"></picture></a>
</p>
<p align="center">
  <a href="https://github.com/quantumaikr/findr"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-findr-dark.svg"><img src="assets/card-findr-light.svg" width="420" alt="findr"></picture></a>
  <a href="https://github.com/quantumaikr/orglab"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-orglab-dark.svg"><img src="assets/card-orglab-light.svg" width="420" alt="orglab"></picture></a>
</p>
<p align="center">
  <a href="https://github.com/ailab-kr/hangeol-llm"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-hangeol-llm-dark.svg"><img src="assets/card-hangeol-llm-light.svg" width="420" alt="hangeol-llm"></picture></a>
  <a href="https://github.com/ailab-kr/webrobot"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-webrobot-dark.svg"><img src="assets/card-webrobot-light.svg" width="420" alt="webrobot"></picture></a>
</p>

<h3 align="center">🛠 Recent open-source contributions</h3>

<div align="center">

<sub>4 merged · 4 in review · as of 2026-12-31</sub>

| | Project | Contribution | Status |
|:-:|---|---|:-:|
| 🦙 | **llama.cpp** | sycl: support non-contiguous f32 src0 in OUT_PROD — [#33544](https://github.com/ggml-org/llama.cpp/pull/33544) | ✅ merged |
| 🦥 | **Unsloth** | MoE LoRA targets: a regex scoped to shared_expert no longer enables routed-expert LoRA — [#23149](https://github.com/unslothai/unsloth/pull/23149) | ✅ merged |
| 🐉 | **LLVM** | [clang][SPIR-V] set the kernel calling convention of CUDA/HIP kernels in CodeGen — [#246644](https://github.com/llvm/llvm-project/pull/246644) | ✅ merged |
| 🦥 | **Unsloth** | block_swap: plan the disk tier against the chunked host commit — [unsloth-zoo #3378](https://github.com/unslothai/unsloth-zoo/pull/3378) | ✅ merged |
| 🦙 | **llama.cpp** | convert: support MXFP8/MXFP4 compressed-tensors for Qwen4 (Intel AutoRound), fixes [#33764](https://github.com/ggml-org/llama.cpp/issues/33764) — [#34253](https://github.com/ggml-org/llama.cpp/pull/34253) | 🔍 in review |
| 🦙 | **llama.cpp** | server: keep one context checkpoint per min-step span, fixes [#36351](https://github.com/ggml-org/llama.cpp/issues/36351) — [#36375](https://github.com/ggml-org/llama.cpp/pull/36375) | 🔍 in review |
| 🦥 | **Unsloth** | Qwen4 QSA: left-padded batches use the vectorised indexer mask — [unsloth-zoo #4794](https://github.com/unslothai/unsloth-zoo/pull/4794) | 🔍 in review |
| 💻 | **opencode** | write new PowerShell scripts with a UTF-8 BOM (Korean text on PS 5.1) — [#69027](https://github.com/anomalyco/opencode/pull/69027) | 🔍 in review |
| 🦥 | **Unsloth** | build the device-map skeleton on the meta device (no 41 GB host allocation for Qwen4) — [#23598](https://github.com/unslothai/unsloth/pull/23598) | ↪️ closed in favor of [#25749](https://github.com/unslothai/unsloth/pull/25749) |

</div>

<h3 align="center">🔭 Now</h3>

<p align="center">
  <b><a href="https://github.com/ailab-kr/hexa">Hexa</a></b> — a local LLM inference engine for 16 GB Blackwell cards, measured on Korean.<br>
  <b><a href="https://github.com/ailab-kr/scanning">Scanning</a></b> — a model that learns where information lives, then fetches the source and cites it.<br>
  <b><a href="https://quantumai.kr">QuantumAI</a></b> — a desktop app that turns a plain request into files on your own PC.<br>
  <sub>LLM training & inference on consumer GPUs and Intel Arc</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white">
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white">
  <img src="https://img.shields.io/badge/llama.cpp-000000?style=flat-square">
  <img src="https://img.shields.io/badge/LLVM-262D3A?style=flat-square&logo=llvm&logoColor=white">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/unamedkr/unamedkr/output/snake-dark.svg">
    <img src="https://raw.githubusercontent.com/unamedkr/unamedkr/output/snake.svg" width="100%" alt="contribution snake">
  </picture>
</p>
