# Xu hướng AI Mã nguồn mở 2026-12-08

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-08 02:00 UTC

---

# Báo cáo xu hướng AI mã nguồn mở - 2026-12-08

## 🎯 Tóm tắt hôm nay

**Inference everywhere**: Hôm nay xuất hiện làn sóng mạnh về local inference engines - cộng đồng đang xây infra chạy LLM trên hardware tiêu dùng. Strata (+2852⭐), Magnitude (+1026⭐), basalt (+523⭐) - 3 engines khác nhau cho Intel/AMD/NVIDIA/Apple. Consumer hardware inference không còn là POC.

**Agent tooling mature**: ICM-architect (+1293⭐), archify (+712⭐), OpenCLI (+124⭐) - tools giúp agents tương tác với systems phức tạp. Agents giờ có "architecture" và "skills", không chỉ prompt chains.

**Rockchip NPU ecosystem bloom**: 10 repos về rknpu/rkllm trong 7 ngày. Cộng đồng đang crack Rockchip NPU stack để chạy LLM trên Orange Pi / ROCK boards (<$100 hardware).

## 🗂️ Top repos theo chiều

### 🤖 AI Agents

**hermes-agent** (269K⭐) - NousResearch
- Agent tích hợp memory, planning, tool execution
- "The agent that grows with you"

**Decepticon** (+684⭐ hôm nay)
- Autonomous hacking agent for red team
- Offensive security automation

**CowAgent** (48K⭐)
- Open-source personal AI assistant
- Multi-agent, multi-model, self-evolving với memory
- Lightweight, extensible

**career-ops** (87K⭐)
- AI job search agent: scan boards, score jobs, tailor resume/cover letter
- Chạy local trong Codex/OpenCode/Claude Code
- Giải quyết pain point cụ thể (job hunting)

**Agent-Reach** (118K⭐)
- Cho agents "mắt" đọc internet
- Scrape Twitter, Reddit, YouTube, GitHub, Bilibili, XHS
- Zero API fees

**ppt-master** (83K⭐)
- Docs/topics → native PowerPoint
- Shapes, transitions, animations, charts, audio narration
- Production-ready output

### 🔧 AI Infrastructure

**Strata** (+2852⭐ hôm nay) - C++
- One-click install cho Windows/Linux/Mac
- Support tất cả Intel/AMD/Nvidia/Apple hardware
- Big models trên consumer hardware

**Magnitude** (+1026⭐ hôm nay) - Rust
- Models spread across GPU, RAM, SSD
- Chạy trên everyday Macs/PCs
- Multi-vendor hardware (Apple Silicon, NVIDIA, AMD, Intel, CPU-only)

**basalt** (+523⭐ hôm nay) - C++
- Optimized cho NVIDIA Blackwell
- Specialized inference engine

**omlx** (+305⭐ hôm nay) - Python
- LLM inference server cho Apple Silicon
- Continuous batching + SSD caching
- Menu bar management (macOS native UX)

**ECC** (318K⭐) - JavaScript
- Agent harness performance optimization
- Skills, instincts, memory cho Claude Code/Codex/Cursor
- Research-first development system

**Firecrawl** (218K⭐) - TypeScript
- Knowledge infrastructure cho agents
- Connects agents to web + Alexandria library
- Production crawling/scraping

**caveman** (125K⭐) - Go
- Token compression cho coding agents
- Shorter answers, smaller tool output
- Recoverable originals

**headroom** (81K⭐) - Python
- Compress tool outputs/logs/files/RAG chunks
- 20% fewer tokens for coding agents
- 60-95% cho JSON, same answers
- Library, proxy, MCP server

**chrome-devtools-mcp** (+432⭐ hôm nay) - TypeScript
- Chrome DevTools for coding agents
- Agents có thể inspect browser state

### 🧠 Models & Training

**unsloth** (+483⭐ hôm nay) - Python
- Local UI cho LLM + diffusion training
- Support GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX

**ollama** (189K⭐) - Go
- Chạy Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma
- De facto standard cho local inference

### 📦 AI Applications

**openui** (+1306⭐ hôm nay) - TypeScript
- Open standard cho Generative UI
- Standardization layer cho UI generation

**Infisical** (+582⭐ hôm nay) - TypeScript
- Securing secrets, certificates, access, AI Agents
- Security infra cho AI systems

**archify** (+712⭐ hôm nay) - JavaScript
- Idea/plan/codebase → interactive diagram / one-page answer
- 10 diagram types, Architecture Diagnosis
- Agent skill cho Claude Code, Codex, Cursor

**Graphify** (158K⭐) - Python
- Codebase + docs + schemas → queryable knowledge graph
- Local AST parsing, every edge explained
- No vector store dependency

