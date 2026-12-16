# Xu hướng AI Mã nguồn mở 2026-12-16

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-16 02:00 UTC

---

# Báo cáo xu hướng AI mã nguồn mở - 16/12/2026

## 1. Tóm tắt hôm nay

**Agent infrastructure lên ngôi**. Hệ sinh thái agent (agent harness, skills, memory) chiếm 60% trending. Edge AI hardware (Rockchip NPU) có động thái mạnh. Vertical app (video edit, job search, stock analysis) dùng agent pattern làm product core.

---

## 2. Top repos theo chiều

### 🤖 **AI Agents**

**Trending:**
- **NousResearch/hermes-agent** (+672) — Agent tự phát triển theo user
- **BitterSecurity/Decepticon** (+1,685) — Autonomous red team agent
- **obra/superpowers** (+588) — Agentic skills framework
- **mattpocock/skills** (+953) — Skills collection từ `.agents` directory

**Search (7 ngày):**
- **career-ops-hq/career-ops** (88K ⭐) — Job search agent: scan board → score CV → tailor resume → prep interview
- **zhayujie/CowAgent** (48K ⭐) — Personal assistant, multi-agent/model/channel, one-line install
- **HKUDS/nanobot** (50K ⭐) — Lightweight personal agent

**Insight:** Agent không còn là demo. Framework + skills + memory tạo thành layer riêng. Product vertical (job search, red team) dùng agent làm core logic.

---

### 🔧 **AI Infrastructure**

**Trending:**
- **mksglu/context-mode** (+968) — Plugin giữ tool output khỏi context window, sandbox + SQLite FTS5
- **openai/plugins** (+106) — OpenAI Plugins

**Search:**
- **affaan-m/ECC** (323K ⭐) — Agent harness optimization: skills, memory, security
- **thedotmack/claude-mem** (123K ⭐) — Persistent context cross-session, compress + inject
- **JuliusBrussee/caveman** (126K ⭐) — Shorter answers, smaller tool output, proxy cho coding agent
- **headroomlabs-ai/headroom** (82K ⭐) — Compress outputs/logs/RAG trước LLM, giảm 20-95% token

**Insight:** Context management thành bottleneck thực tế. Các tool nén, sandbox, persistent memory ra đời đáp ứng nhu cầu production. Agent harness performance optimization = tương lai infrastructure.

---

### 🧠 **Models & Training**

**Trending:**
- **shiyu-coder/Kronos** (+76) — Foundation model cho ngôn ngữ tài chính

**Search:**
- **ollama/ollama** (190K ⭐) — Chạy Inkling, Kimi, GLM, MiniMax, DeepSeek, Qwen, Gemma local
- **huggingface/transformers** (169K ⭐) — Framework inference + training SOTA

---

### 📦 **AI Applications**

**Trending:**
- **heygen-com/hyperframes** (+3,193) — Open-source AI video editor: edit footage hoặc tạo video từ HTML → MP4
- **twobirdsfly/Hentai-Park** (+2,654) — Adult content aggregator, cross-platform
- **danieldaeschle/rusty-teams** (+621) — Native MS Teams chat client bằng Rust

**Search:**
- **hugohe3/ppt-master** (84K ⭐) — AI tạo PowerPoint native từ doc/topic: shape, transition, animation, chart, audio
- **ZhuLinsen/daily_stock_analysis** (77K ⭐) — LLM multi-market stock analysis: data + news + dashboard + notification
- **ccch1mneyyy/dsh-Go** (56K ⭐) — DeepSeek Harness trên mobile, chạy local hoặc remote control PC
- **jaylfc/taOS** (625 ⭐) — Self-hosted agent OS: memory + chat + files offline, web desktop + app store, auto-cluster Orange Pi/Mac mini/PC
- **harry0703/MoneyPrinterTurbo** (149K ⭐) — AI tạo video ngắn HD từ keyword/topic

**Insight:** Vertical app dùng AI làm core (video, presentation, job, stock). Offline-first + self-hosted trend (taOS, dsh-Go). Content creation automation phổ biến.

---

### 🔍 **RAG & Knowledge**

**Search:**
- **Graphify-Labs/graphify** (161K ⭐) — Codebase → knowledge graph, deterministic AST parsing, skill cho Claude/Cursor/Codex
- **infiniflow/ragflow** (95K ⭐) — Agent-native database, RAG engine thành context infrastructure
- **open-webui/open-webui** (161K ⭐) — UI cho Ollama, OpenAI API
- **langchain-ai/langchain** (150K ⭐) — Agent engineering platform
- **Shubhamsaboo/awesome-llm-apps** (148K ⭐) — 100+ agent/skills/RAG apps free open source
- **unclecode/crawl4ai** (89K ⭐) — Web scraping API cho agent, hosted + self-host
- **mem0ai/mem0** (70K ⭐) — Memory layer cho agent, production-ready
- **siyuan-note/siyuan** (47K ⭐) — Privacy-first knowledge workspace, human + AI agent collaboration

