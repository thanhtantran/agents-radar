# Xu hướng AI Mã nguồn mở 2026-12-20

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-20 02:00 UTC

---

# Báo cáo Xu hướng AI Mã nguồn mở - 20/12/2026

## 🔥 Tóm tắt hôm nay

Cộng đồng đang xây cơ sở hạ tầng cho AI agents. Trending chuyển từ model sang tooling: skills libraries, memory systems, knowledge graphs. Edge AI bùng nổ: RK3588 NPU có LLM runtime mở, Orange Pi chạy multi-modal models. Developer productivity tools (cinetic, caveman, ponytail) đạt ngàn stars mỗi ngày.

---

## 📊 Top Repos Theo Chiều

### 🤖 AI Agents

**Trending:**
- **NousResearch/hermes-agent** (274k ⭐) - Agent mà tự học từ user. Hệ thống memory tiến hóa
- **career-ops-hq/career-ops** (89k ⭐) - AI tìm việc: score CV với job, viết cover letter, track applications. Local-first
- **zhayujie/CowAgent** (48k ⭐) - Personal assistant mở: task planning, tools, self-evolving memory
- **HKUDS/nanobot** (50k ⭐) - Lightweight personal agent. Multi-agent, multi-model
- **can1357/oh-my-pi** (41k ⭐) - Coding agent với IDE wired in

**Agent Skills Ecosystem:**
- **sickn33/agentic-awesome-skills** (+91 today) - 3,823 skills reusable cho Claude/Codex/Cursor
- **mattpocock/skills** (+1170 today) - Skills từ .agents directory của Matt Pocock
- **google-gemini/gemini-skills** (+464 today) - Official Gemini skills

**Tín hiệu:** Agent không còn là chatbot. Giờ là autonomous systems với skills marketplace riêng. Skills-as-code đang thành standard.

---

### 🔧 AI Infrastructure

**MCP & Knowledge Systems:**
- **HiveForensics-AI/knolo-core** (+21 today) - Knowledge Images: pack knowledge, pin by digest, mount via MCP. Deterministic, no vector DB
- **thedotmack/claude-mem** (123k ⭐) - Persistent context mọi agent. Compress sessions, inject relevant context back
- **Graphify-Labs/graphify** (162k ⭐) - Codebase → knowledge graph. Deterministic AST, mọi edge có lý do

**Compression & Optimization:**
- **JuliusBrussee/caveman** (127k ⭐) - "few token do trick". Compress tool output, local proxy
- **headroomlabs-ai/headroom** (82k ⭐) - Compress trước khi vào LLM. 20-60% less tokens

**Workflow & Deployment:**
- **affaan-m/ECC** (325k ⭐) - Agent harness optimization: skills, instincts, memory, security
- **DietrichGebert/ponytail** (216k ⭐) - Makes agent think như lazy senior dev

**Tín hiệu:** Infrastructure shift từ "run model" sang "orchestrate agents". MCP server phổ biến. Compression layer giảm cost 20-60%.

---

### 🧠 Models & Training

**Production Models:**
- **google/GNM** (+351 today) - Parametric human models ecosystem
- **NVIDIA/physicsnemo** (+304 today) - Framework cho Physics-AI models
- **huggingface/transformers** (170k ⭐) - Standard training framework

**Inference Engines:**
- **antirez/ds4** (+77 today) - DeepSeek 4 Flash/PRO local inference cho Metal/CUDA/ROCm
- **ollama/ollama** (190k ⭐) - Hỗ trợ Inkling, Kimi, GLM, MiniMax, DeepSeek, Qwen

**Tín hiệu:** Community cần on-device inference. DeepSeek quan trọng như Llama. Physics + AI đang merge.

---

### 📦 AI Applications

**Specialized Tools:**
- **Leonxlnx/cinetic** (+1319 today) - Launch films từ code. Coding agent làm motion design
- **hugohe3/ppt-master** (85k ⭐) - Doc/topic → native PowerPoint với animations, charts, narration
- **ZhuLinsen/daily_stock_analysis** (77k ⭐) - LLM-driven multi-market stock analysis
- **HKUDS/Vibe-Trading** (+78 today) - Personal trading agent

**Productivity:**
- **ccch1mneyyy/dsh-Go** (65k ⭐) - DeepSeek Harness trên mobile. Remote control desktop
- **harry0703/MoneyPrinterTurbo** (149k ⭐) - AI workflow tạo short videos từ keyword

**Knowledge Management:**
- **siyuan-note/siyuan** (47k ⭐) - Knowledge workspace cho humans + AI agents
- **immich-app/immich** (+165 today) - Self-hosted photo/video management

**Tín hiệu:** AI agents ra khỏi terminal. Chạy trong vertical apps: trading, video, presentations. Mobile agents điều khiển desktop.

---

### 🔍 RAG & Knowledge

**RAG Platforms:**
- **infiniflow/ragflow** (95k ⭐) - RAG engine thành context infrastructure
- **open-webui/open-webui** (161k ⭐) - User-friendly AI interface với RAG
- **langgenius/dify** (163k ⭐) - Build workflows từ prototype → production
- **mem0ai/mem0** (70k ⭐) - Drop-in memory infrastructure cho agents

**Educational:**
- **datawhalechina/hello-agents** (90k ⭐) - 《从零开始构建智能体》tutorial
- **bojieli/ai-agent-book** (61k ⭐) - 《深入理解 AI Agent》với code samples

**Data Infrastructure:**
- **unclecode/crawl4ai** (89k ⭐) - Web scraping API cho agents. 1,000 credits/month free
- **firecrawl/firecrawl** (222k ⭐) - Knowledge infrastructure connect agents tới web

**Tín hiệu:** RAG không còn experimental. Giờ là commodity infrastructure. Education content bùng nổ. Crawling-as-a-service phục vụ agents.

