# Xu hướng AI Mã nguồn mở 2026-12-06

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-06 02:00 UTC

---

# Báo cáo Xu hướng AI Mã nguồn mở - 2026-12-06

## 1. Tóm tắt hôm nay

**3 tín hiệu chính:**
- **Infra cho AI agents** bùng nổ: coding assistants (Cursor plugins +274⭐), agent skills framework (mattpocock/skills +1125⭐), context persistence systems
- **Local-first AI** lên ngôi: LLM chạy Mac menu bar (omlx), Windows/Linux one-click (Strata +804⭐), 1.3B+ free tokens (free-claude-code +397⭐)
- **Embedded AI** trên edge device: Orange Pi homelab projects, RK3588 NPU open-source drivers, offline voice AI robots

Điểm nổi: **UI generation standards** xuất hiện (openui +964⭐, design systems cho agents +1600⭐) — agents giờ generate UI native từ design specs.

---

## 2. Top Repos Theo Chiều

### 🤖 **AI Agents**

**Trending hôm nay:**
- **mattpocock/skills** (+1125⭐) — agent skills framework từ `.agents` directory, real engineer workflows
- **free-claude-code** (+397⭐) — 1.3B+ free tokens, 10+ harness types, browser sessions với multi-model support
- **hermes-agent** (268K⭐) — NousResearch agent grows với user, long-term context

**Tìm kiếm 7 ngày:**
- **ECC** (317K⭐) — agent harness optimization: skills, memory, security cho Claude Code/Cursor/Codex
- **AutoGPT** (188K⭐) — team AI experts, managed platform hoặc self-host
- **Agent-Reach** (117K⭐) — agent sees internet: Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu
- **career-ops** (87K⭐) — AI job search agent: score jobs, tailor CV, interview prep, chạy local trong CLI
- **ppt-master** (83K⭐) — AI tạo PowerPoint native với shapes, transitions, charts, audio
- **daily_stock_analysis** (76K⭐) — LLM-driven multi-market stock analysis, real-time news, decision dashboard

### 🔧 **AI Infrastructure**

**Trending hôm nay:**
- **Infisical** (+499⭐, TypeScript) — open-source secrets/certificates/AI agents platform
- **omlx** (+81⭐, Python) — LLM inference với continuous batching & SSD cache cho Apple Silicon, macOS menu bar
- **unsloth** (+181⭐, Python) — local UI train LLM/diffusion, support GGUF, MLX, Qwen4, DeepSeek-V4.1
- **Strata** (+804⭐, C++) — big AI models trên consumer hardware, one-click Windows/Linux/Mac
- **llama.cpp** (+173⭐, C++) — LLM inference C/C++
- **Cursor plugins** (+274⭐, TypeScript) — plugin specification + official plugins
- **Chrome DevTools MCP** (+345⭐, TypeScript) — DevTools cho coding agents

**Tìm kiếm 7 ngày:**
- **Firecrawl** (217K⭐, TypeScript) — knowledge infrastructure cho agents, web connection + Alexandria library
- **Ollama** (189K⭐, Go) — run Inkling, Kimi, GLM, MiniMax, DeepSeek, Qwen, Gemma local
- **Transformers** (170K⭐, Python) — Hugging Face SOTA ML models
- **Dify** (162K⭐, Python) — build agentic workflows, RAG, cloud/VPC/self-hosted
- **Open WebUI** (160K⭐, Svelte) — user-friendly AI interface cho Ollama, OpenAI API
- **claude-mem** (122K⭐, TypeScript) — persistent context across sessions, work với tất cả agents
- **headroom** (82K⭐, Python) — compress tool outputs/logs/RAG chunks trước khi vào LLM, 20-60% ít tokens hơn

### 🧠 **Models & Training**

**Trending hôm nay:**
- **unsloth** (+181⭐) — train LLM/diffusion local, support Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX

**Tìm kiếm 7 ngày:**
- **Transformers** (170K⭐) — framework cho text, vision, audio, multimodal inference & training
- **awesome-llm-apps** (147K⭐) — 100+ AI agents, skills, RAG apps free & open source

### 📦 **AI Applications**

**Trending hôm nay:**
- **openui** (+964⭐, TypeScript) — open standard cho Generative UI
- **awesome-design-md** (+1600⭐) — collection DESIGN.md files từ brand design systems, agents generate matching UI
- **wacrm** (+167⭐, TypeScript) — self-hostable WhatsApp CRM: shared inbox, contacts, sales pipelines, broadcasts, no-code automations

**Tìm kiếm 7 ngày:**
- **prompts.chat** (179K⭐, MDX) — share, discover prompts, self-host với privacy
- **Graphify** (157K⭐, Python) — codebase thành queryable knowledge graph, local deterministic AST parsing
- **PaddleOCR** (94K⭐, Python) — PDF/image sang structured data, 100+ languages
- **Crawl4AI** (89K⭐, Python) — web scraping API cho agents, free API key 1K credits/month, self-host được
- **Mem0** (70K⭐, Python) — memory layer cho agents, context persists
- **AnythingLLM** (69K⭐, JavaScript) — own your intelligence, local-first agent experience
- **DeepTutor** (66K⭐, Python) — lifelong personalized tutoring
- **CowAgent** (48K⭐, Python) — personal AI assistant, plans tasks, runs tools, self-evolves
- **SiYuan** (48K⭐, TypeScript) — privacy-first knowledge workspace, humans & AI agents collaborate
- **Codewhale** (41K⭐, Rust) — Rust coding agent terminal/web/desktop, multi-agent fleets, MCP plugins
- **oh-my-pi** (41K⭐, TypeScript) — coding agent với IDE wired in

### 🔍 **RAG & Knowledge**

