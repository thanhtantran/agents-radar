# Xu hướng AI Mã nguồn mở 2026-12-15

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-15 02:00 UTC

---

# Báo cáo xu hướng AI mã nguồn mở - 15/12/2026

## Tóm tắt hôm nay

**AI Agent Harness + Edge AI** lên ngôi. GitHub trending toàn tool harness cho Claude Code/Codex (hyperframes, context-mode, free-claude-code chiếm 3/6 vị trí AI). Dòng embedded AI phát triển mạnh: RK3588 NPU chạy LLM trên mainline Linux, project chạy từ single-board đến homelab.

Trending: tool giảm context overhead (context-mode), video editor AI (hyperframes), self-hosted support desk (libredesk). Search topic: AI agent framework nở rộ (NousResearch/hermes-agent 272K ⭐), Rockchip NPU ecosystem trưởng thành (10+ repo mới).

## Top repos theo chiều

### 🤖 AI Agents

**Trending:**
- **NousResearch/hermes-agent** (+671) - Agent tự học, tự phát triển
- **Alishahryar1/free-claude-code** (+496) - 1.3B+ token free cho 12+ harness, browser + terminal

**Search (7 ngày):**
- **NousResearch/hermes-agent** ⭐272K - Agent học và phát triển theo user
- **Panniantong/Agent-Reach** ⭐120K - Agent đọc/tìm Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu. Zero API fee
- **career-ops-hq/career-ops** ⭐89K - AI job search agent: scan job boards, score CV match 1-5, tailor resume/cover letter, interview prep, tracking
- **hugohe3/ppt-master** ⭐85K - Doc/topic → native PowerPoint với shape, transition, animation, chart, table, audio narration
- **ZhuLinsen/daily_stock_analysis** ⭐77K - LLM phân tích chứng khoán đa thị trường: multi-source data, real-time news, decision dashboard, auto push
- **bojieli/ai-agent-book** ⭐62K - 《深入理解 AI Agent：设计原理与工程实践》李博杰著, full text + PDF + code
- **ccch1mneyyy/dsh-Go** ⭐54K - DeepSeek Harness trên mobile, chạy local hoặc remote control PC
- **HKUDS/nanobot** ⭐51K - Lightweight personal agent
- **zhayujie/CowAgent** ⭐48K - Personal AI assistant: plan task, run tool/skill, self-evolve với memory/knowledge. Multi-agent/model/channel
- **siyuan-note/siyuan** ⭐48K - Privacy-first knowledge workspace, human + AI agent collaborate

### 🔧 AI Infrastructure

**Trending:**
- **heygen-com/hyperframes** (+1514) - AI video editor: edit footage hoặc tạo video với Claude Code/Codex/Studio. HTML → MP4
- **mksglu/context-mode** (+1527) - Local plugin giữ tool output ngoài context window. Sandbox + SQLite FTS5, giảm 99% byte. Hỗ trợ 10+ agent
- **AlexsJones/llmfit** (+547) - Rust CLI tìm model nào chạy được trên hardware user
- **openai/skills** (+95) - Skills Catalog cho Codex

**Search (7 ngày):**
- **affaan-m/ECC** ⭐323K - Agent harness performance optimization: skills, instinct, memory, security, research-first dev cho Claude Code/Codex/Opencode/Cursor
- **firecrawl/firecrawl** ⭐220K - Knowledge infrastructure cho agent: web + Alexandria library
- **DietrichGebert/ponytail** ⭐213K - AI agent think như lazy senior dev. Best code = no code
- **ollama/ollama** ⭐190K - Run Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma local
- **Significant-Gravitas/AutoGPT** ⭐189K - Team AI expert cho research, content, sales, ops. Managed platform hoặc self-host
- **f/prompts.chat** ⭐180K - Share, discover, collect prompt. Free open-source, self-host với full privacy
- **huggingface/transformers** ⭐170K - SOTA ML model framework text/vision/audio/multimodal, inference + training
- **langgenius/dify** ⭐163K - Build Agentic workflow, RAG pipeline, rich AI model/tool support. Cloud/VPC/self-host
- **open-webui/open-webui** ⭐161K - User-friendly AI interface hỗ trợ Ollama, OpenAI API
- **Graphify-Labs/graphify** ⭐161K - Codebase + doc + SQL + PDF → queryable knowledge graph. /graphify skill cho Claude Code/Cursor/Codex/Gemini CLI

### 🧠 Models & Training

Không có repo nổi bật trending hôm nay. Dòng này chậm hơn infrastructure và application.

### 📦 AI Applications

**Trending:**
- **abhinavxd/libredesk** (+768) - Self-hosted customer support desk single binary. Thay Intercom/Zendesk/Chatwoot
- **KeygraphHQ/shannon** (+673) - AI pentester cho web app/API. Analyze source, identify attack vector, execute real exploit trước production

