# Xu hướng AI Mã nguồn mở 2026-12-11

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-11 02:00 UTC

---

# 📊 Báo cáo xu hướng AI mã nguồn mở - 2026-12-11

## 🎯 Tóm tắt hôm nay

**3 làn sóng chính:**
- **Agent everywhere**: Multi-agent systems, context compression, persistent memory
- **Edge AI bùng nổ**: RK3588/RK3576 NPU đang thành mainstream cho local inference
- **Infrastructure đổi mới**: Local-first, self-hosted, zero-cloud architectures

**Con số nổi bật:**
- 6 repos về agents trong top 12 trending
- Magnitude (+1741⭐) và Hindsight (+2235⭐) dẫn đầu ngày
- RKNPU ecosystem 9 repos mới trong tuần

---

## 🤖 AI Agents

### Top frameworks
1. **NousResearch/hermes-agent** (+384⭐)
   - Agent tự học, tự phát triển
   - 270K stars tổng

2. **LangBot** (+832⭐)  
   - Multi-channel chatbot (Discord/Telegram/WeChat/Slack...)
   - Workflow + knowledge base + plugin system

3. **zhayujie/CowAgent** (48K⭐)
   - Chinese-first personal assistant
   - Multi-agent, multi-model, one-line install

4. **HKUDS/nanobot** (50K⭐)
   - Lightweight personal agent
   - Minimal footprint

### Context & Memory innovation
5. **mksglu/context-mode** (+438⭐)
   - SQLite FTS5 search cho tool output
   - 99% ít bytes hơn trong context window
   - Zero telemetry, works với Claude/Codex/Gemini CLI

6. **thedotmack/claude-mem** (122K⭐)
   - Persistent context across sessions
   - AI-compressed memory injection

7. **hindsightai/hindsight** (+2235⭐)
   - Agent memory that learns
   - Top gainer hôm nay

---

## 🔧 AI Infrastructure

### Inference engines
1. **magnitudedev/magnitude** (+1741⭐, Rust)
   - Spreads models across GPU/RAM/SSD
   - Apple Silicon + NVIDIA/AMD/Intel support
   - **Winning play**: phá rào cản hardware

2. **ollama/ollama** (189K⭐, Go)
   - Support Inkling, Kimi, GLM, MiniMax, DeepSeek, Qwen

### Developer tools
3. **affaan-m/ECC** (320K⭐, JS)
   - Agent harness performance optimization
   - Skills, memory, security cho Claude/Cursor/Codex

4. **DietrichGebert/ponytail** (208K⭐, JS)
   - Makes agents think like lazy senior devs
   - "Best code is code never written"

5. **Graphify-Labs/graphify** (159K⭐, Python)
   - Codebase → queryable knowledge graph
   - Local deterministic AST parsing
   - No vector store

---

## 🧠 Models & Training

1. **MiniMax-AI/minimax-code** (+201⭐, TypeScript)
   - Intelligence under cost and attention constraints

2. **huggingface/transformers** (169K⭐, Python)
   - SOTA framework cho text/vision/audio/multimodal

---

## 📦 AI Applications

### Vertical solutions
1. **PurpleDoubleD/locally-uncensored** (+1102⭐, TypeScript)
   - All-in-one local AI studio
   - Chat, image/video gen, coding agent
   - Windows/Linux, no Docker, no cloud

2. **career-ops-hq/career-ops** (87K⭐, JS)
   - AI job search agent
   - Score jobs, tailor resume/cover letter
   - Runs locally in Codex/Claude/OpenCode

3. **hugohe3/ppt-master** (83K⭐, Python)
   - Docs/topics → native PowerPoint
   - Shapes, transitions, animations, charts, audio

4. **ZhuLinsen/daily_stock_analysis** (77K⭐, Python)
   - LLM-driven multi-market stock analysis
   - Zero-cost scheduled runs

5. **XiaomingX/ai-money-maker-handbook** (+1184⭐, CSS)
   - AI side hustles guide

### Knowledge & productivity
6. **siyuan-note/siyuan** (47K⭐, TypeScript)
   - Self-hosted knowledge workspace
   - Humans + AI agents collaborate

7. **HKUDS/DeepTutor** (66K⭐, Python)
   - Lifelong personalized tutoring

8. **CherryHQ/cherry-studio** (54K⭐, TypeScript)
   - AI workspace for models/agents/productivity

---

## 🔍 RAG & Knowledge

1. **infiniflow/ragflow** (95K⭐, Go)
   - Agent-native database
   - RAG engine → context infrastructure

2. **Shubhamsaboo/awesome-llm-apps** (147K⭐, Python)
   - 100+ AI agents, skills, RAG apps

3. **headroomlabs-ai/headroom** (81K⭐, Python)
   - Compress tool outputs/logs/RAG before LLM
   - 20% fewer tokens for coding, 60-95% for JSON

4. **mem0ai/mem0** (70K⭐, Python)
   - Memory layer for AI agents
   - Drop-in infrastructure

5. **Mintplex-Labs/anything-llm** (69K⭐, JS)
   - Local-first agent experience
   - Own your intelligence

6. **run-llama/llama_index** (53K⭐, Python)
   - Document processing platform for AI

---

## 🔌 Embedded AI

### RK3588/RK3576 NPU ecosystem
**9 repos mới trong 7 ngày** - ecosystem đang mature nhanh

