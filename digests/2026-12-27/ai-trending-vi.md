# Xu hướng AI Mã nguồn mở 2026-12-27

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-27 02:00 UTC

---

# Báo cáo Xu hướng AI Mã Nguồn Mở - 27/12/2026

## 🎯 Tóm tắt hôm nay

Hai làn sóng song song: **(1) Agent Infrastructure** – tools giúp agent hoạt động (mem, context compression, reverse engineering API); **(2) Embedded AI** – LLM chạy trên Rockchip NPU, từ driver mainline Linux đến runtime NPU riêng. GenUI standards + AI design tools tăng đột biến. Nổi bật: reverse-engineer website → typed API (kalil0321, +1380), UI/UX design AI (nextlevelbuilder, +1299), agent RAG đa nguồn (Graphify-Labs, 165k stars).

---

## 📊 Top repos theo chiều

### 🤖 **AI Agents**

**Trending hôm nay:**
- **kalil0321/reverse-api-engineer** (+1380) – Reverse engineer bất kỳ website → typed API client, tích hợp Claude/Codex/Cursor
- **future-agi/future-agi** (+906) – Platform đầy đủ: tracing, evals, simulations, datasets, gateway, guardrails. Self-host, Apache 2.0

**7 ngày (theo search):**
- **NousResearch/hermes-agent** (276k ⭐) – Agent grows with you
- **Panniantong/Agent-Reach** (125k ⭐) – Agent sees entire internet: Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu
- **career-ops-hq/career-ops** (90k ⭐) – AI job search agent: scores jobs, tailors CV/cover letter, preps interviews
- **mvanhorn/last30days-skill** (87k ⭐) – Agentic social search: Reddit, X, YouTube, TikTok, HN, Polymarket, 15+ sources
- **hugohe3/ppt-master** (87k ⭐) – AI → native PowerPoint: shapes, transitions, animations, charts, audio narration
- **ccch1mneyyy/dsh-Go** (80k ⭐) – DeepSeek Harness + coding agents trong tay: mobile chạy local hoặc remote control PC
- **ZhuLinsen/daily_stock_analysis** (78k ⭐) – LLM-driven stock analysis: multi-source data, real-time news, decision dashboard, auto notifications
- **zhayujie/CowAgent** (48k ⭐) – Open-source personal AI assistant: plans tasks, runs tools/skills, self-evolves với memory + knowledge

---

### 🔧 **AI Infrastructure**

**Trending hôm nay:**
- **Thysrael/Horizon** (+1276) – AI-powered news radar, daily briefings EN + CN
- **0x0funky/agent-sprite-forge** (+512) – Agent skills → 2D game art: characters, moves, maps, play in browser
- **nextlevelbuilder/ui-ux-pro-max-skill** (+1299) – AI design intelligence cho professional UI/UX multi-platform
- **anthropics/claude-code-action** (+253, TypeScript) – GitHub Action cho Claude Code
- **alibaba/open-code-review** (+433, Go) – Hybrid: deterministic pipelines + LLM Agent, line-level comments, multi-language ruleset (NPE, thread-safety, XSS, SQL injection), OpenAI & Anthropic compatible

**7 ngày (theo search):**
- **affaan-m/ECC** (329k ⭐, JS) – Agent harness performance optimization: skills, instincts, memory, security, research-first dev cho Claude Code/Codex/Cursor
- **firecrawl/firecrawl** (224k ⭐, TS) – Knowledge infra cho agents: connects web + Alexandria library
- **JuliusBrussee/caveman** (128k ⭐, Go) – Shorter answers, smaller tool output, every original recoverable
- **thedotmack/claude-mem** (124k ⭐, TS) – Persistent context across sessions: captures agent actions, compresses với AI, injects vào future sessions

---

### 🧠 **Models & Training**

**7 ngày (theo search):**
- **ollama/ollama** (191k ⭐, Go) – Run Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma local
- **huggingface/transformers** (170k ⭐, Python) – State-of-the-art ML models: text, vision, audio, multimodal

---

### 📦 **AI Applications**

