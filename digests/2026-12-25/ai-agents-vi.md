# Bản tin Hệ sinh thái Hermes Agent 2026-12-25

> Issues: 336 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-25 02:00 UTC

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

# Báo cáo Hermes Agent - 2026-12-25

## 📊 Tóm tắt hôm nay

Release v1.1.1 vừa ship (24/12), fix mobile sign-in + tổng hợp 45 PRs từ v1.1.0. Cộng đồng report nhiều bug về profile switching, context compression, MCP server stability. Team đang tập trung sửa memory leak, gateway bottleneck và desktop UX issues.

---

## 🚀 Releases

### v1.1.1 (24/12/2026)
- **Patch release**: fix iOS/Android login lỗi với v1.1.0 gateway
- Tích hợp 45 PRs: desktop apps (macOS/Windows/Linux), CLI, Docker, Cloud
- Support đa nền tảng: DMG, MSIX, AppImage
- Notes đầy đủ delay đến v1.2.0

### Canary builds
- 2 canary builds: `canary.20261224T205128Z-v1.1.1` và `canary.20261224T064601Z-v1.1.0`
- Test builds cho early adopters

---

## 🔧 Tiến độ dự án

### PRs nổi bật đang review

**Stability & Core**
- #160617: Z.AI safety stops + context window handling (stream không bị cắt nửa chừng)
- #175712: Git proxy config cho update checks (fix probe failures)
- #176111: Skip idle room preparation work (perf fix)

**Desktop UX**
- #176096: Review dialog cho `/memory pending` với diff UI
- #176112: Account permission controls per-agent
- #174499: `inject_message` ẩn plugin notices

**Features**
- #158068: mTLS support (client certificates cho enterprise endpoints)
- #161166: Compression dùng session model thay vì hardcoded
- #175365: Named provider accounts + delegation routing

### Technical debt cleanup
- #171156: Cache argparse translations (CLI startup speed)
- #147380: Honor `TMPDIR` / `terminal.temp_dir` properly

---

## 🔥 Điểm nổi bật cộng đồng

**Top issues by engagement** (>5 comments):

1. **#174894** (11💬, P1): Secondary profile plugin import fail - `PluginHost._env()` drop PM site-packages
2. **#144495** (10💬): Background jobs skip systemd scope → memory throttle stall gateway
3. **#164734** (9💬): iPad Pro 12.9" freeze sau 30-80s (0x8BADF00D watchdog)
4. **#148531** (8💬): Owner-backfill 409 "Exclusive maintenance refused" on boot (split topology)
5. **#98488** (8💬): A2A turns fallthrough CLI approval panel → block 300s

**Pain points**:
- Multi-profile setups unstable (session conflicts, plugin isolation, volume mounts)
- Gateway performance degrade với large state.db
- Mobile app stability trên iOS beta

---

## 🐛 Ổn định & Bugs

### Critical (P1)
- **#174894**: Secondary profile không import dependencies → 502 (ModuleNotFoundError: ruamel)
- **#164734**: Mobile iOS freeze + 0x8BADF00D kill

### High-priority (P2)
**Gateway/Sessions**
- #144495: Background terminal jobs bypass systemd scope → memory throttle
- #175447: v1.0.8 upgrade build message index → block writers for minutes
- #176036: Message sent during `/stop` or `/new` finishing bị lost

**Desktop**
- #161134: Todo list disappear khi parent turn end (delegated children còn chạy)
- #175877: "Change working directory" fail với existing workspace chat
- #145299: Reasoning effort không persist across chats

**MCP/Tools**
- #159490: Telegram adapter timeout cycle (20s timeout → 32s flood control)
- #161114: Stdio MCP server parked không re-read `command`/`args` after fix

**Context/Compression**
- #169434: Compaction duplicate user turns as new rows (image messages)
- #159970: `/title` after compression stick DB nhưng TUI revert "untitled"

### Medium (P3)
- #77216: `kanban_attach` không có local-path option → risk silent truncation
- #151423: macOS Desktop lose remote OIDC login after renewal during sleep

---

## 💡 Yêu cầu tính năng

