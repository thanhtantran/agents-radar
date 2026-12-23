# Xu hướng AI Mã nguồn mở 2026-12-23

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-23 02:00 UTC

---

# Báo cáo xu hướng AI mã nguồn mở - 2026-12-23

## Tóm tắt hôm nay

**Agent infrastructure chín muồi, edge AI bùng nổ, skill ecosystems mọc lên**. AI agents chuyển từ demo sang tooling production: harness frameworks, skill catalogs, MCP protocols. Edge inference lên Rockchip NPU (RKLLM, RKNPU2 mainline drivers, Windows port). RAG/knowledge infrastructure đậm đặc. Vertical agents (trading, tutoring, job search, design) chạy real workloads.

---

## Top repos theo chiều

### 🤖 AI Agents

**NVIDIA/NOCA** (+2518⭐) — Computer-use agent + CLI cho desktop/browser/terminal workflows trên isolated machines. NVIDIA bet vào agentic desktop automation.

**NousResearch/hermes-agent** (275K⭐) — Agent grows with you. Lâu đời, top sao, still trending → mature agent framework.

**zhayujie/CowAgent** (48K⭐) — Personal AI assistant với planning, tool execution, self-evolution, memory. Lightweight, extensible, one-line install. Multi-agent/model/channel.

**HKUDS/nanobot** (51K⭐) — Lightweight open-source personal agent. Minimalist approach.

**HKUDS/Vibe-Trading** (+838⭐, 42K⭐ total) — Personal trading agent. Vertical agent cho finance.

**TauricResearch/TradingAgents** (127K⭐) — Agentic finance research framework. Academic + production crossover.

**nouverse/nouride** (138⭐) — Multi-agent AI engine single daemon, homelab-friendly. Chạy trên Android phone, Pi, NUC. Edge agent runtime.

### 🔧 AI Infrastructure

**affaan-m/ECC** (327K⭐) — Agent harness performance optimization: skills, memory, security cho Claude Code, Codex, Cursor. Performance layer cho agent ecosystems.

**sickn33/agentic-awesome-skills** (+828⭐) — 3,913+ reusable agent skills cho Claude/Codex/Cursor/Gemini. Catalog + local discovery + agent-owned selection. Skill infrastructure chín.

**google/skills** (+117⭐) — Google product agent skills. Big Tech publishing agent skills → ecosystem move.

**MengTo/Skills** (+920⭐) — Designer-focused agent skills for DesignCode courses. Vertical skill packs.

**nextlevelbuilder/ui-ux-pro-max-skill** (+432⭐) — Design intelligence skill cho professional UI/UX. Design automation.

**Jakubantalik/transitions.dev** (+127⭐) — UI motion agent + transition library. Motion design as skill.

**1jehuang/jcode** (+338⭐) — Rust agent harness cho heavy multi-agent workflows. Performance-critical harness.

**earendil-works/pi** (+321⭐) — Agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI. Comprehensive tooling.

**JuliusBrussee/caveman** (128K⭐) — Token compression skill + local proxy. Shorter answers, smaller tool output. Efficiency optimization.

**headroomlabs-ai/headroom** (82K⭐) — Compress tool output/logs/RAG trước khi vào LLM. 20% token reduction coding agents, 60-95% JSON. Library, proxy, MCP server.

**thedotmack/claude-mem** (124K⭐) — Persistent context across sessions. Compress sessions, inject relevant context. Works với mọi agent.

**kalil0321/reverse-api-engineer** (+324⭐) — Reverse engineer websites → typed API client. Tool cho agent-driven API exploration.

**alibaba/open-code-review** (+63⭐) — Hybrid code review: deterministic pipelines + LLM agent. Line-level comments, multi-language ruleset (NPE, thread-safety, XSS, SQL injection). Battle-tested at Alibaba scale.

**NVIDIA/garak** (+1025⭐) — LLM vulnerability scanner. Security tooling cho LLM production.

### 🧠 Models & Training

**ollama/ollama** (191K⭐) — Run Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma. Local model runtime đầu ngành.

**huggingface/transformers** (170K⭐) — Model-definition framework. Still foundation.

### 📦 AI Applications

**career-ops-hq/career-ops** (90K⭐) — AI job search agent + job finder. Scores jobs 1-5 vs CV, ATS resume/cover letter, interview prep, tracking. Real vertical agent.

**hugohe3/ppt-master** (86K⭐) — Document/topic → PowerPoint với native shapes, transitions, animations, charts, audio narration. Office automation agent.

