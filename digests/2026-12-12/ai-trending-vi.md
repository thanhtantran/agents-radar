# Xu hướng AI Mã nguồn mở 2026-12-12

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-12 02:00 UTC

---

# Báo cáo xu hướng AI mã nguồn mở - 2026-12-12

## 1. Tóm tắt hôm nay

**Làn sóng AI Agent đang thống trị**. Hôm nay có 15 repos trending và 40 repos search - 70% liên quan agent infrastructure. Chủ đề nổi:

- Context management cho agent (tool output compression, memory)
- Agent skills ecosystem đang bùng nổ (Salesforce, Cloudflare, cá nhân đều ship skills)
- Edge AI tăng tốc: Rockchip NPU (RKLLM/RKNPU) với hàng loạt implementation mới
- Chinese market dẫn đầu innovation: nhiều framework agent native từ Trung Quốc

Điểm đặc biệt: nhiều tool tập trung vào **giảm token trong context** - signal rõ về cost pressure khi scale agent.

---

## 2. Top repos theo chiều

### 🤖 AI Agents

**Trending:**
- **hermes-agent** (270K ⭐) - "Agent that grows with you" - framework lớn nhất hiện tại
- **LangBot** (1,556 stars hôm nay) - Multi-platform agent: Discord/Slack/WeChat/Telegram, tích hợp ChatGPT/DeepSeek/Claude/Gemini
- **CowAgent** (48K ⭐) - Open-source personal assistant, multi-agent/multi-model, one-line install
- **nanobot** (50K ⭐) - Lightweight personal agent từ HKUDS
- **career-ops** (88K ⭐) - AI job search agent: scan jobs, score match với CV, generate resume/cover letter
- **AutoGPT** (188K ⭐) - Team of AI experts cho research/content/sales/ops

**Search (7 ngày):**
- **taOS** (621 ⭐, +new) - Self-hosted agent OS: memory/chat/agents/files offline-first. Auto-clustering trên Pi/Mac mini/PC
- **nouride** (130 ⭐, +new) - Lightweight multi-agent engine cho homelab (Pi/Orange Pi/NUC/LXC)
- **DuckBuddy** (107 ⭐, +new) - Embodied AI robot duck trên Orange Pi Zero 3W

### 🔧 AI Infrastructure

**Trending:**
- **context-mode** (468 stars hôm nay) - Plugin giữ tool output ra khỏi context window. SQLite FTS5 search, 99% giảm bytes. Hỗ trợ 8+ agents
- **security-audit-skill** (462 stars hôm nay) - Cloudflare ship skill cho multi-phase security audit
- **khazix-skills** (178 stars hôm nay) - Chinese AI skills collection: agent-cast/storage-analyzer/hv-analysis
- **sf-skills** (213 stars hôm nay) - Salesforce curated agent skills collection
- **ponytail** (643 stars hôm nay) - Makes agent think like lazy senior dev
- **weave-os/router** (33 stars hôm nay) - Model router <50ms, cut costs 40-70%

**Search (7 ngày):**
- **ECC** (321K ⭐) - Agent harness performance optimization: skills/instincts/memory/security
- **claude-mem** (122K ⭐) - Persistent context across sessions cho mọi agent
- **headroom** (81K ⭐) - Compress tool outputs/logs trước khi vào LLM: 20% giảm cho code, 60-95% cho JSON

### 🧠 Models & Training

**Trending:**
- **minimax-code** (413 stars hôm nay) - MiniMax Code model: intelligence under cost/attention constraints
- **PraisonAI** (24 stars hôm nay) - Private AI agents, fully offline Python framework

**Search (7 ngày):**
- **ollama** (189K ⭐) - Run Inkling/Kimi/GLM/MiniMax/DeepSeek/Qwen/Gemma local
- **transformers** (169K ⭐) - HuggingFace model framework
- **ppt-master** (83K ⭐) - AI → native PowerPoint với shapes/transitions/animations

### 📦 AI Applications

**Trending:**
- **worldmonitor** (675 stars hôm nay) - Real-time global intelligence dashboard + MCP server
- **hindsight** (1,279 stars hôm nay) - Agent memory that learns
- **ai-money-maker-handbook** (1,312 stars hôm nay) - AI side hustle guide

