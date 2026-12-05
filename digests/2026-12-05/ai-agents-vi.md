# Bản tin Hệ sinh thái Hermes Agent 2026-12-05

> Issues: 455 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-05 02:00 UTC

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

# Báo cáo Hermes Agent - 2026-12-05

## 1. Tóm tắt hôm nay

Phát hành canary v0.23.6. Hoạt động tập trung Desktop UI polish (11 PR redesign), sửa lỗi session management, MCP OAuth webapp. Không có issue mới quan trọng.

## 2. Releases

**canary.20261204T064749Z-v0.23.6** (2026-12-04)
- Desktop app cho macOS (Apple Silicon), Windows x86-64
- Pre-release canary, nightly build
- Change log không có trong dữ liệu

## 3. Tiến độ dự án

**PR hoạt động chính:**

**Desktop UI (Portal redesign) - 11 PR:**
- #164203: sửa compact sticky-prompt, edge fade chỉ hiện khi straddle
- #164263: giữ trạng thái ẩn chat list khi chuyển trang
- #164267: routine runs không xuất hiện trong Recent activity
- #164260: Command Center vào Settings → Usage & System
- #164327: tooltip hiện full title cho label bị truncate
- #164328: auto-fix lint/format
- #164333: retry Bot Screen status check, giữ secondary socket sống
- #164334: share `toggleBotScreenAutoOpen` helper
- #164335: Release hint pill theo rail drag
- #164337: anchor Windows right-panel toggle đúng edge
- #164338: hiện backend update track trong About
- #164340: breadcrumb Settings giữa không clickable
- #164341: agent artwork actions align một hàng
- #164356: flag restart-required khi enable plugin

**Session & compression:**
- #164352: sửa lỗi #132165 - message gõ mid-turn lưu sai thành opening request
- #144701: bounded control read thoát serial queue
- #164354: tool output preview (2KB) trên initial page, expand on-demand → giảm 87% load

**MCP & Auth:**
- #164358: Webapp MCP OAuth dùng gateway public callback (salvage #157470)
- #163952: refactor MCP globals → typed MCPRuntimeStore, xóa 7 module legacy (23→16)
- #163554: catalog add personae 2.14.5
- #164350: catalog add sortviral (TikTok/Instagram/YouTube MCP)

**Security & tools:**
- #164362: webhook verify Foil `t=/v1=` lifecycle signatures
- #164360: web_extract cho phép news URL có path slug bắt đầu key prefix (sửa #164266)
- #164359: Skill Store 33 vào Skills Hub source
- #164355: Review pane git diff plain output (sửa `color.ui=always` repos)

**Closed PR:**
- #125638: SearXNG JSON request gửi browser user agent
- #131537: tool call non-object arguments không làm stuck chat
- #94293: Matrix honor NO_PROXY cho homeserver host
- #146305: Desktop xóa conversation mà gateway đã reap runtime

## 4. Điểm nổi bật cộng đồng

**Issue có nhiều bình luận:**

- **#143379** (128 comments): RFC doc-chain substrate - read, governance, compaction. Thảo luận kiến trúc dài, chưa có resolution.
- **#45983** (14 comments): chatloop trong skill-heavy profiles (247 skills) do bg-review + Compressor collision. P3 bug chưa fix.
- **#54572** (12 comments): patch tool replace mode edit sai region khi old_string không exact match. P2 bug chưa fix.
- **#69310** (10 comments): Signal adapter health check hit nonexistent endpoint `/api/v1/check`. P2, needs-decision.
- **#67458** (10 comments): `-w/--worktree` bị ignore trong one-shot mode, commit vào current branch. P3 compatibility risk.
- **#66255** (10 comments): Gateway DB session recovery bypass reset policy, session immortal. P2 session-state risk.

**Vấn đề người dùng quan tâm:**
- Signal platform adapter broken (endpoint không tồn tại, SSE stream không hoạt động) - #69310, #32337, #71636
- MCP OAuth/integration issues - nhiều PR sửa tuần này
- Desktop UI/UX polish - 11+ PR redesign
- Session management bugs (recovery, delegation, compression)

## 5. Ổn định & Bugs

**Bug đang fix:**

**P2 (High priority):**
- #54572: patch tool fuzzy match edit sai region
- #69310: Signal health check endpoint không tồn tại
- #66255: Gateway session recovery bypass policy
- #62553: Gateway v0.18 open-policy false-positive trên weixin/iLink
- #60388: `max_tokens` settings bị drop
- #47719: DeepSeek cache efficiency mất 48% do `api_mode` bị discard
- #29023: WhatsApp reply-to-bot detection fail (device suffix mismatch)
- #40979: `model.context_length` không re-read sau `/model` switch
- #37632: `hermes -z` one-shot crash SIGABRT exit 134 (Honcho memory daemon)
- #32337, #71636: Signal adapter SSE endpoint không hoạt động
- #164352 (PR merged): message mid-turn lưu sai
- #144701 (PR open): control read blocked trên serial queue

**P3 (Medium priority):**
- #45983: chatloop trong skill-heavy profiles
- #68682: Holographic memory crash dimension mismatch
- #35763: Hindsight memory provider re-init lặp
- #72981: Honcho install fail permission denied

**Rủi ro:**
- `sweeper:risk-message-delivery`: 6 issues (WhatsApp, Signal, Feishu, Google Chat)
- `sweeper:risk-session-state`: 6 issues (compression, delegation, gateway recovery)
- `sweeper:risk-compatibility`: 7 issues (config, install, CLI flags)
- `sweeper:risk-security-boundary`: 2 issues (container bypass, auth)

## 6. Yêu cầu tính năng

**Merged/In-progress:**
- #161288: opt-in fallback trên usage-window plan limit (Nous)
- #164354: tool output preview on-demand expand
- #164338: hiện backend update track trong About UI
- #164327: tooltip cho truncated labels
- #164359, #164350: Skill Store 33 & sortviral vào catalog

**Open requests (từ issues):**
- #60535: French translations (README, docs)
- #39056: docs conflict về cron fallback providers
- #63339: docs thiếu `transform_tool_result` hook

## 7. Phản hồi người dùng