**Search (7 ngày):**
- **Mintplex-Labs/anything-llm** ⭐69K - Stop renting intelligence. Own it. Local-first agent experience
- **HKUDS/DeepTutor** ⭐67K - Lifelong personalized tutoring
- **CherryHQ/cherry-studio** ⭐54K - AI workspace cho model, agent, productivity

### 🔍 RAG & Knowledge

**Search (7 ngày):**
- **Shubhamsaboo/awesome-llm-apps** ⭐148K - 100+ AI Agent, Agent Skill, RAG App free open-source
- **thedotmack/claude-mem** ⭐123K - Persistent context across session. Compress session với AI, inject relevant context vào future session. Hỗ trợ 10+ agent
- **infiniflow/ragflow** ⭐96K - Agent-native database, RAG engine trở thành context infrastructure
- **unclecode/crawl4ai** ⭐89K - Crawl4AI Cloud: hosted web scraping/extraction/search API cho AI agent. 1K free credit/month. Full open-source, Apache-2.0
- **headroomlabs-ai/headroom** ⭐82K - Compress tool output, log, file, RAG chunk trước khi vào LLM. 20% ít token cho coding agent, 60-95% ít cho JSON. Library/proxy/MCP server
- **mem0ai/mem0** ⭐71K - Memory layer cho AI agent. Drop-in memory infrastructure, context persist. Production-ready
- **run-llama/llama_index** ⭐53K - Document processing platform cho AI

### 🔌 Embedded AI

**Search (7 ngày) - RKLLM:**
- **gahingwoo/charsiu** ⭐12 - Open LLM runtime cho RK3566/3568, RK3576, RK3588 NPU trên mainline Linux qua rocket driver. Hỗ trợ Windows on Arm qua woa-rk3576-npu
- **freed-dev-llc/terraform-provider-turingpi** ⭐7 - Terraform provider cho Turing Pi 2.5 BMC
- **Mhrooz/llama.cpp-rknn-date27** ⭐1 - Operator-level CPU/NPU placement cho LLM inference trên Rockchip SoC (DATE 2027)
- **MistHanYan/g98-npu-gpu-firmware** ⭐1 - BDY-G98/RK3588 Armbian 6.1.157 NPU + Mali-G610 GPU + RKLLM 1.3.1 firmware
- **zerouid/rkllm-shell** ⭐0 - Như ollama nhưng cho Rockchip board
- **MistHanYan/rk3588-qwen-rkllm** ⭐0 - Qwen3.5-4B và Qwen3.8-4B trên RK3588 NPU (RKLLM w8a8, 16K context): conversion, demo, OpenAI-compatible service, benchmark
- **SUNTEK-Official/suntek-demo-edge-llm** ⭐0 - Binary release + deployment guide cho SUNTEK Edge AI on-device LLM + voice assistant
- **zhenghongyang666/rk3588-ai-manager** ⭐0 - RK3588 AI management panel: NPU/DDR/temp monitor + RKLLM model switch + web compose config

**Search (7 ngày) - RKNPU:**
- **jaylfc/taOS** ⭐621 - Self-hosted AI agent OS. Memory/chat/agent/file on hardware user own, offline default, cloud by choice. AI memory (taOSmd), self-hosted group chat, web desktop + app store, auto-cluster across consumer hardware (Orange/Raspberry Pi, Mac mini, gaming PC)
- **ruisv/rcdl** ⭐78 - RKNPU AI framework cho RK3588/3576/356x, C++17 + Python: vision/speech trên NPU, RGA preprocessing, MPP codec, zero-copy pipeline
- **w568w/rknpu-module** ⭐22 - Out-of-tree Rockchip RKNPU kernel module cho mainline Linux (6.18+ ~ 7.0)
- **gahingwoo/linux-rockchip-npu** ⭐18 - Rockchip NPU trên mainline Linux: rocket driver bring-up, patch, board log
- **YeWenxuan64/rktop** ⭐10 - Lightweight Bash script monitor RK3588 CPU/NPU/GPU/RGA performance real-time trong terminal
- **maofaxxx/rknpu-ops** ⭐8 - Operator library cho Rockchip NPU: GEMM, convolution, LSTM trên RK3562/RK3588
- **gregordinary/patches** ⭐6 - Out-of-tree patch + kernel build profile cho boot2deb Debian builder. RK3588 mainline rocket NPU driver patch + HW video-transcode (kernel/ffmpeg/MPP) patch
- **anand34577/ggml-rknpu2** ⭐5 - Run llama.cpp trên Rockchip NPU: ggml backend cho RK3588/3576/3566/3568/3562, one-line install + llama-npu command
- **RayTuu/rk-raynpu** ⭐5 - Lightweight C++ CPU+NPU inference runtime cho Qwen3.5-0.8B trên RK3588
- **Smilez1985/LLM_Cross-Compiler_Framework** ⭐0 - Rootless cross-compilation, quantization, signed deployment pipeline cho Edge AI + Rockchip NPU