#### Production-ready
1. **jaylfc/taOS** (621⭐, Python)
   - Self-hosted AI agent OS
   - Orange Pi/Raspberry Pi/Mac mini auto-clustering
   - Offline memory, multi-framework chat

2. **happyme531/open_rknpu2_lm_infer** (150⭐, Rust)
   - Fully open-source LLM inference for RK3588
   - High-performance

3. **ruisv/rcdl** (77⭐, C++)
   - Vision + speech trên NPU
   - RGA preprocessing, MPP codecs, zero-copy pipelines
   - RK3588/RK3576/RK356x

#### Kernel & drivers
4. **w568w/rknpu-module** (22⭐, C)
   - Out-of-tree kernel module
   - Mainline Linux 6.18+ ~ 7.0

5. **gahingwoo/charsiu** (12⭐, C)
   - Open LLM runtime for RK3576/RK3588
   - Mainline kernel through rocket driver
   - Also runs on Windows on Arm

6. **gregordinary/patches** (5⭐, C)
   - Kernel patches cho rocket NPU driver
   - HW video-transcode patches

#### Operators & runtimes
7. **maofaxxx/rknpu-ops** (8⭐, C++)
   - Operator library: GEMM, convolution, LSTM
   - RK3562 + RK3588

8. **RayTuu/rk-raynpu** (4⭐, C++)
   - Lightweight CPU+NPU inference
   - Qwen3.5-0.8B trên RK3588

9. **Mhrooz/llama.cpp-rknn-date27** (0⭐, C++)
   - Operator-level CPU/NPU placement
   - LLM inference optimized

#### RKLLM toolchain
10. **Hanzo-Huang/rkllm-docker** (25⭐, Python)
    - One-command RKLLM setup
    - Pre-converted models

11. **MistHanYan/rk3588-qwen-rkllm** (0⭐, Python)
    - Qwen3.5-4B và Qwen3.8-4B
    - w8a8, 16K context, OpenAI-compatible

12. **chendi-Shi/nayeli-companion** (0⭐, Python)
    - Edge companion LLM
    - LoRA deploy, US-compliance safety

### Orange Pi applications
13. **nouverse/nouride** (130⭐, TypeScript)
    - Lightweight multi-agent engine
    - Homelab-friendly cho SBCs

14. **Animan-AI/DuckBuddy** (107⭐, Rust)
    - Embodied AI robot duck
    - Walk, hear, see
    - Orange Pi Zero 3W

15. **jaylfc/taosmd** (87⭐, Python)
    - Local-first AI memory
    - 8GB+ RAM (SBC/mini PC)
    - Zero-loss archive, knowledge graph

---

## 🔥 Phân tích tín hiệu xu hướng

### 1. Local-first architecture thắng thế
- **Magnitude**, **locally-uncensored**, **taOS**: zero-cloud, zero-Docker
- Commodity hardware (8GB RAM, Orange Pi) chạy được production AI
- Privacy + cost + latency đều win

### 2. Context engineering = bottleneck mới
- **context-mode**: 99% fewer bytes
- **headroom**: 20-95% token reduction
- **claude-mem**: persistent context
- Giải quyết 128K context window vẫn không đủ

### 3. Edge AI từ hobby → production
- RK3588 NPU có 9 repos mới trong tuần
- Mainline Linux support (kernel 6.18+)
- Full stack: kernel driver → inference engine → applications

### 4. Multi-agent = default architecture
- 6/12 trending repos về agents
- Self-evolving, persistent memory, multi-model
- Không còn là single-agent systems

### 5. Developer experience consolidation
- **ponytail**: lazy senior dev mindset
- **ECC**: agent harness optimization
- **graphify**: codebase knowledge graph
- Tools giúp developers làm chủ AI, không bị overwhelm

### 6. Vertical AI applications mature
- Job search, PPT generation, stock analysis, tutoring
- End-to-end workflows, không chỉ chatbots
- Local execution, ATS-friendly outputs

---

## 🌟 Tâm điểm cộng đồng

### Top momentum (24h)
1. **hindsight** (+2235⭐): Agent memory breakthrough
2. **magnitude** (+1741⭐): Democratize powerful models
3. **XiaomingX/ai-money-maker-handbook** (+1184⭐): Practical AI monetization

### Rising stars (7d)
1. **jaylfc/taOS** (621⭐): Self-hosted AI OS cho SBCs
2. **career-ops-hq/career-ops** (87K⭐): Job search automation
3. **bojieli/ai-agent-book** (61K⭐): Chinese deep-dive book

### Emerging ecosystems
- **RK3588 NPU**: 9 repos, từ kernel đến applications
- **Agent harnesses**: ECC, ponytail, context-mode
- **Local AI platforms**: taOS, locally-uncensored, nouride

### Technology bets
- **Rust for inference**: magnitude, open_rknpu2_lm_infer, DuckBuddy
- **SQLite FTS5**: context-mode cho agent context
- **Mainline Linux**: w568w/rknpu-module cho production SBC

---

## 💡 Kết luận

**2026 = năm của local-first + edge AI**
- Powerful models chạy trên consumer hardware
- Agents tự học, context-aware, multi-modal
- Developer tools mature, infrastructure consolidate

**Cơ hội lớn:**
- Build trên RK3588/Orange Pi ecosystem
- Context compression/optimization
- Vertical AI applications với local deployment

**Watch next:**
- RK3576 adoption (mới hơn RK3588)
- Agent memory standards
- Multi-agent coordination protocols

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*