**claude-mem** (122K⭐) - TypeScript
- Persistent context across sessions
- Captures agent actions, compresses với AI
- Inject relevant context vào future sessions
- Multi-agent support

**daily_stock_analysis** (76K⭐) - Python
- LLM-driven multi-market stock analysis
- Multi-source data, real-time news, auto notifications
- Zero-cost scheduled runs

**siyuan** (47K⭐) - TypeScript
- Privacy-first knowledge workspace
- Humans + AI agents collaborate
- Self-hosted

### 🔍 RAG & Knowledge

**open-webui** (160K⭐) - Svelte
- User-friendly AI interface
- Support Ollama, OpenAI API

**langchain** (150K⭐) - Python
- Agent engineering platform
- De facto framework

**awesome-llm-apps** (147K⭐) - Python
- 100+ AI Agents, Agent Skills, RAG Apps
- Free + open source

**ragflow** (95K⭐) - Go
- Agent-native database
- RAG engine → context infrastructure
- Production-grade

**PaddleOCR** (93K⭐) - Python
- PDF/image → structured data cho AI
- 100+ languages support
- Bridge giữa documents và LLMs

**mem0** (70K⭐) - Python
- Memory layer cho AI agents
- Drop-in infrastructure
- Context persists, built for production

### 🔌 Embedded AI (NPU/Edge)

#### Rockchip NPU ecosystem

**taOS** (618⭐) - Python
- Self-hosted AI agent OS
- Memory, chat, agents, files trên hardware you own
- Offline by default, cloud by choice
- Auto-clustering across consumer hardware (Orange/Raspberry Pi, Mac mini, gaming PC)

**open_rknpu2_lm_infer** (141⭐) - Rust
- Fully open-source LLM inference cho RK3588 NPU
- High-performance

**rcdl** (66⭐) - C++
- RKNPU AI framework cho RK3588/3576/356x
- Vision + speech trên NPU
- RGA preprocessing, MPP codecs, zero-copy pipelines
- C++17 + Python

**rknpu2_matmul_open** (38⭐) - C++
- Matrix multiplication + LLM serving kernels cho RK3588
- "FlashInfer but for RKNPU2"

**rknpu-ops** (7⭐) - C++
- Operator library: GEMM, convolution, LSTM
- RK3562 + RK3588 support

**llama.cpp-rknn-date27** - C++
- Operator-level CPU/NPU placement cho LLM
- Academic paper implementation (DATE 2027)

**rwkv8-rk3588-npu** - C++
- RWKV-8 ("Heron" DeepEmbed) trên RK3588
- 51.8-53.7 tok/s, 376 MB RSS
- 3-core NPU + CPU

**rkllm-docker** (25⭐) - Python
- Run RKLLM one docker command
- Pre-converted models

**nayeli-companion** - Python
- Edge companion LLM trên Orange Pi RK3588
- LoRA deploy, US-compliance safety gate

**rock5c-npu-llm-chat** - HTML
- DeepSeek-R1 1.5B trên ROCK 5C NPU
- C HTTP server (~180 lines)
- Zero-dependency streaming chat UI
- 12.5 tok/s

#### Orange Pi / SBC ecosystem

**nouride** (127⭐) - TypeScript
- Lightweight multi-agent AI engine
- Single daemon
- Homelab-friendly, mini devices (Raspberry Pi, Orange Pi, Geekom, NUC)

**DuckBuddy** (105⭐) - Rust
- Embodied AI robot duck
- Walks, hears, sees, has life of its own
- Feetech servos + Orange Pi Zero 3W
- Based on Pollen Robotics' Microduck

**taosmd** (87⭐) - Python
- Local-first AI memory
- Offline trên 8GB+ RAM machines (SBC, mini PC)
- Zero-loss archive, knowledge graph, hybrid retrieval
- Framework-agnostic

**sbc-emu** (23⭐) - Rust
- Raspberry Pi 4, Orange Pi, Tinker Board emulation
- Pure Rust, down to GPUs
- Stock OS images boot unmodified
- Native + browser

**DietPi** (6.5K⭐) - Shell
- Lightweight distro cho SBCs
- Mature ecosystem

**RaspAP** (5.2K⭐) - PHP
- Full-featured wireless router setup
- Debian-based devices

### 🛠️ Developer Tools

**Flectar Mail** (+270⭐ hôm nay) - Rust
- Native performance email client
- Instant startup, 20 MB memory at idle
- Built for speed from ground up

**OpenCLI** (+124⭐ hôm nay) - JavaScript
- Any website → CLI
- Use logged-in browser by AI agent
- Agents tương tác với web UIs như humans

**ICM-architect** (+1293⭐ hôm nay) - Python
- Design process/idea/problem → ICM workspace
- Folder structure as agent architecture
- Organizational primitive cho agents

