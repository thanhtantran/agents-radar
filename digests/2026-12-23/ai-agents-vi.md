# Bản tin Hệ sinh thái Hermes Agent 2026-12-23

> Issues: 86 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-23 02:00 UTC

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

# Báo cáo Hermes Agent - 2026-12-23

## 📊 Tóm tắt hôm nay

Ngày bận rộn với 174+ issue/PR mới, tập trung vào hiệu năng (Group Chat chậm #174944, session polling #174932), sửa lỗi Desktop (duplicate prompts #173264, image recovery #140835), và cải thiện MCP (Tasks support #160974, connector stability #174941). Release canary mới deploy hôm 22/12.

---

## 🚀 Releases

### canary.20261222T064612Z-v1.0.8 (22-Dec)
- Canary build thường kỳ
- Desktop DMG (Apple Silicon), MSIXBUNDLE (Windows x64)
- Không có changelog chi tiết — routine deployment

---

## 🔨 Tiến độ dự án

### PR Hot

**#174957** [OPEN] — Preservation of messages during chat summarization (Telegram)  
- **Vấn đề:** mid-turn compression xóa mất câu hỏi mới nhất + deliveries  
- **Fix:** save accepted question first, fence unread deliveries  
- Priority: P2, ci-reviewed

**#160974** [OPEN] — MCP Tasks support (long-running tools)  
- MCP servers có thể return task handle thay vì block call  
- Hermes giờ declare `supportsTasks`, handle background completion  
- Trước: servers phải hold call or refuse  
- Status: P2, ci-reviewed

**#173028** [OPEN] — `disk-cleanup` lock fix (Windows Errno13/WinError2 race)  
- `tracked.json` read-modify-write race: fixed temp filename collides  
- Add fcntl lock + unique temp file  
- P2, Windows critical

**#173001** [OPEN] — Desktop transient lookup retry backoff  
- `useClientLookup` race: retry 5x with no delay → server spam  
- Thêm exponential backoff, dedupe row-less message ids  
- P2

**#174948** [OPEN] — Stop repeated follow-ups after context overflow (rotating chats)  
- Context exhausted → follow-up loaded 2x, received 2x  
- Fix: dedupe on submission when `compression.in_place: false`  
- P2, ci-reviewed

**#174951** [OPEN] — TUI: links inside tables keep target  
- Links in table cells lost metadata → not clickable  
- Fix: preserve `Link`/`ink-link` hyperlink in cell render  
- Builds on #32182  
- P3

**#138111** [OPEN] — `search_files` ignores user ripgrep config  
- `RIPGREP_CONFIG_PATH` with `--color=always` → 0 matches  
- Fix: explicit args override user config  
- P2, ci-reviewed

---

## 🔥 Điểm nổi bật cộng đồng

### Top Issues (by comments)

**#155028** [OPEN] — Perf: heartbeat poller full-scans `state_meta` every 5s (13 comments, P2)  
- Gated cron jobs leave empty sessions + 35KB policy receipts  
- Steady read load on gateway  
- Need: incremental scan or smarter GC

**#139795** [OPEN] — Model picker drops live-only models after `auth.json` write (10 comments, 👍3, P2)  
- Credential fingerprint includes mtime → cache bust on any auth change  
- `/model` picker rebuilds, loses non-blocking catalogs  
- Security boundary risk flagged

**#101910** [OPEN] — Universal continuation hook for retrieval/policy gates (9 comments, 👍1, P3)  
- Memory providers need hook before final text streamed  
- Current surfaces insufficient for deterministic retrieval  
- Needs-decision tag

**#161007** [OPEN] — Intermittent buzz during Desktop Read Aloud (Linux) (9 comments, P2)  
- Streamed TTS adds short audible buzz, position varies  
- Desktop-specific, Linux only

**#171171** [OPEN] — iOS App Store 1.0 over TestFlight: push notifications delivered twice (8 comments, 👍4, P2)  
- Server logs: 1 send  
- iPhone: 2 notifications  
- Looks like token duplication

---

## 🐛 Ổn định & Bugs

### Critical/P2

**#174944** [OPEN] — Group Chat rooms unusable as history grows  
- Multi-minute turns, silent rounds, 1830s timeouts  
- UI freezes with ~2300 events  
- Hermes Cloud 1.0.8  
- **Root:** `HostedRoomAuthorityRPC` re-reads every settled admission on each poll (see #159782)  
- Perf regression, needs index or incremental read

**#174736** [OPEN] — Desktop file preview destroys non-UTF-8 text on save  
- Edit 1 line → all non-ASCII → U+FFFD  
- No warning  
- Affects: Desktop + webapp  
- P2

**#172541** [OPEN] — Android GPT-Live rejected: `session.input_audio.mute` invalid  
- Mobile sends old event name, server expects frameless wire rename  
- Mobile 1.0.0 / versionCode 65  
- P2

**#174848** [OPEN] — `clarify` answers don't clear `turn_origin`  
- Delegation/kanban turn → person answers clarify mid-turn → remote-write guard still blocks `gh pr merge`  
- Logic bug: origin not cleared after human input  
- P2

**#174894** [OPEN] — Secondary profile plugin host: `ModuleNotFoundError: ruamel` → 502  
- After `hermes update`, non-launch profile plugins fail  
- `PluginHost._env()` drops PM runtime site-packages from child PYTHONPATH  
- macOS, v1.0.8+1417  
- P2

**#174801** [OPEN] — Session deletion aborts with `JSONDecodeError` on corrupt admission payload  
- `retire_terminal_receipts` parse without try/except  
- Bad row blocks deletion  
- P2

**#136783** [OPEN] — `chat_completions`: reasoning replayed to different provider after model switch  
- No provider/model record in stored reasoning  
- Fallback or `/model` switch → provider A reasoning sent to provider B  
- P2 (since #136358)

---

### P3 / Smaller

**#131842** — Desktop relative file markdown links fail to route  
- `[Summary](./docs/summary.md)` → no preview, Electron denies  
- P3

**#147719** — Windows device paths crash `complete.path` (ValueError from `ntpath.relpath`)  
- `\\.\nul` triggers unhandled exception  
- P3

**#143577** — `~/.hermes/cache/uv/` 1GB outside pruner, no remedy message  
- FAQ-level: unclear action  
- P3

---

## 🎯 Yêu cầu tính năng

**#152050** [OPEN] — Device-code sign-in for plugin oauth (👍0, P2)  
- Plugin oauth clients chỉ work trên host terminal  
- Cần: device-code flow startable from paired DM  
- `/login` from chat → show code → callback  
- P2

**#40760** [OPEN] — Desktop: keep tool-call accordions expanded (👍1, P3)  
- ReAct steps auto-collapse → manual expand mỗi lần  
- Fast steps không kịp đọc  
- Yêu cầu: config to keep expanded

**#46253** [OPEN] — GBrain as memory provider plugin (👍9, P3)  
- GBrain (Postgres + vector + facts/graph) works via MCP tools  
- Cần: native `memory` tool integration (auto-prefetch, write-through)  
- Cross-profile shared memory

**#172200** [OPEN] — Android: Read replies aloud in typed chat (outside Live Mode) (P3)  
- Desktop has "Read replies aloud" toggle  
- Android: chỉ có Live Mode TTS  
- Parity request

**#157635** [OPEN] — `acp.edit_approval_policy` config default (P3)  
- ACP sessions: manual edit-approval policy each time  
- Yêu cầu: `config.yaml` default (`ask` / `workspace_session` / `session`)

**#174459** [OPEN] — RFC: approval-gated file organization as core capability  
- Agent can organize files, but no safe UX  
- Proposal: tool for bulk file ops + preview + approval  
- P3

---

## 💬 Phản hồi người dùng

**#171838** [OPEN] — iOS: second self-hosted server's agents missing from agent list (👍0, P2)  
- 2 servers connected, both show green dot  
- Server 2's agents: visible in settings, missing in list  
- Mac mini (6 profiles) + Windows (10 profiles)  
- Bug: `ProfilesFetcher` only loads launch server?

**#147456** [OPEN] — Slow profile switching over SSH (👍0, P2)  
- Windows client → VPS gateway (SSH)  
- Backend healthy, client shows "starting"  
- Connection status desync  
- Perf: multi-profile gateway switching

**#164692** [OPEN] — Desktop Linux self-update: GPU process abort (SIGTRAP) (P2)  
- Stage-and-swap terminates entire process tree  
- Chromium GPU relaunch during shutdown → abort  
- Wait 5s but race condition remains

**#152731** [OPEN] — Desktop fails to invoke terminal tools (Ollama Qwen 3.5 4B, Windows) (P2)  
- Qwen 3.5 4B via Ollama: tool calls fail  
- Desktop Windows runtime prompt issue  
- Model too small for agent prompt? (also #165084)

---

## 📋 Backlog & Roadmap

### Infra/Perf

- **#174932** — `ChatSessionList` 20s poll: no hidden-tab guard, `SessionsPage` re-renders on every status poll  
- **#159782** — Hosted room polling re-reads all admissions every time (10s+ stall)  
- **#155028** — Heartbeat poller full-scan `state_meta` every 5s

### Config/DX

- **#147283** — Log rotation: config only applies to `agent.log`, 8 writers never rotate  
- **#136692** — `hermes vault add` crashes with `EOFError` on non-interactive stdin

### Plugin ecosystem

- **#174799** [NEW PR] — Add `aurgus` plugin (US GAAP calculations, hosted MCP)  
- **#174610** [NEW PR] — Add `xiaomi-home` plugin (Mi Home LAN control)  
- **#174955** [NEW PR] — Bump `hermes-devin-acp` to 0.3.3

### Mobile

- **#172541** — Android GPT-Live wire format mismatch  
- **#171171** — iOS duplicate push notifications after App Store install

### Desktop

- **#173264** — Duplicate optimistic prompts by submission id (HADESK-540) → MERGED 23-Dec  
- **#174208** — D7b bundle activation guards + AppImage rollback (HACORE-893)  
- **#141628** — Relative-path `MEDIA:` lines render broken

---

## 🔮 Xu hướng

1. **Perf scaling issues** surface as usage grows (Group Chat, hosted rooms, long sessions)  
2. **MCP maturation**: Tasks support, connector stability focus  
3. **Mobile parity**: TTS, notifications, auth flows  
4. **Config/logging** cleanup wave (rotation, defaults, atomic writes)  
5. **Plugin catalog** expansion (community contributions accelerating)  
6. **Desktop stability**: prompt duplication, file preview, self-update races

---

**Next watch:**  
- Group Chat perf fix (#174944) — cần index or pagination  
- MCP Tasks merge (#160974) — unlock long-running workflows  
- Context overflow deduplication (#174948) — impacts rotating chat UX

---

## So sánh hệ sinh thái chéo

# Báo cáo So sánh Hệ sinh thái AI Agent - 2026-12-23

## 1. 🌍 Tổng quan hệ sinh thái

Hệ sinh thái AI agent 2026 chia thành 3 tầng:

**Tier 1 - Production-ready enterprise:**
- **Hermes Agent**: 86 issues, 500 PRs, 1 release - Focus vào reliability + MCP + performance
- **OpenClaw**: 213 issues, 500 PRs, 2 releases - Hardening sau growth spurt, tích hợp ID v2

**Tier 2 - Scaling stabilization:**
- **NanoBot**: 5 issues, 50 PRs - Security hardening, async fixes
- **Zeroclaw**: 2 issues, 50 PRs - Runtime maturation, provider ecosystem
- **QwenPaw**: 18 issues, 50 PRs - MCP integration, voice chat

**Tier 3 - Early stage:**
- **NanoClaw**: 5 issues, 16 PRs - Beta prep, runtime bumps
- **PicoClaw**: 2 issues, 2 PRs - Maintenance crisis, fork
- **NullClaw**: 0 issues, 1 PR - Minimal activity
- **IronClaw**: 0 issues, 0 PRs - Dormant
- **Qwen-Paw**: (duplicate of QwenPaw)

## 2. 📊 Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Hoạt động 24h | Mức độ tương tác | Trạng thái |
|-------|--------|-----|----------|---------------|------------------|------------|
| **Hermes Agent** | 86 | 500 | 1 | 174+ PR/issue mới | Cao (13 comments/issue) | 🟢 Mature |
| **OpenClaw** | 213 | 500 | 2 | 30 PR mới | Trung bình (6 comments) | 🟡 Hardening |
| **QwenPaw** | 18 | 50 | 0 | 50 PR, 18 issue | Rất cao (22 comments) | 🟢 Active |
| **NanoBot** | 5 | 50 | 0 | 5 PR merged | Thấp (2 comments) | 🟢 Stable |
| **Zeroclaw** | 2 | 50 | 0 | 5 PR đóng | Thấp | 🟢 Stable |
| **NanoClaw** | 5 | 16 | 0 | 1 release prep | Thấp | 🟡 Beta |
| **PicoClaw** | 2 | 2 | 0 | 0 (fork notice) | Trung bình (9 comments) | 🔴 Crisis |
| **NullClaw** | 0 | 1 | 0 | 1 PR đóng | Không | 🟡 Quiet |
| **IronClaw** | 0 | 0 | 0 | 0 | Không | 🔴 Dormant |

## 3. 🎯 Vị thế Hermes Agent

**Vị trí:** Leader trong enterprise agent space.

**Chứng cứ:**
- Volume cao nhất: 174+ activities/ngày (3-5x tier 2)
- MCP Tasks support (#160974) → pioneering long-running workflows
- Performance focus: Group Chat (#174944), session polling (#174932) - vấn đề của scale lớn
- Canary releases 2 ngày/lần → deployment discipline
- Security-first: mid-turn compression (#174957), context overflow (#174948)

**So với tier khác:**
- OpenClaw có 2 releases nhưng đang "cleanup after growth" - Hermes already there
- QwenPaw volume cao nhưng bug density cao (21 lỗi platform #9401) → Hermes đã qua giai đoạn này
- NanoBot/Zeroclaw ổn định nhưng thiếu production war stories

**Weakness:** 
- Perf issues (#174944, #155028) show scale pain → tốt, chứng tỏ có users thật
- Mobile parity chậm hơn (Android #172541)

## 4. 🛠️ Hướng kỹ thuật chung

### MCP maturation (4/9 projects)
- **Hermes**: Tasks support (#160974), connector stability
- **QwenPaw**: MRTR (#9440), elicitation (#9441), lifecycle hardening
- **OpenClaw**: Tool deny catalog issue (#208784)
- **Zeroclaw**: OAuth 2.1 (#12449)

**Xu hướng:** From "make it work" → "make it secure + scalable". OAuth, long-running tasks, permission boundaries.

### Context management crisis (3/9)
- **Hermes**: Compression mid-turn (#174957), overflow dedup (#174948)
- **NanoBot**: Oversized transcript brick session (#7544)
- **QwenPaw**: Base64 image không compact (#9295)

**Pattern:** Rotating chat + long sessions = new failure mode. Need incremental/streaming compaction.

### Desktop stability (3/9)
- **Hermes**: Duplicate prompts (#173264), image recovery
- **OpenClaw**: macOS freeze 19GB (#212156)
- **NanoBot**: Safari glass backdrop bug

**Trend:** Electron/native apps harder than web. Memory leaks, GPU process, file preview encoding.

### Security hardening (5/9)
- **NanoBot**: 12 findings (#7140) - workspace escape, symlink TOCTOU
- **Zeroclaw**: Email auto-reply loop (#11749), OAuth import warning (#13581)
- **OpenClaw**: Cron replay access_mode bypass (#230791)
- **Hermes**: Approval flow, remote-write guard (#174848)

**Insight:** Production → attack surface real. Sandbox, symlinks, email loops = actual exploits.

## 5. 🔀 Điểm khác biệt

### Chiến lược phát triển

**Hermes Agent - Feature velocity + stability:**
- Canary builds thường xuyên
- P2 bug có fix trong 1-2 ngày
- MCP pioneering (Tasks first)

**OpenClaw - Community-driven hardening:**
- Production users tự build hardening pack (#210324)
- 30 PR/ngày nhưng nhiều edge cases
- Trust community reports (#210270 doctor hang)

**QwenPaw - Feature maximalism:**
- 50 PR/ngày, XXL PRs (#9425 unified chat, #9417 voice)
- Enterprise feedback chi tiết (#9401)
- Bug density cao nhưng transparent

**NanoBot/Zeroclaw - Incremental maturity:**
- Smaller PR batches, focus security/perf
- Less flashy, more correct
- Config refactor before features

### Tính năng đặc trưng

| Dự án | Killer feature | Trade-off |
|-------|----------------|-----------|
| **Hermes** | MCP Tasks | Mobile parity lag |
| **OpenClaw** | Side Chat, ID v2 | State consistency bugs |
| **QwenPaw** | Voice full-duplex | Relay stability issues |
| **Zeroclaw** | SOP pause/resume | Smaller ecosystem |
| **NanoBot** | Desktop native | Platform-specific bugs |

### Cộng đồng

**Hermes:** 
- Professional users, long issues (10-11 months #172031)
- Detailed reproduction steps
- Wait for fixes, don't fork

**OpenClaw:**
- DIY hardening (#210324)
- Frustrated but patient
- 7-month production runs

**QwenPaw:**
- Enterprise deployment (#9401 - 21 bugs)
- High engagement (22 comments)
- Expect fast fixes

**PicoClaw:**
- Maintainer absence → fork (#3417)
- Community self-organize
- 10-day stale PRs

## 6. 📈 Mức độ trưởng thành cộng đồng

### Mature (3)
**Hermes, OpenClaw, QwenPaw:**
- Production war stories
- Multi-month active issues
- Enterprise feedback loops
- Security vulnerability disclosure process

### Growing (3)
**NanoBot, Zeroclaw, NanoClaw:**
- Consistent PR flow
- Clear priorities
- Focus on correctness over features

### At risk (3)
**PicoClaw, NullClaw, IronClaw:**
- Maintainer absence
- Stale PRs
- Fork or dormant

## 7. 🔮 Tín hiệu xu hướng

### Ngắn hạn (Q1 2026)

**1. MCP standardization wave**
- Tasks, MRTR, OAuth 2.1 → production-ready
- Ecosystem servers (GitHub, Slack, Drive) stable
- Winner: Hermes (first-mover), QwenPaw (fastest integrator)

**2. Context budget ceiling**
- Rotating chat + long-context models = new bottleneck
- Streaming compaction, memory tiering
- Watch: Hermes #174944, NanoBot #7544

**3. Desktop native push**
- Electron limits hit (memory, GPU)
- Native window managers, platform integration
- Risk: QwenPaw relay bugs, OpenClaw macOS freeze

### Trung hạn (2026)

**4. Multi-agent orchestration**
- Side Chat (OpenClaw) → agents as tools
- SOP pause/resume (Zeroclaw) → workflow control
- Voice handoff (QwenPaw) → seamless transitions

**5. Permission boundaries harden**
- Sandbox policy, trusted agents, workspace isolation
- Cron replay, file access, shell injection all exploited
- Security becomes table stakes

**6. Provider ecosystem consolidation**
- 4 provider PRs/2 days (Zeroclaw) unsustainable
- Need: provider SDK, compatibility tests, deprecation policy
- Watch: who builds this first

### Rủi ro

**Maintenance crisis spreading:**
- PicoClaw fork → 1 maintainer không scale
- OpenClaw hardening pack → core not robust enough
- If Hermes/QwenPaw slow down, forks will appear

**Context compaction unsolved:**
- All top projects hit this
- No clear winner solution yet
- Could become ecosystem blocker

---

## Kết luận chiến lược

**Hermes Agent:** Dẫn đầu nhờ discipline (canary, security), pioneering (MCP Tasks), production focus (perf issues = real scale). Weakness: mobile, desktop polish.

**Ecosystem:** Tier 1 (Hermes, OpenClaw, QwenPaw) đang converge trên MCP, security, desktop. Tier 2 (NanoBot, Zeroclaw) chase correctness. Tier 3 risk obsolescence.

**Next 90 days:** Watch context compaction solutions, MCP Tasks adoption, desktop native pivots. Maintainer burnout risk cao (PicoClaw proof). First to solve context ceiling + multi-agent workflow wins 2026.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw 2026-12-23

## 🎯 Tóm tắt hôm nay

Release beta **2026.12.21-beta.1** ra mắt OpenClaw ID v2, Side Chat song song, và tích hợp 1Password. Cộng đồng báo 7 bug session-state nghiêm trọng, 4 vấn đề memory leak/freeze. 30 PR mới xử lý security, compatibility và UX friction.

---

## 🚀 Releases

### v2026.12.21-beta.1 (2026-12-22)

**Tính năng chính:**
- **OpenClaw ID v2**: Nâng cấp từ Control UI, giữ địa chỉ claw khi đổi remote access, xuất recovery kit dạng người đọc được vào 1Password (#227612, #228979, #228982, #229753)
- **Side Chat**: Chat thăm dò song song không mất history chính, iOS mở sheet không mất draft (#226781, #227529, #229892)
- **Remote work**: Chạy chat trên paired devices hoặc cloud nodes

**Ý nghĩa**: ID v2 cải thiện UX recovery kit (đọc được thay vì chuỗi hex), Side Chat giải quyết bài toán "thử nhanh không làm mất ngữ cảnh". Tập trung vào onboarding và accessibility.

### v2026.12.18 (2026-12-22)

Release ổn định: 3,088 commits, 2,221 PRs, 210 contributors. Chưa có chi tiết tính năng trong data, nhưng là milestone lớn trước beta 2026.12.21.

---

## 📊 Tiến độ dự án

### PRs nổi bật (30 PR mới trong ngày)

**Security & Permissions**
- #230867: Cho phép trusted agent hoạt động như owner bất kể turn khởi động thế nào (P1, impact:security)
- #230887: Giữ uv package links trong trusted config (P2, security, compatibility risk)
- #230884: Codex chạy được trên paired devices với managed permissions (P1, security)

**Stability & Performance**
- #230876: Sửa scheduled jobs và worker timings trên Bun 1.5 (P2) — thread không còn chia sẻ clock
- #230899: Chat messages cũ vẫn hiện khi load history (P2, UX friction) — fix Cancel sau 2s khiến mất messages
- #212156: macOS app dashboard freeze, WebContent spin 19GB memory (P1, crash-loop) — đang investigation

**Data Integrity**
- #230412: Doctor xóa Codex thread link khi recover unindexed transcript (P1, **data-loss**, **CLOSED**)
- #222776: Turn dừng sau khi save reply khi conversation index rebuild (P2, session-state, **CLOSED**)
- #230791: Doctor fixHint commands không giữ profile (P2, session-state)

**UX Polish**
- #230691: Người dùng chọn Qwen plan/region khi add key (P2, compatibility risk)
- #230784: `channels remove` từ chối disable non-TTY và chỉ ra runnable path (P2)
- #230897: Accent color swatches wrap trong narrow Appearance settings (P3)

**Xu hướng**: Nhiều PR xử lý edge cases từ reports thực tế (Bun 1.5, macOS freeze, Qwen regions). Focus vào **data safety** (doctor, turn state) và **permission boundaries** (trusted agents, sandbox workspaces).

---

## 🔥 Điểm nổi bật cộng đồng

### Top Issues (theo bình luận)

1. **#195397** (15💬, OPEN): Gateway-started runs không thể declare reply optional — `NO_REPLY` bị thay bằng fallback text. Rating: 🦞 diamond lobster, impact:other.

2. **#172031** (15💬, CLOSED): `modelPromptProjection` chậm invalidates custom context-engine sau `before_agent_run` (10.14 bug). Rating: 🦞 diamond lobster.

3. **#203582** (13💬, OPEN): `chat.inject` notes không reach model — agent trả lời reply đầu tiên mù quáng (11.22). Rating: 🦞 diamond lobster, session-state.

4. **#210270** (6💬, OPEN): `doctor --fix` treo 37 phút ở "legacy state migrations" (100% CPU), quadratic `new Map()` starves event loop. Rating: 🦪 silver shellfish, **crash-loop**.

5. **#230432** (4💬, NEW): macOS chat không show messages gửi khi agent đang làm việc (steer mode, Claude CLI backend). P2, session-state.

**Mô hình tương tác**: Issues cũ (10-11 tháng) vẫn active vì chưa fix triệt để. Người dùng kiên nhẫn, cung cấp repro chi tiết (logs, versions, steps).

---

## 🐛 Ổn định & Bugs

### Nghiêm trọng (P0-P1)

- **#212156**: macOS WebContent process freeze, memory → 19GB, không recover. Cần profile JS heap.
- **#230412**: Doctor xóa nhầm Codex thread links (**đã đóng**, nhưng users cần verify data).
- **#208784**: Một entry `tools.deny` làm mọi Codex turn fail với 1 MiB exec description trên large MCP catalogs.

### Rộng (P2)

- **#210270**: Doctor hang 37 phút — quadratic map copying. Người dùng rollback về 2026.11.10, không repro trên path-remapped copies.
- **#209213**: `sessions delete` báo `deleted` nhưng để lại cold transcript, archive row và file (session-state, **security**).
- **#214105**: `kind:command` cron non-zero exit không trigger `failureAlert` (regression 2026.11.10).
- **#213678**: `context_engine_turn_outbox` rows mắc kẹt ở `admitted`, `commitTurn` không được gọi, rows bị drop ở run sau.

### Mô hình: 
- **State consistency** (doctor, session deletion, context engine) là điểm yếu chính.
- **Memory leaks** trên macOS app và event-loop starvation trên doctor migrations chưa root-cause.

---

## 💡 Yêu cầu tính năng

### Mới (Recent)

- **#214737** (P2, 3💬): WhatsApp hỗ trợ xóa messages bot tự gửi — cần ownership checks và truthful reporting.
- **#213189** (P3, 4💬): Surface DeepSeek `authority` và `rerank_score` trong `web_search` results — hiện tại bị drop khi normalize.
- **#210348** (P2, 3💬): Skill Workshop skill diet nên dùng `utilityModel`, không phải primary model (tiết kiệm tokens).
- **#200471** (P2, 8💬): `agent_end` hooks không biết context engine đã owns attempts nào — cần `ctx.contextEngineTurn`.

### Lâu dài

- **#214497** (P2, 4💬): Memory search chôn vùi historical/underrepresented-source results — cần decay override cho dated queries và shared ranking.
- **#197730** (P2, 7💬): Linked Telegram + WebUI messages hiện như người khác nhau (UX friction).

**Pattern**: Users muốn **control granularity** (utility model, approval flow, search weights) và **data integrity** (deletion consistency, session ownership).

---

## 👥 Phản hồi người dùng

### Tích cực

- **#210324** (Showcase): User chia sẻ "OpenClaw Hardening Pack" — 20 production fixes + 7 skills từ 7 tháng chạy 24/7 (hybrid local GPUs + cloud, multi-channel, unattended upgrades). Proof of production readiness.

### Tiêu cực / Pain points

- **#210280**, **#210135**, **#209932**, **#210058**, **#214039**: 5 update failure reports từ 2026-12-01 đến 2026-12-06 (gateway-recovery-verification, package-update, runtime-artifact-publication). Platform: darwin/x64, linux/x64, win32/x64.
- **#210288**: Plugin update path không rõ cho provider-only plugins — `plugins pack` fail với "no tool or feature".
- **#215158**: Guided `onboard` cài và start LaunchAgent không hỏi (trừ Quick start lane). Users mong expected consent.

**Mô hình**: 
- **Update reliability** còn vấn đề cross-platform.
- **Onboarding defaults** quá aggressive (auto-start services).
- **Community showcase** chứng minh sản phẩm chạy được production, nhưng cần hardening pack riêng → core chưa đủ robust.

---

## 📝 Backlog & Roadmap

### Từ labels và PR status

**Đang review (ready for maintainer look)**
- #230784: CLI UX cho channels remove
- #230691: Qwen plan/region selector
- #229503: Group move UX
- #222879: Voice options caching
- #215616: Shared sandbox workspaces

**Queueable fixes**
- #206769: `knowledge-automation` skill dạy `AUTOMATION_FAILED` marker đã retired
- #230412: Doctor Codex thread link deletion (đã close nhưng cần verify)

**Needs product decision**
- #195397, #172031, #203582, #200471, #209675, #197730, #210348, #209610: 8 issues chờ định hướng product (optional replies, context engine ownership, cron failure info, Telegram/WebUI identity merge, utility model config, logging hot-reload).

**Security review required**
- #230062: Cron timeout với exec approval

### Implicit roadmap từ patterns

1. **State consistency**: Doctor reliability, session deletion cleanup, context engine commit flow.
2. **Permission model**: Trusted agents, sandbox isolation, managed device support.
3. **Observability**: Structured failure info, logging hot-reload, approval flow visibility.
4. **Multi-platform stability**: Update reliability (5 failure reports), macOS memory leaks, Bun 1.5 compat.

**Không có explicit public roadmap** trong data. Dự án phản ứng với user reports hơn là declare milestones.

---

## 🎯 Kết luận

OpenClaw đang **hardening** sau growth spurt (3k commits, 2k PRs trong 2026.12.18). Beta 2026.12.21 đánh vào **UX gaps** (ID recovery, Side Chat), nhưng **technical debt** nặng:

- **State integrity** (doctor, session lifecycle) chưa chắc chắn
- **Memory safety** (macOS freeze, 19GB leak) chưa root-cause
- **Update reliability** còn fail cross-platform

Community **engaged và patient** — cung cấp repro chi tiết, chờ fix lâu (issues 10-11 tháng vẫn open). Production users tự build hardening packs thay vì chờ upstream.

**Next milestones** (inferred): Fix doctor migrations, resolve macOS WebContent leak, standardize update flow, clarify permission boundaries.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot 2026-12-23

## 1. Tóm tắt hôm nay

Ngày tập trung vào **bảo mật, hiệu năng CI/CD, và sửa lỗi runtime**. Merge 5 PR quan trọng: hardening security (#7140), async cancellation fixes (#7135), TUI LaTeX streaming perf (#7540), CI worker sizing (#7525), và graph keyboard perf (#7547). Mở PR desktop host migration (#7550) và cron replay security fix (#7551).

## 2. Releases

Không có release.

## 3. Tiến độ dự án

### Merged hôm nay (5 PR)

**Bảo mật & Runtime:**
- **#7140** (merged): Fix 12 lỗ hổng workspace/symlink/shell/sandbox. Harden containment, block TOCTOU races, enforce link-free workspace checks
- **#7135** (merged): Fix 11 lỗi async cancellation deadlock và resource leak. Settle AutomationTurnCoordinator futures, cleanup MCP/Dream lifecycle
- **#7137** (open → tracking): Fix MCP OAuth refresh, provider streaming retries, CLI markup, Discord streaming (7 findings)

**Performance:**
- **#7540** (merged): TUI LaTeX streaming fast-forward plain text spans, skip hidden diff renders
- **#7547** (merged): Context graph keyboard mount first 64 controls immediately, rest in requestIdleCallback (fix 170ms main-thread block)
- **#7546** (merged): Stabilize WebUI tests (stop button hover, non-ASCII headers)
- **#7525** (merged): Right-size Playwright workers (4 → 2 trên 4-vCPU runner), enable single retry với flake reporting

**CI/CD:**
- **#7535** (open): Shrink Docker build context 92%, cut free-tier runner waste. `.dockerignore` root-anchored → prefix-agnostic
- **#7526** (open): Harden TUI release workflow với SHA pins, tests, manifest guard

### Open PRs quan trọng

**Desktop Migration:**
- **#7550** (NEW): Move macOS/Windows/Linux hosts → `desktop/`. Cho phép test native window + WebUI toolbar cùng PR

**Bảo mật:**
- **#7551** (NEW): Cron replay lấy `access_mode` từ `cron/jobs.json`, bypass `restrictToWorkspace: true`. Restricted session leak full file access

**Features lớn (conflict, chờ rebase):**
- **#7444**: Plugin interactive pages + approved background tasks in gateway
- **#6823**: Google AI Ultra OAuth subscription
- **#6481**: Sync unread activity across devices
- **#5253**: Shared interactive project terminal (PTY + xterm.js dock)
- **#5112**: Expose Dream runs as read-only sessions
- **#3924**: Re-implement audio/video multimodal support
- **#4003**: Dream skill ownership guard (`dream_managed` frontmatter)

**Config Refactor (conflict, chờ rebase):**
- **#6269**: Separate config reads từ network policy activation
- **#6271**: Config store owns read-modify-write transactions
- **#6267**: Plugin approval/activation bind to instance owner
- **#6268**: Media read roots bind at construction

## 4. Điểm nổi bật cộng đồng

**Issues mở hôm nay:**
- **#7549** (2 comments): iPhone Safari WebUI glass background vertical seam bug. Chat text bleed through menu backdrop
- **#7544** (2 comments): Compaction cannot shrink oversized transcript. ArchiveError brick session on every turn
- **#7520** (1 comment): Imported system message replace workspace prompt trên Anthropic API
- **#7519** (1 comment): Old `send_session_message` timeout start new turn sau `/new`

**Patterns:**
- UI polish (Safari glass bg)
- Context budget handling (compaction loop)
- Multi-workspace/session lifecycle edge cases

## 5. Ổn định & Bugs

### Fixed hôm nay
- **12 security findings** (#7140): workspace escape, symlink TOCTOU, shell injection, sandbox bypass
- **11 concurrency findings** (#7135): deadlocks, resource leaks, unfinished futures
- **7 runtime findings** (#7137): MCP OAuth, provider streaming, CLI markup
- **TUI perf**: LaTeX streaming (#7540), graph keyboard (#7547)
- **CI flake**: worker sizing, retry visibility (#7525)

### Mở hôm nay
- **#7551**: Cron replay security (access_mode bypass)
- **#7544**: Context compaction infinite loop khi transcript đã vượt budget
- **#7549**: Safari glass backdrop rendering bug

## 6. Yêu cầu tính năng

Không có feature request mới. Features lớn đang chờ merge (xem section 3).

## 7. Phản hồi người dùng

**UI/UX:**
- Safari mobile glass effect broken (Japanese user, production environment)
- Context graph keyboard accessibility issue (500 node case)

**Runtime:**
- Session lifecycle confusion: timeout từ old session leak vào new conversation
- Import/export cross-workspace không giữ system message consistency

## 8. Backlog & Roadmap

**Ưu tiên cao (P1-P2):**
- Desktop host migration (#7550) - foundation cho native fixes
- Config refactor series (#6269, #6271, #6267, #6268) - clean up global state
- Cron security fix (#7551)
- Context compaction loop (#7544)

**Features chờ rebase:**
- Plugin system expansion (#7444)
- Multimodal support (#3924)
- Dream workflow improvements (#5112, #4003)
- Terminal integration (#5253)

**Infrastructure:**
- Docker build optimization (#7535)
- Release workflow hardening (#7526)

---

**Insight chính**: Team đang cleanup technical debt (config refactor, security hardening, async lifecycle) trước khi scale features. Desktop migration signal shift focus về native app experience.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo Zeroclaw ngày 2026-12-23

## 🎯 Tóm tắt hôm nay

Zeroclaw đóng 5 PR và 2 issue quan trọng: vòng lặp email tự động (#11749), khôi phục đổi tên agent (#10373), và OAuth import Gemini với cảnh báo bảo mật (#13581). Mở 1 PR mới cho pause/resume workflow tại step boundary (#13602). Hoạt động tập trung vào ổn định core, bảo mật OAuth, và mở rộng provider ecosystem (3 provider mới: AIGROW, Synap, Sidehop).

## 📦 Releases

Không có release mới.

## 🚀 Tiến độ dự án

### PR đóng (5)
- **#11750** [MERGED] Email channel bỏ qua auto-reply/bounce/list-mail để tránh vòng lặp mail ↔ agent ↔ autoresponder
- **#10373** [MERGED] Agent rename recovery giờ dùng chung logic giữa CLI và gateway thay vì mỗi nơi tự detect old-alias residue
- **#13581** [MERGED] Gemini OAuth import giờ cảnh báo rõ về `generativeLanguage` scope, tách parsing khỏi persistence, yêu cầu xác nhận trước khi lưu token
- **#11778** [CLOSED - không merge] Raise ping-pong loop threshold lên 8 chu kỳ (cũ: 6) để giảm false positive. Tác giả cần rebase hoặc giải thích thêm
- **#11642** [CLOSED - không merge] OpenAI-compatible provider override `reasoning_key` → `reasoning` cho vLLM. Tác giả cần rebase hoặc giải thích

### PR mở mới quan trọng (hôm nay)
- **#13602** 🔥 SOP engine pause/resume: operator pause workflow tại step boundary, giải phóng slot execution, check capacity trước resume. Cho phép kiểm soát resource trong long-running workflow
- **#13600** Browser tool: probe timeout của `agent-browser --version` giờ trả về timeout thay vì `false`, report đúng nguyên nhân cho user
- **#13601** `zeroclaw sop list` giờ show SOP parse error thay vì im lặng bỏ qua
- **#13599** Anthropic thinking display thêm mode `titles`: trên Claude Opus/Sonnet 5.6, show `summarized` title sau khi reasoning block kết thúc

### PR mở lớn (tiến độ liên tục)
- **#12999** (53 commits, XL) Structured model output + classified failures: capture provider dispatch, ordered output, reasoning, partial tools, usage và failure types across tất cả adapter. Base cho #13084
- **#12967** (XL) Session coordinator + recovery: kernel durable execution, context recovery, live authority. Base cho application cutover trong #13084
- **#12449** (XL, risk:high) MCP OAuth 2.1 authorization-code + PKCE: remote MCP server giờ dùng real OAuth flow với 1 config opt-in `oauth = true`
- **#7821** (XL, risk:high) Sandbox policy canonical schema: `SandboxPolicyConfig` additive field trong `RiskProfileConfig`, resolver duy nhất cho OS-sandbox + app-layer enforcement

**Xu hướng**: Core runtime đang chín (session, structured output), security được ưu tiên (sandbox, OAuth, secrets), provider ecosystem mở rộng nhanh.

## 🌟 Điểm nổi bật cộng đồng

Issue phản ánh pain point thực tế:
- **#11749** Email auto-reply loop: vấn đề khi agent trả lời out-of-office/bounce → tạo mail storm. Fix merged nhanh
- **#10373** Agent rename recovery phải nhất quán giữa CLI và gateway, không thể mỗi nơi 1 kiểu

PR community-driven:
- **#13571** TinyFish web_search provider (tác giả công khai vendor interest)
- **#13592** AIGROW provider
- **#13574** Synap provider
- **#13590** Sidehop provider

→ Cộng đồng vendor tích cực contribute integration, dự án có policy minh bạch về vendor disclosure.

## 🐛 Ổn định & Bugs

### Fixed
- Email channel mail loop (#11749 → #11750 merged)
- Agent rename recovery inconsistency (#10373, closed)
- Browser probe timeout reporting (#13600)
- SOP parse error silent failure (#13601)

### Đang theo dõi
- **#11778** Ping-pong loop detector threshold: closed chưa merge, cần maintainer review xem có raise threshold hay giữ nguyên
- **#11642** `reasoning_key` override cho vLLM: closed chưa merge, chờ author explain

### Risk cao đang review
- **#12449** MCP OAuth: risk:high, cần security audit kỹ trước merge
- **#7821** Sandbox policy: risk:high, enforcement layer chính cho filesystem access
- **#13597** Gemini Files API resumable upload: risk:high + risk:manual, cần test kỹ MIME detection, resumable logic

## ✨ Yêu cầu tính năng

### Merged/đóng
- Anthropic thinking display `titles` mode (#13599)
- Workspace avatar per agent (#13594)

### Đang review
- **#13602** SOP pause/resume: operator control long-running workflow
- **#12784** Local Turso preview cho fresh store (dependency policy chưa pass, chờ maintainer decision)
- **#12807** MariaDB backend với keyword recall (opt-in, cho deployment đã chuẩn hóa MariaDB)
- **#12316** SimpleX messaging + voice notes + encrypted calls
- **#12442** Matrix channel owner notice cho turned-away sender (opt-in `owner_user_id`)

## 💬 Phản hồi người dùng

Từ PR description + issue:
- Cần editor fallback khi `vi` không có (#12890): Unix quickstart giờ thử `nano` nếu `vi` missing
- SOP list không show parse error → khó debug (#13601): fixed
- Browser probe không report timeout rõ → user nghĩ CLI chưa cài (#13600): fixed
- Daemon stderr log không rõ nguồn gốc khi restart với `--verbose` khác nhau (#13598): đang fix, name log file trong stderr message

## 📋 Backlog & Roadmap

### Core infrastructure (high priority)
1. **Session coordinator** (#12967) + **structured output** (#12999) → merge vào application trong #13084 (chưa mở)
2. **Sandbox policy canonical schema** (#7821) → foundation cho security enforcement
3. **MCP OAuth** (#12449) → mở khóa remote MCP ecosystem

### Memory backends (opt-in expansion)
- MariaDB (#12807) - chờ review
- Turso local (#12784) - chờ dependency policy decision

### Channel expansion
- SimpleX (#12316) - đang test voice notes + encrypted calls
- Matrix owner notice (#12442) - minor UX improvement

### Provider ecosystem
- 4 provider mới trong 2 ngày (AIGROW, Synap, Sidehop, TinyFish web_search) → pattern: community-driven, vendor có thể contribute minh bạch
- Gemini Files API (#13597) → cho phép upload file lớn resumable

### Security & identity
- Workspace identity file recovery (#13538 closed, có thể reopen nếu cần)
- OAuth 2.1 generic flow (#12449) → template cho future OAuth integration

**Nhịp độ**: Nhiều XL PR base infrastructure đang converge (session, structured output, sandbox), nhưng merge cẩn trọng. Provider ecosystem scale nhanh với low-risk PR.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo Phân tích PicoClaw - 2026-12-23

## 1. 🔍 Tóm tắt hôm nay

Không có hoạt động mới trong ngày 2026-12-23. Hoạt động gần nhất từ 2026-12-22, tập trung vào bảo trì: 2 PRs sửa bugs kỹ thuật (concurrent writes, UTF-8 handling) và thảo luận về fork cộng đồng do repo chính thiếu maintain.

## 2. 📦 Releases

Không có releases.

## 3. 📊 Tiến độ dự án

**Pull Requests:**

- **#3491** - Fix race condition khi ghi file đồng thời. macOS test expose bug: 2 goroutines thấy cùng timestamp → file collision. Status: stale (chưa merge sau 10 ngày)
- **#3490** - Fix skill description truncate sai. Đếm bytes thay vì runes → cắt giữa UTF-8 character. Chinese text 342 ký tự biến mất khỏi list. Status: stale

**Xu hướng:** 2 PRs cùng tác giả (@hyofeng), cùng ngày, cùng bị stale. Maintainer không review. Confirm vấn đề từ #3417.

## 4. 💬 Điểm nổi bật cộng đồng

**#3417 - Fork notice** (9 bình luận):
- @afjcjsbx tạo fork chủ động maintain: `afjcjsbx/picoclaw`
- Lý do: repo gốc unmaintained, cộng đồng vẫn cần
- 9 bình luận cho thấy người dùng quan tâm đến tương lai project

**#3484 - AI/ML API integration** (5 bình luận):
- Team từ aimlapi.com (400k users, 10k+ models) đề xuất thêm provider
- Request: thêm vào danh sách OpenAI-compatible providers
- Có follow-up discussion

## 5. 🐛 Ổn định & Bugs

**Concurrency (#3491):**
- Race condition trong fileutil
- Impact: write failures với `file exists` error
- Root cause: timestamp collision giữa goroutines
- Fix: thêm randomness vào temp filename

**Internationalization (#3490):**
- Byte-based truncation break UTF-8
- Impact: skill descriptions mất, đặc biệt với Chinese/multi-byte chars
- Fix: đếm runes thay vì bytes, giới hạn 1024 characters

**Trạng thái:** Cả 2 fix đã có code nhưng không được merge. Stale tag sau 10 ngày.

## 6. ✨ Yêu cầu tính năng

**AI/ML API provider (#3484):**
- Thêm aimlapi.com vào danh sách providers
- Lợi ích: access 10k+ models qua 1 API key
- MCP tools support
- OpenAI-compatible interface

## 7. 👥 Phản hồi người dùng

**Frustration với maintenance:**
- Issue #3417 phản ánh lo ngại: repo không còn được maintain
- Contributor tạo fork riêng thay vì đợi upstream
- PRs quan trọng (bug fixes) bị ignore 10+ ngày

**Practical problems:**
- Concurrent write failures ảnh hưởng production use
- I18n bugs block non-English users

## 8. 🗺️ Backlog & Roadmap

Không có roadmap chính thức. Dựa trên activities:

**Immediate backlog:**
- Review và merge #3491, #3490 (bug fixes sẵn code)
- Phản hồi #3484 (partnership opportunity)
- Quyết định về #3417 (fork vs revive maintenance)

**Concern:** Maintainer absence → cộng đồng tự tổ chức (fork). Nếu tiếp tục, users sẽ migrate sang fork active.

---

**Kết luận:** Project trong trạng thái limbo. Code quality issues có fix nhưng không merge. Cộng đồng bắt đầu tìm alternatives. Cần maintainer action khẩn cấp hoặc chuyển ownership.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 2026-12-23

## 🎯 Tóm tắt hôm nay

Chuẩn bị release v2026.12.0-beta.1 với 54 PRs từ v2026.11.0. Tập trung fix bugs trước khi ship: regex backtracking exponential (#4726), race condition trong cleanup (#4723), conflict merge package.json (#4732). Bump runtime versions lên latest (Claude Code 2.1.352, Codex 0.179.0).

## 📦 Releases

Không có release shipped. PR #4730 đang mở cho v2026.12.0-beta.1 - đây là snapshot của 54 PRs trên `main` + 2 PRs từ `channels` branch.

## 🚀 Tiến độ dự án

**PRs merged hôm nay:**

- **#4726** - Fix ReDoS trong harness-tag regex. Regex có nhiều cách match cùng whitespace → backtrack exponential. 148 ký tự = 59s. Đã fix bằng atomic group.
- **#4727** - Bump 4 agent runtimes: Claude Code 2.1.321→2.1.352, Codex 0.179.0, OpenCode 1.19.6, Cursor SDK 1.6.1. Claude Code fix resumed sessions + compaction + MCP servers. Codex default model giờ là `gpt-6.2-sol`.
- **#4733** - Revert lại default model của Codex. Không force `gpt-6.2-sol` nữa, để Codex tự chọn như trước v2026.11.0.
- **#4723** - Fix race trong cleanup old login homes. Process exit giữa chừng list → crash khi đọc start time. Giờ skip process không còn tồn tại.
- **#4524** - Merge bump Claude Code 2.1.330 + Agent SDK 0.3.330 (trùng với #4727 nhưng version cũ hơn).

**PRs đang mở:**

- **#4732** - Fix `/update-nanoclaw` stop ở package.json conflict. Merge by key thay vì fail. Conflict xảy ra khi setup add dependency mà main đã bump lines xung quanh.
- **#4728** - Memory hook vượt 10K cap của Claude Code → bị replace bằng `<persisted-output>` pointer. Giảm budget xuống 9K. Thêm watchdog log context size.
- **#4724** - Update skill hỏi thông tin không có trong `prepare` output (commit list, `changedFiles`). Fix: chỉ show `phase`, `actions`, give git log command.
- **#4730** - Release PR cho beta.1. 54 PRs trên main, 2 trên channels.

**Dependabot backlog:**

- 5 PRs bump dependencies (eslint 10.16.0, cron-parser 5.10.7, @anthropic-ai/sdk 1.18.0, etc). Chưa merge.

## 🐛 Ổn định & Bugs

**Fixed:**

- **ReDoS trong agent-runner** (#4726) - Exponential backtracking với crafted model output. Nghiêm trọng: 148 chars = 59s.
- **Race condition cleanup** (#4723) - Process exit mid-listing → crash.
- **Model default cho Codex** (#4733) - Revert lại để Codex tự chọn, không force gpt-6.2-sol.

**Đang fix:**

- **Package.json conflict khi update** (#4731, #4732) - User update từ v2026.11.0 → main bị stop. Setup add deps (`@onecli-sh/sdk`, channel adapter) mà main đã move lines → conflict. PR #4732 merge by key thay vì fail.
- **Memory hook vượt cap** (#4728) - Budget 16K nhưng cap là 10K → Claude Code replace output. Fix: giảm budget xuống 9K, thêm watchdog.
- **Message drop khi agent refuse** (#4720, CLOSED) - Message đến khi agent đang answer bị push vào running query, mark completed luôn. Nếu turn đó end ở safeguard refusal, message bị mất.

**Open issues:**

- **Builder workflow docs sai** (#4706) - Docs hứa source changes mà container không apply được. Handoff tool đã removed. Package install chỉ apply cho requesting group.
- **Gateway 403 Cloudflare bot block** (#4729) - OneCLI gateway bị Cloudflare block. Same URL work từ browser. Inject browser User-Agent vẫn bị block.

## 🎯 Backlog & Roadmap

Beta 1 sắp ship với 54 PRs. Focus: stability fixes trước release.

**Priorities:**

1. Merge #4732 (package.json conflict fix) - block update path.
2. Merge #4728 (memory cap) - block resumed sessions.
3. Close dependabot PRs hoặc batch merge.
4. Ship beta.1.

**Channels branch:** 2 user-facing PRs chưa merge vào main (WhatsApp media #3113).

## 💬 Phản hồi người dùng

- **#4731** - User @glifocat report update fail từ v2026.11.0. Đã có fix PR.
- **#4729** - User @ocomay report gateway 403 với Cloudflare. Chưa có workaround.
- **#4720** - User @glifocat report message drop. Bug confirmed, closed (likely fixed).

Không có reactions hoặc comments nhiều. Activity chủ yếu từ maintainers.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# Báo cáo NullClaw - 23/12/2026

## 1. Tóm tắt hôm nay

PR #1091 đóng sau 7 tuần chờ. Thêm Keenable provider cho web_search, không cần API key khi dùng endpoint public. Không issue mới, không release, hoạt động tối thiểu.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**PR đóng:**
- **#1091 - Keenable web_search provider** (đóng 22/12)
  - Tích hợp `keenable.zig` vào `src/tools/web_search_providers/`
  - Hai chế độ: public endpoint (free, không key) và authenticated (`KEENABLE_API_KEY`)
  - Merge sau 7 tuần → review chậm hoặc chờ điều kiện khác

**Xu hướng:**
- Mở rộng provider cho web search, tăng lựa chọn không tốn phí
- Viết bằng Zig → project dùng Zig làm ngôn ngữ chính
- Không PR/issue mới trong 24h → giai đoạn ổn định hoặc vắng contributor

## 4. Điểm nổi bật cộng đồng

Không tương tác trong 24h. PR #1091 không có upvote, không comment gần đây.

## 5. Ổn định & Bugs

Không bug report mới. Không issue kỹ thuật đang xử lý.

## 6. Yêu cầu tính năng

Không feature request mới trong 24h.

## 7. Phản hồi người dùng

Không feedback mới. Cộng đồng im lặng hoặc hoạt động ngoài GitHub.

## 8. Backlog & Roadmap

Không thông tin roadmap từ dữ liệu. PR backlog cũ được dọn (1091 đóng). Cần check issue tracker hoặc discussion để biết kế hoạch tiếp.

---

**Kết luận:** Ngày rất yên tĩnh. Chỉ PR cũ đóng. Dự án có vẻ ổn định, thiếu động lực cộng đồng ngắn hạn hoặc đang chờ milestone lớn.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>Qwen-Paw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# Báo cáo QwenPaw 2026-12-23

## 🎯 Tóm tắt hôm nay

Ngày làm việc cường độ cao: 50 PR mở/đóng, 18 issue hoạt động. Trọng tâm: sửa lỗi MCP client (elicitation/MRTR), cứng hóa plugin lifecycle, tích hợp voice chat full-duplex + unified chat với run recovery. Bug nghiêm trọng: relay WSS 503 sau auth thành công, file path chứa ký tự đặc biệt gây 404.

## 📦 Releases

Không có release chính thức. Nhiều PR hướng tới 2.3.2 hoặc 2.4.0.

## 🚀 Tiến độ dự án

**Tích hợp MCP mạnh mẽ:**
- #9441: trả lời elicitation request qua approval UI (fix #9439 - server như `dsh-cua-mcp` giờ hoạt động)
- #9440: hỗ trợ MRTR (multi-round tool request) theo spec 2026-07-28
- #9422: đợi client kết nối, báo lỗi startup rõ ràng (fix #9410 - không còn 503 im lặng)

**Console UI nâng cấp:**
- #9425 (XXL): unified chat với run recovery, per-chat tool isolation - chat không bị mất state khi switch agent
- #9417 (XXL): voice chat full-duplex, agent handoff giữa chừng cuộc gọi
- #9165 (XXL): switch QwenPaw ↔ Codex trong 1 chat

**Hardening:**
- #9397 (XXL): frontend plugin lifecycle + cross-tab install không conflict
- #9179: scanner bắt prompt injection ngụy trang (invisible char, remote payload)
- #9380: document pip≥26.2.2 trước khi cài editable, error message có lệnh upgrade

**Bugs nghiêm trọng:**
- #9381: file path có `#`, `?`, `%20` → 404 preview/attachment sai
- #9386: cancel caller → fork response bị mất dù request còn chạy
- #9362 + #9327 + #9366: relay WSS 503 sau DPoP verify (node offline mãi) - #9427 đang fix origin check

**Workflow:**
- #9388: Mission worker dùng worktree riêng, không switch branch lung tung
- #9433: CLI prune expired tool results offline
- #9434: auto prune tool_results theo retention (không cần đợi agent.close())

**UX nhỏ:**
- #9428: nhớ Loop mode cho chat mới
- #9429 + #9436: sort skill pool theo name/last updated
- #8628: metadata cho model fallback (biết model nào thực sự trả lời)

## 🔥 Điểm nổi bật cộng đồng

**#9401** (5 💬): feedback deployment đậm đặc - 21 lỗi platform + 5 câu hỏi docs, yêu cầu triage thành sub-issue. Nội dung:
- base64 image trong history không compact được (#9295)
- audio attachment tương tự
- MCP/plugin lifecycle race

**#9410** (4 💬): MCP GitHub server "inactive" mãi dù đã lưu - #9422 fix.

**#9366** (5 💬, 👍1): "Add to phone" QR flow 403 "Invalid request origin" khi embed từ Platform - #9427 fix origin check.

**#9362** (4 💬, 👍3): relay WSS 503 loop sau auth - duplicate #9327, cả 2 đang chờ #9427.

**#9056** (6 💬): phàn nàn NAS ngày càng lag, nghi do tính năng ăn RAM.

## 🐛 Ổn định & Bugs

**Critical:**
- Relay WSS auth thành công nhưng handshake 503: #9362, #9327, #9366 → PR #9427 đang review
- File upload có special char → 404: #9381 mở, chờ merge
- MCP elicitation/MRTR chưa hỗ trợ: #9439, #9440 → PR #9441 (elicitation) mở

**Moderate:**
- Plugin dependency mất sau container rebuild: #9283
- Context compaction không ăn base64 image: #9295 → đang thảo luận trong #9401
- Windows long path → plugin lease fail: #9431 → PR #9432 mở
- Mission worker switch branch sai: #9359 → PR #9388 fix

**UX:**
- Skill frontmatter lỗi → description trống: #9438 đóng (review later)
- Creator image API key không clear được: #9435, #9437 đóng (review later)
- Conversation model bị block khi provider disable: #9377 → PR #9389 thêm `/model inherit`

## ✨ Yêu cầu tính năng

- #8071 (22 💬): plugin theme extension point - override semantic token
- #9341 (4 💬): inject per-turn context vào shell subprocess env
- #9361 (4 💬): gate + budget cho auto memory recall (skip query ngắn, limit token inject)
- #8472 (XXL): reranker model center + multi-query precision test

## 💬 Phản hồi người dùng

**Tích cực:**
- Voice chat full-duplex (#9417) + unified chat (#9425) là bước tiến lớn
- MCP fix (#9441, #9440) khiến ecosystem server tương thích rộng hơn

**Tiêu cực:**
- Performance trên NAS xuống (#9056)
- Relay mobile flow hỏng nghiêm trọng (#9362 👍3)
- MCP GitHub inactive mystery (#9410) gây frustration

**Thực tế:**
- Multi-agent deployment feedback (#9401) chứng tỏ người dùng enterprise xài nhiều, gặp nhiều edge case

## 🗓️ Backlog & Roadmap

**Gần:**
- 2.3.2: relay fix (#9427), file path (#9381), plugin lifecycle (#9397)
- MCP MRTR (#9440), elicitation (#9441) → khả năng cao 2.3.2 hoặc 2.4.0
- Unified chat (#9425) + voice (#9417): feature lớn, có thể 2.4.0

**Xa:**
- PowerContext v1.6.2 (#8376) - đang XXL review
- QwenPaw ↔ Codex switch (#9165) - draft lớn
- Reranker model center (#8472) - under review lâu

**Chưa rõ timeline:**
- Plugin theme extension (#8071) - 2 tháng không động
- Session broken after provider switch (#7966) - 3 tháng im ắng
- NAS performance (#9056) - chưa có hướng fix cụ thể

---

**Insight:** Team đang sprint cứng lỗi critical (relay, MCP) + 2 feature lớn (unified chat, voice). PR size XXL nhiều → merge chậm, nhưng scope rõ ràng. Community feedback chi tiết (#9401) chứng tỏ production usage tăng mạnh.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*