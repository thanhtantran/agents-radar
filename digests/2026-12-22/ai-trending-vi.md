# Xu hướng AI Mã nguồn mở 2026-12-22

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-22 02:00 UTC

---

# Báo cáo xu hướng AI mã nguồn mở - 2026-12-22

## 1. Tóm tắt hôm nay

**Agent infrastructure chủ đạo**. 70% top repos trending tập trung vào agent frameworks, harness systems, context persistence. AI Agent đã vượt khỏi sandbox demo, giờ đây là production infra category.

**Local-first thành chủ đạo**. Memory systems (claude-mem, taosmd), knowledge infrastructure (knolo-core, Graphify), agent OS (taOS, nouride) đều ưu tiên offline-first, self-hosted. Zero-cloud-lock-in là selling point.

**NPU/Edge AI bùng nổ**. RK3588 ecosystem hoàn chỉnh: mainline Linux driver (rocket), LLM runtime (open_rknpu2_lm_infer, charsiu), speech models, Windows on Arm port. Embodied AI trên Orange Pi (DuckBuddy, nouride).

**Agent skills commoditized**. 3,899+ skills (agentic-awesome-skills), knowledge packing format (knolo-core), vertical agent apps (career-ops, ppt-master, Vibe-Trading). Agent productivity đo bằng skill catalog size.

## 2. Top repos theo chiều

### 🤖 **AI Agents**

**affaan-m/ECC** (+616 ⭐ today)  
Agent harness optimizer. Skills, instincts, memory, security. Cho Claude Code, Codex, Cursor. Performance tuning layer.

**NousResearch/hermes-agent** (275K ⭐)  
"Agent grows with you". Lifespan learning agent.

**thedotmack/claude-mem** (123K ⭐)  
Persistent context cross sessions. Captures agent actions, compresses với AI, injects future sessions. Universal: Claude Code, Codex, Gemini, Hermes.

**Significant-Gravitas/AutoGPT** (188K ⭐)  
Team AI experts research/content/sales/ops. Managed platform hoặc self-host.

**zhayujie/CowAgent** (48K ⭐)  
Open-source personal agent. Plans tasks, runs tools/skills, self-evolves memory/knowledge. Multi-agent, multi-model, one-line install.

**career-ops-hq/career-ops** (89K ⭐)  
AI job search agent. Millions jobs, scores 1-5 vs CV, tailors ATS resume/cover-letter, preps interviews. Runs local trong Claude Code/Codex.

**hugohe3/ppt-master** (86K ⭐)  
Docs/topics → native PowerPoint. Native shapes, transitions, animations, data-backed charts/tables, audio narration. Hugo He project.

### 🔧 **AI Infrastructure**

**sickn33/agentic-awesome-skills** (+753 ⭐ today)  
3,899+ reusable agent skills cho Claude Code, Codex, Cursor, Gemini CLI. AAS Core: local catalog discovery, agent-owned selection, plan preview.

**HiveForensics-AI/knolo-core** (+471 ⭐ today)  
Open framework agents share knowledge. Pack knowledge → portable Knowledge Image, pin by digest, mount locally over MCP, prove usage. Local-first, deterministic, no vector DB.

**Graphify-Labs/graphify** (163K ⭐)  
Codebase/docs/SQL/configs/PDFs → queryable knowledge graph. /graphify skill cho Claude Code, Cursor, Codex, Gemini CLI. Local deterministic AST parsing, every edge explained, no vector store.

**headroomlabs-ai/headroom** (82K ⭐)  
Compress tool outputs, logs, files, RAG chunks trước LLM. 20% fewer tokens coding agents, 60-95% fewer tokens JSON. Library, proxy, MCP server.

**1jehuang/jcode** (+442 ⭐ today)  
High-performance coding agent harness. Rust. Heavy multi-agent dev workflows.

**Leonxlnx/cinetic** (+1926 ⭐ today)  
Cinematic launch films, motion design từ code. Directed by coding agent.

### 🧠 **Models & Training**

**ollama/ollama** (190K ⭐)  
Local model runtime. Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma.

**huggingface/transformers** (170K ⭐)  
Model-definition framework. Text, vision, audio, multimodal. Inference + training.

**google/GNM** (+1839 ⭐ today)  
Open ecosystem parametric human models + perception stacks. Starting GNM Head.

### 📦 **AI Applications**

**jaylfc/taOS** (633 ⭐)  
Self-hosted AI agent OS. Memory, chat, agents, files stay on-prem hardware. Offline default, cloud choice. Offline AI memory (taOSmd), self-hosted group chat, web desktop + app store, auto-clustering consumer hardware (Orange/Raspberry Pi, Mac mini, gaming PC).

**nouverse/nouride** (137 ⭐)  
Lightweight high-capability multi-agent AI engine. Single daemon. Homelab-friendly. Mini devices/servers (Android Phone, Raspberry Pi, Orange Pi, NUC, LXC).

