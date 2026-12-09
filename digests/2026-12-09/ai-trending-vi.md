# Xu hướng AI Mã nguồn mở 2026-12-09

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-09 02:00 UTC

---

# Báo cáo Xu hướng AI Mã Nguồn Mở - 2026-12-09

## 🎯 Tóm tắt hôm nay

**Làn sóng AI Agent đang thống trị**: 7/10 top trending là agent frameworks, multi-agent systems, hoặc agent tooling. Developer tooling cho coding agents (Chrome DevTools MCP, OpenCLI) và agent architectures (ICM-architect, ruflo) chiếm spotlight.

**Edge AI bùng nổ**: Rockchip NPU (RK3588/RKNPU) có 10 repo mới trong 7 ngày, tập trung vào LLM inference on-device. Magnitude (inference engine dùng GPU+RAM+SSD) nhảy +1409 stars/ngày.

**RAG/Context infrastructure đang mature**: Graphify (codebase→knowledge graph), headroom (token compression), claude-mem (persistent context) cho thấy focus vào làm agents thông minh hơn thay vì chỉ nhanh hơn.

---

## 📊 Top Repos Theo Chiều

### 🤖 AI Agents

**ChromeDevTools/chrome-devtools-mcp** (+398) - TypeScript  
Chrome DevTools for coding agents. MCP server cho browser automation.

**RinDig/icm-architect** (+1709) - Python  
Agent skill: design process/idea thành ICM workspace (folder structure as agent architecture).

**ruvnet/ruflo** (+129) - TypeScript  
Multi-player agent swarms, adaptive memory, federation, vector RAG, support Claude Code/Codex/Hermes.

**NousResearch/hermes-agent** (+269,381 total) - Python  
Agent grows with you. Trending top trong ai-agent search.

**Panniantong/Agent-Reach** (+118,780 total) - Python  
Give agents eyes: read/search Twitter/Reddit/YouTube/GitHub/Bilibili/XiaoHongShu. Zero API fees.

**career-ops-hq/career-ops** (+87,425 total) - JavaScript  
AI job search agent: scan boards, score jobs, tailor resume, prep interview. Local trong Codex/OpenCode.

**hugohe3/ppt-master** (+83,331 total) - Python  
AI → native PowerPoint: shapes, transitions, animations, charts, audio narration, templates.

**zhayujie/CowAgent** (+48,281 total) - Python  
Personal AI assistant & Agent Harness. Plans tasks, runs tools, self-evolves. Multi-agent, multi-model, multi-channel.

**HKUDS/nanobot** (+50,640 total) - Python  
Lightweight open-source personal agent.

**BitterSecurity/Decepticon** (+714) - Python  
Autonomous Hacking Agent for Red Team.

---

### 🔧 AI Infrastructure

**thesysdev/openui** (+1187) - TypeScript  
Open Standard for Generative UI.

**jackwener/OpenCLI** (+575) - JavaScript  
Make any website your CLI, automate logged-in Chrome for AI agents. 170+ built-in adapters.

**affaan-m/ECC** (+319,578 total) - JavaScript  
Agent harness performance optimization: skills, instincts, memory, security. For Claude Code/Codex/Cursor.

**firecrawl/firecrawl** (+218,413 total) - TypeScript  
Knowledge infrastructure for agents. Connect agents to web + Alexandria library.

**ollama/ollama** (+189,653 total) - Go  
Run Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma local.

**langchain-ai/langchain** (+150,557 total) - Python  
Agent engineering platform.

**langgenius/dify** (+162,683 total) - Python  
Build Agentic workflows, RAG pipelines. Deploy cloud/VPC/self-hosted.

**JuliusBrussee/caveman** (+125,653 total) - Go  
Skill + proxy for coding agents: shorter answers, smaller tool output. All original recoverable.

**headroomlabs-ai/headroom** (+81,763 total) - Python  
Compress tool outputs, logs, files, RAG chunks before LLM. 20% fewer tokens for coding agents.

**codewhale-hq/Codewhale** (+41,231 total) - Rust  
Open-source Rust coding agent: terminal, web, desktop. Any model, multi-agent, MCP, OS sandboxing.

---

### 🧠 Models & Training

**unslothai/unsloth** (+465) - Python  
Local UI to run/train LLMs, diffusion models. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX.

**huggingface/transformers** (+169,766 total) - Python  
State-of-the-art ML models: text, vision, audio, multimodal. Inference + training.

---

### 📦 AI Applications

**andrewyng/openworker** (+247) - Python  
(No description provided, trending trong GitHub today)

**Significant-Gravitas/AutoGPT** (+188,376 total) - Python  
Team of AI experts: research, content, sales, operations. Managed platform hoặc self-host.

**harry0703/MoneyPrinterTurbo** (+148,426 total) - Python  
AI workflow tự động tạo video ngắn HD từ chủ đề/keyword.

**TauricResearch/TradingAgents** (+125,847 total) - TypeScript  
Towards Agentic Finance Research.

**ZhuLinsen/daily_stock_analysis** (+76,902 total) - Python  
LLM-driven multi-market stock analysis: multi-source data, real-time news, decision dashboard, auto notifications.

---

### 🔍 RAG & Knowledge

**open-webui/open-webui** (+160,567 total) - Svelte  
User-friendly AI Interface (Ollama, OpenAI API).

**Graphify-Labs/graphify** (+158,684 total) - Python  
Turn codebase+docs+SQL+configs+PDFs → queryable knowledge graph. Deterministic AST parsing, no vector store.

