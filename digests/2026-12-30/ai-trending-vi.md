# Xu hướng AI Mã nguồn mở 2026-12-30

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-30 02:00 UTC

---

# Báo cáo Xu hướng AI Mã Nguồn Mở - 30/12/2026

## Tóm tắt hôm nay

Cộng đồng đổ xô vào **agent skills và agent tooling**. 8/10 repo trending top là về agent (sprite generation, hacking, news, WeChat, rendering). Infrastructure hạ tầng cho agent cũng bùng nổ: persistent memory, context compression, design vocabulary cho agent output.

Edge AI trên Rockchip NPU phát triển mạnh: mainline Linux driver cho RK3588, Windows on Arm NPU driver, GGML backend, rkllm toolkit. Ecosystem hardware rẻ (Orange Pi, Rock 5B) giờ chạy được LLM local.

## Top repos theo chiều

### 🤖 AI Agents

**agent-sprite-forge** (2086⭐)  
Agent skill biến prompt thành 2D game art: nhân vật, động tác, map, cả game chạy được trong browser.

**Decepticon** (2508⭐)  
Autonomous hacking agent cho red team. Python.

**agent-wechat** (1877⭐)  
WeChat client mã nguồn mở cho desktop/CLI/API/AI agents. Rust. OpenClaw compatible.

**Agent-Reach** (1676⭐, 130K⭐ tổng)  
Give agent eyes to internet. Read/search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu. Zero API fees.

**hermes-agent** (390⭐, 277K⭐ tổng)  
Agent grows with you. NousResearch.

**CowAgent** (48K⭐)  
Open-source personal AI assistant. Plans tasks, runs tools/skills, self-evolves với memory và knowledge. Multi-agent, multi-model, multi-channel.

**nanobot** (51K⭐)  
Lightweight open-source personal agent. HKUDS.

**career-ops** (91K⭐)  
AI job search agent + job finder. Scores jobs 1-5 against CV, tailors resume/cover letter, preps interviews, tracks applications. Runs locally in Claude Code/Codex.

**last30days-skill** (88K⭐)  
Agent skill researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources.

**ppt-master** (87K⭐)  
AI turns docs/topics into native PowerPoint: shapes, transitions, animations, charts, tables, audio narration, .pptx templates.

**dsh-Go** (84K⭐)  
DeepSeek Harness Claude Code Codex Antigravity agent chạy trên điện thoại, remote control PC.

**daily_stock_analysis** (78K⭐)  
LLM-driven multi-market stock analysis: multi-source data, real-time news, decision dashboard, auto notifications, cost-free scheduled runs.

**siyuan** (47K⭐)  
Open-source privacy-first self-hosted knowledge workspace. Humans + AI agents work together.

### 🔧 AI Infrastructure

**claude-mem** (124K⭐)  
Persistent context across sessions cho mọi agent. Captures agent sessions, compresses với AI, injects relevant context back. Works với Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode.

**headroom** (82K⭐)  
Compress tool outputs, logs, files, RAG chunks trước khi tới LLM. 20% fewer tokens cho coding agents, 60-95% cho JSON. Library, proxy, MCP server.

**caveman** (129K⭐)  
"why use many token when few token do trick". Skill + local proxy cho coding agents: shorter answers, smaller tool output, recoverable.

**ECC** (331K⭐)  
Agent harness performance optimization system. Skills, instincts, memory, security, research-first development cho Claude Code, Codex, Opencode, Cursor.

**impeccable** (561⭐)  
Design vocabulary cho coding agent. Steer với polish/bolder, review với critique/audit, catch AI slop trước khi ship. Rust.

**skills** (1134⭐)  
Skills for Real Engineers. Straight from .agents directory. Shell. mattpocock.

### 🧠 Models & Training

**ollama** (191K⭐)  
Get up running với Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma. Go.

**transformers** (170K⭐)  
Model-definition framework cho SOTA ML models: text, vision, audio, multimodal. Inference + training.

### 📦 AI Applications

**Horizon** (1197⭐)  
Personal AI news radar. Less noise, more signal. AI-based custom news aggregator.

**raea** (295⭐)  
Render Anything Engine. Tell AI what to make. Videos, motion graphics, 3D, games as React/TypeScript, rendered on GPU. Rust + Bevy. macOS, Linux, Windows.

**DeepTutor** (69K⭐)  
Lifelong personalized tutoring. HKUDS.

**MoneyPrinterTurbo** (151K⭐)  
AI workflow tạo HD short videos từ topic/keyword. 利用 AI 大模型和自动化工作流生成高清短视频.

### 🔍 RAG & Knowledge

**ragflow** (280⭐, 96K⭐ tổng)  
Agent-native database. RAG engine grew into context infrastructure. Go.

