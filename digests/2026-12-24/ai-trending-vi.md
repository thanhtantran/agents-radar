# Xu hướng AI Mã nguồn mở 2026-12-24

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-24 02:00 UTC

---

# Báo cáo xu hướng AI mã nguồn mở - 2026-12-24

## 1. Tóm tắt hôm nay

**Tín hiệu chính**: Agent infrastructure lên đỉnh. Edge AI (NPU/Orange Pi) phát triển mạnh. RAG + knowledge graph thay thế vector-only solutions.

**Con số nổi bật**:
- NVIDIA NOCA (computer-use agent): +2,957 ⭐
- ui-ux-pro-max-skill: +1,249 ⭐  
- RuView (WiFi → spatial intelligence): +649 ⭐
- n8n (workflow automation): +139 ⭐

**Chuyển biến**: Agent không còn đơn thuần chat. Giờ là computer control, workflow automation, và embedded systems.

---

## 2. Top repos theo chiều

### 🤖 AI Agents

**Trending hôm nay**:
- **mlflow/mlflow** (+14) - AI engineering platform cho agents, LLMs, ML models
- **n8n-io/n8n** (+139) - Fair-code workflow automation với native AI capabilities
- **vllm-project/vllm** (+55) - High-throughput inference engine cho LLMs

**7 ngày gần đây**:
- **NousResearch/hermes-agent** (275K ⭐) - Agent grows with you
- **career-ops-hq/career-ops** (90K ⭐) - AI job search agent: CV scoring, resume tailoring, interview prep
- **zhayujie/CowAgent** (48K ⭐) - Open-source personal assistant, plans tasks, runs tools, self-evolves
- **HKUDS/nanobot** (51K ⭐) - Lightweight open-source personal agent
- **siyuan-note/siyuan** (48K ⭐) - Privacy-first knowledge workspace cho humans + AI agents

**Insight**: Multi-agent systems vượt single-agent. Career-ops, trading agents (Vibe-Trading 43K ⭐) cho thấy vertical applications đang bùng nổ.

---

### 🔧 AI Infrastructure

**Trending hôm nay**:
- **NVIDIA/NOCA** (+2,957) - Computer-use agent CLI cho desktop/browser/terminal workflows
- **kalil0321/reverse-api-engineer** (+851) - Reverse engineer website → typed API client
- **alibaba/open-code-review** (+414) - Hybrid architecture: deterministic pipelines + LLM Agent

**7 ngày gần đây**:
- **affaan-m/ECC** (328K ⭐) - Agent harness performance optimization system
- **firecrawl/firecrawl** (223K ⭐) - Knowledge infrastructure cho agents, connects web + Alexandria library
- **ollama/ollama** (191K ⭐) - Run Inkling, Kimi, GLM, MiniMax, DeepSeek, Qwen, Gemma local
- **Panniantong/Agent-Reach** (123K ⭐) - Agent eyes: read Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu. Zero API fees
- **thedotmack/claude-mem** (124K ⭐) - Persistent context across sessions cho mọi agent

**Insight**: Infrastructure split 2 tracks: memory/context management (claude-mem) và web access/data ingestion (firecrawl, Agent-Reach).

---

### 🧠 Models & Training

**Trending hôm nay**:
- **pydantic/pydantic** (+34) - Data validation using Python type hints
- **dmlc/xgboost** (+5) - Gradient Boosting library

**7 ngày gần đây**:
- **huggingface/transformers** (170K ⭐) - Model-definition framework cho SOTA ML models
- **langchain-ai/langchain** (151K ⭐) - Agent engineering platform

**Insight**: Infrastructure tools (pydantic, xgboost) trending nhiều hơn model weights. Community focus on deployment, không phải training.

---

### 📦 AI Applications

**Trending hôm nay**:
- **nextlevelbuilder/ui-ux-pro-max-skill** (+1,249) - AI skill cho professional UI/UX multi-platform
- **earendil-works/pi** (+526) - AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI
- **three.js** (+150) - JavaScript 3D library

**7 ngày gần đây**:
- **hugohe3/ppt-master** (87K ⭐) - AI → native PowerPoint: shapes, transitions, animations, charts, audio narration
- **ZhuLinsen/daily_stock_analysis** (79K ⭐) - LLM-powered multi-market stock analysis với zero-cost scheduled runs
- **ccch1mneyyy/dsh-Go** (72K ⭐) - DeepSeek Harness trong mobile, remote control PC
- **HKUDS/DeepTutor** (69K ⭐) - Lifelong personalized tutoring
- **CherryHQ/cherry-studio** (55K ⭐) - AI workspace cho models, agents, productivity

**Insight**: Vertical apps chiếm spotlight. Career, trading, tutoring, presentation generation → AI agents đi vào specific workflows.

---

### 🔍 RAG & Knowledge

**7 ngày gần đây**:
- **Graphify-Labs/graphify** (164K ⭐) - Codebase → queryable knowledge graph. Deterministic AST parsing, no vector store
- **infiniflow/ragflow** (96K ⭐) - Agent-native database, RAG engine → context infrastructure
- **unclecode/crawl4ai** (89K ⭐) - Web scraping/extraction API cho AI agents. Self-host hoặc cloud
- **headroomlabs-ai/headroom** (83K ⭐) - Compress tool outputs, logs, RAG chunks before LLM. 60-95% fewer tokens
- **Mintplex-Labs/anything-llm** (70K ⭐) - Local-first agent experience
- **run-llama/llama_index** (53K ⭐) - Document processing platform cho AI
- **LibreChat-AI/LibreChat** (49K ⭐) - Self-hosted AI platform với Agents, MCP, Skills, multimodal chat