### In progress (PRs open)
- **Account management** (#176112): Per-agent permission controls
- **Auxiliary tasks** (#161166): Use session model cho compression
- **Named accounts** (#175365): Provider account routing cho delegation
- **Project automation** (#176110): `project-keeper` skill (auto-create Projects)
- **MCP improvements** (#154761): Login survive outage thay vì force re-login

### Requested (issues)
- #174635: Desktop Ctrl+K palette show all keybinds + shortcuts
- #175943: Python SDK HTTP request hook (OpenCode `http.request` parity)

---

## 👥 Phản hồi người dùng

**Positive**:
- Release cadence tốt (patch trong 24h)
- Multi-platform support comprehensive

**Pain points**:
- **Multi-profile users**: conflict, isolation, performance issues dominant pain
- **Large deployments**: state.db locking, gateway memory throttle
- **Mobile**: stability chưa production-ready (iPad freeze, sign-in issues)
- **Windows/ZFS edge cases**: path handling, filesystem compatibility

**Workflow blockers**:
- Background terminal jobs lose DISPLAY/XAUTHORITY (#150076)
- MCP server config changes require process restart (#161114)
- Session actions menu missing với duplicate gateway registrations (#166869)

---

## 📋 Backlog & Roadmap

**Immediate (v1.2.0 track)**:
- Stability fixes: profile isolation, gateway memory, compression edge cases
- Desktop UX: keybind discoverability, session management
- Mobile: iOS stability investigation

**Mid-term (inferred từ PRs)**:
- Full mTLS support rollout
- Auxiliary task model routing
- MCP server lifecycle improvements
- Project automation (skills parity)

**Technical debt**:
- CLI startup performance (caching, lazy imports)
- Context compression duplicate prevention
- Git operations safety/compatibility

**Compatibility watch**:
- Breaking changes to `_desktop_launch_options()` (#125852)
- OpenRouter xAI `:online` tool conflicts (#76481)

---

## 🎯 Xu hướng

1. **Multi-profile stability** là top priority (6/10 high-comment issues)
2. **Performance** cho large deployments (state.db index, gateway memory)
3. **Mobile parity** với desktop chưa đạt
4. **Developer features** (mTLS, MCP, SDK hooks) ship steady
5. **Desktop UX polish** (keybinds, session management, todo list persistence)

---

## So sánh hệ sinh thái chéo

# Báo cáo So sánh Hệ sinh thái AI Agent - 2026-12-25

## 🌐 Tổng quan hệ sinh thái

Hệ sinh thái AI agent đang chín. 8 dự án active, focus khác nhau:

**Stability wave**: 5/8 dự án ship stability fixes ngày hôm nay. Hermes, OpenClaw, NanoBot, NanoClaw, QwenPaw merge bug fixes liên quan context/session/state. Production pain points surface.

**Security hardening**: Zeroclaw (8 PRs validation), NanoClaw (5 PRs symlink escape) chạy security sweep. Pattern: input validation, filesystem boundary, privilege scope.

**Desktop/mobile push**: Hermes v1.1.1 patch mobile sign-in. NanoBot merge desktop monorepo. QwenPaw fix desktop plugin detection. Multi-platform parity race.

**Low-activity**: PicoClaw, NullClaw, IronClaw minimal/zero activity. Maintenance mode or dead.

## 📊 Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Velocity | Community | Focus |
|-------|--------|-----|----------|----------|-----------|-------|
| **Hermes Agent** | 336 | 500 | 3 | 🔥🔥🔥 High | 🌟🌟🌟 Active | Stability, Multi-profile, Mobile |
| **OpenClaw** | 175 | 500 | 2 | 🔥🔥🔥 High | 🌟🌟 Medium | Message delivery, State durability |
| **NanoBot** | 15 | 19 | 0 | 🔥🔥🔥 High (19 PRs/day) | 🌟🌟 Medium | WebUI polish, Delegation, Perf |
| **Zeroclaw** | 5 | 50 | 0 | 🔥🔥 Medium | 🌟 Low | Security, Schema compat, Channels |
| **NanoClaw** | 5 | 15 | 0 | 🔥🔥 Medium | 🌟 Internal-only | Hardening, Timezone, Memory |
| **QwenPaw** | 12 | 50 | 0 | 🔥🔥🔥 High (15 merged) | 🌟🌟 Medium | Console bugs, MCP UI, Voice |
| **PicoClaw** | 2 | 2 | 0 | ❄️ Dead | ❌ None | — |
| **NullClaw** | 0 | 1 | 0 | ❄️ Minimal | ❌ None | Maintenance |
| **IronClaw** | 0 | 0 | 0 | ❄️ Dead | ❌ None | — |

## 🎯 Vị thế Hermes Agent

**Leader trong production maturity**:
- Duy nhất ship 3 releases (v1.1.1 patch trong 24h)
- Highest community engagement: top issue 11 comments, 5+ issues >8 comments
- Multi-platform coverage đầy đủ (iOS/Android/macOS/Windows/Linux/Docker/Cloud)
- MCP server ecosystem mature (Telegram, stdio, lifecycle handling)

**Pain point lớn nhất**: Multi-profile stability. 6/10 high-comment issues về profile switching, session conflicts, volume mounts. Gateway memory throttle với large state.db. Desktop/mobile chưa feature parity.

**Technical debt**: Context compression edge cases, background job systemd scope, iOS watchdog freeze.

**Position**: Production-grade platform với edge case backlog. Community active report bugs. Velocity cao (45 PRs/release). Cần giải quyết multi-tenancy architecture issues.

## 🔧 Hướng kỹ thuật chung

**1. Session/state management** (5 dự án):
- Hermes: multi-profile isolation, gateway state.db locking
- OpenClaw: message delivery across restarts, WAL corruption
- NanoBot: context compaction O(n²) bottleneck
- NanoClaw: timezone per-session, memory tidy
- QwenPaw: mission worker isolation, transcript catalog orphans

**2. Input validation & security** (3 dự án):
- Zeroclaw: 8 PRs tool argument type checking, schema stripping conditionals
- NanoClaw: 5 PRs symlink escape hardening
- PicoClaw: command injection via model-controlled flags (unpatched)

**3. Desktop/mobile platform** (4 dự án):
- Hermes: v1.1.1 mobile sign-in patch
- OpenClaw: device sync, connection forms
- NanoBot: monorepo merge native apps
- QwenPaw: desktop plugin detection

**4. Provider compatibility** (3 dự án):
- Zeroclaw: Gemini schema conditionals strip, `oneOf`/`allOf` rewrite
- NullClaw: Gemini model retirement (6 tháng lỗi thời)
- Hermes: Z.AI safety stops, provider account delegation

**5. UI polish surge**:
- NanoBot: 5 WebUI PRs (mobile More button, search highlight, connection dot)
- OpenClaw: chat retry states, Android table columns
- QwenPaw: Console render bugs, MCP tab raw UI

## ⚡ Điểm khác biệt

### Chiến lược

**Hermes**: Platform play. Multi-channel (mobile/desktop/web), multi-profile, enterprise features (mTLS). Broad surface area → stability issues.

**OpenClaw**: Message-first. Scheduled announcements preserve media, delivery across outages. Telegram/Mattermost/WhatsApp integration deep.

**NanoBot**: Velocity king. 19 PRs merged single day. Monorepo consolidation. Focus: perf (O(n²) fix), delegation workflow, component gallery.

**Zeroclaw**: Security & compliance. Tool input validation sweep, schema compatibility layers, audit trails. Enterprise-grade controls (per-skill permissions proposal).

**QwenPaw**: Model catalog breadth. GLM-5.3/5.4 support. Voice chat full-duplex. Console UX iteration.

**Dead zone**: PicoClaw (command injection unpatched 10 days), NullClaw (1 maintenance PR), IronClaw (zero activity).

### Tính năng đặc trung

| Dự án | Killer feature | Gap |
|-------|---------------|-----|
| Hermes | Multi-profile, MCP ecosystem | Profile isolation unstable |
| OpenClaw | Message delivery guarantees | Mobile/desktop not feature-complete |
| NanoBot | Named agents, delegation workflow | Early stage (PRs open) |
| Zeroclaw | Per-skill security scope | Proposal only, not implemented |
| QwenPaw | Voice chat full-duplex | Console real-time progress lag |

### Cộng đồng

**Active contributors**:
- Hermes: 11-comment top issue, multi-platform users vocal
- OpenClaw: 20-comment Android notification UX proposal
- NanoBot: performance contributor @greitzcw-create detailed flame graph
- QwenPaw: 26-comment theme tokens thread

**Internal-only**:
- NanoClaw: zero external comments, all PRs from team
- Zeroclaw: 30 PRs from 3 contributors (sweep pattern)

**Dead**:
- PicoClaw: 0 reactions, security issue stale
- NullClaw: 0 comments on PR
- IronClaw: no data

## 👥 Mức độ trưởng thành cộng đồng

### Tier 1: Production communities
**Hermes Agent** 🌟🌟🌟🌟:
- Multi-platform users report edge cases
- Pain points well-documented (11 comments top issue)
- Canary builds early adopters
- Workflow blocker discussions (background jobs, MCP lifecycle)

**OpenClaw** 🌟🌟🌟:
- Cross-platform proposals (Android 20 comments)
- Multi-channel integration users (Telegram, WhatsApp, Mattermost)
- Kubernetes deployment feedback

### Tier 2: Developer communities
**NanoBot** 🌟🌟🌟:
- Performance contributors (flame graphs, profiling)
- Component gallery users
- Delegation workflow early adopters

**QwenPaw** 🌟🌟:
- Theme extension builders
- Voice chat testers
- MCP UI reporters

### Tier 3: Internal teams
**Zeroclaw** 🌟:
- Security sweep from 3 contributors
- No external engagement
- Enterprise use case implied (per-skill permissions, audit trails)

**NanoClaw** 🌟:
- Zero external activity
- Hardening wave coordinated (5 PRs same day)
- Closed-source vibes

### Tier 4: Maintenance/dead
**NullClaw** ⚠️:
- 1 maintenance PR, 0 community
- API provider parity only

**PicoClaw** ☠️:
- Security issue ignored 10 days
- Old PRs closed without merge
- Likely abandoned

**IronClaw** ☠️:
- Zero activity

## 🔮 Tín hiệu xu hướng

### 1. Multi-agent orchestration emerging
- NanoBot: named agents + delegation (#7508, #7573)
- Hermes: provider account routing (#175365)
- Pattern: hand-off between specialized agents, not monolithic

### 2. Security becomes table stakes
- Zeroclaw: input validation sweep (8 PRs)
- NanoClaw: filesystem boundary hardening (5 PRs)
- PicoClaw failure: command injection unpatched → community trust loss

### 3. Desktop/mobile parity race
- Hermes: v1.1.1 mobile patch
- NanoBot: monorepo native apps
- OpenClaw: device sync, connection forms
- Winners: seamless handoff across devices

### 4. Context/memory management critical
- Hermes: compression edge cases, context window handling
- NanoBot: O(n²) compaction bottleneck (25min CPU spin)
- NanoClaw: memory tidy under 10k/16k caps
- OpenClaw: transcript catalog orphans

Pattern: naive implementations hit walls at scale. Need incremental/streaming approaches.

### 5. Provider compatibility fragmentation
- Zeroclaw: Gemini schema rewrite (conditionals, oneOf/allOf)
- NullClaw: model retirement breaks CLI
- Hermes: Z.AI safety stops

LLM provider APIs diverge. Abstraction layers complex. Need compatibility test matrices.

### 6. Voice/multimodal next frontier
- QwenPaw: full-duplex voice chat (#9417)
- Hermes: reasoning effort persistence (#145299)
- Text-first UX patterns don't translate. New interaction models needed.

### 7. Dead projects won't recover
PicoClaw, IronClaw show abandonment signs:
- Security issues unpatched
- Old PRs closed without merge
- Zero community activity

No resurrection observed. Users migrate to active projects.

## 🎯 Kết luận chiến lược

**Hermes Agent**: Leader nhưng architectural debt surface. Multi-profile isolation, gateway scaling, mobile stability cần breakthrough. Community active report pain → feedback loop tốt. Nếu fix profile issues, consolidate lead.

**OpenClaw**: Message delivery focus unique. Cross-platform messaging users sticky. Needs desktop/mobile feature parity to compete full-stack.

**NanoBot**: Velocity impressive nhưng feature surface narrow. Delegation workflow promising nếu ship complete. Perf fix (O(n²)) shows profiling discipline.

**Zeroclaw**: Enterprise play. Security/compliance focus, audit trails, per-skill permissions. Low community visibility → possible internal/B2B product.

**QwenPaw**: Model breadth + voice pioneer. Console UX iteration shows care. Voice chat nếu ship stable, differentiation lớn.

**Dead zone**: PicoClaw, NullClaw, IronClaw not competitive. Users should migrate.

**Trend to watch**: Multi-agent orchestration. Hermes provider routing, NanoBot named agents, delegation workflows converge on same problem: specialized agents collaborate, not monolithic do-all. Whoever ships cleanest orchestration API wins next phase.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw 2026-12-25

## 🎯 Tóm tắt hôm nay

Phát hành 2 beta builds (2026.12.21-beta.3, 2026.12.20). Tập trung fix 3 lớp: message delivery (keep speech/attachments in scheduled announcements), stability (prevent WAL corruption during shutdown), UX (chat retry states, device sync, connection forms). Active PR count 30, issue backlog 175.

---

## 📦 Releases

### v2026.12.21-beta.3 (2026-12-24)
- **Shell approvals**: extended coverage to standalone assignments + arithmetic loops
- **Permission enforcement**: read-only requests survive Gateway restarts; work stops if operator loses access mid-run
- **Resume logic**: interrupted turns continue even during startup access-check phase

### v2026.12.20 (2026-12-24)  
Stable release. 171 commits, 156 PRs, 67 contributors. Full notes at [docs.openclaw.ai/releases/2026.12.20](https://docs.openclaw.ai/releases/2026.12.20).

---

## 🛠️ Tiến độ dự án

### High-priority merges (waiting on author)
- **#218181** (XL, P2 🦐): scheduled announcement loses speech + attachments when preferring final text → fix preserves them
- **#232337** (L, P2 🦐): replies wait out internet outage, resume auto → no manual "Try again"
- **#232177** (XL, P2 🦐): SQLite WAL corruption during Gateway shutdown → fix closes databases cleanly
- **#232130** (XL, P1 🦐): file save failures delete device copies → keep local copies, mark sync pending

### UI polish
- **#232094**: chat shows "Retry" over completed replies → fix dedupes states
- **#232422**: chat stops if device sleeps during folder copy → continue on reconnect
- **#232420**: Android table cuts off columns → show all when narrow
- **#232429**: held Enter/number keys answer prompts before read → ignore held keys

### Runtime fixes
- **#232313** (M, P2 🦐): chat starts extra turn per helper result after restart → dedupe trigger
- **#230939**: progress notes resend when user messages during tool call
- **#232405**: cron ignores destination's read-only setting
- **#231434**: long chat after /reset reads all history rows → skip pre-reset

---

## 🔥 Điểm nổi bật cộng đồng

### Top activity (by comments)
1. **#143387** (20 comments, 🦞): Android notification UX — session-aware alerts, source labels, cross-device suppression. Status: proposal only, no PR.
2. **#103067** (18 comments, 🦞): centralize chat-session naming, define subagent session lifetime. Closed.
3. **#182143** (13 comments, 🦞): memory search recomputes vec_distance_cosine per candidate (~1s/query on 650-vector index).

### User pain points
- **#231424** (4 comments, 🐚): Codex runtime uses 10× input tokens vs OpenClaw Default with large MCP catalog, no tool calls
- **#217545** (3 comments, 🦪): iPhone Safari still offers "AutoFill Contact" in composer after fix attempt
- **#209562** (3 comments, 🦐): Windows Companion shows "Question expired" without question text; web view missing same prompts

---

## 🐛 Ổn định & Bugs

### Critical
- **Data loss**: #232177 (WAL writes during shutdown), #231708 (channel re-add fails to start)
- **Session state**: #232079 (empty message delivered when NO_REPLY stripped), #221834 (claude-cli resets on WhatsApp ↔ agent switches)
- **Delivery**: #218181 (announcements lose media), #210096 (DM requester-mismatch blocks steering)

### High-volume regression
- **#223154** (🦞, 2026.12.11): Mattermost automation uses archived channel session instead of active group session

### Infrastructure
- **#231145/230160**: Kubernetes recipe upgrades crash on cache permission → PR #232418 adds volume ownership fix

---

## 💡 Yêu cầu tính năng

### Message & delivery
- **#216628** (🦞): A2A outbound returns task id, peer reply never reaches sender → request bidirectional message exchange
- **#188761** (🦞): changing default model breaks inherited-model automations → request preflight compatibility check

### UI/UX
- **#219265** (🦞): Control UI: show ask_user Q&A as conversation, not tool metadata
- **#218751** (🦞): fold reasoning/tool calls for non-OpenAI models without hiding replies
- **#180298** (🦐): make photo/video upload discoverable in composer menu

### Storage & state
- **#232254** (🦞): reduce PostgreSQL WAL from shared-state lease renewals → versioned admission proposal
- **#187995** (🦞): trajectory_runtime_events deleted by CASCADE, no archive (transcripts have one)

---

## 👥 Phản hồi người dùng

### Positives
- Sandbox browser watch (#227684): operators can observe agent browser activity from Desktop
- Reef invite links (#230902): UX simpler than code exchange + commands

### Friction
- **Package management**: #222892 (doctor reports missing package when plugin lacks channelConfigs), #231094 (npx setup doesn't make `openclaw` available in Windows terminals)
- **Multi-device sync**: #232130 (file save failures delete device copies), #232422 (folder copy interrupted → chat stops)
- **Scheduled jobs**: #218328 (cron waits for one account's multi-day rate-limit reset, skips available accounts)

---

## 📋 Backlog & Roadmap

### Planned (parked)
- **#173605** (🌊): move Skill Workshop to bundled plugin
- **#44302** (3 comments, 🐚): optional webchat-to-channel mirroring (3.2–3.11 behavior was accidental)

### Investigation needed
- **#195680** (🐚): Anthropic contextPruning cache-ttl rewrites whole cached history per clearing step
- **#222631** (🐚): load first chat page fast, full read without 1000-record upfront cost
- **#181687** (🦪): Gateway RSS grows; prepared-model-catalog worker heap never shrinks, worker count creeps 8→18

### Flaky tests
- **#187490**, **#178898**, **#172218**, **#170803**: release validation flakes → require fix on main

---

**Tổng kết**: Release cadence tốt (2 builds/ngày). Tập trung đúng hướng: message delivery correctness, state durability, restart safety. UI polish nhiều PR nhỏ → user-reported friction. Cần giải quyết: multi-account rate-limit logic, Codex token bloat, stale state after restart.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot ngày 2026-12-25

## 1. Tóm tắt hôm nay

Ngày làm việc cường độ cao với **19 PR** (15 merged, 4 open) và **15 issue** (10 closed, 5 open). Trọng tâm: sửa lỗi WebUI, tối ưu performance (giải quyết bottleneck O(n²)), hợp nhất desktop app vào monorepo, và bổ sung tính năng delegation workflow cho sub-agent.

---

## 2. Releases

Không có release chính thức. Nhiều PR merged ngày hôm nay sẽ vào bản tiếp theo.

---

## 3. Tiến độ dự án

### Performance & Core
- **#7587** [OPEN, P2]: Fix bottleneck O(n²) trong context compaction - một worker thread chạy 25+ phút ở 100% CPU khi chat vượt token budget. Giải pháp: đếm token prefix một lần thay vì đếm lại cho mỗi candidate bị reject.
- **#7582** [MERGED, P0]: Giữ lịch sử Dream job qua gateway restart - trước đây mỗi lần restart xóa hết run history và status.

### Desktop & Infra
- **#7550** [MERGED]: Hợp nhất native macOS/Windows/Linux desktop apps từ repo riêng vào monorepo chính → contributor dễ test cả UI + native host trong cùng PR.
- **#7588** [OPEN]: macOS installer thêm paw trail animation chỉ hướng kéo app vào Applications.

### WebUI Polish
- **#7566** [MERGED, P2]: Sửa mobile More button (⋯) - highlight không căn giữa và còn hiển thị khi menu đã mở.
- **#7565** [MERGED, P2]: Connection dot màu xám trong light mode dù đã connected - do `text-muted-foreground` override status color.
- **#7576** [MERGED, P2]: Search result highlight kéo dài full-width → đổi thành indicator trong message column.
- **#7569** [MERGED, P2]: Remote connections view hiển thị active dot ở More button nhưng không có menu item nào checked.
- **#7580** [OPEN]: Render markdown image với `sandbox:` prefix - hiện tại bị drop bởi gateway signature check.

### Agent & Delegation
- **#7508** [OPEN, P2]: Named agents - cho phép delegate task sang agent khác qua tên thay vì phải tạo chat riêng. Mỗi agent có instruction, project, model preset riêng.
- **#7573** [MERGED, P2]: Sub-agent có thể pause giữa run để đợi user reply - ví dụ hỏi thêm budget khi tìm sản phẩm vượt giá.
- **#7577** [MERGED, P1]: Prompt update khuyến khích agent follow-through trong scope đã được authorize, nhưng phân biệt "hỏi ý kiến" vs "được phép hành động".

### Testing & CI
- **#7570** [MERGED, P2]: Consolidate tests - giảm CI wall-clock bằng gộp các test file nhỏ, giảm overhead import/setup. Tổng 731 test files được audit.
- **#7586** [OPEN, P2]: Xóa các zero-value assertion vô nghĩa (kiểm tra symbol không tồn tại) khỏi test suites.
- **#7571** [MERGED]: Sửa flaky browser test - wait for Markdown render trước khi check quote selection position.

### Component Gallery
- **#7583** [MERGED, P2]: Redesign component gallery + thêm GitHub Pages auto-deploy, xóa stale previews.
- **#7585** [OPEN, P2]: Lowercase "nanobot" trong gallery tab title cho nhất quán brand.

### Security & CLI
- **#7584** [MERGED, P2]: PowerShell Format-Table, Format-List bị block nhầm vì deny pattern `format` (dành cho disk format command) - sửa bằng word boundary `\bformat\b`.

### Mobile (WIP)
- **#7562** [OPEN, WIP]: Native Kotlin + Jetpack Compose Android client - draft stacked trên mobile LAN pairing feature.

---

## 4. Điểm nổi bật cộng đồng

- **#7578** [OPEN, 6 comments]: Compaction quadratic scan - contributor @greitzcw-create report chi tiết với flame graph, htop screenshot. Team đã fix trong #7587.
- **#7554** [OPEN]: Provider team @zoe-ateve đề xuất tích hợp Ateve search API (OpenAI-compatible) vào `SEARCH_PROVIDER_OPTIONS`.
- **#7574** [CLOSED, 1 comment]: Protoface team request setup shortcut cho text models của họ - nhưng closed ngay, chưa rõ lý do.

---

## 5. Ổn định & Bugs

### Đã sửa hôm nay
- Context compaction CPU spin (#7578 → #7587)
- Dream job history loss on restart (#7100 → #7582)
- Mobile WebUI highlight issues (#7556 → #7566)
- Light mode connection dot (#7563 → #7565)
- Search result outline (#7564 → #7576)
- PowerShell display cmdlet block (#7584)
- More menu active dot (#7568 → #7569)

### Đang xử lý
- **#7591** [NEW]: Cron job reuse creator turn's `model_options` và overwrite chat effort setting - vừa được report, chưa có PR.
- **#7579** [OPEN]: Local trigger report "No final reply from model" khi check thành công và không cần reply - behavior không đúng.
- **#7575** (#7580): Sandbox-prefixed images bị drop.
- **#7572** [OPEN]: Duplicate spinner trong subagent panel (title + Stop button).
- **#7567** [OPEN]: WebUI không smooth-scroll theo streaming reply sau khi click down arrow.

---

## 6. Yêu cầu tính năng

- **#7589** [OPEN]: Support `?q=` URL param cho Firefox 149 AI sidebar integration.
- **#7581** [OPEN]: Highlight matching text khi jump tới search result (follow-up sau #7576).
- Named agents (#7508) - framework cho multi-agent collaboration.
- Ateve provider integration (#7554).

---

## 7. Phản hồi người dùng

- Hài lòng với performance fix (#7587) - giải quyết bottleneck nghiêm trọng.
- WebUI polish PRs nhận được review nhanh và merge trong ngày - cho thấy team ưu tiên UX.
- Delegation workflow (#7573) đáp ứng use case thực tế (shopping assistant cần hỏi budget).

---

## 8. Backlog & Roadmap

**Ưu tiên cao (P0-P1)**:
- Merge #7587 (perf fix)
- Xử lý #7591 (cron model_options bug)
- Merge #7577 (agent follow-through)

**Medium (P2)**:
- Hoàn thiện named agents (#7508)
- Native Android client (#7562)
- Delegation pause/resume workflow (#7573)
- Component gallery polish (#7585, #7586)

**Low priority / Enhancements**:
- Search result text highlight (#7581)
- Smooth scroll streaming (#7567)
- Firefox sidebar integration (#7589)
- Provider integrations (Ateve, Protoface)

---

**Nhận xét**: Dự án maintain tốc độ cao với 15 PR merged trong ngày. Cân bằng giữa polish (WebUI UX), stability (bug fixes, perf), và new features (delegation, named agents). Desktop monorepo merge là bước quan trọng cho dev workflow.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo Zeroclaw 2026-12-25

## Tóm tắt hôm nay

5 issues mới/cập nhật, 50 PRs (30 hiển thị). Tập trung vào security hardening (tool input validation, schema compatibility), channel stability (Lark attachments, Telegram parsing, ACP cutover), và infrastructure (Goal mode accounting, memory export, audit trails).

## Releases

Không có releases.

## Tiến độ dự án

### Security & Input Validation (ưu tiên cao)

**#5775** [OPEN, P2, high-risk]: Per-skill `allow_scripts`/`allowed_commands`. Hiện tại global → một skill Python cần quyền thì mọi skill có quyền. Đề xuất scope theo skill.

**#13613**: Sanitize deserialized `UntrustedIntent` - strip control chars, normalize whitespace, limit 200 chars, reject blank.

**Tool argument type checking** (nhiều PRs size:XS):
- #13684: `git_forge pull.create` reject non-bool `draft`
- #13682: `jira create_ticket` reject malformed `labels` (string/object thay vì array)
- #13681: `pushover` reject non-integer `priority`
- #13680: `git stash` reject non-string `paths`, non-integer `index`
- #13679: `http_request` reject non-string `body` (model thường gửi object JSON thay vì serialized string)
- #13677: `cron_add` treat `null` optional fields as omitted

Pattern: tools đang dùng `.as_str()/.as_i64()` → `None` cho wrong type → argument bị drop âm thầm. Fix: reject sớm với error message.

### Schema Compatibility

**#13624** [size:L]: Strip JSON Schema conditional keywords (`if/then/else`, `dependentRequired/Schemas`, `dependencies`) cho Gemini API v1beta - không hỗ trợ Draft-07 conditionals.

**#13687** [stacked trên #13624]: Rewrite `oneOf` và flatten `allOf` cho Gemini - API chỉ list `anyOf`, không hỗ trợ `oneOf`/`allOf`.

### Channel Enhancements

**#13675** [Lark, size:L]: Download attachments trong post messages - trước chỉ parse caption.

**#13607** [Lark, size:XL, high-risk]: Persist inbound attachments → `{workspace}/lark_files/` (images, PDFs, spreadsheets, files >50KB).

**#13669** [size:L]: Opt-in audio normalization cho `local_whisper` - ffmpeg `loudnorm`, 16kHz mono WAV trước khi gọi model.

**#13678**: Telegram image markers parseable với bracketed filenames - fix parser kết thúc tại `]` đầu tiên.

**#13685**: Slack sender lookups mock server cho tests - loại network dependency.

### Infrastructure & Runtime

**#13060** [size:XL]: Capture tool/model/context lifecycles - tool effects, approval outcomes, model observations, structured rounds. Independently reviewable trước khi cutover #13084.

**#11881** [Goal V1 4/12, size:XL]: Accounted Goal execution lifecycle - accounting cho Goal mode.

**#12654** [ACP cutover, size:XL]: Wire ACP startup cutover, dashboard switch từ `/ws/chat` → `/acp`. Flag `gateway.acp_webchat_cutover`.

**#12744** [size:XL, high-risk]: Pass literal arguments to executables without shell - `argv` thay `command` trong `SKILL.toml`, mỗi element = 1 OS argument.

**#10391** [delegate, size:XL, high-risk]: Keep bounded delegate workspace, tool ceiling, command policy beyond turn - fix #9872.

### Provider & Reliability

**#13625** [size:L]: Retry 429 trên last remaining fallback candidate - trước skip nếu `rate_limited && mode != ReliableMode::Single`.

**#12478** [Anthropic, size:XL, high-risk]: Account cho fallback attempts - track under actual model khi biết, separate unattributed/unpriceable usage.

### UI/UX

**#13322** [web, size:M]: Open relative chat file links trong agent workspace - resolve against chat pane workspace, không phải address bar URL.

**#13303** [web, size:S]: Jump-to-latest button trong chat - hiện khi scroll >150px từ cuối.

**#13674** [size:L]: Configurable tool-round progress status - `channels.tool_status_mode` (thinking default, detailed, off) thay vì hardcoded `Got N tool call(s)`.

**#13626** [size:L]: Hide Codex usage button off native routes - chỉ hiện cho Codex users, kiểm tra provider thực tế.

### Memory & Search

**#13671**: `memory_export` compare time bounds as instants - trước dùng string comparison, fail trên non-UTC hosts.

**#13673**: `tool_search` counts "the"/"a" như bất kỳ word nào - stopwords pollution.

### Testing & Release

**#13455** [CLOSED]: Check Stable publishing rules không hash workflow - loại checksum over text, giữ command fixture/matrix/trace checks.

**#13664** [size:XS, high-risk]: Omit native Matrix từ standard builds with plugin host - save 12.08 MiB (83.03→70.96 MiB GNU experiment).

### Configuration

**#13258**: Switch agent models + update live settings on V4 trong v0.9.2 - không restart daemon/interrupt agents.

**#13686** [NEW]: Reduce ambiguity database memory vs MEMORY.md - overlapping terminology, cho phép chọn workspace files inject vào system prompt.

**#13683** [NEW]: WebUI saves `chat_template_kwargs` as string thay object - TOML serialization bug.

### Web Search

**#13608** [size:L, needs-author]: Add Exa search provider - `search_provider = "exa"`, `exa_api_key` (encrypted), `exa_search_type` (auto/lite), POST https://api.exa.ai/search với highlights/text.

### Documentation

**#13688** [size:XS]: Add Magic Hour MCP example - optional hosted media generation, thêm vào `docs/book/src/tools/mcp.md`.

## Điểm nổi bật cộng đồng

**Type-safety push**: 8+ PRs (kstanghere, pgqihere, vadelma-agent) fix argument parsing trong tools - pattern: reject early thay silent drop. Signals production reliability focus.

**Gemini compatibility**: 2 stacked PRs (vadelma-agent) rewrite schemas cho Gemini v1beta constraints - khối lượng công phân mảnh API vendor differences.

**ACP migration**: #12654 wires final cutover piece - dashboard transport switch, legacy import, 410 responses. Blockers không thấy trong data.

**Lark channel maturity**: 3 PRs (quangnguyenn98) - attachments, rich-text parsing, audio normalization. Heavy investment specific platform.

## Ổn định & Bugs

**Input validation holes**: Tool argument parsing systematic weakness - JSONValue type mismatches drop silently. 8 PRs patching individual tools; cần central validation layer.

**#13683**: WebUI serialization bug - `chat_template_kwargs` saved as string.

**#13673**: `tool_search` stopwords pollution - "the"/"a" count same as keywords.

**#13678**: Telegram parser fails bracketed filenames.

**#13671**: Memory export string comparison breaks non-UTC hosts.

## Yêu cầu tính năng

**#5775** [P2 accepted]: Per-skill security permissions - global → scoped.

**#13258**: Live agent model switching (v0.9.2 V4).

**#13686**: Configurable workspace file injection + memory terminology clarity.

**#13674**: User-friendly tool status messages (merged).

**#13608**: Exa web search provider.

**#13669**: Audio normalization cho local_whisper.

## Phản hồi người dùng

Không có comments trong data - chỉ PRs/issues.

**Workflow signal**: 
- Security PRs tập trung từ ít contributors (vadelma-agent, pgqihere, kstanghere) - có thể internal team sweep sau review/audit.
- Lark investment (quangnguyenn98) - enterprise IM platform focus.
- Schema compatibility PRs (Gemini) - vendor API constraints gây fragmentation.

## Backlog & Roadmap

**v0.9.2 milestone**: #13258 live settings switch, schema V4.

**High-risk stacks**:
- #12654 ACP cutover (size:XL)
- #12744 shell-less argv skills (size:XL)
- #10391 bounded delegate persistence (size:XL, blockers unclear)
- #12478 Anthropic accounting (size:XL)
- #11881 Goal mode accounting 4/12 (size:XL, stacked)

**Security roadmap**: #5775 per-skill permissions (P2 accepted) - architecture shift from global flags.

**Approval blockers**: #13608 (Exa needs-author), #12744 (argv needs-author), #10391 (delegate needs-author), #11881 (Goal needs-author).

**Test coverage**: #13060 audit trails independently reviewable before #13084 cutover.

**Release optimization**: #13664 omit Matrix native plugin saves 12MB - tradeoff startup performance vs binary size.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 2026-12-25

## 1. Tóm tắt hôm nay

Ngày Giáng sinh yên ắng. Không có commits mới. Đóng hai PRs cũ (#3488 từ 10/12, #1544 từ tháng 3). Issue #3507 tự đóng sau khi tạo - có vẻ là báo cáo audit nội bộ, không phải hoạt động cộng đồng.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**PRs đóng:**
- #3488: Fix WhatsApp native client (lỗi 405 Client Outdated) - đợi từ 10/12, đóng không merge
- #1544: Merge nhiều PRs cũ (#1514, #1513, #1512, #1510, #1509) - mở từ tháng 3, đóng không merge

**Issue mở:**
- #3493 [stale]: Lỗ hổng bảo mật nghiêm trọng - model AI có thể bypass `allow_command=false` bằng cách tự set `command_confirm: true` trong cron tool. Shell command chạy thẳng qua `ExecuteJob`, không qua approval hook. Tạo từ 14/12, đánh dấu stale ngày 24/12.

**Xu hướng:** Dự án có vẻ chậm. PRs cũ nhiều tháng không được review. Issue bảo mật 10 ngày không fix.

## 4. Điểm nổi bật cộng đồng

Không có. Issue #3507 (audit report) có 0 comment, 0 reaction - tạo và đóng cùng ngày bởi @wenyinos, không có thảo luận.

## 5. Ổn định & Bugs

**Critical:**
- #3493: Command injection via model-controlled `command_confirm` flag. Model AI có thể chạy shell commands khi `allow_command=false`. Chưa fix.

**Minor:**
- #3507 liệt kê ~50 minor issues từ audit 24/12 (4 major đã hạ cấp thành minor/non-issue). Không có chi tiết cụ thể trong tóm tắt.

## 6. Yêu cầu tính năng

Không có.

## 7. Phản hồi người dùng

Không có hoạt động từ cộng đồng. Issues và PRs có 0 reactions.

## 8. Backlog & Roadmap

Không có thông tin. Issue #3493 về command injection vẫn mở, đánh dấu stale - có thể không được ưu tiên.

---

**Nhận xét:** Ngày 25/12 không có development activity. Dự án có technical debt tích tụ (PRs cũ không merge, security issue không fix). Cần kiểm tra xem team có còn maintain không.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 2026-12-25

## 1. Tóm tắt hôm nay

Ngày bảo mật chính. 5 issue hardening mới từ @Zechariah-0703, 5 PR hardening tương ứng. 1 bug WhatsApp HD media. Wave merge lớn: timezone hook (#4740), memory tidy (#4728), approval collisions (#4751), WhatsApp media fix (#3113). Release không có.

## 2. Releases

Không có release.

## 3. Tiến độ dự án

**Merged hôm nay:**

- **#4740** - Timezone hook per-session, `--timezone` per-task. Session riêng timezone riêng, không còn chung install/group.
- **#4728** - Memory tidy tự động. Startup memory giữ dưới CLI cap (10k Claude Code), agent tidy khi quá 16k.
- **#4751** - Hardening approval card. Tách namespace approval vs `ask_question`, agent không đọc approval ID toàn cục.
- **#4756** - Fix cron legacy. `cron-parser` 5.10.7 vẫn chạy cron cũ có `0 0` duplicate.
- **#4745** - Accept Agent Plugins 1.1.0.
- **#3113** - WhatsApp media vào container. Trước path sai, container không thấy.
- **#2896** - Media failure note ở boundary.
- **#4744** - Task vào đúng thread sau host note.

**Open hôm nay:**

- **#4758, #4755** - Image refresh bot (v2026.11.0-20261224T1512, T0905).
- **#4757** - Fix context khi skip task.
- **#4352** - Rapid-MLX skill (Apple Silicon local model), từ Nov 14, chưa merge.

**Hardening wave (5 issue + 5 PR):**

1. **#4750 / #4754** - SQLite mailbox anchor, reject symlink/hardlink/sidecar.
2. **#4749 / #4753** - Provider contract volume anchor, reject symlink mount.
3. **#4748 / #4752** - Project doc ra ngoài RW group mount, chỉ host.
4. **#4747 / #4751** - Approval collision, restrict container access.
5. **#4746** - Bug WhatsApp HD photo duplicate (open, chưa PR).

## 4. Điểm nổi bật cộng đồng

Không có. Tất cả issue/PR từ core team hoặc bot. Không có comment, không upvote (trừ default).

## 5. Ổn định & Bugs

**Bug fix:**

- WhatsApp HD photo 2 lần (#4746) - chờ fix.
- Context mất khi skip task (#4757) - PR mở.
- Cron legacy vỡ trên `cron-parser` 5.10.7 (#4756) - đã merge.
- Task ra khỏi thread sau host note (#4744) - đã merge.
- Memory cắt silent (#4728) - đã merge.

**Hardening:**

5 vấn đề bảo mật symlink/filesystem access, tất cả có PR. Agent viết symlink ở session/group dir trước, host mount/open sau → escape. Fix: anchor (`O_DIRECTORY | O_NOFOLLOW`), reject symlink source.

## 6. Yêu cầu tính năng

- **#4352** - Rapid-MLX skill (local model Apple Silicon). Open từ Nov 14, chưa merge.
- **#4740** - Timezone per-session/task (đã merge).

## 7. Phản hồi người dùng

Không có interaction người dùng ngoài team. Tất cả PR/issue từ internal/bot.

## 8. Backlog & Roadmap

Roadmap không rõ. Backlog:

- Rapid-MLX skill chờ merge (#4352).
- WhatsApp HD bug chờ fix (#4746).
- Context fix chờ review (#4757).
- 5 hardening PR chờ merge (#4751-#4754).

---

**Pattern:** Ngày tập trung hardening filesystem. Wave lớn symlink escape fix. Merge lớn timezone + memory. Bug nhỏ WhatsApp. Không có user activity.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# Báo cáo NullClaw - 2026-12-25

## 1. Tóm tắt hôm nay

Hoạt động yên ắng. Có 1 PR sửa model Gemini mặc định đã lỗi thời. Không có issue hay release mới.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**PR #1108** - sửa model mặc định Gemini CLI
- `gemini-2.0-flash` đã ngừng hoạt động từ 01/06/2026
- Model thay thế: `gemini-3.6-flash`
- Tác động: CLI onboarding, DEFAULT_MODEL, fallback list
- Trạng thái: OPEN (mới mở 24/12)

Xu hướng: maintenance, cập nhật theo thay đổi API bên ngoài thay vì phát triển tính năng mới.

## 4. Điểm nổi bật cộng đồng

Không có. PR chưa có bình luận hay reaction.

## 5. Ổn định & Bugs

Bug model lỗi thời đang được xử lý qua PR #1108. Người dùng sử dụng Gemini CLI sẽ gặp lỗi vì model đã retire 6 tháng.

## 6. Yêu cầu tính năng

Không có.

## 7. Phản hồi người dùng

Không có phản hồi mới.

## 8. Backlog & Roadmap

Không có thông tin. Dựa vào PR, ưu tiên hiện tại là duy trì tương thích với API provider.

---

**Nhận xét**: Ngày lễ Giáng sinh, hoạt động tối thiểu. 1 PR bảo trì quan trọng chờ merge để khôi phục tính năng Gemini CLI.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>Qwen-Paw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# Báo cáo QwenPaw 2026-12-25

## 1. Tóm tắt hôm nay

Ngày fix bugs lớn. 15 PR merged trong 24h, focus vào stability: Console render lỗi (#9470), background task notification (#9414), MCP UI polish (#9332 #9426 #9290), memory isolation (#9388). Model catalog refresh (#9398) thêm GLM-5.3/5.4. Voice chat full-duplex (#9417) đang review.

## 2. Releases

Không có release chính thức. Nhiều PR chuẩn bị cho 2.3.2.

## 3. Tiến độ dự án

**Merged gần đây:**
- #9448: Checkpoint Git GC throttle - giới hạn 1 thread + 128MB window cho repo lớn
- #9275: Skip orphan transcript catalog rows - không crash khi DB file mất
- #9452: Bump local-llamacpp 1.1.1, QQ 0.1.5
- #9458: **Lớn** - ACP lifecycle hardening, AST shell governance, multimodal capability fix

**Đang review:**
- #9414: Background task notification ownership - không gửi thông báo cho root session nữa
- #9462: Console replay store detect response events behind metadata
- #9478: Linux sandbox enforce process/memory caps thật sự
- #9477: Mission workers dính model khi user switch model
- #9388: Mission isolation - workers dùng worktree riêng, không switch branch nữa
- #9417: **Full-duplex voice chat** - voice model + agent delegation trong 1 conversation

**Trend:** Harden runtime + UI polish. Nhiều edge case từ production được fix.

## 4. Điểm nổi bật cộng đồng

- #8071 (26 comments): Plugin theme tokens - đang build Group 2 (shape/depth/focus) sau khi color tokens (#8787) landed
- #9464 (3 comments): Desktop miss frontend plugins sau startup scan
- #8949 (2 comments): Console không hiện real-time progress - vẫn open

## 5. Ổn định & Bugs

**Closed:**
- #9470: Console render assistant reply 2 lần
- #8891: Built-in provider context table thiếu glm-5.3/5.4
- #9100: `send_file_to_user` fail trên Windows - `\\?\` bị corrupt thành `/?/`
- #9169: Collapse reasoning block gây scroll jump sau history reload
- #9215: Workspace crash khi transcript catalog có orphan row
- #9332 #9426 #9290: MCP tab UI raw/unstyle

**Vẫn open:**
- #8949: Frontend không update status liên tục v2.3.0-post1
- #9464: Desktop plugin detection timing issue

## 6. Yêu cầu tính năng

- #8071: Plugin theme extension points - đang implement từng nhóm
- #9411 → #9419 #9448: Checkpoint GC throttling - đã có 2 PR giải quyết
- #9417: Voice chat - PR XL đang review

## 7. Phản hồi người dùng

**UX issues:**
- MCP UI chưa polish (raw buttons, unaligned text) - đã fix
- Console real-time progress không smooth
- Desktop plugin loading không stable

**Technical pain:**
- Windows file path handling (#9100)
- Mission worker isolation (#9388 #9477)
- Model catalog outdated (#9398)

## 8. Backlog & Roadmap

**Near-term (sắp merge):**
- Voice chat (#9417)
- Theme tokens Group 2 (#9474)
- Mission worker fixes (#9388 #9477)

**Medium-term (đang review/plan):**
- Security scanner improvements (#9453) - detect obfuscation + remote payload
- Docker runtime in container (#8384)
- MCP legacy HTTP support (#8445)

**Long-term (design phase):**
- Plugin capability discovery timing (#9464)
- Console scroll/follow UX (#9169 #9170 #8901)

Dự án ổn. Velocity cao, focus đúng chỗ: fix production bugs trước khi thêm feature mới.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*