**Pain points:**
- Signal platform adapter hoàn toàn broken (#69310, #32337, #71636) - upstream API changed
- MCP OAuth không hoạt động webapp mode - sửa trong #164358
- Desktop UI rough edges nhiều - redesign polish tuần này 11 PR
- Session management unstable (recovery, delegation, compression amplification)
- Skill-heavy profiles (>200 skills) gặp chatloop #45983
- Local model workflows bị break khi cron job refuse model change #67490

**Positive feedback:** không có trong dataset hôm nay (chỉ bugs/features)

**Sentiment:** nhiều bug P2 chưa fix, nhưng team active ship fixes (30 PR trong 2 ngày)

## 8. Backlog & Roadmap

**Immediate (đang fix):**
- Desktop redesign polish (11 PR merged/in-review)
- MCP OAuth webapp fix (#164358)
- Session management stability (#164352, #144701)
- Performance (tool output preview #164354)

**Backlog P2 chưa động:**
- Signal adapter (#69310, #71636) - cần upstream API fix
- WhatsApp reply detection (#29023)
- DeepSeek cache efficiency (#47719)
- Gateway session recovery policy (#66255)
- Patch tool fuzzy match (#54572)

**Backlog P3:**
- Skill-heavy profile chatloop (#45983)
- Holographic memory (#68682)
- Documentation gaps (#39056, #63339, #60535)

**Long-term (RFC):**
- #143379: doc-chain substrate architecture (128 comments, chưa resolved)

**Trend:** focus Desktop UI/UX, session stability, MCP ecosystem. Signal platform tạm bỏ qua (upstream issue). Nhiều refactor MCP codebase tuần này.

---

## So sánh hệ sinh thái chéo

# Báo cáo So sánh Hệ sinh thái AI Agent - 2026-12-05

## 1. Tổng quan Hệ sinh thái

Hệ sinh thái AI agent ngày 2026-12-05 cho thấy **sự phân hóa rõ rệt** giữa các dự án:

**🔥 Dự án sôi động (>20 PR/ngày):**
- **NanoBot**: 25 PR merged, focus WebUI accessibility/performance sprint
- **Hermes Agent**: 11 PR Desktop redesign, MCP OAuth, session fixes
- **OpenClaw**: 11 PR merged, 30 open, chủ yếu bugfix stability

**⚙️ Dự án refactor nội bộ:**
- **Zeroclaw**: 50 PR (chủ yếu internal team), runtime architecture overhaul
- **QwenPaw**: 41 PR, Windows compatibility + legacy migration cleanup

**🐌 Dự án ít động:**
- **PicoClaw**: 3 PR (backlog cleanup + hotfixes)
- **NanoClaw**: 2 PR (image refresh automation)

**💀 Dự án ngủ đông:**
- **NullClaw, IronClaw**: không hoạt động

---

## 2. Bảng So sánh Hoạt động

| Dự án | Issues | PRs | Releases | PR merged/ngày | Tương tác cao nhất | Mức độ external contributor |
|-------|--------|-----|----------|----------------|-------------------|---------------------------|
| **Hermes Agent** | 455 | 500 | 1 | ~11 | 128 comments (#143379 RFC) | Trung bình (mix internal/external) |
| **OpenClaw** | 127 | 500 | 0 | ~11 | 18 comments (#205456 memory trust) | Cao (community bugs) |
| **NanoBot** | 6 | 38 | 0 | **25** | 4 comments (#6833 image processing) | Rất cao (external feature PRs) |
| **Zeroclaw** | 3 | 50 | 0 | 50 (!) | 4 comments (#12697 runtime split) | **Thấp** (mostly @NiuBlibing) |
| **PicoClaw** | 2 | 7 | 0 | 1 | 2 comments (#3475 chat lag) | Trung bình |
| **NanoClaw** | 4 | 3 | 0 | 1 | 0 comments | **Rất thấp** |
| **QwenPaw** | 15 | 41 | 0 | 15-20 | 41 comments (#8409 QQ streaming) | Cao (enterprise fork #8959) |
| **NullClaw** | 0 | 0 | 0 | 0 | - | Không hoạt động |
| **IronClaw** | 0 | 0 | 0 | 0 | - | Không hoạt động |

**📊 Phân nhóm:**
- **Tier 1 (>15 PR/ngày)**: NanoBot (25), Zeroclaw (50 internal), QwenPaw (20)
- **Tier 2 (10-15 PR/ngày)**: Hermes Agent (11), OpenClaw (11)
- **Tier 3 (<5 PR/ngày)**: PicoClaw (1), NanoClaw (1)
- **Tier 4 (dormant)**: NullClaw, IronClaw

---

## 3. Vị thế Hermes Agent

### Điểm mạnh

✅ **Canary release model**: nightly build macOS + Windows (v0.23.6)  
✅ **Desktop-first strategy**: 11 PR redesign Portal UI trong 1 ngày  
✅ **MCP ecosystem leader**: refactor MCPRuntimeStore, OAuth webapp, 7 module legacy cleanup  
✅ **RFC-driven architecture**: issue #143379 (128 comments) doc-chain substrate discussion  
✅ **Multi-platform mature**: WhatsApp, Telegram, Signal, Matrix, Feishu, Google Chat adapters

### Điểm yếu

❌ **Signal adapter broken** (#69310, #71636) - endpoint không tồn tại, chưa fix  
❌ **Session management unstable**: 6 issues `risk-session-state`, compression bugs  
❌ **Backlog P2 lớn**: 15+ issues chưa động (WhatsApp reply, DeepSeek cache, patch tool)  
❌ **External contributor rate trung bình**: không có nổi bật như NanoBot/OpenClaw

### So sánh với competitors

| Tiêu chí | Hermes | NanoBot | OpenClaw | Zeroclaw | QwenPaw |
|----------|--------|---------|----------|----------|---------|
| **Desktop app** | ✅ macOS/Win | ✅ managed window | ❌ | ⚠️ opt-in macOS tool | ⚠️ Platform Web |
| **MCP integration** | ✅ leader | ✅ proxy + catalog | ⚠️ globals | ✅ tool description fence | ❌ |
| **Multi-platform chat** | ✅ 6+ adapters | ✅ Matrix/Telegram | ✅ WhatsApp/Telegram/Signal | ✅ Telegram | ✅ QQ/Feishu |
| **Local model** | ✅ Ollama/llmman | ✅ llmman | ✅ Ollama | ❌ | ⚠️ Aliyun Token Plan |
| **Session stability** | ⚠️ bugs | ✅ ổn định | ⚠️ memory loss | ✅ native refactor | ⚠️ bloat 30x |
| **Release cadence** | ✅ nightly canary | ❌ trunk | ❌ trunk | ❌ trunk | ❌ trunk |

**Hermes vị trí**: **Tier 1 mature platform**, dẫn đầu MCP + Desktop + multi-platform, nhưng session stability + adapter reliability cần urgent fix.

---

## 4. Hướng Kỹ thuật Chung

### Trend được nhiều dự án áp dụng

#### 🧠 **MCP (Model Context Protocol)**
- **Hermes**: leader, refactor MCPRuntimeStore, OAuth webapp, catalog expansion (Skill Store 33, sortviral)
- **NanoBot**: MCP proxy auto-apply, skill discovery từ `.agents/skills/`
- **Zeroclaw**: MCP tool description fencing (security), runtime split plan
- **OpenClaw**: MCP globals, chưa typed store

➡️ **MCP trở thành standard** cho agent extensibility. Hermes + NanoBot dẫn đầu, Zeroclaw ưu tiên security boundary.

#### 🖥️ **Desktop-first UX**
- **Hermes**: 11 PR redesign Portal (compact sticky-prompt, Command Center vào Settings, breadcrumb, rail drag)
- **NanoBot**: 10 PR WebUI polish (accessibility, performance, split-pane UX)
- **Zeroclaw**: macOS computer_use tool (controversial, gated)
- **QwenPaw**: Platform Web App (mobile + desktop parity)

➡️ **Shift từ CLI/web → native-like desktop experience**. Hermes + NanoBot aggressive polish, Zeroclaw thận trọng (security review).

#### 📦 **Session State Management**
- **Hermes**: session compression bugs, gateway recovery bypass (#66255)
- **OpenClaw**: 7 PRs session state fixes (search, transcript, memory loss)
- **NanoBot**: multi-home gateway, archived history compression (#6960)
- **QwenPaw**: transcript bloat 30x (#9061), pagination 400 với legacy IDs

➡️ **Shared pain point**: session persistence + migration + compaction. Chưa ai giải quyết hoàn toàn. NanoBot approach (archived compression) promising.

#### 🔐 **Security Hardening**
- **Zeroclaw**: 17 RUSTSEC wasmtime advisories patched, MCP tool description injection fence, SHA256 bypass fix
- **Hermes**: webhook Foil signature verify, web_extract path slug validation
- **NanoBot**: credential exposure avoidance (file/env đều leak plaintext - #6992 proposal secret boundary)

➡️ **Supply chain security ưu tiên cao**. Zeroclaw proactive (wasmtime 48.0.11), Hermes reactive (webhook verify).

#### 🌐 **Multi-provider Ecosystem**
- **Hermes**: DeepSeek cache issue, model context_length re-read bug
- **NanoBot**: MiniMax-M4 add (#6983), usage frame cache count tolerance
- **PicoClaw**: MiniMax-M4 direct provider (#3485), DuckDuckGo fix
- **NanoClaw**: Antigravity CLI skill (#4442), QwenCloud integration request (4 tháng chưa triage)
- **QwenPaw**: Aliyun Token Plan decision model (#9021)

➡️ **Provider proliferation**. MiniMax-M4 hot (3 dự án thêm cùng tuần). Local model (Ollama/llmman) + cloud hybrid standard.

---

## 5. Điểm Khác biệt

### Chiến lược

| Dự án | Focus | Phong cách release | Contributor model |
|-------|-------|-------------------|-------------------|
| **Hermes** | Enterprise platform (multi-chat, MCP, Desktop) | Nightly canary | Mix internal/external |
| **NanoBot** | Developer experience (CLI, local-first, accessibility) | Trunk-based | **Community-driven** (external PRs chủ đạo) |
| **OpenClaw** | Stability + multi-platform chat | Trunk-based | Community bugs → maintainer fix |
| **Zeroclaw** | Architecture refactor (runtime split, ACP cutover) | Trunk-based | **Internal team** (@NiuBlibing chain PRs) |
| **QwenPaw** | Enterprise adoption + Windows parity | Trunk-based | Mix (enterprise fork #8959) |
| **PicoClaw** | Web chat polish + provider integrations | Trunk-based | Individual contributors (backlog) |

**Hermes unique**: duy nhất nightly release + RFC-driven (128 comments #143379). Enterprise-grade nhưng session bugs undermine reliability.

### Tính năng đặc trưng

#### **Hermes**
- 🏆 MCP OAuth webapp (salvage #157470 → #164358)
- 🏆 Skill Store catalog (33 skills, sortviral TikTok/Instagram/YouTube MCP)
- 🏆 Multi-platform mature (6+ chat adapters)
- ❌ Signal broken, session recovery bypass

#### **NanoBot**
- 🏆 Multi-home gateway (`--home test1` và `--home test2` parallel)
- 🏆 Ctrl+C trong `--classic` ngắt turn, không exit CLI (#6985)
- 🏆 Secret boundary proposal (#6992 - architecture insight)
- 🏆 Skill discovery `.agents/skills/` auto-load

#### **OpenClaw**
- 🏆 Matrix cross-room agent wake (#141064 P2 request)
- 🏆 Doctor results UI per-check records (#212297)
- ❌ Cloud worker reclaim issues (#205762, #209611)

#### **Zeroclaw**
- 🏆 Native session execution refactor (7 PR chain @NiuBlibing)
- 🏆 Wasmtime 17 RUSTSEC patched same-day (#13066)
- 🏆 Perplexity search provider (#13061 @andrewmadson-pplx)
- ⚠️ Computer_use tool controversial (security review blocking)

#### **QwenPaw**
- 🏆 Enterprise fork đang production (#8959 - legal clearance chờ upstream)
- 🏆 Windows pre-commit fix (#9049, #9068, #8993)
- ❌ Transcript bloat 30x migration bug (#9061)

**Insight**: Hermes + NanoBot focus **developer UX** (MCP, CLI, Desktop). Zeroclaw focus **architecture correctness**. OpenClaw + QwenPaw focus **production stability**.

---

## 6. Mức độ Trưởng thành Cộng đồng

### Chỉ số engagement

| Dự án | External PRs | Top issue comments | Bug report quality | Enterprise adoption signal |
|-------|--------------|-------------------|-------------------|---------------------------|
| **Hermes** | Trung bình | 128 (#143379 RFC) | Chi tiết (repro steps) | ✅ (nightly release, multi-platform) |
| **NanoBot** | **Cao** | 4 (#6833) | Rất chi tiết + self-fix (#3476 @momomobinx) | ⚠️ (developer-focused) |
| **OpenClaw** | Cao | 18 (#205456) | Chi tiết + logs | ⚠️ (cloud worker complexity) |
| **Zeroclaw** | **Rất thấp** | 4 (#12697) | Internal discovery | ❌ (community passive) |
| **QwenPaw** | Cao | 41 (#8409) | Chi tiết + enterprise fork (#8959) | ✅ (enterprise user đang prod) |
| **PicoClaw** | Trung bình | 2 (#3475) | Chi tiết + self-fix | ❌ |
| **NanoClaw** | Thấp | 0 | Basic | ❌ |

### Phân tích

#### **Mature communities (>10 external contributors/tháng)**
- **NanoBot**: contributor tự discover + fix + PR (#3476 chat lag). Maintainer responsive. Best signal.
- **OpenClaw**: community report bugs chi tiết (#205456 memory trust), maintainer active review 15 PRs queue.
- **QwenPaw**: enterprise fork (#8959) + 41-comment iteration (#8409) cho thấy production use serious.

#### **Internal-driven (maintainer-heavy)**
- **Hermes**: RFC discussion sâu (128 comments), nhưng external contributor rate không nổi bật. Desktop redesign 11 PR likely internal team.
- **Zeroclaw**: 50 PR hôm nay, 7 PR từ 1 người (@NiuBlibing). Community im lặng (0 discussion threads).

#### **Early-stage/stagnant**
- **PicoClaw**: backlog cleanup (đóng 4 PR cũ từ Q1), contributor sporadic.
- **NanoClaw**: critical bug #4633 (7GB leak) chưa assign sau 24h. Issue #3232 (QwenCloud) 4 tháng không reply → **maintainer bandwidth crisis**.

---

## 7. Tín hiệu Xu hướng

### 🔮 Dự đoán 3-6 tháng tới

#### **1. MCP trở thành bắt buộc**
Hermes + NanoBot dẫn đầu, OpenClaw + Zeroclaw follow. Dự án không support MCP sẽ mất traction.

**Action cho Hermes**: maintain MCP leadership, ship OAuth webapp fix urgent (#164358), expand catalog (Skill Store 33 → 100+).

#### **2. Desktop app là battleground**
Hermes + NanoBot aggressive polish. Zeroclaw thận trọng (computer_use gated). QwenPaw Web App approach khác (responsive thay vì native).

**Winner**: dự án nào giải quyết **session stability + offline mode + cross-device sync** trước.

**Risk cho Hermes**: session bugs (#66255 recovery bypass, #45983 chatloop) undermine Desktop UX investment. Fix urgent.

#### **3. Local-first vs Cloud hybrid**
- **Local-first**: NanoBot (multi-home gateway, skill auto-discovery), PicoClaw (web chat)
- **Cloud hybrid**: Hermes (multi-platform adapters), OpenClaw (cloud worker issues), QwenPaw (enterprise Platform-Worker)

**Trend**: local dev + cloud deploy standard. Dự án pure-cloud (không local mode) sẽ struggle.

#### **4. Security sẽ differentiate**
Zeroclaw proactive (wasmtime patch same-day, MCP tool description fence). NanoBot insight hay (#6992 secret boundary). Hermes reactive (webhook verify).

**Next breach**: supply chain attack qua MCP plugin. Dự án nào có plugin verification + sandbox trước sẽ win enterprise trust.

#### **5. Windows parity không còn optional**
QwenPaw 4 PR Windows fixes hôm nay (#9049, #9068, #8993, #9031). Hermes ship Windows x86-64 build. NanoBot chưa rõ.

**Prediction**: 2027 Q1, Windows dev experience parity với macOS/Linux là table stakes.

#### **6. Session state là shared hard problem**
Mọi dự án gặp: Hermes (compression bugs), OpenClaw (memory loss), QwenPaw (bloat 30x), NanoBot (compaction limit #212774).

**Winner**: dự án nào ship **incremental sync + efficient compaction + migration-safe schema** trước. Hiện tại **không ai giải quyết tốt**.

**Opportunity cho Hermes**: nếu fix session stability + ship migration guide, có thể become reference implementation.

---

## 🎯 Khuyến nghị cho Hermes Agent

### 🚨 Urgent (1-2 tuần)
1. **Fix Signal adapter** (#69310, #71636) - platform hoàn toàn broken, ảnh hưởng trust
2. **Session recovery policy** (#66255) - bypass risk security boundary
3. **MCP OAuth webapp** (#164358) - đã merge, verify production

### 📈 High priority (1 tháng)
4. **Session compression stability** - 6 issues `risk-session-state`, consolidate fix
5. **WhatsApp reply detection** (#29023) - device suffix mismatch
6. **DeepSeek cache efficiency** (#47719) - 48% loss do api_mode discard
7. **Patch tool fuzzy match** (#54572) - edit sai region

### 🔬 Strategic (3 tháng)
8. **RFC #143379 doc-chain substrate** - 128 comments chưa resolved, cần decision
9. **Desktop redesign polish** - 11 PR merged, monitor user feedback
10. **MCP catalog expansion** - Skill Store 33 → target 100+ (like VS Code marketplace)
11. **Session state reference implementation** - opportunity differentiate vs competitors

### 📊 Metrics theo dõi
- **Signal adapter uptime** (hiện 0%)
- **Session recovery success rate** (track #66255 bypass frequency)
- **MCP OAuth webapp error rate**
- **External contributor PR acceptance rate** (tăng từ trung bình → cao như NanoBot)
- **P2 backlog age** (15+ issues chưa động, target <30 ngày)

---

## Kết luận

**Hermes Agent** ở vị trí **Tier 1 mature platform**, dẫn đầu MCP ecosystem + Desktop UX + multi-platform chat adapters. Release model (nightly canary) và RFC-driven architecture (128 comments #143379) cho thấy enterprise-grade ambition.

**Nhưng**: session stability bugs + Signal adapter broken + backlog P2 lớn đang **undermine reliability perception**. Nếu không fix urgent, risk mất traction về **NanoBot** (community-driven, stability tốt hơn) hoặc **QwenPaw** (enterprise adoption signal mạnh).

**Next 3 tháng critical**: fix session state + adapter reliability, hoặc Desktop UX investment sẽ bị waste do foundation không vững.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw - 2026-12-05

## 1. Tóm tắt hôm nay

Code cơm mắm. 30 PR open, 11 PR merged, nhiều fix session state + UI + gateway. Không release. Chủ yếu fix bug + improve stability.

## 2. Releases

Không release.

## 3. Tiến độ dự án

**Core fixes (đã merge):**
- #211634: Session search giờ nói rõ deleted chats không searchable 
- #212691: Update check npm trước khi start, tránh fail giữa chừng
- #212757: M4A transcription với Deepgram Flux fix index ở cuối file
- #212777: Build script refresh sau dashboard help change

**Active PRs (quan trọng):**
- #212783 [P2]: WhatsApp group history mất khi mention queue full - keep message
- #212773 [P2]: Chat Find mở Markdown section nhưng match nằm off-screen - scroll fix
- #212396 [P2]: PostgreSQL chat notes > search limit biến mất - save fix
- #212391 [P2]: First switch npm stable→dev fail migration - finish logic
- #212713 [P2]: Pull local model (Ollama/llmman) từ Settings UI
- #163267 [P2]: Same-channel thread recall không cần agent-wide visibility

**Bug pattern:**
- Session state issues: 7 PRs
- UI/UX friction: 10 PRs  
- Auth/model availability: 3 PRs
- Update/migration: 2 PRs

## 4. Điểm nổi bật cộng đồng

**Top issues theo comment (mới/active):**

1. #205456 [18 bình luận]: MEMORY.md/USER.md bị untrusted sau 2026.11.10 upgrade - không cách re-trust
2. #142116 [11 bình luận]: Telegram restart recovery fail, 300s stall rồi message loss
3. #155908 [6 bình luận]: Memory-wiki cleanup timeout → wiki corpus unavailable
4. #195478 [5 bình luận]: Config write wait on plugin turn không dùng → timeout

**Hôm nay:**
- #212758: WhatsApp mention queue reject → next turn quên previous messages (critical)
- #212721: ClawRouter catalog refresh update picker nhưng turns dùng stale availability
- #212774: Long-lived session pre-compaction flush fail sau 64MB/10k events

## 5. Ổn định & Bugs

**Critical (P1):**
- #212753: Gateway execute tools trước khi plugin register → bypass before_tool_call ~2s (security)
- #212721: Model availability stale sau catalog refresh
- #209611: Cloud→Gateway move stuck draining, retry fail disconnected supervisor
- #212237: macOS Talk abort (SIGABRT) với Bluetooth headset

**High priority (P2) đang fix:**
- Session state: 9 issues (memory loss, transcript, search)
- Message delivery: 5 issues (queue, replay, dispatch)
- Update failures: 3 issues (staging, package-doctor, package-update)
- UI glitches: 8 issues (Find, roles, progress cards)

**Pattern:**
- Cloud worker reclaim issues: #205762, #209611
- Context compaction problems: #212774
- WhatsApp group handling: #212758, #212783
- Local model setup gaps: #212379, #212383

## 6. Yêu cầu tính năng

**Active feature requests:**

- #212297 [P3]: Doctor results UI - per-check records, last-checked time, recheck button
- #141064 [P2]: Agent wake own sessions in other Matrix rooms (cross-session handoff)
- #212713 [P2 PR]: Pull local models từ Settings (Ollama/llmman) - đang review
- #212538 [P1 PR]: Recurring automation run as script khi không cần full model turn

**Community wants:**
- Better local model management
- Cross-session coordination
- Doctor/health monitoring UI
- Script-mode cho simple automations

## 7. Phản hồi người dùng

**Pain points:**

1. **Memory trust issues (#205456):** Không rõ cách re-trust MEMORY.md sau upgrade
2. **WhatsApp reliability (#212758):** Queue reject → forget previous context
3. **Update friction (#212631, #210001, #212627):** Nhiều failure trên environment khác nhau
4. **Local model setup (#212379):** Side chat fail "no utility model" với local-only
5. **Cloud worker complexity (#205762, #205716):** Reclaim fail, QuickJS unavailable

**Positive:**
- Community active file bugs với repro steps
- PR contributors từ outside (feature additions)
- Detailed issue reports với logs/traces

## 8. Backlog & Roadmap

**Từ PR/issue patterns:**

**Short-term (đang fix):**
- Session state stability (memory, search, transcript)
- WhatsApp/Telegram reliability 
- Update/migration robustness
- UI polish (Find, roles, progress)

**Mid-term (feature PRs active):**
- Local model management UX (#212713)
- Cross-channel session recall (#163267)
- Script-mode automations (#212538)
- Doctor UI improvements (#212297)

**Technical debt visible:**
- Context compaction limit (#212774)
- Plugin lifecycle timing (#212753)
- Cloud worker coordination (#205762, #209611)
- Transport state correlation (#212481)

**Security concerns:**
- #212753: Gateway tool execution trước plugin register
- #212115: Local channel plugins không verified sender
- #205456: Memory provenance trust system

Maintainers busy review queue: 15+ PRs waiting maintainer look. Community contribute rate tốt nhưng merge throughput cần tăng.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot 2026-12-05

## 🎯 Tóm tắt hôm nay

Ngày cực kỳ sôi động: **merge 25 PR**, đóng 2 issue chính, cộng đồng đề xuất tích hợp Lexmount và MiniMax-M4. Tập trung vào WebUI polish (accessibility, performance, UX), skill discovery, gateway stability.

---

## 📦 Releases

Không có release chính thức. 25 PR đều merge vào main trunk.

---

## 🚀 Tiến độ dự án

### WebUI: Performance + Accessibility Sprint
- **#6989** ⚡ Tăng tốc render/streaming/cold-start: bundle size giảm, SQL query tối ưu, React reconciliation cắt giảm
- **#6982** ♿ Cải thiện search accessibility: clear icon 44×44px, empty state có nút Clear, focus management
- **#6988** 🔔 Notifications hiện preview reply (opt-in), tránh phải mở lại tab
- **#6984** 🧹 Thống nhất search/form/motion feedback across app
- **#6991** 🎯 Chats panel mở khi hover, label ngắn gọn hơn
- **#6979** 📝 Text selection trong replies có border-radius 4px
- **#6977** 🗂️ Split-pane breadcrumb đơn giản hơn, click title để đổi pane
- **#6976** 📏 Split conversations scroll dưới shared composer (không còn khoảng trống)
- **#6963** 🎨 Glass dialog select menu alignment fix
- **#6978** 🔗 Add pane giữ nguyên workspace kế thừa

### Skills & Config
- **#6821** 📂 Discover `.agents/skills/` từ project root và `~/.agents/` → user không cần copy/install
- **#6990** 🔗 Support symlinked user skills trong restricted projects
- **#2475** ⚙️ Cho phép config exec allow/deny patterns theo user (đóng PR cũ)

### Gateway & CLI
- **#6974** 🏠 Multi-home gateway: `--home test1` và `--home test2` chạy song song, `gateway stop` chỉ dừng home đó
- **#6981** 🛑 Stop foreground gateway không signal caller process
- **#6985** ⌨️ Ctrl+C trong `--classic` ngắt turn, không thoát CLI (quan trọng cho SSH users)
- **#6960** 🗜️ Nén archived history trong gateway idle time (giảm DB size)

### Providers & Model Support
- **#6983** 🤖 Thêm MiniMax-M4 vào catalog (1M context, 131K output, text+image)
- **#6964** 🧮 Preserve replies khi usage frame có cache count lỗi (không throw ValueError)
- **#4645** 🔁 Hint repeated tool results từ lần thứ 3 trở đi

### Misc Fixes
- **#6987** 🎨 Xóa line dưới split-pane toolbar
- **#6975** 🚪 Ẩn Sign out trong desktop managed window
- **#6952** 🏷️ Ẩn session title khi switcher mở
- **#6956** 🔄 MCP proxy changes apply tự động (không cần Apply button)
- **#6958** 🚫 Ngăn accidental text selection trong token usage charts
- **#6961** ✅ Hiện successful CLI retries trong chat activity
- **#6968** 🧹 Prune duplicate guidance, enforce repo rules

---

## 🌟 Điểm nổi bật cộng đồng

### #6833 [P1] Inline image processing toggles (4 comments)
- **Vấn đề**: CPU bottleneck do `_inline_images` không cache, convert mọi format thành base64 PNG
- **Đề xuất**: toggle on/off, chọn format (JPEG/WEBP/PNG), cache layer
- Chưa có PR, nhưng được ưu tiên P1

### #6802 Lexmount Web Fetch integration (2 comments)
- **Lexmount DR** đề xuất thêm làm optional reader cho `web_fetch` (như Jina Reader)
- Đang thảo luận API design

### #6992 Secret boundary: use credential without reading it
- **Insight hay**: agent dùng được credential nhưng không đọc được plaintext
- Hiện tại mọi cơ chế đều expose value (file, env)
- Chưa có PR, cần architecture rethink

---

## 🐛 Ổn định & Bugs

### Đã fix
- **#6969** ✅ Tool argument error loop: model retry sai liên tục, hit timeout/max_runtime → đã đóng (có thể merge #4645 giải quyết phần này)
- **#6929** ✅ Cache count > prompt_tokens raise ValueError, destroy reply → fix #6964

### Đang monitor
- Không có issue P0/P1 đang mở ngoài #6833

---

## 🎁 Yêu cầu tính năng

1. **#6833** [P1] Inline image processing config (cache, format, toggle)
2. **#6992** Secret boundary mechanism (architecture design needed)
3. **#6802** Lexmount Web Fetch integration (đang evaluate)
4. **#6971** ✅ MiniMax-M4 support → đã merge #6983

---

## 💬 Phản hồi người dùng

- **SSH users**: Ctrl+C exit CLI rất khó chịu → fix #6985 giải quyết
- **Desktop users**: Sign out button trong managed window gây confusion → fix #6975
- **Split-pane users**: nhiều UX papercuts (breadcrumb, scroll, composer) → batch fix 6 PR
- **Performance**: cold start + streaming chậm → #6989 cải thiện đáng kể
- **Accessibility**: search controls nhỏ, focus management lỗi → #6982, #6984 fix

---

## 📋 Backlog & Roadmap

**Từ PR labels + issue priority:**

### P1 (Immediate)
- Inline image processing config (#6833)

### P2 (High)
- Compression archived history → merge rồi (#6960)
- WebUI accessibility/performance → đợt merge lớn xong
- MCP proxy UX → merge rồi (#6956)

### Investigating
- Secret boundary architecture (#6992)
- Lexmount integration (#6802)
- A2A protocol channel (#1368 - conflict, chưa merge)

**Xu hướng**: WebUI đang được polish rất chi tiết (accessibility, motion, performance). Gateway stability được ưu tiên cao (multi-home, signal handling, compression). Skills discovery workflow đơn giản hóa. Provider catalog mở rộng (MiniMax).

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo Zeroclaw - 2026-12-05

## 1. Tóm tắt hôm nay

Zeroclaw push 50 PRs ngày hôm nay, focus vào refactor runtime và session handling. Không có release. Activity chủ yếu từ internal team (@NiuBlibing lead với 7 PRs về session execution), cộng đồng external ít tương tác.

## 2. Releases

Không có release.

## 3. Tiến độ dự án

### Runtime refactor (stack lớn nhất)
@NiuBlibing mở 7 PRs chain về native session execution:
- #13068: transfer session execution qua RPC turn task boundary
- #13067: share native session source across entrance factories  
- #13065: share native session hub per daemon generation
- #13064: expose host session binding API
- #13063: scope agent turns qua session execution port
- #13060: keep tool rounds structured (drop XML carrier)
- #13059: preserve admitted loop turn identity
- #13058: install committed native contexts

Pattern: tách session handling ra khỏi runtime loop, chuẩn bị cho architecture cleaner. All PRs mới submit hôm nay, chưa review.

### Security fixes
- #13066: bump wasmtime 48.0.10→48.0.11 fix 17 RUSTSEC advisories (14 critical), @tidux
- #12950: fence/scrub/bound untrusted MCP tool descriptions (risk:high)
- #12953: anchor SHA256SUMS lookup exact filename, prevent regex bypass (risk:high)
- #12797: enforce emergency stop in daemon (#9390 phase 1), breaking change

### Desktop computer_use feature
PR #12776 (opt-in macOS computer_use tool) blocked on review feedback, spawn thêm 2 PRs:
- #13007: propose bounded holding-crate exception for runtime refactor
- #13010: add RFC #7155 confirmation primitives + zeroclaw.desktop.v1 protocol

Feature này controversial vì runtime dependency và security scope.

### ACP webchat cutover
#12654: wire ACP startup cutover, switch dashboard /ws/chat → /acp. Final layer cho migration. Chưa merge.

### Dependencies và tooling
- #12688 (CLOSED): standardize nextest install across CI
- #13033: respect release version precedence in update checks
- #13062: run op:// responsiveness check in subprocess (fix ENV pollution in tests)

## 4. Điểm nổi bật cộng đồng

**Không có interaction đáng kể.** Top issues/PRs by comments:
- #12697 (4 comments): tracker split zeroclaw-runtime into smaller crates
- #12746 (2 comments): chat box không focus sau reconnect
- #11677 (1 comment): SOP run resumed sau external approval mất tool authority record

External contributor PRs:
- #13061 (@andrewmadson-pplx from Perplexity): add Perplexity web search provider
- #13033 (@Alix-007): fix update version precedence

Cộng đồng passive. Most activity là internal team.

## 5. Ổn định & Bugs

### Critical security
- Wasmtime vulnerabilities (17 advisories, CVSS 9.8) patched #13066
- MCP tool description injection risk #12950
- SHA256 checksum bypass risk #12953

### User-facing bugs
- #12746: chat input không focus sau reconnect (S3 minor)
- #12992: whitespace artifacts tại tool-call stream seams
- Tool authority lost sau SOP external approval #11677 (cũ, chưa fix)

### Regression risks
- #12797 emergency stop enforcement là breaking change, cần migration path
- #12070: system prompt cap broken sau skill refresh, chưa merge

## 6. Yêu cầu tính năng

### New features merged hoặc in-progress
- #13061: Perplexity search provider (opt-in)
- #12776: macOS computer_use tool (gated, chờ review)
- #12371: Telegram edited_message support với latest-wins coalescing
- #12198: transcription default_provider fallback
- #12346: notify owner về unauthorized Telegram messages
- #12036: external rerank endpoint cho memory recall

### Infrastructure requests
- #12697: split zeroclaw-runtime (tracker, không phải feature mà là tech debt)

## 7. Phản hồi người dùng

Rất ít feedback từ users. Issues mở chủ yếu là internal discovery:
- #12746 từ operator reconnect use case
- #11677 từ SOP workflow testing

Không có discussion threads, bug reports từ production users, hoặc feature requests từ community trong 24h qua.

## 8. Backlog & Roadmap

### Active trackers
- #12697: runtime split (roadmap/epic) — nhiều PRs chain đang xử lý
- #9390: emergency stop enforcement — phase 1 (#12797) pending merge

### Dependencies blocked
- Computer_use feature (#12776) chờ:
  - Architecture decision về runtime holding-crate exception (#13007)
  - Desktop confirmation protocol ratification (#13010)
  
### Tech debt focus
Project hiện đang heavy refactor, ít feature work:
- 7 PRs về session execution architecture
- 3 PRs về cron/runtime decoupling (#13035 merged rồi close lại)
- Security hardening (MCP, install script, wasmtime)

Roadmap pattern: clean architecture trước scale. External contributions minimal.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 2026-12-05

## 🎯 Tóm tắt hôm nay

Ngày 05/12 chủ yếu dọn dẹp backlog. Đóng 4 PR cũ từ tháng 3-4 (#1551, #1559, #1560, #2516). Có 3 PR mới đáng chú ý: fix lag khi gõ web chat (#3476), sửa DuckDuckGo snippets bị lộn (#3483), và thêm MiniMax-M4 (#3485).

## 📦 Releases

Không có.

## 🔧 Tiến độ dự án

**PR đang mở:**

- **#3476** - fix web chat lag: tách draft state khỏi message rendering. Nguyên nhân: mỗi lần gõ ký tự trigger re-render toàn bộ lịch sử chat, parse lại Markdown + syntax highlighting. Draft giờ sống trong `ChatComposer`, không làm nặng page. Stale tag vì không merge sau 7 ngày.

- **#3485** - MiniMax-M4 support: direct provider đang drop `thinking_level` trước khi gọi API, và bỏ reasoning khi return tool result. PR thêm M4 vào preset + launcher suggestions.

- **#3483** - DuckDuckGo fix: khi result không có snippet, text của result thứ 2 dính vào URL result thứ 1. Lỗi logic collect links và snippets thành 2 list riêng.

**PR đã đóng:**

Dọn 4 PR cũ (#1551, #1559, #1560 từ 14/3; #2516 từ 14/4). Không rõ lý do đóng - có thể lỗi thời hoặc conflict.

**Xu hướng:** focus web UI performance và sửa integration bugs (DDG, MiniMax). Backlog cleanup tích cực.

## 💬 Điểm nổi bật cộng đồng

Issue #3475 (web chat lag) có 2 comments, spawn PR #3476. User @momomobinx tự report bug và tự làm fix - contributor tích cực.

Issue #3484 (1 comment): AI/ML API team đề xuất thêm provider của họ (10k+ models aggregator, 400k users). Chờ response từ maintainer.

## 🐛 Ổn định & Bugs

**#3475** - typing lag trên web: nghiêm trọng với long chat sessions có reasoning/tool output. Root cause: mỗi keystroke re-render lịch sử → Markdown parse lặp lại. Fix tại #3476 đang pending review.

**#3483** - DuckDuckGo snippets misalignment: data corruption nhỏ nhưng confuse users. PR sẵn sàng merge.

**#3485** - MiniMax-M4 bị drop reasoning: ảnh hưởng quality output với models có thinking capability.

## ✨ Yêu cầu tính năng

**#3484** - thêm AI/ML API provider: đề xuất từ vendor, cung cấp 1 endpoint cho 10k models. Lợi: users không cần setup nhiều providers. Hại: thêm dependency vào aggregator bên thứ 3. Chưa có quyết định.

## 👥 Phản hồi người dùng

User @momomobinx trải nghiệm lag đáng kể trên web chat (deepseek model, Ubuntu server + Windows Chrome). Tự debug và contribute fix - positive signal về dev experience.

Request từ AI/ML API professional, không phải end user - business development hơn là organic demand.

## 🗺️ Backlog & Roadmap

Backlog cleanup: đóng 4 PR cũ từ Q1. Stale bot active (đánh tag #3476 sau 7 ngày).

Priorities rõ: web performance (#3476 ưu tiên cao), provider integrations (#3485, #3484), data quality (#3483).

Không có roadmap public từ data này. Dựa vào pattern: mở rộng model support + polish web UI.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - Ngày 2026-12-05

## 1. Tóm tắt hôm nay

Hoạt động tập trung vào bảo trì hạ tầng (2 PR refresh image tự động) và 3 vấn đề mới: bug nghiêm trọng về memory leak container (~7GB), đề xuất tính năng Telegram menu tương tác, và yêu cầu tích hợp QwenCloud (đã 4 tháng chưa có phản hồi).

## 2. Releases

Không có release mới.

## 3. Tiến độ dự án

**PR hoạt động:**

- **#4442** (mở từ 17/11): thêm skill `/add-antigravity` cho Google Gemini + Antigravity CLI. Labels đầy đủ (feature/skill/follows-guidelines), chưa được merge sau 18 ngày - có thể đang review hoặc thiếu maintainer bandwidth.

- **#4634, #4631**: bot tự động refresh agent image (`v2026.11.0-20261204T0459` và `0312`). Hardening images thường xuyên - dấu hiệu dự án chú trọng security/stability.

**Xu hướng:** 
- Mở rộng provider (Antigravity sau AWS/Azure/GCP)
- Automation tăng (image refresh bot)
- Backlog tích lũy (issue #3232 từ 12/8 chưa xử lý)

## 4. Điểm nổi bật cộng đồng

Không có issue/PR nào có interaction cao (tất cả 0 bình luận, 0 👍). Cộng đồng im lặng hoặc tương tác diễn ra ngoài GitHub (Discord/Slack?).

Issue #4636 đóng ngay - người dùng nhầm repo, cho thấy có nhiều dự án liên quan trong org.

## 5. Ổn định & Bugs

**#4633 - NGHIÊM TRỌNG:**
- OpenCode task container leak đến 7GB RAM, freeze host
- Root cause: 
  - `CONTAINER_MEMORY_LIMIT` default rỗng (không giới hạn)
  - `opencode serve` chạy suốt đời container
  - Watchdog 30 phút không fire
- Ảnh hưởng v2.4.0, vẫn tồn tại ở main (7189cc58)
- Chưa có assign/milestone - cần ưu tiên cao

Bug này có thể gây downtime production nếu không được vá nhanh.

## 6. Yêu cầu tính năng

**#4635 - Telegram interactive menus:**
- Hiện tại: chỉ có `ask_user_question` (one-time) và `send_card` (link buttons)
- Đề xuất: menu persistent với pagination, toggles, buttons có thể wake agent
- Use case: settings panel, multi-page info, long-running interactions
- Chưa có label triage

**#4632 - QwenCloud integration:**
- Follow-up issue #3232 (mở 12/8, 4 tháng không phản hồi)
- Yêu cầu thêm Qwen models qua QwenCloud API
- Proposal chi tiết nhưng thiếu maintainer engagement - dấu hiệu bottleneck contributor onboarding

## 7. Phản hồi người dùng

Không có phản hồi trực tiếp trong dữ liệu. Issues mở gần đây (4633, 4635) cho thấy:
- User gặp production issue (memory leak)
- User muốn tính năng chat platform nâng cao (Telegram)
- Partner muốn đóng góp provider (Qwen team)

Thiếu discussion/upvotes cho thấy hoặc user base nhỏ hoặc tương tác diễn ra elsewhere.

## 8. Backlog & Roadmap

**Backlog quan sát được:**
- #3232 (QwenCloud) - 4 tháng chưa triage
- #4442 (Antigravity) - 18 ngày chưa merge
- #4633 (memory limit) - critical bug chưa assign

**Roadmap suy luận:**
- Multi-provider expansion đang diễn ra (Antigravity, QwenCloud proposals)
- Hardening/security được ưu tiên (frequent image refreshes)
- Chat platform features đang được yêu cầu (Telegram menus)

**Red flag:** maintainer response time chậm (issue 4 tháng không reply, PR 18 ngày pending). Có thể thiếu core team bandwidth hoặc contributor guidelines chưa rõ.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>Qwen-Paw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# Báo cáo QwenPaw 2026-12-05

## 🎯 Tóm tắt hôm nay

Ngày bận rộn với 41 PR, tập trung vào bugfix stack và cải thiện độ ổn định. Không có release mới. Core team đang xử lý kỹ thuật nợ: Windows compatibility, error handling, legacy migration bloat.

---

## 📦 Releases

Không có.

---

## 🚀 Tiến độ dự án

### Merged/Closed hôm nay
- **#9066**: Refresh README screenshot → v2.3.1b3 UI
- **#9064**: Legacy state retention fix (closed, có vẻ superceded bởi #9067)
- **#9062**: Tolerate channel-less requests (ACP compatibility)
- **#9031**: CLI cleanup test timeout fix
- **#9042**: PawApps open retry (closed, chưa rõ lý do)
- **#9021**: Decision model support Aliyun Token Plan provider
- **#8521**: UI bug report (closed after discussion)
- **#9002**: Decision model whitelist issue (fixed by #9021)
- **#8409**: QQ streaming (closed, 41 bình luận → nhiều iteration)

### Open PRs quan trọng

**Core fixes đang review:**
- **#9067**: Agent revision storage optimization → shared fields + deltas thay vì duplicate full state
- **#9065**: Remote-access survive credential loss + malformed NO_PROXY
- **#9029**: Feishu parse location messages
- **#8934**: Media handling rework (XXL, giải quyết tall screenshots + omitted media text)

**Platform stability:**
- **#9073**: Retry statusless stream overload errors (OpenAI gateway HTTP 200 + SSE error)
- **#9068**: Windows legacy plugin test deadline fix
- **#9049**: Windows mypy pre-commit fix (subprocess typing)
- **#8993**: Windows plugin lifecycle timeout

**Documentation:**
- **#9072**: Pre-commit CI reproduction guide
- **#9069**: Environment variable API docs (GET/PUT/PATCH/DELETE behavior)
- **#9075**: Browser CDP avatar/guest context docs

**Features:**
- **#8825**: Fallback to global default khi provider disabled
- **#8834**: Reclaim stale response routes at capacity

### Xu hướng
1. **Windows compatibility push**: 4+ PR fix test/tooling issues trên Windows
2. **Legacy migration cleanup**: #9061 báo cáo bloat 30x (203 MB → 6 GB), #9064/#9067 đang optimize
3. **Error resilience**: retry logic cho gateway errors, credential loss, malformed config
4. **Creator plugin hardening**: 6 PR từ @passionworkeer fix JSON parsing, schema validation, array indexing

---

## 🔥 Điểm nổi bật cộng đồng

### Top issues by engagement

**#8959** (5 bình luận, 2 👍): Enterprise Platform-Worker implementation review request  
→ Team nội bộ đang chạy enterprise fork, muốn upstream integration feedback. Maintainer response: chờ legal clearance.

**#8409** (41 bình luận): QQ C2C streaming  
→ Closed sau nhiều iteration. Có vẻ technical complexity hoặc scope creep.

**#9004** (4 bình luận): Tool call not executed khi reply chỉ có tool-call block mà không có text  
→ Open, chưa có fix PR.

**#9005** (3 bình luận): Plugin hot-reload breaks tools for current turn  
→ Open, error "generation X no longer active".

---

## 🐛 Ổn định & Bugs

### Critical open issues

**#9071**: 400 "Invalid history cursor" with client-generated UUID → unbounded FE retry → blank chat pane  
→ Intermittent, v2.3.1b2. Network/timing issue?

**#9061**: Transcript store bloat 30x after migration (203 MB → 6 GB single chat)  
→ #9067 addressing với shared fields approach.

**#9060**: Pagination 400 với legacy message IDs → Platform Web App load failed  
→ Desktop console OK, mobile app broken.

**#9063**: Tool card height jump (執行中 → 已完成 đổi button layout)  
→ UI polish issue.

### Fixed hôm nay

- Decision model provider whitelist (#9002 → #9021)
- Channel-less request crash (#9062)
- CLI cleanup timeout (#9031)

### Error handling improvements
- Retry statusless overload errors (#9073)
- Survive credential 401/403 (#9065)
- Fallback khi provider disabled (#8825)

---

## 💡 Yêu cầu tính năng

**#9070**: Isolate harness files vào `.qwenpaw/` folder  
→ Hiện tại harness tạo nhiều internal files ở project root. User muốn cleanup.

**#9059**: Cloud/multi-user deployment  
→ User hỏi có roadmap cho SaaS version không.

**#8521** (comment 3): Old UI toggle request  
→ User thích v1 UI hơn, muốn switch button. Team reject (không maintain 2 UI).

---

## 📣 Phản hồi người dùng

### UX complaints (#8521, closed)
1. **Empty responses**: Model suy nghĩ nhưng không reply → không rõ model hay QwenPaw issue
2. **Ctrl+C fail**: Chrome/Edge copy cần nhấn nhiều lần
3. **New UI slow**: Không flow như v1, model switching cumbersome, nhiều whitespace lãng phí

→ Team response: (1) model issue, (2) investigating, (3) won't support dual UI.

### Enterprise user (#8959)
Đã deploy enterprise fork thành công, muốn upstream contribution guidance.  
→ Waiting internal legal approval.

---

## 📋 Backlog & Roadmap

### Infra priorities (inferred từ PR activity)
1. **Windows parity**: Fix pre-commit, tests, subprocess typing
2. **Legacy migration optimization**: Giảm DB bloat từ 30x xuống reasonable level (#9067)
3. **Error resilience**: Gateway retry, credential refresh, malformed config tolerance
4. **Creator plugin stability**: JSON parsing, schema validation edge cases

### Open architectural questions
- **#9004**: Tool-call-only replies không execute → cần parser fix
- **#9005**: Plugin hot-reload generation mismatch → cần reload protocol rework
- **#8959**: Enterprise Platform-Worker pattern → có upstream integration plan không?

### Documentation debt
- Browser CDP context (#9075)
- Pre-commit reproduction (#9072)
- Environment API semantics (#9069)

---

## 🎓 Insights

**Mature project stress test**: Legacy migration bloat (30x) và Windows tooling gaps cho thấy project đang scale từ prototype → production use.

**Community maturity**: Enterprise fork (#8959) và detailed bug reports (#9071, #9061) signal serious production adoption.

**Technical debt paydown phase**: 15 open bugfix PRs, nhiều là edge-case hardening thay vì new features. Health sign.

**Creator plugin stability focus**: 6 PR từ 1 contributor (@passionworkeer) fix JSON/schema edge cases → plugin đang được heavily used và battle-tested.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*