**Shubhamsaboo/awesome-llm-apps** (+147,298 total) - Python  
100+ AI Agents, Agent Skills, RAG Apps.

**thedotmack/claude-mem** (+122,269 total) - TypeScript  
Persistent Context Across Sessions for Every Agent. Compress with AI, inject relevant context.

**infiniflow/ragflow** (+95,332 total) - Go  
Agent-native database: RAG engine → context infrastructure.

**PaddlePaddle/PaddleOCR** (+94,038 total) - Python  
PDF/image → structured data for AI. Lightweight OCR, 100+ languages.

**datawhalechina/hello-agents** (+89,435 total) - Python  
从零开始构建智能体教程.

**mem0ai/mem0** (+70,236 total) - Python  
Memory Layer for AI Agents. Drop-in memory infrastructure, context persists.

---

### 🔌 Embedded AI

**magnitudedev/magnitude** (+1409) - Rust  
Open-source inference engine: spread models across GPU+RAM+SSD. Runs on Macs, PCs, Apple Silicon, NVIDIA, AMD, Intel, CPU.

**jesdga95/basalt** (+618) - C++  
Local inference engine optimized for NVIDIA Blackwell.

**Hanzo-Huang/rkllm-docker** (25 stars, search) - Python  
Run RKLLM in one docker command. Pre-converted models.

**zerouid/rkllm-shell** (search) - Rust  
Like ollama but for Rockchip boards.

**jaylfc/taOS** (619 stars, search) - Python  
Self-hosted AI agent OS. Memory, chat, agents, files on your hardware. Offline by default. Auto-clustering across Orange/Raspberry Pi, Mac mini, gaming PC.

**nouverse/nouride** (129 stars, search) - TypeScript  
Lightweight multi-agent AI engine in single daemon. Homelab-friendly, built for Raspberry/Orange Pi, Geekom, NUC, LXC.

**Animan-AI/DuckBuddy** (106 stars, search) - Rust  
Open-source embodied AI robot duck: walk, hear, see. Feetech servos + Orange Pi Zero 3W.

**jaylfc/taosmd** (87 stars, search) - Python  
Local-first AI memory. Runs offline on 8GB+ RAM (SBC, mini PC, laptop). Zero-loss archive, knowledge graph.

**happyme531/open_rknpu2_lm_infer** (146 stars, search) - Rust  
Fully open-source, high-performance LLM inference for RK3588 NPU.

**ruisv/rcdl** (71 stars, search) - C++  
RKNPU AI framework for RK3588/RK3576/RK356x: vision, speech on NPU, RGA preprocessing, MPP codecs, zero-copy pipelines.

**happyme531/rknpu2_matmul_open** (38 stars, search) - C++  
Matrix multiplication + LLM serving kernels for RK3588 RKNPU2 (like FlashInfer for RKNPU2).

---

## 🔥 Phân Tích Tín Hiệu Xu Hướng

### 1. **Agent Harness Wars đang diễn ra**
- ECC, ruflo, CowAgent, Codewhale, hermes-agent cạnh tranh cho vị trí "agent operating system"
- Pattern: multi-model, multi-agent, persistent memory, self-evolution
- Differentiation: ECC focus performance, ruflo focus federation, CowAgent focus extensibility

### 2. **Context Compression > RAW Context**
- headroom, caveman, claude-mem: compress before LLM thay vì dump everything
- 20-60% token reduction, same quality
- Cho thấy shift từ "more context" sang "smarter context"

### 3. **Developer Tools For Agents**
- Chrome DevTools MCP, OpenCLI: agents cần interact với web như humans
- ICM-architect: agents cần architecture patterns như software engineers
- Signal: agents đang mature từ "run scripts" sang "build systems"

### 4. **Edge AI đang nghiêm túc**
- RK3588 có ecosystem đầy đủ: open inference engine, matmul kernels, framework wrappers
- taOS, nouride: multi-device clustering cho consumer hardware
- Magnitude: hybrid GPU+RAM+SSD cho everyday machines
- Signal: on-device inference không còn là experiment, là production requirement

### 5. **Knowledge Graph > Vector Search**
- Graphify: deterministic AST parsing, no embeddings
- "Every edge explained" vs vector similarity black box
- Trend: explainable, reproducible knowledge retrieval

### 6. **Vertical AI Applications nổi**
- career-ops (job search), ppt-master (presentations), daily_stock_analysis (trading)
- Pattern: end-to-end workflows, không chỉ chatbot
- Signal: agents đang solve specific problems, không chỉ general assistants

---

## 🎪 Tâm Điểm Cộng Đồng

### **ICM-architect (+1709/day)** 
Agent skill design folders as agent architectures. Meta-agent pattern đang viral.

### **Magnitude (+1409/day)**
Inference engine dùng GPU+RAM+SSD cho everyday hardware. Democratizing local LLMs.

### **Graphify (+158,684 total)**
Codebase→knowledge graph. Developers muốn explainable context cho agents.

### **OpenCLI (+575/day)**
170+ site adapters + browser primitives. Making web accessible to agents.

### **Rockchip NPU Ecosystem**
10 new repos trong 7 ngày. Open-source community đang build production-ready edge AI stack.

### **taOS (619 stars)**
Self-hosted AI OS cho consumer hardware. Homelab movement meets AI agents.

---

**TL;DR**: Agents mature (harness wars, developer tools, vertical apps). Context infrastructure thông minh hơn (compression, knowledge graphs). Edge AI production-ready (Rockchip ecosystem, hybrid inference). Open-source đang build enterprise-grade agent infrastructure.

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*