**siyuan-note/siyuan** (47K ⭐)  
Open-source privacy-first self-hosted knowledge workspace. Humans + AI agents collaborate.

**ZhuLinsen/daily_stock_analysis** (+137 ⭐ today, 78K total)  
LLM-driven multi-market stock analysis. Multi-source data, real-time news, decision dashboard, auto notifications, cost-free scheduled runs.

**HKUDS/Vibe-Trading** (+311 ⭐ today, 41K total)  
Personal trading agent.

**HKUDS/nanobot** (50K ⭐)  
Lightweight open-source personal agent.

**HKUDS/DeepTutor** (68K ⭐)  
Lifelong personalized tutoring.

**debpalash/VoiceStudio** (+1640 ⭐ today)  
Open-source fully-local ElevenLabs alternative. Voice cloning, design, video dubbing, dictation, transcription, audiobook 646 languages.

**fastrepl/anarlog** (+793 ⭐ today)  
Open-source local-first AI notepad private meetings. Bot-free, local SQLite, BYOK, native Rust/GPUI. Granola alternative.

### 🔍 **RAG & Knowledge**

**firecrawl/firecrawl** (222K ⭐)  
Knowledge infrastructure agents smarter. Connects agents web + Alexandria library.

**infiniflow/ragflow** (95K ⭐)  
Agent-native database. RAG engine → context infrastructure.

**Shubhamsaboo/awesome-llm-apps** (148K ⭐)  
100+ AI Agents, Agent Skills, RAG Apps. Free open source.

**unclecode/crawl4ai** (89K ⭐)  
Hosted web scraping/extraction/search API AI agents. Free API key, 1K credits/month. Open source: Apache-2.0 crawler, self-host available.

**mem0ai/mem0** (70K ⭐)  
Memory Layer AI Agents. Drop-in memory infrastructure. Context persists. Production-built.

**Mintplex-Labs/anything-llm** (69K ⭐)  
Stop renting intelligence. Own it. Powerful local-first agent experience.

**Panniantong/Agent-Reach** (122K ⭐)  
Give agent eyes see internet. Read/search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu. One CLI, zero API fees.

**bojieli/ai-agent-book** (61K ⭐)  
《深入理解 AI Agent：设计原理与工程实践》李博杰著. Full text, PDF, code.

**datawhalechina/hello-agents** (90K ⭐)  
《从零开始构建智能体》tutorial.

### 🔌 **Embedded AI**

**ruisv/rcdl** (87 ⭐)  
RKNPU AI framework RK3588/RK3576/RK356x. C++17 + Python. Vision, speech, LLMs on NPU (Qwen3.5 chat/images/tool-calls, PaddleOCR-VL). Own NPU compiler/runtime, RGA preprocessing, MPP codecs, zero-copy pipelines.

**happyme531/open_rknpu2_lm_infer** (167 ⭐)  
Fully open-source high-performance LLM inference RK3588 NPU.

**happyme531/rknpu2_matmul_open** (43 ⭐)  
Matrix multiplication + LLM serving kernels RK3588 RKNPU2. FlashInfer cho RKNPU2.

**gahingwoo/charsiu** (19 ⭐)  
Open LLM runtime Rockchip RK3566/3568/3576/3588 NPUs mainline Linux (rocket driver). Windows on Arm qua woa-rk3576-npu.

**gahingwoo/linux-rockchip-npu** (26 ⭐)  
Rockchip NPU (RK3566/3568, RK3576, RK3588) mainline Linux. Rocket driver bring-up, patches, board logs.

**gahingwoo/woa-rockchip-npu** (5 ⭐)  
Windows NPU driver Rockchip (RK3576; RK3588 progress; KMDF, IOMMU, both cores). Charsiu on Windows: Llama 3.2 1B 14-16 tokens/s.

**MidG971/rk3568-npu-rocket-port** (3 ⭐)  
RK3568 NPU mainline Linux (rocket accel driver + Mesa Teflon). RFC v6 sent 2026-12-16.

**soundadam/rk3588-speech-models** (0 ⭐)  
Production-verified RK3588 NPU speech packages (FireRedASR2-CTC, Qwen3-ASR-1.7B RKNN+RKLLM, SenseVoice, ERes2NetV2, Nemotron Diarization). Graph-rewrite exporters, silicon benchmarks.

**yi-gua-ji/dayu210-edgein-npu** (0 ⭐)  
EdgeIn-Omni-2B DAYU210/RK3588. Vision+audio encoders, Thinker on NPU qua RKLLM+RKNN, PC console.

**jaylfc/taosmd** (88 ⭐)  
Local-first AI memory. Offline any machine 8GB+ RAM (SBC, mini PC, laptop, workstation). Zero-loss verbatim archive, knowledge graph, hybrid retrieval. Framework-agnostic, no cloud.

**Animan-AI/DuckBuddy** (113 ⭐)  
Open-source embodied AI robot duck. Walks, hears, sees, life. Feetech servos + Orange Pi Zero 3W. Built on Pollen Robotics' Microduck (unofficial).

