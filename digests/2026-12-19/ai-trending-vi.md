# Xu hướng AI Mã nguồn mở 2026-12-19

> Nguồn: GitHub Trending + GitHub Search API | Thời gian tạo: 2026-12-19 02:00 UTC

---

# Báo cáo xu hướng AI mã nguồn mở - 2026-12-19

## 🌟 Tóm tắt hôm nay

**Làn sóng mới: "Agent Harness" thống trị**

Ngày hôm nay chứng kiến sự bùng nổ của category mới: **agent harness** - hạ tầng và skills framework cho coding agents. Không phải agents tự trị, mà là các tools, skills, context systems giúp developers làm việc hiệu quả hơn với Claude Code, Cursor, Codex, Gemini CLI.

**Ba trụ cột:**
- Agent harness & skills (8+ repos trending)
- Edge AI trên RK3588 (niche nhưng sôi động)
- RAG infrastructure (đang chuyển sang "agent-native")

## 📊 Top repos theo chiều

### 🤖 AI Agents

**Trending:**
1. **NousResearch/hermes-agent** ⭐274k - Agent grows with you
2. **career-ops-hq/career-ops** ⭐89k - AI job search agent, CV scoring, resume tailoring
3. **HKUDS/nanobot** ⭐51k - Lightweight open-source personal agent
4. **zhayujie/CowAgent** ⭐48k - Open personal AI + Agent Harness, self-evolves
5. **siyuan-note/siyuan** ⭐48k - Knowledge workspace: humans + AI agents collaborate

**Multi-agent emerging:** Career-ops, nanobot cho real-world use cases thay vì demo.

### 🔧 AI Infrastructure (Agent Harness chiếm sóng)

**GitHub Trending:**
1. **mattpocock/skills** +1,243 - Skills from `.agents` directory
2. **google-gemini/gemini-skills** +718 - Skills for Gemini API/SDK
3. **obra/superpowers** +712 - Agentic skills framework
4. **shanraisshan/claude-code-best-practice** +1,184 - Vibe coding → agentic engineering

**GitHub Search:**
1. **affaan-m/ECC** ⭐325k - Agent harness performance optimization
2. **thedotmack/claude-mem** ⭐123k - Persistent context across sessions
3. **headroomlabs-ai/headroom** ⭐82k - Compress tool outputs before LLM (20-95% less tokens)
4. **JuliusBrussee/caveman** ⭐128k - Shorter answers, smaller output for agents

**Pattern:** Infrastructure shift. Không build agent mới, mà optimize agent workflow. Compression, context management, skills library.

### 🧠 Models & Training

Vắng bóng trong trending. User quan tâm agent harness hơn model weights.

### 📦 AI Applications

**Vertical products:**
1. **hugohe3/ppt-master** ⭐86k - AI → native PowerPoint (shapes, transitions, animations)
2. **ZhuLinsen/daily_stock_analysis** ⭐78k - LLM-driven multi-market stock analysis
3. **ccch1mneyyy/dsh-Go** ⭐64k - DeepSeek Harness on mobile, remote control PC
4. **bojieli/ai-agent-book** ⭐62k - Chinese book: AI Agent design & engineering

**Trend:** Domain-specific agents (stock, PPT) + DeepSeek ecosystem.

### 🔍 RAG & Knowledge

**Infrastructure → Agent-native:**
1. **Graphify-Labs/graphify** ⭐162k - Codebase → queryable knowledge graph, skill for agents
2. **infiniflow/ragflow** ⭐96k - "Agent-native database" (RAG engine → context infrastructure)
3. **unclecode/crawl4ai** ⭐89k - Web scraping API for agents
4. **mem0ai/mem0** ⭐71k - Memory layer for agents, persistent context

**Pattern shift:** RAG không phục vụ chatbot nữa, mà phục vụ agents. Knowledge graph, persistent memory, web extraction.

### 🔌 Embedded AI (Edge AI trên RK3588)

