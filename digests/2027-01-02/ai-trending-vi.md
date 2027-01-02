# Xu hướng AI Mã nguồn mở 2027-01-02

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2027-01-02 02:00 UTC

---

# Báo cáo xu hướng AI mã nguồn mở - 02/01/2027

## 📊 Tóm tắt hôm nay

3 làn sóng lớn:
- **AI Agent bùng nổ**: Agent harness, skill systems, multi-agent frameworks chiếm ưu thế
- **Edge AI sôi động**: NPU Rockchip (RK3588/RK3576) thành tâm điểm, hệ sinh thái công cụ tăng trưởng mạnh
- **Infrastructure toàn diện hóa**: Agent cần memory, knowledge graph, compression, tool orchestration

## 🗂️ Top repos theo chiều

### 🤖 **AI Agents**

**Trending hôm nay:**
- **hermes-agent** (+278k⭐): Agent phát triển cùng người dùng, dự án hot nhất
- **Agent-Reach** (+132k⭐): AI agent có khả năng đọc và tìm kiếm toàn internet (Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu)
- **career-ops** (+92k⭐): Agent tìm việc tự động, score CV, tạo resume, prep interview
- **last30days-skill** (+89k⭐): Skill tìm kiếm xã hội đa nguồn cho agent
- **dsh-Go** (+88k⭐): DeepSeek harness cho Claude Code/Codex, chạy trên điện thoại
- **CowAgent** (+48k⭐): Personal AI assistant đa kênh, tự tiến hóa với memory và knowledge

**Chủ đề mới (7 ngày):**
- **taOS** (641⭐): Self-hosted agent OS, offline-first, tự động clustering hardware tiêu dùng
- **nanobot** (51k⭐): Lightweight personal agent
- **freefall** (48k⭐): Voice + screen agent cho macOS, alternative OpenAI Skydive

### 🔧 **AI Infrastructure**

**Trending hôm nay:**
- **firecrawl** (+909 stars, +228k⭐ theo chủ đề): Knowledge infrastructure cho agents, kết nối với web và Alexandria library
- **motty** (+124⭐): SSH/SFTP/AI assistant/MCP trong một app desktop Go, không webview
- **llmfit** (+45⭐): Test hàng trăm models/providers, tìm model chạy được trên hardware của bạn
- **shannon** (+444⭐): AI pentester cho web app/API, phân tích code và thực thi exploit thực
- **maigret** (+684⭐): Thu thập thông tin người dùng từ 30K websites qua username
- **osv-scanner** (+144⭐): Vulnerability scanner dùng osv.dev data
- **hatchet-dev** (+309⭐): Orchestration engine cho background tasks, AI agents, durable workflows
- **SkillEvaluator** (+177⭐): Framework đánh giá agent skills từ NVIDIA với quality gates, security scan

**Agent harness & optimization:**
- **ECC** (+333k⭐): Performance optimization cho agent harness (Claude Code, Codex, Cursor)
- **claude-mem** (+124k⭐): Persistent context xuyên sessions cho mọi agent, nén bằng AI
- **caveman** (+129k⭐): Skill + proxy nén token cho coding agents, giữ nguyên original

### 🧠 **Models & Training**

- **MiniCPM-o** (+362⭐): See, listen, speak với thinking & acting
- **unslothai/unsloth** (+200⭐): Chạy và train LLMs local, hỗ trợ GGUF, MLX, Qwen4, DeepSeek-V4.1
- **speech-to-speech** (+195⭐): Build voice agents với open-source models
- **ollama** (+192k⭐): Chạy Inkling, Kimi, GLM, MiniMax, DeepSeek, Qwen, Gemma
- **transformers** (+170k⭐): Framework định nghĩa model từ HuggingFace

### 📦 **AI Applications**

- **ppt-master** (+88k⭐): AI tạo PowerPoint native từ tài liệu với charts, transitions, audio
- **daily_stock_analysis** (+79k⭐): Phân tích chứng khoán đa thị trường dùng LLM
- **DeepTutor** (+70k⭐): Lifelong personalized tutoring
- **react-bits** (+397⭐): Library component React/Next.js cho web products, built cho humans & AI agents
- **MoneyPrinterTurbo** (+151k⭐): Tạo video ngắn HD tự động từ chủ đề bằng AI