**Trending hôm nay:**
- **thesysdev/openui** (+938, TS) – Open Standard for Generative UI
- **google-gemini/demolab** (+740, JS) – Skills, prompts, scripts để build + reproduce Gemini model demos
- **sergebulaev/linkedin-skills** (+71, Python) – 12 Claude Code/Codex skills cho LinkedIn: human-sounding posts, comments, feed analysis, publishing cadence
- **meta/astryx** (+183, TS) – Open-source design system, fully customizable, agent ready
- **RxinnotRstar/Rxinns-video-museum** (+930, JS) – Collection một số video đặc biệt
- **opendatalab/MinerU** (+71, Python) – Transform PDFs + Office docs → LLM-ready markdown/JSON cho agentic workflows
- **agegr/pi-web** (+157, TS) – Web UI cho pi coding agent

**7 ngày (theo search):**
- **Significant-Gravitas/AutoGPT** (188k ⭐, Python) – Team of AI experts: research, content, sales, ops. Managed platform hoặc self-host
- **f/prompts.chat** (181k ⭐, MDX) – Share, discover, collect prompts. Self-host với complete privacy
- **langgenius/dify** (163k ⭐, Python) – Build agentic workflows, RAG pipelines, multi-model + tool support, deploy cloud/VPC/self-hosted
- **harry0703/MoneyPrinterTurbo** (150k ⭐, Python) – AI + automation workflow → HD short videos từ topic/keyword
- **TauricResearch/TradingAgents** (127k ⭐, TS) – Agentic Finance Research

---

### 🔍 **RAG & Knowledge**

**7 ngày (theo search):**
- **Graphify-Labs/graphify** (165k ⭐, Python) – Turn codebase (docs, SQL schemas, configs, PDFs) → queryable knowledge graph. Local deterministic AST parsing, every edge explained, no vector store
- **open-webui/open-webui** (162k ⭐, Svelte) – User-friendly AI Interface (Ollama, OpenAI API)
- **langchain-ai/langchain** (151k ⭐, Python) – Agent engineering platform
- **Shubhamsaboo/awesome-llm-apps** (149k ⭐, Python) – 100+ AI Agents, Agent Skills, RAG Apps
- **infiniflow/ragflow** (95k ⭐, Go) – Agent-native database: RAG engine → context infrastructure
- **unclecode/crawl4ai** (89k ⭐, Python) – Hosted web scraping, extraction, search API cho AI agents. Free API key, 1k credits/month. Self-host Apache-2.0
- **headroomlabs-ai/headroom** (82k ⭐, Python) – Compress tool outputs, logs, files, RAG chunks trước khi đến LLM. 20% fewer tokens cho coding agents, 60-95% cho JSON
- **Mintplex-Labs/anything-llm** (69k ⭐, JS) – Local-first agent experience
- **HKUDS/DeepTutor** (69k ⭐, Python) – Lifelong Personalized Tutoring

---

### 🔌 **Embedded AI** (NPU, Edge AI, Orange Pi, RKLLM, RKNPU)

**Trending hôm nay:**
- **google/or-tools** (+207, C++) – Google's Operations Research tools

**7 ngày (theo search):**