**Insight:** RAG chuyển từ POC → infrastructure layer. Knowledge graph, persistent memory, web scraping thành building block standard.

---

### 🔌 **Embedded AI**

**Trending:**
- **horizon-rust/horizon** (+1,216) — Minecraft 1.26.3 viết lại bằng Rust (không rõ liên quan AI)

**Search (rkllm):**
- **gahingwoo/charsiu** (12 ⭐) — Open LLM runtime cho RK3566/3568/3576/3588 NPU trên mainline Linux + Windows Arm
- **MistHanYan/rk3588-qwen-rkllm** (0 ⭐) — Qwen 3.5-4B và 3.8-4B trên RK3588 NPU (w8a8, 16K context)
- **zerouid/rkllm-shell** (0 ⭐) — Giống ollama cho Rockchip board

**Search (orangepi):**
- **jaylfc/taOS** (625 ⭐) — Agent OS chạy offline trên Orange Pi/Raspberry Pi
- **nouverse/nouride** (132 ⭐) — Multi-agent AI engine daemon cho homelab, mini device
- **jaylfc/taosmd** (88 ⭐) — Local-first AI memory, offline trên 8GB+ RAM machine (SBC, mini PC)
- **joakimeriksson/sbc-emu** (25 ⭐) — Emulator SBC (RPi 4, Orange Pi, RISC-V) bằng Rust, boot stock OS unmodified

**Search (rknpu):**
- **ruisv/rcdl** (79 ⭐) — RKNPU AI framework RK3588/3576/356x: vision + speech, RGA preprocessing, MPP codec
- **gahingwoo/linux-rockchip-npu** (18 ⭐) — Rockchip NPU trên mainline Linux: rocket driver patches
- **anand34577/ggml-rknpu2** (5 ⭐) — llama.cpp backend cho Rockchip NPU
- **gahingwoo/woa-rockchip-npu** (4 ⭐) — Windows NPU driver cho RK3576/3588

**Insight:** Edge AI hardware có động thái. Rockchip NPU (RK3588/3576) đang được community mainline-hóa (Linux + Windows). LLM runtime (rkllm-shell, ggml-rknpu2) + agent OS (taOS, nouride) chạy trên Orange Pi/mini PC. Offline-first + homelab trend match với agent needs.

---

## 3. Phân tích tín hiệu xu hướng

### **Agent infrastructure maturity**
Agent không còn single-player. Harness + skills + memory + context management thành layer riêng. Production concerns (token budget, persistent memory, security) được address bởi dedicated tool.

### **Context budget crisis → compression/sandbox tools**
Context window bottleneck sinh ra loại tool mới: headroom (nén output), context-mode (sandbox), caveman (shorter answer). Edge AI (Orange Pi, Rockchip NPU) = hardware response cho context crisis.

### **Offline-first + self-hosted wave**
taOS, dsh-Go, nouride, jaylfc/taosmd: agent chạy local, offline by default, cloud by choice. Privacy + ownership > convenience.

### **Edge AI hardware ecosystem forming**
Rockchip NPU (RK3588/3576) có community driver (mainline Linux + Windows), LLM runtime (rkllm-shell, ggml-rknpu2), và agent OS (taOS, nouride). Orange Pi/mini PC = platform cho local agent.

### **Vertical app dùng agent pattern**
Job search, stock analysis, video creation, presentation: agent pattern thành product architecture standard. Không còn chatbot wrapper.

### **Knowledge infrastructure layer**
RAG → knowledge graph (graphify), agent-native database (ragflow), persistent memory (mem0, claude-mem). Web scraping (crawl4ai, Agent-Reach) thành first-class tool.

---

## 4. Tâm điểm cộng đồng

**Top movers (trending growth):**
1. **heygen-com/hyperframes** (+3,193) — Video editor open-source, HTML → MP4
2. **twobirdsfly/Hentai-Park** (+2,654) — Adult content aggregator (niche strong)
3. **BitterSecurity/Decepticon** (+1,685) — Red team agent
4. **horizon-rust/horizon** (+1,216) — Minecraft Rust rewrite

**Ecosystem stars (search volume):**
1. **affaan-m/ECC** (323K ⭐) — Agent harness optimization system
2. **firecrawl/firecrawl** (220K ⭐) — Knowledge infrastructure cho agent
3. **DietrichGebert/ponytail** (213K ⭐) — Lazy senior dev pattern cho agent
4. **ollama/ollama** (190K ⭐) — Local model runtime

**Community focus:**
- **Agent tooling**: Skills, memory, context compression đang race
- **Edge AI**: Rockchip NPU mainline-hóa thu hút embedded dev
- **Vertical app**: Job/stock/video app dùng agent làm core logic
- **Offline-first**: taOS ecosystem (agent OS + memory) cho homelab

---

**Kết luận:** Agent infrastructure mature. Context management crisis sinh tool layer mới. Edge AI hardware có community ecosystem. Vertical app dùng agent pattern standard. Offline-first + self-hosted trend mạnh.

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*