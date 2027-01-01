# Bản tin Hệ sinh thái Hermes Agent 2027-01-01

> Issues: 125 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2027-01-01 02:00 UTC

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

# Báo cáo Hermes Agent ngày 2027-01-01

## 📊 Tóm tắt hôm nay

Phát hành canary build mới (v1.1.2), tập trung sửa lỗi trải nghiệm Desktop và cải thiện tích hợp messaging platform. Activity tăng đột biến với 50+ PRs được merge/update, chủ yếu xử lý regressions từ redesigned Desktop UI và các vấn đề streaming trên Feishu/Discord.

## 🚀 Releases

**canary.20261231T064742Z-v1.1.2** (31/12/2026)
- Desktop builds cho macOS (Apple Silicon), Windows x64
- Không có changelog chi tiết, nhưng các PR merged gần đây cho thấy tập trung:
  - Sửa Desktop UI regressions (#163051 tracker có 31 comments)
  - Cải thiện performance trên Windows (#170304)
  - Sửa lỗi streaming trên messaging platforms

## 📈 Tiến độ dự án

**Merged PRs quan trọng:**

🎯 **Desktop UX fixes:**
- #181176: Bỏ confirmation dialog vô nghĩa khi quit, chỉ cảnh báo khi thực sự mất data
- #181234: Windows dictation giờ chỉ rõ là Windows chặn microphone + hướng dẫn Settings
- #181237: Sửa 6 core E2E specs để match redesigned UI
- #175681: Thêm "Mark all as read" cho Inbox (fix #171893)

🔧 **Infrastructure & Performance:**
- #149481: Fix silent data loss trong concurrent dashboard backups (CRITICAL)
- #170304: Fix Windows Desktop timeout 120s khi cold start sau update
- #163521: Fix main process block 8-110s do sync SQLite + unreachable probes

🌐 **Messaging Platform fixes:**
- #6432: Feishu streaming qua interactive cards thay vì plain text edits
- #6422: Feishu card action replies dùng đúng open_message_id (fix 99992354 error)
- #128029: Signal giữ nguyên code verbatim, fix MONOSPACE range misalignment

🛠️ **Tools & Agent:**
- #117124: Saved chats với tool call id dài >64 chars không còn fail trên OpenAI models
- #117742: Skills có colon trong description không còn vanish/refuse edits
- #179190: Fix Kanban worker crashes khi compression_deferred race với lock

**Open PRs đáng chú ý:**
- #181238: Browser page được pin giờ không mất khi switch chat
- #181233: Provider stream errors hiện dạng plain text giờ được show rõ ràng, không retry mù
- #181228: Webapp giờ giữ agent names/titles cho remote machines

## 🔥 Điểm nổi bật cộng đồng

**Top issues theo engagement:**

1. **#163051** (31 comments, 4👍): Desktop redesign bugs tracker - mega-thread tracking regressions
2. **#127621** (16 comments, 10👍): Assistant response duplicated bug - vẫn OPEN, chưa có root cause fix
3. **#144503** (10 comments): Session turn lease hết hạn khi laptop sleep >298s

**Pain points lặp lại:**
- Desktop performance trên long sessions/multi-tab (#169879)
- Feishu streaming và thread handling (#39526, #61000, #119033)
- Context compression race conditions (#179190)

## 🐛 Ổn định & Bugs

**Critical fixes merged:**
- Data loss: #149481 (backup race), #179190 (worker crashes)
- Auth/security: #34001 (custom provider timeout ignored), #180714 (token redaction gaps)
- UX regressions: #153394 (Bot Mode "Wrong backend" latch), #146818 (tab title hiện draft)

**Vẫn OPEN với severity cao:**
- #127621: Response duplication (16 comments, không có conclusive fix)
- #144503: Sleep/wake lease expiry (cần xử lý wall clock vs process time)
- #47742: vision_analyze native fast path breaks với providers không hỗ trợ tool results

## 💡 Yêu cầu tính năng

**Được merge:**
- #171618: `read_file` giờ pick up được long lines bị cut off
- #111090: Discord explicit transcription modes với bounded lifecycle

**Đang review:**
- #159798 (5 comments, 1👍): Android Auto support - community demand cao cho hands-free trong xe
- #33683 (4 comments, 1👍): Discord voice-channel participation
- #84921 (5 comments, 4👍): Setting tắt auto URL→link conversion trong Desktop

## 💬 Phản hồi người dùng

**Workflow pain points:**
- Inbox cron reports tràn lan, không có bulk clear (#173435, #171893)
- Model picker không nhớ sort preference (#169504)
- Desktop sluggish trên macOS với long sessions (#169879)

**Platform-specific:**
- Windows users: Git/Python helper launches block main thread (#180140)
- Feishu users: Streaming quality thấp, card actions fail (#6432, #6422 addressing)
- Telegram users: /model chỉ show 9/14 models lần đầu (#169191)

## 📋 Backlog & Roadmap

**Sweeper tags indicate priorities:**
- `sweeper:priority-1`: Memory review cancellation (#145920 - MERGED), profile-context cron fallback (#34243)
- `sweeper:priority-4`: Browser real-profile lifecycle (#103591), Discord voice (#33683)
- `sweeper:priority-6`: Kanban duplicate cards (#145741)

**Infra concerns:**
- Multiplex profile async delegation still broken cho secondary profiles (#131279)
- Git/platform-specific bugs: Windows uninstall (#34185), macOS sleep handling

**Feature requests pending decision:**
- `sweeper:needs-decision`: 20+ issues cần PM triage
- Notable: Android Auto, Discord voice, per-directory soul.md (#53349)

---

**Xu hướng:** Team đang dọn dẹp regressions từ Desktop redesign (#163051 tracker), tăng cường messaging platform stability, và fix data integrity issues. Community engagement tập trung vào UX polish và platform parity (Android Auto, voice features).

---

## So sánh hệ sinh thái chéo

# Phân tích Hệ sinh thái AI Agent - 2027-01-01

## 📊 Tổng quan

Hệ sinh thái AI agent rộng lớn, phân tầng. Hermes Agent dẫn đầu về scale (125 issues, 500 PRs, release canary hàng ngày). OpenClaw theo sát (85/500, 3 releases LTS). NanoBot + QwenPaw mid-tier (16-20 PRs, bug fixes). PicoClaw + IronClaw dormant/low activity. NullClaw zero signal.

Desktop UX + messaging platform stability = focus chung. Hermes + NanoBot polish Desktop regression, fix Feishu/Discord/Telegram streaming. OpenClaw hardening sandbox + iOS perf. QwenPaw giải Windows encoding + session perf.

## 🔢 Bảng so sánh

| Dự án | Issues | PRs | Releases | Activity | Community | Maturity |
|-------|--------|-----|----------|----------|-----------|----------|
| **Hermes Agent** | 125 | 500 | 1 (canary) | 🔥🔥🔥 50+ merged | 🌟🌟🌟 mega-threads | Production |
| **OpenClaw** | 85 | 500 | 3 (LTS track) | 🔥🔥 30+ merged | 🌟🌟 process mature | Extended-stable |
| **NanoBot** | 16 | 17 | 0 | 🔥 7 merged | 🌟 responsive | Active dev |
| **Zeroclaw** | 9 | 50 | 0 | 🔥 30+ active | 🌟 small core team | Pre-1.0 |
| **QwenPaw** | 12 | 20 | 0 | 🔥 20 PRs | 🌟 enterprise feedback | Scaling phase |
| **NanoClaw** | 5 | 40 | 0 | 🔥 40 PRs infra | 🌟 maintainer-driven | Hardening |
| **PicoClaw** | 3 | 4 | 0 | ❄️ stale cleanup | ⚠️ abandoned | Unmaintained |
| **IronClaw** | 1 | 0 | 0 | ❄️ infra done | 💤 quiet | Maintenance mode |
| **NullClaw** | 0 | 0 | 0 | 💀 no signal | - | - |

## 🎯 Vị thế Hermes Agent

**Leader về scale + velocity:**
- 50+ PRs merged/active trong ngày (cao nhất)
- Canary build hàng ngày (CI/CD mature nhất)
- 31-comment mega-thread (#163051 Desktop redesign tracker) = engagement peak
- Extended-stable (OpenClaw) ngang bằng maturity, nhưng Hermes bản canary velocity gấp đôi

**Strategic focus:**
- Desktop UX polish (6 core E2E specs rewrite cho redesigned UI)
- Multi-platform messaging (Feishu streaming cards, Signal MONOSPACE fix, Discord tool call IDs)
- Data integrity (silent loss fixes #149481 backup race, #179190 compression crash)

**Pain points lộ:**
- Desktop perf trên long sessions (#169879, #170304 cold start 120s)
- Response duplication (#127621, 16 comments, no root cause)
- Feishu quality gap (streaming via cards workaround, error handling #6422)

**Community health:** Mega-threads (31 comments), 10👍 issues, multi-timezone contributors. Production-scale problems (laptop sleep >298s #144503).

## 🛠️ Hướng kỹ thuật chung

**1. Desktop-first shift:**
- Hermes: redesign UI regression cleanup (#163051 tracker)
- NanoBot: Windows native controls, iOS grain texture, tray menu i18n
- OpenClaw: iOS memory leak sweep (3 PRs UIFontMetrics eager, SeqGap race, offline check)

**2. Messaging platform hardening:**
- Hermes: Feishu interactive cards, Signal code verbatim, Telegram model picker
- NanoBot: SimpleX channel (#7779), Windows/iOS polish
- NanoClaw: WhatsApp approval queue (#4812), Signal DM routing (#2694), iMessage native backend

**3. Security boundary tightening:**
- OpenClaw: sandbox separation (#215616), prototype pollution sweep (7 PRs)
- Zeroclaw: shell approval leak (#13911 HIGH), config folder perms (#13921)
- QwenPaw: Windows ACL read-only mount leak (#9579), orphan SID cleanup

**4. Performance optimization:**
- OpenClaw: iOS eager computation fixes (#238091)
- QwenPaw: session switch 5-13s (#9582), batch fork lookup, lazy-load tool schema (#9584)
- NanoClaw: session wake timeout (#4814), journal lock (#4264)

**5. Data integrity:**
- Hermes: concurrent backup race (#149481), compression worker crash (#179190)
- Zeroclaw: event sourcing (#12926), SQLite+JSONL backends (#12934)
- OpenClaw: age pruning active sessions (#235725)

## 🔍 Điểm khác biệt

**Architecture:**
- **Hermes**: monolith với canary velocity, Desktop integrated
- **OpenClaw**: extended-stable LTS track, 2-tier release (stable/canary)
- **Zeroclaw**: event sourcing redesign (#12926), Goal Mode V1 stack (7 PRs)
- **QwenPaw**: enterprise runtime separation (#9143 remote tools, #9130 team runtime)

**Platform strategy:**
- **Hermes + NanoBot**: Desktop polish + messaging parity (Feishu/Discord/Telegram)
- **NanoClaw**: channels-first (WhatsApp/Signal/iMessage stability P0)
- **QwenPaw**: Windows-heavy (encoding bugs, ACL issues, sandbox fixes)

**Community engagement:**
- **Hermes**: mega-threads (31 comments), production users (laptop sleep 298s)
- **OpenClaw**: process mature (sweeper tags, size/proof labels)
- **NanoBot**: quick turnaround (report + fix same day #7512/#7513)
- **QwenPaw**: enterprise contributors (#9143, #9130 internal implementations upstream)
- **PicoClaw**: abandoned (security PRs stale-closed)

**Release discipline:**
- **Hermes**: canary daily, no formal stable
- **OpenClaw**: 3 releases (stable, extended-stable, latest) = LTS commitment
- **Others**: 0 releases = pre-stable churn

## 📈 Mức độ trưởng thành

**Tier 1 (Production-ready):**
- **Hermes**: canary velocity, mega-thread engagement, data loss fixes priority
- **OpenClaw**: LTS track, sweeper process, prototype pollution sweep

**Tier 2 (Active scaling):**
- **QwenPaw**: 20 PRs, enterprise feedback, Windows focus
- **NanoClaw**: 40 PRs infra hardening, channels stability P0
- **Zeroclaw**: Goal Mode V1, event sourcing redesign, v1.0 roadmap (#12712)

**Tier 3 (Functional dev):**
- **NanoBot**: 7 merges, responsive (same-day fix), CJK improvements

**Tier 4 (Low/No signal):**
- **IronClaw**: multi-arch build done, quiet
- **PicoClaw**: security PRs ignored, stale bot closes everything
- **NullClaw**: zero activity

## 🔮 Tín hiệu xu hướng

**1. Desktop UX chiến trường chính:**
- Hermes redesign regression cleanup = scale pain
- NanoBot Windows controls + iOS grain = platform parity push
- OpenClaw iOS perf sweep = mobile catching up

**2. Messaging platform = critical path:**
- Hermes Feishu streaming cards workaround = quality gap
- NanoClaw WhatsApp/Signal/iMessage P0 fixes = adoption blocker
- NanoBot SimpleX (#7779) = encrypted messaging demand

**3. Enterprise runtime separation:**
- QwenPaw remote tools (#9143) + team runtime (#9130) = multi-tenant need
- Zeroclaw Goal Mode V1 (7 PRs) = complex workflow support
- OpenClaw sandbox separation (#215616) = security boundary maturity

**4. Windows platform tax:**
- QwenPaw: encoding mojibake, ACL leaks, console fail
- NanoBot: ExecTool false positive, Windows dictation UX
- Zeroclaw: Qdrant socket failures, stack overflow
- **Insight**: Windows edge cases disproportionate effort vs user base

**5. Security hardening wave:**
- OpenClaw: 7 prototype pollution PRs
- Zeroclaw: 3 HIGH security fixes (#13911, #13910, #13921)
- QwenPaw: ACL cleanup, sandbox escapes
- **Pattern**: maturing codebases hit prototype pollution + boundary escapes

**6. Performance optimization shift:**
- QwenPaw session switch 5-13s = NFS workspace pain
- OpenClaw iOS eager computation = mobile battery concern
- Hermes Desktop cold start 120s = user churn risk
- **Trend**: performance now UX blocker, not just nice-to-have

**7. Community health indicator:**
- **Hermes mega-threads** = engaged production users
- **QwenPaw enterprise feedback** = serious adoption
- **PicoClaw stale-close** = death spiral
- **NanoBot same-day fix** = responsive but small

**Prediction Q1 2027:**
- Desktop UX polish completes, messaging platform stability plateau
- Enterprise features (team runtime, remote tools) merge upstream
- Windows platform issues consolidate or projects drop support
- Security boundary hardening becomes table stakes
- Performance tuning = competitive differentiator
- Projects without LTS track (NanoBot, QwenPaw, Zeroclaw) ship 1.0 or stagnate

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# BÁO CÁO PHÂN TÍCH HOẠT ĐỘNG OPENCLAW - 01/01/2027

## 📊 Tóm tắt hôm nay

OpenClaw tập trung vào stability patching và technical debt cleanup. Nhiều PR fixes cho edge cases (prototype pollution, memory leak iOS, race condition trong sessions). Issue spike 238xxx series show active CI/testing improvements. Three releases đều maintenance-focused (2026.12.25, 2026.11.36 extended-stable, 2026.12.24).

## 🚀 Releases

### v2026.12.25 (31/12)
- **Gateway restart recovery**: Completed answers survive restart during delivery
- **Codex improvements**: Wait for in-progress summary, no message duplication
- **Sandbox safety**: Prevent newer host save overwrite

### v2026.11.36 Extended-Stable (31/12)
- Gateway-only LTS build
- November 2026 base + critical security/reliability patches
- Stable track for conservative deployments

### v2026.12.24 (31/12)
- **Rollback safety**: Failed upgrade keeps chats + HEARTBEAT.md
- **Knowledge versioning**: Compare/restore page versions
- **Plugin install UX**: Install cards for review before execution

## 🔧 Tiến độ dự án

### High-priority PRs

**Security/Critical** (8 PRs):
- #236792 [P1]: Keep `/btw` on selected Claude CLI account - prevents API charge leakage
- #215616 [P1]: Separate shared sandbox workspaces - security boundary hardening
- #234833 [P1]: Fix model-discovery probe SIGKILLing Claude Code during OAuth
- #238105 [P1]: Include login shell startup in command approvals - command execution transparency

**Performance** (3 PRs iOS):
- #238091: Markdown inline-code UIFontMetrics computed eagerly on plain prose
- #238086: SeqGap recovery fires duplicate composer capability loads
- #238083: First active scene repeats offline removal check

**Architecture** (2 PRs):
- #237799: Remove Code Mode network provenance tracking (unused after external-content wrapper refactor)
- #236720: Stop treating turn differently after web page read (taint system removal)

### Patterns đang emerge:
1. **Prototype pollution fixes**: 7 PRs fixing bare object lookups (#238101 runtime labels, #238071 channel reset, #238045 cron history, #238020 model catalog)
2. **Context-aware Doctor repair**: 4 PRs making `openclaw doctor --fix` hints preserve profile/container (#237281, #237276, #237274, #237270)
3. **iOS memory/perf pass**: 4 PRs targeting subscription leaks + eager computation

## 🔥 Điểm nổi bật cộng đồng

**Top issues by engagement**:
- #155411 (10 comments): Discord runtime inspection takes 10s+ on Windows - stale but sticky
- #217270 (5 comments): iOS New Chat defaults to agent outside user role - UX friction on multi-agent setups
- #237242 (3 comments): Session update within 100ms coalescing window drops settled turn

**User pain points**:
- iOS agent switcher hidden in sidebar when New Chat selects wrong default
- Android app lacks Save/Share for assistant-sent media (#226661)
- CLI suggests bare `openclaw doctor --fix` ignoring active profile context

## 🐛 Ổn định & Bugs

### Critical fixes landed:
- #235725: Age pruning removes active cron sessions with stale `updatedAt`
- #236777: Claude CLI replies disappear from history after Gateway restart
- #232841: `openclaw status` keeps showing "(exceed budget)" after memory recovery
- #237948 referenced: iOS re-checking stuck messages on every new send

### Active investigations:
- #236586: `web_search` auto-fallback skips providers with unmaterialized SecretRef
- #237922: Automation stops when creating chat is archived (needs `outliveConversation` opt-in)
- #238049: Android renders `--` as single dash, breaking command copy accuracy

### Test/CI improvements:
- #238111: Packaged provider test fails with Bun runner
- #238104: Control UI CSS exceeds 358,819B budget by 49B
- #238053: Chat retry UI test flakes on slow CI

## 💡 Yêu cầu tính năng

### In-flight:
- #237922: `outliveConversation` flag for automations (survive chat archive)
- #186066: Share durable project knowledge between two authorized agents
- #226661: Android Save/Share actions for assistant media
- #238064: Per-request Fast mode for model-only inference

### Design discussion needed:
- #219430: Control UI handshake flashes Gateway credentials form on retry
- #236012: "Show all" roster missing unread dot for agent main session

## 👥 Phản hồi người dùng

### Positive signals:
- Extended-stable (v2026.11.36) shows commitment to LTS users
- Rollback safety improvements well-received

### Friction areas:
- Android typography issues affecting command accuracy (#238049 hyphen ligatures)
- iOS Side chat keeps full gateway event stream alive even when closed (#238068)
- Doctor repair hints lose context across profiles (#237270 series)

### Integration pain:
- WhatsApp Web messages show on wrong side in Shared Owner chat (#236665)
- Telegram automation disabled after first run when posting to @channel (#231238)

## 🗺️ Backlog & Roadmap

### Technical debt focus visible:
1. **Prototype pollution sweep**: 7+ PRs adding `Object.hasOwn()` checks
2. **iOS performance audit**: Eager computation + subscription leak cleanup
3. **Security hardening**: Login shell disclosure (#238105), sandbox separation (#215616)

### Merge risks flagged:
- 🚨 automation (2 PRs)
- 🚨 compatibility (15 PRs)
- 🚨 security-boundary (5 PRs)
- 🚨 session-state (8 PRs)

### Platform maturity markers:
- Multiple `maturity:stable` labels on bugs (code paths in production long enough to surface edge cases)
- Extended-stable track formalized
- Size/proof/rating labels show process maturity

### Next likely focuses:
- Finish prototype pollution fixes (batch merge likely)
- iOS performance PR series (#238091, #238086, #238083)
- Security PRs awaiting maintainer review (#236586, #237922, #238105)

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot ngày 2027-01-01

## 1. Tóm tắt hôm nay

7 PR merged, tập trung vào UX đa nền tảng và bug fix bảo mật. Team ship Windows native controls, iOS grain texture, SimpleX channel support. Fix critical: cron job từ subagent treo silent, tool restrictions leak qua subagent, tool search bỏ sót từ khóa CJK.

## 2. Releases

Không có release mới.

## 3. Tiến độ dự án

### Merged hôm nay (7 PR):

**Multi-platform UX:**
- #7774: Windows caption buttons (min/max/close) integrate vào toolbar, support 15 ngôn ngữ
- #7777: Tray menu follow WebUI language, bao gồm RTL cho Hebrew
- #7778: Silent upgrade Windows launcher safe thay thế (retry 5s nếu lock)
- #7750: iPad sidebar rộng 360pt, topic titles đủ chỗ
- #7751: iOS Paper/Sunset theme add film grain giống WebUI

**Bug fix quan trọng:**
- #7772: Cron từ subagent reject sớm thay vì fail silent (fixes #7769)
- #7775: ExecTool skip Windows path matching trên POSIX (fixes #7767, `date +%H:%M` blocked nhầm)
- #7766: Tool search tách CJK bigrams, "天气预报" giờ match "查询指定城市的天气预报" (fixes #7763)

### Open PR đáng chú ý (10 PR):

**Feature lớn:**
- #7779: SimpleX channel support (closes #240, yêu cầu từ 2026-02)
- #7748: iOS SwiftUI client, connect gateway qua WebSocket/REST
- #7785: WebUI catalog hiển thị Project/Shared skills từ `.agents/skills`
- #5453: SenseNova (商汤) provider, conflict cần resolve

**Security/bug fixes priority p1:**
- #6112: Tool restrictions leak qua subagent (priority p1)
- #6497: Inline command fail crash shared loop, isolate ra (priority p1)

**Bug fixes priority p2:**
- #7776: Chat Completions adapter bỏ `name` field trong tool messages (fixes #7771, 400 từ strict gateway)
- #7781: Idle compaction retry backoff (5→10→20→40 min) thay vì spam mỗi phút (fixes #7621)
- #7780: Fork session preserve policy (disabled_tools, persist, log_content) (fixes #7773)

## 4. Điểm nổi bật cộng đồng

**Top interaction issues:**
- #240 (3👍): SimpleX Chat integration yêu cầu từ 2026-02, giờ có PR #7779
- #7787: CLI cron job result drop silent ("Unknown channel: cli"), fresh bug report
- #7786: Resume truncated replies in-turn trên local servers, cite paper arXiv 2612.47611

**Pain points người dùng:**
- Cron từ subagent fail silent (2 issues: #7769, #7670)
- Tool search miss CJK keywords (fixed)
- ExecTool block command vô tội trên Linux (fixed)
- Idle compaction spam log mỗi phút khi model down (fixed)

## 5. Ổn định & Bugs

**Critical fixes merged:**
- Subagent cron không bao giờ chạy được → reject lúc tạo
- ExecTool false positive block POSIX commands
- Tool restrictions leak qua subagent (PR open, p1)
- Inline command crash shared loop (PR open, p1)

**Bugs mới phát hiện:**
- #7787: CLI channel cron result bị drop
- #7782: ExecTool deny/allow patterns uppercase không match (cmd lowercase trước regex)
- #7670: Cancel goal bị retry in-flight reactivate

**Stale issues:**
- #240 (stale tag): giờ có PR
- #4307: Post-turn consolidation xóa assistant message → user follow-up mất reference

## 6. Yêu cầu tính năng

**Shipping:**
- SimpleX channel (#7779)
- iOS native client (#7748)
- Project/Shared skills trong catalog (#7785)

**Proposed:**
- #7786: Resume truncated replies in-turn (paper-backed, performance improvement)
- #7719: Guided Cloudflare Tunnel setup cho WebUI
- #7765: Optional WebUI build target cho Android WebView cũ
- #7784: Vertical alignment cho chat wallpaper (Android portrait crop issue)
- #7783: Contribution offer - Linux desktop client từ community

## 7. Phản hồi người dùng

**UX improvements appreciated:**
- Windows native controls, language support tốt
- iOS grain texture consistency với WebUI
- Tool search fix CJK sẽ giúp Trung/Nhật users nhiều

**Frustrations:**
- Silent failures (cron, CLI channel) → trust issue, đã fix
- False positive security blocks → đã fix
- Tool restrictions không enforce đủ → đang fix

## 8. Backlog & Roadmap

**Priority p1 (security/stability):**
- Tool restrictions qua subagent (#6112)
- Inline command isolation (#6497)

**Priority p2 queue:**
- 9 open PR/issues với p2 tag
- SenseNova provider có conflict cần resolve
- Multiple bug fixes staged

**Roadmap signals:**
- Multi-platform push: Windows polished, iOS client shipping, Android WebView support coming
- Security hardening: tool restrictions, exec guards
- CJK support improvements
- Silent failure elimination campaign

Team velocity cao, 7 merges trong ngày. Focus split 50/50 UX polish và security/stability. iOS client major milestone. Community contributions được welcome (#7783).

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo Zeroclaw 2027-01-01

## 🎯 Tóm tắt hôm nay

Zeroclaw xử lý technical debt và chuẩn bị release 0.9.2. Tập trung fix bugs (socket ownership, typing indicators), security hardening (approval validation, shell arguments), và platform stability (Windows tests). Nhiều PR merge vào Goal Mode V1 stack dài hạn.

---

## 📦 Releases

**Không có release.** Chuẩn bị 0.9.2:
- #13917 bump version artifacts, update release notes
- Chưa publish

---

## 🔄 Tiến độ dự án

### Roadmap chính (#12712)
- Tracker lập kế hoạch v1.0.0, thay thế version plan trong FND-001
- Cập nhật 2027-01-01, 9 comments

### Goal Mode V1 (batch PRs #11883–#11889)
Stack lớn, 11 PR dependencies. Commits mới hôm nay:
- #11883: Goal controls tại turn boundaries trong Matrix
- #11884: Expose session Goal commands cho ZeroCode RPC
- #11885: Fence policy changes qua reloads
- #11886: Tool result pairing, foreground child fencing
- #11887: Localize status, task usage totals
- #11888: Cross-surface Goal conformance tests
- #11889: Document lifecycle, component ownership

→ Tính năng lớn, nhiều crates. Chưa merge.

### Session storage redesign (#12926, #12934)
- #12926: Event sourcing, append-only events, projections
- #12934: SQLite + JSONL backends, session indexes, cost records
- Cả hai staging cho #13084 final cutover

### Approval stack (#13861)
- Integrate Matrix approval adapter
- Persist typed/reaction approvals trước delivery
- XL size, touches 22 crates

### Native-language aliases (#13052)
- Cho phép alias như `审核助手`, giữ spelling gốc
- Reject portable name collision

---

## 🌟 Điểm nổi bật cộng đồng

### Issues nhiều comments
- **#12712** (Roadmap v1.0.0): 9 comments, mới cập nhật hôm nay
- **#11908** (System prompt size budget): 4 comments, `max_system_prompt_chars = 0` = unlimited, không enforce limit
- **#12396** (Dead config knobs): 2 comments, `keep_recent` và `collapse_tool_results` không còn đọc

### PRs được push hôm nay
- 30 PRs có activity
- Nhiều nhất: fixes (channels, config, tests), features (web, storage, Goal)

---

## 🐛 Ổn định & Bugs

### Security fixes
- **#13911** (HIGH): Shell approval leak — approval được đọc từ tool arguments, attacker supply JSON field. Fix: check call ID + command riêng
- **#13910** (HIGH): ACP terminal events lẫn model output — distinguish để tránh restore sai turns
- **#13921** (HIGH): Config folder tạo 0775 với umask 0002 → watcher refuse. Fix: create owner-only

### Platform bugs
- **#13918**: Windows Qdrant socket failures (`WSAEWOULDBLOCK`), stack overflow. Fix: `set_nonblocking(false)`, increase stack size
- **#13922**: Telegram typing indicator race — channel-wide task stop khác chat. Fix: per-turn controller
- **#13923**: Centralize typing refresh ownership (Telegram, Discord, Mattermost, WeChat)

### Config & Runtime
- **#13906**: Warn về ignored `history_pruning` settings (`keep_recent`, `collapse_tool_results`)
- **#11908**: System prompt size budget không enforce, 3 lỗi compound
- **#12396**: Dead config keys từ #8196 (history pruner/compressor removed)

### Tools
- **#13902**: MCP OAuth test opens browser. Fix: pass nonexistent executable
- **#13914**: Docker smoke test wait on exited provider. Fix: check exit status

---

## ✨ Yêu cầu tính năng

### Merged/In progress
- **#13903**: Keenable search objective setting — opt-in vì carry user names/context
- **#13912**: Separate chat model picker từ agent defaults (dashboard)
- **#13920**: WhatsApp Web quote inbound messages (`in_reply_to`)
- **#13905**: Manifest provider default → `localhost:2099` (Cloud closed)
- **#13577**: Pre-turn decision model layer cho routing (opt-in config)
- **#11956**: Microsoft MXC sandbox backend (Windows native)

### Documentation
- **#12078**: Translate leftover English text (fr 45, es 63, ja 42, zh-CN 27 entries)
- **#13915**: Generate stability tables + release review reports từ Cargo/TOML

---

## 💬 Phản hồi người dùng

### Gemini provider modernization (#12669)
- Google retire Gemini CLI + Code Assist OAuth
- Zeroclaw move sang Gemini API keys, Vertex, Enterprise
- 1 comment, HIGH risk

### Cost overrides (#11589)
- `cost.allow_override` documented nhưng không đọc → turn fail khi exceed limit
- Fix: pause trước provider request, await manual override

---

## 📋 Backlog & Roadmap

### v1.0.0 (#12712)
- Order releases, target dates
- Thay thế FND-001 §6

### Follow-ups (#13924)
- macOS child exits
- CLI datasheet history  
- Windows tests

### Trackers
- **#12669**: Gemini modernization
- **#13924**: Windows/macOS fixes
- **#11889–#11883**: Goal Mode V1 (7 PRs stacked)

### Chưa address
- **#11908**: System prompt budget enforcement
- **#12396**: Remove dead history config keys
- **#13577**: Pre-turn decision layer (architecture change)

---

**Tóm lại:** Ngày maintenance. Security tốt (3 HIGH fixes), Windows stability tiến bộ, Goal Mode V1 đẩy commits. Release 0.9.2 sắp publish. Roadmap v1.0.0 đang được thảo luận.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo Phân tích PicoClaw - 2026-12-31

## 📊 Tóm tắt hôm nay

Ngày đóng cửa cũ: 2 issues bảo mật đã cũ (#3480, #3479) về lỗ hổng workspace isolation bị đóng do stale. 1 bug Feishu mới (#3512) về file attachment - đã có fix (#3513). 2 PR maintenance bị đóng stale, 1 PR dependency update mở.

## 🚀 Releases

Không có.

## 📈 Tiến độ dự án

**PRs đóng:**
- #3502: Race condition fix cho channel worker queue - đóng stale, không merge
- #1555: Consolidate old fixes từ 2026-03 - đóng stale sau 9 tháng mở

**PRs mở:**
- #3514: Bump golangci-lint-action 9→10 (dependabot)
- #3513: Fix Feishu rich-text file download - author đồng thời report bug và PR fix

**Xu hướng**: Cleanup stale items. Maintainer không active merge các fix - nhiều PR/issue bị bỏ rơi.

## 🔥 Điểm nổi bật cộng đồng

Issue #3512 + PR #3513: User @MinheZ report bug và tự code fix trong cùng ngày. Feishu channel skip files trong rich-text post - nhận filename nhưng không download content.

Không tương tác khác. Community tự giải quyết vấn đề của mình.

## 🐛 Ổn định & Bugs

**Đóng (stale, chưa fix):**
- #3480: Guards không cover đủ - MCP tools bypass workspace restriction, `edit_file`/`append_file` bypass isolation, quoted exec bypass deny patterns
- #3479: Workspace escape qua symlinks, `.git` pointer, sibling paths

**Mới:**
- #3512: Feishu file attachment trong rich-text bị skip

**Đánh giá**: 2 security issues lớn về sandbox escape bị đóng mà không fix. PR #3502 về race condition cũng bị bỏ. Chỉ có bug thường (Feishu) được quan tâm.

## ✨ Yêu cầu tính năng

Không có.

## 💬 Phản hồi người dùng

@MinheZ report file handling bug - đủ detail (version, platform, repro steps). Self-service: tự fix luôn.

@Android-Login-Analysis report 2 security issues detail, có PoC - nhưng bị ignore (stale bot đóng).

## 🗓️ Backlog & Roadmap

Không rõ. Maintainer không tương tác. Stale bot đóng issues sau 30 ngày. Nhiều contribution bị bỏ rơi.

---

**Tín hiệu đáng lo**: Security issues bị stale-close. Race condition fix không merge. Dự án thiếu active maintenance dù vẫn có user report bug.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw ngày 2027-01-01

## 1. Tóm tắt hôm nay

40 PR hoạt động, tập trung vào hardening, bug fixes trong channels (WhatsApp, Signal, Proton Mail). 5 issue đóng liên quan security và infrastructure. Không có release mới.

## 2. Releases

Không có release trong 24h qua. 3 PR (#4816, #4813, #4810) cập nhật agent image từ bot tự động, đánh version `v2026.11.0-20261231Txxxx` - các bản hardened build.

## 3. Tiến độ dự án

**Channels - ưu tiên số 1:**
- **WhatsApp**: 3 fix quan trọng merged/đang review
  - #4812: approval card từ queue giờ trả lời được
  - #4811: text không queue khi connection chết
  - #4815: ảnh HD về 1 message thay vì 2
- **Signal**: 2 fix merged (#2695, #2694) - ảnh đọc được, DM không bị drop
- **iMessage**: #4648 chuyển sang native backend `@spectrum-ts/imessage-local` - fix tin nhắn không gửi được

**Core infrastructure hardening:**
- #4749, #4748, #4747: 3 hardening PR đã đóng - anchor state volumes, compose docs ra khỏi RW mount, prevent approval ID collision
- #4264: fix stranded `outbound.db-journal` khiến session không wake được
- #4699: wake không để container chạy cho closed session nữa

**Container/runtime:**
- #2230 merged: rootless podman giờ map host user đúng qua `--userns=keep-id`
- #2208 merged: MCP support HTTP và SSE transport

**Skills ecosystem:**
- #2530: CalDAV tool (Nextcloud, Fastmail, iCloud)
- #2693: Google Contacts tool
- #3726 + #4218: Proton Mail qua Bridge (skill + adapter tách riêng)
- #1362: `/add-quad-inbox` - async container→host task handoff

## 4. Điểm nổi bật cộng đồng

**Issue #4809** (mới nhất, 31/12): yêu cầu hook cho skills xử lý attachment thành text (voice message case). Chưa có comment nhưng đây là gap rõ ràng - hiện phải edit core để thêm text vào attachment.

**Issue #4552**: channels `package.json` drift khỏi skill pins, không có check. PR #4559 đã add CI check, merged 31/12.

Channels là focus chính: 8/30 PR top đều liên quan messaging adapters.

## 5. Ổn định & Bugs

**Critical fixes merged/đang review:**
- **Boot hang**: #4814 - adapter setup giờ có timeout (`NANOCLAW_CHANNEL_SETUP_TIMEOUT_MS`)
- **Message delivery**: WhatsApp queue logic (#4811, #4812), Signal DM routing (#2694)
- **Session lifecycle**: #4699 (wake không spawn zombie container), #4264 (hot journal block)
- **A2A relay**: #4392 - reply về đúng session đã hỏi, không phải session mới nhất
- **Cross-session echo**: #4395 - `ncl sessions history` mark copied messages

**Security fixes merged:**
- Mount allowlist tolerate missing path (#2349)
- Compose docs ra ngoài RW mount (#4748)
- Approval ID namespace isolation (#4747)

## 6. Yêu cầu tính năng

**#4809**: Hook để skills biến attachment thành text. Đề cập 3 proposal khác nhau, chưa consensus.

**Skills đang dev:**
- Proton Mail native adapter (stack 3 PR: #3726, #4218, #4257)
- CalDAV/Google Contacts tools
- Quad inbox integration (#1362)

## 7. Phản hồi người dùng

Không có discussion/comment nhiều trong dataset. Activity tập trung vào PR reviews từ maintainers (@jorgenclaw, @cfis, @drsmk238, etc).

Pattern: nhóm nhỏ maintainers push nhiều PR incremental fixes. Ít external contributor PR.

## 8. Backlog & Roadmap

**Từ PR labels:**
- `triage/unresolved` còn 2 issue (#4552 đã fix, #4809 đang open)
- `kind/hardening`: đợt hardening vừa xong (3 PR về mount/approval security)
- `delivery/skill`: skills pipeline rõ ràng - CalDAV, Google Contacts, Proton Mail đang chờ merge

**Xu hướng:**
- Channels stability là P0: WhatsApp, Signal, iMessage đều có fix trong tuần
- Container security tăng cường: hardening round vừa xong
- Skills ecosystem mở rộng: email, calendar, contacts
- MCP transport expansion (HTTP/SSE) mở đường cho nhiều integrations

**Gap lớn**: attachment→text pipeline (#4809) cần architecture decision trước khi nhiều skills build workarounds riêng.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# Báo cáo Phân Tích IronClaw - 2027-01-01

## 1. Tóm tắt hôm nay

Hoạt động yên ắng. Issue #6160 về build đa kiến trúc CPU đã đóng sau 5+ tháng mở. Không có PR mới, không có release.

## 2. Releases

Không có release trong 24h qua.

## 3. Tiến độ dự án

**Issue đóng:**
- **#6160** - Build IronClaw Reborn cho nhiều kiến trúc CPU
  - Mở từ 2026-07-16, đóng 2026-12-31
  - Xác minh pipeline release build được cho nhiều kiến trúc CPU và OS targets
  - Audit run: https://github.com/nearai/ironclaw/actions/runs/26905490192
  - Chỉ 2 comment, không có upvote → ưu tiên thấp hoặc nội bộ

**Xu hướng:** Dự án đang ở giai đoạn ổn định, tập trung hoàn thiện infrastructure (multi-arch builds) thay vì tính năng mới.

## 4. Điểm nổi bật cộng đồng

Không có. Issue #6160 không thu hút tương tác (0 👍, 2 comment). Cộng đồng không active trong ngày này.

## 5. Ổn định & Bugs

Không phát hiện bug mới hoặc vấn đề kỹ thuật được báo cáo trong 24h qua.

## 6. Yêu cầu tính năng

Không có feature request mới.

## 7. Phản hồi người dùng

Không có feedback từ user trong thời gian này.

## 8. Backlog & Roadmap

Không có thông tin về roadmap từ dữ liệu hiện tại. Issue đóng gần đây liên quan infrastructure → dự án có thể chuẩn bị cho release lớn hoặc đã vào maintenance mode.

---

**Kết luận:** Ngày 2027-01-01 là ngày nghỉ phát triển. Chỉ có cleanup issue cũ. Cần theo dõi thêm vài ngày để đánh giá xu hướng dài hạn.

</details>

<details>
<summary><strong>Qwen-Paw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# Báo cáo QwenPaw – 2027-01-01

## Tóm tắt hôm nay

20 PR, 12 issue mới. Tập trung sửa lỗi Windows (encoding, sandbox ACL), cải thiện hiệu năng (batch fork lookup, tool schema lazy-load), mở rộng nhà cung cấp model (Voight, AI API).

---

## Releases

Không có release.

---

## Tiến độ dự án

### PR quan trọng

**Sửa lỗi & Hiệu năng:**

- **#9594**: Shell output decode lỗi khi trộn UTF-8/CP936 (Windows). Decode từng dòng riêng + strip ANSI escape.
- **#9593**: `run_tool_batch(last_only=True)` giữ text trung gian sau attachment. Fix thu thập text block.
- **#9583**: Session switch chậm 5-13s (NFS workspace). Batch fork capability lookup, giảm N+1 query SQLite.
- **#9591**: Read-only mount (~/*\*) trên Windows làm hỏng Chromium/Electron app không liên quan. Validate target, dùng non-inheritable ACE, cleanup orphan SID.

**Tính năng mới:**

- **#9595**: Anthropic client đóng sớm khi nhiều request cùng lúc. Giữ client mở đến khi request drain xong.
- **#9588**: Thêm AI API (aiapi.network) làm provider built-in.
- **#9589**: Thêm Voight (OpenAI-compatible gateway) làm provider.
- **#9585**: Session messaging cho subscription & delegated work (WIP, XXL).
- **#9417**: Voice chat full-duplex + agent handoff (XXL).

**Cấu trúc & Config:**

- **#9581**: Persist loop mode selection per session.
- **#8626**: Cron job override `thinking_level` (tiết kiệm token cho pipeline job).
- **#9529**: Surface stale session model error + recovery guide.
- **#8020**: Fallback model cooldown (exponential backoff khi model fail).

**UI & Plugin:**

- **#9474**: Theme token cho shape, depth, focus (XXL, follow #8787).
- **#9436**: Sort skill pool by name/last updated (closed).

**Channel & Runtime:**

- **#8480**: Control command (`/stop`) trong quoted reply không route đúng (Feishu, QQ, WeChat…).
- **#9558**: Channel worker startup decouple khỏi platform connectivity (XXL).
- **#9011**: Android keyboard Enter vào chat draft thay vì gửi.

**Bug khác:**

- **#9566**: `PawApp.route` dependency injection inspect sai signature (FastAPI theo `__wrapped__`).
- **#9577**: Workflow fork scope không isolated theo parent session.

### Issue nổi bật

**Bug nghiêm trọng:**

- **#9596**: QwenPaw Console không start (ChunkLoadError, 404). Instance `Running` nhưng console fail.
- **#9579**: Read-only mount ACE trên Windows home directory phá app Chromium khác (orphan AppContainer SID).
- **#9586**: Shell command decode lỗi UTF-8/CP936 + giữ ANSI escape (Windows).

**Hiệu năng:**

- **#9582**: Session switch 5-13s (network workspace). TranscriptCatalog reopen store mỗi op, `/messages` N+1 fork capability.
- **#9580**: Plan mode + subagent chạy chậm (122 min cho task tổng hợp, 30 worker).

**Feature request:**

- **#9587**: Đổi screenshot PNG → WebP 85% (tiết kiệm 67%, 3× nhỏ hơn).
- **#9590**: Giữ `.deleting-*` file 15 ngày thay vì xóa ngay (khôi phục ngữ nghĩa v2.3 trước).
- **#9584**: Lazy-load tool schema, minimal context cho delegated task (giảm prompt token).
- **#9578**: `run_tool_batch` prompt overhead lớn. Load extended example on demand.

**Đề xuất kiến trúc (enterprise/platform):**

- **#9143**: Remote tool execution cho Runtime (tách tool env khỏi agent runtime).
- **#9130**: Team runtime thay shared space (member dùng account riêng, access team runtime qua authz).

---

## Điểm nổi bật cộng đồng

- **#9596** (console fail): 2 comment, user báo production issue.
- **#9587** (WebP screenshot): Đề xuất tiết kiệm bandwidth, có số liệu benchmark thực tế.
- **#9579** (Windows ACL bug): Bug ảnh hưởng app không liên quan, có root-cause analysis chi tiết.
- **#9580** (plan mode chậm): User phản ánh 122 min cho 30 worker, muốn cải thiện hiệu năng.
- **#9143, #9130**: Enterprise user đề xuất team runtime & remote tool execution (đã implement nội bộ, muốn contribute upstream).

---

## Ổn định & Bugs

**Critical:**

- Console fail start (#9596): ChunkLoadError, 404 assets.
- Windows sandbox ACL leak (#9579): Hỏng app không liên quan.

**High:**

- Session switch chậm 5-13s (#9582): N+1 query, TranscriptCatalog reopen.
- Anthropic client race condition (#9595): Đóng sớm khi concurrent request.
- Shell encoding (#9586, #9594): Decode lỗi UTF-8/CP936.

**Medium:**

- `run_tool_batch` text placement (#9592, #9593).
- Control command trong quoted reply (#8480).
- Workflow fork scope leak (#9577).
- PawApp route dependency injection (#9566).
- Plan mode chậm (#9580).

---

## Yêu cầu tính năng

**Hiệu năng & Resource:**

- WebP screenshot thay PNG (#9587): Tiết kiệm 67% size.
- Lazy-load tool schema (#9584, #9578): Giảm prompt overhead.
- Batch fork lookup (#9583): Giảm N+1 query.

**UX:**

- Persist loop mode per session (#9581).
- Sort skill pool (#9436, closed).
- Android keyboard Enter (#9011).
- Giữ deleted chat 15 ngày (#9590).

**Enterprise/Platform:**

- Remote tool execution (#9143).
- Team runtime (#9130).
- Session messaging cho subscription (#9585).

**Model & Provider:**

- Cron job `thinking_level` override (#8626).
- Fallback model cooldown (#8020).
- Stale model error + recovery (#9529).
- Thêm Voight, AI API provider (#9588, #9589).

**Voice & Realtime:**

- Full-duplex voice chat (#9417).

---

## Phản hồi người dùng

**Tích cực:**

- Enterprise user share implementation (team runtime, remote tool) → muốn contribute.
- First-time contributor PR nhiều (5/20 PR có label `first-time-contributor`).

**Tiêu cực:**

- Windows bug ảnh hưởng UX: encoding mojibake, sandbox ACL leak, console fail.
- Hiệu năng chậm: session switch 5-13s, plan mode 122 min.
- Prompt overhead lớn: tool schema, batch example.

**Đề xuất:**

- Screenshot dùng WebP (có benchmark).
- Lazy-load context (giảm token).
- Persist config (loop mode, deleted chat).

---

## Backlog & Roadmap

**Ưu tiên cao (từ PR/issue):**

1. Fix console fail start (#9596).
2. Fix Windows sandbox ACL (#9591).
3. Batch fork lookup (#9583).
4. Session messaging (#9585, WIP).
5. Voice chat (#9417, WIP).

**Feature pipeline:**

- Theme token shape/depth/focus (#9474, under review).
- Channel startup decouple (#9558).
- Model fallback cooldown (#8020).
- Cron thinking_level override (#8626).

**Long-term (enterprise feedback):**

- Remote tool execution (#9143).
- Team runtime (#9130).

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*