# Bản tin Hệ sinh thái Hermes Agent 2026-12-29

> Issues: 125 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-29 02:00 UTC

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

# Báo cáo Hermes Agent — 2026-12-29

## 🎯 Tóm tắt hôm nay

Release v1.1.2 vừa ra. 11 PR merged ngày hôm nay, tập trung vào **bảo mật** (credential masking, approval bypass, prompt injection) và **UX cải thiện** (RTL, notification modes, desktop onboarding). Security team đang dọn technical debt từ approval system và multi-profile isolation.

---

## 📦 Releases

### **v1.1.2** (2026-12-28)
Patch release roll-up: 343 PR từ v1.1.1. Có trên mọi kênh (Desktop macOS/Windows/Linux, Microsoft Store, CLI, Docker, Cloud). Note chi tiết sẽ ship với v1.2.0.

**Canary builds**: 2 bản trong 24h, chu kỳ test hàng ngày.

---

## 🚀 Tiến độ dự án

### **PRs quan trọng merged hôm nay**

#### Bảo mật (3 PR)
- **#178653**: Credentials trong approval prompt giờ được mask trước khi gửi đến guardian LLM
- **#178651**: Staged memory/skill writes giờ nằm trong folder `0700`, không còn bị leak qua umask `0644`
- **#178618**: Tool results có chứa steer marker (`/steer`) giờ được thoát đúng, không inject thành user message

#### UX & Desktop (2 PR)
- **#178366**: RTL (Arabic/Hebrew) giờ xử lý đúng per-block với `dir="auto"`, code block vẫn LTR
- **#178647**: First-run screen của Hermes Light giờ hiện tất cả connection options (self-hosted, local) không cần dropdown

#### Chức năng mới
- **#178616**: macOS notification mode mới: sound-only (chime không bounce Dock icon)
- **#178614**: Plugin **Credits Bar** vào catalog — hiện balance AI providers trong Desktop status bar

### **PRs đang review (quan trọng)**

#### Architecture & Compression (phase 2)
- **#178582**: `CompactionSession` giờ là sole owner của compression decisions, loại bỏ redundant checks
- **#178405** (đã merge vào main): Foundation cho phase 2 compaction refactor

#### Security fixes đang chờ
- **#178619**: Block project files (`AGENTS.md`, `.cursorrules`) có override safety rules
- **#178622**: Catch "ignore instructions" directives ngay cả khi split bởi punctuation/lookalike chars
- **#94896**: Pending approval records giờ được tạo với `0700` permissions

#### Bug fixes
- **#177939**: Provider hostname fallback giờ defer đến URL lookup thay vì cache sớm
- **#178617**: Fallback entry không có key giờ không xài endpoint của provider khác

---

## 🔥 Điểm nổi bật cộng đồng

### Issues nhiều tương tác
1. **#9645** (9👍, 4💬): Feature request: **Proactive check-ins** — bot chủ động ping user, với budget-aware, rate-limited, easy to disable
2. **#9842** (8👍, 5💬): CLI command `hermes gateway remove <platform>` bị thiếu, phải edit config thủ công
3. **#9403** (5💬, 1👍): **Pricing overrides & contract pricing** — Phase 4 chưa implement, enterprise users cần custom pricing catalogs

### Issues được update nhiều hôm nay
- **#168041**: First-run setup bị skip, env API keys và Claude subscription được auto-adopt không hỏi — security concern
- **#146318**: Profile-routed subagents không respect target profile's MCP servers và `disabled_toolsets`
- **#161043**: Compaction bug — steer marker trong tool result được promote thành latest user request

---

## 🐛 Ổn định & Bugs

### **Critical security fixes (3 issues closed)**
- **#146356**: Desktop input hijacking — idle session input được inject vào running session khác ✅ FIXED
- **#9512**: Microsoft Teams gateway support ✅ ADDED
- **#55714**: React SPA — `browser_click` không trigger onChange/onClick ✅ FIXED

### **Bugs đang active**
1. **#178544** (P2): `x_search` tool discovery block unrelated turns vì xAI OAuth refresh — perf issue
2. **#146153** (P2): `compression_count` reset về 0 sau session resume/gateway restart
3. **#145655** (P2): Gateway watchdog exit 75 dưới long Codex job — multi-minute asyncio stalls

