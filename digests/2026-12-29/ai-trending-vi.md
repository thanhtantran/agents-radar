# Xu hướng AI Mã nguồn mở 2026-12-29

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-29 02:00 UTC

---

# 📊 Báo cáo Xu hướng AI Mã Nguồn Mở - 29/12/2026

## 🎯 Tóm tắt hôm nay

**Hệ sinh thái AI Agent bùng nổ**: 8/10 trending repos xoay quanh agent infrastructure. Điểm nhấn: skills cho agent (sprite forge, LinkedIn automation), agent clients (WeChat, mobile), knowledge systems (news radar, web crawler).

**Edge AI tăng tốc**: Cộng đồng Rockchip NPU mở mã nguồn mainline driver (rocket), userspace runtime, backends cho llama.cpp/TFLite/ONNX. RK3588 chạy LLM local.

**Infra cho agent**: RAG tools, context compression, knowledge graphs. Developer tools chuyển từ "chat với AI" sang "AI làm việc tự động".

---

## 🏆 Top Repos Theo Chiều

### 🤖 AI Agents

**0x0funky/agent-sprite-forge** (+1,492 ⭐)  
Python | Agent skill tạo 2D game art: nhân vật, động tác, bản đồ, game chạy browser. Proof-of-concept: agent từ ý tưởng → game asset hoàn chỉnh.

**Thysrael/Horizon** (+1,853 ⭐)  
Python | Personal AI news radar. Filter noise, retain signal. Chinese market focus (Bilibili, XiaoHongShu trong feature set).

**thisnick/agent-wechat** (+841 ⭐)  
Rust | Open-source WeChat client: desktop, CLI, API, AI agent integration (OpenClaw). Giải pháp automation cho WeChat ecosystem.

**BitterSecurity/Decepticon** (+1,546 ⭐)  
Python | Autonomous hacking agent cho red team. Offensive security automation trend.

**Panniantong/Agent-Reach** (+2,232 ⭐)  
Python | Agent skill đọc/search toàn internet: Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu. Zero API fees, one CLI.

**NousResearch/hermes-agent** (276,994 ⭐)  
Python | "Agent grows with you". High-star count signals mature adoption.

**career-ops-hq/career-ops** (91,370 ⭐)  
JavaScript | AI job search agent: CV scoring, ATS-friendly resume, cover letter, interview prep. Runs local in Claude Code/Codex.

**mvanhorn/last30days-skill** (88,493 ⭐)  
Python | Agentic social search: Reddit, X, YouTube, TikTok, HN, Polymarket, 15+ sources. Competitive intelligence tool.

**ccch1mneyyy/dsh-Go** (83,475 ⭐)  
Dart | DeepSeek Harness mobile: agent trong điện thoại, control máy tính từ xa. Edge deployment trend.

**zhayujie/CowAgent** (48,567 ⭐)  
Python | Open-source personal assistant: plans tasks, runs tools, self-evolves với memory. Multi-agent, multi-model, multi-channel.

### 🔧 AI Infrastructure

**lusor-ai/lusor** (+920 ⭐)  
TypeScript | Mobile agent platform: deploy real iPhone/Android devices in cloud at scale. Cloud-based device farm cho agent testing.

**yushui2022/Moltskin-Browser** (+532 ⭐)  
Python | Anti-detect fingerprint browser: patched Chromium, isolated profiles, proxy. Local runtime cho Claude, GPT, Codex, MCP. Web automation infra.

**sergebulaev/linkedin-skills** (+910 ⭐)  
Python | 12 Claude Code/Codex skills: LinkedIn post writing, comment crafting, feed analysis, publishing cadence. Social automation toolkit.

**affaan-m/ECC** (331,105 ⭐)  
JavaScript | Agent harness performance optimization: skills, instincts, memory, security. Cho Claude Code, Codex, Cursor. High adoption.

**firecrawl/firecrawl** (225,053 ⭐)  
TypeScript | Knowledge infrastructure: connects agents to web + Alexandria library. Data pipeline cho agents.

**ollama/ollama** (191,759 ⭐)  
Go | Local model runner: Inkling, Kimi, GLM, MiniMax, DeepSeek, Qwen, Gemma. Standard tool cho local inference.

**thedotmack/claude-mem** (124,454 ⭐)  
TypeScript | Persistent context across sessions: captures agent actions, compresses với AI, injects vào future sessions. Universal memory layer.

**JuliusBrussee/caveman** (129,250 ⭐)  
Go | Token compression: shorter answers, smaller tool output, recoverable originals. 20% fewer tokens coding, 60-95% fewer for JSON. Proxy + skill.

**headroomlabs-ai/headroom** (82,715 ⭐)  
Python | Compress tool outputs, logs, files, RAG chunks trước khi tới LLM. Library, proxy, MCP server.

### 🧠 Models & Training