## 🔥 Phân tích tín hiệu xu hướng

### 1. **Consumer hardware inference đã sẵn sàng production**

Strata/Magnitude/basalt - 3 engines độc lập, cùng ra trong một ngày, cùng giải quyết: chạy big models trên consumer hardware. Không còn "toy projects" - đây là complete engines với multi-vendor support.

Signal: democratization của LLM inference đang xảy ra. Cloud inference không còn là only option.

### 2. **Rockchip NPU gold rush**

10 repos về rknpu trong 7 ngày - cộng đồng đang reverse-engineer và build open-source stack cho Rockchip NPUs. Orange Pi ($40-80) + RK3588 → hardware platform cho local AI.

Significance:
- open_rknpu2_lm_infer: fully open-source engine
- rknpu2_matmul_open: custom kernels (FlashInfer equivalent)
- rwkv8-rk3588-npu: 51 tok/s production deployment
- Multiple academic papers (llama.cpp-rknn-date27)

Ecosystem health indicators:
- Docker packaging (rkllm-docker)
- Full frameworks (rcdl: vision + speech + codecs)
- Operator libraries (rknpu-ops)
- Working applications (rock5c-npu-llm-chat: 12.5 tok/s với web UI)

This is not exploratory - it's an emerging production platform.

### 3. **Agent architecture đang được chuẩn hóa**

- ICM-architect: folder structure as agent architecture
- archify: multi-diagram-type visualization
- ECC: performance optimization system với skills/instincts/memory
- claude-mem: persistent context infrastructure

Pattern: agents không còn là "prompt + loop". Agents giờ có:
- Architecture (ICM workspaces)
- Skills (reusable capabilities)
- Memory (persistent context)
- Observability (diagrams, debugging)

Giống cách microservices có architecture patterns, agents đang có của riêng mình.

### 4. **Token efficiency arms race**

- caveman: shorter answers, smaller tool output
- headroom: 20-95% fewer tokens, same answers
- Library + proxy + MCP server packaging

Why now: context windows lớn hơn, nhưng speed/cost vẫn matter. Compression tại agent layer, không phải model layer.

### 5. **Local-first infrastructure mature**

- taOS: full AI OS, offline by default
- taosmd: local AI memory với 8GB RAM
- siyuan: knowledge workspace cho humans + agents
- mem0: drop-in memory infrastructure

Trend: privacy + control + cost. Cloud for convenience, local for sensitive/persistent workloads.

### 6. **Vertical AI applications exploding**

Không còn general chatbots. Specific problems:
- career-ops: job hunting automation
- ppt-master: document → native PowerPoint
- daily_stock_analysis: multi-market stock analysis với auto notifications
- PaddleOCR: document → structured data

Pattern: take narrow vertical, solve it completely. Generic → specific là direction.

### 7. **Embodied AI moving to consumer SBCs**

DuckBuddy: embodied AI robot duck trên Orange Pi Zero 3W ($30 board). Vision, speech, motion - all on-device.

Signal: embodied AI không cần datacenter. Consumer SBCs đủ powerful.

### 8. **Knowledge infrastructure vs vector stores**

- Graphify: AST parsing → knowledge graph, no vectors
- ragflow: RAG engine → context infrastructure
- PaddleOCR: OCR → structured data

Shift: from "throw documents vào vector DB" → "build structured knowledge". Deterministic > probabilistic retrieval.

## 🌟 Tâm điểm cộng đồng

### **Strata (+2852⭐)** - Highest single-day growth

One-click install, all hardware vendors. Giải quyết biggest pain: setup complexity. Nếu sustain momentum, có thể thành de facto standard cho cross-platform inference.

### **Rockchip NPU ecosystem** - Fastest growing niche

Từ không có gì → 10 repos production-ready trong vài tuần. Cộng đồng có clear goal (crack NPU stack), diverse approaches (Rust engines, C++ kernels, Python frameworks), và concrete results (50+ tok/s).

Comparable với early CUDA ecosystem hoặc WebGPU adoption.

### **hermes-agent (269K⭐)** - Market leader

NousResearch đang own agent category. Established player, continuous growth.

### **ECC (318K⭐)** - Infrastructure king

Agent harness performance optimization đã reach critical mass. Claude Code/Codex/Cursor đều dùng. Infrastructure play thành công.

### **career-ops (87K⭐)** - Vertical AI showcase

Solving real problem (job hunting), complete solution (CV tailoring, application tracking, interview prep), runs local. Template cho how to build vertical AI apps.

---

**Key takeaway**: 2026-12-08 là snapshot của AI moving from cloud to edge, from general to specific, from experimental to production. Rockchip NPU ecosystem là wildcard - nếu sustain, sẽ shift hardware economics của local AI.

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*