---

### 🔌 Embedded AI

**RK3588 NPU Ecosystem:**
- **happyme531/open_rknpu2_lm_infer** (165 ⭐) - Open-source LLM engine cho RK3588 NPU
- **happyme531/rknpu2_matmul_open** (42 ⭐) - Matrix mul & LLM kernels (như FlashInfer)
- **ruisv/rcdl** (82 ⭐) - AI framework: vision, speech trên NPU, RGA preprocessing
- **gahingwoo/charsiu** (18 ⭐) - Open LLM runtime cho RK3566/68, 76, 88 trên mainline Linux
- **anand34577/ggml-rknpu2** (5 ⭐) - llama.cpp backend cho RKNPU. One-line installer

**Edge Platforms:**
- **jaylfc/taOS** (627 ⭐) - Self-hosted AI agent OS. Offline memory, chat, agents. Auto-clustering trên Pi/Mac/PC
- **jaylfc/taosmd** (88 ⭐) - Local-first AI memory. 8GB+ RAM. Zero-loss archive + knowledge graph
- **nouverse/nouride** (135 ⭐) - Lightweight multi-agent engine cho Pi, Orange Pi, NUC, LXC

**Applications:**
- **Animan-AI/DuckBuddy** (111 ⭐) - Embodied AI robot duck. Vision, speech, locomotion trên Orange Pi Zero 3W
- **kyshipit/eai-rk3588** (20 ⭐) - Multi-threaded inference platform: RKNN adapters, RKLLM chat

**Production Tools:**
- **DoubangoTelecom/ultimateALPR-SDK** (756 ⭐) - Fastest ANPR cho NPU: ONNX, TensorRT, Hailo, RKNN2
- **fastrepl/anarlog** (+595 today) - Local-first AI notepad. Bot-free, SQLite, Rust/GPUI

**Device Management:**
- **freed-dev-llc/terraform-provider-turingpi** (7 ⭐) - Terraform provider cho Turing Pi cluster
- **MichaIng/DietPi** (6.5k ⭐) - Lightweight OS cho SBC

**Tín hiệu:** RK3588 trở thành NVIDIA của edge. Open-source NPU stack mới xuất hiện 7 ngày qua. Orange Pi chạy được multi-modal models. Local-first AI không còn concept.

---

## 📈 Phân Tích Tín Hiệu Xu Hướng

### 1. **Skills Marketplaces**
3 repos về agent skills xuất hiện trong 1 ngày (3,823 skills, Matt Pocock's skills, Gemini skills). Pattern: agents cần reusable capabilities. Skills-as-code trở thành distribution mechanism.

### 2. **MCP Protocol Adoption**
Knolo-core, claude-mem, nhiều tools khác dùng MCP. Knowledge Images concept: pack → pin → mount. Deterministic, no vector DB. MCP đang thành IPC cho agents.

### 3. **Compression Layer**
Caveman (127k ⭐) và Headroom (82k ⭐) giảm tokens 20-60%. Pattern: compress → LLM → decompress. Cost optimization không còn optional.

### 4. **Local-First Revival**
taOS (offline AI OS), taosmd (local memory), anarlog (bot-free notepad). Privacy + cost → local deployment lại hot.

### 5. **RK3588 NPU Explosion**
6 new repos trong 7 ngày: open LLM runtime, matmul kernels, mainline Linux support. RK3588 từ hobby chip → production platform. llama.cpp backend có one-line installer.

### 6. **Agent → Application**
Cinetic (motion design), ppt-master (PowerPoint), Vibe-Trading (trading). Agents escape terminal, embed trong vertical apps.

### 7. **Knowledge Graph Over Vector DB**
Graphify (162k ⭐): AST parsing, deterministic edges. Knolo-core: no vector DB. Signal: determinism > embeddings cho code và structured knowledge.

---

## 💬 Tâm Điểm Cộng Đồng

### **Phát triển nhanh nhất:**
1. **cinetic** (+1319 stars/day) - Motion design từ code. Viral vì demo đẹp
2. **mattpocock/skills** (+1170 stars/day) - Matt Pocock share .agents dir. Instant trust
3. **anarlog** (+595 stars/day) - Rust/GPUI alternative tới Granola. Privacy-focused
4. **google-gemini/gemini-skills** (+464 stars/day) - Official blessing cho skills ecosystem

### **Battle lines:**
- **Local vs Cloud:** taOS, taosmd đánh vào privacy + cost. Cloud vendors phải đáp trả
- **Deterministic vs Stochastic:** Graphify và Knolo-core muốn kill vector DBs
- **Monolithic vs Modular:** Skills libraries vs all-in-one agents

### **Ecosystem Play:**
Google với GNM + Gemini skills. NVIDIA với PhysicsNeMo. DeepSeek infiltrating (ds4, dsh-Go, ollama support). Rockchip vô địch edge với RK3588.

### **Underdog nổi lên:**
- Rockchip: từ unknown → edge AI standard
- Matt Pocock: từ TS educator → agent skills influencer
- Orange Pi: từ Pi clone → AI platform (DuckBuddy, taOS)

---

## 🎯 Kết Luận

Hôm nay = infrastructure day. Agents cần:
1. Skills (3 repos xuất hiện cùng ngày)
2. Memory (claude-mem, taosmd)
3. Knowledge (Graphify, Knolo)
4. Compression (caveman, headroom)
5. Edge runtime (6 RK3588 repos trong 7 ngày)

Code agents đang standardize. Skills marketplace hình thành. MCP = IPC protocol. Local-first comeback vì privacy + cost. RK3588 = edge CUDA.

Next week watch: MCP adoption rate, skills ecosystem growth, RK3588 production deployments.

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*