**RKNPU2:**
1. **happyme531/open_rknpu2_lm_infer** ⭐165 - Fully open LLM inference for RK3588 NPU
2. **ruisv/rcdl** ⭐82 - RKNPU AI framework (vision, speech, zero-copy)
3. **happyme531/rknpu2_matmul_open** ⭐41 - Matrix multiplication kernels (FlashInfer-like)
4. **gahingwoo/linux-rockchip-npu** ⭐23 - Rockchip NPU on mainline Linux

**RKLLM:**
1. **kyshipit/eai-rk3588** ⭐20 - Multi-threaded pipeline, RKNN + RKLLM
2. **chendi-Shi/nayeli-companion** ⭐0 - Edge companion LLM, LoRA deploy
3. **yi-gua-ji/dayu210-edgein-npu** ⭐0 - EdgeIn-Omni-2B on RK3588

**Orange Pi ecosystem:**
1. **nouverse/nouride** ⭐134 - Multi-agent AI engine for mini devices
2. **Animan-AI/DuckBuddy** ⭐111 - Embodied AI robot duck (Orange Pi Zero 3W)
3. **jaylfc/taosmd** ⭐88 - Local-first AI memory, 8GB+ RAM

**Insight:** Community tự xây open runtime cho RK3588 NPU. Mainline Linux support đang phát triển. Orange Pi = homelab AI platform.

## 🔥 Phân tích tín hiệu xu hướng

### 1. **Agent Harness Era**
Không build agent nữa. Build infrastructure cho agent workflow:
- Skills libraries (mattpocock, google-gemini, obra)
- Context compression (headroom: 60-95% less tokens)
- Persistent memory (claude-mem, mem0)
- Knowledge graphs (graphify)

**Why now?** Claude Code, Cursor, Codex đủ mạnh. Bottleneck = context window, tool output size, lack of memory.

### 2. **RAG → "Agent-native Database"**
RAGFlow gọi mình "agent-native database". Pattern:
- RAG không phải retrieval system nữa
- Context infrastructure cho agents
- Knowledge graph > vector store

### 3. **DeepSeek Ecosystem Growing**
- dsh-Go (DeepSeek Harness on mobile)
- ollama support Inkling, Kimi, GLM, MiniMax, DeepSeek

Chinese LLM ecosystem đang tích hợp vào agent tools.

### 4. **Edge AI Industrialization (RK3588)**
Từ hobby projects → production systems:
- Mainline Linux support
- Open RKLLM runtime
- Multi-modal on NPU (vision + audio)
- Homelab multi-agent systems (nouride)

**Cost driver:** RK3588 boards < $200, 8GB+ RAM, 6 TOPS NPU.

### 5. **Embodied AI on Mini Devices**
DuckBuddy (robot duck, Orange Pi Zero 3W) = signal. Embodied AI không cần data center. Consumer hardware đủ.

## 👥 Tâm điểm cộng đồng

### Top momentum (stars today):

1. **mattpocock/skills** (+1,243) - Matt Pocock share `.agents` directory → instant community adoption
2. **shanraisshan/claude-code-best-practice** (+1,184) - "Vibe coding → agentic engineering" resonate
3. **openai/plugins** (+1,136) - OpenAI plugins back?

### Category winners:

**Agent Harness:**
- **ECC** (affaan-m): 325k stars, optimization system
- **claude-mem** (thedotmack): 123k, persistent context
- **caveman** (JuliusBrussee): 128k, token compression

**Edge AI:**
- **open_rknpu2_lm_infer**: First fully open LLM inference for RK3588
- **DuckBuddy**: Embodied AI meets Orange Pi

**RAG Infrastructure:**
- **Graphify**: 162k, knowledge graph skill cho agents
- **ragflow**: 96k, "agent-native database"

### Emerging:

**Career AI:** career-ops (89k) = vertical agent. CV scoring, resume tailoring, job tracking. Real productivity.

**Homelab AI:** nouride (134) + taosmd (88) = local-first multi-agent systems. Privacy-first, offline-capable.

---

**Insight cuối:** 2026 không phải năm model mới, mà năm **agent tooling**. Community đang build Lego bricks cho agent workflow. Edge AI đang industrialize. Local-first đang comeback.

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*