# Xu hướng AI Mã nguồn mở 2026-12-25

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-25 02:00 UTC

---

# Báo cáo Xu hướng AI Mã nguồn mở - 2026-12-25

## Tóm tắt hôm nay

**Agent bùng nổ**. GitHub trending hôm nay 80% AI agent infrastructure. Skills framework xuất hiện từ big tech (Google, Anthropic) đến startups. Desktop agents (NVIDIA NOCA, Orca) đua nhau kiểm soát máy tính. Edge AI phát triển mạnh: RK3588 NPU có toolchain mở, llama.cpp offload lên NPU, mainline Linux chạy được NPU.

**3 động lực chính**: 
- Agent standardization (skills, MCP, sandboxing)
- Edge inference (NPU backends, local-first stacks)  
- Developer experience (agent harnesses, compression tools, remote control)

## Top repos theo chiều

### 🤖 AI Agents

**Trending:**
- **NousResearch/hermes-agent** (276K⭐): The agent that grows with you
- **stablyai/orca** (3,035↑): Remote-control agent fleet - desktop/mobile/runtime
- **Panniantong/Agent-Reach** (123K⭐): Eyes cho agent - đọc Twitter/Reddit/YouTube không tốn API
- **pingdotgg/t3code** (1,051↑): Remote control cho Claude Code từ bất kỳ device nào
- **ccch1mneyyy/dsh-Go** (75K⭐): DeepSeek/Claude agent chạy local trên phone
- **HKUDS/nanobot** (51K⭐): Lightweight open-source personal agent
- **zhayujie/CowAgent** (48K⭐): Personal AI assistant với memory evolution

**Search:**
- **career-ops-hq/career-ops** (91K⭐): AI job search agent - score CV, tailor resume, prep interviews
- **siyuan-note/siyuan** (48K⭐): Knowledge workspace cho human-AI collaboration

**Insight**: Hai hướng rõ: (1) agent frameworks dễ extend (skills/MCP), (2) agent controllers cho mobile/remote access.

### 🔧 AI Infrastructure

**Trending:**
- **NVIDIA/NOCA** (1,669↑): Computer-use agent + CLI cho desktop/browser/terminal
- **earendil-works/pi** (422↑): Unified LLM API, agent loop, TUI, coding agent
- **kalil0321/reverse-api-engineer** (986↑): Reverse bất kỳ website thành typed API client
- **alibaba/open-code-review** (444↑): Hybrid deterministic+LLM code review - line-level comments
- **BerriAI/litellm** (75↑): Rust core AI gateway - 100+ LLM APIs với cost tracking
- **fastrepl/anarlog** (373↑): Local-first AI notepad - Rust/GPUI alternative to Granola
- **anthropics/sandbox-runtime** (435↑): Lightweight sandboxing tool cho filesystem/network restrictions
- **pydantic/monty** (118↑): Secure Python sandbox in Rust cho AI code

**Search:**
- **affaan-m/ECC** (328K⭐): Agent harness performance optimization system
- **ollama/ollama** (191K⭐): Local model runtime - Qwen/DeepSeek/Gemma
- **thedotmack/claude-mem** (124K⭐): Persistent context across sessions - captures + compresses
- **headroomlabs-ai/headroom** (83K⭐): Compress tool outputs/logs/RAG chunks trước khi vào LLM (20-95% fewer tokens)

**Insight**: Infrastructure focus vào 3 mảng: (1) agent safety (sandboxing), (2) efficiency (compression, caching), (3) remote runtime.

### 🧠 Models & Training

**Trending:**
- **nextlevelbuilder/ui-ux-pro-max-skill** (1,251↑): AI skill cho UI/UX design intelligence
- **google-gemini/demolab** (560↑): Skills/prompts/scripts cho Gemini demos
- **google/skills** (267↑): Agent Skills cho Google products
- **anthropics/skills** (414↑): Public repository for Agent Skills

**Search:**
- **huggingface/transformers** (170K⭐): Model framework cho text/vision/audio/multimodal

**Insight**: Skills framework emerge như standard - Google, Anthropic đều ra public repos. UI/UX skill nổi lên.

### 📦 AI Applications

**Trending:**
- **hacksider/Deep-Live-Cam** (450↑): Real-time face swap + one-click deepfake
- **Thysrael/Horizon** (361↑): AI news radar - daily briefings English & Chinese

**Search:**
- **mvanhorn/last30days-skill** (87K⭐): Agentic social search - Reddit/X/YouTube/TikTok/HN
- **hugohe3/ppt-master** (87K⭐): AI turns docs thành native PowerPoint
- **ZhuLinsen/daily_stock_analysis** (79K⭐): LLM-driven multi-market stock analysis
- **HKUDS/DeepTutor** (69K⭐): Lifelong personalized tutoring

**Insight**: Vertical apps target clear use-cases: job search, presentations, trading, education.

### 🔍 RAG & Knowledge

**Trending:**
- **f/prompts.chat** (127↑, 181K⭐): Awesome ChatGPT Prompts - self-host private prompt library