**graphify** (166K⭐)  
Turn any codebase (docs, SQL schemas, configs, PDFs) into queryable knowledge graph. /graphify skill cho Claude Code, Cursor, Codex, Gemini CLI. Local deterministic AST parsing, no vector store.

**open-webui** (162K⭐)  
User-friendly AI interface. Supports Ollama, OpenAI API. Svelte.

**langchain** (151K⭐)  
Agent engineering platform.

**awesome-llm-apps** (149K⭐)  
100+ AI Agents, Agent Skills, RAG Apps. Free open source.

**crawl4ai** (89K⭐)  
Official Crawl4AI Cloud: hosted web scraping/extraction/search API cho AI agents. Free API key, 1000 credits/month. Fully open source Apache-2.0, self-host được.

**anything-llm** (69K⭐)  
Stop renting intelligence. Own it. Everything for powerful local-first agent experience.

**dify** (163K⭐)  
Build agentic workflows, RAG pipelines. Rich AI model + tool support. Deploy cloud, VPC, self-hosted. Teams move prototype → production without rebuilding stack.

### 🔌 Embedded AI

**NeoMind** (72⭐)  
Single-binary Rust Edge AI & IoT platform (100% offline): embedded MQTT broker, redb time-series store, local LLM agents (llama.cpp, Jetson, Rockchip RKNN), rule engine, dashboards, isolated extensions.

**charsiu** (25⭐)  
Open LLM runtime cho NPU của Rockchip RK3588/RK3576/RK3566/RK3568. Runs Qwen, Llama, GGUF models trên mainline Linux (rocket driver) + Windows on Arm. Không cần RKLLM vendor. C.

**eai-rk3588** (16⭐)  
Extensible RK3588 edge inference platform: multi-threaded pipeline, RKNN adapters, RKLLM chat, coordinator-driven multi-slot activation. C.

**rkllm-toolkit-cli** (2⭐)  
CLI convert Huggingface + GGUF models sang rkllm format cho Rockchip NPU. Python.

**rkllm3-docker** (1⭐)  
Run + package RKNN3 LLM models cho RK1820/RK1828 accelerators với reproducible Docker images. Shell.

**rockchip-npu-notes** (35⭐)  
Hardware reference + research notes cho RK3588 NPU và regcmd interface. Shell.

**linux-rockchip-npu** (32⭐)  
Rockchip NPU (RK3566/RK3568, RK3576, RK3588) trên mainline Linux: rocket driver bring-up, patches, board logs. Shell.

**ggml-rocket** (30⭐)  
Drop-in ggml backend cho Rockchip NPUs. Offloads llama.cpp/whisper.cpp prefill tới RK3588 NPU. C++.

**rocket-userspace** (27⭐)  
Userspace driver, matmul, on-NPU op library cho Rockchip NPUs (RK3588 & subset trên RK3576) qua mainline rocket DRM-accel driver. C.

**rkmon** (18⭐)  
Real-time hardware monitor TUI cho RK3588 SBCs. Like htop cho GPU, NPU, VPU, RGA, thermal zones của Rock 5B+/RK3588. Go.

**woa-rockchip** (16⭐)  
Windows 11 on Arm drivers cho Rockchip boards (RK3588, RK3576, RK3566): GPU, NPU, video, Ethernet, Wi-Fi, audio, eMMC, SD, USB, với WinPE installer. ROCK 5B, ROCK 4D, Orange Pi 5. C.

**woa-rockchip-npu** (6⭐)  
Working Windows NPU driver cho RK3588/RK3576. Runs LLMs với charsiu: Qwen3 0.6B 20 tokens/s trên RK3588, Llama 3.2 1B 16 tokens/s trên RK3576. C.

**tflite-rocket** (8⭐)  
TensorFlow Lite external delegate cho NPU-accelerated detection trên RK3588. C++.

**taOS** (640⭐)  
Self-hosted AI agent OS. Memory, chat, agents, files trên hardware you own. Offline by default, cloud by choice. Offline AI memory (taOSmd), self-hosted multi-framework group chat, full web desktop + app store, auto-clustering across consumer hardware (Orange/Raspberry Pi, Mac mini, gaming PC). Python.

**taosmd** (91⭐)  
Local-first AI memory. Runs offline trên any machine 8GB+ RAM (SBC, mini PC, laptop). Zero-loss verbatim archive, knowledge graph, hybrid retrieval. Framework-agnostic, no cloud. Python.

**nouride** (141⭐)  
Lightweight high-capability multi-agent AI engine in single daemon. Homelab-friendly, built cho mini devices (Android Phone, Raspberry Pi, Orange Pi, Geekom, NUC, LXC). TypeScript.

