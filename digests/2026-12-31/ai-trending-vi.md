# Xu hướng AI Mã nguồn mở 2026-12-31

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-31 02:00 UTC

---

# Báo cáo xu hướng AI mã nguồn mở - 31/12/2026

## 1. Tóm tắt hôm nay

**Agent infrastructure ngày cuối năm đạt peak adoption**. Hai xu hướng song song:

1. **Agent tooling ecosystem bùng nổ** - plugins, skills, MCP servers thống trị trending
2. **Edge AI + embedded NPU tăng tốc** - Rockchip NPU driver mainline, Windows on Arm NPU support

Keyword nổi bật: "agent", "skills", "MCP", "NPU", "RKLLM"

## 2. Top repos theo chiều

### 🤖 AI Agents

**cursor/plugins** ⭐ +2.5k
- Cursor plugin spec chính thức. Standard đầu tiên cho agent extensibility

**BitterSecurity/Decepticon** ⭐ +2k
- Autonomous red team agent. Offensive security automation

**thisnick/agent-wechat** ⭐ +1k
- WeChat agent integration. Paused nhưng vẫn trending

**NousResearch/hermes-agent** ⭐ +776 / 278k total
- "Agent that grows with you". Learning agent framework

**obra/superpowers** ⭐ +541
- Agentic skills framework từ tác giả Keyboardio

### 🔧 AI Infrastructure

**mattpocock/skills** ⭐ +1.7k
- Skills collection từ Matt Pocock. Real engineer toolkit

**pbakaus/impeccable** ⭐ +1k (Rust)
- Design vocabulary cho coding agents. Quality control layer

**0x0funky/agent-sprite-forge** ⭐ +2.3k (Python)
- 2D game asset generation. Agents tạo sprites, maps, playable games

**infiniflow/ragflow** ⭐ +635 / 97k total (Go)
- RAG engine → context infrastructure. Agent-native database

**firecrawl/firecrawl** ⭐ +515 / 226k total (TypeScript)
- Knowledge infrastructure. Web + Alexandria library

**opendatalab/MinerU** ⭐ +403 (Python)
- Document → LLM-ready markdown/JSON. PDF parsing cho agents

**yushui2022/Moltskin-Browser** ⭐ +520 (Python)
- Anti-detect browser trên Chromium. Isolated profiles cho AI agents (Claude, GPT, MCP)

**coreyhaines31/marketingskills** ⭐ +313 (JavaScript)
- Marketing skills: CRO, copywriting, SEO, analytics

### 🧠 Models & Training

**OpenBMB/VoxCPM** ⭐ +495 (Python)
- VoxCPM2: Tokenizer-free TTS. Multilingual, voice cloning

### 📦 AI Applications

**togg53192-cmd/jailbreaks** ⭐ +1.2k
- Jailbreak collection. Controversial nhưng trending

### 🔍 RAG & Knowledge

**Graphify-Labs/graphify** ⭐ 167k (Python)
- Codebase → knowledge graph. Deterministic AST parsing, no vector store

**thedotmack/claude-mem** ⭐ 125k (TypeScript)
- Persistent context across sessions. AI-compressed memory injection

**headroomlabs-ai/headroom** ⭐ 83k (Python)
- Output compression. 20% fewer tokens (code), 60-95% (JSON)

**mem0ai/mem0** ⭐ 71k (Python)
- Memory layer cho agents. Drop-in infrastructure

### 🔌 Embedded AI

#### Orange Pi / Edge devices

**jaylfc/taOS** ⭐ 639 (Python)
- Self-hosted agent OS. Offline-first, auto-clustering trên Pi/Mac/gaming PC

**nouverse/nouride** ⭐ 141 (TypeScript)
- Multi-agent engine trên mini devices (Android, Pi, NUC)

**Animan-AI/DuckBuddy** ⭐ 116 (Rust)
- 25cm robot vịt. Orange Pi Zero 3W, 15 servos, offline speech

**jaylfc/taosmd** ⭐ 91 (Python)
- Local-first AI memory. 8GB RAM min, offline knowledge graph

#### RKLLM / RK3588 NPU

**gahingwoo/charsiu** ⭐ 26 (C)
- **BREAKTHROUGH**: Open LLM runtime trên Rockchip NPU. Chạy GGUF (Qwen, Llama) trên mainline Linux + Windows on Arm, **không cần RKLLM vendor SDK**

**camthink-ai/NeoMind** ⭐ 72 (Rust)
- Edge AI platform trong single binary. Embedded MQTT, llama.cpp, RKNN agents

**Hanzo-Huang/rk-home-assistant-voice** ⭐ 25 (Python)
- RK3576 Home Assistant voice stack. NPU Whisper + Piper + RKLLM

