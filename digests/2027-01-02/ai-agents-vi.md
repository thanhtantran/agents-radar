# Bản tin Hệ sinh thái Hermes Agent 2027-01-02

> Issues: 127 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2027-01-02 02:00 UTC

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

# Báo cáo Hermes Agent - 2027-01-02

## Tóm tắt hôm nay

Release v1.1.3 vừa ra mắt với 1,691 PRs merged. Team tập trung vào bug fixes lớn: desktop SSH leak, context compaction, và backup overwrite. Community quan tâm session visibility (#50718) và approval UX (#82952).

## Releases 📦

### v1.1.3 (2027-01-01)
- **Scope**: 1,691 PRs merged, ổn định desktop + CLI + Docker
- **Phát hành**: Desktop apps (macOS/Windows/Linux), Microsoft Store, Hermes Cloud
- **Note**: Patch release, curated notes sẽ có trong v1.2.0

Canary builds:
- `canary.20270101T192859Z-v1.1.3`
- `canary.20270101T064715Z-v1.1.2`

## Tiến độ dự án 🚀

### PRs quan trọng merged/open:

**Compaction & Performance** (#181798, #181367)
- Context compaction không còn pay double prompt khi prune không free đủ room
- Bound model input giữ user anchor khi tail không có user row

**Desktop Reliability** (#181818, #181796, #181265)
- SSH leak fixed: desktop cleanup orphan SSH processes
- SSH không còn reconnect loop vô nghĩa
- Edit/restore messages trong reply không còn để lại ghost messages

**Backup & Safety** (#181434, #181800)
- Import không còn overwrite active profile thầm lặng
- Python script đề cập "shutdown" trong tên file không còn bị refuse

**Telegram** (#181803, #180990)
- Reply Telegram album nhận full album, không chỉ 1 ảnh
- Slash command split messages batch đúng

**Agent Core** (#181393, #181378)
- Local backup takes over khi own server down (trong 6h không báo)
- Null tool result content normalize thành empty string

### Trends:
- **Gateway stability**: Session state, compression, messaging đang được polish
- **Desktop UX**: SSH, approval, edit/restore flow
- **Provider compat**: Ollama, OpenAI, DeepSeek edge cases

## Điểm nổi bật cộng đồng 💬

**#50718** (15 comments, P3) - Session visibility
- Unread markers, needs-input cues, OS badges
- Desktop không rõ session nào done/working/needs input
- PR #50735 đang implement dot ladder + unread system

**#82952** (2 comments, P3) - Approval UX
- Long commands truncated trong approval dialog
- User muốn pretty-printed command + unified diff trước khi approve
- Ảnh hưởng: file edits, dangerous bash commands

**#50697** (2 comments, P3) - File path hyperlinks
- Desktop output paths là plain text, không click được
- Request: right-click copy/reveal/open/open-with

**#181529** (3 comments, P3) - Generative UI
- User muốn rich answer cards như ChatGPT (weather, comparisons)
- Hiện tại: wall of text

## Ổn định & Bugs 🐛

### Critical bugs fixed:

**#181264** - Ghost messages sau edit/restore  
→ Fixed #181796

**#181393** - Local backup không take over khi server down  
→ Fixed #181793, #181394

**#181283** - Ollama rejects null tool content  
→ Fixed #181378

**#176746** (7 comments, P2) - hermes update deadlock trong live chat
- Update spawned processes bị kill khi turn closes
- Telegram group chat gateway bị stuck

**#175511** (6 comments, P2) - Compaction summary bug
- Tool result quotes user request, compaction nhầm thành summary
- Summary replaces user message, tool result dropped

**#148682** (5 comments, P2) - Desktop drops image attachments
- `image.attach_bytes` staging branch discards `mime`
- Submit filter removes image

### Platform-specific:

**Windows** (#171448, 5 comments)
- Norton quarantines signed Hermes executable (IDP.Generic)
- Không launch desktop/CLI sau update v1.0.6

**SSH** (#147611, 2 comments)
- Shared HERMES_HOME across 2 OS, update swaps symlinked state.db
- Profile-authority crash loops gateway

## Yêu cầu tính năng 🎯

### High-value requests:

**#50240** (4 comments, P3) - Self-escalation mechanism
- Dynamic thinking ON/OFF per turn
- Expensive thinking (2000-3000 tokens) luôn ON hoặc luôn OFF
- Request: model tự bật reasoning khi cần

**#50195** (3 comments, P3) - Switch working directory
- Không thể đổi cwd sau khi session start (CLI & Desktop)
- Workflow: exit → cd → start lại

**#106524** (4 comments, P3) - Collapse execution trajectory
- Long tool traces làm chat UI verbose
- Request: collapse "Completed N steps in Xm Ys" node

**#50091** (2 comments, P3) - Skill Precipitator
- Auto-discover reusable workflows từ session history
- Hiện tại: manual skill creation

### Provider/Integration:

**#50715** (1 comment, P3) - Custom model list cho /model picker  
Picker chỉ show curated manifest, không show OpenRouter models mới

**#123221** (open, P3) - MCP server instructions  
Server instructions bị drop, agent không thấy

## Phản hồi người dùng 📢

**Positive:**
- v1.1.3 ổn định desktop, fix SSH leak critical
- Context compaction cải thiện billing

**Pain points:**
- **Session visibility** (#50718): không biết session nào cần attention
- **Approval UX** (#82952): không thấy full command trước approve, nguy hiểm
- **Windows antivirus** (#171448): Norton false positive blocking Hermes

**Confusion:**
- **Config validation** (#50105): hermes config set không validate enum → silent fallback, unexpected billing
- **Git safety** (#50766): typing indicator persist sau /new

## Backlog & Roadmap 🗺️

### Sweeper labels analysis:

**Priority 1** (quick wins):
- `sweeper:priority-1`: 9 issues
- Mostly gateway fixes, messaging, provider compat

**Effort distribution:**
- `sweeper:effort-small`: 20 issues (quick wins)
- `sweeper:effort-medium`: 36 issues
- `sweeper:effort-large`: 1 issue (#82952 approval UX)

**Areas needing attention:**
- `sweeper:area-sessions`: 14 issues (compression, state)
- `sweeper:area-desktop`: 12 issues (UX, settings)
- `sweeper:area-providers`: 8 issues (compat)

**Destination:**
- `sweeper:destination-core`: 17 features for main product
- `sweeper:destination-plugin-catalog`: 1 feature
- `sweeper:destination-optional-skill`: 1 feature

### Open high-priority PRs:

**#123221** - MCP server instructions (P3, ci-reviewed)  
Đang polish, server text length-capped

**#93391** - pre_compression hook (P3)  
Plugin hook để journal transcript trước khi compress

**#50735** - Session visibility (P3)  
Unread markers + dot ladder implementation

---

## So sánh hệ sinh thái chéo

# Báo cáo So sánh Hệ sinh thái AI Agent - 2027-01-02

## 1. 🌍 Tổng quan hệ sinh thái

Hệ sinh thái AI agent đang ở giai đoạn **consolidation** - các dự án lớn focus polish thay vì ship features mới. Pattern chung: release tempo giảm, bug fix tăng, UX refinement.

**Hermes Agent** và **OpenClaw** dẫn đầu về quy mô (500 PRs, 127-169 issues), còn lại là smaller players (NanoBot, QwenPaw: ~50 PRs, <10 issues). PicoClaw, NullClaw, IronClaw gần như dormant (0-3 PRs).

Xu hướng kỹ thuật: context compaction, session state stability, PostgreSQL performance, desktop UX. Security tăng focus (CVEs, input validation, outbound credential scoping).

## 2. 📊 Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Activity Level | Community Engagement |
|-------|--------|-----|----------|----------------|---------------------|
| **Hermes Agent** | 127 | 500 | 3 (beta, 2 ngày) | 🔥 Very High | High (15 comments/issue top) |
| **OpenClaw** | 169 | 500 | 3 (beta, 48h) | 🔥 Very High | High (13 comments/issue top) |
| **NanoBot** | 7 | 50 | 0 | 🟢 Moderate | Low (internal team) |
| **Zeroclaw** | 5 | 50 | 0 | 🟢 Moderate | Medium (33 comments top) |
| **QwenPaw** | 6 | 12 | 0 | 🟡 Low | Very Low (0-3 comments) |
| **NanoClaw** | 1 | 6 | 0 | 🟡 Low | Very Low (1 👍) |
| **PicoClaw** | 0 | 3 | 0 | ⚪ Minimal | None |
| **NullClaw** | 0 | 0 | 0 | 💀 Dead | None |
| **IronClaw** | 0 | 0 | 0 | 💀 Dead | None |

## 3. 🏆 Vị thế Hermes Agent

**Top tier** trong hệ sinh thái. Lead về:

- **Release cadence**: 3 beta releases liên tiếp (1.1.3, canary builds), merge 1,691 PRs
- **Platform coverage**: Desktop (macOS/Windows/Linux), CLI, Docker, Microsoft Store, Cloud
- **Community**: High engagement (15 comments top issue), clear pain point discussion
- **Maturity**: Stabilization phase với context compaction, SSH leak fixes, backup safety

**Điểm mạnh**:
- Đầy đủ distribution channels (stores, cloud, self-host)
- UX polish (session visibility #50718, approval UX #82952)
- Safety guardrails built-in (git safety, backup protection)

**Điểm yếu**:
- Windows antivirus false positives (#171448 Norton quarantine)
- Session visibility vẫn confusing (needs-input cues, unread markers)
- Compaction billing complexity (#175511 summary bug)

**So với OpenClaw**: Hermes lead về polish và safety, OpenClaw lead về provider compatibility và PostgreSQL scale. Hermes có better desktop UX, OpenClaw có stronger channel integrations (Telegram, Discord).

## 4. 🔧 Hướng kỹ thuật chung

### Context Management
- **Hermes**: Context compaction không còn pay double prompt (#181798)
- **OpenClaw**: PostgreSQL transaction bottlenecks (#211784 cold transcripts 5-130s)
- **NanoBot**: Idle compaction backoff sau failure (5min → 40min)

Pattern: optimize prompt costs, handle large session histories, prevent thrashing.

### Session State Consistency
- **Hermes**: Ghost messages sau edit/restore (#181264 fixed)
- **OpenClaw**: Messages disappear khi interleaved writes/restarts (#231812)
- **QwenPaw**: `recall_history` không cross-session sau split (#9602)

Pattern: eventual consistency bugs, missing transactions, state loss.

### Desktop Experience
- **Hermes**: SSH leak, approval UX, session visibility
- **NanoBot**: Window dragging với dialogs, 50/50 snap, Ctrl+F keyboard shortcuts
- **OpenClaw**: Android feature parity gap (search, save attachments)

Pattern: native OS integration, keyboard shortcuts, window management.

### Safety & Security
- **Hermes**: Git safety (no force push), backup không overwrite active profile
- **Zeroclaw**: CVE-2026-36045 stale (exec guard bypass), SOCKS5 credential decode
- **PicoClaw**: CVE abandoned (shell bypass via `bash -c`)

Pattern: input validation, credential handling, destructive operation gates. Hermes và NanoBot lead, PicoClaw/Zeroclaw lag.

### Provider Compatibility
- **Hermes**: Ollama null tool content (#181283), OpenAI, DeepSeek edge cases
- **OpenClaw**: PostgreSQL performance, Claude CLI timeout (#227249)
- **QwenPaw**: `thinking_level` per job (#8476)

Pattern: provider quirks, streaming stability, model-specific handling.

## 5. 🎯 Điểm khác biệt

### Chiến lược sản phẩm

**Hermes**: All-in-one platform với stores + cloud + self-host. Focus UX polish và onboarding dễ (OpenRouter free setup).

**OpenClaw**: Open core với strong channel integrations. Focus scale (PostgreSQL) và multi-tenant.

**NanoBot**: Internal tooling focus. Heavy WebUI refinement (WCAG, typography, 15 PRs từ 1 contributor). Not public-facing product.

**Zeroclaw/PicoClaw**: Small teams, slower velocity. PicoClaw có CVE risk, Zeroclaw cleanup mode.

### Tính năng đặc biệt

**Hermes**:
- Session visibility system (#50735 WIP dot ladder)
- Self-escalation mechanism (#50240 dynamic thinking ON/OFF)
- Skill Precipitator (#50091 auto-discover reusable workflows)

**OpenClaw**:
- Paired device defaults (Mac/Linux host chats default)
- PostgreSQL performance tuning (#211508 track)
- Telegram album reply (full album, không chỉ 1 ảnh)

**NanoBot**:
- Goal mode với retry/backoff (#7795)
- Video link playback, binary download offers
- Usage dashboard với token history preservation

**QwenPaw**:
- Ephemeral agent teams (#9527 task-driven assembly)
- Shell tool bounded tail (giữ traceback)
- JSON pointer RFC 6901 validation

### Cộng đồng & Governance

**Hermes**: Public community, sweeper labels (priority/effort/area), 17 destination-core features.

**OpenClaw**: Public beta testers, 71-73 contributors active, high PR merge rate (95-98/release).

**NanoBot**: Internal Linear workflow (NAN-XXXX tickets), single contributor dominates (15/20 PRs).

**QwenPaw**: Low engagement (0-3 comments/issue), nhỏ community hoặc inactive.

**PicoClaw/Zeroclaw**: Minimal community, long-lived PRs (months old), stale CVEs.

## 6. 🌱 Mức độ trưởng thành cộng đồng

### Tier 1: Mature (Hermes, OpenClaw)
- Public roadmaps, curated release notes
- Active triage (sweeper labels, priority, effort estimates)
- Contributor diversity (71+ contributors)
- Multi-platform distribution (stores, cloud, packages)

### Tier 2: Growing (NanoBot, Zeroclaw)
- Internal workflows visible (Linear tickets, RFC discussions)
- Smaller contributor base (1-3 dominants)
- Self-hosted focus, no store distribution
- Security awareness (CVE tracking, fixes)

### Tier 3: Early (QwenPaw, NanoClaw)
- Low engagement metrics (0-3 comments)
- Few contributors
- Documentation gaps (broken links, stale workflows)
- Reactive bug fixes > proactive features

### Tier 4: Stagnant/Dead (PicoClaw, NullClaw, IronClaw)
- Abandoned CVEs (PicoClaw #3500 closed unmerged)
- Zero activity (NullClaw, IronClaw)
- No releases, minimal PRs

## 7. 🔮 Tín hiệu xu hướng

### Ngắn hạn (Q1 2027)

**Consolidation continues**: Hermes và OpenClaw sẽ release majors sau beta cycles (v1.2.0, v2027.2.0). Focus: session state stability, desktop UX, provider compat.

**PostgreSQL adoption**: OpenClaw dẫn đầu, nhưng bottlenecks nghiêm trọng (#211784, #238697). Expect: query optimization, connection pooling, sharding proposals.

**Security tightening**: CVE awareness tăng (Zeroclaw RUSTSEC-2026-0752, PicoClaw shell bypass). Laggards sẽ face pressure fix hoặc lose users.

### Trung hạn (H1 2027)

**Mobile parity push**: OpenClaw Android search + attachments (#232747, #226661). Hermes chưa có Android native client, gap sẽ grow nếu không ship.

**Channel integrations mature**: Telegram albums, Discord webhooks, Slack stability. Hermes focus desktop, OpenClaw focus channels - divergence rõ hơn.

**Context window economics**: Compaction optimization, prompt caching, model switching. Hermes lead với bounded model input (#181367), others sẽ follow hoặc bleed costs.

### Dài hạn (H2 2027)

**Agent orchestration**: QwenPaw ephemeral teams (#9527), Hermes Skill Precipitator (#50091). Shift từ single-agent → multi-agent coordination.

**Self-improving systems**: Hermes self-escalation (#50240), dynamic thinking. Models tự điều chỉnh reasoning depth theo task complexity.

**Ecosystem shakeout**: Tier 3-4 projects (PicoClaw, NanoClaw, QwenPaw) sẽ:
- Merge vào larger projects
- Pivot niche use cases
- Hoặc abandoned

Hermes và OpenClaw sẽ grow user bases, attract more contributors, potentially raise funding.

### Rủi ro

**Hermes**: Windows antivirus false positives (#171448) có thể hurt adoption. Session visibility confusion (#50718) nếu không fix sẽ drive users sang OpenClaw.

**OpenClaw**: PostgreSQL performance (#211784) chưa fix → enterprise deployments stalled. Android gaps so với web UI hurt mobile users.

**NanoBot**: Single contributor dependency (15/20 PRs từ @chengyongru). Bus factor = 1.

**QwenPaw**: Low engagement → feature requests stalled (#9527). Community không grow → project chết dần.

---

## Kết luận

Hệ sinh thái có 2 leaders (Hermes, OpenClaw) đang compete trực tiếp, 2 niche players (NanoBot internal tool, Zeroclaw mid-tier), và 4 laggards (QwenPaw, NanoClaw struggling, PicoClaw/NullClaw/IronClaw dying).

Hermes strong về UX và safety, OpenClaw strong về scale và channels. Both ở stabilization phase trước major releases. Xu hướng chung: context optimization, state consistency, desktop polish, security tightening.

Smaller projects không catch up velocity → gap sẽ widen. Expect consolidation trong 6-12 tháng.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw - 02/01/2027

## 📊 Tóm tắt hôm nay

OpenClaw tiếp tục development cycle với 3 beta releases liên tiếp (2027.1.1-beta.1, 2026.12.27, 2026.12.26) trong 48h. Focus chính: UI improvements, PostgreSQL performance, và session state stability. Bug fixes nhiều hơn features mới - dấu hiệu stabilization phase trước major release.

## 🚀 Releases

### v2027.1.1-beta.1 (01/01/2027)
- **Paired device defaults**: Mac/Linux paired devices giờ host chats mặc định → phải tắt manual nếu muốn command-only
- **Free setup**: OpenRouter sign-in không cần card, test được model reply ngay
- Highlight tập trung vào onboarding dễ hơn

### v2026.12.27 & v2026.12.26
- 101-106 commits, ~95-98 PRs merged
- 71-73 contributors active
- Link docs + changelog chi tiết

## 🔧 Tiến độ dự án

### Active PRs quan trọng (50 PRs open)

**PostgreSQL performance track** (#211508):
- #238847: Unblock new chat starts khi chat khác busy
- #238849: Fix sai blame chats không liên quan khi writes chậm  
- #238840: Test tool scores survive upgrades
- **Impact**: Critical cho production PostgreSQL deployments

**Session state stability**:
- #230957 (MERGED): Block streaming timeout → silent truncation fixed
- #238852: Control UI rewind loses message nếu click 2 lần
- #236777: Claude CLI streamed replies mất khi Gateway restart
- #238611: Codex loses texts written giữa tool calls

**UX improvements**:
- #233251: Large Skill Library files load nhanh hơn (decode base64 blocking UI)
- #238129: Failed replies readable khi message tiếp bắt đầu
- #238042: Earlier messages stable khi follow-up đang wait
- #235227: Replies live khi slow connection

**Voice/realtime**:
- #238198: Outbound calls consult requesting chat
- #237965: Gemini Live finish answer trước khi start next

### Issues nổi bật (169 open)

**P0/Release blockers**:
- #222273: macOS update loop yêu cầu credential repair khi offline maintenance → release blocker requested
- #164854: Windows 2026.9.8 timed out model runtime → tất cả models unavailable

**P1/Critical**:
- #211784: Cold transcript selection 5-130s per pass (SQL only, không lock wait) - 13 comments
- #227249: claude-cli MCP tools/list never answers → 30s timeout
- #231812: ACP chats lose agent text khi user write while it answers

**Trends**:
- PostgreSQL bottlenecks nhiều reports (#211784, #238697, #194240)
- Session state consistency issues (#232406, #222492, #231812)
- Android app quirks (#232747 search, #232406 loses answered questions, #226661 no Save/Share)

## 💬 Điểm nổi bật cộng đồng

**Nhiều interactions**:
- #211784 (13 comments): SQL performance tụt nặng sau 2026.12.1
- #181791 (13 comments): Durable execution provenance cho safe interruption recovery
- #185085 (11 comments): SESSION_DELIVERY_GENERATION_UNAVAILABLE regression

**User pain points**:
- #222273: Update UX tệ - demand credential repair khi offline, không rõ ràng
- #238499: GPU drivers crash khi dùng OpenClaw UI (AMD), nhưng Ollama app + WSL direct fine
- #207555: Telegram rejects replies sau auto-compaction ở 32K context

## 🐛 Ổn định & Bugs

**Session state** - nhiều nhất:
- Messages/replies disappear trong edge cases (interleaved writes, restarts, rewinds)
- Tool texts lost giữa calls
- History inconsistent sau compaction

**Performance regressions**:
- PostgreSQL agent DB operations chậm đột ngột từ 2026.12.1
- Cold starts slow (Windows model runtime timeout)
- Feishu plugin reload toàn bộ session store mỗi startup

**Connectivity/delivery**:
- Discord messages fail admission 8 lần rồi dead-letter (#169076)
- Block streaming skips blocks nếu một block >15s send (#230957 - đã fix)

**Platform-specific**:
- Windows: Gateway startup stalls với Slack enabled
- Android: Search chỉ tìm chat names, không search content trong chats
- iOS: Theme generation fail export check

## 🎯 Yêu cầu tính năng

**Merged/In progress**:
- #238189 → #238198: Outbound calls consult requesting chat context
- #215252 → #238841: Show thinking levels external llama.cpp accepts
- #238128 → #238129: Keep failed replies readable

**Proposed**:
- #232747: Android search content in chats (not just names)
- #201092: Content-free parent facts trong subagent waits
- #181791: Durable execution provenance cho recovery
- #209675: Structured cron failure info cho message_sending hooks

## 👥 Phản hồi người dùng

**Positive sentiment**:
- Free OpenRouter setup được appreciate
- Paired device defaults logic makes sense (nhưng cần communication rõ hơn)

**Frustrations**:
- Update UX confusing (#222273) - blockers không rõ, yêu cầu manual steps quá nhiều
- Android app thua web UI nhiều features (search, save attachments)
- PostgreSQL performance regression chưa có timeline fix
- Documentation inconsistent (plugin update behavior #237975)

**Trust issues**:
- Backup snapshots empty (#159228) - verified nhưng 0 rows
- Silent data loss (truncated replies, missing texts) nhiều reports

## 📋 Backlog & Roadmap

**Immediate priorities** (dựa trên label distribution):
1. PostgreSQL performance fixes (#211508 track)
2. Session state consistency 
3. Release blocker (#222273 macOS update UX)
4. Android feature parity

**Cleanup initiatives**:
- #238076: Prevent model profile debt during lint
- #238854: Clear unused Codex harness ID from dependency checks
- #237799: Remove Code Mode worker tracking

**Security/safety work**:
- Content safety guidelines active nhiều PRs
- Git safety enforced
- Input validation at trust boundaries

**No explicit roadmap** trong data, nhưng pattern cho thấy:
- Stabilization phase (bug fixes > features)
- PostgreSQL optimization priority
- Mobile parity work
- Developer experience improvements (CLI help fixes, docs clarity)

---

**Xu hướng**: Team đang focus polish existing features thay vì add mới. Release tempo cao (3 betas trong 2 ngày) nhưng chủ yếu consolidation. PostgreSQL performance đang bottleneck lớn nhất.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo Hoạt động NanoBot – 2027-01-02

## 1. Tóm tắt hôm nay

Team merge 20 PR trong ngày, tập trung vào UX polish và bug fixes. Không có release mới. Core contributor @chengyongru dẫn đầu với 15 PR về WebUI refinement, desktop experience, và session management.

## 2. Releases

Không có release.

## 3. Tiến độ dự án

### Merged PRs quan trọng

**UX & Polish (15 PRs - @chengyongru)**
- #7615: Redesign toàn diện WebUI – light/dark palette, typography, spacing WCAG compliant
- #7735: Fix desktop window dragging khi có dialog/menu mở, cho phép 50/50 snap trên laptop
- #7732: Release Ctrl+1, Ctrl+Shift+O về browser, cải thiện Ctrl+F search
- #7727: Message size counter inline, show 64KB limit warning khi đạt 80%
- #7722: Restore control borders, fix segmented control contrast
- #7720: Remove blur effect streaming text, pause ambient animations khi đọc
- #7711: Breadcrumb navigation, deep-link providers
- #7710: Unify pin state giữa Overview và Active panel
- #7712: Mark restart-required settings trước khi edit
- #7708: Split pane titles theo thứ tự thực, show send target
- #7707: Require explicit save cho channel credentials, respect discard
- #7706: Confirm high-risk actions, preview MCP imports
- #7705: Queue follow-ups với composer button hiện có thay vì tạo UI mới
- #7701: Unify Linear panel save flow

**Core Fixes**
- #7797: Fix usage dashboard – preserve token history, bound queries. Bug xóa lịch sử khi burst failed requests
- #7796: Restore double-Enter để send queued messages
- #7781: Idle compaction backoff sau failure (5min → 10 → 20 → 40), không retry mỗi phút nữa
- #7795: Cancel goals không interrupt reply đang chạy, prevent race condition với inflight `create_goal`
- #7799: Stop blaming images cho HTTP 400 unrelated, return provider response unchanged
- #7800: Play local video links, offer download cho binary files

**Refactors**
- #7744: Unify metadata commits, session retirement
- #7741: Share Weixin media handling cho messages và quotes
- #7739: Remove 2 single-use turn adapters
- #7738: Share skill marketplace requests, result merging

**Android CI**
- #7789: Run lint, upload test reports, limit permissions `contents: read`

### Open PRs

- #7798: Prebuild Windows runtime – giảm setup time, first launch nhanh hơn
- #7562: Native Android client (Kotlin + Compose) – WIP/Draft

## 4. Điểm nổi bật cộng đồng

Issues nhiều comments/reactions:
- #1091 (1 👍): Telegram bot không phân biệt sender trong group chat – tất cả members dùng chung session
- #7787: CLI cron jobs run đúng giờ nhưng result bị drop silently (Unknown channel: cli)
- #7782: ExecTool deny/allow patterns với uppercase letters không bao giờ match – lowercase command trước khi regex nhưng không dùng `re.IGNORECASE`

## 5. Ổn định & Bugs

**Đã fix**
- #7621: Idle compaction retry cùng failing session mỗi phút không backoff
- #7786: Resume truncated replies trong open assistant turn (inspired by paper arxiv:2612.47611)
- #7670: Goal retry reactivate blocked goal sau `/cancel_goal`
- #6015: Legacy plugin request context race
- #6100: Dream batches mất sau provider policy blocks
- #6273: GPT-6 Sol/Luna drop `reasoningEffort: "none"`, keep temperature sai

**Đang open**
- #7787: CLI channel message routing
- #7782: Case-insensitive ExecTool pattern matching
- #1091: Telegram group chat sender attribution
- #7670: Goal cancellation timing

## 6. Yêu cầu tính năng

- #7794 (closed): Thêm OmniGet preset vào Apps → MCP cho local file/media access
- #7786 (closed): Resume length-truncated replies trong assistant turn thay vì close turn

## 7. Phản hồi người dùng

Không có discussion/comment public rõ ràng. Activity chủ yếu từ core team.

Linear issues được reference trong PRs cho thấy internal feedback loop chặt chẽ (NAN-1019, NAN-1012, NAN-1025, v.v.).

## 8. Backlog & Roadmap

**Từ open PRs/issues suy ra**
- Android native client đang WIP (#7562)
- Desktop experience optimization tiếp tục (Windows runtime prebuild #7798)
- Telegram multi-user support cần thiết kế lại session keying (#1091)
- CLI channel integration cần fix routing (#7787)

**Pattern thấy**
- Heavy focus vào polish existing features thay vì new capabilities
- UX consistency pass hoàn thành (margins, typography, WCAG)
- Performance optimization (prebuild runtime, bounded queries, backoff strategies)
- Safety guardrails (confirm high-risk actions, explicit saves)

Team đang ở phase "refinement before expansion" – stabilize hiện tại trước khi ship Android hay features mới.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo Zeroclaw - 2027-01-02

## 1. Tóm tắt hôm nay

Zeroclaw xử lý nhiều PR bug fix và cải tiến web dashboard. Hoạt động chính: sửa lỗi streaming channel, SOCKS5 proxy credential decode, và ComboBox UI bugs. Không có release mới.

## 2. Releases

Không có release trong 24h qua.

## 3. Tiến độ dự án

**PRs đáng chú ý:**

- **#13954** [CLOSED] - Sửa macOS CLI signing, thiếu prefix `=` khi pass requirement vào codesign
- **#13955** [OPEN] - ClawdTalk channel parse sai response structure, cần wrap trong `data` envelope
- **#13943** [OPEN] - SOCKS5 proxy credentials không được percent-decode, fail khi username/password có ký tự đặc biệt
- **#13950** [OPEN] - Markdown chunker split sai code fence có dòng bắt đầu với `#`
- **#13944** [OPEN] - Default stream mode từ `Full` sang `Partial` cho Telegram/Discord/Lark
- **#13951** [OPEN] - Dashboard thiếu 11 translation keys, hiện raw keys thay vì text

**Long-running PRs:**

- **#13387** - Daemon V4 file update expansion (XL size, risk high)
- **#11881** - Goal mode provider attempt accounting (stack của 17 PRs)
- **#13349** - Provider profile edits giữa các turn

## 4. Điểm nổi bật cộng đồng

**Top issues theo bình luận:**

- **#12422** (33 comments) - RFC scoped outbound credentials, debate về security model
- **#13946** - Web session picker ẩn channel-backed sessions (Telegram/Slack), user không thấy chat history

**Xu hướng:** Focus vào channel stability và security model refinement.

## 5. Ổn định & Bugs

**Critical bugs:**

- **#13934** - Advisory scan failed RUSTSEC-2026-0752
- **#13946** - Session picker ẩn Telegram/Slack sessions
- **#13943** - SOCKS5 proxy auth fail với special chars
- **#13947** - Gitea release parser fail, expects `published_at` là optional nhưng Gitea/Forgejo gửi cả `created_at`

**Medium bugs:**

- **#13950** - Datasheet chunking break code fences
- **#13949** - ComboBox reopen ngay sau select do `openOnFocus`
- **#13951** - Dashboard missing translations

## 6. Yêu cầu tính năng

- **#13789** - Add Seltz web search provider (maintainer review pending)
- **#13944** - Default partial streaming cho better UX

## 7. Phản hồi người dùng

**Pain points:**

1. Web dashboard session picker không hiện channel sessions → user không access được chat history từ Telegram/Slack
2. Translation keys hiện raw trong UI → poor i18n experience
3. Channel integration stability issues (ClawdTalk, Gitea webhooks)

**Positive:** Community active contribute bug fixes và feature additions.

## 8. Backlog & Roadmap

**In progress:**

- Goal Mode V1 (slice 4/17 của #11881)
- Plugin webhook RPC dispatch (#11320, #11319)
- Runtime SOP extraction (#13665)
- Provider profile edit handling (#13349)

**Technical debt:**

- Security advisory RUSTSEC-2026-0752 cần resolve
- Multiple locale-specific docs translations incomplete (#12078)
- OAuth credential encoding issues (#11423)

**Focus areas:** Security, channel stability, web dashboard UX, plugin architecture.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo phân tích PicoClaw - 2027-01-02

## 1. 📊 Tóm tắt hôm nay

Ngày yên tĩnh, không có issues mới. Đóng 2 PRs cũ: một bản vá bảo mật stale từ tháng 12/2026 (CVE-2026-36045), một cải tiến QQ channel từ tháng 3/2026. Một PR mở mới sửa lỗi docs nhỏ.

## 2. 🚀 Releases

Không có.

## 3. 📈 Tiến độ dự án

**PRs đóng:**
- **#3500** - Bản vá CVE-2026-36045 cho exec guard bị đóng với label `[stale]`. Tồn tại từ 14/12/2026, không merge. Dự án có thể vẫn dính lỗ hổng bảo mật cho phép chạy code qua shell bypass (`bash -c`, `python3 -c`, `curl | sh`).
- **#1780** - QQ channel stability config (từ 19/03/2026) cuối cùng đóng. Cho phép config reconnect interval, retry count, rate limit. Backward compatible.

**PRs mở:**
- **#3515** - Fix broken anchor trong Docker guide. Link từ `docker.md` trỏ sang `providers.md#model-configuration-model_list`. Tầm thường nhưng cải thiện UX docs.

**Xu hướng:** Dự án đang dọn dẹp backlog cũ, không có tính năng mới nổi bật.

## 4. 💬 Điểm nổi bật cộng đồng

Không có PR/issue nào có tương tác cao (tất cả 👍: 0). Cộng đồng yên ắng hoặc chưa review các PRs mới.

## 5. 🐛 Ổn định & Bugs

**Vấn đề nghiêm trọng:** PR #3500 bị đóng mà không merge. CVE-2026-36045 vẫn mở - exec tool cho phép bypass denylist qua shell interpreters. Nguy hiểm nếu dự án xử lý input không tin cậy.

**Vấn đề nhỏ:** Broken anchor trong docs (#3515) đã có fix đang chờ merge.

## 6. ✨ Yêu cầu tính năng

Không có feature request mới. PR #1780 đã đóng là enhancement về QQ channel config.

## 7. 👥 Phản hồi người dùng

Không có comments/discussions trong data. Không thể đánh giá sentiment.

## 8. 🗺️ Backlog & Roadmap

Không có thông tin roadmap. Dựa vào hoạt động:
- Security fix cho CVE-2026-36045 cần được reopen hoặc tạo PR mới
- Cleanup docs tiếp tục (#3515)
- QQ channel stability đã hoàn thành

**Cảnh báo:** CVE đã công bố nhưng fix bị abandon. Ưu tiên cao cần xử lý.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 2027-01-02

## 1. Tóm tắt hôm nay

Ngày yên tĩnh. Merge 1 bug fix về journal recovery (#4264) đã close issue #4056. Bot tạo 2 PR refresh image. Còn 3 PR feature/doc đang đợi review.

## 2. Releases

Không có release.

## 3. Tiến độ dự án

**Merged hôm nay:**
- **#4264** (fix journal recovery) - đã close #4056. Container bị kill giữa transaction để journal mồ côi → sweep giờ xóa journal đó để session có thể wake lại.

**PR đang mở:**
- **#4674** (feat OneCLI upgrade) - nâng cấp từ gateway 1.45 lên 3.3.1, có migration path cho existing install
- **#4819** (fix .env parser) - setup dùng parser riêng không khớp với host → đọc ghi bằng shared helper
- **#4818** (docs self-customize) - xóa hướng dẫn edit source trong container qua builder agent (tool `send_to_agent` đã bỏ)
- **#4817, #4820** - bot refresh hardened images cho v2026.11.0

**Xu hướng:** cleanup debt (parser inconsistency, stale docs), nâng cấp dependency lớn (OneCLI).

## 4. Điểm nổi bật cộng đồng

Issue #4056 có 1 👍 - vấn đề ảnh hưởng production (host reboot → journal mồ côi → readonly poll fail mãi mãi). Fix đã merge trong vòng 2 tháng.

## 5. Ổn định & Bugs

**Đã fix:**
- Stranded journal khiến session stuck vĩnh viễn sau host reboot

**Đang fix:**
- #4819: .env parser không nhất quán → setup ghi key nhưng host đọc key cũ
- #4818: doc hướng dẫn workflow không còn tồn tại

## 6. Yêu cầu tính năng

#4674 - nâng cấp OneCLI từ 1.45 lên 3.3.1, thay agents with tools. Cho existing install upgrade.

## 7. Phản hồi người dùng

Issue #4056 báo bug production nghiêm trọng: delivery poll fail mãi sau reboot. User @mshirel mô tả chi tiết: journal mồ côi không được recover vì host chỉ mở DB readonly, container mới mới mở read-write.

## 8. Backlog & Roadmap

Không có thông tin roadmap trong data. PR queue ổn định (3 feature/fix + 2 bot PR). Ưu tiên hiện tại: cleanup debt, fix inconsistency, nâng cấp dependency lớn.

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

# Báo cáo QwenPaw – 2027-01-02

## 1. Tóm tắt hôm nay

Không có release. Hoạt động chính: fix bugs Console (focus loss, auto-refresh), CLI (cron update mất repeat limits), shell tool (output bị cắt), và tối ưu render performance. Một feature request lớn về ephemeral agent teams (#9527).

## 2. Releases

Không có release trong 24h qua.

## 3. Tiến độ dự án

**PRs đang mở (12 total):**

Nhóm Console/Frontend (3):
- **#9606** – Fix random focus loss trong `question_modal`. Root cause: `ChatPage` tạo lại tool renderer configs mỗi render, trigger unmount/remount. Fix: stable refs với `useCallback`/`useMemo`.
- **#9557** – Cache `Intl.DateTimeFormat` cho session dropdown. Session list tạo mới formatter mỗi row → V8 overhead. Giảm re-render lag khi workspace có nhiều sessions.
- **#9598** (issue) – Console random refresh khi send message. Chưa có PR.

Nhóm CLI/Cron (2):
- **#9607** – Validate cron repeat limits trước khi update. `cron update --repeat-count 3` mất count vì thiếu `--repeat-end-type count`, server default về `never`. Fix: validate merged spec client-side.
- **#9605** – Đóng (duplicate #9607).

Nhóm Core/Runtime (4):
- **#8770** – Reject chats khi background startup chưa xong. Workspace chưa load đủ tools, agent khởi tạo sai → hang. Add ready gate.
- **#8476** – Per-job `thinking_level` cho cron jobs. Hiện job inherit từ agent config, không override được.
- **#9230** – Publish bound port trước khi Uvicorn start (`--port 0` case).
- **#9057** – Warn khi tool handle stale sau hot reload.

Nhóm Tools (2):
- **#9603** – Fix shell tool output: head-only 1MB → bounded tail (giữ cuối cho traceback), ordered stdout/stderr, exit code.
- **#9597** – Load `run_tool_batch` docs on demand. Full PDF workflow inline mỗi request, dù model không dùng batching.

Nhóm Creator/JSON pointer (1):
- **#9601** – Reject non-RFC 6901 array indices (chấp nhận `-1`, `01`, whitespace).

Nhóm MCP (1):
- **#9229** – Giữ MCP Tools panel mở khi save permissions. Hiện đóng panel sau mỗi change.

**Xu hướng:** Focus vào stability (fix edge cases, validate inputs) và UX polish (giảm re-render, giữ UI state). Ít features mới, nhiều cleanup tech debt.

## 4. Điểm nổi bật cộng đồng

- **#9527** (3 comments, 0 👍) – Feature request dài nhất: ephemeral agent teams theo task/phase thay vì fixed org chart. Đề xuất runtime assembly/reshape structure. Phản hồi từ maintainers: cần concrete use case.
- **#9596, #9604** – Console bugs từ production users: assets 404, focus loss. #9604 có đủ thông tin debug (localStorage, pollInterval), #9596 thiếu version/deployment context.
- **#9600, #9602** – Data integrity issues: cron repeat mất limit, `recall_history` không cross-session (docs nói "across all sessions"). #9602 có 618 sessions, query lỗi.

Engagement thấp (0-3 comments mỗi issue). Community nhỏ hoặc inactive.

## 5. Ổn định & Bugs

**Critical:**
- **#9596** – Console không start trên AgentScope Platform. ChunkLoadError, assets 404. Instance status "Running" nhưng UI hỏng. Chưa có root cause.
- **#9602** – `recall_history` chỉ query session hiện tại. Sau khi tách `history.db` → per-session `transcripts/<chat_id>.db`, không cross-session. Break production workspace (618 sessions).

**High:**
- **#9600** – Cron update mất repeat limits → infinite jobs. #9607 fix client-side validation.
- **#9604** – Focus loss mỗi 5-15s khi typing. #9606 fix render stability.

**Medium:**
- **#9603** – Shell tool cắt output tại 1MB head. Traceback/test logs bị mất tail. Fix: bounded tail, ordered streams.
- **#9598** – Console random refresh. Timing không ổn định, khó reproduce.

**Low:**
- **#9601** – JSON pointer parser chấp nhận invalid indices. RFC 6901 compliance.

## 6. Yêu cầu tính năng

**Major:**
- **#9527** – Task-driven ephemeral agent teams. Thay fixed roles bằng dynamic assembly theo task lifecycle. Ví dụ: analyze → design → implement phases có team structures khác nhau. Challenge: governance model, resource allocation, inter-phase handoff.

**Minor:**
- **#8476** – Per-job `thinking_level` override cho cron.
- **#9229** – MCP tools panel filter by name, auto-open sau save.

## 7. Phản hồi người dùng

**Pain points:**
- Console stability kém: random refresh, focus loss, assets 404. Production deployments gặp issues không có workaround rõ.
- Data loss risks: cron limits mất → unbounded runs, recall không cross-session → query trả về subset.
- Shell tool cut output tại điểm sai (head thay vì tail) → missing errors.

**UX issues:**
- Session dropdown re-render lag với nhiều sessions.
- MCP panel đóng sau mỗi change → phải mở lại liên tục.

**Positives:**
- Không có complaints về core agent logic hay model performance.
- Community submit detailed bug reports (console logs, localStorage state, commit hashes).

## 8. Backlog & Roadmap

**In progress (PRs open):**
- Console stability fixes (#9606, #9557, #9230)
- Cron validation (#9607)
- Shell tool improvements (#9603)
- Runtime startup gate (#8770)

**Pending:**
- #9596 root cause (assets 404 on Platform)
- #9602 cross-session recall design
- #9598 random refresh investigation
- #9527 ephemeral teams (needs design doc)

**Technical debt:**
- Console re-render optimization (many related issues)
- Input validation gaps (cron CLI, JSON pointer)
- Tool output handling (batching, streaming)

Roadmap không công khai. Backlog tập trung bugs > features. Không có milestone hay release target visible.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*