**DuckBuddy** (116⭐)  
25cm open-source biped robot duck. Custom HAT + PDB, Orange Pi Zero 3W drive 15 servos. HD-1910 (2S) + HL-2915 (3S) có 5 motion strategies mỗi loại. Supports dual-mic direction, offline voice, endogenous bionic behavior. Rust.

**caspian** (187⭐)  
Caspian-BYOC: anti-DPI Wi-Fi gateway cho Windows, macOS, Linux, Raspberry Pi, Orange Pi Zero. One hotspot sends every device qua your config: VLESS, VMess, Trojan, Shadowsocks, Hysteria, TUIC, WireGuard, AmneziaWG, AnyTLS, NaiveProxy, ShadowTLS, Mieru, Juicity, SSR, DNS tunnel, Tor. Go.

**DietPi** (6539⭐)  
Lightweight justice cho single-board computer. Shell.

**everything** (692⭐)  
Rebuilding + open-sourcing world's software from scratch. HeyPuter. JavaScript.

**AutoGPT** (188K⭐)  
Team of AI experts cho research, content, sales, operations. Managed platform hoặc self-host.

**firecrawl** (225K⭐)  
Knowledge infrastructure make agents smarter. Connects agents to web + Alexandria library. TypeScript.

**prompts.chat** (181K⭐)  
f.k.a. Awesome ChatGPT Prompts. Share, discover, collect prompts from community. Self-host cho organization với complete privacy. MDX.

**TradingAgents** (127K⭐)  
Towards Agentic Finance Research. Tauric Research. TypeScript.

## Phân tích tín hiệu xu hướng

**Agent Skills explosion**: Không còn chỉ chat, agents giờ có specialized skills (sprite art generation, red team hacking, job search scoring, stock analysis, news curation). Skills = reusable capabilities.

**Agent Infrastructure maturity**: Persistent memory (claude-mem), context compression (headroom, caveman), design vocabulary (impeccable), universal WeChat client (agent-wechat). Infrastructure để agents work better across sessions + share context.

**Edge AI democratization**: Rockchip NPU (RK3588) giờ có mainline Linux driver (rocket), Windows on Arm driver, GGML backend, TFLite delegate. GGUF models chạy được trên $60-200 SBCs với NPU acceleration. Qwen3 0.6B 20 tok/s, Llama 3.2 1B 16 tok/s trên consumer hardware.

**Agent OS concept**: taOS, nouride. Full OS cho agents: memory, chat, files, app store, auto-clustering across hardware. Offline by default, cloud by choice.

**Knowledge graphs > vector stores**: graphify turns codebase into queryable graph với deterministic AST parsing. No vector store needed. Trend đi từ embedding-based retrieval sang structured knowledge.

**Agent harness performance**: ECC, caveman. Optimize how agents consume tokens, produce output, maintain memory. Performance layer cho agent frameworks.

**Local-first agent stacks**: Nhiều projects emphasize offline, self-hosted, privacy-first (taOS, taosmd, NeoMind, anything-llm). Reaction against cloud-dependent agent platforms.

**Rust trong edge AI**: charsiu, impeccable, DuckBuddy, caspian, nouride potential. Rust = safe, performant cho system-level agent infrastructure + embedded AI.

**Multi-framework agent coordination**: CowAgent, nouride, claude-mem support multiple agent frameworks. Trend interop giữa Claude Code, Codex, OpenClaw, Cursor, Gemini CLI.

**Agent tooling cho specific domains**: Career (career-ops), finance (TradingAgents, daily_stock_analysis), education (DeepTutor), content (MoneyPrinterTurbo, ppt-master).

## Tâm điểm cộng đồng

**Decepticon** (2508⭐ in 1 day): Autonomous red team agent = security community excited. Offensive security automation.

**agent-sprite-forge** (2086⭐): Game dev community notice. AI generates 2D game art + runnable games = new creative workflow.

**Agent-Reach** (1676⭐ today, 130K total): Multi-platform social search cho agents = high utility. Zero API fees = accessible.

**ECC** (331K⭐): Agent harness optimization = meta-level tooling. Affects all agent users.

**claude-mem** (124K⭐): Persistent context problem = major pain point. Cross-session memory = game changer.

**charsiu** (25⭐ nhưng high impact): First open LLM runtime cho Rockchip NPU trên mainline Linux + Windows on Arm. No vendor lock-in. Edge AI breakthrough.

**rockchip-npu-notes** (35⭐): Community reverse-engineering RK3588 NPU. Hardware research + regcmd interface docs = ecosystem foundation.

**taOS** (640⭐): Self-hosted AI agent OS concept = new paradigm. Offline-first, hardware clustering, full desktop = ambitious vision.

**graphify** (166K⭐): Knowledge graphs cho codebase = alternative to vector RAG. Deterministic AST parsing = reproducible.

**career-ops** (91K⭐): Job search automation với local AI agents = practical utility. Shared hiring map = community resource.

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*