**NVIDIA/warp** (+680 ⭐)  
Python | GPU-accelerated framework: simulation, robotics, ML. NVIDIA's Python-first approach.

**huggingface/transformers** (170,472 ⭐)  
Python | Model-definition framework: text, vision, audio, multimodal. Inference + training standard.

### 📦 AI Applications

**opendatalab/MinerU** (+1,071 ⭐)  
Python | Transform PDFs, Office docs → LLM-ready markdown/JSON. Agentic workflow preparation.

**hugohe3/ppt-master** (87,472 ⭐)  
Python | AI document/topic → native PowerPoint: shapes, transitions, animations, charts, tables, audio narration, .pptx templates.

**ZhuLinsen/daily_stock_analysis** (78,916 ⭐)  
Python | LLM-powered multi-market stock analysis: multi-source data, real-time news, decision dashboard, automated notifications. Zero-cost scheduled runs.

**HKUDS/nanobot** (51,058 ⭐)  
Python | Lightweight open-source personal agent.

**harry0703/MoneyPrinterTurbo** (151,181 ⭐)  
Python | AI workflow: topic/keyword → HD short video. Content automation.

**TauricResearch/TradingAgents** (127,691 ⭐)  
TypeScript | Agentic finance research.

### 🔍 RAG & Knowledge

**Graphify-Labs/graphify** (166,039 ⭐)  
Python | Codebase + docs + SQL + PDFs → queryable knowledge graph. /graphify skill cho Claude Code, Cursor, Codex, Gemini CLI. Deterministic AST parsing, no vector store.

**open-webui/open-webui** (162,379 ⭐)  
Svelte | User-friendly AI interface: Ollama, OpenAI API support.

**langchain-ai/langchain** (151,305 ⭐)  
Python | Agent engineering platform. Ecosystem standard.

**Shubhamsaboo/awesome-llm-apps** (149,821 ⭐)  
Python | 100+ AI Agents, Agent Skills, RAG Apps. Free, open source.

**infiniflow/ragflow** (96,287 ⭐)  
Go | Agent-native database: RAG engine → context infrastructure.

**unclecode/crawl4ai** (89,539 ⭐)  
Python | Crawl4AI Cloud: hosted web scraping, extraction, search API cho AI agents. Free 1K credits/month. Open-source self-host.

**Mintplex-Labs/anything-llm** (69,740 ⭐)  
JavaScript | Local-first agent experience: own your intelligence.

**HKUDS/DeepTutor** (69,711 ⭐)  
Python | Lifelong personalized tutoring. Education vertical.

**langgenius/dify** (163,885 ⭐)  
Python | Agentic workflows, RAG pipelines, rich AI model/tool support. Cloud, VPC, self-hosted. Prototype → production platform.

**siyuan-note/siyuan** (47,886 ⭐)  
TypeScript | Privacy-first, self-hosted knowledge workspace: humans + AI agents collaborate.

### 🔌 Embedded AI

**jaylfc/taOS** (+640 ⭐)  
Python | Self-hosted AI agent OS: memory, chat, agents, files on owned hardware. Offline by default, cloud by choice. Offline AI memory (taOSmd), multi-framework group chat, web desktop + app store, auto-clustering (Orange/Raspberry Pi, Mac mini, gaming PC).

**gregordinary/rockchip-npu-notes** (35 ⭐)  
Shell | RK3588 NPU hardware reference + regcmd interface research.

**gahingwoo/linux-rockchip-npu** (31 ⭐)  
Shell | Rockchip NPU (RK3566/68, RK3576, RK3588) on mainline Linux: rocket driver bring-up, patches, board logs.

**gregordinary/ggml-rocket** (30 ⭐)  
C++ | Drop-in ggml backend cho Rockchip NPUs: offloads llama.cpp/whisper.cpp prefill tới RK3588 NPU.

**gregordinary/rocket-userspace** (27 ⭐)  
C | Userspace driver, matmul, on-NPU op library cho Rockchip NPUs (RK3588, RK3576) via mainline rocket DRM-accel driver.

**gahingwoo/charsiu** (25 ⭐)  
C | Open LLM runtime cho RK3566/68, RK3576, RK3588 NPUs on mainline Linux qua rocket driver. Chạy trên Windows on Arm qua woa-rk3576-npu.

**kyshipit/eai-rk3588** (16 ⭐)  
C | Extensible RK3588 edge inference platform: multi-threaded pipeline, RKNN adapters, RKLLM chat, coordinator-driven multi-slot activation.

**gregordinary/tflite-rocket** (8 ⭐)  
C++ | TensorFlow Lite external delegate cho NPU-accelerated detection on RK3588.

**gahingwoo/woa-rockchip-npu** (6 ⭐)  
C | Windows NPU driver cho RK3588, RK3576: chạy LLMs với charsiu. Llama 3.2 1B at 14-16 tok/s on RK3576, Qwen3 0.6B at 20 on RK3588.