**kyshipit/eai-rk3588** ⭐ 16 (C)
- RK3588 edge inference platform. Multi-threaded RKNN/RKLLM pipeline

#### RKNPU Mainline drivers

**gregordinary/rockchip-npu-notes** ⭐ 35 (Shell)
- RK3588 NPU hardware reference. regcmd interface research

**gregordinary/ggml-rocket** ⭐ 30 (C++)
- ggml backend cho Rockchip NPU. llama.cpp/whisper.cpp prefill offload

**gregordinary/rocket-userspace** ⭐ 27 (C)
- Userspace driver trên mainline rocket DRM-accel. Matmul + on-NPU ops

**isac322/rkmon** ⭐ 18 (Go)
- Hardware monitor TUI. htop cho GPU/NPU/VPU/RGA

**gahingwoo/woa-rockchip** ⭐ 16 (C)
- **MAJOR**: Windows 11 on Arm drivers cho RK3588/3576. GPU, NPU, video, Wi-Fi với WinPE installer

**gahingwoo/woa-rockchip-npu** ⭐ 6 (C)
- **WORKING**: Windows NPU driver. Qwen3 0.6B @ 20 tok/s (RK3588), Llama 3.2 1B @ 16 tok/s (RK3576)

**gregordinary/tflite-rocket** ⭐ 8 (C++)
- TFLite delegate cho RK3588 NPU detection

**maofaxxx/rknpu-ops** ⭐ 10 (C++)
- Op library: GEMM, convolution, LSTM trên RK3562/3588

## 3. Phân tích tín hiệu xu hướng

### Tín hiệu mạnh

**Agent Skills standardization**
- Cursor plugins spec chính thức
- Matt Pocock, obra publish skills từ `.agents` dir
- Marketing skills (Corey), impeccable (design vocabulary) → vertical skill libraries

**MCP (Model Context Protocol) adoption tăng tốc**
- Moltskin Browser: MCP-aware anti-detect browser
- claude-mem: persistent context injection
- Multiple repos mention MCP compatibility

**Edge AI NPU breakthrough**
- **charsiu**: mở khóa GGUF trên Rockchip NPU không cần vendor SDK
- **woa-rockchip-npu**: Windows driver hoạt động với charsiu
- Mainline Linux rocket driver ecosystem (ggml-rocket, tflite-rocket, rocket-userspace)
- Rockchip NPU đang thoát khỏi vendor lock-in

**Agent memory infrastructure**
- claude-mem (125k ⭐), mem0 (71k), taosmd (91)
- Persistent context, compression, knowledge graphs
- Offline-first, self-hosted

**Agent-native databases**
- ragflow: RAG engine → context infrastructure
- Graphify: codebase → graph without vector store
- Trend: beyond vector search, toward structured knowledge

### Tín hiệu yếu hơn

**Jailbreaks trending** - controversial, có thể short-lived

**Security agents** - Decepticon (red team) nhưng chưa thấy defensive agent tương ứng

**Browser automation cho agents** - Moltskin Browser niche nhưng có use case rõ

## 4. Tâm điểm cộng đồng

### Chủ đề hot

1. **Agent Skills marketplace đang hình thành**
   - Cursor official plugins
   - Community skills từ Matt Pocock, obra
   - Vertical skills (marketing, security, design)

2. **Rockchip NPU liberation**
   - Community reverse-engineer hardware (gregordinary/rockchip-npu-notes)
   - Open runtime (charsiu) thay thế vendor SDK
   - Windows on Arm support (woa-rockchip, woa-rockchip-npu)
   - Mainline Linux driver (rocket) với ecosystem (ggml, tflite, userspace libs)

3. **Self-hosted agent infrastructure**
   - taOS: offline-first agent OS
   - NeoMind: single-binary edge platform
   - Trend: privacy, local-first, no cloud dependency

4. **Agent memory persistence**
   - claude-mem viral (125k ⭐)
   - Compression (headroom), knowledge graphs (Graphify)
   - Local memory (taosmd)

### Repo đáng chú ý

**charsiu + woa-rockchip-npu**: game changer cho embedded AI. Rockchip NPU giờ có:
- Open runtime không cần vendor SDK
- Windows on Arm support
- GGUF compatibility
- Performance: 16-20 tok/s cho 1B-2B models

**Graphify**: deterministic AST parsing thay vector store. Trend hướng structured knowledge.

**cursor/plugins**: standardization moment. Official spec định hình agent extensibility.

---

**Kết luận**: 31/12 đánh dấu consolidation của agent tooling ecosystem (skills, MCP, memory) + breakthrough trong embedded AI NPU (Rockchip mainline + Windows support). 2027 sẽ thấy agent infrastructure mature hơn và edge AI NPU adoption rộng hơn.

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*