**ZhuLinsen/daily_stock_analysis** (79K⭐) — LLM multi-market stock analysis: multi-source data, real-time news, decision dashboard, auto notifications. Zero-cost scheduled runs. Production trading tool.

**ccch1mneyyy/dsh-Go** (70K⭐) — DeepSeek Harness trong mobile app, điều khiển remote máy tính. Agent on the go.

**Leonxlnx/cinetic** (+1949⭐) — Cinematic launch films từ code, directed by coding agent. Creative automation.

**harry0703/MoneyPrinterTurbo** (150K⭐) — AI workflow tạo short video HD từ topic/keyword. Content automation mature.

**fastrepl/anarlog** (+802⭐) — Local-first AI notepad cho private meetings. Bot-free, local SQLite, BYOK. Privacy-first note-taking.

**jaylfc/taOS** (634⭐) — Self-hosted agent OS. Memory, chat, agents, files on owned hardware. Offline default, cloud choice. Web desktop + app store + auto-clustering (Pi, Mac mini, gaming PC).

### 🔍 RAG & Knowledge

**Graphify-Labs/graphify** (164K⭐) — Codebase + docs + SQL schemas + PDFs → queryable knowledge graph. /graphify skill cho agents. Deterministic AST parsing, no vector store. Code-first knowledge.

**open-webui/open-webui** (162K⭐) — User-friendly AI interface (Ollama, OpenAI API). UI layer still essential.

**langchain-ai/langchain** (151K⭐) — Agent engineering platform. Foundation framework.

**Shubhamsaboo/awesome-llm-apps** (149K⭐) — 100+ AI agents, skills, RAG apps. Community catalog.

**infiniflow/ragflow** (96K⭐) — Agent-native database, RAG engine → context infrastructure. RAG infrastructure maturing.

**unclecode/crawl4ai** (89K⭐) — Web scraping/extraction/search API cho agents. Hosted + self-host. Web knowledge layer.

**Mintplex-Labs/anything-llm** (70K⭐) — Local-first agent experience. Own intelligence, don't rent.

**HKUDS/DeepTutor** (69K⭐) — Lifelong personalized tutoring. Vertical agent cho education.

**Panniantong/Agent-Reach** (123K⭐) — Agent eyes cho internet. Read/search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu. Zero API fees. Web perception layer.

**siyuan-note/siyuan** (48K⭐) — Privacy-first knowledge workspace cho humans + agents. Human-agent collaboration workspace.

### 🔌 Embedded AI

**deepseek-ai/3FS** (+568⭐) — Distributed file system cho AI training/inference workloads. Infrastructure cho large-scale training.

**google/GNM** (+2312⭐) — Ecosystem of parametric human models + perception stacks. GNM Head. Human modeling + AI.

**ruisv/rcdl** (92⭐) — RKNPU AI framework cho RK3588/RK3576/RK356x. Vision, speech, LLMs trên NPU (Qwen3.5 chat/images/tool calls; PaddleOCR-VL). Own NPU compiler + runtime, RGA preprocessing, MPP codecs, zero-copy. Production-grade RK3588 framework.

**happyme531/open_rknpu2_lm_infer** (173⭐) — Fully open-source, high-performance LLM inference cho RK3588 NPU. Open alternative cho RKLLM.

**happyme531/rknpu2_matmul_open** (45⭐) — Matrix multiplication + LLM serving kernels cho RK3588 RKNPU2. FlashInfer for RKNPU2.

**gahingwoo/charsiu** (19⭐) — Open LLM runtime cho RK3566/3568/3576/3588 NPUs trên mainline Linux qua rocket driver. Windows Arm support qua woa-rk3576-npu. Cross-platform NPU runtime.

**gahingwoo/linux-rockchip-npu** (27⭐) — Rockchip NPU trên mainline Linux: rocket driver bring-up, patches, board logs. Mainline kernel effort.

**gahingwoo/woa-rockchip-npu** (5⭐) — Windows NPU driver cho Rockchip (RK3576; RK3588 progress). Charsiu trên Windows: Llama 3.2 1B ở 14-16 tokens/s. Windows Arm NPU.

**MidG971/rk3568-npu-rocket-port** (3⭐) — RK3568 NPU trên mainline Linux (rocket + Mesa Teflon). RFC v6 sent 2026-12-16. Downstream chip support.