**Search (7 ngày) - Orange Pi:**
- **MichaIng/DietPi** ⭐6.5K - Lightweight distro cho SBC
- **RaspAP/raspap-webgui** ⭐5.2K - Full-featured wireless router setup cho Debian device
- **ptitSeb/gl4es** ⭐874 - OpenGL 2.1/1.5 → GL ES 2.0/1.1 translation library, hỗ trợ Pandora, ODroid, Orange Pi, CHIP, Raspberry Pi, Android, Emscripten, AmigaOS4
- **nouverse/nouride** ⭐132 - Lightweight high-capability multi-agent AI engine single daemon. Homelab-friendly, build cho mini device/server (Raspberry Pi, Orange Pi, Geekom, NUC, LXC)
- **jaylfc/taosmd** ⭐88 - Local-first AI memory, offline trên máy 8GB+ RAM (SBC/mini PC/laptop/workstation). Zero-loss verbatim archive, knowledge graph, hybrid retrieval. Framework-agnostic, no cloud
- **jym66/openWRT-OrangePiZero3** ⭐63 - OpenWRT cho Orange Pi Zero 3
- **epsilonrt/piduino** ⭐39 - Arduino API trên Pi board
- **joakimeriksson/sbc-emu** ⭐25 - Raspberry Pi 4, Orange Pi, Tinker Board, RISC-V board emulator pure Rust, down to GPU. Stock OS image boot unmodified, native + browser
- **ut-slayer/orangepi-4a-mainline** ⭐20 - Mainline Linux 6.18 cho Orange Pi 4A (Allwinner T527/A523): HDMI KMS, Mali-G57 Panfrost, WiFi, HDMI audio, ethernet, USB, cpufreq/thermal. 106-patch series + defconfig + DTS
- **parkmino/audiophile** ⭐17 - Audiophile tuning cho Linux + OSS

## Phân tích tín hiệu xu hướng

### 1. **Agent Harness Wars**
Cuộc đua tối ưu harness: ECC (323K ⭐), context-mode (giảm 99% context byte), claude-mem (persistent context), headroom (20-60% ít token). Developer chán trả tiền token, build tool giảm overhead.

### 2. **Rockchip NPU Mainline Linux**
RK3588/3576 NPU chạy trên mainline kernel (6.18+) qua rocket driver. Từ hobby thành production stack: llama.cpp backend, RKLLM w8a8 quantization, OpenAI-compatible API. 10+ repo mới trong 7 ngày.

### 3. **Self-Hosted AI OS/Platform**
taOS (621 ⭐): offline AI memory + group chat + desktop + auto-cluster. nouride (132 ⭐): multi-agent engine daemon cho homelab. Developer muốn own infrastructure, không thuê cloud.

### 4. **Local-First Multi-Agent**
Ponytail philosophy ("best code = no code") merge với multi-agent. CowAgent, nanobot, hermes-agent build agent tự học, tự phát triển, local-first. Privacy + autonomy > convenience.

### 5. **Vertical AI Agent**
Agent chuyên dụng explode: career-ops (job search), DeepTutor (tutoring), ppt-master (PowerPoint), daily_stock_analysis (stock), shannon (pentesting). Generic agent → domain expert.

### 6. **Edge AI Homelab**
Orange Pi, Raspberry Pi, NUC build thành cluster chạy AI. taOS auto-cluster, nouride multi-agent daemon cho mini server, llmfit tìm model fit hardware. Dòng "AI on consumer hardware" từ niche thành mainstream.

## Tâm điểm cộng đồng

**Sôi nhất:**
- **hyperframes** (+1514) video editor, **context-mode** (+1527) giảm context: tool harness thu hút dev khổ vì token cost
- **NousResearch/hermes-agent** (272K ⭐): agent tự học long-term, cộng đồng expect breakthrough trong personalization
- **Rockchip NPU ecosystem**: charsiu, rcdl, ggml-rknpu2 chứng minh ARM SBC chạy LLM production-grade. Cheap hardware ($50-200) + mainline kernel + open toolchain

**Dark horse:**
- **ponytail** (213K ⭐): philosophy "laziest senior dev" resonate với burned-out developer. Best code = no code
- **shannon** (+673): AI pentester execute real exploit, không chỉ report. Security từ reactive → proactive
- **taOS/taosmd**: offline AI memory + cluster homelab hardware. Privacy-first infrastructure cho agent

**Đáng chú ý:**
- Trend "free X" (free-claude-code 1.3B token, Crawl4AI 1K credit): developer phản kháng pricing model SaaS AI
- Multi-language support: ai-agent-book tiếng Trung (62K ⭐), daily_stock_analysis bilingual, documentation đa ngôn ngữ tăng adoption toàn cầu

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*