**gregordinary/ort-rocket** (6 ⭐)  
C++ | ONNX Runtime EP cho Rockchip NPUs (RK3588) via rocket driver: offloads transformer vision encoders (RF-DETR, CLIP/SigLIP, SAM, Depth Anything v2) tới NPU.

**camthink-ai/NeoMind** (72 ⭐)  
Rust | Single-binary Rust Edge AI & IoT platform (100% offline): embedded MQTT, redb time-series, local LLM agents (llama.cpp, Jetson, Rockchip RKNN), rule engine, dashboards.

**nouverse/nouride** (141 ⭐)  
TypeScript | Lightweight multi-agent AI engine in single daemon. Homelab-friendly: Android Phone, Raspberry Pi, Orange Pi, Geekom, NUC, LXC.

**jaylfc/taosmd** (91 ⭐)  
Python | Local-first AI memory: runs offline on 8GB+ RAM (SBC, mini PC, laptop). Zero-loss verbatim archive, knowledge graph, hybrid retrieval. Framework-agnostic, no cloud.

**MichaIng/DietPi** (6,537 ⭐)  
Shell | Lightweight cho SBCs: Orange Pi foundation support.

**Iman/caspian** (187 ⭐)  
Go | Anti-DPI Wi-Fi gateway cho Windows, macOS, Linux, Raspberry Pi, Orange Pi Zero. BYOC hotspot: VLESS, VMess, Trojan, Shadowsocks, Hysteria, WireGuard, Tor.

**Animan-AI/DuckBuddy** (116 ⭐)  
Rust | 25cm open-source bipedal robot duck: custom HAT + PDB, Orange Pi Zero 3W drives 15 servos. HD-1910 (2S), HL-2915 (3S) motion strategies, dual-mic direction, offline voice, bionic behaviors.

---

## 🔥 Phân tích Tín hiệu Xu hướng

### Agent Skills Ecosystem
Pattern mới: agents không còn là monolithic systems. Skills (sprite-forge, Agent-Reach, LinkedIn-skills) là discrete, composable units. Developer viết skills như plugins, không rebuild toàn bộ agent.

### Mobile + Edge Agent Deployment
- **dsh-Go**: agent trong điện thoại, control máy tính
- **lusor**: cloud-based real device farm
- **taOS/nouride**: homelab multi-agent trên SBC

Trend: agent từ cloud về edge, từ server về device cầm tay.

### Rockchip NPU Mainline Linux Breakthrough
Cộng đồng mở rocket driver cho RK3588 NPU trên mainline Linux. Ecosystem xuất hiện:
- ggml-rocket: llama.cpp backend
- tflite-rocket: TFLite delegate
- ort-rocket: ONNX Runtime EP
- charsiu: LLM runtime (Windows on Arm support)

Impact: RK3588 từ closed vendor SDK → open-source AI accelerator. Orange Pi, Firefly boards chạy LLMs local không cần proprietary stack.

### Context Compression Trend
3 repos (caveman, headroom, claude-mem) attack token limit từ góc độ khác nhau:
- **caveman**: terse output style, 20% fewer tokens
- **headroom**: compress inputs trước LLM, 60-95% reduction
- **claude-mem**: session memory compression, persistent context

Agent workloads cần context efficiency. Developer tools giải quyết token economics.

### Knowledge Graph > Vector Search
Graphify (166K stars) dùng deterministic AST parsing, no vector store. Signal: vector search không phải silver bullet. Graph representations cho structured code/docs đang thắng.

### Autonomous Specialized Agents
- **Decepticon**: red team hacking
- **career-ops**: job search automation
- **TradingAgents**: finance research

Vertical agents, không general-purpose chatbots. Task-specific, closed-loop automation.

---

## 💬 Tâm điểm Cộng đồng

**Panniantong/Agent-Reach** (+2,232 stars): Highest growth today. Zero-cost web scraping cho agents touch nerve: API fees barrier cho agent developers. Free tier models ăn token budget nhanh với web scraping.

**Rockchip NPU ecosystem** (10 related repos trong search): Technical depth impressive. gregordinary pushing mainline driver + multiple backends. gahingwoo port sang Windows on Arm. Community-driven alternative tới vendor lock-in.

**affaan-m/ECC** (331K stars): Agent harness optimization system dominates search results. Optimization layer cho agent frameworks signals maturity: developer tools phase 2.

**Graphify-Labs/graphify** (166K stars): Knowledge graph approach cho code understanding viral. /graphify skill format suggests tight integration với coding agents (Claude Code, Cursor, Codex).

**Agent Skills pattern**: 4 trending repos (sprite-forge, Agent-Reach, LinkedIn-skills, ppt-master) đều là discrete skills. Ecosystem shifting từ "build an agent" sang "compose agent từ skills".

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*