# Bản tin Hệ sinh thái Hermes Agent 2026-12-12

> Issues: 204 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-12 02:00 UTC

- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [OpenClaw](https://github.com/openclaw/openclaw)
- [NanoBot](https://github.com/HKUDS/nanobot)
- [Zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [NanoClaw](https://github.com/qwibitai/nanoclaw)
- [NullClaw](https://github.com/nullclaw/nullclaw)
- [IronClaw](https://github.com/nearai/ironclaw)
- [Qwen-Paw](https://github.com/agentscope-ai/QwenPaw)

---

## Phân tích sâu Hermes Agent

# Báo cáo Hermes Agent - 2026-12-12

## 🎯 Tóm tắt hôm nay

Phát hành patch v1.0.2 bổ sung builds desktop còn thiếu từ v1.0.1 (macOS, Windows, Linux AppImage). Hoạt động chính tập trung fix bugs desktop/gateway: performance render, wake-word, session handling, và file operations trên Windows.

## 📦 Releases

**v1.0.2** (2026-12-11)
- Patch release bổ sung desktop builds: macOS (.dmg/.zip), Windows installers (x64/arm64/universal), Linux AppImages, Microsoft Store
- Carry toàn bộ fixes từ v1.0.1 + merge mới
- Notes đầy đủ sẽ ship v1.1.0

**canary.20261211T065518Z-v1.0.1** (2026-12-11)
- Canary build test trước release chính

## 🚀 Tiến độ dự án

### PRs quan trọng merged/đang review:

**Performance & Render:**
- #168411: Desktop group-room perf - isolate composer state, window history, drop full-DOM avatar walk (giải quyết typing lag + high CPU)
- #163931: `list_sessions_rich` parallel scans hammer state.db từ TUI + dashboard pollers (~2.6 cores idle)
- #146852: Session switch block renderer 0.4-1.7s (forced sync layout)

**Desktop UX fixes:**
- #168405: `search_files` giờ tìm được EOL patterns trên CRLF files (Windows)
- #168383: Gateway dot status theo socket state chính xác
- #158459: Restore draft bị reject bởi slash commands
- #168406: Cho phép drag project chats vào Pinned

**Gateway/Session:**
- #168408: Preserve user text khi in-place compaction (fix timestamp prefix overwrite)
- #150103: `session.create` block WS reader 3m47s under load
- #144701: Bounded control reads off serial queue (fix 30s timeout)

**File operations:**
- #125519: Edit giữ nguyên line endings của lines không touch
- #168086: Keep pre-update salvage khi SQLite snapshot fail

**Wake-word/Voice:**
- #168352: Wake capture fix pauses + slow backends, failed mic stays off, RPCs follow profile
- #132268: Keep wake ear armed trên quiet noise-suppressed mics

### Xu hướng:
- Focus stability & performance desktop app
- Fix Windows-specific issues (file ops, CRLF, gateway lifecycle)
- Session/gateway reliability improvements

## 🔥 Điểm nổi bật cộng đồng

**Top issues theo bình luận:**

1. **#127647** (44 comments): Desktop idle resource burn - renderer CPU/GPU, backend CPU, memory
2. **#146643** (25 comments): Gateway re-reads toàn bộ session history mỗi change → CPU burn + 30s timeouts
3. **#137924** (22 comments): Google Workspace token route cho plugins (catalog rule 11)
4. **#126622** (14 comments): `write_file` permanently refuse trên Windows (st_ctime_ns mismatch)
5. **#163051** (13 comments): Desktop redesign tracker - bugs + UX regressions since #152168

**Vấn đề người dùng quan tâm:**
- Performance desktop khi idle hoặc large session stores
- Windows compatibility (file locking, CRLF, gateway lifecycle)
- Multi-profile workflows + gateway management

## 🐛 Ổn định & Bugs

### Critical/High priority đang fix:

**P1 issues:**
- #146643: Gateway full-scan session history → CPU + timeouts
- #156339: Gateway burns ~0.5-1.2 cores idle với multiple profile homes
- #150588: Worker proactive prune fail với long transcript (invalid_params/outbox_full)
- #142207: Linux/systemd gateway refuse inherited env khi ANSI-C quoted values
- #167358: Desktop transcript keyed by position → partial replies, crashes

**P2 bugs nhiều:**
- Desktop render/session issues (#167593, #166435, #146852)
- Windows file operations (#126622, #156585, #157000)
- Gateway session handling (#147368, #152810)
- MCP/tool execution (#168407, #167188)

### Patterns lặp lại:
- Windows platform-specific bugs (file locking, paths, gateway spawn)
- Performance với large datasets (sessions, kanban, compression)
- Desktop UI state management (streaming, sessions, profiles)

## ✨ Yêu cầu tính năng

**Mới/được discuss:**
- #39043: Signal adapter - complete quote/reply, edit, remote-delete, read-receipt
- #88512: Desktop wordmark configurable (skin-driven)
- #59081: Forward gateway caller + session IDs tới MCP servers (opt-in)
- #168375: Separate skill learning từ revision (curator workflow)

**Plugin ecosystem:**
- #167795: Fleet Model Matrix plugin addition
- #167368: Rename experientiallabs provider, bump v0.9.0
- #166666: epistemic-harness pin incompatible với Hermes v1.0.0

## 💬 Phản hồi người dùng

**Pain points chính:**
1. **Desktop performance**: Idle CPU/memory burn, session switch lag
2. **Windows experience**: File ops fail, gateway lifecycle issues, CRLF handling
3. **Multi-gateway/profile**: Status sync, session resume, config isolation
4. **Large workloads**: Gateway timeouts với nhiều sessions/large transcripts

**Positive signals:**
- Active community plugin development
- Detailed bug reports với repro steps
- Quick response trên critical fixes

## 📋 Backlog & Roadmap

### Từ tracker issues:

**Desktop redesign cleanup** (#163051):
- Bug fixes + UX improvements sau major redesign
- 13 comments active discussion

**Performance optimization track:**
- #127647: Desktop idle resource tracker (macOS focus)
- #146643, #156339: Gateway CPU burn patterns
- #163931: Serve idle CPU từ session polling

**Platform stability:**
- Windows compatibility issues (file ops, gateway, updates)
- Multi-profile workflows
- Session/compression reliability

### Implied priorities:
1. Desktop app stability post-redesign
2. Gateway performance với scale
3. Windows platform parity
4. Plugin ecosystem maturity

---

**Tình hình tổng quan**: Dự án đang consolidate sau desktop redesign, focus fix performance + Windows issues. Release cadence ổn định (v1.0.2 patch). Community active report bugs chi tiết. Cần chú ý: gateway performance với large stores, Windows platform gaps.

---

## So sánh hệ sinh thái chéo

# BÁO CÁO SO SÁNH HỆ SINH THÁI AI AGENT - 2026-12-12

## 1. Tổng quan hệ sinh thái

**Ngày hoạt động sôi nổi**. 7 dự án tracked, pattern rõ ràng:

- **Stability sprint wave**: 4/7 dự án (Hermes, OpenClaw, NanoBot, Zeroclaw) focus bug fixes + performance hơn features
- **Desktop app maturity**: 3 dự án ship desktop releases/fixes (Hermes, QwenPaw, OpenClaw)
- **Windows parity push**: nhiều dự án xử lý Windows-specific bugs (Hermes, QwenPaw, NanoClaw, Zeroclaw)
- **Multi-modal expansion**: voice (Zeroclaw Telegram, NanoBot TTS request), vision (OpenClaw GPT-6.3), reasoning modes (QwenPaw Codex switch)

**Velocity tier rõ ràng**:
- High-velocity (40+ PRs/day): NanoBot (50), OpenClaw (30), QwenPaw (38 total)
- Medium (10-20): NanoClaw (14), Zeroclaw (~15 inferred)
- Low (<5): PicoClaw (8), NullClaw/IronClaw (0)

**Community size proxy từ interaction**:
- Largest: Hermes (44 comments top issue), OpenClaw (24 comments)
- Growing: NanoBot (18 comments), Zeroclaw (7 comments RFCs)
- Small/internal: PicoClaw, NanoClaw, NullClaw, IronClaw (<2 interactions)

## 2. Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Top issue comments | Focus hôm nay | Velocity | Community |
|-------|--------|-----|----------|-------------------|--------------|----------|-----------|
| **Hermes Agent** | 204 | 500 | 2 | 44 | Desktop perf, Windows fixes, gateway CPU burn | 🔥🔥🔥 | 🌟🌟🌟 |
| **OpenClaw** | 284 | 500 | 2 | 24 | Authority lifecycle bugs, session performance, Apple parity | 🔥🔥🔥 | 🌟🌟🌟 |
| **NanoBot** | 29 | 50 | 0 | 18 | Core refactor, session lock fixes, UI polish | 🔥🔥🔥 | 🌟🌟 |
| **Zeroclaw** | 9 | 50 | 0 | 7 | Windows service, Gemini native tools, WebP security | 🔥🔥 | 🌟🌟 |
| **QwenPaw** | 14 | 38 | 1 | 3 | Desktop stability sweep, plugin storage, context overflow | 🔥🔥 | 🌟 |
| **PicoClaw** | 3 | 8 | 0 | 9 (1 issue) | Web chat lag fix, deps update, DuckDuckGo fix | 🔥 | 🌟 |
| **NanoClaw** | 5 | 14 | 0 | 1 | Git config edge cases, proxy forwarding, Proton Mail | 🔥 | ⚫ |
| **NullClaw** | 1 | 0 | 0 | 0 | Telegram cron delivery bug | ⚫ | ⚫ |
| **IronClaw** | 1 | 0 | 0 | 0 | CPU pinning bug (7 tháng unsolved) | ⚫ | ⚫ |

**Chú thích**: 🔥 = PRs/day, 🌟 = community engagement, ⚫ = minimal/inactive

## 3. Vị thế Hermes Agent

### **Market position: Tier 1 leader**

**Strengths**:
1. **Desktop app mature**: v1.0.2 ship full platform builds (macOS/Windows/Linux), active UX polish
2. **Performance focus**: idle CPU burn tracked (#127647 44 comments), gateway optimization prioritized
3. **Multi-profile workflows**: gateway management ahead of competitors
4. **Plugin ecosystem**: active 3rd-party contributions (Fleet Model Matrix, experiential labs)
5. **Windows-first mindset**: file ops, CRLF handling, gateway lifecycle—parity work visible

**Weaknesses**:
1. **Gateway scale issues**: full-scan session history (#146643 25 comments) = architectural debt
2. **Desktop resource burn**: CPU/GPU idle usage = UX killer for always-on use
3. **Complexity ceiling**: multi-gateway + multi-profile = power user tool, onboarding friction high

**Competitive moat**:
- **Desktop-first**: only Hermes + QwenPaw ship native apps; OpenClaw web-centric
- **Enterprise-ready signals**: multi-profile, gateway management, Windows focus = corporate use case
- **Community maturity**: 44-comment threads with detailed repros = engaged power users

### **Strategic positioning**

Hermes = **desktop power tool for multi-profile knowledge work**. Competitors split:
- OpenClaw = web-first, cloud workers, broader consumer appeal
- NanoBot = lean core, extension-driven, developer-focused
- Zeroclaw = security-hardened, enterprise compliance signals

Hermes occupies **"professional desktop suite"** niche—think Obsidian vs Notion.

## 4. Hướng kỹ thuật chung

### **Shared patterns across ecosystem**

**1. Gateway/daemon architecture**
- **Hermes**: multi-gateway với profile isolation
- **OpenClaw**: cloud workers + local gateway
- **NanoBot**: single-daemon với WebUI
- **Zeroclaw**: Windows SCM service mode (#13238)
- **NanoClaw**: systemd service với update cutover

→ Trend: **persistent daemon** = new standard. Desktop apps wrap gateway, không standalone.

**2. Session/context management crisis**
- **Hermes** #146643: gateway full-scan CPU burn
- **OpenClaw** #185111: 19-25s context reads for 231k-event sessions
- **NanoBot** #6463/#6439: session lock leaks
- **QwenPaw** #9210: context overflow detection

→ **Scaling ceiling hit**. SQLite single-file = bottleneck. Compression, pagination, bounded scans = patch, không solve.

**3. Multi-modal expansion**
- **Voice**: Zeroclaw Telegram (#12276), NanoBot TTS request (#4010), Hermes wake-word fixes
- **Vision**: OpenClaw GPT-6.3 Astra, QwenPaw video recovery (#9198)
- **Reasoning**: QwenPaw Codex/Claude harness switch (#9165), OpenClaw persistent reasoning

→ **Input modalities converge**. Text-only era over. Agents giờ handle audio/video/image native.

**4. Windows platform gaps**
- **Hermes**: file ops, CRLF, gateway lifecycle
- **QwenPaw**: verbatim paths, single-instance guard, ffmpeg detection
- **Zeroclaw**: SCM service mode
- **NanoBot**: umask, git config isolation
- **NanoClaw**: proxy forwarding, disk space checks

→ **Windows = second-class citizen historically**. Hệ sinh thái giờ catch up. Corporate adoption driver.

**5. Plugin/extension systems mature**
- **Hermes**: catalog rules, Google Workspace tokens
- **OpenClaw**: MCP load issues (#218108)
- **NanoBot**: MCP Apps hosting (#6363)
- **Zeroclaw**: Remote Files RFC (#12690), credential management (#12373)
- **QwenPaw**: pluggable session storage (#9154)

→ **Plugin architecture** = differentiation battleground. Hermes catalog, OpenClaw MCP, Zeroclaw scoped credentials = different philosophies.

**6. Security tightening**
- **Zeroclaw**: WebP memory exhaustion fixes, write-only credential management
- **OpenClaw**: browser private sign-in pause (#218594)
- **NanoBot**: sandbox policy, audit coverage (#217876)
- **QwenPaw**: master key permissions (#7119)

→ **Security baseline raising**. Early wild-west days over. Enterprise requirements drive hardening.

## 5. Điểm khác biệt

### **Architecture philosophy**

**Hermes**: **Multi-gateway federation**
- Profile isolation, session resume cross-gateway
- Enterprise multi-tenant mindset
- Complexity = power, learning curve steep

**OpenClaw**: **Cloud-native hybrid**
- Cloud workers + local gateway
- Web-first UI, desktop = wrapper
- Authority lifecycle = core abstraction (8 P1 bugs = conceptual leak?)

**NanoBot**: **Minimal core + extensions**
- Lean agent loop, plugin everything else
- Developer ergonomics (`.agent/design.md` driven refactor)
- WebUI = thin client over API

**Zeroclaw**: **Security-first**
- Scoped credentials, isolated execution (build runner RFC #12494)
- Write-only secrets, bounded operations
- Enterprise compliance = first-class

**QwenPaw**: **Harness switching**
- Native agent ↔ Codex ↔ Claude Code per-chat (#9165)
- Multi-backend flexibility
- AgentScope ecosystem integration

### **Community models**

**Hermes**: **Power user community**
- Detailed bug reports (44-comment threads)
- Multi-profile workflows, advanced use cases
- Contributor base = users themselves

**OpenClaw**: **Broad adoption**
- 284 issues, 500 PRs = large active base
- Consumer + enterprise mix
- Support load high (15-24 comment debugging threads)

**NanoBot**: **Developer-centric**
- Refactor PRs reference design docs
- Clean architecture discussions
- Contributor-driven features

**Zeroclaw**: **RFC-driven governance**
- 7-comment RFC threads (#12690, #12373)
- Consensus before implementation
- Slower but deliberate

**PicoClaw/NanoClaw/NullClaw/IronClaw**: **Internal/small teams**
- Minimal external interaction
- Maintainer-driven, not community-driven
- May be forks or private projects going public

### **Platform focus**

**Desktop-first**: Hermes, QwenPaw
**Web-first**: OpenClaw, NanoBot
**Server-first**: Zeroclaw, NanoClaw
**Unclear/inactive**: PicoClaw, NullClaw, IronClaw

### **Business model signals**

**Hermes**: Plugin catalog, model providers = marketplace hints?
**OpenClaw**: Cloud workers = SaaS revenue potential
**NanoBot**: Open core? WebUI + API = self-host or hosted tiers
**Zeroclaw**: Enterprise features (credentials, audit) = B2B focus
**QwenPaw**: AgentScope tie-in = research/academic roots

## 6. Mức độ trưởng thành cộng đồng

### **Tier 1: Mature communities**

**Hermes Agent** 🌟🌟🌟
- **Indicators**: 44-comment issue threads, detailed repros, plugin contributions
- **Culture**: Power users helping power users. Technical depth high.
- **Pain tolerance**: Users stick through CPU burn, gateway timeouts = lock-in strong
- **Contributor pipeline**: Plugin ecosystem = external contributors

**OpenClaw** 🌟🌟🌟
- **Indicators**: 24-comment debugging, P0/P1 labeling, 284 issues tracked
- **Culture**: Support-heavy. Users report, maintainers triage, back-and-forth long.
- **Pain tolerance**: "Still happening on latest" updates = frustration but engagement
- **Contributor pipeline**: roboclaw-bot PRs, daniel-lxs active = core team visible

### **Tier 2: Growing communities**

**NanoBot** 🌟🌟
- **Indicators**: 18-comment feature discussions, Russian locale contribution
- **Culture**: Design-driven. `.agent/` docs = shared vision, PRs reference them.
- **Pain tolerance**: Core refactors tolerated = trust in maintainers
- **Contributor pipeline**: UI polish PRs = external quality-focused contributors

**Zeroclaw** 🌟🌟
- **Indicators**: 7-comment RFCs, consensus-seeking
- **Culture**: Deliberate. Big changes = RFC first, implementation after.
- **Pain tolerance**: Security-conscious users = willing to wait for right solution
- **Contributor pipeline**: Security PRs (WebP fixes) = domain expert contributions

### **Tier 3: Small/emerging**

**QwenPaw** 🌟
- **Indicators**: 3-comment max, mostly maintainer activity
- **Culture**: Fast-moving. 38 PRs merged, beta cycle = iteration speed high.
- **Pain tolerance**: Desktop bugs closed fast = users not vocal or small base
- **Contributor pipeline**: First-time contributors (#9205, #9213, #8328) = onboarding OK

**PicoClaw** 🌟
- **Indicators**: 9 👍 on browser automation (#293), 8 total PRs
- **Culture**: Feature-request driven. Users ask, maintainers decide.
- **Pain tolerance**: Stale PRs from March = slow movement tolerated
- **Contributor pipeline**: Dependabot only = minimal external code

### **Tier 4: Internal/inactive**

**NanoClaw** ⚫
- 0-1 interactions per issue
- Edge case fixes (git config, umask) = developer environments, not user reports
- Maintenance mode or small internal team

**NullClaw** ⚫
- 1 bug report, 0 response
- Possibly abandoned or very early

**IronClaw** ⚫
- 7-month-old critical bug unaddressed
- Likely inactive or pivoted

## 7. Tín hiệu xu hướng

### **1. Desktop app Renaissance**

**Signal**: Hermes v1.0.2, QwenPaw beta.3, OpenClaw Apple parity work

**Driver**: Web fatigue. Users want:
- Offline-first
- Native OS integration (notifications, files, shortcuts)
- Performance (không bị browser overhead)
- Always-on daemons (không cần tab open)

**Prediction**: Desktop apps = table stakes cho serious agents in 2027. Web UI = onboarding/mobile only.

**Winners**: Hermes, QwenPaw (already there). OpenClaw catching up. NanoBot web-only = risk.

### **2. Gateway performance wall**

**Signal**: Hermes #146643, OpenClaw #185111, NanoBot session lock fixes

**Problem**: SQLite single-file + full-scan patterns = không scale past ~100k events

**Solutions emerging**:
- Pagination (NanoBot #6314)
- Bounded scans (Hermes #163931)
- Parallel queries (NanoBot #6463 WeakValueDictionary)
- Pluggable storage (QwenPaw #9154)

**Prediction**: 2027 = storage layer unbundling. SQLite = toy/demo. Production = Postgres/qdrant (Zeroclaw #12521 retiring Lucid). **Vector DB native agents** = next wave.

**Winners**: Zeroclaw (qdrant/postgres already), QwenPaw (pluggable storage ready). Hermes/OpenClaw = refactor debt.

### **3. Windows enterprise adoption**

**Signal**: 4/7 dự án fixing Windows bugs simultaneously

**Driver**: Corporate IT = Windows-dominated. Agents moving from dev tools → knowledge work tools = Windows requirement.

**Tells**:
- File locking (Hermes #126622)
- Service lifecycle (Zeroclaw #13238, NanoClaw systemd)
- Proxy support (NanoClaw #4669)
- Disk space checks (NanoClaw #4484)

**Prediction**: 2027 = **enterprise tier** emerges. Windows parity + SSO + audit logs + air-gapped deployment = differentiation. Consumer tier = web/Mac only.

**Winners**: Hermes (multi-profile hints enterprise), Zeroclaw (security focus), OpenClaw (cloud workers = easy IT). NanoBot web-first = consumer play.

### **4. Multi-modal convergence**

**Signal**: Voice (3 dự án), vision (2 dự án), reasoning modes (2 dự án)

**Pattern**: Text agents = commodity. Differentiation = **seamless multi-modal UX**.

**Hermes**: Wake-word fixes = hands-free priority
**Zeroclaw**: Telegram voice (#12276) = async voice messaging
**NanoBot**: TTS request (#4010) = close conversational loop
**OpenClaw**: GPT-6.3 Astra vision = model capability race
**QwenPaw**: Codex/Claude switch = reasoning flexibility

**Prediction**: 2027 = **voice-first agents mainstream**. Screen-optional interactions. Earbuds = new interface.

**Winners**: Whoever ships **low-latency streaming voice** first. Desktop apps có lợi (local processing). Web apps lag (network round-trip).

### **5. Plugin wars heating up**

**Signal**: 3 architectures emerging (Hermes catalog, OpenClaw MCP, Zeroclaw scoped credentials)

**Battle lines**:
- **Hermes catalog**: curated marketplace, review process (rule 11 Google Workspace #137924)
- **OpenClaw MCP**: Model Context Protocol standard, broad ecosystem
- **Zeroclaw scoped creds**: security-first, operator-managed, fine-grained permissions

**Prediction**: **MCP wins standardization** (OpenAI/Anthropic backing). But **enterprise = Zeroclaw approach** (security > convenience). **Consumer = Hermes marketplace** (curation > chaos).

**Tradeoff**: Openness vs safety. MCP = any plugin, any risk. Zeroclaw = vetted operators only. Hermes = middle (catalog review).

### **6. Authority lifecycle = hard problem**

**Signal**: OpenClaw 8 P1 bugs về run/tool authority

**Root cause**: **Concurrent execution model** khó. Tools call tools, turns overlap, sessions reset mid-flight = state machine nightmare.

**OpenClaw**: authority snapshots, service-child relay, takeover thresholds = complex
**NanoBot**: refactor agent loop (#7162) = simplify boundaries
**Zeroclaw**: bounded operations, closeout before dispatch = defensive

**Prediction**: 2027 = **simpler execution models win**. Sequential turns, explicit handoffs, no mid-flight state changes. **Concurrency = footgun** for agent frameworks.

**Winners**: NanoBot (refactor toward simplicity), Zeroclaw (bounded by design). OpenClaw = tech debt burden.

### **7. Stability over features**

**Signal**: 70% PRs = bug fixes across 4 major dự án

**Driver**: **Early adopters hit scale**. Toy demos → production workloads = edge cases explode.

**Pattern**: Desktop redesigns (Hermes #163051), core refactors (NanoBot #7162), security sweeps (Zeroclaw WebP) = **maturity phase**.

**Prediction**: 2027 Q1-Q2 = **consolidation wave**. Fewer new features, more reliability. **Boring wins**. Users pick stable over shiny.

**Risk**: New entrants ship fast, incumbents ship slow = **innovator's dilemma**. Hermes/OpenClaw must balance stability vs velocity.

---

## **Kết luận chiến lược**

### **Hệ sinh thái chia 3 tầng rõ ràng:**

**Tier 1 (Production-ready)**: Hermes, OpenClaw, NanoBot
- Desktop apps or mature web UIs
- Active communities (15+ comment threads)
- Stability focus, enterprise signals

**Tier 2 (Emerging)**: Zeroclaw, QwenPaw
- Security/flexibility niches
- Growing contributor bases
- Technical innovation (MCP, harness switching)

**Tier 3 (Inactive/Internal)**: PicoClaw, NanoClaw, NullClaw, IronClaw
- Minimal external engagement
- Maintenance mode or private forks

### **Hermes Agent competitive position:**

**Strengths**: Desktop-first, multi-profile, Windows focus, plugin marketplace
**Weaknesses**: Gateway performance debt, complexity ceiling
**Opportunity**: Enterprise tier (SSO + audit + air-gap)
**Threat**: OpenClaw cloud-native ease, NanoBot developer ergonomics

**Strategic move**: **Double down desktop + enterprise**. Consumer web = OpenClaw battle. Developer lean = NanoBot territory. **Professional knowledge work desktop suite** = defensible niche.

### **Ecosystem-wide predictions:**

1. **Desktop apps mandatory** by 2027
2. **Storage layer unbundling** (SQLite → vector DBs)
3. **Windows enterprise tier** emerges
4. **Voice-first agents** mainstream
5. **MCP standard wins**, but security forks diverge
6. **Stability over features** Q1-Q2 2027
7. **Simpler execution models** replace complex authority systems

**Winning formula 2027**: Desktop app + voice-first + Windows parity + vector DB storage + MCP plugins + boring reliability.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# BÁO CÁO HOẠT ĐỘNG OPENCLAW - 2026-12-12

## 1. Tóm tắt hôm nay

Ngày bùng nổ PR: 30 PR mới (most recent day) + 2 releases (v2026.12.9 + beta.1). Focus: bug fixes nhiều hơn features—stability sprint. Hot topics: Knowledge/scribe UX, Gateway lifecycle bugs, Apple client file handling, voice note steering.

## 2. Releases

### v2026.12.9 & v2026.12.9-beta.1 (2026-12-11)
- **Antigravity sign-in**: in-app flow thay vì browser redirect (#210956, #212366)
- **Session history search**: tìm commands/failures/files trong old chats (#212668)
- **Plugin return-to-origin**: back to chat sau khi install/auth plugin (#212869, #212943)
- Significance: UX polish pass—reduce context switching, improve onboarding

## 3. Tiến độ dự án

### High-activity PRs (theo bình luận implicit sorting)

**Merged/Closed today:**
- #218746 🛑: trajectory backfill rescanning store (Daniel fixed, closed) 
- #200251 ✅: model catalog off event loop (steipete)—latency win
- #218743 🧹: unused exports + trajectory artifacts (steipete, minor)

**Active với maintainer review:**
- #218594 🔥 Browser private sign-in pause (daniel-lxs)—security + UX critical, **P1**
- #218108 Cloud worker MCP load fail (rrbanda)—config not honored, **P2 Diamond lobster**
- #218671 GPT-6.3 Astra + Persistent reasoning (roboclaw-bot)—big model upgrade, **XL size**
- #217374 Knowledge scribe suggestions (daniel-lxs)—autocomplete for plugins/skills

**Waiting on author:**
- #218553 Goal receipt → CAS refactor (obviyus, **XL**, compatibility risk)—architecture shift
- #218671 Astra model support needs proof refinement

### Trend
- **Stability over features**: 70% PRs = bug fixes / regressions / audit warnings
- **Apple platform**: iOS/macOS fixes (#218750, #218649, #218752) = cross-platform parity push
- **Knowledge system**: 3 PRs this week improving discovery + search UX

## 4. Điểm nổi bật cộng đồng

### Top-interaction Issues (high comment count)

**#148707** (24 comments, **P1**, 🦪 Silver Shellfish)  
*Reply lost: "no active tool authority snapshot" khi second run displaces in-flight turn*  
→ Authority lifecycle race condition. 2026.9.4 regression, still open 3 tháng. Users hitting this weekly.

**#185111** (22 comments, **P1**, 🦞 Diamond Lobster)  
*Large sessions: 19-25s context reads vì scan full transcript trước apply limits*  
→ 231k-event Telegram session = performance killer. Model-context implementation không dùng limits sớm.

**#155563** (18 comments, **P1**, 🦐 Gold Shrimp)  
*2026.9.5 regression: service-child relay retained sau successful turn*  
→ Lifecycle fixes từ #150364 incomplete. Memory leak pattern, bounded single-turn tests pass nhưng long-running installs fail.

**#144809** (15 comments, **P1**, 🦪)  
*claude-cli: turns > RUN_STALE_TAKEOVER_MS lose replies*  
→ 42s turn killed mid-flight. Timing threshold too tight cho real workloads.

### Community pain points
- **Authority management bugs** dominate—4 of top 10 issues = run authority lost/refused
- **Windows lifecycle**: nhiều reports về Gateway hang on restart (#166894, #160060) = platform-specific daemon issues
- **SQLite contention** (#117262, #155359) = bottleneck cho large states

## 5. Ổn định & Bugs

### Critical Open (P0/P1)

**P0:**
- #209705: Update 2026.11.12 timeout trên Windows (validation + plugin capture > 60min budget)—blocking stable upgrades

**P1 Regressions:**
- #31583 (15 comments): `exec` tool không inherit `skills.entries.*.env` vars—secret injection broken since unknown version
- #148707/144809: Reply authority loss (described above)
- #132303: `tools.deny` ignored cho claude-cli backend—security config không work
- #142271: Cron + secret egress proxy = exec fail—scheduled automation broken

**New today:**
- #218107: Cloud worker MCP servers không load (PR #218108 fixing)
- #218676: `stop`/`exit` text messages kill runs before agent sees them (PR #218730 fixing)

### Stability pattern
- **Authority lifecycle**: 8 open P1 issues về run/tool authority expiry
- **SQLite locks**: 3 issues về write contention, WAL growth, stalls
- **Windows daemon**: 4 reports về silent exits, hung restarts, spurious lock reclaims

## 6. Yêu cầu tính năng

### Merged/In Progress
- #218594: Browser private sign-in pause—agent requests user login, resume after
- #217374: Knowledge scribe autocomplete—suggest scribes cho installed plugins
- #218747: Inbox → plugin page direct link—skip intermediate chat view

### Requested (not started)
- #217728: `/usage cost` reply nhanh hơn, không block chat (PR #218051 pending)
- #216580: WhatsApp quote tracking—keep replies current when messages edited (PR #216687)
- #218555: Voice notes steer running tasks—treat như text steering (PR #218597)

### Community asks (from issues)
- Native subagent improvements (#191427, #166022)—completion injection more reliable
- Multi-language support beyond English (#151191)—Talk confirmation gates English-only
- Mobile parity (#216857, #217185, #218752)—iOS warnings, permission flows

## 7. Phản hồi người dùng

### Positive signals
- Plugin ecosystem growing: Google Meet, File Transfer, Knowledge, Visitor Access được mention nhiều
- Control UI improvements appreciated (#218649 fork/rewind file restore)
- `/usage cost` feature request = users want cost visibility

### Pain points
- **"Silently fails"** pattern: users report settings không work, không có error (#132303 tools.deny, #84942 sandbox policy, #142271 cron exec)
- **Windows experience**: nhiều "Gateway died silently" reports—logging/diagnostics insufficient
- **Large session performance**: multi-minute context reads (#185111) = UX blocker
- **Multi-platform consistency**: iOS/macOS users hit unique bugs (#218750, #218649, #218752)

### Support load indicators
- Top issues 15-24 comments = prolonged back-and-forth debugging
- Nhiều "still happening on latest" updates—regressions persist across versions
- Users providing detailed logs/repros = engaged but frustrated

## 8. Backlog & Roadmap

### Near-term (evident from PRs)
- **Stability sprint active**: 70% recent PRs = fixes, refactors, audits
- **Apple platform parity**: iOS SDK catching up to web/Android
- **Knowledge system maturity**: scribe discovery, search improvements, plugin integration
- **Security hardening**: audit coverage expansion (#217876, #217953, #217962)

### Technical debt being addressed
- #218553: Goal operation receipts → CAS (simplification)
- #200251: Model catalog off event loop (latency)
- #218746: Trajectory backfill optimization (I/O reduction)
- #218734: CLI preview logging cleanup (observability)

### Blockers to next major
- **P0 Windows update timeout** (#209705) must resolve trước next stable push
- **Authority lifecycle bugs** (8 open P1s) = runtime correctness issues
- **SQLite performance** (#117262, #185111) = scalability ceiling

### No explicit public roadmap
Repo không có ROADMAP.md hay milestone view. Priorities inferred từ:
- Release notes (#v2026.12.9) focus: auth UX, session history, plugin flows
- PR labels: `P0`/`P1` cho urgency, `rating: 🦞 diamond lobster` cho impact
- Maintainer review activity: daniel-lxs, steipete, roboclaw-bot top contributors today

---

**TL;DR**: OpenClaw in stability mode post-2026.12.9. Focus: fix authority bugs, Windows daemon issues, large-session performance. Features: Knowledge UX polish, Apple parity, plugin workflow improvements. Community frustrated with silent failures + Windows experience. No P0 blockers cho daily use, but Windows update timeout = release blocker.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot 2026-12-12

## 🎯 Tóm tắt hôm nay

Ngày làm việc cực kỳ sôi động với **50 PRs** được xử lý (hầu hết merged), tập trung vào cleanup core agent code, fix các bug về session management và UI polish. Team đang thực hiện đợt refactor lớn để loại bỏ dead code và cải thiện kiến trúc core. Không có release mới.

---

## 📦 Releases

Không có releases trong 24h qua.

---

## 🚀 Tiến độ dự án

### Core Agent Refactor (Ưu tiên cao)
- **#7162** [MERGED] Refactor agent loop: converge turn boundaries, narrow callbacks
- **#7157** [MERGED] Remove unreachable branches, redundant defenses trong core
- **#7166** [MERGED] Replace `my` skill bằng read-only runtime inspection
  
→ **Xu hướng**: Đang cleanup kiến trúc core, loại bỏ abstraction không cần thiết, hướng tới code đơn giản hơn theo `.agent/design.md` và `.agent/simplify.md`

### Session & Lock Management (Critical bugs fixed)
- **#7152** [MERGED] Fix automation turns hang khi session deleted/reset mid-turn
- **#7149** [MERGED] Fix turn replies lost sau channel deliveries
- **#6463** [MERGED] Fix API session lock leak - không release sau request hoàn thành
- **#6439** [MERGED] Alternative fix cho session lock leak dùng WeakValueDictionary

→ Các bug nghiêm trọng về concurrency và memory leak đã được fix

### WebUI Polish (Chất lượng cao)
- **#7169** [OPEN] Fix scroll không giữ latest prompt visible sau reopen thread
- **#7168** [OPEN] Add settings search với minimal icon + jump popover
- **#7164** [OPEN] Fix toast z-index - elevate to global layer
- **#7163** [OPEN] Fix search không tìm được message trong unopened channel conversations
- **#7161** [MERGED] Fix không thể leave invalid transcription language edit
- **#7159** [MERGED] Fix preset name help popup mở ngay khi vào dialog
- **#7158** [MERGED] Fix chat draft bị overwrite giữa nhiều tabs
- **#7147** [MERGED] Fix workspace status ring alignment
- **#7146** [MERGED] Fix directory row highlights misaligned ở font size lớn
- **#7145** [MERGED] Redesign attachment submission với single-object spatial continuity
- **#7142** [MERGED] Fix reasoning preview overflow khỏi window

→ **Nhận xét**: UI/UX được đánh bóng rất kỹ, chú ý đến chi tiết nhỏ (alignment, z-index, keyboard navigation, multi-tab consistency)

### Internationalization
- **#7151** [MERGED] Add Russian locale cho WebUI và chat commands (đóng #7148)

---

## 💬 Điểm nổi bật cộng đồng

### Issues có nhiều interaction
1. **#4010** [OPEN, 👍4] Feature: text-to-speech / voice output support
   - User yêu cầu voice reply để "close conversational loop"
   - Hiện chỉ có voice input, chưa có voice output

2. **#2339** [CLOSED, 👍3] First-class support cho dedicated vision provider
   - Muốn tách vision model riêng (ví dụ dùng GPT-4V cho ảnh, DeepSeek cho code)
   - Đã đóng → có thể đã được implement hoặc reject

3. **#2641** [CLOSED, 👍2] Matrix emoji verification
   - Track Matrix E2EE verification feature
   - Đã đóng (có thể done hoặc won't fix)

### New feature requests hôm nay
- **#7150** [OPEN, 👍1] Add DeepInfra provider
  - User muốn DeepInfra được thêm vào built-in providers
  - Hiện phải dùng `provider: custom` + manual apiBase

---

## 🐛 Ổn định & Bugs

### Critical bugs fixed hôm nay
1. **Session lock leak** (#6463, #6439) - API không release lock sau request → memory leak
2. **Automation hang** (#7152) - Cron job hang forever khi session bị xóa mid-turn
3. **Turn reply loss** (#7149) - User nhận attachment nhưng không nhận được final reply
4. **Multi-tab draft loss** (#7158) - Draft bị xóa khi send từ tab khác

### Bugs còn mở
- **#7153** [NEW] Scheduled Dream failures hiển thị là successful trong Cron history
  - Cron nhận `None` và ghi `ok`, user không biết consolidation failed

### Security issues (đã fix trước đó)
- **#4796** [CLOSED] `restrict_to_workspace` default `False` → LLM access full filesystem
- **#4782** [CLOSED] No rate limiting trên `/v1/chat/completions` → DoS risk

→ Team đã address các vấn đề security nghiêm trọng

---

## ✨ Yêu cầu tính năng

### Đang được đề xuất
1. **Voice output** (#4010) - TTS cho reply, đóng vòng conversational loop
2. **DeepInfra provider** (#7150) - Thêm vào built-in providers
3. **Pagination cho list_sessions** (#6314, đã merged?) - Giới hạn số session trả về

### Đã được resolve/merge
- **Tool token logging** (#5266) - Track token consumption per call → đã đóng
- **Skill content retention** (#3846) - Keep skill.md trong multi-turn → đã đóng
- **MCP schema budgeting** (#5298) - Budget large MCP tool sets → đã đóng

---

## 👥 Phản hồi người dùng

### Pain points
1. **Token consumption** (#5266) - User burn triệu tokens trong 2h, cần logs để trace
2. **Ollama tool calling broken** (#2829) - Gemma4:e4b không dùng được tools
3. **Matrix verification missing** (#2641) - E2EE có nhưng thiếu emoji verification
4. **Kimi K3.1 Pro title generation fail** (#6718) - 96-token budget quá nhỏ → title không tạo được

### Positive signals
- Nhiều PRs polish UI/UX chi tiết → chú trọng experience
- Security issues được address nghiêm túc
- Russian locale được contribute và merge nhanh

---

## 📋 Backlog & Roadmap

### Từ activity patterns
1. **Core simplification** - Đang thực hiện đợt refactor lớn để đơn giản hóa agent core
2. **UI/UX maturity** - Polish experience cho production readiness
3. **Provider ecosystem** - Mở rộng built-in providers (DeepInfra đang được yêu cầu)
4. **Voice I/O** - Có voice input, thiếu voice output
5. **MCP Apps hosting** (#6363) - Self-contained HTML Apps trong WebUI (đã có PR)

### Technical debt being paid
- Dead code removal (#7157)
- Session lifecycle cleanup (#6463, #6439)
- Memory leak fixes (#6438)
- Idle compaction race conditions (#6230, #6405, #6424)

---

## 📊 Metrics

- **29 issues** tracked (hầu hết đã đóng)
- **50 PRs** xử lý trong ngày (phần lớn merged)
- **High velocity**: Team merge nhiều PRs nhỏ, tập trung
- **Quality focus**: Nhiều bug fix + UI polish, ít breaking changes

**Đánh giá tổng thể**: Dự án ở giai đoạn maturity - polish experience, cleanup technical debt, fix edge cases. Velocity cao nhưng controlled. Cộng đồng engage tốt với feature requests rõ ràng.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo Zeroclaw - 2026-12-12

## 🎯 Tóm tắt hôm nay

Zeroclaw tập trung vào bảo mật và mở rộng tích hợp: Windows service mode landing, Gemini native tool calling với thought signatures, loạt PR bảo vệ khỏi WebP memory exhaustion. Cộng đồng đẩy credential management và remote file access RFCs.

---

## 📦 Releases

Không có release mới.

---

## 🚀 Tiến độ dự án

### Landing gần
- **#13238 Windows SCM service** (risk:high, size:L) - Service commands đầy đủ (install/start/stop/status/uninstall), bổ sung task-based scheduler. Dựa trên TOKEN_OWNER fix đã merge.
- **#13279 Gemini native tool calling** (size:XL) - Nâng từ text-only sang function calling thực, thêm thought signatures, thinking mode, prompt caching. SchemaCleanCache giữ strict compatibility.
- **#12890 Quickstart editor fallback** - Hết `vi`, thử `nano`. Setup không crash khi không có editor.

### Bảo mật - WebP memory fixes
- **#12848** - Gate WebP decode trong WhatsApp outgoing preview
- **#12180** - Bound inbound WebP→PNG với per-image cap  
  → Cả hai đóng lỗ hổng `image::Limits::max_alloc` không enforce với WebPDecoder, dùng `projected_allocation`.

### Infrastructure & tooling
- **#13281** - Fix gateway discard late-generated title sau session reset (30s race)
- **#12953** - Anchor SHA256SUMS lookup chính xác tên asset (tránh prefix match lỗi)
- **#12796** - Sweep orphaned trim/migration temp files khi log writer khởi động
- **#13280** - Pin cron timestamp/timezone behavior trước chrono migration (test cho spring gap, autumn fold, UTC)

### RFCs & big features (parking)
- **#12521 Retire Lucid memory backend** (needs-author-action) - Loại bỏ toàn bộ surface Lucid, chỉ giữ SQLite + qdrant/postgres
- **#12059 Runtime-profile thinking cho OpenAI** - Carry thinking level độc lập khỏi token budget, resolve neutral level
- **#13057 TrustedRouter provider** - Typed slot cho multi-model gateway (6B+ tokens/day)
- **#12316 SimpleX messaging** - Direct messages, voice notes, encrypted audio calls; CLI owns identity, Zeroclaw handles dispatch/media
- **#12276 Telegram voice replies** - Synthesize voice trong quá trình text generation, early sentence first
- **#12913 Shared live voice session** - Recognition layer, call adapter feed PCM độc lập

### Long-running refactors
- **#11847 Native Rust XMPP** (needs-maintainer-review) - Local `xmpp-parsers` patch, 8 exact-version duplicate allowances (tracked #12319)
- **#11868 Stop repeated calls** (needs-maintainer-review) - Trước dispatch, giữ closeout
- **#11911 Preserve tool results** (size:XL) - Reuse bounded recovery
- **#10391 Bounded delegate workspace/ceiling** (needs-author-action, risk:high) - Carry bounds qua turn, fix #9872; ADR-016 composition-seam exception proposed #12403

---

## 🔥 Điểm nổi bật cộng đồng

### Top discussion
1. **#12690 Remote Files tool RFC** (7 comments) - Operator-managed named roots, Rust tool, scoped file grants. Agent dùng alias + relative path.
2. **#12373 Write-only credential management** (7 comments) - Scoped secret references, shared foundation cho #12690 và tool permissions.
3. **#12505 chrono/chrono-tz unmaintained** (4 comments) - RUSTSEC-2026-0543/0555, no safe upgrade from cargo-deny. Tracking replacement (#13280 test prep).

### New requests
- **#13217 OpenAI-compatible images endpoint** - Cho `image_gen` (generation + edits), self-hosted servers ngoài fal.ai
- **#12447 Wazuh investigation tool** - Native Rust, operator-managed connection, bounded read-only ops, optional alert triggers

---

## 🐛 Ổn định & Bugs

### Fixed
- **#13116 glob_search absolute pattern bypass** (closed) - Skipped gate với `~/...` và `C:\...` (chỉ check `/` và `\` ở đầu)
- **#13281** - Gateway late title write sau session reset
- **#12953** - SHA256SUMS unanchored regex match sai asset
- **#12848 + #12180** - WebP decode memory exhaustion (inbound + outbound paths)

### Active
- **#12505** - chrono unmaintained, cần migrate
- **#10391** - Bounded delegate workspace escape (đang fix, needs author action)

---

## ✨ Yêu cầu tính năng

1. **Remote Files + Credential Management** (#12690, #12373) - Foundation chung: secret backend, scoped grants, tool permissions UI. RFC vote pending.
2. **OpenAI-compatible images** (#13217) - Self-hosted image server support
3. **Wazuh integration** (#12447) - SIEM investigation với scoped creds
4. **Per-agent isolated build runner** (#12494, RFC) - Security: untrusted code execution trong isolated process
5. **TodoWrite plan events trong dashboard** (#9336, parking-lot) - Render gateway WebSocket events, contract guard chống server-client race

---

## 💬 Phản hồi người dùng

- **Quickstart friendliness**: #12890 giải quyết crash khi thiếu `vi`, fallback `nano` smooth hơn
- **Windows parity**: #13238 đưa Windows lên service mode thực, không chỉ scheduled task
- **Security posture**: WebP fixes + credential management RFCs cho thấy community ưu tiên bảo mật
- **Provider coverage**: TrustedRouter, Gemini nâng cấp - mở rộng model options

---

## 📋 Backlog & Roadmap

### Gần (1-2 tuần)
- Land Windows service mode (#13238)
- Merge Gemini native tool calling (#13279)
- Resolve chrono migration path (#12505, test prep #13280)
- Close WebP security PRs (#12848, #12180)

### RFC decisions pending
- Remote Files tool (#12690) - 7 comments, cần maintainer vote
- Credential management foundation (#12373) - Blocker cho nhiều features
- Isolated build runner (#12494) - Security critical

### Long-term (tracked)
- Lucid retirement (#12521) - Breaking change, cần coordination
- XMPP native (#11847) - Needs final maintainer review
- Bounded delegation fix (#10391) - Security fix, needs author rework
- Voice features (#12276, #12913, #12316) - Telegram/SimpleX voice integration

### Dependencies tracked
- #12319 - 8 duplicate crates từ XMPP (accepted, bounded)
- #12505 - chrono/chrono-tz unmaintained
- #12266 - SSH task-scoped exception (ADR-016 doc)

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 2026-12-12

## 1. Tóm tắt hôm nay

Ngày bảo trì kỹ thuật. Đóng 5 PR cũ (merge fixes, deps update, bug fix). Vài PR/issue đánh `stale`. Không có release, không có issue mới.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**PR đóng (2026-12-11):**
- #1543, #1559, #1560: merge PR cũ từ tháng 3 (launcher dockerfile, config docs, cron service)
- #3474, #3473: bump AWS SDK 1.42→1.48, Azure SDK 1.22→1.24 (dependabot)
- #3476: fix Web chat lag - tách state draft khỏi message rendering để bớt re-render markdown/syntax highlight

**PR mở:**
- #3483: fix DuckDuckGo snippets bị lệch result (nếu result đầu không có snippet)
- #3485: thêm MiniMax-M4 vào direct provider, giữ lại `thinking_level` và reasoning

Xu hướng: dọn backlog, fix performance Web UI, bổ sung model mới.

## 4. Điểm nổi bật cộng đồng

**#293 - Browser automation** (👍 8, 9 comments): roadmap quan trọng, đề xuất Playwright hoặc chrome-dev-protocol để agent tương tác Web. Nhiều người quan tâm khả năng này.

## 5. Ổn định & Bugs

**#3475** (đã đóng, stale): lag/stutter khi gõ Web chat với DeepSeek 0.3.1. Fix tương tự đã merge ở #3476 - tách draft state.

**#3483** (mở): DuckDuckGo snippet bị lệch index khi result không có text. Đơn giản nhưng ảnh hưởng UX search.

## 6. Yêu cầu tính năng

**#3484**: thêm AI/ML API (aimlapi.com) làm provider OpenAI-compatible - truy cập 10k+ models qua một API. 400k users hiện tại.

**#293**: browser automation (Playwright vs chrome-dev-protocol) để mở rộng khả năng agent.

## 7. Phản hồi người dùng

Người dùng Web chat gặp lag với model reasoning dài (#3475). Team đã fix cách render để Web mượt hơn.

Yêu cầu tích hợp model aggregator (AI/ML API) cho nhiều lựa chọn model hơn.

## 8. Backlog & Roadmap

Roadmap dài hạn: browser automation (#293, priority high).

Backlog: dọn PR cũ tháng 3, update deps, fix nhỏ DuckDuckGo và MiniMax-M4. Không có milestone công bố.

---

**Nhận xét:** ngày yên tĩnh, focus bảo trì. Browser automation vẫn là tính năng được chờ đợi nhất.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 2026-12-12

## 📊 Tóm tắt hôm nay

Ngày bảo trì chủ yếu: đóng 4 bug fix (git config conflicts, umask, Slack verify, Codex pin), 2 PR infrastructure mới (proxy forwarding, snapshot-before-stop). Không có release. Focus vào hardening và edge case từ developer environments khác nhau.

## 🚀 Releases

Không có.

## 📈 Tiến độ dự án

**Merged/Closed:**
- **#4567**: Fix git `tag.gpgSign` block trong update flow — tắt gpg signing cho backup tag
- **#4091**: Fix umask 002 fail trong group-skills test — pin file mode 644 cho fixture
- **#4288**: Fix Slack webhook mode không đếm là "set up" trong verify
- **#4670**: Pin Codex 0.177.1 cho GPT-6.3 Astra access với ChatGPT login
- **#4618**: Fix `fetch.prune=true` break release.test.ts — isolate git config trong test
- **#4146**: Test pin web-flow branch date để `stale.yml` đọc author date đúng

**Open - Active:**
- **#4669** 🔥: Forward host proxy vào per-group Docker build (fix apt-get fail behind corporate proxy)
- **#4484**: Check disk space *trước* khi stop service trong update cutover (tránh downtime khi disk full)
- **#4660**: Recover Claude chat sau safeguard refusal (hiện tại một refusal brick session đến khi `/clear`)
- **#4666**: Stop track `.claude/scheduled_tasks.lock` (file lock local làm update refuse run)

**Open - Feature:**
- **#3726 + #4218**: Proton Mail qua Bridge (skill + adapter, split thành 2 PR theo review request)

**Xu hướng:**
- Heavy focus edge cases từ varied developer setups (git config, umask, proxy, disk space)
- Infrastructure PRs thêm pre-flight checks và error recovery
- Channel expansion tiếp tục (Proton Mail)

## 💬 Điểm nổi bật cộng đồng

**#4074** (1 👍): umask 002 block `/update-nanoclaw validate` — dev env diversity catching production assumptions

**#4668**: Corporate proxy block per-group image builds — common enterprise pain point

Interaction thấp (most 0 comments/reactions) — maintainer-driven bugfix cycle, chưa có community discussion threads.

## 🐛 Ổn định & Bugs

**Đã fix:**
- Git config variations (`tag.gpgSign`, `fetch.prune`) không còn break workflows
- Umask != 022 environments work
- Slack webhook mode đúng status

**Đang fix:**
- **#4668 → #4669**: Proxy-behind deployments
- **#4660**: Claude session recovery sau refusal
- **#4666**: Accidental lock file tracking

**Mới báo cáo:**
- **#4671**: pnpm install security hardening (follow-up #4049 comment)

Pattern: catching environment assumptions (git config, umask, proxy) thay vì core logic bugs.

## ✨ Yêu cầu tính năng

**#3726 + #4218**: Proton Mail integration qua Bridge — đang review, split thành skill (main) + adapter (channels branch)

Không có feature request mới trong 24h.

## 🗣️ Phản hồi người dùng

Minimal feedback volume. Issues filed bởi contributors với local repro cases, không có user experience reports hay support threads.

## 🗓️ Backlog & Roadmap

**Immediate:**
- Merge proxy fix (#4669)
- Review snapshot-before-stop (#4484)
- Decide on Claude recovery strategy (#4660)

**Next:**
- Finish Proton Mail merge (2-PR sequence)
- Address hardening comment (#4671)

**Trend:** Prioritizing deployment robustness (proxy, disk checks, config isolation) over feature velocity. Preparing for heterogeneous production environments.

---

**Takeaway:** Maintenance day. 6 bugs closed from git/filesystem edge cases. Infrastructure PRs add defensive checks. Low community noise = stable usage or small active userbase. Proton Mail waiting in wings.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# Báo cáo NullClaw - 12/12/2026

## 1. Tóm tắt hôm nay

Dự án im lặng. Chỉ có 1 issue mới báo lỗi cron delivery. Không có PR, không có release, không có hoạt động cộng đồng nổi bật.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**Không có PR mới** → không có code changes đang được xem xét.

**Issue #1097** (mở 11/12):
- Cron agent gửi message sai topic trong Telegram forum
- Config `delivery_thread_id` bị ignore
- Message rơi vào General thay vì topic được chỉ định
- Cron job báo `ok` nhưng delivery sai → silent failure nguy hiểm
- Chưa có developer response hay assignment

Xu hướng: Dự án đang trong giai đoạn maintenance thụ động, không có feature development tích cực.

## 4. Điểm nổi bật cộng đồng

Không có. Issue #1097 không có upvote hay comment → vấn đề chưa ảnh hưởng nhiều user hoặc cộng đồng nhỏ.

## 5. Ổn định & Bugs

🐛 **Lỗi delivery routing (Issue #1097)**:
- **Mức độ**: Vừa đến cao
- **Nguyên nhân khả năng cao**: Logic xử lý `delivery_thread_id` không được implement đúng cho Telegram forum
- **Impact**: User không nhận thông báo đúng nơi, nhưng cron báo success → khó debug
- **Trạng thái**: Chờ maintainer triage

Không có bugs critical khác được báo trong 24h.

## 6. Yêu cầu tính năng

Không có feature request mới.

## 7. Phản hồi người dùng

Rất ít tương tác:
- @hermesraffnet báo bug nhưng chưa được response
- Không có discussion hay feedback khác
- Mức độ engagement thấp cho thấy user base nhỏ hoặc không active

## 8. Backlog & Roadmap

Không có thông tin roadmap public từ data hiện tại.

**Dự đoán ưu tiên tiếp theo**:
- Fix issue #1097 (nếu team vẫn maintain)
- Triage backlog issues cũ hơn (không có trong data 24h)

---

**Kết luận**: NullClaw đang trong trạng thái bảo trì tối thiểu. Một bug mới về Telegram delivery chưa được xử lý. Không có dấu hiệu phát triển tính năng mới hoặc hoạt động cộng đồng sôi nổi.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# Báo cáo IronClaw ngày 2026-12-12

## 1. Tóm tắt hôm nay

Không có hoạt động mới. Dự án yên ắng - không release, không PR merge, không issue mới. Có 1 cập nhật nhỏ trên issue #4030 từ ngày hôm qua về bug CPU cao.

## 2. Releases

Không có.

## 3. Tiến độ dự án

Không có PR nào được merge hay cập nhật trong 24h qua. Dự án đang ở giai đoạn ít hoạt động.

## 4. Điểm nổi bật cộng đồng

Không có tương tác đáng kể. Issue #4030 chỉ có 1 comment, 0 reactions.

## 5. Ổn định & Bugs

**Issue #4030** - Bug nghiêm trọng đang mở:
- **Triệu chứng**: Discord channel ngừng trả lời, tokio workers ăn 100% CPU
- **Môi trường**: Local deployment, systemd service, Discord WASM channel
- **Thời điểm phát hiện**: 2026-05-25 (7 tháng trước)
- **Trạng thái**: Vẫn mở, cập nhật gần nhất 2026-12-11
- **Tác động**: Nghiêm trọng - service ngừng hoạt động nhưng process không crash, khó phát hiện

Bug này chưa được fix sau 7 tháng, cho thấy vấn đề khó chẩn đoán hoặc dự án thiếu maintainer chủ động.

## 6. Yêu cầu tính năng

Không có feature request mới.

## 7. Phản hồi người dùng

Rất ít tương tác. Issue #4030 được báo từ người dùng internal (@sanghyunna) nhưng không có response từ maintainers hay cộng đồng khác.

## 8. Backlog & Roadmap

Không có thông tin mới về roadmap. Bug #4030 nằm trong backlog lâu chưa xử lý.

---

**Nhận định**: Dự án trong trạng thái bảo trì thấp. Bug CPU pinning nghiêm trọng bị bỏ qua 7 tháng. Không có hoạt động phát triển tích cực. Có thể dự án đã chuyển sang maintenance mode hoặc team chuyển focus sang hướng khác.

</details>

<details>
<summary><strong>Qwen-Paw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# Báo cáo QwenPaw 2026-12-12

## 🎯 Tóm tắt hôm nay

Release beta.3 vừa ship. Closed 10+ stale issues/PRs cross-platform bugs. Chủ yếu polish Desktop ổn định (Windows/macOS path bugs, single-instance guard, ffmpeg detection), memory/storage plugin chuẩn bị merge, và fix context overflow handling nhiều provider.

---

## 🚀 Releases

### **v2.3.1-beta.3** (2026-12-11)
- Nightly CI verify desktop build để tránh regression
- Fix beta.2 artifact corruption qua #9041
- Prefill new chat từ prompt links
- Recovery loop stop cơ chế (#8957)
- **Bản beta chờ verify 4h** — issue #9208 tracking install smoke test

---

## 📈 Tiến độ dự án

### Merge/đang xử lý ưu tiên:

**Desktop stability sweep (closed nhiều hôm nay):**
- ✅ #9212: macOS Whisper tìm Homebrew ffmpeg (`/opt/homebrew/bin`)
- ✅ #9211: test_app skip symlink khi Windows thiếu privilege
- ✅ #9210: STRATA 400 "prompt leaves no room" giờ trigger Scroll recovery
- ✅ #9197: Windows verbatim path (`\\?\`) QQ attachment fix
- ✅ #8000: double-launch kill first instance → added single-instance guard
- ✅ #6534: NSIS installer false-positive "still running" loop fixed
- ✅ #7312: Python subprocess hang trên Windows stdin pipe → `stdin=DEVNULL`

**Plugin & storage:**
- 🔄 #9154 (Under Review): pluggable session storage contract — SQLite default, provider-specific config. Chờ review cuối.
- 🔄 #8376 (Under Review): PowerContext v1.6.2 prepared-context + Artifact APIs — topic/atomic memory, reusable profiles

**Runtime & infra:**
- 🔄 #8719 (XXL): runtime `QWENPAW_BASE_PATH` cho reverse-proxy (nginx `/qwenpaw`)
- 🔄 #8770 (XL): reject chats until startup complete → tránh agent build với tools=1 half-state
- 🔄 #8935 (XXL): adopt running llama-server và bind job — tránh orphan process

**Console & harness:**
- 🔄 #9165 (XXL): switch Harness in-chat (native agent ↔ Codex ↔ Claude Code), per-chat model selection
- ✅ #9207: persist background task records + notify chat on completion
- ✅ #9213: parallel `chat_with_agent` calls trong 1 response (independent tasks)

**Provider & recovery:**
- ✅ #9203: ignore non-field provenance khi refresh metadata từ `models.dev/api.json`
- ✅ #9198: recover từ 403 `video_not_available` — fallback video → text+image
- ✅ #9200: cancel tool không re-execute
- ✅ #9205: mixed naive/aware datetime schedule bounds (local `run_at` + UTC `repeat_until`) comparision fixed

**Channel & messaging:**
- ✅ #8630: partial channel update giữ `enabled` state
- ✅ #9197: QQ attachment auth + local `file://` URL parsing

**Other:**
- ✅ #7119: master key file `.master_key` giờ tạo với `0o600` (owner-only)
- ✅ #9201/#9202: test fixture cleanup (SQLite connection, plugin file replacement race)
- ✅ #9185: ACP per-turn token usage

---

## ⭐ Điểm nổi bật cộng đồng

**Requests có interaction:**
- #9134 (2💬): multiple agent parallel tool calls — hiện đang ship qua #9213
- #9191 (2💬): UX MCP Tools panel — panel đóng sau mỗi switch, phải re-click re-scroll
- #6831 (2💬): macOS Whisper ffmpeg detection — fixed #9212

**User pain points (closed today):**
- #7339 (3💬): Desktop auto-scroll lock toggle — đã closed, ngầm hiểu đã xử lý hoặc planned
- #4764 (3💬): Desktop mở web link quay không lại — navigation issue
- #4744 (3💬): macOS Intel chip support query

---

## 🐛 Ổn định & Bugs

### Đang fix:
1. **Background tasks mất sau restart** (#9206/#9207) — đã merged, task giờ persist + notify chat
2. **Context overflow không detect STRATA** (#9209/#9210) — merged, giờ recognize 400 "leaves no room"
3. **QQ/Windows path bugs** (#9197) — merged verbatim path handling
4. **Console startup fail** (#9204) — user report container deploy 10.12.166.20:8088, chưa root cause

### Closed bugs hôm nay:
- Desktop double-launch (#8000)
- NSIS installer loop (#6534)
- Python subprocess hang Windows (#7312)
- ffmpeg not found macOS (#6831)
- Video 403 recovery (#9198)
- Schedule comparison naive/aware (#9205)
- Tool cancel re-execute (#9200)
- Master key permission (#7119)

**Đánh giá:** Sprint cleanup sweep — nhiều Windows/macOS edge cases polished. Desktop stability cải thiện đáng kể.

---

## 💡 Yêu cầu tính năng

1. **Multiple parallel agent calls** (#9134) → ship qua #9213
2. **MCP Tools panel UX** (#9191) → open, chưa assign
3. **Auto-scroll lock Desktop** (#7339) → closed, likely backlog
4. **Pluggable session storage** (#9154) → under review, sắp merge
5. **Harness switching** (#9165) → under review, Codex/Claude Code integration
6. **Runtime base-path** (#8719) → reverse-proxy deployment
7. **Offline Docker image with Office/PDF** (#8328) → first-time contributor, long-running

---

## 💬 Phản hồi người dùng

- **macOS Intel support** (#4744): vẫn chưa rõ Tauri build có ship Intel binary
- **Console startup fail container** (#9204): user Trung Quốc deploy Docker, 8088 port forward, error "控制台启动失败" — cần investigate log
- **Desktop navigation**: mở link web quay lại khó (#4764) — UX flow chưa smooth

Sentiment: community nhỏ nhưng engaged. Contributor first-time nhiều (#9205, #9213, #8328). Maintainer responsive — close/merge nhanh.

---

## 🗺️ Backlog & Roadmap

**Sắp merge (Under Review):**
- Session storage plugin (#9154)
- PowerContext 1.6.2 (#8376)
- Runtime base-path (#8719)
- Harness switch (#9165)
- Adopt llama-server (#8935)
- Startup gate (#8770)

**Long-running:**
- CLI `qwenpaw doctor` (#3371) — diagnostic tool, stale
- Offline Docker image (#8328) — first-time contributor, slow progress
- Cron & inbox refactor (#4210) — closed nhưng trace perf batch append ship (#4493)

**Post-beta.3:**
- Verify release desktop → stable 2.3.1
- MCP Tools UX polish (#9191)
- Console container startup failure (#9204) investigate

**Tech debt:**
- Master key permission (#7119) → merged, security baseline đã OK
- Test stability Windows symlink/fixture cleanup → merged
- Provenance metadata crash (#9203) → merged

**Trend:** focus Desktop stability, plugin system mở rộng (storage, harness), và ổn định core recovery/context handling. Beta cycle verify kỹ trước stable.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*