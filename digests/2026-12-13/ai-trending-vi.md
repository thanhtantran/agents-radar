# Xu hướng AI Mã nguồn mở 2026-12-13

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-13 02:00 UTC

---

# 📊 Báo cáo xu hướng AI mã nguồn mở - 2026-12-13

## 🎯 Tóm tắt hôm nay

Cộng đồng đang đổ xô vào **agent infrastructure** - context window optimization, security audit, model routing. Embedded AI trên RK3588 bùng nổ với RKLLM/RKNPU. Agents giờ chạy local, offline-first, trên hardware rẻ. Trend lớn: **democratize AI** - từ cloud xuống homelab, từ GPU sang NPU.

---

## 🏆 Top repos theo chiều

### 🤖 AI Agents

**context-mode** ⭐ 1,274  
Plugin giữ tool output ra khỏi context window. Sandbox + SQLite FTS5. 99% fewer bytes. Chạy với Claude Code, Codex, 10+ agents. Zero telemetry.

**LangBot** ⭐ 927  
AI agents work in chats - Discord/Slack/WeChat/Telegram. Workflow/Agent/知识库. Integrate ChatGPT, DeepSeek, Dify, n8n, Coze, Claude, Gemini, Ollama.

**ARTEX** ⭐ 1,090  
AI autonomous pentest system. Self-hosted, model-agnostic, evidence-backed findings. Community fork, AGPL-3.0.

**OpenBot** ⭐ 229  
Open self-hostable alternative to closed AI bots. Production-ready, fully customizable. Plugs into any stack: any agent, any model, any tool.

**hermes-agent** ⭐ 342 (trending) / 271,150 (total)  
Agent that grows with you - NousResearch.

**ponytail** ⭐ 1,109  
Makes agent think like laziest senior dev. Best code is code never written.

**CowAgent** ⭐ 48,325  
Open-source personal AI assistant. Plans tasks, runs tools, self-evolves with memory. Multi-agent, multi-model, one-line install.

**career-ops** ⭐ 88,132  
AI job search agent: scan boards, score jobs 1-5 vs CV, tailor resume/cover letter, interview prep, tracking. Runs locally in Codex, OpenCode, Claude Code.

### 🔧 AI Infrastructure

**security-audit-skill** ⭐ 1,416  
Cloudflare coding-agent skill for multi-phase security audits. Independently verified, machine-readable findings.

**weave-os/router** ⭐ 293  
Model router for agentic systems. Routes prompt to right model <50ms. Cut costs 40-70% with endpoint change.

**worldmonitor** ⭐ 607  
Open-source real-time global intelligence dashboard, REST API, MCP server. Live geopolitics, conflicts, shipping, markets, country risk.

**ECC** ⭐ 321,874  
Agent harness performance optimization system. Skills, instincts, memory, security. For Claude Code, Codex, Opencode, Cursor.

**claude-mem** ⭐ 122,719  
Persistent context across sessions. Captures agent actions, compresses with AI, injects context back. Works with 10+ agents.

**headroom** ⭐ 81,982  
Compress tool outputs, logs, files, RAG chunks before LLM. 20% fewer tokens for coding agents, 60-95% for JSON. Library, proxy, MCP server.

**firecrawl** ⭐ 219,787  
Knowledge infrastructure for agents. Connects agents to web + Alexandria library.

### 🧠 Models & Training

**ollama** ⭐ 190,002  
Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma.

**transformers** ⭐ 169,762  
🤗 Transformers: state-of-the-art ML models for text, vision, audio, multimodal. Inference + training.

### 📦 AI Applications

**ppt-master** ⭐ 84,156  
AI turns docs/topics into native PowerPoint: shapes, transitions, animations, charts, tables, audio narration. Supports custom templates.

**daily_stock_analysis** ⭐ 77,236  
LLM-driven multi-market stock analysis: multi-source data, real-time news, decision dashboard, auto notifications. Zero-cost scheduled runs.

**dsh-Go** ⭐ 49,569  
DeepSeek Harness in pocket: runs on phone, can remote control your PC.

**nanobot** ⭐ 50,727  
Lightweight open-source personal agent.

**DeepTutor** ⭐ 67,075  
Lifelong personalized tutoring. Open-source docs + product for everyone.

**cherry-studio** ⭐ 54,371  
AI workspace for models, agents, productivity.

**siyuan** ⭐ 47,674  
Open-source, privacy-first, self-hosted knowledge workspace where humans and AI agents collaborate.

