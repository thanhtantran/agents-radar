# Xu hướng AI Mã nguồn mở 2026-12-26

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-26 02:00 UTC

---

# Báo cáo xu hướng AI mã nguồn mở - 2026-12-26

## 1. Tóm tắt hôm nay

**Agent cá nhân hóa + embedded AI bùng nổ**. Các agent harness (dsh-Go, t3code, ECC) chiếm 3/5 trending top, DeepSeek integration hot. RAG infrastructure chuyển sang memory compression (claude-mem +124k⭐, headroom +82k⭐). Embedded AI: RK3588 NPU stack (rocket driver, llama.cpp backend, Windows port) đang hoàn thiện, Orange Pi agent runtime (taOS) xuất hiện.

Tín hiệu mạnh: **local-first + multi-agent architecture** thay thế cloud dependency. UI/UX AI skills (ui-ux-pro-max-skill +1962), reverse engineering tool (reverse-api-engineer +1504), game generation (agent-sprite-forge +142) → vertical agent skills market mở ra.

## 2. Top repos theo chiều

### 🤖 AI Agents

**Trending:**
- **NousResearch/hermes-agent** (276k⭐) - Agent grows with you, top agent framework
- **Panniantong/Agent-Reach** (123k⭐) - Universal web scraper: Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu. Zero API fees
- **career-ops-hq/career-ops** (90k⭐) - Job search agent: CV scoring, ATS resume, interview prep, tracking. Shared hiring map, runs in Claude Code/Codex
- **mvanhorn/last30days-skill** (87k⭐) - #1 social search: Reddit, X, YouTube, TikTok, HN, Polymarket, 15+ sources
- **ccch1mneyyy/dsh-Go** (+2375 hôm nay, 77k⭐) - **HOT** DeepSeek harness cho mobile: chạy agent trên phone, remote desktop
- **pingdotgg/t3code** (+1281 hôm nay) - Control Claude Code/Codex từ bất kỳ device
- **zhayujie/CowAgent** (48k⭐) - Open-source personal assistant: multi-agent, multi-model, multi-channel. Self-evolves
- **HKUDS/nanobot** (51k⭐) - Lightweight open-source personal agent

**Agent Infrastructure:**
- **affaan-m/ECC** (328k⭐) - Agent harness optimization: skills, memory, security cho Claude Code/Codex/Opencode/Cursor
- **LibreChat-AI/LibreChat** (48k⭐) - Self-hosted multi-AI platform: OpenAI, Claude, Gemini, DeepSeek. MCP, Skills, Artifacts, Web Search

### 🔧 AI Infrastructure

**Core Tools:**
- **ollama/ollama** (191k⭐) - Run Inkling, Kimi, GLM, MiniMax, DeepSeek, Qwen, Gemma local
- **BerriAI/litellm** (+271 hôm nay) - Fastest AI Gateway: Rust core + Python SDK. 100+ LLM APIs OpenAI format, cost tracking, guardrails
- **alibaba/open-code-review** (+469 hôm nay) - **NEW** Secure hybrid code review: deterministic pipelines + LLM Agent, line-level comments, multi-language ruleset (NPE, XSS, SQL injection)
- **pydantic/monty** (+294 hôm nay) - **NEW** Secure Python sandbox in Rust for AI-generated code

**Agent Runtimes:**
- **jaylfc/taOS** (637⭐) - Self-hosted agent OS: offline-first, runs trên Orange Pi/Raspberry Pi/Mac mini/gaming PC
- **nouverse/nouride** (139⭐) - Lightweight multi-agent daemon cho homelab: Android, Raspberry Pi, Orange Pi, NUC, LXC
- **camthink-ai/NeoMind** (71⭐) - Single-binary Rust edge AI: embedded MQTT, time-series DB, local LLM agents (llama.cpp, Jetson, RKNN), 100% offline

**Development Tools:**
- **Thysrael/Horizon** (+950 hôm nay) - AI news radar: daily briefings English & Chinese
- **kalil0321/reverse-api-engineer** (+1504 hôm nay) - Reverse engineer website → typed API client. Works with Claude Code/Codex/Cursor
- **nextlevelbuilder/ui-ux-pro-max-skill** (+1962 hôm nay) - Design intelligence cho multi-platform UI/UX
- **0x0funky/agent-sprite-forge** (+142 hôm nay) - 2D game art generation: characters, moves, maps, browser-playable games

### 🧠 Models & Training

**Production Platforms:**
- **mlflow/mlflow** (+69 hôm nay) - Open-source AI engineering platform: agents, LLMs, ML models. Debug, evaluate, monitor production AI
- **Significant-Gravitas/AutoGPT** (188k⭐) - Team of AI experts: research, content, sales, ops. Managed platform hoặc self-host