**rknpu:**
- **jaylfc/taOS** (639 ⭐, Python) – Self-hosted AI agent OS. Memory, chat, agents, files trên hardware you own, offline by default. Offline AI memory (taOSmd), self-hosted multi-framework group chat, full web desktop + app store, auto-clustering (Orange/Raspberry Pi, Mac mini, gaming PC)
- **happyme531/open_rknpu2_lm_infer** (175 ⭐, Rust) – Fully open-source, high-performance LLM inference engine cho RK3588 NPU
- **ruisv/rcdl** (115 ⭐, C++) – Real-Time Compute for Deep Learning: AI framework cho Rockchip RK3588/RK3576/RK356x NPU. Vision, speech, LLMs trên NPU (Qwen3.5 chat, images, tool calls; PaddleOCR-VL), own NPU compiler + runtime, RGA preprocessing, MPP codecs, zero-copy pipelines
- **happyme531/rknpu2_matmul_open** (48 ⭐, C++) – Matrix multiplication + LLM serving kernels cho RK3588 RKNPU2 (như FlashInfer nhưng cho RKNPU2)
- **gahingwoo/linux-rockchip-npu** (31 ⭐, Shell) – Rockchip NPU (RK3566/RK3568, RK3576, RK3588) trên mainline Linux: rocket driver bring-up, patches, board logs
- **gregordinary/ggml-rocket** (30 ⭐, C++) – Drop-in ggml backend cho Rockchip NPUs: offload llama.cpp/whisper.cpp prefill lên RK3588 NPU
- **gahingwoo/charsiu** (24 ⭐, C) – Open LLM runtime cho Rockchip RK3566/RK3568, RK3576, RK3588 NPUs trên mainline Linux qua rocket driver; chạy trên Windows on Arm qua woa-rk3576-npu
- **maofaxxx/rknpu-ops** (9 ⭐, C++) – Operator library cho Rockchip NPUs: GEMM, convolution, LSTM support cho RK3562 + RK3588
- **gregordinary/tflite-rocket** (8 ⭐, C++) – TensorFlow Lite external delegate cho NPU-accelerated detection trên Rockchip RK3588
- **gregordinary/patches** (7 ⭐, C) – Out-of-tree patch sets + kernel-version build profiles cho boot2deb Debian-device builder – RK3588 mainline rocket NPU driver patches + HW video-transcode (kernel/ffmpeg/MPP) patches

**orangepi:**
- **MichaIng/DietPi** (6.5k ⭐, Shell) – Lightweight justice cho single-board computer
- **orangepi-xunlong/orangepi-build** (1.2k ⭐, Shell) – Orange Pi build cho H2+, H3, H5, H6, H616, RK3328, RK3399, RK3588(s)
- **orangepi-xunlong/linux-orangepi** (386 ⭐, C) – Linux kernel cho Orange Pi
- **Iman/caspian** (187 ⭐, Go) – Anti-DPI Wi-Fi gateway cho Windows, macOS, Linux, Raspberry Pi, Orange Pi Zero. Hotspot → all devices qua own config: VLESS, VMess, Trojan, Shadowsocks, Hysteria, TUIC, WireGuard, AmneziaWG, AnyTLS, NaiveProxy, ShadowTLS, Mieru, Juicity, SSR, DNS tunnel, Tor
- **nouverse/nouride** (139 ⭐, TS) – Lightweight multi-agent AI engine trong single daemon. Homelab-friendly, built cho mini devices (Android Phone, Raspberry Pi, Orange Pi, Geekom, NUC, LXC)
- **Animan-AI/DuckBuddy** (115 ⭐, Rust) – Open-source embodied AI robot duck: walks, hears, sees, has life of its own. Feetech servos + Orange Pi Zero 3W, built trên Microduck
- **jaylfc/taosmd** (89 ⭐, Python) – Local-first AI memory: runs offline trên any machine 8 GB+ RAM (SBC, mini PC, laptop, workstation). Zero-loss verbatim archive, knowledge graph, hybrid retrieval. Framework-agnostic, no cloud
- **art-den/astra_lite** (54 ⭐, Rust) – Software cho deepsky astrophotography + live stacking trên low power PCs (Raspberry Pi, Orange Pi)
- **joakimeriksson/sbc-emu** (25 ⭐, Rust) – Single-board computers (Raspberry Pi 4, Orange Pi, Tinker Board, RISC-V boards) emulated in pure Rust, down to GPUs; stock OS images boot unmodified, native + in browser
- **visorcraft/tripi** (17 ⭐, C) – TriPi Inference Engine: silicon-native heterogeneous LLM inference cho CIX P1/Sky1, Orange Pi 6/6+, Minisforun MS-R1, Radxa Orion O6/O6N

