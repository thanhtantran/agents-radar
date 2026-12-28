# Xu hướng AI Mã nguồn mở 2026-12-28

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-28 02:00 UTC

---

# Báo cáo Xu hướng AI Mã nguồn mở - 28/12/2026

## 1. Tóm tắt hôm nay

**Agent infrastructure tăng tốc mạnh** — 7/10 trending repos xây công cụ cho agent (MCP skills, context mem, web scraping). Python chiếm ưu thế tuyệt đối (8/13 trending).

**Embedded AI lặng lẽ bùng nổ** — 2 repos search top (rcdl 116⭐, NeoMind 72⭐) chạy LLM local trên Rockchip NPU. Trend chưa leo trending main nhưng volume search topic rkllm/rknpu spike.

**Agent skill ecosystem hình thành** — LinkedIn posting (675⭐), sprite gen (770⭐), news radar (1579⭐) đều package thành reusable skill. Shift từ monolithic agent → composable skill market.

## 2. Top repos theo chiều

### 🤖 AI Agents

**Trending:**
- **Panniantong/Agent-Reach** (+1913) — Web crawler cho agent. Twitter/Reddit/YouTube/GitHub/Bilibili/XiaoHongShu. Zero API fee.
- **0x0funky/agent-sprite-forge** (+770) — Gen 2D game art từ text. Character/move/map/playable browser game.
- **sergebulaev/linkedin-skills** (+675) — 12 Claude skills cho LinkedIn. Post gen, comment craft, feed analysis.
- **Thysrael/Horizon** (+1579) — AI news aggregator. Daily briefing EN+CN.

**Search (7d):**
- **NousResearch/hermes-agent** (276K⭐) — Agent grows with you.
- **Significant-Gravitas/AutoGPT** (188K⭐) — Team of AI experts research/content/sales/ops. Self-host or managed.
- **career-ops-hq/career-ops** (91K⭐) — Job search agent. CV scoring, ATS resume gen, interview prep. Runs in Claude Code/Codex.
- **mvanhorn/last30days-skill** (88K⭐) — Social search engine. Reddit/X/YouTube/TikTok/HN/Polymarket/15+ sources.
- **hugohe3/ppt-master** (87K⭐) — Doc → native PowerPoint. Shapes/transitions/animations/charts/narration.
- **ccch1mneyyy/dsh-Go** (81K⭐) — DeepSeek Harness agent in pocket. Mobile run + remote control desktop.
- **ZhuLinsen/daily_stock_analysis** (78K⭐) — Multi-market stock analysis. Multi-source quote/news/decision dashboard.
- **HKUDS/nanobot** (51K⭐) — Lightweight open-source personal agent.
- **zhayujie/CowAgent** (48K⭐) — Personal AI assistant. Task planning, tool execution, self-evolving memory.
- **walidboulanouar/freefall** (45K⭐) — OpenAI Skydive alternative. Voice + screen agent macOS.

### 🔧 AI Infrastructure

**Trending:**
- **yushui2022/Moltskin-Browser** (+227) — Anti-detect fingerprint browser. Patched Chromium. Isolated profiles/proxies cho AI agent.
- **google-gemini/demolab** (+504) — Skills/prompts/scripts build Gemini demos.
- **agegr/pi-web** (+200) — Web UI cho pi coding agent.

**Search (7d):**
- **affaan-m/ECC** (330K⭐) — Agent harness perf optimization. Skills/instincts/memory/security cho Claude Code/Codex/Cursor.
- **ollama/ollama** (191K⭐) — Run Inkling/Kimi/GLM/MiniMax/DeepSeek/gpt-oss/Qwen/Gemma local.
- **huggingface/transformers** (170K⭐) — Model framework text/vision/audio/multimodal.
- **Graphify-Labs/graphify** (165K⭐) — Codebase → queryable knowledge graph. AST parsing, no vector store.
- **langgenius/dify** (163K⭐) — Agentic workflow/RAG builder. Cloud/VPC/self-hosted.
- **open-webui/open-webui** (162K⭐) — UI cho Ollama/OpenAI API.
- **lusor-ai/lusor** (58⭐) — Agent on mobile. Cloud iPhone/Android at scale.

### 🧠 Models & Training

**Trending:**
- **openai/whisper** (+204) — Robust speech recognition via large-scale weak supervision.

