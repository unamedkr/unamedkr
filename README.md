### 안녕하세요, UNAMED입니다 👋

로컬 AI를 연구하고 만듭니다. 내 PC에서 돌아가는 LLM, 조직 문서를 공부하는 모델, 어떤 GPU에서나 도는 CUDA를 다룹니다.

- 🏢 **QuantumAI** — [quantumai.kr](https://quantumai.kr) · GitHub [@quantumaikr](https://github.com/quantumaikr)
- 🧪 **H3LAB** — [h3lab.kr](https://h3lab.kr)
- 🔬 **AI Lab** — 연구 조직 [@ailab-kr](https://github.com/ailab-kr)

---

#### 🚀 공개 프로젝트

| 프로젝트 | 설명 |
|---|---|
| [quant.cpp](https://github.com/quantumaikr/quant.cpp) ⭐ | 7배 긴 문맥을 처리하는 LLM 추론. 순수 C, 의존성 없음, 무손실 KV 캐시 압축, 헤더 하나짜리 라이브러리 |
| [KoreanLM](https://github.com/quantumaikr/KoreanLM) ⭐ | 한국어 언어모델 오픈소스 |
| [OpenGPU](https://github.com/ailab-kr/opengpu) | 수정하지 않은 CUDA C++ 코드를 어떤 칩에서든 실행하고, 실제로 얼마나 잘 도는지 측정. 참조 구현, 적합성 시험, 백엔드 규약 |
| [QuantumRAG](https://github.com/quantumaikr/quantumrag) | 비싼 계산을 색인 단계로 옮겨 빠르고 정확하게 답하는 RAG 엔진 |
| [findr](https://github.com/quantumaikr/findr) | 기억나는 대로 물으면 내 PC가 찾아 주는 로컬 자연어 파일·사진 검색 |
| [orglab](https://github.com/quantumaikr/orglab) | "조직은 마음대로 되는가" — 로컬 AI 7종으로 다시 해 본 조직 실험 |
| [hangeol-llm](https://github.com/ailab-kr/hangeol-llm) | 고등학생부터 LLM 실무까지 한 걸음씩 배우는 인터랙티브 학습 사이트 |
| [webrobot](https://github.com/ailab-kr/webrobot) | 설치 없이 웹 브라우저에서 실제 로봇(LeRobot SO-101)을 제어 |
| [aiboot](https://github.com/ailab-kr/aiboot) | PC를 켜면 바로 로컬 LLM 서버로 부팅(연구 단계) |

#### 🛠 최근 오픈소스 기여

- **LLVM** — [clang][SPIR-V] CUDA/HIP 커널의 호출 규약을 타입이 아니라 CodeGen에서 지정 ([#246644](https://github.com/llvm/llvm-project/pull/246644), 병합)
- **Unsloth** — unsloth-zoo block_swap 디스크 계층 계획 수정 ([#3378](https://github.com/unslothai/unsloth-zoo/pull/3378), 반영), Qwen4 학습 속도 이슈 보고(transformers 5.27에서 약 12배)
- **llama.cpp** — SYCL `OUT_PROD`의 비연속 f32 입력 지원 ([#33544](https://github.com/ggml-org/llama.cpp/pull/33544)), Qwen4 Intel AutoRound 변환 문제 보고
- **opencode** — Windows PowerShell 5.1에서 한글 스크립트가 깨지는 문제 수정 ([#69027](https://github.com/anomalyco/opencode/pull/69027))

#### 🔭 지금 하는 일

- **MARS** (Memory-Augmented Reasoning & Search): 조직 문서를 스스로 공부한 모델이 어디를 찾을지, 근거가 충분한지, 언제 멈출지 판단하는 고급 RAG. 35B MoE를 RTX 5070 Ti 16GB 2장에서 학습
- 소비자 GPU와 Intel Arc에서 LLM 학습·추론 최적화