### 📦 AI Applications

**Vertical Solutions:**
- **hugohe3/ppt-master** (86k⭐) - Documents/topics → native PowerPoint: shapes, transitions, animations, charts, audio narration, templates
- **ZhuLinsen/daily_stock_analysis** (78k⭐) - LLM multi-market stock analysis: real-time news, decision dashboard, automated push, free scheduled runs
- **HKUDS/DeepTutor** (69k⭐) - Lifelong personalized tutoring

**Integration & Discovery:**
- **google-gemini/demolab** (+870 hôm nay) - Gemini model demo skills, prompts, scripts
- **Shubhamsaboo/awesome-llm-apps** (149k⭐) - 100+ AI Agents, Agent Skills, RAG Apps free open-source
- **thesysdev/openui** (+354 hôm nay) - Open Standard for Generative UI

### 🔍 RAG & Knowledge

**Memory & Context:**
- **thedotmack/claude-mem** (124k⭐) - Persistent context across sessions: captures agent actions, AI compression, injects relevant context. Works with Claude Code/OpenClaw/Codex/Gemini/Hermes
- **headroomlabs-ai/headroom** (82k⭐) - Compress tool outputs/logs/files/RAG chunks trước LLM: 20% fewer tokens coding, 60-95% fewer JSON
- **jaylfc/taosmd** (89⭐) - Local-first AI memory: offline, zero-loss archive, knowledge graph, hybrid retrieval

**RAG Platforms:**
- **firecrawl/firecrawl** (224k⭐) - Knowledge infrastructure cho agents: web connector + Alexandria library
- **infiniflow/ragflow** (95k⭐) - Agent-native database: RAG engine → context infrastructure
- **unclecode/crawl4ai** (89k⭐) - Crawl4AI Cloud: hosted web scraping/extraction/search API. Free 1k credits/month. Apache-2.0 self-host
- **Graphify-Labs/graphify** (164k⭐) - Codebase + docs + SQL + PDFs → queryable knowledge graph. /graphify skill cho Claude Code/Cursor/Codex

**Vector & Storage:**
- **milvus-io/milvus** (46k⭐) - High-performance cloud-native vector database cho scalable ANN search
- **siyuan-note/siyuan** (47k⭐) - Open-source privacy-first knowledge workspace: humans + AI agents collaborate

**Frameworks:**
- **langgenius/dify** (163k⭐) - Build Agentic workflows, RAG pipelines. Rich AI model/tool support, cloud/VPC/self-hosted
- **run-llama/llama_index** (53k⭐) - Document processing platform for AI
- **langchain-ai/langchain** (151k⭐) - Agent engineering platform

### 🔌 Embedded AI

**Hardware & OS:**
- **jaylfc/taOS** (637⭐) - Self-hosted agent OS: offline memory, chat, agents, files. Web desktop + app store, auto-clustering Orange Pi/Raspberry Pi/Mac mini
- **Animan-AI/DuckBuddy** (114⭐) - Open-source embodied AI duck robot: walks, hears, sees. Feetech servos + Orange Pi Zero 3W

**NPU Runtime - RK3588:**
- **happyme531/open_rknpu2_lm_infer** (175⭐) - Fully open-source high-performance LLM inference cho RK3588 NPU
- **happyme531/rknpu2_matmul_open** (48⭐) - Matrix multiplication + LLM serving kernels cho RK3588 (like FlashInfer but RKNPU2)
- **gregordinary/ggml-rocket** (30⭐) - Drop-in ggml backend cho Rockchip NPUs: offloads llama.cpp/whisper.cpp prefill to RK3588 NPU
- **gregordinary/tflite-rocket** (8⭐) - TFLite external delegate cho NPU-accelerated detection RK3588
- **RayTuu/rk-raynpu** (5⭐) - Lightweight C++ CPU+NPU runtime Qwen3.5-0.8B on RK3588

**NPU Driver Stack:**
- **gahingwoo/charsiu** (24⭐) - Open LLM runtime cho RK3566/3568/3576/3588 NPUs mainline Linux (rocket driver). Windows Arm qua woa-rk3576-npu
- **gahingwoo/linux-rockchip-npu** (31⭐) - Rockchip NPU mainline Linux: rocket driver bring-up, patches, board logs
- **gahingwoo/woa-rockchip-npu** (5⭐) - Windows NPU driver Rockchip (RK3576, RK3588 in progress). Llama 3.2 1B at 14-16 tok/s
- **MidG971/rk3568-npu-rocket-port** (3⭐) - RK3568 NPU mainline Linux (rocket accel + Mesa Teflon). RFC v6 sent 2026-12-16

