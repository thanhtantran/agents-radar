# Bản tin Hệ sinh thái Hermes Agent 2026-12-31

> Issues: 139 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-31 02:00 UTC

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

# Báo cáo Hermes Agent — 2026-12-31

## 1. Tóm tắt hôm nay

Release canary mới (v1.1.2+canary.20261230). 30 PR mở, tập trung bảo mật (approval bypass, credential leak, redaction). 50 issue quan trọng hiển thị, nhiều P2 về cron/gateway/terminal.

---

## 2. Releases

### canary.20261230T064714Z-v1.1.2
- Build canary 30/12
- Desktop DMG (macOS arm64), MSIXBUNDLE (Windows x64)
- Changelog chưa chi tiết trong dữ liệu

---

## 3. Tiến độ dự án

### Security fixes (ưu tiên cao)
- **#179276**: Shell function/alias bypass approval prompt → judge by command it runs
- **#180044**: Mask `x-<name>-key` headers (functions-key, acme-key)
- **#180051**: Redact config.yaml copies, credential store files
- **#180053**: Withhold Azure sign-in env from commands (Entra ID profiles)
- **#180333**: Mask Vault unseal/recovery keys by label
- **#180413**: Hide stdin typed into process (`submit`, `write`) in progress lines
- **#180353**: Approval card shows program after empty variable (`API_KEY= rm -rf`)
- **#177550**: Editing fallback entries no longer writes API keys to config.yaml plain text
- **#180379**: Disconnect Claude Code in Hermes no longer signs out Claude Code itself

### Core fixes
- **#156208**: Gateway shutdown notices bounded by exit budget (network down at SIGTERM)
- **#177542**: Gateway restart no longer waits for whole Kanban backlog
- **#177546**: `/context`, `/usage`, `/status` show real context size after chat reopen
- **#177548**: Edit/restore/regenerate never rewinds different message
- **#180141**: Decouple `message_agent` from "Bot Chat" session title
- **#180366**: Dictation keeps words, Stop/Esc turns mic off
- **#180348**: New chat goes to agent just clicked, even while loading
- **#180406**: Text to copy keeps box + Copy button (yaml/text boxes preserved)
- **#180337**: One bad profile folder name no longer stops other gateways in Docker

### Backlog (cần quyết định)
- **#24770** [wontfix]: Multi-provider memory routing → closed as intentional (single-external-provider)
- **#24680**: `session_search` only indexes LLM summaries, not raw text → cross-session recall unreliable
- **#24806**: BLOCKED terminal command should terminate agent loop early
- **#129015**: Defer scheduled skill body loading (lazy load)

---

## 4. Điểm nổi bật cộng đồng

### Issues nhiều comments/reactions
1. **#24770** (302 comments, 2👍): Native multi-provider memory routing → wontfix (tool-schema bloat)
2. **#152998** (11 comments): Kanban board dependency edges between cards
3. **#148318** (10 comments, 3👍): Desktop session click replaces main tab, not focused tab
4. **#96993** (8 comments): Windows Chrome 151 app-bound encryption purges real-profile cookies

### Bugs ảnh hưởng UX
- **#157750**: Arabic (RTL) text scrambled in desktop/web UI (bidi not applied)
- **#171061**: `/model` cannot switch to model IDs with spaces
- **#143506**: Inline math with CJK (`$D_{\text{外}}$`) escaped to raw text
- **#173435**: Inbox fills with cron reports, no way to clear bulk

---

## 5. Ổn định & Bugs

### P2 (ưu tiên cao)
- **#136281** [CLOSED]: Update check fails 404 (stable.json)
- **#96993** [CLOSED]: Windows Chrome cookie copy purged on first launch
- **#110126**: Output-cap/truncation systemic failure across 4 subsystems (35+ open issues)
- **#24964**: Google Chat replies land in wrong thread under concurrent mentions
- **#141857**: `load_config` cache thrashes between scoped/unscoped callers
- **#87856**: `API_SERVER_ENABLED=false` ignored, server starts if key exists
- **#135175**: Photon zombie-stream watchdog never fires (plan allowlist rejection)
- **#24687** [CLOSED]: `_discovered` flag set before imports complete (TOCTOU)

### P3 (trung bình)
- **#97296**: Kanban dispatcher SIGSEGV in Network.framework atfork (macOS 27)
- **#24681**: `vision_analyze` fails with kimi-coding provider
- **#141050**: `skill_manage` symlink-blind, creates duplicate inside existing skill dir
- **#137332**: `browser_exec` cuts stderr at head, drops exception line
- **#171092** [CLOSED]: "Add provider..." opens Providers for global route, not current connection

---

## 6. Yêu cầu tính năng

### Mới/đang thảo luận
- **#179809** (3 comments): Add TinyASR as local STT provider for dictation
- **#177573**: Record target anchor on staged skill proposals (approval flow)
- **#173435**: Manage cron reports in Inbox (bulk dismiss, auto-expire)
- **#152998**: Kanban dependency edges (always or hover)
- **#24817**: Show active/loaded skills (`/skills active`, TUI status)

### Cũ nhưng có động thái
- **#78744**: Telegram `sendDice` support + stop dropping inbound dice
- **#47762** [CLOSED]: `send_message` tool no longer renders Rich Messages (Telegram)

---

## 7. Phản hồi người dùng

### Desktop UX
- **#148318**: Session click behavior confusing (replaces main, not focused tab)
- **#143506**: CJK in math expressions broken
- **#102850** [CLOSED]: "This machine" hardware shows remote backend, not client

### CLI/Terminal
- **#24911**: Webhooks option missing in gateway setup wizard
- **#24959**: Fresh install → `hermes acp` dependency incompatibility
- **#164768** [CLOSED]: `hermes -z` auto-approves dangerous commands even with `manual` mode

### Gateway/Sessions
- **#176713**: Hot re-serve leaves TUI WebSocket pinned to retired authority
- **#173476**: `/model` listing shows config.yaml default after restart, not persisted override

---

## 8. Backlog & Roadmap

### Cần quyết định (needs-decision)
- **#24770**: Multi-provider memory → closed wontfix
- **#24680**: Session search indexing strategy
- **#129015**: Defer skill loading in cron
- **#143359**: OpenRouter `aspect_ratio: auto` for edits
- **#24987**: Yuanbao cron home delivery
- **#24968**: Gated cognitive core runtime (large blast radius)