**Search:**
- **Shubhamsaboo/awesome-llm-apps** (149K⭐): 100+ AI Agents, Skills, RAG Apps
- **infiniflow/ragflow** (96K⭐): Agent-native RAG database
- **unclecode/crawl4ai** (89K⭐): Hosted web scraping API cho agents + open-source self-host
- **Mintplex-Labs/anything-llm** (70K⭐): Local-first agent experience
- **run-llama/llama_index** (53K⭐): Document processing platform
- **LibreChat-AI/LibreChat** (49K⭐): Self-hosted AI platform - OpenAI/Claude/Gemini/DeepSeek
- **milvus-io/milvus** (47K⭐): Cloud-native vector database
- **Graphify-Labs/graphify** (165K⭐): Codebase thành queryable knowledge graph - local deterministic AST parsing

**Insight**: RAG moving toward (1) agent-native design, (2) knowledge graph over vector-only, (3) self-hosted/local-first stacks.

### 🔌 Embedded AI

**Search - rknpu:**
- **jaylfc/taOS** (636⭐): Self-hosted AI agent OS - offline memory, clustering across Orange/Raspberry Pi
- **happyme531/open_rknpu2_lm_infer** (175⭐): Fully open-source LLM inference cho RK3588 NPU
- **ruisv/rcdl** (108⭐): RKNPU AI framework - vision/speech/LLMs, own NPU compiler + runtime
- **happyme531/rknpu2_matmul_open** (49⭐): Matrix multiplication kernels cho RK3588 (FlashInfer for RKNPU2)
- **gahingwoo/linux-rockchip-npu** (30⭐): Rockchip NPU on mainline Linux
- **gregordinary/ggml-rocket** (30⭐): ggml backend cho Rockchip NPU - llama.cpp/whisper.cpp offload
- **gahingwoo/charsiu** (21⭐): LLM runtime cho RK3588 NPU trên mainline Linux

**Search - orangepi:**
- **jaylfc/taosmd** (88⭐): Local-first AI memory - offline on 8GB+ RAM SBC
- **nouverse/nouride** (138⭐): Multi-agent engine trên homelab devices (Android/Pi/NUC)
- **Animan-AI/DuckBuddy** (114⭐): Embodied AI robot duck - Orange Pi Zero 3W

**Search - rkllm:**
- **Myth-Ghost/rkllm-convert** (0⭐): Convert small LM cho RK3588 NPU
- **yi-gua-ji/dayu210-edgein-npu** (0⭐): EdgeIn-Omni-2B trên RK3588 với RKLLM+RKNN
- **wang-run/edge-llm-benchmark** (0⭐): Qwen3-1.7B deployment trên RK3588 với performance benchmarks
- **heichiii/firefly-qwen35-rk3588** (0⭐): Qwen3.5-4B với RKLLM, speculative decoding, KV cache reuse

**Insight**: RK3588 NPU ecosystem bùng nổ - open toolchains, mainline Linux support, llama.cpp backends. Edge AI moving từ proprietary SDK sang open stack.

## Phân tích tín hiệu xu hướng

### Skills Framework Standardization
Google, Anthropic đồng loạt ra public skill repos. Skills pattern như plugins cho agents - reusable, composable. UI/UX skill (1,251↑) signal agents sắp làm design work.

### Remote Agent Control
3+ projects (Orca, t3code, dsh-Go) focus remote control agents từ phone/tablet. Desktop agent (NOCA) chạy isolated target machines. Pattern: agents như cloud VMs, control từ bất kỳ device.

### Edge AI Democratization
RK3588 có open toolchain stack hoàn chỉnh: compiler (rcdl), runtime (charsiu), ggml backend (ggml-rocket), mainline Linux driver. LLM nhỏ (Qwen3.5-4B) chạy real-time trên NPU $100 SBC. Local-first AI không còn giới hạn bởi hardware locks.

### Context Compression
Headroom (83K⭐) signal mới: compress trước khi vào LLM thay vì extend context window. 20-95% fewer tokens, same answers. Cheap alternative to long context models.

### Agent Safety Layer
Sandboxing tools (Anthropic sandbox-runtime, Pydantic monty) xuất hiện response to agent security risks. Filesystem/network restrictions at OS level, Python sandbox in Rust. Infrastructure preparing cho agents with elevated privileges.

### Knowledge Graph over Vector
Graphify (165K⭐) deterministic AST parsing thành graph, không dùng vector store. RAGFlow position như "agent-native database". Trend: structured knowledge > semantic search embeddings.

## Tâm điểm cộng đồng

### 1. NVIDIA NOCA (1,669↑)
Computer-use agent từ NVIDIA. Desktop/browser/terminal workflows trên isolated machines. Big player validate computer-use agents như major direction.

### 2. stablyai/orca (3,035↑)
Highest single-day gain. Remote-control agent fleet - desktop/mobile/remote runtime. Community wants agents everywhere, không chỉ desktop.

### 3. RK3588 NPU Ecosystem
7+ new repos trong 7 days search results. Open stack từ driver đến application layer. Community proving edge AI không cần vendor lock-in.

### 4. Skills Repositories
Google/Anthropic đồng thời public repos signal skills framework turning into standard. Community sẽ build skill marketplace.

### 5. Career-ops (91K⭐)
AI job agent với shared hiring map. Practical immediate-value application. High engagement because it solves real pain.

### 6. Local-First Stacks
taOS (636⭐), claude-mem (124K⭐), taosmd (88⭐) - pattern: agents work offline, cloud by choice. Privacy + ownership concerns drive adoption.

---

**Bottom line**: 2026-12-25 snapshot - agents standardizing (skills/MCP), going remote (mobile control), going local (edge NPU stacks), getting safer (sandboxing). Infrastructure mature enough cho production agent deployments.

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*