### 🔍 **RAG & Knowledge**

- **graphify** (+168k⭐): Chuyển codebase thành knowledge graph queryable, skill cho Claude Code/Cursor
- **open-webui** (+162k⭐): UI thân thiện cho Ollama, OpenAI API
- **langchain** (+151k⭐): Agent engineering platform
- **awesome-llm-apps** (+150k⭐): 100+ AI Agents, skills, RAG apps miễn phí
- **RAGFlow** (+97k⭐): Agent-native database, RAG engine thành context infrastructure
- **headroom** (+82k⭐): Nén tool outputs, logs, files, RAG chunks trước khi tới LLM (20-95% ít token hơn)
- **mem0** (+71k⭐): Memory layer cho AI agents, context persists
- **AnythingLLM** (+69k⭐): Local-first agent experience, own your intelligence
- **dify** (+164k⭐): Build agentic workflows, RAG pipelines, deploy cloud/VPC/self-hosted

### 🔌 **Embedded AI**

**Rockchip NPU ecosystem (RK3588/RK3576):**

**Công cụ & drivers:**
- **ggml-rocket** (31⭐): GGML backend cho Rockchip NPU, offload llama.cpp/whisper.cpp prefill
- **rocket-userspace** (27⭐): Userspace driver, matmul, on-NPU op library cho RK3588/RK3576
- **charsiu** (27⭐): Open LLM runtime cho RK3588/RK3576/RK3566, chạy Qwen/Llama GGUF trên mainline Linux & Windows on Arm
- **woa-rockchip** (18⭐): Windows 11 ARM drivers cho Rockchip boards (GPU, NPU, video, network)
- **rockchip-npu-notes** (35⭐): Hardware reference và research notes cho RK3588 NPU

**Platform & applications:**
- **NeoMind** (72⭐): Single-binary Rust edge AI platform (100% offline): MQTT broker, time-series DB, local LLM agents (llama.cpp, Jetson, RKNN)
- **rk-home-assistant-voice** (25⭐): Local Home Assistant voice stack cho RK3576, NPU-accelerated Whisper + Piper + RKLLM
- **eai-rk3588** (16⭐): RK3588 edge inference platform đa luồng, RKNN adapters, RKLLM chat
- **rkmon** (18⭐): Real-time hardware monitor TUI cho RK3588 (GPU, NPU, VPU, RGA, thermal)

**RKLLM specific:**
- **rkllm-docker** (26⭐): Chạy RKLLM trong một lệnh docker
- **rkllm-toolkit-cli** (2⭐): CLI convert Huggingface/GGUF sang RKLLM format
- **rkllm-w4** (0⭐): 4-bit LLMs trên RK3588 NPU, perplexity loss giảm từ 18-24% xuống <5%

**Orange Pi ecosystem:**
- **DietPi** (6.5k⭐): Lightweight OS cho SBC
- **RaspAP** (5.2k⭐): Full-featured wireless router setup
- **orangepi-build** (1.2k⭐): Build cho H2+, H3, H5, H6, H616, RK3328, RK3399, RK3588
- **caspian** (187⭐): Anti-DPI Wi-Fi gateway cho Orange Pi Zero, hỗ trợ VLESS, VMess, Shadowsocks, WireGuard
- **nouride** (142⭐): Lightweight multi-agent AI engine cho mini devices (Android, Pi, NUC)
- **DuckBuddy** (116⭐): Robot vịt hai chân open-source 25cm, Orange Pi Zero 3W điều khiển 15 servos
- **taosmd** (91⭐): Local-first AI memory chạy offline trên 8GB+ RAM, knowledge graph, hybrid retrieval

**Firmware & low-level:**
- **u-boot-orangepi** (138⭐): U-boot cho Orange Pi
- **Duydoan-IPQ-MDT** (13⭐): ImmortalWrt/OpenWrt firmware cho 7 nhánh SoC, bao gồm Rockchip ARMv8

**Khác:**
- **nv-uefi-unlocker** (+1564⭐): UEFI NVIDIA GPU unlocker cho RTX 20/30/40
- **LadybirdBrowser** (+161⭐): Truly independent web browser