**Search (7d):**
- **NVIDIA/warp** (230⭐) — Python framework GPU-accelerated simulation/robotics/ML.

### 📦 AI Applications

**Trending:**
- **HeyPuter/everything** (+1529) — Rebuild world's software from scratch. Open source.

### 🔍 RAG & Knowledge

**Trending:**
- **opendatalab/MinerU** (+963) — PDF/Office → LLM-ready markdown/JSON cho agent workflow.

**Search (7d):**
- **Shubhamsaboo/awesome-llm-apps** (149K⭐) — 100+ AI agents, skills, RAG apps. Free open source.
- **thedotmack/claude-mem** (124K⭐) — Persistent context cross sessions. AI compression. Inject relevant context future sessions.
- **infiniflow/ragflow** (95K⭐) — Agent-native database. RAG engine → context infrastructure.
- **unclecode/crawl4ai** (89K⭐) — Hosted web scraping/extraction/search API cho AI agent. Free key 1K credits/mo. Apache-2.0 self-host.
- **headroomlabs-ai/headroom** (82K⭐) — Compress tool output/logs/files/RAG chunks trước LLM. 20% fewer tokens coding, 60-95% fewer JSON.
- **Mintplex-Labs/anything-llm** (69K⭐) — Stop renting intelligence. Local-first agent.
- **HKUDS/DeepTutor** (69K⭐) — Lifelong personalized tutoring.
- **run-llama/llama_index** (53K⭐) — Document processing platform AI.
- **LibreChat-AI/LibreChat** (48K⭐) — Self-hosted AI platform. OpenAI/Claude/Gemini/DeepSeek/local. Agents/MCP/skills/artifacts/code interpreter.
- **milvus-io/milvus** (46K⭐) — Cloud-native vector DB cho vector ANN search.
- **firecrawl/firecrawl** (224K⭐) — Knowledge infra make agent smarter. Connect web + Alexandria library.
- **f/prompts.chat** (181K⭐) — Share/discover prompts. Self-host private.
- **siyuan-note/siyuan** (47K⭐) — Privacy-first self-hosted knowledge workspace. Human + AI agent collaborate.

### 🔌 Embedded AI

**Search topic rkllm:**
- **ruisv/rcdl** (116⭐) — Real-time compute deep learning. AI framework RK3588/RK3576/RK356x NPU. Vision/speech/LLM on NPU (Qwen3.5 chat/images/tool calls; PaddleOCR-VL doc parsing). Own NPU compiler/runtime.
- **camthink-ai/NeoMind** (72⭐) — Single-binary Rust edge AI/IoT. 100% offline. MQTT broker, time-series store, local LLM agents (llama.cpp, Jetson, Rockchip RKNN).
- **gahingwoo/charsiu** (25⭐) — Open LLM runtime RK3566/3568/3576/3588 NPU mainline Linux via rocket driver. Windows Arm woa-rk3576-npu.
- **kyshipit/eai-rk3588** (16⭐) — Extensible RK3588 edge inference. Multi-threaded pipeline, RKNN adapters, RKLLM chat.
- **datakurre/rkllm-toolkit-cli** (2⭐) — CLI convert Huggingface/GGUF → rkllm format cho Rockchip NPU.
- **Hanzo-Huang/rkllm3-docker** (1⭐) — Run/package RKNN3 LLM cho RK1820/1828 Docker.

**Search topic rknpu:**
- **jaylfc/taOS** (640⭐) — Self-hosted agent OS. Memory/chat/agents/files on owned hardware. Offline default, cloud choice. Auto-clustering Orange/Raspberry Pi, Mac mini, gaming PC.
- **happyme531/open_rknpu2_lm_infer** (176⭐) — Fully open-source high-perf LLM inference engine RK3588 NPU.
- **gahingwoo/linux-rockchip-npu** (31⭐) — Rockchip NPU (RK3566/3568/3576/3588) mainline Linux. Rocket driver bring-up.
- **gregordinary/ggml-rocket** (30⭐) — Drop-in ggml backend Rockchip NPU. Offload llama.cpp/whisper.cpp prefill RK3588 NPU.
- **maofaxxx/rknpu-ops** (10⭐) — Operator lib Rockchip NPU. GEMM/convolution/LSTM RK3562/3588.
- **gregordinary/tflite-rocket** (8⭐) — TensorFlow Lite external delegate NPU-accelerated detection RK3588.
- **gahingwoo/woa-rockchip-npu** (6⭐) — Windows NPU driver Rockchip SoC (RK3576; RK3588 progress). Llama 3.2 1B 14-16 tok/s.
- **RayTuu/rk-raynpu** (5⭐) — Lightweight C++ CPU+NPU inference runtime Qwen3.5-0.8B RK3588.
- **MidG971/rk3568-npu-rocket-port** (3⭐) — RK3568 NPU mainline Linux (rocket accel driver + Mesa Teflon).