### 🔍 RAG & Knowledge

**awesome-llm-apps** ⭐ 147,833  
100+ AI Agents, Agent Skills, RAG Apps. Free and open source.

**ragflow** ⭐ 95,482  
Agent-native database: RAG engine that became context infrastructure.

**hello-agents** ⭐ 89,814  
📚 《从零开始构建智能体》- từ zero đến agent principles & practice.

**mem0** ⭐ 70,412  
Memory Layer for AI Agents. Drop-in memory infrastructure. Context persists. Production-ready.

**anything-llm** ⭐ 69,155  
Stop renting intelligence. Own it. Everything for powerful local-first agent experience.

**llama_index** ⭐ 53,244  
Document processing platform for AI.

**graphify** ⭐ 160,301  
Turn codebase (docs, SQL, configs, PDFs) into queryable knowledge graph. /graphify skill for Claude Code, Cursor, Codex, Gemini CLI. Local deterministic AST parsing, no vector store.

**dify** ⭐ 162,930  
Build Agentic workflows, RAG pipelines. Rich AI model + tool support. Deploy cloud/VPC/self-hosted. Prototype → production without rebuilding.

**prompts.chat** ⭐ 179,916  
Share, discover, collect prompts. Self-host for org with complete privacy.

**open-webui** ⭐ 160,920  
User-friendly AI Interface. Supports Ollama, OpenAI API, etc.

### 🔌 Embedded AI

**rkllm-docker** ⭐ 25  
Run RKLLM in one docker command. Converted models included.

**charsiu** ⭐ 13  
Open LLM runtime for RK3576/RK3588 NPUs on mainline Linux via rocket driver. Also runs Windows on Arm.

**g98-npu-gpu-firmware** ⭐ 2  
BDY-G98 / RK3588 Armbian 6.1.157. NPU + Mali-G610 GPU + RKLLM 1.3.1.

**rk3588-qwen-rkllm** ⭐ 1  
Qwen3.5-4B và Qwen3.8-4B on RK3588 NPU (RKLLM w8a8, 16K context): conversion, demo, OpenAI-compatible service, benchmarks.

**llama.cpp-rknn-date27** ⭐ 1  
Operator-level CPU/NPU placement for LLM inference on Rockchip SoCs (DATE 2027).

**rkllm-shell** ⭐ 0  
Like ollama but for Rockchip boards.

**taOS** ⭐ 621  
Self-hosted AI agent OS. Memory, chat, agents, files stay on hardware you own. Offline by default, cloud by choice. Offline AI memory (taOSmd), self-hosted group chat, web desktop + app store, auto-clustering across Orange/Raspberry Pi, Mac mini, gaming PC.

**rcdl** ⭐ 78  
RKNPU AI framework for RK3588/RK3576/RK356x. C++17 + Python. Vision + speech on NPU, RGA preprocessing, MPP codecs, zero-copy pipelines.

**rknpu-module** ⭐ 22  
Out-of-tree Rockchip RKNPU kernel module for mainline Linux (6.18+ ~ 7.0).

**rknpu-ops** ⭐ 9  
Operator library for Rockchip NPUs. GEMM, convolution, LSTM support across RK3562/RK3588.

**rk-raynpu** ⭐ 4  
Lightweight C++ CPU+NPU inference runtime for Qwen3.5-0.8B on RK3588.

**rktop** ⭐ 0  
TUI monitor for RK3588 NPU, GPU, CPU, RAM, NVMe. Built for local AI workloads.

**nouride** ⭐ 130  
Lightweight multi-agent AI engine in single daemon. Homelab-friendly. Built for mini devices (Raspberry Pi, Orange Pi, Geekom, NUC, LXC).

**DuckBuddy** ⭐ 107  
Open-source embodied AI robot duck. Walks, hears, sees, has life of its own. Feetech servos + Orange Pi Zero 3W. Built on Pollen Robotics' Microduck.

**taosmd** ⭐ 88  
Local-first AI memory. Runs offline on 8 GB+ RAM (SBC, mini PC, laptop, workstation). Zero-loss verbatim archive, knowledge graph, hybrid retrieval. Framework-agnostic, no cloud.

**sbc-emu** ⭐ 25  
Raspberry Pi 4, Orange Pi, Tinker Board, RISC-V boards emulated in pure Rust, down to GPUs. Stock OS images boot unmodified, natively and in browser.