**Insight**: Knowledge graphs > vector stores. Graphify deterministic AST parsing cho codebase. RAG evolving → context infrastructure (ragflow).

---

### 🔌 Embedded AI

**7 ngày gần đây - RKLLM/RKNPU (Rockchip NPU)**:
- **ruisv/rcdl** (100 ⭐) - RKNPU AI framework cho RK3588/RK3576: vision, speech, LLMs on NPU (Qwen3.5), NPU compiler + runtime
- **happyme531/open_rknpu2_lm_infer** (175 ⭐) - Fully open-source LLM inference engine cho RK3588 NPU
- **happyme531/rknpu2_matmul_open** (47 ⭐) - Matrix multiply + LLM serving kernels cho RK3588 (FlashInfer for RKNPU2)
- **gregordinary/ggml-rocket** (30 ⭐) - Drop-in ggml backend cho Rockchip NPUs: offloads llama.cpp/whisper.cpp prefill
- **gahingwoo/charsiu** (21 ⭐) - Open LLM runtime cho RK3566/3568/3576/3588 on mainline Linux
- **gahingwoo/woa-rockchip-npu** (5 ⭐) - Windows NPU driver cho Rockchip: Llama 3.2 1B at 14-16 tok/s

**Orange Pi/Edge AI**:
- **jaylfc/taOS** (635 ⭐) - Self-hosted AI agent OS. Memory, chat, agents offline. Auto-clustering Orange Pi, Mac mini, gaming PC
- **nouverse/nouride** (138 ⭐) - Lightweight multi-agent AI engine trong single daemon. Homelab-friendly cho Android, Raspberry Pi, Orange Pi
- **Animan-AI/DuckBuddy** (114 ⭐) - Open-source embodied AI robot duck: walks, hears, sees. Feetech servos + Orange Pi Zero 3W

**Insight**: Edge AI đột phá. Rockchip NPU drivers đi mainline Linux + Windows. LLMs chạy 14-16 tok/s trên RK3588. Orange Pi từ homelab server → embodied AI robot.

---

## 3. Phân tích tín hiệu xu hướng

### 🔥 Computer-use agents lên ngôi
- NVIDIA NOCA (+2,957): computer control CLI
- reverse-api-engineer (+851): website → API client
- RuView (+649): WiFi → spatial intelligence

**Ý nghĩa**: Agents không còn trapped in chat interface. Giờ control desktop, extract APIs, monitor physical space.

### 🧩 Knowledge graphs thay vector stores
- Graphify (164K ⭐): deterministic AST parsing, no vector store
- RAGFlow (96K ⭐): "agent-native database"

**Ý nghĩa**: Deterministic > probabilistic cho codebase. Vector search không đủ cho production agents.

### 🪶 Context compression war
- headroom (83K ⭐): 60-95% token reduction
- claude-mem (124K ⭐): persistent context across sessions

**Ý nghĩa**: Token costs vẫn painful. Context management = competitive advantage.

### 🤖 Vertical agent applications
- Career search (90K ⭐), Stock trading (79K, 43K ⭐), Tutoring (69K ⭐), PPT generation (87K ⭐)

**Ý nghĩa**: General-purpose agents plateaued. Growth ở domain-specific tools.

### 🔌 Edge AI đột phá
- Rockchip NPU: mainline Linux drivers, Windows drivers, 14-16 tok/s LLM inference
- Orange Pi: từ dev board → AI OS platform (taOS) + embodied robotics (DuckBuddy)

**Ý nghĩa**: NPU no longer niche. Consumer hardware chạy production LLMs. Edge AI không còn toy projects.

---

## 4. Tâm điểm cộng đồng

### 🏆 Viral repos (>500 ⭐ trong ngày)

1. **NVIDIA/NOCA** (+2,957) - Computer-use agent từ NVIDIA. Desktop automation industrial-grade.

2. **nextlevelbuilder/ui-ux-pro-max-skill** (+1,249) - Design intelligence AI skill. Multi-platform UI/UX generation.

3. **alibaba/open-code-review** (+414) - Alibaba code review tool: deterministic pipelines + LLM Agent. Battle-tested at scale.

4. **RuView** (+649) - WiFi signals → spatial intelligence + vital signs. Zero cameras.

5. **earendil-works/pi** (+526) - AI agent toolkit với unified LLM API, agent loop, coding CLI.

### 📊 Established momentum

- **ECC** (328K ⭐) - Agent harness performance system dominates infrastructure
- **firecrawl** (223K ⭐) - Knowledge infrastructure standard
- **career-ops** (90K ⭐) - Job search automation proven use case

### 🌱 Fast-growing niches

**Embedded AI**: RK3588 ecosystem phát triển (open_rknpu2_lm_infer, ggml-rocket, charsiu). Mainline Linux + Windows drivers đang arrive.

**Agent memory**: claude-mem (124K ⭐) persistent context solving long-running agent problem.

**Knowledge infrastructure**: Graphify deterministic approach gaining traction vs vector-only solutions.

---

## Kết luận

Hôm nay đánh dấu shift lớn: **agents escape the terminal**. Computer control (NOCA), API reverse engineering, WiFi spatial sensing → agents interact với real world.

Edge AI không còn "coming soon". RK3588 chạy Llama local. Orange Pi chạy multi-agent systems. DuckBuddy embodied robot.

Infrastructure wars: knowledge graphs vs vectors, context compression vs brute-force tokens, deterministic vs probabilistic retrieval.

Vertical applications winning: career, trading, tutoring, design. General chat agents losing mindshare.

Community energy: embedded systems (NPU drivers mainline), agent memory (persistent context), production infra (Alibaba code review at scale).

**Next watch**: NVIDIA agent ecosystem, Rockchip NPU adoption rate, knowledge graph tooling maturity.

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*