**Search topic orangepi:**
- **MichaIng/DietPi** (6.5K⭐) — Lightweight OS single-board computer.
- **orangepi-xunlong/orangepi-build** (1.2K⭐) — Orange Pi build H2+/H3/H5/H6/H616/RK3328/3399/3588.
- **Iman/caspian** (187⭐) — Anti-DPI Wi-Fi gateway Windows/macOS/Linux/Pi. VLESS/VMess/Trojan/SS/Hysteria/WireGuard/Tor.
- **nouverse/nouride** (139⭐) — Lightweight multi-agent AI engine single daemon. Homelab-friendly mini devices (Android/Pi/Orange Pi/NUC).
- **Animan-AI/DuckBuddy** (116⭐) — 25cm open-source bipedal robot duck. Orange Pi Zero 3W drive 15 servos. Dual-mic direction/offline speech/bionic behavior.
- **jaylfc/taosmd** (90⭐) — Local-first AI memory. Offline 8GB+ RAM (SBC/mini PC/laptop). Zero-loss verbatim archive, knowledge graph, hybrid retrieval.
- **joakimeriksson/sbc-emu** (25⭐) — Single-board computer emulator pure Rust. Pi 4/Orange Pi/Tinker Board/RISC-V. GPU emulated. Stock OS boot unmodified.

## 3. Phân tích tín hiệu xu hướng

**Agent skill marketplace forming** — Repos không còn ship full agent, ship reusable skill package (LinkedIn/sprite-gen/news-radar). Pattern tương tự VSCode extension ecosystem. Expect skill registries + package managers sớm.

**Context compression critical bottleneck** — Headroom (82K⭐) 20-95% token reduction. Claude-mem (124K⭐) persistent context. Tool output bloat giết agent performance → compression infra lên ngôi.

**Embedded AI đột phá silent** — RK3588 NPU chạy Qwen3.5 + tool calls + vision local (rcdl). Llama 3.2 1B 14-16 tok/s Windows Arm (woa-rockchip-npu). Edge inference không còn toy demo, production-ready.

**Knowledge graph > vector search** — Graphify (165K⭐) AST parsing deterministic, no vector store. Trend pivot từ embedding-based retrieval → structural reasoning.

**Anti-cloud movement accelerating** — taOS (640⭐) auto-cluster homelab hardware. taosmd (90⭐) local-first memory. Moltskin-Browser (227⭐) isolated agent profiles. Privacy + ownership beat convenience.

**Mobile agent infrastructure gap** — Lusor (58⭐) cloud iPhone/Android provision. dsh-Go (81K⭐) mobile run + desktop control. Mobile-first agent tooling pre-explosion stage.

## 4. Tâm điểm cộng đồng

**Agent-Reach (1913⭐/day)** — Solve web scraping zero-cost cho agent. Twitter/Reddit/YouTube/GitHub/Bilibili/XiaoHongShu unified CLI. Killer cho research agent.

**ECC (330K⭐)** — Agent harness perf optimization platform. Signals agent dev shifting từ prompt engineering → systems engineering (memory/security/instincts).

**Graphify (165K⭐)** — Codebase → knowledge graph no vectors. Deterministic AST parsing mọi edge explained. Bet against embedding-only retrieval.

**rcdl (116⭐) + open_rknpu2_lm_infer (176⭐)** — Full open-source NPU inference stack RK3588. Qwen3.5 tool calls + vision on-device. Desktop-class inference sub-$100 hardware cuối cùng real.

**career-ops (91K⭐)** — Job search agent local in Claude Code. Score job/tailor resume/prep interview/track application. Vertical agent bắt đầu ship production.

**Trend macro:** Agent infrastructure mature fast (harness/memory/skills). Embedded AI production-ready. Local-first + privacy-first beat cloud. Skill composability next battleground.

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*