**orangepi-4a-mainline** ⭐ 20  
Mainline Linux 6.18 support for Orange Pi 4A (Allwinner T527/A523): HDMI KMS, Mali-G57 Panfrost, WiFi, HDMI audio, ethernet, USB, cpufreq/thermal. 106-patch series + defconfig + DTS.

**ai-agent-book** ⭐ 61,399  
《深入理解 AI Agent：设计原理与工程实践》- full book + compiled PDF + chapter code.

**AutoGPT** ⭐ 188,476  
Team of AI experts for research, content, sales, operations. Managed platform or self-host.

---

## 🔥 Tín hiệu xu hướng

**Context window optimization**  
Agents đang chết vì context. Solutions: compression (headroom, claude-mem), search (context-mode), knowledge graphs (graphify). Trend: keep tool output/logs out of LLM context.

**Security-first agents**  
Cloudflare ra security-audit-skill. ARTEX autonomous pentest. Community cần agents tự audit code, không chỉ write code.

**Model routing & cost optimization**  
weave-os/router: route prompt to right model <50ms, cut costs 40-70%. Trend: agents pick model per task, không dùng GPT-4 cho mọi thứ.

**Local-first, offline-by-default**  
taOS, taosmd, anything-llm, nanobot. Trend: data stay on hardware you own. Cloud optional, không bắt buộc.

**Embedded AI on cheap hardware**  
RK3588 NPU ecosystem bùng nổ. RKLLM, RKNPU, mainline Linux kernel support. Agents run on Orange Pi ($30-80). Democratize AI - không cần A100.

**Agent OS & infrastructure**  
taOS, nouride: agents cần OS layer. Clustering, memory, chat, desktop, app store. Không chỉ chatbot đơn lẻ.

**Lazy coding philosophy**  
ponytail: best code is code never written. ECC: skills, instincts, memory. Agents evolve từ write-code sang optimize-work.

**Embodied AI**  
DuckBuddy: AI robot duck with life. Vision, speech, motion on-device. Trend: AI ra khỏi screen, vào physical world.

---

## 💬 Tâm điểm cộng đồng

**context-mode** (+1,274 stars hôm nay)  
99% fewer bytes in context. Sandbox + SQLite FTS5 search. Zero telemetry. Chạm đúng pain point: agents tốn token vì tool output.

**security-audit-skill** (+1,416 stars hôm nay)  
Cloudflare backing. Multi-phase audit, machine-readable findings. Dev community cần agents audit code, không chỉ write.

**ponytail** (+1,109 stars hôm nay)  
"Laziest senior dev" mindset. Viral vì messaging: best code is code never written. Phản ánh community fatigue với over-engineering.

**ARTEX** (+1,090 stars hôm nay)  
Autonomous pentest. Community fork (Autumn-27 → BaaRai). AGPL-3.0. Self-hosted. Trend: security automation.

**LangBot** (+927 stars hôm nay)  
AI agents in chats (Discord, Slack, WeChat, Telegram). Workflow/Agent/知识库. Multi-platform integration hot.

**taOS** (621 stars, 7 days)  
Self-hosted agent OS. Memory, chat, agents, files on your hardware. Offline by default. Auto-clustering across Orange Pi, gaming PC, Mac mini. Big vision: democratize agent infrastructure.

**worldmonitor** (+607 stars hôm nay)  
Real-time global intelligence dashboard + API + MCP server. Geopolitics, conflicts, markets. Use case: agents cần real-world context.

**gpui** (+649 stars hôm nay)  
GPU-accelerated Rust UI framework. Immediate + retained modes. Zed Industries backing. Dev tooling infrastructure.

**rcdl** (78 stars, 7 days)  
RKNPU AI framework for RK3588. C++17 + Python. Vision + speech on NPU, zero-copy pipelines. Production-ready embedded AI stack.

**charsiu** (13 stars, 7 days)  
Open LLM runtime for RK3588 NPU on mainline Linux (rocket driver). Also Windows on Arm. Trend: edge AI without vendor lock-in.

---

**Kết luận**: Community đang giải quyết 3 problems lớn:
1. **Context efficiency** - agents chết vì token limits
2. **Local-first** - data sovereignty, offline capability  
3. **Edge AI** - run on cheap hardware (RK3588, Orange Pi)

Trend xa hơn: agents evolve từ chatbots sang OS, từ cloud sang homelab, từ GPU sang NPU.

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*