**Search (7 ngày):**
- **DeepTutor** (66K ⭐) - Lifelong personalized tutoring
- **daily_stock_analysis** (77K ⭐) - LLM-driven multi-market stock analysis với automated notifications
- **siyuan** (47K ⭐) - Self-hosted knowledge workspace cho humans + AI agents

### 🔍 RAG & Knowledge

**Search (7 ngày):**
- **awesome-llm-apps** (147K ⭐) - 100+ AI agents/skills/RAG apps
- **ragflow** (95K ⭐) - Agent-native database: RAG engine → context infrastructure
- **hello-agents** (89K ⭐) - Chinese tutorial: build agents from scratch
- **mem0** (70K ⭐) - Memory layer for agents, persistent context
- **anything-llm** (69K ⭐) - Local-first agent experience
- **llama_index** (53K ⭐) - Document processing platform for AI
- **graphify** (159K ⭐) - Turn codebase → queryable knowledge graph, skill cho Claude/Cursor/Codex
- **firecrawl** (219K ⭐) - Knowledge infrastructure cho agents, connects agents to web + Alexandria library

### 🔌 Embedded AI

**RKLLM/RKNPU ecosystem bùng nổ:**

**Search (7 ngày):**
- **rkllm-docker** (25 ⭐) - Run RKLLM trong 1 docker command
- **charsiu** (13 ⭐) - Open LLM runtime cho RK3576/RK3588 trên mainline Linux kernel
- **g98-npu-gpu-firmware** (2 ⭐) - RK3588 Armbian với NPU + GPU + RKLLM 1.3.1
- **rk3588-qwen-rkllm** (1 ⭐) - Qwen3.5-4B và Qwen3.8-4B trên RK3588 NPU
- **llama.cpp-rknn-date27** (1 ⭐) - Operator-level CPU/NPU placement cho LLM inference
- **rkllm-shell** (0 ⭐, NEW) - Ollama-like cho Rockchip boards
- **nayeli-companion** (0 ⭐, NEW) - Edge companion LLM trên Orange Pi RK3588
- **rcdl** (78 ⭐) - RKNPU AI framework cho RK3588/RK3576: vision/speech/RGA/MPP/zero-copy
- **rknpu-module** (22 ⭐) - Out-of-tree RKNPU kernel module cho mainline Linux 6.18-7.0
- **rknpu-ops** (9 ⭐) - Operator library: GEMM/convolution/LSTM cho RK3562/RK3588
- **rktop** (0 ⭐, NEW) - TUI monitor cho RK3588 NPU/GPU/CPU/RAM

**Orange Pi:**
- **DietPi** (6,503 ⭐) - Lightweight OS cho SBC
- **taOS** (621 ⭐) - Agent OS cho Pi/mini PC
- **taosmd** (88 ⭐) - Local-first AI memory, runs offline trên 8GB+ machine
- **DuckBuddy** (107 ⭐) - Embodied AI robot duck trên Orange Pi Zero 3W

**Other embedded:**
- **xtool** (530 stars hôm nay) - Cross-platform Xcode replacement, build iOS apps trên Linux/Windows

---

## 3. Phân tích tín hiệu xu hướng

### 🔥 Context management crisis
Agent adoption tạo ra **cost pressure** từ context window:
- **context-mode**: 99% giảm bytes bằng SQLite FTS5
- **headroom**: 20-95% token compression
- **claude-mem**: Persistent context across sessions
- **ECC**: Agent harness performance optimization

→ **Signal:** Context là bottleneck mới. Tools giảm token usage đang hot.

### 🎯 Agent skills marketplace emerging
Nhiều tổ chức/cá nhân đang ship agent skills:
- Salesforce: **sf-skills** (enterprise-grade)
- Cloudflare: **security-audit-skill** (specialized security)
- Individual: **khazix-skills** (Chinese community)
- **career-ops**: domain-specific (job search)

→ **Signal:** Agent skills đang standardize. Hướng tới ecosystem như VSCode extensions.

### 🏠 Edge AI acceleration: Rockchip ecosystem
Hàng loạt implementation mới cho RKLLM/RKNPU trong 1 tuần:
- Docker packaging: **rkllm-docker**
- Mainline kernel support: **charsiu**, **rknpu-module**
- Model deployment: **rk3588-qwen-rkllm**
- Developer tools: **rkllm-shell** (Ollama-like), **rktop** (monitor)
- Full frameworks: **rcdl** (C++/Python vision+speech)