**rkllm:**
- **camthink-ai/NeoMind** (71 ⭐, Rust) – Single-binary Rust Edge AI & IoT platform (100% offline): embedded MQTT broker, redb time-series store, local LLM agents (llama.cpp, Jetson, Rockchip RKNN), rule engine, dashboards, isolated extensions
- **freed-dev-llc/terraform-provider-turingpi** (7 ⭐, Go) – Terraform provider cho Turing Pi 2.5 BMC
- **freed-dev-llc/terraform-turingpi-modules** (2 ⭐, HCL) – Terraform modules cho Turing Pi clusters
- **Hanzo-Huang/rkllm3-docker** (1 ⭐, Shell) – Run + package RKNN3 LLM models cho Rockchip RK1820/RK1828 accelerators với reproducible Docker images
- **datakurre/rkllm-cli** (0 ⭐, Python)
- **Myth-Ghost/rkllm-convert** (0 ⭐, Python) – Convert small language model cho RK3588 NPU
- **ThroneTLE/Quanshi-Speech-RK3588** (0 ⭐, Python) – MOSS ASR inference optimization: RK3588 RKLLM, ARM SDOT kernels, cross-device benchmarks
- **rockchip-wardner/wdnai** (0 ⭐, Python) – Secondary wrapper cho Rockchip RKNN3 LLMs, model-agnostic interface
- **yi-gua-ji/dayu210-edgein-npu** (0 ⭐, C) – EdgeIn-Omni-2B trên DAYU210/RK3588: vision+audio encoders + Thinker trên NPU via RKLLM+RKNN, with PC console
- **wang-run/edge-llm-benchmark** (0 ⭐, C++) – RK3588 deploy Qwen3-1.7B: C++ gọi RKLLM, NPU/CPU performance comparison + multi-round KV cache experiments

---

## 🔥 Phân tích tín hiệu xu hướng

1. **Agent Memory & Context**: Persistent memory (claude-mem 124k), context compression (headroom 82k), offline memory (taOSmd 89) → agent capability gap closing

2. **Reverse Engineering as Code**: kalil0321/reverse-api-engineer (+1380) → pattern mới: automate API discovery từ UI/Network

3. **GenUI Standards**: thesysdev/openui (+938), nextlevelbuilder/ui-ux-pro-max-skill (+1299), meta/astryx (+183) → GenUI đang standardization wave

4. **Embedded AI Explosion**: 
   - **Mainline Linux NPU support**: rocket driver (linux-rockchip-npu, charsiu) → NPU không còn vendor lock
   - **Open-source NPU runtime**: open_rknpu2_lm_infer (Rust), rcdl (C++17) → alternative cho proprietary RKNN
   - **SBC emulation in Rust**: sbc-emu → testing embedded AI without hardware

5. **Deterministic + LLM Hybrid**: alibaba/open-code-review (deterministic pipelines + LLM Agent), Graphify-Labs/graphify (deterministic AST parsing) → tin cậy hơn pure LLM

6. **Local-first AI**: taOS (self-hosted agent OS), anything-llm (local-first agent), nouride (mini device multi-agent) → privacy + homelab trend

7. **Agentic Social Search**: last30days-skill (87k), Agent-Reach (125k) → agents scrape social platforms for real-time intel

8. **AI Design Tools**: UI/UX AI skills, PPT automation → creative work automation tăng

---

## 🎯 Tâm điểm cộng đồng

**Reverse engineering API automation** (kalil0321): Nhu cầu tích hợp với services không có official API → reverse engineer UI/Network traffic thành typed client. Tích hợp sâu với Claude Code/Codex/Cursor.

**GenUI standards** (openui, astryx): Cộng đồng muốn standard cho generative UI → interop giữa tools, không lock vào single vendor.

**Rockchip NPU mainline Linux** (rocket driver): Community-driven effort đưa Rockchip NPU lên mainline kernel → không còn phụ thuộc proprietary SDK.

**Open-source NPU runtimes** (open_rknpu2_lm_infer, rcdl): Alternative cho RKNN proprietary → transparency + performance optimization freedom.

**Agent infrastructure maturity**: Memory (claude-mem), context compression (headroom, caveman), knowledge graphs (graphify) → agent capabilities chuyển từ demo → production-ready.

**Local-first + homelab AI**: taOS, nouride, anything-llm → privacy concerns + control over data driving self-hosted trend.

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*