**joakimeriksson/sbc-emu** (25 ⭐)  
SBCs (Raspberry Pi 4, Orange Pi, Tinker Board, RISC-V) emulated pure Rust. Down to GPUs. Stock OS images boot unmodified, native + browser.

**deepseek-ai/3FS** (+396 ⭐ today)  
High-performance distributed file system AI training/inference workloads.

**openhackai/OpenHack** (+1134 ⭐ today)  
#1 Open Source Pentest Harness.

**NVIDIA/garak** (+678 ⭐ today)  
LLM vulnerability scanner.

**scenario-labs/skills** (+115 ⭐ today)  
Production-ready images/video/audio/3D từ any AI agent. Skills pick model, price before spend, keep characters/brands consistent qua Scenario MCP. Expert teams drive Blender, Maya, ZBrush, Unreal, Unity.

**MengTo/Skills** (+505 ⭐ today)  
Agent skills cho designers/builders dùng Codex, Claude, Cursor, AI coding agents. DesignCode courses.

## 3. Phân tích tín hiệu xu hướng

**Agent harness wars**. ECC, jcode, claude-mem cạnh tranh performance optimization layer. Skills/instincts/memory/security từ optional thành core infra. Framework consolidation wave đang đến.

**MCP adoption bùng nổ**. 7/15 trending repos mention MCP (Model Context Protocol). Knolo-core, Scenario skills, anarlog, agentic-awesome-skills dùng MCP standardize agent communication. Anthropic's protocol winning mindshare.

**NPU silicon commoditizing**. RK3588 ecosystem đủ chín production. Mainline Linux driver (rocket), Windows on Arm port, LLM runtime, speech models, full pipeline exporters. Embodied AI trên Orange Pi Zero 3W (DuckBuddy) chứng minh 8GB edge device đủ.

**Knowledge infrastructure decoupled**. Graphify (AST-based knowledge graph), knolo-core (portable Knowledge Images), Firecrawl (web knowledge), headroom (token compression) tách knowledge layer khỏi agent execution. Agent orchestrator chỉ còn decision logic.

**Skill catalogs thành competitive moat**. 3,899 skills (agentic-awesome-skills) vs vertical skill packs (Scenario's 3D/game, MengTo's design). Size + quality catalog quyết định agent capability ceiling. Reusability > custom code.

**Production-first tools**. Career-ops (job search), ppt-master (deck generation), Vibe-Trading (trading agent), daily_stock_analysis (stock analysis) không demo. Ship với safety gates, compliance checks, decision docs. Agent reliability expectations tăng.

**Compression war**. Headroom 60-95% token reduction JSON, 20% coding agents. Context window inflation forcing compression. Next battle: lossless vs lossy tradeoff.

**Edge vs cloud rebalancing**. TaOS, nouride, taosmd, anarlog ưu tiên offline-first. Cloud providers losing moat khi local hardware sufficient. Privacy + cost arguments winning consumer/SMB.

**Local-first infra maturing**. SQLite-backed (anarlog), deterministic (Graphify, knolo-core), zero-cloud-dependency (mem0, anything-llm) thành design requirement. Trust boundaries rõ ràng: local execution, selective sync.

## 4. Tâm điểm cộng đồng

**Career-ops** (#6 LLM search, 89K ⭐) hitting nerve. Job market automation taboo breaking. ATS-friendly resume tailoring + application tracking solving real pain. Claude Code/Codex compatibility lowering entry.

**Graphify** (#8 LLM search, 163K ⭐) solving codebase understanding bottleneck. AST parsing thay vì vector embeddings appealing determinism-focused devs. /graphify skill format spreading.

**RK3588 ecosystem** (10+ repos search results) proving edge AI viable. Mainline Linux driver (rocket) + Windows port removing vendor lock-in. Qwen3.5 tool calls on NPU breaking "edge = inference only" myth.

**Agent skill standardization** (agentic-awesome-skills #1 trending, +753 today) showing catalog > custom code. 3,899 skills critical mass. AAS Core's local discovery + agent-owned selection solving skill discovery.

**TaOS** (633 ⭐) bold vision: entire agent OS offline. Memory, chat, agents, files, desktop, app store auto-cluster consumer hardware. If works, kills cloud agent platforms for privacy-conscious users.

**Compression infrastructure** (headroom 82K ⭐) underestimated. Token budget constraints forcing architectural change. 60-95% JSON reduction enabling new RAG patterns. Next: lossless compression models.

**Embodied AI accessibility** (DuckBuddy 113 ⭐, Orange Pi Zero 3W) lowering hardware bar. $30 SBC + Feetech servos enabling hobbyist robotics. Pollen Robotics' Microduck design liberating form factor.

**Security focus shift**. NVIDIA/garak (#8 trending, +678 today) + OpenHack (#4 trending, +1134 today) showing LLM vulnerability scanning + pentest harness demand. Production deployment forcing adversarial testing.

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*