**RKLLM Tooling:**
- **ruisv/rcdl** (112⭐) - Real-Time Compute for Deep Learning: AI framework RK3588/3576/356x NPU. Vision/speech/LLM (Qwen3.5 chat/images/tool calls, PaddleOCR-VL), NPU compiler/runtime, RGA, MPP codecs
- **datakurre/rkllm-toolkit-cli** (2⭐) - CLI convert Huggingface/GGUF → rkllm format cho Rockchip NPU
- **Hanzo-Huang/rkllm3-docker** (1⭐) - Run/package RKNN3 LLM models cho RK1820/1828 qua reproducible Docker
- **lucasTan-16/rk3588_edge_inspection_agent** (1⭐) - RK3588 multimodal inspection agent: YOLOv11n + Qwen2.5-0.5B, vision-reasoning-action loop

**Orange Pi Ecosystem:**
- **MichaIng/DietPi** (6.5k⭐) - Lightweight OS cho SBC
- **orangepi-xunlong/orangepi-build** (1.2k⭐) - Orange Pi build H2+/H3/H5/H6/H616/RK3328/3399/3588(s)
- **Iman/caspian** (187⭐) - Anti-DPI Wi-Fi gateway Windows/macOS/Linux/Raspberry Pi/Orange Pi Zero. VLESS/VMess/Trojan/Shadowsocks/Hysteria

**General Tools:**
- **huggingface/transformers** (170k⭐) - 🤗 State-of-the-art ML models: text, vision, audio, multimodal
- **open-webui/open-webui** (162k⭐) - User-friendly AI Interface (Ollama, OpenAI API)
- **Mintplex-Labs/anything-llm** (69k⭐) - Own your intelligence: powerful local-first agent
- **f/prompts.chat** (181k⭐) - Share, discover, collect prompts. Self-host free

## 3. Phân tích tín hiệu xu hướng

### 🔥 Agent Harness Wars
DeepSeek integration hot (+2375 stars dsh-Go, +1281 t3code). Pattern: multi-device control (phone remote desktop), cross-CLI compatibility (Claude Code/Codex/Cursor/Gemini). **Winner = seamless UX + lowest friction**.

### 🧠 Memory > RAG
Context management bùng nổ: claude-mem (124k⭐) persistent context, headroom (82k⭐) compression, taosmd (89⭐) offline memory. Shift: **từ retrieval sang retention** - agents cần remember, không chỉ search.

### ⚡ Embedded AI Maturity
RK3588 NPU stack production-ready:
- **Mainline Linux support** (rocket driver)
- **Windows on Arm port** (woa-rockchip-npu)
- **llama.cpp/whisper.cpp backends** (ggml-rocket)
- **Full toolchain** (rkllm-toolkit-cli, rcdl framework)

Llama 3.2 1B @ 14-16 tok/s trên edge device = **viable local inference**.

### 🎨 Vertical Agent Skills
UI/UX generation (+1962), reverse API engineering (+1504), 2D game creation (+142), PPT generation (86k⭐). Pattern: **narrow, deep automation** thắng broad general-purpose.

### 🏠 Homelab Agent Runtime
taOS (637⭐) + nouride (139⭐) + NeoMind (71⭐): consumer hardware clustering, offline-first, web desktop. Signal: **prosumer AI infra** emerging, giữa personal và enterprise.

### 🔐 Security Hardening
pydantic/monty (+294) Python sandbox Rust, alibaba/open-code-review (+469) deterministic + LLM hybrid. Response to: **AI-generated code = new attack surface**.

## 4. Tâm điểm cộng đồng

**Top 3 đáng chú ý:**

1. **dsh-Go** (+2375⭐) - DeepSeek harness chạy agent trên phone. Mobile-first agent control đột phá, remote desktop capability = game changer cho productivity

2. **reverse-api-engineer** (+1504⭐) - Reverse bất kỳ website thành typed API client. Meta: **tool tạo tool** - accelerate agent integration với web services

3. **alibaba/open-code-review** (+469⭐) - Battle-tested @ Alibaba scale. Hybrid architecture (deterministic + LLM) = blueprint cho production code analysis tools

**Ecosystem Health:**
- **Agent frameworks mature**: hermes-agent (276k⭐), AutoGPT (188k⭐), langchain (151k⭐) stable
- **Infrastructure consolidated**: ollama (191k⭐), firecrawl (224k⭐), dify (163k⭐) winners clear
- **Embedded AI exploding**: RK3588 stack hoàn chỉnh trong 7 ngày - **hardware-software co-evolution fast**

**What's Next:**
- Agent-to-agent communication protocols (multi-agent systems scale)
- Memory compression standards (headroom pattern spread)
- Embedded NPU adoption (Orange Pi agent runtimes mainstream)
- Vertical skill marketplace (UI/UX, reverse engineering, game gen → more)

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*