## 🎯 Phân tích tín hiệu xu hướng

### 1. **Agent Harness chiến quốc thời đại**
- Nhiều harness cạnh tranh: Claude Code, Codex, Cursor, Gemini CLI, Hermes
- Infrastructure layer xuất hiện: skills, memory (claude-mem), compression (caveman, headroom), evaluation (SkillEvaluator)
- Xu hướng **portable agents**: dsh-Go cho phép agent chạy trên điện thoại và remote điều khiển máy tính

### 2. **Knowledge infrastructure trở thành chuẩn**
- Từ RAG đơn thuần → **knowledge graph** (graphify), **agent-native database** (RAGFlow)
- Persistent memory xuyên sessions (claude-mem, mem0)
- Context compression thành requirement (headroom, caveman)

### 3. **Embedded AI bùng nổ: NPU Rockchip ecosystem**
- RK3588/RK3576 NPU trở thành nền tảng edge AI phổ biến
- Mainline Linux support (rocket driver) → tách khỏi vendor lock-in
- Windows on ARM support (woa-rockchip) → đa nền tảng
- Công cụ chuyển đổi model trưởng thành (ggml-rocket, rkllm-toolkit-cli, rkllm-w4 với 4-bit)
- Use cases đa dạng: voice assistant (Home Assistant), robot (DuckBuddy), edge inference platform

### 4. **Self-hosted & privacy-first movement**
- taOS, taosmd, nouride, NeoMind: chạy local, offline-first, own your data
- AnythingLLM: "Stop renting your intelligence. Own it."
- Mini devices focus: Android phone, Raspberry Pi, Orange Pi, NUC

### 5. **AI đi sâu vào vertical applications**
- Career: job search automation (career-ops)
- Finance: stock analysis (daily_stock_analysis), trading research (TradingAgents)
- Education: personalized tutoring (DeepTutor)
- Productivity: PowerPoint generation (ppt-master)
- Security: penetration testing (shannon), OSINT (maigret)

### 6. **Model size optimization & accessibility**
- Lightweight models: Qwen, MiniCPM-o, nanobot
- 4-bit quantization cho NPU (rkllm-w4)
- Local inference: unsloth, ollama, charsiu
- Hardware compatibility tool (llmfit)

### 7. **Multi-modal & multi-source integration**
- Voice: speech-to-speech, rk-home-assistant-voice, freefall
- Vision: MiniCPM-o
- Multi-source search: Agent-Reach, last30days-skill
- Web scraping infrastructure: Firecrawl

## 🔥 Tâm điểm cộng đồng

### Top momentum (theo stars tăng hôm nay):
1. **hermes-agent** (+278k): Agent "grows with you" - concept mới về agent học và phát triển
2. **Agent-Reach** (+132k): Giải quyết nhu cầu agent cần "mắt" để thấy internet
3. **graphify** (+168k): Knowledge graph từ codebase - infrastructure cho agentic coding
4. **ECC** (+333k): Performance optimization cho agent harness - nhu cầu tối ưu đang cao

### Breakout projects (mới nổi):
- **nv-uefi-unlocker** (+1564 từ 0): UEFI GPU unlocker cho NVIDIA - nhu cầu unlock hardware
- **shannon** (+444): AI pentester - security testing tự động hóa
- **maigret** (+684): OSINT tool thu thập info từ 30K websites
- **DuckBuddy** (116⭐): Robot vịt open-source - edge AI robotics có community traction

### Ecosystem plays:
- **Rockchip NPU**: 10+ repos mới trong 7 ngày, từ drivers (rocket-userspace) đến tools (ggml-rocket, charsiu) đến applications (NeoMind, rk-home-assistant-voice)
- **Orange Pi**: Hệ sinh thái rộng với firmware (orangepi-build), network (caspian), robotics (DuckBuddy), AI (nouride, taosmd)

### Enterprise interests:
- **NVIDIA SkillEvaluator**: NVIDIA entry vào agent evaluation space
- **Google osv-scanner**: Security scanning cho agent-built software
- **Firecrawl**: Web knowledge infrastructure - backed company với traction

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*