→ **Signal:** RK3588/RK3576 đang thành edge AI platform chính. Community tooling mature nhanh.

### 🇨🇳 Chinese market innovation lead
Nhiều innovative projects từ Trung Quốc:
- **LangBot**: Multi-platform integration (WeChat/企微/飞书/钉钉)
- **CowAgent**: Self-evolving agent với memory/knowledge
- **siyuan**: Human-AI collaboration workspace
- **dsh-Go**: DeepSeek Harness trên mobile
- **hello-agents**: Comprehensive tutorial in Chinese
- **daily_stock_analysis**: LLM-driven stock analysis

→ **Signal:** Chinese developers đang ship agent-native products fast. Market demand cao cho Chinese language support.

### 🏗️ Infrastructure consolidation
Các platform lớn đang merge nhiều capabilities:
- **firecrawl**: Web scraping → Alexandria library → knowledge infrastructure
- **ragflow**: RAG engine → agent-native database
- **dify**: RAG + workflow + agent collaboration workspace
- **AutoGPT**: Individual agents → team of AI experts

→ **Signal:** Moving from point tools → integrated platforms. "Agent infrastructure" đang standardize.

### 🤖 Embodied AI enters consumer space
- **DuckBuddy**: Open-source robot duck trên Orange Pi Zero 3W (107 stars, 1 tuần)
- Feetech servos + Pi Zero 3W = affordable embodied AI

→ **Signal:** Embodied AI không còn chỉ research. Consumer-grade hardware + open source enabling.

---

## 4. Tâm điểm cộng đồng

### 🌟 Top attention getters (hôm nay)

1. **LangBot** (+1,556 stars) - Giải quyết pain point: integrate AI vào existing chat platforms (WeChat/Discord/Slack/Telegram)

2. **ai-money-maker-handbook** (+1,312 stars) - Practical appeal: AI side hustle guide. Vietnamese audience quan tâm monetization

3. **hindsight** (+1,279 stars) - Core problem: agent memory that learns. Critical cho long-running agents

4. **gpui** (+1,080 stars) - Zed editor's GPU-accelerated UI framework mở code. Rust + immediate/retained mode

5. **worldmonitor** (+675 stars) - Real-time global intelligence dashboard + MCP server. Geopolitics/conflicts/markets

6. **ponytail** (+643 stars) - Viral concept: "think like lazy senior dev" - best code is code never written

7. **xtool** (+530 stars) - Game-changer: build iOS apps trên Linux/Windows với SwiftPM

### 🔍 Deep research projects (search 7 ngày)

Các projects không viral nhưng technical depth cao:

1. **charsiu** (13 ⭐) - Open LLM runtime cho RK3576/RK3588 trên **mainline Linux kernel**. Khó, quan trọng cho edge AI stability.

2. **rcdl** (78 ⭐) - Full RKNPU framework: vision/speech/RGA/MPP/zero-copy. Production-ready cho embedded.

3. **llama.cpp-rknn-date27** (1 ⭐) - Operator-level CPU/NPU placement. Research-grade optimization.

4. **taosmd** (88 ⭐) - Local-first AI memory, 8GB+ RAM. Offline-first architecture cho privacy.

5. **graphify** (159K ⭐) - Turn codebase → knowledge graph. Deterministic AST parsing, no vector store. Khác biệt: explain mọi edge.

### 💡 Interesting patterns

- **Low stars, high impact:** RKNPU ecosystem repos có 0-25 stars nhưng solving hard problems (kernel driver, operator implementation)
- **Skills > frameworks:** Community prefer modular skills over monolithic frameworks
- **Chinese + English:** Bilingual repos getting traction (LangBot, CowAgent, siyuan)
- **Local-first resurgence:** Privacy concerns pushing offline-capable agents (PraisonAI, taOS, anything-llm)

---

## Kết luận

**2026-12-12 snapshot:** Agent infrastructure mature nhanh. Context management + edge AI là 2 hot tracks. Chinese market shipping fast. Skills ecosystem emerging. Local-first comeback.

Next watch: agent skills standardization, RKNPU production deployment, context compression algorithms.

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*