**Tìm kiếm 7 ngày:**
- **RAGFlow** (95K⭐, Go) — agent-native database, RAG engine thành context infrastructure
- **hello-agents** (89K⭐, Python) — 《từ zero build intelligent agents》tutorial

### 🔌 **Embedded AI**

**Orange Pi / Edge AI — Tìm kiếm 7 ngày:**
- **taOS** (617⭐, Python) — self-hosted AI agent OS, offline memory, multi-framework chat, web desktop, auto-clustering Orange/Raspberry Pi, Mac mini, gaming PC
- **nouride** (126⭐, TypeScript) — lightweight multi-agent engine daemon, homelab-friendly cho Pi/NUC/LXC
- **DuckBuddy** (105⭐, Rust) — embodied AI robot duck walk/hear/see, Feetech servos + Orange Pi Zero 3W
- **taosmd** (87⭐, Python) — local-first AI memory, 8GB+ RAM, zero-loss archive, knowledge graph, hybrid retrieval
- **sbc-emu** (22⭐, Rust) — Raspberry Pi 4, Orange Pi, RISC-V boards emulated pure Rust, GPU included, stock OS boot unmodified

**RK3588 NPU / RKLLM — Tìm kiếm 7 ngày:**
- **open_rknpu2_lm_infer** (135⭐, Rust) — fully open-source LLM inference engine cho RK3588 NPU
- **rcdl** (65⭐, C++) — RKNPU AI framework RK3588/RK3576, vision/speech trên NPU, RGA preprocessing, MPP codecs
- **rknpu2_matmul_open** (37⭐, C++) — matrix mul & LLM serving kernels cho RK3588, giống FlashInfer
- **rockchip-npu-notes** (34⭐, Shell) — hardware reference & research notes RK3588 NPU regcmd interface
- **ggml-rocket** (29⭐, C++) — drop-in ggml backend cho Rockchip NPUs, offload llama.cpp/whisper.cpp prefill
- **rocket-userspace** (25⭐, C) — userspace driver, matmul, op library RK3588/RK3576 via mainline rocket DRM-accel
- **tflite-rocket** (7⭐, C++) — TensorFlow Lite delegate cho NPU-accelerated detection RK3588
- **ort-rocket** (6⭐, C++) — ONNX Runtime execution provider RK3588, offload transformer vision encoders

---

## 3. Phân tích Tín hiệu Xu hướng

### **Agent Harness Ecosystem đang mature**
- Không còn chỉ chat với LLM — giờ là **skills framework** (mattpocock/skills), **persistent memory** (claude-mem, Mem0), **context compression** (headroom)
- Multi-harness support (ECC work với Claude Code, Codex, Cursor, Copilot)
- **Browser-native agent sessions** xuất hiện (free-claude-code)

### **Local-first AI thành mainstream**
- Consumer hardware chạy được big models: Strata one-click, omlx menu bar Mac, unsloth local UI
- Homelab movement: taOS clustering Orange/Raspberry Pi, nouride lightweight daemon cho mini servers
- RK3588 NPU open-source drivers đang bùng nổ: 10 repos trong 7 ngày với matmul kernels, ggml backends, ONNX/TFLite delegates

### **UI Generation standardization**
- Design systems cho agents (awesome-design-md +1600⭐): drop DESIGN.md vào project, agents generate matching UI
- Open standard cho Generative UI (openui +964⭐)
- Agents giờ output native UI elements, không còn chỉ text

### **Embedded AI infrastructure gap đang close**
- RK3588 NPU từ proprietary RKNN sang open-source: rocket drivers, userspace matmul, ggml/ONNX/TFLite integration
- Embodied AI trên SBC: DuckBuddy robot duck Orange Pi Zero 3W, vision/speech/motion on-device
- Edge inference frameworks: rcdl multi-modal pipeline RK3588, llama.cpp prefill offload

### **Context management thành core problem**
- Persistent memory across sessions (claude-mem, Mem0, taosmd)
- Context compression before LLM (headroom: 20-60% fewer tokens)
- Knowledge graphs cho codebase (Graphify: AST parsing local, no vector store)

---

## 4. Tâm điểm Cộng đồng

### **Top momentum (stars/day):**
1. **awesome-design-md** (+1600⭐) — cộng đồng contribute DESIGN.md files, agents generate UI theo brand
2. **mattpocock/skills** (+1125⭐) — real engineer skills từ `.agents` directory, Twitter buzz
3. **openui** (+964⭐) — first open standard cho Generative UI
4. **Strata** (+804⭐) — one-click big AI models consumer hardware

### **Ecosystem plays:**
- **Cursor plugins** (+274⭐) — official plugin spec release, third-party ecosystem sắp explode
- **Chrome DevTools MCP** (+345⭐) — DevTools cho coding agents, debugging workflow integration
- **Figma MCP server guide** (+14⭐) — design tools connect agents

### **Developer experience focus:**
- **career-ops** (87K⭐) — AI job search agent chạy local CLI, ATS-friendly resume, interview prep
- **ppt-master** (83K⭐) — AI generate native PowerPoint, không còn export HTML fake slides
- **wacrm** (+167⭐) — WhatsApp CRM self-hostable, no-code automations

### **Research-to-production gap closing:**
- RK3588 NPU từ research notes (rockchip-npu-notes) sang production-ready frameworks (rcdl, open_rknpu2_lm_infer) trong vài tháng
- Embedded AI từ proof-of-concept sang homelab-ready (taOS clustering, nouride daemon)

**Takeaway:** Agents moving từ chat toys sang **production infrastructure** — persistent memory, skill frameworks, UI generation standards, edge deployment. Local-first + open-source winning.

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*