### Effort-medium → effort-large
- Systemic output-cap fix (#110126) → 4 subsystems
- Multi-scope PRs (#24968, #24680)

### Salvage status
- High salvage: #24323 (restart notification reauth), #24992 (acp ImportError clarity)
- Medium salvage: nhiều fix nhỏ
- Low salvage: #24968 (cognitive core)

---

**Trend:** Security hardening (redaction, approval bypass) chiếm ưu tiên. Desktop UX polish tiếp tục. Cron/gateway stability cải thiện. Systemic issues (#110126) chưa giải quyết.

---

## So sánh hệ sinh thái chéo

# Báo cáo So sánh Hệ sinh thái AI Agent - 2026-12-31

## 1. Tổng quan hệ sinh thái

Hệ sinh thái AI agent cuối 2026 đang trong giai đoạn **consolidation và hardening**. 9 dự án tracked, chỉ 5 active (Hermes, OpenClaw, NanoBot, Zeroclaw, NanoClaw, QwenPaw). Focus chuyển từ feature race sang security, stability, session management.

**Signal chính:**
- Security sprint đồng loạt (11 PR bảo mật QwenPaw, 7 hardening issues NanoClaw, approval bypass fixes Hermes)
- Session-state bugs chiếm 40% issue volume (message loss, context corruption, delivery retry)
- Multi-channel reliability (chat order fixes Zeroclaw, Slack onboarding OpenClaw)
- Không có release lớn → mature projects đang polish, chưa ready ship

---

## 2. Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Hoạt động 24h | Mức độ cộng đồng | Trạng thái |
|-------|--------|-----|----------|--------------|-----------------|-----------|
| **Hermes Agent** | 139 | 500 | 1 | Canary build, 7 security PRs | Medium (302 comments top issue) | Mature, hardening phase |
| **OpenClaw** | 121 | 500 | 0 | 30 PRs, session-state fixes | Low (11 comments max) | Active dev, stability focus |
| **NanoBot** | 8 | 34 | 0 | 3 merged, 13 WebUI polish PRs | Low | Systematic UX debt paydown |
| **Zeroclaw** | 3 | 50 | 0 | 7 merged, chat channel hardening | Low | Production-ready, narrow contributor base |
| **NanoClaw** | 15 | 38 | 0 | 7 hardening issues, plugin hooks stack | Low | Infrastructure hardening push |
| **QwenPaw** | 6 | 29 | 0 | 11 security PRs, backup bugs | Medium (6 comments top issue) | Security audit sprint |
| **PicoClaw** | 3 | 0 | 0 | Critical security issue, fork discussion | Low | Unmaintained, community forking |
| **NullClaw** | 0 | 0 | 0 | Không hoạt động | None | Abandoned/dormant |
| **IronClaw** | 0 | 0 | 0 | Không hoạt động | None | Abandoned/dormant |

---

## 3. Vị thế Hermes Agent

### Điểm mạnh
- **Largest mindshare**: 302 comments trên 1 issue (multi-provider memory) → community engaged nhất
- **Fastest iteration**: canary builds daily, 500 PRs (highest velocity)
- **Broadest scope**: Desktop app, CLI, gateway, cron, webhooks - full platform
- **Security responsive**: approval bypass, credential leaks fixed trong 24h

### Điểm yếu
- **Systemic issues chưa giải quyết**: output-cap bug ảnh hưởng 4 subsystems, 35+ open issues
- **Desktop UX friction**: session click confusing, RTL text broken, CJK math broken
- **Cron reliability**: reports spam inbox, job acceptance but silent fail
- **Context compaction**: sau compaction cần re-confirm position (manual recovery)

### So với competitors
- **OpenClaw**: tương đương về scale (500 PRs), nhưng OpenClaw tập trung session-state reliability hơn, Hermes bao rộng hơn (cron, webhooks, gateway)
- **Zeroclaw**: production-ready hơn (systematic test, small PRs), nhưng contributor base hẹp (70% 1 người)
- **QwenPaw**: audit security sâu hơn (11 PRs/ngày), nhưng backup/restore broken → chưa production-ready
- **NanoBot**: polish UX methodical nhất (13 PRs cùng author, Linear tracking), nhưng scope nhỏ (WebUI only)

**Verdict**: Hermes dẫn về mindshare và scope, nhưng stability/reliability sau Zeroclaw. Session management sau OpenClaw. Security posture sau QwenPaw audit sprint.

---

## 4. Hướng kỹ thuật chung

### Multi-agent delegation & routing (3/9 dự án)
- **Zeroclaw**: turn linking, cancel cascade, peer-agent relay (#13655, #13861, #13392)
- **NanoClaw**: A2A routing fix (#4392), plugin hooks cho inter-agent coordination (#4776-#4789)
- **QwenPaw**: Claude Agent switch (#9565), harness federation

Pattern: delegation không còn experimental, đang fix edge case (routing, approval flow, context preservation).

### Session-state hardening (5/9 dự án)
- **OpenClaw**: activity recap persistence, context provider trim, session-history fixes
- **Hermes**: context size tracking sau reopen, edit/restore never rewind different message
- **Zeroclaw**: durable turn linking, delivery retry qua restart
- **NanoClaw**: thread context timing, delivery retry keeps session alive
- **QwenPaw**: backup/restore checkpoint `.git`, forking race condition

Trend: session không survive restart → major pain point, đang được fix toàn ecosystem.

### Security sandbox strengthening (4/9 dự án)
- **QwenPaw**: macOS Seatbelt bypass, auth loopback + proxy bypass, path traversal
- **NanoClaw**: mount isolation, egress per-group, approval gates
- **Hermes**: approval bypass (shell alias), credential redaction (config.yaml, env vars)
- **PicoClaw**: tilde expansion bypass workspace sandbox (chưa fix)

Pattern: security audit wave, focus sandbox escape và auth bypass. macOS Seatbelt `deny_paths` không reliable, nhiều projects hit same bug.

### Chat channel reliability (2/9 dự án)
- **Zeroclaw**: 3 PRs fix message order (Bluesky, Reddit, Discord newest-first → oldest-first)
- **OpenClaw**: Slack onboarding friction (suggested prompts missing, permission scopes)

Insight: multi-channel support không còn về API integration, đang fix UX và message delivery semantics.

### Plugin/extension APIs (3/9 dự án)
- **NanoClaw**: hooks.json, provider-specific hooks (#4776-#4789)
- **QwenPaw**: theme tokens (shape/depth/focus #9474), You.com search plugin
- **NanoBot**: MCP tool search với Chinese/Japanese (Han/kana bigram tokenization)

Trend: extension points standardizing, focus multi-language và provider-specific customization.

---

## 5. Điểm khác biệt

### Chiến lược phát triển

| Dự án | Chiến lược | Evidence |
|-------|-----------|----------|
| **Hermes** | Platform breadth (desktop, CLI, gateway, cron) | 500 PRs, canary builds, full-stack feature set |
| **OpenClaw** | Session reliability first | 30 PRs session-state trong 24h, diamond lobster priority system |
| **Zeroclaw** | Production-grade quality | 70% PRs 1 author, systematic test, size:L/XL focus |
| **QwenPaw** | Security-first audit | 11 security PRs/ngày, sandbox escape sweep |
| **NanoBot** | UX methodical polish | 13 PRs cùng author, Linear tracking, focus WebUI |
| **NanoClaw** | Infrastructure hardening | 7 hardening issues, container isolation, egress control |

### Feature differentiation

**Hermes uniqueness:**
- Kanban board dependency edges (requested, not in others)
- Gateway hot re-serve (TUI WebSocket pinning issue)
- Cron home delivery (Yuanbao specific)

**OpenClaw uniqueness:**
- FaceTime audio integration (#202916)
- MCP per-agent scoping strategy (#72591)
- Android expired secret prompt cards (#186494)

**Zeroclaw uniqueness:**
- Voice Call channel health endpoint (TTS not production yet)
- Shell memory ceiling opt-in (cgroup v2 delegate)
- Telegram alias channel quickstart

**QwenPaw uniqueness:**
- Multi-harness federation (QwenPaw + Claude + Codex trong cùng chat)
- SystemOne custom decision models
- Full-duplex voice chat

**Insight**: Mỗi dự án có 1-2 killer features không copy được ngay (Hermes: gateway ecosystem, Zeroclaw: voice channel, QwenPaw: multi-harness, OpenClaw: mobile polish).

### Cộng đồng

| Dự án | Contributor model | Community health |
|-------|------------------|------------------|
| **Hermes** | Diverse, 302 comments top issue | Engaged nhưng systemic issues chưa giải quyết |
| **OpenClaw** | Maintainer-driven, responsive | Low interaction nhưng fast bug close (P1/P2 trong 24h) |
| **Zeroclaw** | Dominant contributor (70%), quality-focused | Low interaction, production deployment signal |
| **QwenPaw** | Security audit contributor (#ulinkcode 7 PRs), backup bug reports | Medium engagement, critical bug reports |
| **NanoBot** | Single-author UX polish wave | Low interaction, design ownership clear |
| **PicoClaw** | Fork-driven, maintainer abandoned | Community splitting, security risk |

**Risk**: PicoClaw và dormant projects (NullClaw, IronClaw) → abandoned code với security vulnerabilities. Ecosystem consolidating vào 5-6 active projects.

---

## 6. Mức độ trưởng thành cộng đồng

### Tier 1: Production-ready
- **Zeroclaw** ⭐⭐⭐⭐⭐
  - Systematic test coverage, small PR strategy, production deployment inferred
  - Security: memory ceiling, side-effect-free health checks
  - Stability: chat order fixes, delivery retry, session-history refactor
  - Risk: narrow contributor base (bus factor 1)

- **Hermes Agent** ⭐⭐⭐⭐
  - Broad platform, canary builds, security responsive
  - Pain: systemic output-cap, desktop UX friction, cron reliability
  - Community: highest engagement, but slower systemic fixes

### Tier 2: Active development
- **OpenClaw** ⭐⭐⭐⭐
  - Fast bug turnaround (P1/P2 close trong 24h), session-state focus
  - Pain: mobile UX (Android hang, iOS placeholders)
  - Community: maintainer-driven, low interaction nhưng responsive

- **QwenPaw** ⭐⭐⭐
  - Security audit sprint (11 PRs), multi-harness federation unique
  - Critical blockers: backup/restore broken, forking race condition
  - Community: medium engagement, critical bug reports detailed

- **NanoClaw** ⭐⭐⭐
  - Infrastructure hardening push, plugin hooks systematic
  - Pain: delivery retry gaps, A2A routing bugs
  - Community: low interaction, technical focus

### Tier 3: Niche/polish
- **NanoBot** ⭐⭐⭐
  - Methodical UX polish (13 PRs Linear-tracked), context compaction fixed
  - Scope: WebUI only, không có broader platform ambition
  - Community: low, single design owner

### Tier 4: At-risk
- **PicoClaw** ⭐
  - Unmaintained, critical security bug (tilde expansion sandbox bypass)
  - Community forking, legitimacy unclear
  - Risk: abandoned code với active security vulnerabilities

- **NullClaw, IronClaw** ⚠️
  - Zero activity, assumed abandoned
  - Risk: stale code, no security maintenance

---

## 7. Tín hiệu xu hướng

### Ngắn hạn (Q1 2027)

**Security audit wave kết thúc**
- QwenPaw, NanoClaw, Hermes đều trong security sprint
- Expect: batch security releases Q1, advisories cho sandbox escape (macOS Seatbelt), auth bypass patterns
- Action: projects chưa audit (OpenClaw, NanoBot) sẽ follow

**Session-state reliability table stakes**
- 5/9 projects đang fix session persistence, delivery retry, context corruption
- Expect: session không survive restart → solved problem trong 2-3 tháng
- Action: projects không fix → user churn

**Multi-channel maturity**
- Chat order semantics fixed (Zeroclaw), Slack onboarding polish (OpenClaw)
- Expect: channel integration không còn về API binding, focus message delivery guarantees và UX polish

### Trung hạn (2027)

**Agent-to-agent coordination standardization**
- Zeroclaw (turn linking), NanoClaw (plugin hooks), QwenPaw (multi-harness) đang build inter-agent protocols
- Expect: federation standards emerge, không còn proprietary delegation
- Risk: fragmentation nếu không có shared protocol

**Plugin/extension ecosystem**
- NanoClaw hooks.json, QwenPaw theme tokens, NanoBot MCP tool search
- Expect: marketplace hoặc registry cho plugin, focus multi-language và provider-specific extensions
- Risk: security vetting cho third-party plugins

**Desktop/mobile parity**
- OpenClaw focus mobile UX, Hermes desktop polish
- Expect: feature parity cross-platform, không còn web-first bias
- Action: projects không support mobile → niche

### Dài hạn (2028+)

**Ecosystem consolidation**
- 9 projects → 5 active → expect 3-4 dominant platforms
- PicoClaw, NullClaw, IronClaw abandoned/forked
- Survival criteria: security maintenance, session reliability, community engagement

**Voice/multimodal standardization**
- Zeroclaw Voice Call channel, QwenPaw full-duplex voice, Hermes dictation
- Expect: voice không còn experimental, production TTS/STT integration
- Risk: provider fragmentation (aimlapi.com, TinyASR, local models)

**Federation vs walled gardens**
- Multi-harness (QwenPaw) vs single-platform (Hermes)
- Expect: federation wins nếu có shared protocol, walled gardens win nếu UX significantly better
- Signal: QwenPaw multi-harness + Claude Agent → federation trend

---

## Khuyến nghị chiến lược

### Cho Hermes Agent

**Ưu tiên 1: Giải quyết systemic issues**
- Output-cap bug (#110126) ảnh hưởng 4 subsystems, 35+ open issues → major credibility hit
- Cron reliability (silent fail, inbox spam) → production blocker
- Action: dedicated sprint, không add features cho đến khi fixed

**Ưu tiên 2: Session-state hardening**
- Context compaction không preserve position, edit/restore bugs
- Benchmarks: OpenClaw session persistence, Zeroclaw delivery retry
- Action: audit session lifecycle, add self-healing và retry logic

**Ưu tiên 3: Security audit**
- Approval bypass fixes reactive, không có proactive sweep
- QwenPaw đang audit (11 PRs/ngày), NanoClaw hardening (7 issues)
- Action: systematic security review, sandbox escape testing (macOS Seatbelt, tilde expansion)

**Leverage strengths:**
- Gateway ecosystem unique → build on it (federation protocol, plugin marketplace)
- Canary builds → fast iteration advantage, use for beta testing risky fixes
- Community engagement highest → crowdsource systemic issue reproduction cases

**Avoid:**
- Feature breadth expansion (Kanban edges, webhooks polish) trước khi stability solid
- Desktop UX polish (RTL, CJK math) nếu core (session, cron) chưa reliable

### Cho ecosystem

**Collaboration opportunities:**
- Shared security advisory (sandbox escape patterns, auth bypass)
- Federation protocol (agent-to-agent coordination)
- Plugin security vetting (registry với sandboxing standards)

**Differentiation opportunities:**
- Voice/multimodal production-ready (Zeroclaw TTS đang experimental)
- Mobile-first platform (OpenClaw đang polish Android/iOS)
- Multi-language robustness (NanoBot Chinese/Japanese, QwenPaw chưa có)

---

**TL;DR**: Hệ sinh thái đang mature, focus security và stability. Hermes dẫn mindshare nhưng có systemic issues. Session-state hardening và agent federation là trend chính 2027. 3-4 platforms sẽ survive consolidation, criteria: security maintenance + session reliability + community engagement.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw - 2026-12-31

## 📊 Tóm tắt hôm nay

Ngày 31/12 tập trung vào ổn định: 500 PR (30 hiển thị), 121 issue (50 hiển thị). Nhiều bug session-state, security boundary, message-loss được fix. Không có release mới.

## 🚀 Releases

Không có release trong 24h qua. Release gần nhất: v2026.12.24.

## 💻 Tiến độ dự án

### PR nổi bật đang mở:

**Session & State:**
- #236667: Fix activity recaps mất sau refresh provider (P2, silver shellfish)
- #234007: Ngăn memory exhaustion với Codex chat dài & plugin history (XL, gold shrimp)
- #236624: iOS giữ chat gần đây đọc được khi kết nối chậm (P2, unranked krab)
- #236691: Show photo một lần với caption gốc (P2, silver shellfish)

**Voice & Call:**
- #236497: Thêm limit inbound call riêng (P2, silver shellfish)
- #202916: Fix FaceTime hung up khi audio write sau SoX respawn (P1, CLOSED)

**CLI & Security:**
- #236736: Reject malformed gateway.suspend.prepare replies (P2, NEW)
- #233861: CLI paste-token/api-key ignore blank --profile-id (P2, security, CLOSED)
- #233176: `attach` với blank --session target main session (P2, security, CLOSED)
- #232920: `mcp tools` blank --include/--exclude xóa toolFilter (P2, security, CLOSED)

**Update & Infra:**
- #236485: Cho phép rollback về release sau chạy main build (P1, XL, OPEN)
- #236723: Keep update check không đổi agent DB files (P2, gold shrimp)

### Issue quan trọng:

**P1 High-Impact:**
- #232461: `<<` freeze Gateway (58s @ 32KB) - CLOSED
- #233451: Diagnostics export overwrite file với trailing slash - CLOSED
- #215616: PR sandbox workspace separation (security-sensitive) - OPEN

**Session-State:**
- #236431: Keep queued follow-ups sau restart
- #236569: Cron claim committed nhưng không launch
- #236086: Read-only update check đổi offline DB files
- #233374: Finishing model check undo newer session choice

**Message Loss:**
- #236174: Windows gateway restart mất answer đang progress
- #226270: Backtick-quoted MEDIA attachments collapse/drop files
- #235686: Related - Slack DM deletion không withdraw queued reply

## 🌟 Điểm nổi bật cộng đồng

**Top bình luận (11 comments):**
- #209745: Telegram voice auth resolved wrong agent store (CLOSED, P2, security)

**Diamond lobster issues (nhiều impact):**
- 36 issues được đánh giá 🦞 diamond lobster
- Tập trung: session-state, security, message-loss, ux-friction

**Maintainer attention:**
- #236730: Android chat đứng 60s khi connection chết (P2, waiting maintainer)
- #236722: Linux desktop chậm theo chuột/bàn phím do XFCE compositing (P2, needs repro)
- #236618: Choose agent/model/effort trong ACP clients (P2, waiting maintainer)

## 🐛 Ổn định & Bugs

### Bug được fix hôm nay:

**Security & CLI:**
- 7 issues về blank input bypass validation (--profile-id, --session, --include/exclude) - TẤT CẢ CLOSED
- #236735: `gateway suspend` chấp nhận malformed replies
- #236709: resolveOpenAIClientBaseUrl return untrimmed string

**Performance:**
- #232461: `<<` XML filter O(n²) freeze - FIXED
- #231968: CLI agent delete giữ 100 FD + 70MB sau trash

**Session & State:**
- #229270: Telegram forward with comment → 2 turns (CLOSED)
- #214676: Codex native-command new thread mỗi turn (CLOSED)
- #233680: macOS credential recovery không tên profile

### Vẫn OPEN:

**High Priority:**
- #72591: Per-agent MCP server scoping (120 processes với 12 agents)
- #186494: Android giữ expired secret prompt cards (needs /reset + force-stop)
- #196718: CLI read fail khi CLI khác giữ schema lease

## 🎯 Yêu cầu tính năng

**New Features OPEN:**
- #236618: ACP client chọn agent/model/reasoning effort
- #236431: Giữ queued follow-ups sau restart
- #129599: Buzz channel policy & lifecycle (P3, needs decision)

**Infrastructure:**
- #72591: Scope MCP servers per-agent (giảm từ 120 → ~50 processes)
- #139428: Test audit - giảm redundant test code (5.5M LOC @ 13,268 files)

## 💬 Phản hồi người dùng

### Pain points chính:

1. **Session reliability:**
   - Message loss khi restart/delete/slow connection
   - State inconsistency khi provider refresh
   - Follow-up queue không survive restart

2. **CLI security gaps:**
   - Nhiều commands bypass validation với blank input
   - Profile/session selection không robust

3. **Mobile UX:**
   - iOS chat placeholders khi offline
   - Android 60s hang khi connection chết thầm lặng
   - Expired secret cards không tự clear

4. **Performance:**
   - XML filter O(n²) với heredoc syntax
   - Memory exhaustion với long Codex chat
   - 120 MCP processes không cần thiết

### Positive:

- Maintainers responsive: nhiều P1/P2 được CLOSE trong 24h
- Security-sensitive issues được ưu tiên
- Clear issue rating system (🦞 diamond lobster → 🌊 tidepool)

## 🗺️ Backlog & Roadmap

### In-progress (high merge risk):

- #215616: Sandbox workspace separation (security, compatibility risk)
- #234007: Codex memory pagination (XL, compatibility risk)
- #236485: Backward schema compatibility (P1, data-loss risk)

### Queued (clawsweeper tags):

**Fix-shape-clear (ready):**
- 15 issues marked queueable-fix
- Tập trung: session-state, blank input validation

**Needs decision:**
- 8 issues needs-product-decision
- 6 issues needs-maintainer-review
- #72591: MCP scoping architecture choice

### Test & Quality:

- #139428: Test suite audit (342b7fc: 649 Vitest shards)
- #236739: Worker prompt pin E2E flaky test
- #236728: Doctor plugin inspection fails on main

### Documentation:

- 7 open docs bugs
- #233631: GPT-Live 1.2 Codex với ChatGPT sign-in
- #234178: Telemetry page thiếu catalog download info
- #228077: Automation refused job docs không chính xác

---

**Trend:** Sprint cuối năm focus ổn định, security hardening, session reliability. Backlog cleanup tốt (nhiều CLOSED). Main có vài regression (test fails) cần fix trước release tiếp.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot 2026-12-31

## Tóm tắt hôm nay

30 PR mới merge/đóng trong 24h, tập trung sửa WebUI UX và bảo mật. Không có release. Hoạt động chính: fix context compaction bug, guard destructive actions, polish interaction ergonomics.

## Releases

Không có release.

## Tiến độ dự án

### Merged PRs quan trọng:

**Core fixes:**
- #7762: Restored session replay compacted messages → đã sửa, checkpoint logic fixed
- #7761: Context provider trim leading indent → đã sửa, preserve formatting
- #7770: Typer 0.33 compat (Python 3.14 CI break) → merged

**WebUI polish wave (cùng author @chengyongru):**
- #7656: Secret edit cancel flow → không còn erase optional keys
- #7662: Config drafts guard + usage chart fix + light theme contrast
- #7754: Search match scroll stability khi Markdown load

### Open PRs đang review:

**High priority:**
- #7772 (mới): Reject cron từ subagent (subagent tạo job nhưng không run được)
- #7766: Chinese/Japanese tool search (Han/kana bigram tokenization)

**WebUI ergonomics stack (13 PRs cùng author):**
- Confirmation dialogs cho security/destructive actions (#7706, #7704)
- Settings save unification (#7707, #7701 Linear panel)
- Hit target enlargement (#7713), hover intent delays (#7714)
- Animation polish (#7720, #7726 text reflow)
- Context graph + token chart improvements (#7725)
- Desktop titlebar drag + tiling (#7735)
- File diff inline default (#7733), keyboard shortcuts (#7732)

Pattern: systematic UX debt paydown. Mỗi PR focus một vấn đề nhỏ, có Linear issue link.

## Điểm nổi bật cộng đồng

**Hot issues:**
- #7769: Subagent cron jobs accepted nhưng fail silent → PR #7772 đã có fix
- #7771: Chat Completions adapter gửi `name` field cho tool message, strict gateway reject (AdaPtion fails)
- #7765: Android WebView compatibility (AI-Lamp porting blocked)

**User pain points:**
- Cron từ subagent: accepts nhưng không warn user khi fail
- Chinese tool descriptions không match query
- Linux `date +%H:%M` blocked khi `restrictToWorkspace` on (Windows drive letter regex false positive)

## Ổn định & Bugs

**Đã sửa:**
- Context compaction replay bug (critical: duplicate messages sau restore)
- Leading indent stripped trong runtime context
- Python 3.14 CI break (Typer deprecation)

**Đang sửa:**
- #7771: OpenAI-compatible adapter schema mismatch (tool message `name` field)
- #7767: Linux exec tool false positive trên path check
- #7763: MCP tool search với Chinese descriptions

**Stability trend:** Core bugs được fix nhanh (1 day turnaround). WebUI polish systematic nhưng không phải critical.

## Yêu cầu tính năng

- #7759: Automatio web_search provider (PR ready, chờ collaborator access)
- #7765: Optional WebUI build target cho Android WebView cũ

Không có feature request lớn. Tập trung polish existing features.

## Phản hồi người dùng

**Positive signals:**
- UX polish PRs có Linear issue tracking → organized workflow
- Bug reports có reproduction steps rõ ràng
- Contributor có branch ready trước khi mở issue (#7759)

**Pain areas:**
- Multi-language support gaps (Chinese, Japanese trong tool search)
- Mobile/embedded platform compat (Android WebView)
- Subagent execution model không intuitive (cron, local_trigger)

## Backlog & Roadmap

Không có roadmap công khai trong data.

**Inferred priorities từ PR activity:**
1. WebUI UX debt paydown (13 PRs active)
2. Multi-language robustness (Chinese/Japanese tokenization)
3. Platform compatibility (Android, old WebView)
4. Safety/confirmation flows (destructive actions)

**Technical debt focus:** Settings state management, hover/focus interactions, scroll stability, animation performance.

---

**Key metrics:**
- 34 PRs (30 shown): 3 merged trong 24h, 27 open
- 8 issues: 3 closed, 5 open
- Velocity: fast bug turnaround, systematic polish

Pattern: mature project, focus quality over velocity. Single-contributor polish wave indicates design ownership.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo Zeroclaw 2026-12-31

## 1. Tóm tắt hôm nay

Day đóng 7 PR, mở 7 mới. Tập trung hardening chat channel (Bluesky, Reddit, Discord đảo chiều thứ tự tin nhắn cũ → mới), cleanup test/config (share fixture, verify path chính xác), đóng WeCom health-check side-effect. 1 PR rủi ro cao (external reranker auth + custom CA) đang review.

---

## 2. Releases

Không có release.

---

## 3. Tiến độ dự án

### Merged hôm nay (7 PR)
- **#13617** (size:L): tách `zeroclaw-skills` ra crate riêng khỏi runtime → tăng modularity, build cache
- **#13661** WeCom health-check: thay literal message → webhook test (zero side-effect), parse `errcode` đúng → Channel Doctor không gửi tin spam
- **#13657** OpenRouter: đẩy idle timeout lên > 300s cho slow first-token
- **#13662** WhatsApp: queue force-voice reply ngoài voice chat context
- **#13646** CLI: catch SIGPIPE trên `| head` → exit sạch thay vì abort
- **#13636** TTS: strip markdown/emoji trước dispatch → speech không đọc `:)` và backtick
- **#13648** observability: fan-out broadcast hook → nhiều hook cùng nhận event

### Open PR quan trọng
- **#13861** (size:XL): final approval+recovery stack vào Matrix adapter. Session-history refactor lớn, preserve strict approval, thread, attachment
- **#13655** (size:XL): link durable peer-agent turn, cancel cascade, preserve runtime parent_id → cancel cả delegation subtree
- **#13643** (size:XL): `capability_status` tool read-only cho browser enum → agent query trạng thái browser
- **#13659** (size:XL): suppress duplicate reply khi model ghi text vào cả assistant content VÀ send_via body
- **#13660** (size:XL): Discord `slash_builtin_ask` opt-out → channel bỏ `/ask` nhưng giữ chat command + skill slash
- **#13634** (size:L): shell memory ceiling opt-in (`shell_max_memory_mb`), cgroup v2 delegate → kill subprocess vượt RAM
- **#13644** (size:M): Voice Call channel dừng advertise capability → chỉ còn health endpoint, chưa TTS production
- **#13650** (size:M): Quickstart cho đặt alias channel Telegram thứ 2 (trước fix hardcode `telegram.telegram`)
- **#13639** (size:M): generate TTS/transcription feature-matrix từ `slot_names()` → sync với registry

### Trend
- **Hardening chat channel**: 3 PR fix order (Bluesky #13885, Reddit #13887 reverse unread inbox oldest→first; Discord #13772 reassemble split message)
- **Safety**: WeCom health-check side-effect-free #13661, shell memory ceiling #13634, test lock directory #13888
- **Delegation & session**: large stack #13861, turn linking #13655, capability query #13643
- **Quickstart UX**: alias Telegram #13650, parse RPC capability #13640 (gate SOP tab)

---

## 4. Điểm nổi bật cộng đồng

- **#9665** (closed): WeCom health-check gửi tin thực → Channel Doctor spam user. Merged #13661 fix
- **#13883** (open): Bluesky dispatch unread newest-first → multi-post thread ngược. Contributor kstanghere đã PR #13885 fix
- Dependabot bump js-yaml 4.3.2→4.3.3 (security patch)

Interaction thấp trên issue (0-2 comment), nhưng contributor hoạt động nhanh (Audacity88 author 70% PR, kstanghere fix 2 chat order bug cùng ngày).

---

## 5. Ổn định & Bugs

### Closed bugs
- **#13661** WeCom health → gửi tin test thực, false positive
- **#13662** WhatsApp force-voice → không queue ngoài voice chat
- **#13646** CLI SIGPIPE → abort thay vì exit sạch

### Open bugs
- **#13883** Bluesky dispatch newest-first → thread message ngược thứ tự (đã có PR #13885 fix)
- **#13887** Reddit inbox unread → dispatch newest-first, follow-up message đảo (đã PR)
- **#13659** duplicate reply khi model ghi text vào cả content VÀ send_via (PR đang mở)

### Risk cao
- **#13879** external reranker auth + custom CA cert: `tls_ca_cert_path` PEM, `api_key` Bearer. Risk: CA trust mở rộng attack surface. Needs review.
- **#9420** Anthropic OAuth stored profile: large risk:high PR, 7 tháng mở. vrurg trusted contributor, integrated qua follow-up. Chưa merge chính.

---

## 6. Yêu cầu tính năng

- **#13881** (docs): stability-tiers page cho v1.0.0 checklist → người dùng biết update nào safe
- **#13660** Discord `slash_builtin_ask` opt-out → cho phép custom slash command không conflict `/ask`
- **#13643** `capability_status` tool → agent query browser disabled/unavailable/policy-blocked
- **#13886** (new): AI API (aiapi.network) provider → hosted multi-lab model, prepaid credit, OpenAI-compatible

Feature req ít, focus hardening existing code.

---

## 7. Phản hồi người dùng

User vyahhi report Bluesky newest-first dispatch (issue #13883). Contributor kstanghere fix luôn Reddit + Bluesky cùng pattern (PR #13887, #13885) → community responsive.

Không thấy upvote nhiều hay discussion dài → user base nhỏ hoặc private deployment.

---

## 8. Backlog & Roadmap

Không có roadmap công khai trong data. Infer từ label:
- **v1.0.0 checklist** (#13881): stability-tiers doc → gần milestone stable
- **Goal Mode V1** (#13373 draft 17/17): worker turn context refactor lớn, chưa merge
- **Session history stack** (#13861): approval+recovery integration → production-grade delegation

Priority: hardening chat channel, delegation/approval stack, test coverage.

---

## Insight

Zeroclaw mature phase: 70% PR là fix/refactor/test, 30% feature. Contributor base hẹp (Audacity88 dominant), nhưng quality cao (small PR, test shared, no fluff). AI agent ecosystem focus: multi-channel reliability (chat order, health-check side-effect-free), delegation (turn linking, approval), security (memory ceiling, CA trust). Day không có drama hay breaking change → production-ready signal.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 31/12/2026

## 🎯 Tóm tắt hôm nay

Không có release hay PR mới. Hoạt động tập trung vào 3 issues: fork community do repo chính unmaintained, đề xuất tích hợp AI/ML API provider, và phát hiện lỗ hổng bảo mật exec tool bypass workspace sandbox qua tilde expansion.

## 📦 Releases

Không có.

## 🚀 Tiến độ dự án

**Status: Unmaintained**

- Issue #3417: Maintainer chính đã bỏ dự án, fork active tại `afjcjsbx/picoclaw` đang được community thảo luận
- Không có PR nào merged trong 24h qua
- Xu hướng: Community đang phân tán sang fork, dự án gốc có nguy cơ obsolete

## 👥 Điểm nổi bật cộng đồng

**#3417 - Active Fork Discussion** (9 comments)
- Community đang di cư sang fork do repo gốc không có maintainer
- Tranh luận về việc nên dùng fork nào, legitimacy của fork mới
- Phản ánh nhu cầu rõ ràng: user vẫn cần dự án này

**#3484 - AI/ML API Integration** (7 comments)  
- Đề xuất add aimlapi.com làm OpenAI-compatible provider
- 400k users đang dùng platform này
- Thảo luận về API key config và model selection trong UI

## 🐛 Ổn định & Bugs

**#3511 - Security: Tilde Expansion Bypass** ⚠️
- **Severity: HIGH** - exec tool safety guard bị bypass
- Root cause: Guard check `~` raw string trước khi shell expand
- Attack vector: `~/.picoclaw/config` pass guard nhưng shell expand thành absolute path ngoài workspace
- Status: Mới phát hiện 30/12, chưa có patch
- Impact: Sandbox breakout, file access ngoài workspace

**Technical detail:**
```
Guard sees: "~/.picoclaw/file"  → OK (không phải absolute)
Shell runs:  "/home/user/.picoclaw/file" → Bypass workspace check
```

## ✨ Yêu cầu tính năng

**#3484 - AI/ML API Provider**
- Request: Add aimlapi.com vào danh sách named providers
- Benefit: Access 10k+ models qua 1 API key
- Use case: User với AI/ML API key configure chat model trong Web UI
- Status: Đang thảo luận implementation approach

## 💬 Phản hồi người dùng

- **Frustration với maintenance**: User muốn dự án tiếp tục phát triển nhưng maintainer gốc không active
- **Security concern**: User b3hu report bug bảo mật nghiêm túc, chờ response
- **Provider diversity**: User muốn nhiều AI provider hơn, không chỉ OpenAI

## 🗺️ Backlog & Roadmap

**Critical:**
- Fix #3511 security bypass (chưa có ETA)
- Quyết định governance: official fork hay revive repo gốc?

**Feature queue:**
- AI/ML API integration (#3484)

**Risk:** Không có maintainer active xử lý security issue. Community fork có thể patch trước repo gốc.

---

**Khuyến nghị:** User nên theo dõi fork `afjcjsbx/picoclaw` cho updates nhanh hơn. Security issue #3511 cần hotfix ngay.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 2026-12-31

## 1. Tóm tắt hôm nay

Ngày bận về bảo mật và hardening: 7 issue hardening mới (#4794, #4793, #4792, #4791, #4750, #4749, #4748, #4747), tập trung vào cách ly container, kiểm soát egress, và approval workflow. Team đẩy 3 stack PR lớn về plugin hooks (#4776->#4789, 7 PR liên tiếp). Fix nhiều bug cũ: delivery retry, thread context, approval timeout.

## 2. Releases

Không có release chính thức. 1 PR bot (#4803) bump agent image từ `v2026.11.0` sang `v2026.11.0-20261230T1613` - build hardened thường kỳ.

## 3. Tiến độ dự án

### Plugin hooks (7 PR stack)
Stack lớn nhất ngày: #4776 thêm đọc/chạy `hooks.json`, sau đó #4777 (Claude), #4787 (OpenCode), #4788 (Codex), #4789 (Cursor) hook vào từng provider. Plugin giờ chạy script tại điểm định sẵn (message arrive, turn start). Core infra PR #4776, provider-specific đi theo.

### Hardening push
7 issue hardening filing cùng ngày (#4747-#4750, #4791-#4794), 3 fix PR (#4760 merged, #4796, #4805 open). Chủ đề:
- Mount cách ly: skill mount chỉ những skill được chọn (#4794), symlink check cho state volume (#4749), compose doc ngoài group RW (#4748)
- Egress per-group: lockdown theo agent thay vì toàn install (#4793), OneCLI allowlist riêng
- Approval cho sensitive action: task script/recurring creation (#4792)
- Untrusted data marking: quote và tool output tag (#4791)
- Approval ID collision: prevent question ID clash (#4747)

Package validation đã merge (#4760, fixes #4759): apt/npm name allowlist enforce, isolated build context.

### Cross-session context & delivery
#4785 fix thread context: group thread chỉ nhận context từ top level, không từ sibling. 

Delivery fixes đẩy xa: #4805 giữ task session sống khi retry reply, #4797 deliver answer đến sau khi question expire, #4032 (cũ, vẫn open) báo agent khi message fail vĩnh viễn, #4227 (cũ) back off rate-limit thay vì drop.

### Slack polish
3 PR Slack nhỏ về UX: #4801 doc về Agent experience, #4806 pin suggested prompts khi mở DM, #4800 bỏ mention buttons không tồn tại. Issues #4802, #4799 report prompts missing khi Slack chưa chạy, buttons show khi app thiếu `assistant:write`.

### Agent-to-agent routing
#4392 (cũ, still open): relay reply đúng session - A asks B, B asks C, C answers, B relay về A. Hiện chọn session sai.

## 4. Điểm nổi bật cộng đồng

Issue nhiều eyes nhất: **#4396** (Rootless Podman) - 1 comment, opened 11-15, cập nhật 12-30. Yêu cầu Podman session driver không cần `docker` group (root-equivalent). Các PR Podman cũ patch core path, cần viết lại cho session driver seam.

PR #4510 (new thread không đợi sibling mailbox) và #4785 (group thread context) giải quyết context timing issues - thread context seed trước khi mailbox ready.

## 5. Ổn định & Bugs

### Bugs đã fix (merged/closed)
- #4795 (closed), #4798 (merged): Iron Proxy auth tests leak dev token
- #4721 (closed), #4757 (merged): stored message bên task bị skip vẫn trigger turn
- #4759 (closed), #4760 (merged): add-package chưa validate apt/npm name
- #4462 (merged): Claude CLI answer nhiều input cùng lúc, runner queue tụt sau

### Bugs open đang fix
- #4804, #4805: one-off task reply mất nếu session đóng trước retry
- #4802, #4806: Slack suggested prompts không show khi Slack chưa chạy
- #4799, #4800: welcome mention buttons mà app không có
- #4587: WhatsApp refused send ghi thành delivered
- #4699: wake start container cho closed session, không ai supervise
- #4264: stranded outbound journal block session wake

## 6. Yêu cầu tính năng

**Plugin hooks**: Stack PR #4776-#4789 implement. Cho phép plugin chèn logic tại turn lifecycle points.

**Rootless Podman**: #4396 request lại (opened 11-15). Cần driver mới, không patch core.

**Proton Mail**: #4218 (adapter), #3726 (skill) vẫn open từ 09-06. Native IMAP/SMTP qua Bridge. Adapter đã move sang `channels` branch, chờ review.

## 7. Phản hồi người dùng

Không có discussion/comment thread sôi. Issues và PRs phần lớn technical, ít góp ý user end.

#4396 (Rootless Podman) có 1 comment support - vấn đề security cho Linux user không muốn `docker` group.

Slack issues (#4799, #4802) show onboarding friction: app setup bằng tay thiếu scope, prompts không xuất hiện.

## 8. Backlog & Roadmap

Backlog lớn vẫn open:
- Cross-session context (#4785, #4510): đang fix thread sync và timing
- Delivery robustness (#4032, #4227, #4805): retry, rate-limit, fail notification
- A2A routing (#4392): relay đúng session
- Mount security (#3680 từ 08-30): allowlist mount bypass

Hardening push (#4747-#4750, #4791-#4794) show roadmap gần: strengthen container isolation, approval gates, egress control per-group.

Plugin hooks stack (#4776-#4789) sẽ merge dần, mở rộng extension point.

Proton Mail (#3726, #4218) chờ adapter review - feature lớn từ 09-06.

---

**Nhận xét**: Ngày 30/12 tập trung hardening và bảo mật infrastructure. Plugin hooks là công việc feature lớn nhất. Bug fixes xử lý edge case delivery và context timing. Không có bùng nổ community activity hay release.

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

# Báo cáo Hoạt động QwenPaw - 2026-12-31

## 1. Tóm tắt hôm nay

Ngày cuối năm, dự án tập trung vào **bảo mật và sửa lỗi nền tảng**. 11 PR bảo mật được mở trong 24h (sandbox escape, auth bypass, injection vulnerabilities). Không có release. Cộng đồng báo cáo backup/restore bugs và forking issues với `/ultrawork`.

---

## 2. Releases

Không có release mới.

---

## 3. Tiến độ dự án

### Security hardening sprint (11 PRs)

**Sandbox escape fixes:**
- #9576: macOS Seatbelt `deny_paths` bypass qua symlink và writable mount
- #9573 (issue): `deny_paths` không ngăn symlink và bị override bởi allow rules

**Auth vulnerabilities:**
- #9572: loopback no-auth exemption bypass qua trusted proxy
- #9567: `has_registered_users()` trả về `False` khi `auth.json` parse fail → skip auth
- #9566: FastAPI `inspect.signature()` không thấy `ctx` dependency → middleware bypass

**Injection & path traversal:**
- #9570: Git router không reject option-like refs (`-o`, `--upload-pack`)
- #9571: backup restore không validate `agent_id` → path traversal
- #9568: creator AST validator miss coroutine introspection (`cr_frame`, `gi_code`)
- #9569: managed runtime không block `GIT_*` và `NODE_OPTIONS` env vars

**Fallback & runtime:**
- #8020: model fallback cooldown (đợi 5 chu kỳ trước khi retry mô hình lỗi)
- #9558: decouple worker startup khỏi platform connectivity (chậm → timeout)

### Feature PRs
- #9565: Claude Agent và ACP plugin support (follow-up #9165)
- #9564 + #9563: You.com search provider và tool plugin
- #9425: ChatNext default với run recovery
- #9417: full-duplex voice chat
- #9474: shape/depth/focus theme tokens (Group 2 của #8071)

### Bug fixes
- #9562: restore checkpoint `.git` directories (file-only backup)
- #9560: sweep toàn bộ pending notifications (không chỉ 500 newest)
- #9557: cache session timestamp formatter (perf)
- #9546: custom SystemOne decision models
- #8628: model fallback metadata trong chat response
- #8445: legacy Streamable HTTP MCP servers
- #8384: Docker runtime khi Hub chạy trong container
- #8389: `QWENPAW_CORS_ORIGINS` runtime load
- #7729: Java MCP `jsonRpcError` envelope
- #7825: crontab DOW numeric expansion

---

## 4. Điểm nổi bật cộng đồng

**Top issues (theo bình luận):**
1. #9552 (6 comments, closed): backup fails khi chọn workspace, restore không khôi phục model config
2. #9574 (3 comments, open): `/ultrawork` ở session 2 mark superseded forks của session 1
3. #9549 (3 comments, closed): backup fail sau restore với `conversation deletion cleanup is pending`

**Security awareness:** Người dùng #ulinkcode mở 7 security PRs trong 1 ngày → audit sweep.

---

## 5. Ổn định & Bugs

### Critical
- **Backup/restore broken** (#9552, #9549): workspace backup fail, model config mất, cleanup pending block
  - Fix: #9562 (restore checkpoint `.git`)
- **Forking race condition** (#9574): session 2 `/ultrawork` kill session 1 forks
- **Auth bypass** (#9567, #9572): loopback + proxy config → no-auth
- **Sandbox escape** (#9573, #9576): macOS Seatbelt `deny_paths` không hoạt động

### Medium
- **Background task timeout** (#9553): wake turn hard-cancel sau 600s khi agent đang làm việc
- **Git injection** (#9570): option-like refs không bị reject
- **Path traversal** (#9571): backup restore `agent_id` không validate

### Resolved
- #9552: closed sau 6 comments
- #9549: closed sau 3 comments

---

## 6. Yêu cầu tính năng

### Mới (PRs opened today)
- **You.com search** (#9563, #9564): provider thứ 4 cho `web_search` tool
- **Claude Agent** (#9565): switch giữa QwenPaw và Claude trong cùng chat
- **Voice chat** (#9417): full-duplex với agent handoffs
- **Theme tokens** (#9474): shape/depth/focus cho plugin UI

### Đang review
- **Model fallback cooldown** (#8020): deprioritize broken models
- **ChatNext default** (#9425): run recovery + per-chat tool isolation
- **SystemOne custom models** (#9546): support OpenAI-compatible endpoints

---

## 7. Phản hồi người dùng

### Pain points
1. **Backup không tin cậy**: workspace fail, model config mất (#9552)
2. **Forking confusing**: session 2 kill session 1 work (#9574)
3. **Git worktree wrong repo**: forked agent dùng default repo thay vì bound repo (#9575)
4. **Background task timeout**: wake turn cancel khi agent đang làm (#9553)

### Positive
- Không có feedback tích cực rõ ràng trong 24h

---

## 8. Backlog & Roadmap

### Immediate (security fixes)
- Merge 11 security PRs (auth, sandbox, injection)
- Fix backup/restore critical bugs

### Short-term (open PRs)
- ChatNext default rollout (#9425)
- Voice chat (#9417)
- Claude Agent (#9565)
- Model fallback cooldown (#8020)

### Long-term (inferred)
- Multi-harness support (QwenPaw + Codex + Claude)
- Full plugin API với theme tokens (#9474)
- MCP compatibility (Java SDK, legacy Streamable HTTP)

**Xu hướng**: Dự án shift từ feature development sang **security hardening** (11 security PRs trong 1 ngày). Backup/restore bugs block production use.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*