### **Platform-specific issues**
- **WhatsApp** (#27198): Messages stuck at 1 tick — delivery ACK missing
- **Discord** (#164396): Attachment upload fails mid-body khi connection drops
- **Matrix** (#178551): Read receipts sent đến senders chưa được gateway admit

---

## ✨ Yêu cầu tính năng

### **Multi-tenancy & Team mode**
- **#39851** (5👍): Multi-user team mode — centralized agent management, session isolation per user
- **#9514** (6👍, 12💬): Single-daemon multi-agent với per-topic workspace & memory isolation

### **UX improvements**
- **#47067** (2💬): Inline preview của SVG/images trong chat dialog (thay vì chỉ có links)
- **#9978** (1👍, 4💬): Interactive card format cho gateway messages (Feishu/Lark)
- **#9645** (9👍): Optional proactive check-ins

### **Developer experience**
- **#16493** (4💬): Progressive-loading architecture — minimal startup context, upgrade-on-demand toolsets
- **#99424** (2💬): Plugin-facing interactive multi-question capability (menus/review queues beyond 5-question clarify cap)

---

## 💬 Phản hồi người dùng

### **Positive**
- Credits Bar plugin (#178614) được community contribute — first plugin kết hợp Desktop SDK + dashboard API
- RTL support (#178366) fix pain point của Arabic/Hebrew users

### **Pain points**
1. **Gateway management**: Remove platform command bị thiếu (#9842) — phải edit config thủ công
2. **Termux/PRoot**: `hermes update` fails với hardlink cross-device error (#40328)
3. **1Password unlock**: Fails với "no session token" khi desktop integration enabled (#147771)
4. **Context compaction**: Quá abrupt, drop in-flight task context (#9561)

### **Enterprise concerns**
- **Pricing**: Custom contract pricing chưa support (#9403)
- **Auth**: OIDC refresh fails trên IDPs reject repeated scope (#74988, #100147)
- **Multi-profile**: Cross-profile data isolation chưa đủ tight (#9960)

---

## 📋 Backlog & Roadmap

### **In progress (high priority)**
1. **Compaction refactor phase 2** (#178582) — single decision owner, remove redundant checks
2. **Security hardening** — approval bypass fixes, credential masking, prompt injection defenses
3. **Multi-profile isolation** (#9960) — prevent cross-profile data access

### **Planned features**
1. **Resume interrupted tasks on restart** (#9673) — detect unfinished work, resume autonomously
2. **Rolling compaction** (#9561) — smoother continuity thay vì abrupt summarization
3. **Plugin interactive UI** (#99424) — beyond 5-question clarify limit

### **Community-driven**
- **Elisym skill** (#9972) — decentralized AI agent marketplace trên Nostr
- **HermesClaw** (#9485) — CRM frontend cho sales outreach workflows

---

## 📊 Số liệu hoạt động

- **Issues open**: 125 (50 shown)
- **PRs active**: 500+ (30 shown)
- **Merged today**: 11 PRs (security + UX focused)
- **Top activity**: Security fixes, RTL support, desktop onboarding improvements
- **Community engagement**: 9 issues với 4+ comments, 3 issues với 5+ 👍

---

**Trend**: Team đang shift focus từ feature development sang **security hardening** và **multi-tenancy foundation**. Nhiều PRs về approval system, credential handling, và cross-profile isolation. Desktop UX đang được polish (RTL, notifications, onboarding).

---

## So sánh hệ sinh thái chéo

# Báo cáo So sánh Hệ sinh thái AI Agent - 2026-12-29

## 1. 🌍 Tổng quan hệ sinh thái

Hệ sinh thái AI agent 2026 tập trung **consolidation** > expansion. 7/9 dự án active đều shift từ feature development sang **security hardening** và **UX polish**. Không có release lớn trong 24h (chỉ patch/beta).

**Tín hiệu chính:**
- **Security first**: 5/7 dự án có PR/issue về credential masking, approval bypass, sandbox escape
- **Multi-tenancy gap**: Hermes, OpenClaw, Zeroclaw đều xử lý cross-profile isolation bugs
- **Desktop UX race**: Hermes (RTL + notifications), QwenPaw (file open), NanoClaw (Teams files) polish native experience
- **Context management crisis**: 4 dự án (Hermes, OpenClaw, QwenPaw, NanoClaw) gặp vấn đề compaction/session hydration

---

## 2. 📊 Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Tương tác cao | Focus chính |
|-------|--------|-----|----------|---------------|-------------|
| **Hermes Agent** | 125 | 500 | 3 | 9 issues 4+ 💬 | Security hardening + Desktop UX |
| **OpenClaw** | 121 | 500 | 4 | 1 issue 47💬 | Performance scale + Platform parity |
| **NanoBot** | 12 | 38 | 0 | 0 | WebUI/TUI stability |
| **Zeroclaw** | 4 | 50 | 0 | 0 | V2→V3 migration cleanup |
| **PicoClaw** | 1 | 2 | 0 | 0 | Multi-agent isolation |
| **NanoClaw** | 4 | 20 | 0 | 1 issue 6👍 | Teams integration + Plugin hooks |
| **NullClaw** | 0 | 2 | 0 | 0 | Maintenance mode |
| **QwenPaw** | 17 | 50 | 0 | 1 issue 27💬 | Unified chat + Console refactor |
| **IronClaw** | 0 | 0 | 0 | 0 | Inactive |

**Insight**: Chỉ 2 dự án (Hermes, OpenClaw) có release trong 48h. QwenPaw có community engagement cao nhất (27 comments, first-time contributors). NanoBot/Zeroclaw/PicoClaw hoàn toàn internal team.

---

## 3. 🎯 Vị thế Hermes Agent

### Điểm mạnh

**Production-ready stack:**
- 3 release channels (stable, canary, LTS) vs competitors 0-1
- Cross-platform coverage (Desktop macOS/Windows/Linux, Microsoft Store, CLI, Docker, Cloud)
- Enterprise features sớm: approval system, multi-profile, pricing overrides

**Security đi trước:**
- 11 PR merged 29/12, 3/11 là security fixes
- Credential masking + approval bypass + prompt injection defenses active development
- Sandbox permissions `0700` cho staged writes (vs PicoClaw/Zeroclaw còn bypass bugs)

**Community momentum:**
- 9 issues có 4+ comments, 125 open issues với context chi tiết
- First Credits Bar plugin từ community (#178614)
- Enterprise concerns documented (#9403 pricing, #74988 OIDC, #9960 isolation)

### Điểm yếu

**Technical debt backlog:**
- Compression phase 2 (#178582) chưa xong, nhiều redundant checks
- Multi-profile isolation (#9960) chưa tight enough → enterprise blocker
- Context compaction (#9561) quá abrupt, drop in-flight task
- Gateway stability issues (#145655 watchdog exit, #146153 compression_count reset)

**UX friction:**
- Gateway management thiếu `remove` command (#9842)
- Termux/PRoot update fails hardlink error (#40328)
- 1Password unlock fails (#147771)
- Auto-adopt API keys không hỏi (#168041) → security concern

**Scale gaps:**
- Approval system design chưa finalize cho high-throughput (#178653 mask trong LLM call, nhưng approval records vẫn plain-text cached)
- Plugin API limited (Credits Bar là first example, chưa có hooks system)

### So với competitors

| Tiêu chí | Hermes | OpenClaw | QwenPaw | Others |
|----------|--------|----------|---------|--------|
| **Release cadence** | ✅ Stable + Canary | ✅ Extended-stable | ❌ No releases | ❌ |
| **Security posture** | 🟡 Active fixes | 🟡 P0 token loss | 🟢 Sandbox fixed fast | 🔴 Bypass bugs open |
| **Desktop UX** | 🟢 RTL + notifications | 🔴 UI lag issues | 🟢 File open | 🟡 Platform-specific bugs |
| **Multi-tenancy** | 🟡 Isolation bugs | 🔴 No team mode yet | 🟡 Per-chat isolation WIP | ❌ Not priority |
| **Context mgmt** | 🔴 Abrupt compaction | 🔴 Session hydration 19-25s | 🟢 Checkpoint + recovery | 🟡 |
| **Community** | 🟢 Active, 9 hot issues | 🟢 1 issue 47💬 | 🟢 27💬 plugin theme | 🔴 Internal only |

**Vị trí**: Hermes là **production leader** (release infrastructure, cross-platform, enterprise features) nhưng **technical debt cao** (compaction, isolation, gateway stability). OpenClaw/QwenPaw đuổi về UX/context management, nhưng release chưa match.

---

## 4. 🔧 Hướng kỹ thuật chung

### 1. Security hardening wave

**Pattern**: Credentials → Prompt injection → Sandbox escape

| Dự án | Credential fix | Prompt defense | Sandbox |
|-------|----------------|----------------|---------|
| Hermes | #178653 mask in approval | #178618 steer marker escape | #178651 staged `0700` |
| QwenPaw | - | - | #9539 deny_paths after grants ✅ |
| Zeroclaw | #13778 provider key misuse ✅ | - | - |
| OpenClaw | - | - | - |
| PicoClaw | - | - | #3510 session isolation |

**Trend**: Approval/credential layer đang mature. Sandbox masih có holes (Hermes/PicoClaw chưa fix hết).

### 2. Context management crisis

**Problem**: Sessions tích lũy events/messages → hydration slow, compaction breaks continuity.

| Dự án | Triệu chứng | Giải pháp |
|-------|-------------|-----------|
| Hermes | Abrupt summarization (#9561) | Compaction phase 2 (#178582) |
| OpenClaw | 19-25s context read (#185111), 79k events (#209573) | Waiting maintainer review |
| QwenPaw | QQ full_history saturation (#9086) | Unified chat + checkpoint (#9425, #9338) ✅ |
| NanoClaw | - | Deja skill session search (#4541) |

**Winner**: QwenPaw với checkpoint mid-turn (#9338) + unified chat recovery (#9425). Others vẫn reactive fixes.

### 3. Desktop-first pivot

**Shift**: Từ CLI/server → native app UX.

| Feature | Hermes | OpenClaw | QwenPaw | Others |
|---------|--------|----------|---------|--------|
| **RTL support** | ✅ #178366 | - | - | - |
| **Notification modes** | ✅ #178616 sound-only | - | - | - |
| **File open** | - | - | ✅ #9516 reveal/open | - |
| **Onboarding** | ✅ #178647 all options | - | - | - |
| **Jitter fix** | - | 🔴 #234392 Android 19-29px | - | - |

**Insight**: Hermes lead desktop polish, OpenClaw gặp rendering bugs, QwenPaw focus file integration.

### 4. Multi-agent architecture maturity

**Challenges**: Session isolation, subagent spawning limits, context routing.

| Dự án | Issue | Status |
|-------|-------|--------|
| Hermes | Subagents không respect target profile MCP (#146318) | Open |
| OpenClaw | Subagent spawning limits (#234745, #234747) | Needs proof |
| QwenPaw | Harness switching QwenPaw↔Codex (#9165) | XXXL PR open |
| PicoClaw | Multi-agent context isolation (#3510) | PR open |
| Zeroclaw | - | Stable |

**Trend**: Multi-agent từ feature → core architecture requirement. Hermes/OpenClaw/QwenPaw đều refactor.

---

## 5. 🎨 Điểm khác biệt

### Chiến lược phát triển

| Dự án | Focus | Community | Release |
|-------|-------|-----------|---------|
| **Hermes** | Enterprise-ready, cross-platform | Active (9 hot issues) | Stable + Canary |
| **OpenClaw** | Performance scale, LTS | 1 hot issue (47💬) | Extended-stable |
| **QwenPaw** | Developer UX, refactor | High engagement (27💬) | No release |
| **NanoBot** | Stability, i18n | Low | No release |
| **Zeroclaw** | Migration cleanup | Internal | No release |
| **NanoClaw** | Plugin hooks, Teams | Low | No release |
| **PicoClaw** | Multi-agent | Internal | No release |
| **NullClaw** | Maintenance | None | No release |

**Pattern**:
- **Hermes**: Production-first, ship fast
- **OpenClaw**: Scale-first, stability over features
- **QwenPaw**: Developer-first, big refactors before stable
- **Others**: Feature-driven, no release pressure

### Tính năng độc quyền

| Feature | Dự án | Status |
|---------|-------|--------|
| **Proactive check-ins** | Hermes #9645 | Requested (9👍) |
| **Harness switching** | QwenPaw #9165 | XXXL PR open |
| **Plugin hooks system** | NanoClaw #4777, #4776 | PR open |
| **Credits Bar** | Hermes #178614 | Merged ✅ |
| **Context.dev search** | PicoClaw #3506 | Stale |
| **Deja skill** | NanoClaw #4541 | PR open |
| **Rolling compaction** | Hermes #9561 | Requested |
| **Checkpoint mid-turn** | QwenPaw #9338 | XL PR open |

**Insight**: QwenPaw bold với Harness switching (switch agent mid-chat). Hermes có Credits Bar (first plugin). NanoClaw có plugin hooks foundation. PicoClaw/NullClaw/Zeroclaw không có unique features.

### Community engagement

**High engagement (4+ comments or 5+ 👍):**
- **Hermes**: 9 issues
- **OpenClaw**: 1 issue (47💬 performance)
- **QwenPaw**: 1 issue (27💬 plugin theme)
- **NanoClaw**: 1 issue (6👍 Bedrock)
- **Others**: 0

**First-time contributors:**
- **QwenPaw**: 3 PRs (#7989, #7988, #7987, #9513 i18n)
- **Hermes**: 1 plugin (Credits Bar)
- **Others**: 0

**Insight**: QwenPaw có community momentum. Hermes có enterprise users vocal. OpenClaw có power users (1 issue dài). NanoBot/Zeroclaw/PicoClaw/NullClaw/NanoClaw internal teams.

---

## 6. 🧑‍🤝‍🧑 Mức độ trưởng thành cộng đồng

### Tier 1: Mature (Contributors + Users + Docs)

**QwenPaw**
- 3 first-time contributors trong 24h
- 27-comment design discussion (#8071 plugin theme)
- Detailed bug reports với root cause (UTF-8 corruption, race conditions)
- Brazilian Portuguese i18n community effort

**Hermes**
- Credits Bar plugin từ community
- 9 issues với context chi tiết
- Enterprise pain points documented (pricing, OIDC, multi-profile)
- Feature requests với budget-aware/rate-limited design (#9645)

### Tier 2: Growing (Users vocal, Contributors low)

**OpenClaw**
- 1 issue 47 comments (large-session performance) → nhiều users chung vấn đề
- ClawSweeper workflow discussion (#219073)
- Quick response từ maintainers (@vyctorbrzezowski, @daniel-lxs)

**NanoClaw**
- 1 issue 6👍 (Bedrock support)
- Teams file bugs báo chi tiết từ users

### Tier 3: Internal (Maintainer-only)

**NanoBot**
- 38 PR, 12 issue, tất cả từ @chengyongru
- 0 community interaction

**Zeroclaw**
- 50 PR, 4 issue, internal team
- Migration cleanup từ team phát hiện

**PicoClaw**
- 2 PR, 1 issue, 0👍
- Multi-agent fix do contributor tìm bug

**NullClaw**
- 2 PR (1 bug fix, 1 bot Dependabot)
- 0 issues, 0 interaction

### Tier 4: Inactive

**IronClaw**
- 0 activity

---

## 7. 🔮 Tín hiệu xu hướng

### 1. Security sẽ là table stakes (Q1 2027)

**Evidence**:
- Hermes: 3/11 PR merged 29/12 là security
- QwenPaw: Sandbox bypass fixed <24h
- Zeroclaw: Provider key misuse merged
- OpenClaw: Token loss P0 blocking stable

**Dự đoán**: Dự án không fix credential/approval/sandbox bugs Q1 2027 sẽ mất enterprise users.

### 2. Context management là competitive moat

**Current state**:
- **Winner**: QwenPaw (checkpoint mid-turn + unified chat recovery)
- **Struggling**: OpenClaw (19-25s hydration), Hermes (abrupt compaction)
- **Ignored**: NanoBot/Zeroclaw/PicoClaw (chưa gặp scale)

**Dự đoán**: Dự án giải quyết được "long session continuity" (không mất context, không lag) sẽ dominate enterprise/power users.

**Approaches**:
- **Checkpoint mid-turn** (QwenPaw #9338): Evict old messages giữa tool chain dài
- **Rolling compaction** (Hermes #9561): Smooth summarization thay vì abrupt
- **Context-pressure-aware continuation** (OpenClaw #129388): Adjust strategy khi gần limit

### 3. Desktop UX divergence

**Native app wave**:
- Hermes: RTL + notifications + onboarding polish
- QwenPaw: File open + reveal in Finder
- OpenClaw: Jitter bugs trên Android

**CLI/server maintenance mode**:
- NullClaw: 2 PR (1 bug, 1 dep bump), no features
- Zeroclaw: Migration cleanup, no UX work

**Dự đoán**: Desktop-first projects (Hermes, QwenPaw) sẽ attract casual users. CLI-first projects (NullClaw, PicoClaw) niche cho power users.

### 4. Multi-tenancy gap → consolidation trigger

**Problem**: Tất cả dự án gặp cross-profile/multi-user issues:
- Hermes: #146318 subagents không respect target profile MCP
- OpenClaw: #39851 multi-user team mode requested (5👍)
- QwenPaw: Harness switching (#9165) = multi-agent in-chat

**Dự đoán**: Dự án nào ship multi-tenancy foundation trước (team mode, role isolation, shared skills) sẽ có acquisition advantage. Likely consolidation 2027 → fewer agents, nhiều features.

### 5. Plugin ecosystem chưa mature

**Current state**:
- **Hermes**: Credits Bar first plugin, no hooks system
- **NanoClaw**: Plugin hooks PR open (#4777, #4776)
- **QwenPaw**: Plugin theme discussion 27 comments (#8071), no implementation

**Gap**: Không có dự án nào có plugin marketplace/catalog.

**Dự đoán**: Plugin ecosystem sẽ differentiate winners 2027. First mover với hooks + marketplace có network effect.

### 6. Gateway/channel integration plateau

**Observation**:
- Hermes: Microsoft Teams added (#9512)
- NanoClaw: Teams files polish
- Zeroclaw: DingTalk cron fix
- OpenClaw: WhatsApp delivery issues

**Trend**: Nhiều effort maintain existing channels > add new channels.

**Dự đoán**: Gateway integration từ growth phase → maintenance phase. Focus shift từ "support X platform" → "reliable delivery trên mọi platform".

### 7. Performance vs Features tradeoff visible

**OpenClaw case study**:
- 47-comment issue: Large session context read 19-25s (#185111)
- Control UI lag với 100+ skills (#235112)
- Gateway memory leak 90MB/h (#198802)

**Pattern**: Thêm features (skills, MCP servers, subagents) → performance degradation → user complaints → refactor.

**Dự đoán**: Dự án nào optimize early (QwenPaw checkpoint, Hermes compaction phase 2) sẽ scale better. Late optimizers (OpenClaw waiting maintainer review) risk churn.

---

## 🎯 Kết luận chiến lược

### Hermes Agent positioning

**Strengths to double down:**
1. **Release infrastructure** → keep shipping stable + canary
2. **Cross-platform** → polish Desktop UX (RTL done, notifications done, next: offline mode?)
3. **Enterprise focus** → fix multi-profile isolation (#9960), pricing overrides (#9403)

**Gaps to close:**
1. **Context management** → prioritize compaction phase 2 (#178582) + rolling compaction (#9561)
2. **Plugin ecosystem** → ship hooks system before NanoClaw, build marketplace
3. **Gateway stability** → fix watchdog exit (#145655), compression_count reset (#146153)

**Threats to watch:**
1. **QwenPaw refactor velocity** → unified chat + harness switching có thể leapfrog nếu ship stable
2. **OpenClaw scale focus** → nếu fix performance bugs, có thể attract power users từ Hermes
3. **Community momentum** → QwenPaw có first-time contributors, Hermes cần lower contribution barrier

### Competitive plays

**Offense (take users from competitors):**
- **vs QwenPaw**: Ship stable releases với context recovery BEFORE QwenPaw's unified chat lands
- **vs OpenClaw**: Market stability (3 release channels) vs their performance issues
- **vs NanoBot/Zeroclaw**: Migrate their internal teams → pitch enterprise features + cross-platform

**Defense (keep users from leaving):**
- **Fix top pain points**: Gateway management (#9842), 1Password unlock (#147771), context compaction (#9561)
- **Security credibility**: Continue security-first messaging, ship approval system v2
- **Enterprise lock-in**: Ship pricing overrides (#9403), OIDC fixes (#74988), multi-profile tight isolation (#9960)

### 2027 bets

**High confidence:**
- Context management sẽ là top differentiator
- Security bugs sẽ là disqualifiers
- Desktop UX sẽ attract casual users

**Medium confidence:**
- Plugin ecosystem sẽ create moats (nếu có first mover)
- Multi-tenancy sẽ trigger consolidation wave
- Gateway integration plateau → focus shift sang reliability

**Low confidence:**
- Proactive check-ins (#9645) sẽ viral (too early to tell)
- Harness switching (#9165) sẽ adopt mainstream (complexity risk)
- Voice/video integration sẽ matter (not seeing traction yet)

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw - 29/12/2026

## 📋 Tóm tắt hôm nay

Ngày 29/12 chủ yếu xử lý bugs liên quan UX trên các platform (Android, Web UI, CLI) và cải thiện performance cho Control UI với catalog lớn. Có 4 releases extended-stable phát hành (2026.12.24-beta.2, beta.3, 2026.12.22 chính thức, 2026.11.35 LTS gateway-only). Nhiều PRs nhỏ được merge xử lý edge cases về session state, message delivery và rendering.

## 🎉 Releases

### v2026.12.22 (chính thức)
- 292 commits, 259 PRs, 82 contributors
- Gateway reconnect xóa cache chat account cũ, hiển thị đúng sessions của user (#233776)
- Fix message collision: message mới ngay khi reply cũ kết thúc không bị bỏ sót (#231138)
- Skill replacement giữ nguyên local Git checkout (#228525)

### v2026.12.24-beta.2 & beta.3
- Device chat giữ unsaved files khi Gateway crash/update interrupt (#232076, #232378)
- Long chat không retry failed summary liên tục, suggest `/compact` (#232859)
- Fix API key: lưu cho 1 agent không ghi đè shared key của agent khác (#231923)

### v2026.11.35 (LTS gateway-only)
- Equivalent to extended-stable
- Claude Opus và Sonnet 5.6 available qua Anthropic
- Current latest: 2026.12.21

## 🚀 Tiến độ dự án

### PRs quan trọng merged/đang review:

**Performance & Scale:**
- #235112: Control UI chat lag với 100+ skills → PR open fix command/skill menu
- #185111 (47 bình luận): Large session context read quét full transcript, 19-25s delay → chưa fix
- #209573: Long-lived session tích lũy 79k+ events, hydration latency tăng → needs maintainer review

**Session Management:**
- #234745: Limit số subagents một task có thể spawn (17 helpers qua 5 levels) → needs proof
- #234747: Limit nested concurrent subagents → needs proof
- #233407: Branch list timeout trên long chat, retry không reset scan → waiting author

**Message Delivery:**
- #235023: Control UI drop image attachments với `/btw` và `/side` → closed với fix
- #235162/#235126: Web/Android drop quoted replies với side commands → PRs open
- #235177: Web chat drop selected quote khi send `/new` → PR open

**Auth & Security:**
- #223264 (P0): iOS app mất macOS Gateway token sau mỗi iPhone restart → needs review
- #234283: Hard max cho MCP OAuth scopes, ngăn scope escalation → waiting author
- #235038: Exec approvals fail với "scope is closing" → needs security review

**Platform-specific bugs:**
- #234392: Android chat jitter 19-29px mỗi streaming chunk → waiting maintainer
- #206658: Wear OS auto-speak chỉ đọc truncated preview → PR merged
- #235164: Android app chậm reconnect khi switch từ stalled Wi-Fi sang mobile data

## 💬 Điểm nổi bật cộng đồng

**Hottest issues (theo bình luận):**
1. #185111 (47): Large-session context read performance - P1 bug ảnh hưởng UX
2. #194114 (10): Gateway-controlled GPT-Live Talk call kết thúc sớm
3. #219073, #206188 (8): ClawSweeper workflow và Gemini voice scheduling

**User pain points:**
- Long-running sessions: memory/performance degradation (#209573, #198802)
- Cross-platform consistency: message delivery khác nhau giữa Web/Android/iOS
- Gateway stability: token loss, reconnection delays

## 🐛 Ổn định & Bugs

**Critical (P0-P1):**
- #223264: iOS multi-Gateway token loss - block stable release
- #185111: Context read performance - P1 impact UX friction
- #198802: Gateway memory leak ~90MB/h từ plugin cache

**Recurrent patterns:**
- UI rendering: jitter, lag, reprocessing completed content
- Message routing: quotes/attachments dropped với side commands
- Session state: context accumulation, failed recovery, stale bindings

**ClawSweeper issues:**
- #219073: Keeps PRs ở "needs proof" khi chỉ maintainer run được
- Nhiều CI flakes: Control UI tests, check-dependencies

## ✨ Yêu cầu tính năng

**Merged/In Progress:**
- #234745/#234747: Subagent spawning limits - operators cần cap resource usage
- #234283: MCP OAuth scope ceiling - prevent privilege escalation
- #129388: Context-pressure-aware continuation (`continue_work`, `continue_delegate`) - massive PR chờ proof

**Community requests từ issues:**
- Better session lifecycle management (auto-compact, context pruning)
- Improved offline/reconnection handling
- More granular resource controls

## 👥 Phản hồi người dùng

**Positive:**
- Quick fixes cho UX bugs (nhiều PRs merged same-day)
- Active response từ maintainers (@vyctorbrzezowski, @daniel-lxs phổ biến)
- Extended-stable (LTS) track cho stability-focused users

**Friction points:**
- Documentation gaps: #235185 Raspberry Pi guide thiếu bước reload shell
- Error messages: generic fallbacks thay vì specific guidance
- Multi-account/Gateway workflows chưa smooth

## 📅 Backlog & Roadmap

**Near-term (từ open PRs):**
- Performance: Control UI với large catalogs, session hydration
- Cross-platform parity: message delivery, offline handling
- Resource management: subagent limits, context caps

**Long-term (từ design discussions):**
- #129388: Advanced continuation strategies với context pressure awareness
- Better observability: traces, metrics, debugging tools
- Scale: handle very large skill catalogs, long-lived sessions

**Tech debt:**
- Python removal từ build/test scripts (đang tiến hành #235060, #235101)
- CI stability: flaky tests, dependency checks
- Gateway memory management

---

**Trend:** Focus shift từ feature additions sang stability/performance optimization. Nhiều effort cleaning up edge cases và improving existing flows hơn là big new capabilities.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot - 2026-12-29

## 📊 Tóm tắt hôm nay

38 PR và 12 issue mới trong 48h (28-29/12). Tập trung vào sửa lỗi WebUI/TUI, cải thiện UX, và xử lý edge case. Không có release. Chủ yếu là maintainer **@chengyongru** push hàng loạt fix cho desktop, mobile, clipboard, và i18n.

## 🚀 Releases

Không có.

## 🔧 Tiến độ dự án

### WebUI / Desktop - Độ ưu tiên cao
- **#7663** (p1): Desktop close guard, tray control, WebView recovery cho Linux/Windows/macOS
- **#7655** (p0): Guard unsaved settings khi đổi tab/dialog/unload
- **#7641** (p0): Fix temporary chat draft bị mất khi toggle mode

### Mobile / Pairing
- **#7671**: QR pairing cho native app qua proxy (stack trên #7463)
- **#7562**: Android client (Kotlin + Jetpack Compose) - WIP

### TUI (Terminal UI)
- **#7662** (p0): Config draft confirm, usage chart fix, light theme contrast
- **#7659** (p0): Safe Ctrl+C, `/help`, `/edit`, history edit guard
- **#7660** (p0): Ctrl+V paste plain text, Windows Unicode clipboard fix

### Memory / Thread Safety
- **#7664** (p0): Fix `compact_history` race - append giữa read/write mất data (#7657)
- **#7665** (p2): Invalid UTF-8 trong `history.jsonl` crash memory store (#7618)

### i18n / RTL
- **#7658** (p2): RTL layout (Hebrew), mirrored chevron, keyboard nav
- **#7654** (p2): CJK font stack cho zh-TW/ja/ko, scope Open Sans Fallback

### UX / Accessibility
- **#7651** (p2): Combobox focus, roving keyboard nav
- **#7650** (p2): Session search ARIA, quoted filter, temp chats
- **#7649** (p2): Keyboard focus modality sau Esc/shortcut
- **#7652** (p2): Pinch-zoom viewport height, live region scope

### Bugs khác
- **#7666**: Legacy `function_call` parsing ở local OpenAI-compatible server
- **#7676**: Follow-up lặp iteration limit notice
- **#7675**: MessageBus follow-up dùng sai `sender_id`
- **#7673**: `web_fetch` buffer toàn bộ response trước `maxChars` truncate
- **#7669**: Cron job disabled nhưng vẫn show next run sau finish
- **#7670**: Goal retry in-flight reactivate blocked goal sau `/cancel_goal`

## 🌟 Điểm nổi bật cộng đồng

- **Chưa có interaction cao** - Đa phần PR và issue từ maintainer team, không có community contribution nổi bật
- Issue quan trọng nhất: **#7618** (UTF-8 corruption block history) và **#7657** (race condition mất data)

## 🐛 Ổn định & Bugs

### Nghiêm trọng (p0)
1. **Data loss risk**: Race trong `compact_history` (#7664)
2. **UTF-8 crash**: Invalid byte khiến history không đọc được (#7665)
3. **Context pollution**: MessageBus dùng sai sender_id (#7675)

### Usability (p1-p2)
- Desktop close không confirm khi session đang chạy
- Temp chat draft bị mất
- Settings unsaved guard thiếu
- Clipboard paste bẩn transcript (TUI)
- RTL layout bị lỗi
- CJK font corruption cho zh-TW/ja/ko

## ✨ Yêu cầu tính năng

- **#7672**: Dùng Parallel MCP endpoint mới (`search.parallel.ai/mcp/v1`)
- **#7637**: Xóa provider khỏi config (đã merge)

## 💬 Phản hồi người dùng

### Báo cáo bugs chi tiết
- **@EZfan** (#7618): Invalid UTF-8 trong history.jsonl
- **@lgy1027** (#7657, #7666): Race condition, legacy function_call parsing
- **@wuyan1232132** (#7629, #7630): WebUI scroll dừng sớm, subagent lặp routing rule
- **@yakumo-hx** (#7380): Windows PowerShell BOM gây lỗi JSON (closed)

### Vấn đề UX
- **@master1018** (#7676): Iteration limit notice lặp
- **@UnZHGPPT** (#7675): Follow-up dùng sai sender_id
- **@Penny0209** (#7669, #7670): Cron job state inconsistent, goal cancel race

## 📋 Backlog & Roadmap

Không có roadmap công khai. Dựa vào WIP PR:

1. **Mobile native client** (Android #7562, QR pairing #7671) - đang phát triển
2. **Hardening** - ưu tiên memory safety, clipboard, settings guard
3. **i18n polish** - RTL, CJK, font handling
4. **Desktop stability** - close guard, tray feedback, WebView recovery

---

**Nhận định**: Project đang trong giai đoạn **polish & stabilization** trước release lớn. Tập trung vào edge case, mobile pairing, và UX consistency. Data loss bugs (memory race, UTF-8) được ưu tiên cao. Community contribution thấp - chủ yếu internal team.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo Zeroclaw - 2026-12-29

## 1. Tóm tắt hôm nay

29/12 là ngày bảo trì sau migration V2→V3. Nhóm fix 5 lỗi cấu hình migration làm mất dữ liệu định tuyến (Feishu, provider alias, agent brain). Thêm 1 fix DingTalk cron delivery thất bại do webhook hết hạn, chuyển sang Open API. Không có release mới.

## 2. Releases

Không có releases.

## 3. Tiến độ dự án

**Migration V2→V3 cleanup sprint** (5 PRs mở ngày 29/12):
- #13815: Brain provider `grok`/`google`/`custom:*` không normalize thành `xai.default`/`gemini.default`/`custom.default` → V3 không load được brain
- #13813: Router `[routes]` không normalize provider alias → route fail
- #13816: Feishu `allowed_users` không migrate vào peer group → mất auth
- #13817: Feishu cron `delivery.channel` viết thành `feishu.default` thay vì `lark.feishu` → delivery fail
- #13820: Daemon từ chối `heartbeat.target = "feishu"` vì không có bảng riêng → cron heartbeat chết

**Infra lớn đang review**:
- #13404: SQLite pause/resume (risk:high, XL) - đợi review
- #13385: Rebuild knowledge tools giữa các turn (risk:high, XL) - đợi review  
- #13401: Recheck policy trước dispatch (risk:high, XL) - đợi review
- #13357: Pin policy ceiling to dispatch revision - merged 29/12
- #11883: Matrix Goal controls - chờ production test

**Merged 29/12**:
- #13532: Piper TTS dùng native `/synthesize` API thay vì OpenAI shape
- #12992: Normalize whitespace tại tool-call stream seams
- #12409: Honor caller's `always_ask` trong bounded delegate
- #12374: Dashboard "Keep thinking collapsed" button show check khi pressed
- #11299: Báo model tool call nào bị withheld

## 4. Điểm nổi bật cộng đồng

#12316 (SimpleX channel, XL) đang review - cho phép nhắn tin/gọi voice/video qua SimpleX không cần số điện thoại. Nhiều upstream feedback về UX.

#8486 (OpenAI gateway endpoint) vẫn `needs-author-action` - nhiều client tool cần gateway OpenAI-compatible để integrate ZeroClaw.

## 5. Ổn định & Bugs

**Critical fixes merged**:
- #13778: Runtime dùng nhầm agent key khi provider profile bị xóa → security hole
- #12643: Rolling log trim để lại file `.tmp` khi fail → disk leak
- #12499: Gateway spawn tasks với `spawn!` macro → INFO log spam

**Open bugs**:
- #13206: Anthropic long request timeout sớm do không dùng stream cho non-streamed turn
- #13472: Piper TTS gửi OpenAI request tới native server → closed bởi #13532

**Risk:high fixes pending merge**:
- #13622: Transcript rewrite race giữa các channel → mất message (needs manual test)
- #13404/#13385/#13401: 3 runtime changes lớn chờ review

## 6. Yêu cầu tính năng

#12707 (tracker): ADR-017 daemon-held OIDC refresh cho device session - 2 comment, đang implement.

#11324: Verify daemon identity trong `call_local` + chia sẻ 1 CLI daemon client - blocked, follow-up từ #10876.

## 7. Phản hồi người dùng

#13814: User report DingTalk cron delivery `ok` nhưng không nhận được message. Root cause: session webhook expire sau 24h, chuyển sang Open API fix.

Migration bugs (#13815-#13817, #13820): Internal team phát hiện khi test Feishu + custom provider sau migration.

## 8. Backlog & Roadmap

**Q1 2027 focus** (suy từ open PRs):
1. Hoàn thiện migration V2→V3 (5 PRs cleanup + test)
2. Merge 3 runtime risk:high PRs (#13404/#13385/#13401)
3. Matrix Goal production test (#11883)
4. OpenAI gateway endpoint (#8486) - cần author action

**Tech debt**:
- #13083 (approval capture + scope composition) - XL, chờ design review
- #13622 (transcript race) - cần manual test protocol
- #13206 (Anthropic timeout) - chờ stream protocol decision

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 29/12/2026

## 1. Tóm tắt hôm nay

Hoạt động tập trung sửa bug hệ thống agent và web search. Không có release mới. PR #3483 đóng (stale), PR #3510 mở xử lý lỗi context trong multi-agent setup.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**Pull Requests:**

- **#3510** (OPEN) - Fix agent session owner cho legacy history
  - **Vấn đề**: Multi-agent setup, routed agent lưu message vào session riêng nhưng legacy context manager đọc từ default agent → lệnh follow-up "Do 1" truy cập sai history
  - **Giải pháp**: Dùng session owner thay vì hardcode default agent
  - **Tác động**: Sửa lỗi context trong môi trường multi-agent/multi-workspace

- **#3483** (CLOSED/STALE) - Fix DuckDuckGo snippet mapping
  - **Vấn đề**: Result không có snippet → snippet của result sau ghép nhầm vào URL của result trước (do tách links và snippets thành 2 list riêng)
  - **Trạng thái**: Đóng do stale, không được merge

**Xu hướng**: 
- Tập trung stability cho multi-agent architecture
- Bug fixes quan trọng hơn features mới (cả 2 PR đều fix)

## 4. Điểm nổi bật cộng đồng

Không có. Issues/PRs đều 0 👍, không có tương tác cao.

## 5. Ổn định & Bugs

**Đang xử lý:**
- Multi-agent context isolation (#3510) - critical cho production multi-agent
- Web search data integrity (#3483) - đã stale, có thể chưa critical

**Mức độ**: Bugs ảnh hưởng UX khi scale (multi-agent) nhưng chưa gây crash.

## 6. Yêu cầu tính năng

**#3506** (OPEN/STALE) - Context.dev web search provider
- **Mục đích**: Thêm provider tùy chọn cho web search, user cung cấp API key → query đi qua Context.dev, xóa key → dừng gửi query
- **Use case**: User muốn thấy service nào xử lý query và kiểm soát data flow
- **Trạng thái**: Stale, chưa có implementation
- **Priority**: Thấp (0 upvotes, 1 comment)

## 7. Phản hồi người dùng

Rất ít tương tác. Issues/PRs mở bởi contributors nhưng không có discussion từ end users. Community engagement thấp trong 24h qua.

## 8. Backlog & Roadmap

Không có thông tin roadmap rõ ràng. Dựa trên activities:

**Backlog ngầm định:**
- Multi-agent stability (đang active)
- Web search provider extensibility (đề xuất nhưng stale)
- DuckDuckGo snippet bug (stale, có thể reopen nếu user report lại)

**Dự đoán**: Team ưu tiên multi-agent architecture over new features. Context.dev integration có thể delay hoặc reject.

---

**🚨 Lưu ý**: Project đánh stale aggressively - 2/3 items đều có tag stale trong <28 ngày. Maintainer workload cao hoặc contribution bar cao.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw ngày 2026-12-29

## Tóm tắt hôm nay

Không có release. Bot tự động đẩy image rebuild (`#4779`). Team merge 3 fix nhỏ về Teams file delivery và attachments. Đẩy 2 PR lớn về plugin hooks system (#4776, #4777).

## Releases

Không có.

## Tiến độ dự án

### PRs merged hôm nay
- **#3674** (Teams files): Thêm mime type cho outbound files. Teams từ chối file không có type.
- **#2625** (Teams manifest): Set `supportsFiles: true` trong manifest template. Fix #2461 — user gửi file bị drop im lặng.
- **#4765** (Teams fallback): Reply có file+text về channel nếu thread gốc bị xóa. Trước đó retry vào thread đã mất → fail.
- **#4607** (deps): Bump @anthropic-ai/sdk 1.7.0 → 1.18.0.

### PRs đang mở quan trọng
- **#4777 + #4776** (plugin hooks): Cho phép plugin chạy scripts tại các timing nhất định (trước message, sau tool call...). Thêm context, block action, hoặc gửi agent làm tiếp. Part 1 đọc `hooks.json`, part 2 chạy hooks trên Claude agent.
- **#4510** (router): Thread mới không đợi mailbox của siblings nữa → typing indicator hiện ngay.
- **#4541** (deja skill): Add `/add-deja` skill, search past sessions trong container.
- **#3837** (Signal fix bundle): Consolidate 3 fix về attachments, DM routing, outbound queue.
- **#3752** (WhatsApp): Giữ tất cả pending questions answerable, không chỉ cái mới nhất.

### Dependencies chờ merge
- #4772, #4773, #4774, #4716, #4677, #4643: Bump deps (anthropic SDK, MCP SDK, cron-parser, types, actions).

## Điểm nổi bật cộng đồng

- **#1492** (AWS Bedrock support): 6 👍, 3 comments. Org dùng Bedrock không xài được NanoClaw. Yêu cầu hỗ trợ Bedrock auth backend.
- **#4778** (Teams template unification): Setup manual vs guided dùng 2 file manifest khác nhau → fix ở 1 nơi không lan sang nơi kia.

## Ổn định & Bugs

### Đã fix
- **#2461 + #4742** (Teams files): `supportsFiles: false` hardcode + scheduled reply mất khi thread bị xóa. Cả 2 đóng.
- **#3674**: Teams files thiếu mime type → rejected.

### Đang mở
- **#4778**: Manual setup vs guided setup dùng 2 template → inconsistent.
- **#2695** (Signal images): Inbound image dùng host path, container không đọc được. Cần stage thành base64.

## Yêu cầu tính năng

- **#1492**: AWS Bedrock authentication backend.
- **#4778**: Unified Teams manifest template.
- **#4541**: Container session search với Deja Vu CLI.
- **#4777+#4776**: Plugin hooks system (đang implement).

## Phản hồi người dùng

Teams file handling có nhiều edge case:
- File không có mime type bị từ chối
- Manifest hardcode `supportsFiles: false` → silent fail
- Scheduled reply mất khi thread gốc bị xóa

User cần Bedrock support (6 upvotes).

## Backlog & Roadmap

Plugin hooks system gần xong (2 PRs mở). Teams unification (#4778) skill-level work. Signal attachment consolidation (#3837) chờ review. Bedrock support (#1492) không có timeline.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# Báo cáo Phân tích NullClaw - 2026-12-29

## 1. Tóm tắt hôm nay

Hoạt động yên ắng, không có issue mới. Hai PR cũ được cập nhật: #1086 sửa lỗi `Content-Type` gửi trùng khiến Exa search provider trả 400, #1099 nâng Alpine Docker base image từ 3.24 lên 3.25 (bot Dependabot).

## 2. Releases

Không có release mới.

## 3. Tiến độ dự án

**PR quan trọng:**

- **#1086** (mở từ 31/10): Sửa bug HTTP client gửi hai header `Content-Type` → Exa search provider lỗi 400. Root cause: `curlRequestWithProxy` set `Content-Type` trước, sau đó append caller headers không lọc trùng. Fix: skip `Content-Type` từ caller nếu đã set.
  - Trạng thái: OPEN, chưa merge sau 2 tháng → có thể đang chờ review hoặc test thêm
  - Impact: Mở khóa tính năng `web_search` với Exa provider

**Maintenance:**

- **#1099** (mở từ 14/12): Bot update Alpine 3.24 → 3.25 trong Docker image. Routine dependency bump, low risk.

**Xu hướng:** Tốc độ phát triển chậm trong dịp cuối năm. Hai PR pending merge, không có contributor activity mới.

## 4. Điểm nổi bật cộng đồng

Không có interaction (0 👍, không có comment ghi nhận). Community hoạt động thấp hoặc dữ liệu thiếu metadata comment count.

## 5. Ổn định & Bugs

**Bug đang fix:**

- **HTTP client gửi trùng header** (#1086): Blocking Exa search provider. Bug từ tầng HTTP util, ảnh hưởng tích hợp bên thứ ba. Fix đơn giản nhưng chưa merge → có thể chờ regression test.

**Stability:**

- Không có bug report mới → hệ thống tương đối ổn hoặc user base nhỏ/không report active.

## 6. Yêu cầu tính năng

Không có feature request mới trong 24h.

## 7. Phản hồi người dùng

Không có feedback mới. #1086 được tác giả PR phát hiện khi debug Exa integration → developer-driven fix, không phải user report.

## 8. Backlog & Roadmap

**Backlog visible:**

- Merge #1086 để unblock Exa search
- Merge #1099 để update base image (security patches trong Alpine 3.25)

**Roadmap:** Không có thông tin công khai. Dựa vào pattern:

- Dự án tập trung vào AI agent tooling
- HTTP/search provider integration đang được refine
- Docker image maintenance active → deployment/distribution là ưu tiên

**Nhận định:** Dự án trong giai đoạn maintenance thấp hoặc holiday slowdown. Hai PR đơn giản chưa merge sau weeks → có thể thiếu reviewer hoặc CI/test coverage chưa đủ tự tin.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>Qwen-Paw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# Báo cáo QwenPaw 2026-12-29

## 1. Tóm tắt hôm nay

Ngày 28-29/12 tập trung vào **refactoring Console UI** (#9533 unify settings) và **sửa lỗi runtime nghiêm trọng** (audio block breaking sessions #9536, sandbox deny_paths bypass #9537). 17 issues phản ánh backlog lớn từ tháng 3-12; 50 PRs với 3 XXXL-size đang review (unified chat #9425, harness switching #9165, settings unification #9533).

---

## 2. Releases

Không có release mới trong 24h.

---

## 3. Tiến độ dự án

### PRs quan trọng (mới hoặc XXXL)

**#9533** (OPEN, size/XXXL) – **Console settings unification**  
Hợp nhất UI quản lý model/MCP/channel vào cây cài đặt chung. Trước đây mở MCP editor → danh sách biến mất; cancel skill install → vẫn chạy. PR này group settings lại, persist editor state, clean up flows.

**#9425** (OPEN, size/XXXL) – **Unified chat với run recovery + per-chat tool isolation**  
Opt-in conversation view: giữ unsent text/streaming reply khi switch session, recover khi chat crash. Legacy chat vẫn là default. Relates #9086 (unbounded full_history saturates backend).

**#9165** (OPEN, size/XXXL) – **Harness switching (QwenPaw ⇄ Codex) trong cùng chat**  
User pick Harness bên cạnh model selector → switch giữa QwenPaw agent và Codex trong một conversation. Ví dụ: QwenPaw planning → Codex implement → QwenPaw review.

**#9513** (OPEN, size/XXL) – **Brazilian Portuguese i18n**  
Thêm pt-BR cho agent templates, sửa missing accents/untranslated strings trong Console.

**#9338** (OPEN, size/XL) – **Checkpoint long-running tool chains**  
Một turn vượt model input window (ví dụ chuỗi `write_file` dài) → checkpoint mid-turn, Scroll evict old messages rồi tiếp.

### Bugs nghiêm trọng được fix

**#9538** (OPEN, size/S) – **Fix `supports_audio=false` bị ignore**  
Closes #9536. Model có `supports_audio:false` vẫn replay audio blocks → provider 400 `code:3209 unsupported input_audio` → session break vĩnh viễn. PR strip audio khi unsupported, nhận diện error code 3209.

**#9539** (OPEN, size/S) – **Fix sandbox `deny_paths` bypass dưới `/etc` `/usr`**  
Closes #9537. `deny_paths=["/etc/hostname"]` không chặn được vì `/etc` được grant wholesale trước. PR chạy deny logic sau khi system read-only paths granted.

**#9304** (CLOSED) – **Fix steer "no_active_turn" toast**  
Closes #9303. Khi turn startup (`running` nhưng chưa có active turn), input đi vào steer path → `no_active_turn` toast. PR show "Agent starting, steer unavailable" thay vì raw error.

**#9153** (CLOSED) – **Fix channel delivery group isolation**  
Closes #9137. `_consume_queue()` drain nhiều payload cùng session → wrap trong 1 task → exception ở group đầu làm crash cả batch. PR isolate groups độc lập.

### Workflow improvements

**#9522** (OPEN) – **Keep loading older history after message sent**  
Console xóa loaded range + cache khi accept message → scroll up bị dừng. PR preserve cursor.

**#9516** (OPEN) – **Open/reveal workspace files from Desktop**  
docx/xlsx/pptx trước chỉ download được. Desktop giờ có "Open with default app" + "Reveal in Finder/Explorer".

**#9430** (OPEN) – **Bootstrap pip in uv venv**  
uv venv không có pip → updater fail. PR dùng `ensurepip` để seed pip.

**#9429** (OPEN) – **Sort skill pool by name or last update**  
Skill pool lớn chỉ sort by name ascending. PR thêm sort by update time, cả 2 directions.

**#9388** (OPEN) – **Fix Mission worker isolation**  
Closes #9359. Mission controller gửi workers về source checkout → conflict. PR dùng worktree riêng cho mỗi worker.

**#9358** (OPEN) – **Dedicated model for auto chat titles**  
Thêm `auto_title_config.model` optional → dùng model riêng cho title generation thay vì reuse chat model.

**#9421** (OPEN) – **`/history compact` explain compaction**  
Relates #9401. Command show Scroll compression check cuối: input estimate, overflow margin, threshold, actions.

**#9360** (OPEN) – **Retry MCP stdio drivers after timeout**  
stdio server timeout → disconnected vĩnh viễn. PR retry trong background với bounded schedule.

**#9418** (OPEN) – **Inject per-turn context vào subprocess env**  
Shell commands không thấy ContextVars (agent/session/user/channel). PR inject via env vars.

**#9414** (OPEN) – **Harden background task notification**  
Notifications target sai session, force `approval_level=off`, leak prompt text. PR fix ownership + policy.

### Closed PRs (merged or abandoned)

**#8318** (CLOSED) – `/steer` command for mid-execution guidance  
Closes #1775. Inject user messages mid-tool-execution vào current trajectory. Likely merged or superseded by steer infrastructure.

**#9307** (CLOSED) – **Upgrade llama.cpp to v1.1.1**  
QwenPaw-Flash + Piccolo từ `0.7.0-dev` → `v1.1.1`. Metal fix, Piccolo support.

**#5637** (CLOSED) – **Event-driven background subagent lifecycle**  
`spawn_subagent(background=True)` từ polling → event-driven. Child wakes parent khi done. Heartbeat + cancellation.

**#8170** (CLOSED) – **Tolerate DOM-mutation render errors + chunk-error retry**  
Rebase của #7889. Console boot watchdog, auto-reload khi entry chunk fail.

**#8102** (CLOSED) – **Boot watchdog với error surface**  
Entry chunk fail → show error + Reload button thay vì hang forever.

**#8636** (CLOSED) – **Omit rejected historical media**  
Closes #8629. Media rejection chỉ strip immediate retry. Historical media vẫn replay. PR strip luôn.

**#7989**, **#7988**, **#7987** (CLOSED, first-time-contributor) – Minor fixes  
- #7989: Markdown table scrollbar reachable  
- #7988: skip binary files in grep_search  
- #7987: Playwright `ignore_default_args` support

---

## 4. Điểm nổi bật cộng đồng

### Issues nhiều comments (backlog lâu năm)

**#8071** (27 comments, opened Oct 2026) – **Plugin theme extension**  
Plugins chỉ có `colorPrimary` knob. User muốn override semantic tokens (hover/surface/radius). Active discussion về API design.

**#9361** (7 comments, opened Dec 18) – **Gate auto memory recall**  
`auto_memory_search` trigger mọi message, không có min-length gate, không có token budget → 1 từ 2 chữ inject 1.4 vạn ký tự. Muốn: gate + budget + expose ReMe params.

**#7990** (5 comments, Sep 2026) – **Aliyun Token Plan thiếu `thinking_param_style`**  
Catalog không khai báo → Console hide thinking controls. Upstream hỗ trợ `reasoning_effort` / `thinking_budget`. Chờ catalog update.

**#1775** (5 comments, Mar 2026) – **Steer mode (inject mid-execution)**  
PR #8318 đã close issue này. Feature giờ có trong steer infrastructure.

**#6542** (4 comments, Jul 2026) – **Dialog crash → history loss**  
JSONL không real-time flush → crash mất log. Đề xuất auto-save mechanism. Likely fixed by unified chat #9425 run recovery.

**#8616** (4 comments, Nov 2026) – **2.3.0-beta.1 không start trên Win11 IoT LTSC**  
Path not found → AppHang. 2.2.2 works. Beta issue, chờ fix hoặc stable release.

**#7056** (3 comments, Aug 2026) – **Background task callback**  
`submit_to_agent` chỉ có polling qua `check_agent_task`. Muốn callback/webhook. PR #9414 addresses notification issues nhưng chưa rõ callback API.

**#9303** (3 comments, Dec 16) – **"no_active_turn" toast**  
Fixed by #9304 (closed). Toast giờ explain "Agent starting".

### New issues (Dec 28, 2 comments mỗi cái)

**#9535** – **Custom provider "decision" models không save được**  
Test connection OK nhưng save fail `unsupported_provider`. Catalog kiểm tra provider allowlist khi type=decision. Need catalog fix hoặc allowlist expansion.

**#9537** – **Sandbox deny_paths bypass**  
Fixed by #9539. Critical security issue.

**#9536** – **Audio block breaks session**  
Fixed by #9538. Critical runtime issue.

**#9540** (1 comment, Dec 28) – **`recall_history` schema chứa toàn bộ usage guide**  
Schema + scroll system prompt duplicate ~5.3K chars mỗi request. `BuiltinToolConfig.description` không override model-visible schema. User không thể tự thu gọn.

**#9086** (2 comments, Dec 6) – **QQ full_history=true saturates backend**  
Unbounded history → large sessions không recover qua `/new`. Relates #9425 (unified chat với recovery).

**#8442** (2 comments, Oct 2026) – **Linux desktop parity**  
Muốn deb + AppImage (Tauri chain, bundled Python, PyInstaller backend), Computer Use (Wayland portal), Chrome Native Messaging. Large request, chưa có timeline.

**#6635** (2 comments, Aug 2026) – **Console fail on slow networks**  
MB-level uncompressed API responses (skills list, chat history) vs 30s frontend timeout. Relates #9425 pagination/chunking.

**#8774** (2 comments, Nov 2026) – **Mid-turn steer (send-now)**  
Local implementation working, ask design feedback. Likely superseded by #8318 merged.

**#7461** (2 comments, Sep 2026) – **In-round queued events**  
Message mid-tool-execution → queued till turn ends. Muốn inject vào current trajectory. Relates steer infrastructure.

---

## 5. Ổn định & Bugs

### Critical fixes (Dec 28)

1. **Audio block breaking sessions** (#9536 → #9538)  
   `supports_audio:false` ignored → `400 code:3209` → session permanently broken. Fix: strip audio when unsupported, recognize error code.

2. **Sandbox deny_paths bypass** (#9537 → #9539)  
   `/etc/hostname` trong `deny_paths` vẫn readable vì `/etc` granted wholesale. Fix: deny logic sau system read-only grants.

3. **"no_active_turn" toast** (#9303 → #9304)  
   Input during startup → raw error. Fix: explain "Agent starting".

### Ongoing stability issues

- **QQ full_history saturation** (#9086): Large sessions không recover, relates unified chat #9425.
- **Slow network timeout** (#6635): MB responses vs 30s timeout. Needs pagination or compression.
- **Crash → history loss** (#6542): JSONL không real-time. Unified chat #9425 có run recovery.
- **Win11 IoT LTSC không start** (#8616): 2.3.0-beta.1 path not found. Chờ stable release.

---

## 6. Yêu cầu tính năng

### Infra & workflow

1. **Unified chat với run recovery** (#9425, XXXL PR open): Opt-in view, preserve state across switches, recover from crash.
2. **Harness switching** (#9165, XXXL PR open): QwenPaw ⇄ Codex trong cùng chat.
3. **Plugin theme extension** (#8071, 27 comments): Override semantic tokens, không chỉ `colorPrimary`.
4. **Background task callback** (#7056, 3 comments): Webhook thay vì polling.
5. **Linux desktop parity** (#8442, 2 comments): deb + AppImage, Computer Use, Chrome Native Messaging.

### Memory & context

6. **Gate auto memory recall** (#9361, 7 comments): Min-length gate, token budget, expose ReMe params.
7. **Checkpoint long tools** (#9338, XL PR open): Mid-turn checkpoint khi vượt input window.
8. **In-round queued events** (#7461, 2 comments): Inject mid-tool-execution vào trajectory. Relates steer.

### UI/UX

9. **Console settings unification** (#9533, XXXL PR open): Group model/MCP/channel settings, persist state.
10. **Sort skill pool** (#9429, M PR open): By name or update time, both directions.
11. **Open workspace files** (#9516, XL PR open): Desktop "Open with app" + "Reveal in Finder".
12. **Load older history after send** (#9522, S PR open): Preserve scroll cursor.
13. **Boot watchdog** (#8102, closed): Error surface + reload button khi entry chunk fail.

### Model catalog

14. **Aliyun Token Plan `thinking_param_style`** (#7990, 5 comments): Catalog thiếu khai báo → hide thinking controls.
15. **Custom provider "decision" models** (#9535, 2 comments): Save fail `unsupported_provider`.

---

## 7. Phản hồi người dùng

### Positive

- **First-time contributors active**: #7989, #7988, #7987 (Markdown table, grep binary skip, Playwright args), #9513 (Brazilian Portuguese i18n).
- **Steer mode working**: #8318 merged (closes #1775 from Mar 2026).
- **Stability fixes**: Audio block (#9538), sandbox bypass (#9539), no_active_turn toast (#9304) all closed within 1-2 days of report.

### Pain points

1. **Audio/video unsupported models**: #9536 session break vĩnh viễn → user phải manual clear history.
2. **Auto memory recall aggressive**: #9361 inject 1.4 vạn chars từ 1 từ 2 chữ, không tắt được.
3. **Sandbox security holes**: #9537 deny_paths bypass → potential leak.
4. **Slow network UX**: #6635 console timeout, no progress indicator.
5. **Background task polling**: #7056 không có callback, phải loop.
6. **Plugin theme limited**: #8071 chỉ có `colorPrimary`, không customize được surface/hover.
7. **Catalog lag**: #7990 Aliyun models thiếu metadata, #9535 custom providers không support decision type.
8. **recall_history token bloat**: #9540 schema + scroll prompt duplicate 5.3K chars.

---

## 8. Backlog & Roadmap

### Immediate priorities (PRs open, size XXXL)

1. **Console unification** (#9533): Merge settings UI, fix MCP/skill flows.
2. **Unified chat** (#9425): Opt-in recovery + per-chat isolation. Addresses #9086 QQ saturation.
3. **Harness switching** (#9165): QwenPaw ⇄ Codex in-chat.

### Near-term (PRs open, size L-XL)

4. **Checkpoint long tools** (#9338): Mid-turn eviction.
5. **MCP stdio retry** (#9360): Background reconnect.
6. **Open workspace files** (#9516): Desktop-only feature.
7. **Mission worker isolation** (#9388): Worktree per worker.
8. **Steer error handling** (#9304 merged): Explain unavailable states.

### Medium-term (issues với nhiều comments)

9. **Plugin theme API** (#8071, 27 comments): Design in progress.
10. **Gate auto memory recall** (#9361, 7 comments): Config pending.
11. **Background task callback** (#7056, 3 comments): Webhook design needed.

### Long-term (large requests)

12. **Linux desktop parity** (#8442): Tauri deb/AppImage, Computer Use, Native Messaging. No timeline.
13. **In-round queued events** (#7461): Deep agent loop change.

### Catalog maintenance

14. **Aliyun thinking params** (#7990): Update `model_catalog.json`.
15. **Custom provider allowlist** (#9535): Expand for decision models.

### Tech debt

16. **recall_history schema bloat** (#9540): ~5.3K chars duplicate. Need refactor.
17. **Slow network timeout** (#6635): Pagination or compression.
18. **Dialog flush** (#6542): Real-time JSONL write or auto-checkpoint.

---

**Tổng kết**: Dự án trong giai đoạn **consolidation + UX polish**. 3 XXXL PRs (settings, unified chat, harness) là foundational changes lớn. Security fixes (sandbox, audio) reactive nhanh. Backlog issues từ tháng 3-11 vẫn open → cần prioritization. Community active (first-time contributors, detailed bug reports). Roadmap clear ở infra (unified chat, harness), nhưng plugin API (#8071) và memory tuning (#9361) design chưa finalize.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*