**jaylfc/taosmd** (88⭐) — Local-first AI memory. Chạy offline trên 8GB+ RAM (SBC, mini PC). Zero-loss verbatim archive, knowledge graph, hybrid retrieval. Framework-agnostic, no cloud. Edge memory.

**MichaIng/DietPi** (6.5K⭐) — Lightweight OS cho SBC. Foundation cho edge AI.

---

## Phân tích tín hiệu xu hướng

**1. Agent harness + skill ecosystems thành layer riêng**  
Agent không còn chỉ là model + prompt. Harness frameworks (ECC, jcode, pi), skill catalogs (agentic-awesome-skills, google/skills, MengTo/Skills), memory persistence (claude-mem), compression (caveman, headroom) → independent tooling layer. Agents production-ready.

**2. Edge AI trên NPU phổ cập**  
Rockchip RK3588/RK3576 NPU: mainline Linux drivers (rocket), Windows Arm support, production frameworks (rcdl), open-source LLM inference (open_rknpu2_lm_infer). Llama 3.2 1B chạy 14-16 tokens/s. Edge inference không còn experimental. SBCs (Orange Pi, Raspberry Pi) become agent runtime.

**3. Vertical agents chiếm thị phần**  
Trading (Vibe-Trading, TradingAgents, daily_stock_analysis), job search (career-ops), tutoring (DeepTutor), design (ui-ux-pro-max-skill, transitions.dev), office automation (ppt-master). Agents chuyển từ horizontal tooling sang vertical solutions.

**4. Local-first + privacy-first architecture**  
taOS (self-hosted agent OS), taosmd (offline memory), anything-llm (own intelligence), siyuan (privacy-first workspace), anarlog (local SQLite). Pushback against cloud-only. Users want owned infrastructure.

**5. Knowledge infrastructure chín muồi**  
RAG không còn vector store naïve. Knowledge graphs (Graphify), agent-native databases (ragflow), web perception (Agent-Reach, crawl4ai), compression (headroom). Knowledge layer đủ chất lượng cho production.

**6. Big Tech publish agent skills**  
Google (google/skills), NVIDIA (NOCA, garak), Alibaba (open-code-review). Big Tech treating agents như platform. Ecosystem play.

**7. Cross-platform agent runtime**  
Mobile (dsh-Go), desktop (NOCA), edge (nouride, taOS), Windows Arm (woa-rockchip-npu). Agents chạy mọi nơi.

**8. Security + robustness tooling nổi**  
LLM vulnerability scanner (garak), code review với safety rulesets (open-code-review). Production demands security.

**9. Token efficiency optimization**  
Caveman, headroom compress tool output/logs/RAG. 20-60% token reduction. Cost + latency matter at scale.

**10. RKLLM + RKNPU2 community mạnh**  
8+ repos related to Rockchip NPU trong 7 ngày. Compiler (yyzou-pku/rknpu2c), device plugin Kubernetes (elct9620/rknpu-device-plugin), operator libraries (maofaxxx/rknpu-ops). Ecosystem đủ độ sâu.

---

## Tâm điểm cộng đồng

**NVIDIA/NOCA** (+2518⭐ 1 ngày) — NVIDIA entry vào agent tooling. Computer-use agent CLI. Big Tech signal.

**google/GNM** (+2312⭐) — Human modeling + perception. Research → production path.

**Leonxlnx/cinetic** (+1949⭐) — Creative automation. Cinematic content từ code.

**NVIDIA/garak** (+1025⭐) — LLM security scanner. Production safety.

**openhackai/OpenHack** (+1089⭐) — #1 open-source pentest harness. Security testing.

**sickn33/agentic-awesome-skills** (+828⭐) — 3,913+ skills. Skill catalog infrastructure.

**MengTo/Skills** (+920⭐) — Design-focused skills. Vertical skill expansion.

**Graphify-Labs/graphify** (164K⭐) — Code knowledge graphs. /graphify skill widely adopted.

**career-ops-hq/career-ops** (90K⭐) — Job search agent chạy real workloads. Vertical agent success.

**ruisv/rcdl** (92⭐) — Production RK3588 framework. Edge AI infrastructure.

**happyme531/open_rknpu2_lm_infer** (173⭐) — Open LLM inference cho RK3588. Community alternative.

**jaylfc/taOS** (634⭐) — Self-hosted agent OS. Local-first architecture.

Trend: **production-ready tooling** (harness, skills, security), **edge inference mature** (NPU drivers, frameworks), **vertical agents deployed** (trading, job search, design), **local-first infrastructure** (taOS, taosmd, anything-llm).

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*