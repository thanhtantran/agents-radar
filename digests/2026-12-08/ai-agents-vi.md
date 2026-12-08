# Bản tin Hệ sinh thái Hermes Agent 2026-12-08

> Issues: 152 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-08 02:00 UTC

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

# Báo cáo Hermes Agent - 2026-12-08

## 📊 Tóm tắt hôm nay

Không có release mới. Dự án tập trung xử lý performance bottleneck (session switching, memory leak, idle CPU) và security bugs (file write bypass, plugin credential leak). Desktop UI polish cho Windows caption controls. 165+ issues open, 500+ PRs - pressure cao trên merge pipeline.

## 🚀 Releases

Không có releases trong 24h qua.

## 📈 Tiến độ dự án

### Performance Fixes (ưu tiên cao)
- **#165909**: Session switching freeze fix - đọc newest page trước thay vì dedupe toàn bộ segment
- **#165888**: Artifacts view stream progressive paint thay vì block full scan
- **#163930** → **#165447**: `hermes-change-watcher` thread ăn ~1.5 cores idle - quét 11k skill files liên tục, dashboard stuck sau 48h
- **#165891**: Profile reconcile filesystem I/O chặn event loop dưới memory pressure
- **#165897**: Gateway shutdown race - API server đóng SQLite stores trước khi drain in-flight work

### Security Fixes (critical)
- **#161729**: Recursive delete/move bypass write guard - xóa protected directory → xóa luôn credential files bên trong
- **#161149**: Dashboard symlink write escape - upload qua dangling symlink tạo file ngoài locked root
- **#161043**: Compaction promote tool-result-quoted steer marker thành latest user request
- **#157913**: `browser_exec` bypass approval gate - chạy Python code không qua dangerous-command layer
- **#161494**: `av==18.1.0` pin crash gateway trên Python 3.14 (yanked wheel, double-free)

### Desktop UI Polish
- **#165849** (merged): Windows/Linux tự vẽ caption controls (`− □ ×`), right sheet full-height
- **#165914**: Fix caption buttons dead trong Chats (z-index + pointer-events)
- **#165872**: Restore `⋯` menu trên search result rows (twin session bug)

### New Features
- **#165747**: Awareness system - watch accounts, batch triage, wake agent theo daily budget
- **#158218** + **#158219**: Plugin skill catalogs - plugins serve skill sources qua HTTP API, show trong Desktop
- **#158289**: Cron proactive mode - approve model-made jobs theo capability tier

## 🔥 Điểm nổi bật cộng đồng

### Nhiều tương tác nhất
1. **#163973** (45 bình luận): Canary build red tracking - 10 jobs fail
2. **#18715** (34 bình luận, 55 👍): Remote agent + local tool execution - đang closed nhưng demand cao
3. **#155595** (23 bình luận): Profile lifecycle tracking - provisioning shipped, còn Honcho cleanup
4. **#58226** (22 bình luận, 11 👍): Anthropic OAuth usage hiển thị sai 100% khi thực tế <1%

### User pain points
- **Session switching lag**: #146383 (4-8s freeze Windows), #141134 (2.5s layout thrash), #149445 (6k+ messages block UI), #158689 (1-2s INP freeze) - nhiều reports từ real usage
- **Desktop offline mid-session** (#164170): 4 stalls độc lập - 404 fallback, learning-graph lock, sqlite pool, 300s code_exec timeout
- **Plugin breaks**: SimpleX attachments fail (#55180, #130867), Matrix token rotate (#93929)

## 🐛 Ổn định & Bugs

### Regressions
- **#165903**: Desktop `/goal` không queue khi turn đang chạy - broken sau Unified Gateway migration, existing tests mock away rejection
- **#148450**: Dashboard lease never release - Desktop resume fail `runtime_coordination_required` đến khi dashboard restart

### Critical bugs
- **#161409**: Gateway tạo Docker sandbox từ sai `terminal.docker_volumes` (empty hoặc của profile khác)
- **#164650**: `vision_analyze` ignore session `model.base_url` override → 401 ở built-in endpoint
- **#162235**: Unattended command denial không record breaker → cron retry vô hạn
- **#157590**: `@file:` trong gateway message resolve từ gateway home → profile đọc được sibling profiles' files

### Medium priority
- **#164782**: `hermes plugins install` prompt "Enable now?" không nói rõ provider plugin đã active
- **#161565**: npm 11.20.0 trong managed Node có 19 CVEs (6 high), ffmpeg 9.0.1 cũ
- **#164957**: Desktop unsaved SOUL.md draft freeze navigation silent - không có leave dialog

## 💡 Yêu cầu tính năng

### In progress
- **#158538** (19 bình luận): Proactivity - Hermes tự tạo cron jobs từ conversation mention, show approval card
- **#160818**: ACP provider opt-in host streaming - `supports_streaming=True` cho Google Antigravity CLI wrapper
- **#78307**: Memory lifecycle management UX - inspect, dedupe, consolidate, cleanup cho MEMORY.md/USER.md

### Proposed
- **#157274**: Runtime governance gate + tamper-evident audit trail - single policy machine cho all side-effects
- **#164816**: Desktop "Waiting on you" inbox - aggregate pending questions, không có clarify timeout
- **#155595**: Profile clone safety proofs - shared provisioning, Honcho extraction còn lại

## 👥 Phản hồi người dùng

### Positive
- Plugin catalog expansion: `atlas-intelligent-ui` (#165135), `pure-language` 0.3.12 (#165911), `disciplined-vibe-coding` 0.3.5 (#165912)
- Awareness feature design (#165747) - tốt cho high-volume accounts

### Negative
- Performance regressions ở session switching (#165903) và Desktop lag (#146383, #158689, #149445) - nhiều user reports từ production use
- Security bugs (#161729, #161149, #157913) - serious escape vectors
- Dashboard/gateway coordination bugs (#148450, #138915) - multiplexed profile setup painful

## 📋 Backlog & Roadmap

### Immediate (P1/P2)
1. Performance: session switching freeze, idle CPU leak, Desktop INP
2. Security: file write escapes, plugin credential leak, browser_exec bypass
3. Regressions: `/goal` queue, dashboard lease, vision_analyze base_url

### Next wave (P3)
1. Plugin skill catalogs merge (#158218, #158219)
2. Cron proactive mode (#158289) - hold pending UX
3. Memory lifecycle UX (#78307)
4. Awareness system (#165747)

### Tech debt
- 500+ PRs trong pipeline - merge bottleneck
- Test coverage gaps - mocked regressions (#165903)
- Windows/Linux desktop polish ongoing

---

## So sánh hệ sinh thái chéo

# Báo cáo so sánh hệ sinh thái AI Agent - 2026-12-08

## 1. 📊 Tổng quan hệ sinh thái

Ecosystem đang ở pha **consolidation + stability**. Không có big launch. Hermes Agent, OpenClaw, Zeroclaw tập trung fix production bugs (memory leak, session corruption, security holes). NanoBot release v0.5.0 focus UX polish. Các dự án nhỏ (PicoClaw, NanoClaw, NullClaw, IronClaw, QwenPaw) low activity hoặc maintenance mode.

**Tín hiệu chung:**
- **Performance crisis**: Session switching lag, memory leak ARM64, idle CPU eat (Hermes, OpenClaw, Zeroclaw)
- **Security đang hot**: File write bypass, credential leak, sandbox escape (Hermes, OpenClaw, IronClaw, QwenPaw)
- **Multi-install/multi-user pain**: Desktop pairing conflict, channel delivery isolation (OpenClaw, QwenPaw)
- **Editor integration wave**: ACP stdio protocol xuất hiện (NanoBot #7050)

---

## 2. 🏆 Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Hoạt động chính 24h | Mức độ tương tác | Trạng thái |
|-------|--------|-----|----------|---------------------|------------------|------------|
| **Hermes Agent** | 152 | 500 | 0 | Performance + security fixes, Desktop UI polish | 🔥🔥🔥 Cao (45 comments #163973, 55👍 #18715) | Active, high pressure |
| **OpenClaw** | 190 | 500 | 0 | Bug fixes: memory leak ARM64, session corruption, pairing conflicts | 🔥🔥 Trung bình (13 comments #195397) | Active, stability crunch |
| **NanoBot** | 4 | 50 | 1 | **v0.5.0 release** - multi-chat, ACP stdio, MCP UX | 🔥 Thấp (0-1 comments) | Active, feature delivery |
| **Zeroclaw** | 4 | 50 | 0 | Providers (Perplexity, LowRefusal), security updates | 🔥 Thấp (0 comments) | Active, slow review |
| **PicoClaw** | 1 | 7 | 0 | Backlog cleanup, stale PRs | ⚠️ Rất thấp | Maintenance mode |
| **NanoClaw** | 3 | 11 | 0 | iMessage backend rewrite, Linux Docker merge | ⚠️ Rất thấp | Active, infrastructure fix |
| **NullClaw** | 0 | 1 | 0 | Keenable provider PR pending 35 days | ⚠️ Không có | Quiet/dormant |
| **IronClaw** | 1 | 12 | 0 | 11 PRs merged (Aug-Dec backlog), sandbox security issue | ⚠️ Rất thấp | Batch merge day |
| **QwenPaw** | 13 | 43 | 0 | Channel delivery, SSH remote, Windows path fixes | 🔥 Trung bình (4 comments #9019) | Active, bug triage |

---

## 3. 🎯 Vị thế Hermes Agent

**Leader ở community engagement + scope.**

### Thống trị
- **Interaction volume**: 45 comments 1 issue, 55👍 feature request → highest engagement
- **Complexity**: 165+ issues, 500+ PRs → largest scope
- **Full-stack coverage**: Desktop (Windows caption), gateway, plugins, learning, memory

### Áp lực
- **Merge bottleneck**: 500+ PRs trong pipeline
- **Production pain**: Session switching freeze (4-8s Windows), desktop offline mid-session
- **Security debt**: 5 critical bugs (recursive delete bypass, symlink write escape, browser_exec bypass)

### Chiến lược
- **Plugin ecosystem expansion**: catalog system (#158218, #158219)
- **Proactive automation**: cron jobs, awareness system (#165747)
- **Governance**: runtime governance gate + audit trail (#157274 proposed)

**Kết luận:** Hermes = flagship project. High ambition, high complexity, high community expectation. Đang struggle với scale (merge pipeline, performance regression).

---

## 4. 🔧 Hướng kỹ thuật chung

### Trend 1: **Sandboxing + Trust Boundary**
- **IronClaw**: ACP executor trong sandbox, scheduler ở trusted host
- **OpenClaw**: Gateway ARM64 OOM → cgroup resource limits exposed
- **QwenPaw**: Channel delivery isolation (#9109)
- **Hermes**: File write guard bypass (#161729) → tightening access control

### Trend 2: **Pluggable Architecture**
- **IronClaw**: MCP memory provider, ACP harness executor
- **NanoBot**: ACP stdio protocol cho editor integration
- **Hermes**: Plugin skill catalogs over HTTP API
- **Zeroclaw**: Provider expansion (Perplexity, LowRefusal, TrustedRouter)

### Trend 3: **Context Window Management**
- **Hermes**: Session switching dedupe bottleneck, artifacts progressive paint
- **IronClaw**: Compaction với 16k reserve, oversized turn summarization
- **OpenClaw**: Pre-compaction flush fail ở 64MB ceiling (#212774)

### Trend 4: **Multi-Platform Pain**
- **Windows-specific bugs**: Path corruption (QwenPaw #9100), caption controls (Hermes #165849)
- **ARM64 issues**: OOM (OpenClaw #192547), UI lag (QwenPaw #9116)
- **Multi-install conflicts**: Desktop pairing (OpenClaw #215290), token reuse (OpenClaw #214778)

### Trend 5: **Editor/IDE Integration**
- **NanoBot**: ACP stdio (#7050) - local editor subprocess stream
- **Hermes**: Remote agent + local tool execution (#18715) - 55👍 demand
- **Zeroclaw**: ACP transcript replace (#12839 fixed)

---

## 5. 🎭 Điểm khác biệt

### Chiến lược phát triển

| Dự án | Chiến lược | Triết lý |
|-------|-----------|---------|
| **Hermes** | Full-stack monopoly | "Làm mọi thứ, làm tốt, ship nhanh" - rủi ro complexity debt |
| **OpenClaw** | Stability-first | "Fix bugs trước, ship features sau" - conservative |
| **NanoBot** | UX-driven iteration | "Polish experience, deliver incremental value" - pragmatic |
| **IronClaw** | Architecture-first | "Get foundation right, ship khi mature" - patient |
| **Zeroclaw** | Provider marketplace | "Nhiều provider = nhiều use case" - extensibility |
| **QwenPaw** | Chinese market focus | "Feishu, QQ, domestic models" - localized |

### Tính năng đặc trưng

**Hermes:**
- Awareness system (batch triage, wake agent theo budget)
- Proactive cron jobs (model tự tạo, show approval card)
- Plugin skill catalogs

**OpenClaw:**
- Multi-instance PostgreSQL support (#7954 closed)
- Subagent live progress (#160990 requested)
- claude-cli multi-agent matrix

**NanoBot:**
- Multi-conversation persistence (không shuffle)
- Browser notification preview
- TUI double-Esc edit

**IronClaw:**
- Pi sandbox default (persistent user sandbox)
- MCP memory pluggable
- Learning system with bounded proposals

**QwenPaw:**
- SSH remote agent connection
- Feishu @all, QQ channel support
- Domestic model integration (zleap requested)

### Community culture

**Hermes:** Vocal, demanding. Users report bugs with detail + screenshots. High expectation for quick fix.

**OpenClaw:** Patient, technical. Users understand complexity, accept slow merge. Rating system (🦞 diamond lobster) works.

**NanoBot:** Small, focused. Low noise, high signal. Test consolidation (-65% cases) shows discipline.

**IronClaw:** Internal-driven. No public engagement (0👍 all PRs/issues). Team-only decision making.

**QwenPaw:** Confused users. Silent failures (QQ channel drop) → "agent không hoạt động" reports. Need better error messaging.

---

## 6. 📈 Mức độ trưởng thành cộng đồng

### Tier 1: Mature (Hermes, OpenClaw)
- **Indicators:** 
  - Nhiều external contributors
  - Feature requests có use case detail
  - Bug reports có repro steps + logs
  - Active discussion (10+ comments common)
- **Challenges:** High expectation, merge bottleneck, regression intolerance

### Tier 2: Growing (NanoBot, QwenPaw)
- **Indicators:**
  - Core team ship, community observe
  - Some external PRs (NanoBot #6499 pending 2 months)
  - Users report pain, không suggest fixes
- **Challenges:** Need contributor onboarding, better docs

### Tier 3: Internal (IronClaw, Zeroclaw)
- **Indicators:**
  - 0 reactions trên PRs/issues
  - Maintainer-only activity
  - No public roadmap discussion
- **Challenges:** Lacking community buy-in, slow ecosystem growth

### Tier 4: Dormant (NullClaw, PicoClaw, NanoClaw)
- **Indicators:**
  - PRs pending 1+ months không review
  - Stale bot active
  - No release cadence
- **Challenges:** Unclear if maintained, contributors avoid

---

## 7. 🔮 Tín hiệu xu hướng

### Short-term (Q1 2027)

**Sandboxing sẽ bùng nổ:**
- Hermes fix recursive delete bypass
- IronClaw enforce shell tool workspace limit (#8175)
- QwenPaw isolate channel delivery
- → Expect: Security audit frameworks, permission UI, sandbox escape bounties

**Editor integration mainstream:**
- NanoBot ACP stdio stable → Zed/VS Code plugins
- Hermes remote agent (#18715) pressure → ship local tool execution
- → Expect: LSP-style agent protocol, IDE-native chat UI

**ARM64 trở thành first-class:**
- OpenClaw OOM fix ARM64
- QwenPaw UI lag ARM64 UOS
- → Expect: ARM64 CI runners, memory profiling tools, platform-specific optimization

### Mid-term (H1 2027)

**Multi-agent orchestration:**
- Hermes subagent delivery (#155119 fix pending)
- OpenClaw subagent live progress (#160990)
- IronClaw learning system with bounded proposals
- → Expect: Agent mesh protocols, delegation UX patterns, failure recovery standards

**Context window arms race:**
- Compaction strategies diverge (Hermes progressive, IronClaw bounded, OpenClaw ceiling-aware)
- 1M+ token models force rethink
- → Expect: Streaming compaction, vector-db-backed context, selective retrieval

**Platform fragmentation pain:**
- Windows path bugs (QwenPaw), Linux systemd issues (OpenClaw), macOS permissions (NanoClaw)
- → Expect: Platform abstraction layers, cross-platform test matrices, compatibility docs

### Long-term (H2 2027)

**Consolidation wave:**
- NullClaw, PicoClaw likely absorbed hoặc archived
- Survivors: Hermes (full-stack), OpenClaw (stability), NanoBot (UX), IronClaw (security)
- → Expect: M&A activity, feature migration guides, ecosystem reduction

**Governance + auditability:**
- Hermes runtime governance gate proposal (#157274)
- IronClaw tamper-evident learning evidence
- → Expect: Compliance frameworks, audit log standards, enterprise deployment guides

**Proactive automation maturity:**
- Hermes cron jobs (#158289), awareness system (#165747)
- OpenClaw NO_REPLY support (#195397)
- → Expect: Agent SLA contracts, unattended execution safety, long-running job management

---

## 🎯 Khuyến nghị chiến lược

### Cho Hermes Agent:
1. **Giải quyết merge bottleneck** - 500 PRs = paralysis. Cần: batch review days, automated pre-merge checks, contributor triage rotation.
2. **Performance regression testing** - Session switching freeze (#165909) shipped. Cần: perf benchmarks trong CI, memory profiler integration.
3. **Security audit** - 5 critical escapes open. Cần: external pentest, bug bounty program, security-focused release cycle.

### Cho OpenClaw:
1. **ARM64 stability** - OOM (#192547) blocks deployment. Cần: ARM64 CI, memory limit testing, resource profiling tools.
2. **Compaction ceiling** - 64MB fail (#212774) = data loss. Cần: incremental flush, background compaction, user-visible progress.
3. **Multi-install UX** - Pairing conflicts (#215290) confuse users. Cần: installation wizard, conflict detection UI, shared state documentation.

### Cho NanoBot:
1. **Grow community** - 0-1 comments trên PRs. Cần: contributor guide, good first issues, monthly community call.
2. **Merge external PRs** - #6499 pending 2 months kills contributor morale. Cần: review SLA, merge criteria docs.
3. **Document ACP stdio** - Editor integration (#7050) shipped nhưng no ecosystem yet. Cần: protocol spec, example plugins, tutorial.

### Cho các dự án nhỏ:
- **PicoClaw, NullClaw:** Declare maintenance mode hoặc find new maintainer. Stale PRs = contributor repellent.
- **NanoClaw:** Complete iMessage rewrite (#4648), ship stable release, then evaluate continuation.
- **IronClaw:** Public roadmap + community engagement hoặc stay internal-only. Current state = confusing.
- **Zeroclaw:** Speed up review (26 PRs pending) hoặc automation. Good provider expansion killed by slow merge.
- **QwenPaw:** Fix silent failures (QQ channel #9101), improve error messages. User confusion = adoption blocker.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw - 2026-12-08

## 🎯 Tóm tắt hôm nay

Không có release. Hoạt động tập trung vào sửa lỗi nặng: memory leak Gateway ARM64, session state corruption, pairing conflicts trên multi-install. 30 PR mở hôm nay, 50 issue còn active - phần lớn là bugs P1/P2 ảnh hưởng production.

---

## 📦 Releases

Không có.

---

## 🔧 Tiến độ dự án

### PR quan trọng đang review:

**#215255** - Full access approval loop
- Vấn đề: chọn "Full access" vẫn bị chặn ở một số Git operations
- Impact: security boundary, cần maintainer review
- Merge risk: 🚨 security-boundary

**#215316** - Knowledge scribe race condition  
- Lỗi: private access check sai, facts lưu nhầm file → skip data lúc import lần 2
- Core Knowledge pipeline affected

**#215200** - Control UI freeze (Solid 2.0.5 upgrade)
- Tabs đơ 100% CPU khi mở chat qua OpenClaw ID tunnel
- Upgrade từ Solid 2.0.0-beta → 2.0.5 stable
- Merge risk: 🚨 compatibility, chạm vào nhiều components

**#215289** - llama.cpp setup bỏ sót local memory
- Setup xong nhưng memory search vẫn chạy OpenAI không có key
- Keyword indexing work, vector search break

### Bugs đóng được:

**#205386** - `sessions_search` không có sessionKey fail "scope changed" ở gateway bận → fixed
**#184733** - idle session model switch bị LiveSessionModelSwitchError ở turn đầu → fixed  
**#205864** - compaction skip provider endpoint sau user message/tool result → fixed
**#198178** - vLLM/SGLang re-run ghi đè maxTokens về 32768 → fixed

### Vấn đề lớn còn mở:

**#214279** [P0] - macOS app không hiện menu bar, process sống nhưng không có window
- Stuck ở pending Gateway update trial được re-seed mỗi lần launch
- Blocker cho production macOS users

**#192547** [P2] - Gateway ARM64 crash-loop dưới 1GB RAM
- Startup OK nhưng OOM trước model response đầu tiên
- Repro: Node 24.22.1, 1 CPU, 768MB service cgroup

**#212774** [P2] - Long-lived main session pre-compaction flush fail vĩnh viễn sau 64MB/10K events
- Cumulative transcript vượt MAX_VISIBLE_MESSAGE_MAX_BYTES
- Impact: main sessions không compact được nữa

**#155119** [P2] - Subagent final answer bị truncated-by-retention, delivery stuck pending
- Duplicate settle events, deliveryStatus không về done

---

## 🔥 Điểm nổi bật cộng đồng

**#192688** - 10 comments - Empty final reply ở group chat post "couldn't finish" thay vì silent
- Stale tag nhưng vẫn active discussion

**#195397** - 13 comments - Gateway-started runs không thể declare NO_REPLY
- Tool calls xong, model trả NO_REPLY → vẫn gửi fallback text
- Nhu cầu automation cần silent completion

**#164972** - 11 comments - claude-cli multi-agent matrix: visibility agent/tree/all đều break
- Follow-up, clarification, parent context fail nhưng trông như success
- Core delegation flow affected

**#160990** - 6 comments - Enhancement: live progress cho delegated subagents
- Hiện tại: "I'm continuing..." generic message → mất progress card
- User muốn thấy subagent live commentary

---

## 🐛 Ổn định & Bugs

### Critical stability issues:

1. **Memory/Resource**
   - ARM64 Gateway OOM (#192547)
   - Session compaction permanent fail (#212774)
   - Database write hold 6-12s trên 3GB agent DB (#208896)
   - Pre-compaction flush logic có ceiling không rõ

2. **Session State Corruption**
   - Subagent delivery truncated (#155119)
   - Telegram DM lane blocked 24h khi pending input cancelled (#203979)
   - chat.inject notes không reach model (#203582)
   - Execution-settings drift giữa turn reject steering (#215263)

3. **Gateway Restart Failures**
   - In-process restart hang forever khi gateway close fail (#200148)
   - Telegram hot restart fail trên disabled account SecretRef (#213571)
   - SIGUSR2 hang: "Plugin runtime still owns resources"

4. **Platform-Specific**
   - macOS app no-show (#214279) - **P0 blocker**
   - Android reconnect loop với consumed bootstrap token (#214778) - **P0**
   - WSL2/Ubuntu user@.service thiếu io delegation (#215178)

5. **Multi-Install Conflicts**
   - Desktop installs silent-prune lẫn nhau (#215290 → #215324 fixing)
   - Shared archive cache deleted khi scoped state run (#212356)

### Regressions gần đây:

- Telegram progress draft không xóa khi delete fail 1 lần (#210999) - 2026.12.x
- sessions_search scope-changed error (#205386) - since 2026.11.7, đã fix
- Model switch interruption (#184733) - 2026.10.7, đã fix

---

## ✨ Yêu cầu tính năng

**Enhancement tickets có traction:**

**#141295** - 10 comments - TTL/manual clear cho interrupted pending inputs
- Hiện tại: giữ vô thời hạn, corrupt model context sau compaction
- Cần: TTL hoặc manual clear, context exclusion

**#160990** - 6 comments - Live progress cho subagent delegation (đã nói ở trên)

**#183966** - 7 comments - Restore "Add to Workboard" trong session menu
- Mất từ 2026.9.2, chỉ còn chip nhưng chip không mở card

**#187552** - 3 comments - Option giữ chat timestamps luôn visible (desktop)
- Hiện tại: chỉ hover/focus

**#200270** - 3 comments - Compaction start notice sau flush → user nghĩ hang
- Flush là full agent turn, có thể lâu
- Nên báo "Compacting..." trước flush

---

## 💬 Phản hồi người dùng

### Pain points chính:

1. **Automation UX gaps**
   - Cron runs không thể NO_REPLY (#195397)
   - Session idle khi automation đang chạy (#206140)
   - Default Proactive check chạy full turn 30 phút 1 lần khi không có owner route (#202146)

2. **Multi-user/Multi-device friction**
   - Desktop installs xung đột pairing (#215290)
   - Setup code bootstrap token không expire → reconnect loop (#214778)
   - Telegram group empty final → error message thay vì silent (#192688)

3. **Knowledge/Memory migration incomplete**
   - LanceDB memories không import được vào Knowledge (#215320 fixing)
   - Scribe checkpoints đầy → stop learning (#215315 fixing)
   - Memory import có thể report Done khi files chưa xong (#215167)

4. **Provider/Runtime issues**
   - claude-cli sessions pin vào profile hết quota thay vì switch (#158144)
   - Codex image generation attach ảnh 2-3 lần (#214961)
   - ElevenLabs monolingual v1 chạm retired model (#215145 → #215163 fixing)

5. **Control UI polish needs**
   - Session menus mở xa clicked row (#215306 fixing)
   - Chat Find không reveal matches trong table equations (#215247 → #215251 fixed)
   - Keyboard copy fraction → digit stack thay vì TeX (#215296 → #215321 fixing)

### Positive signals:

- Fast fix turnaround: nhiều P1/P2 bugs có PR trong <24h
- Good repro discipline: issues có detailed reproduction steps
- Active triage: rating system (🦞 diamond lobster, 🐚 platinum hermit, etc.) giúp prioritize

---

## 📋 Backlog & Roadmap

Không có roadmap statement public trong dataset.

### Inferred priorities từ PR/issue activity:

**Immediate (P0/P1):**
- macOS app no-show (#214279)
- Android reconnect loop (#214778)
- Gateway restart hangs (#200148, #213571)
- Session state corruption (#155119, #203979)

**Short-term (P2 high-volume):**
- Memory/resource stability (ARM64 OOM, compaction failures)
- Multi-install pairing conflicts
- Knowledge scribe reliability
- Provider/runtime edge cases (claude-cli, Codex, ElevenLabs)

**Medium-term (Enhancement queue):**
- Pending input management (#141295)
- Subagent live progress (#160990)
- Workboard session integration (#183966)
- Automation UX improvements (silent completion, idle detection)

**Tech debt visible:**
- Solid 1.x → 2.0 migration causing UI freezes (#215200)
- Worker transcript frame budget (64KB) hitting custom system prompts (#215154)
- SSH sandbox upload serial queue can deadlock (#214996)
- Deepgram proxy auth rigid (#215293 → #215314 fixing)

---

## 📊 Metrics snapshot

- **190 open issues** (50 hiển thị, sorted by comments)
- **500 total PRs** (30 hiển thị, sorted by comments)
- **30 PRs mở hôm nay** (2026-12-08)
- **Issue ratings**: nhiều 🦞 diamond lobster (high severity), vài 🐚 platinum hermit (critical)
- **Merge risks**: nhiều PRs có 🚨 security-boundary, 🚨 compatibility flags
- **Stale backlog**: một số issue có `stale` tag nhưng vẫn active (e.g. #142116, #192688)

---

**Nhận định chung:**  
Dự án đang ở giai đoạn stability crunch. Không ship feature lớn, focus sửa bugs production-affecting. Gateway memory/restart reliability là điểm yếu chính. Multi-install UX chưa mature. Knowledge/Memory migration path chưa hoàn chỉnh. Response time từ maintainer tốt (nhiều PR có review/merge cùng ngày), nhưng backlog P1/P2 vẫn cao.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot ngày 2026-12-08

## 🎯 Tóm tắt hôm nay

**Ngày phát hành lớn.** NanoBot ra mắt v0.5.0 "Brand New Day" với tính năng multi-chat context switching, ACP stdio protocol cho editor integration, và loạt cải tiến UX/performance. Team đóng 24/30 PR trong danh sách, chủ yếu fix bug và polish WebUI trước release.

---

## 🚀 Release: v0.5.0 "Brand New Day"

**Phát hành:** 2026-12-07

### Tính năng chính:

**Multi-conversation persistence**
- Chat list giữ trạng thái reply, không shuffle khi có update
- Chuyển đổi giữa nhiều conversation mà không mất context
- Desktop: quick switcher khi hover count badge

**Editor integration (ACP stdio)**  
#7050: Local editor (Zed, VS Code) chạy `nanobot acp --workspace <project>` như subprocess, stream response/tool status, cancel mid-flight. Không cần gateway/network.

**Search persisted conversation**  
#7044: Tìm text trong saved messages (cả messages chưa load). Enter nhảy tới matching message với highlight.

**MCP tooling UX**  
#7048: Redesign MCP management dialog - tool descriptions, recent/all tabs, batch enable/disable, keyboard nav.

**Notification preview**  
#6988: Browser notification hiện preview đoạn đầu reply (opt-in). Đọc answer không cần reopen chat.

**TUI message editing**  
#7001: Double Esc edit previous message, resume conversation từ corrected prompt.

**Gateway shutdown từ Settings**  
#7042: Stop background instance từ WebUI, không cần terminal.

**Performance: CI speedup & Test Impact Analysis**  
#6999: Module-level TIA + native acceptance parallelism. Chỉ chạy affected tests khi Python-only change.

**Breaking changes (0.5.0 cutoff):**  
#7052: Xóa legacy JSONL history migration và per-feature proxy URLs (deprecated từ 0.4.x).

---

## 📊 Tiến độ dự án

### Merged (24 PR trong top 30):

**Bug fixes:**
- #7046: Slack threads được handle từ đầu không fetch history lại
- #7047: WebUI tooltip hover grace area không che button kế bên
- #7049: Context ring ở trong composer trừ khi rất hẹp (<512px)
- #7043: Restore backdrop blur trong subagent drawer
- #7041: Side panel drop shadow không bị clip
- #7056: Refresh context estimate sau compaction
- #7030: Top-bar tooltip không show previous action khi hover adjacent button
- #7037: Slack thread context injection không fire lại trên first reply

**Features/Enhancement:**
- #7042: Shutdown gateway từ Settings
- #7044: Search persisted conversation + jump to match
- #7050: ACP stdio protocol
- #7031: Remove 8-chat mention limit per message
- #7001: TUI double-Esc edit previous message
- #6988: Browser notification reply preview (opt-in)

**Refactor/Cleanup:**
- #7039: **Consolidate tests: -65% test cases** (17,565 → 6,149), -34,404 LOC. Zero production code change.
- #7036: Remove retired history formatter + redundant paths (follow-up #7016)
- #7045: Remove manual session title verification checklist
- #7055: Prepare 0.5.0 release PR
- #7052: Retire legacy history/proxy migrations

**UX polish:**
- #7048: MCP management dialog redesign
- #7025: Remove row hover on non-clickable settings rows
- #7022: Center top-bar breadcrumb với home mark
- #7003: Model setup validation, save flow, provider ordering (NAN-618)
- #7002: Surface static websocket errors, preserve host, clarify lifecycle (NAN-621)
- #7006: Model setup feedback, hashchange auth, recovery guidance (NAN-619)
- #6998: Trigger commands copy đúng gateway, show latest message
- #6990: Support symlinked user skills in restricted projects

**Performance:**
- #7051: Return MCP server instructions với tool search matches (lazy load)
- #7057: Reuse verified model input cho idle compaction
- #6999: CI speedup + Test Impact Analysis

### Open (6 PR trong top 30):

- #7050: ACP stdio (đã merge)
- #7044: Search persisted conversation (đã merge)
- #7051: MCP lazy instruction loading
- #7057: Memory compaction optimization
- #7056: Context estimate refresh
- #6499: Google-browser-scraper web_search provider (đang review từ 2026-10-27)

### Issues mở:

**#7053** (1 bình luận): Integer message IDs vẫn break subagent reload. NapCat và cron jobs saved trước #6882 vẫn pass integer qua `SubagentStatus.origin_message_id`. #6882 fix Telegram emit text IDs nhưng core (`agent/loop.py#L706`) pass `message_id` unchanged.

**#7058** (0 bình luận): Request make default exec wait (yield_time_ms) configurable. Từ #6385, exec return sau 1000ms nếu omit yield_time_ms. Cost xuất hiện trong background/non-interactive use.

---

## 💬 Điểm nổi bật cộng đồng

**Release momentum:** 24/30 top PR merged trong 1 ngày (7 Dec), tập trung polish WebUI/UX trước 0.5.0.

**Test consolidation lớn:** #7039 giảm 65% test cases (-11,416 cases, -34,404 LOC) không đụng production code. Aggressive dedup cross Python/WebUI/TUI suites.

**Editor integration:** ACP stdio (#7050) mở cửa cho local editor plugins. Zed config đã có trong CLI reference.

**Long-running PR:** #6499 (google-browser-scraper provider) pending từ Oct 27, chưa merge.

---

## 🐛 Ổn định & Bugs

**Đã fix:**
- Slack thread history duplication (#7046)
- WebUI tooltip overlap (#7047, #7030)
- Subagent drawer backdrop blur (#7043)
- Context estimate stale sau compaction (#7056)
- Model setup validation/feedback gaps (#7003, #7006, #7002)
- Symlinked user skills trong restricted projects (#6990)

**Đang xử lý:**
- **#7053:** Integer message IDs break subagent reload (NapCat/cron jobs cũ). Follow-up #6882.
- **#7058:** Default exec wait không configurable. 1000ms fixed timeout gây issue cho background tasks.

**Root cause patterns:**
- WebUI: Radix Tooltip hover grace polygon che adjacent buttons (#7047)
- Slack: Thread context injection skip dedup mark cho thread root (#7037)
- Storage: Fresh local context estimate vượt budget ngay cả khi last model-reported usage + summary fit (#7057)

---

## 🎁 Yêu cầu tính năng

**#7058 (mới):** Configurable exec yield_time_ms default. Hiện tại hardcoded 1000ms. User muốn adjust cho background/non-interactive workflows.

**#6499 (pending):** Google-browser-scraper web_search provider. SerpApi-style JSON qua real browser + user proxy.

**Đã ship:**
- Multi-chat context switching (v0.5.0)
- ACP stdio (#7050)
- Search persisted conversation (#7044)
- TUI message editing (#7001)
- Notification reply preview (#6988)
- Gateway shutdown từ Settings (#7042)

---

## 📣 Phản hồi người dùng

**Positive signals:**
- Release notes nhấn mạnh "pick up the thread" - addressing context-switching pain point
- MCP UX polish (#7048) phản ánh feedback về tool management complexity
- Model setup validation (#7003, #7006) fix onboarding friction (NAN-618, NAN-619, NAN-621)

**Pain points được fix:**
- New users: unconfigured model send silently failed (#7006)
- Slack channels: redundant thread history injection (#7046, #7037)
- WebUI: tooltip/hover UX glitches (#7047, #7030, #7025)

**Outstanding issues:**
- #7053: Integer message IDs trong old subagent state
- #7058: Non-configurable exec timeout

---

## 🗺️ Backlog & Roadmap

**Breaking change timeline:**
- 0.4.x: compatibility window cho JSONL history/proxy URLs
- 0.5.0: retire legacy migrations (#7052)

**Tech debt paydown:**
- Test consolidation (#7039): -65% cases, improved maintainability
- Remove retired formatters (#7036)
- Lazy MCP instruction loading (#7051)

**Integration expansion:**
- Editor plugins qua ACP stdio (#7050)
- Google-browser-scraper provider (#6499 pending merge)

**Performance focus:**
- CI speedup + Test Impact Analysis (#6999)
- Memory compaction optimization (#7057)
- MCP lazy loading (#7051)

**Next probable priorities:**
- Fix integer message ID issue (#7053)
- Configurable exec timeout (#7058)
- Merge pending google-browser-scraper (#6499)

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo Zeroclaw - 2026-12-08

## 📊 Tóm tắt hôm nay

Không có releases. Hoạt động tập trung sửa lỗi kỹ thuật và bổ sung providers. 4 issues mới mở, 50 PRs đang hoạt động với nhiều PRs cũ còn chờ review.

## 🚀 Releases

Không có releases trong 24h qua.

## 📈 Tiến độ dự án

### PRs được cập nhật hôm nay (8/12)

**Bổ sung Providers:**
- #13129 - Thêm LowRefusal provider (OpenAI-compatible)
- #13057 - Thêm TrustedRouter provider
- #13061 - Thêm Perplexity web search provider (tác giả từ Perplexity)

**Sửa lỗi quan trọng:**
- #13131 - Channel turn vượt max_tool_iterations lưu duplicate user row + preamble vào transcript (PR mới)
- #12992 - Normalize whitespace giữa các tool-call stream (fix hiển thị dashboard)
- #12714 - Docker shell containers không bị xóa khi timeout
- #12764 - `zeroclaw models set` áp context_window của model cũ

**Tính năng mới:**
- #13010 - Desktop confirmation primitives + zeroclaw.desktop.v1 protocol (RFC #7155)
- #12762 - Discord thread_mode: trả lời @-mention trong thread
- #12771 - Discord slash commands cho built-in chat commands
- #12439 - Matrix thread-scoped session_scope

**Refactoring:**
- #13096 - Tách zeroclaw-observability crate ra khỏi runtime (#12697)
- #12940 - Xóa voice duplex protocol không dùng

**Bảo mật:**
- #13126 - Update serde_json 1.0.157 (fix RUSTSEC-2026-0649, RUSTSEC-2026-0650)
- #12953 - Fix SHA256SUMS verification trong install.sh

### PRs chờ lâu (>1 tháng)

- #10412 - SessionBackend contract cho atomic session ownership (8/27, 102 ngày)
- #10407 - Persistent session prompt attachments (8/27)
- #11456 - Subprocess memory watchdog (10/2)
- #11869 - SSH transport reuse (10/19)
- #12057 - OpenAI thinking exception docs (10/27)
- #12438 - Native Rust SSH task broker (11/14)

## 🔥 Điểm nổi bật cộng đồng

Không có PR/issue nào có tương tác cao đặc biệt. Phần lớn PRs có 0 comments, cho thấy:
- Review process chậm hoặc automated
- Community chưa sôi nổi review code

## 🐛 Ổn định & Bugs

### Issues mới (7-8/12):

**#13132** - OpenAI TTS fallback tts-1 sẽ bị shutdown 6/1/2027
- Severity: Low hiện tại (TTS off mặc định), sẽ critical khi deadline đến
- Cần fix trước 6/1/2027

**#13130** - Channel turn stopped at max_tool_iterations persists preamble + duplicate user row
- Severity: S2 degraded behavior  
- PR #13131 đã sửa (mới)

**#13119** - Channel breadcrumb record stays true sau trim marker
- Severity: S2 degraded behavior
- 1 comment, chưa có PR

### Bugs đang fix:

- #12839 - ACP transcript replace mất created_at của retained rows (closed 8/12)
- #12714 - Docker shell cleanup
- #12764 - Models set context_window bug
- #12992 - Whitespace normalization

### Dependencies security:

- #13126 - serde_json RUSTSEC advisories → đã có PR
- #13127 - Firmware lockfiles còn serde_json cũ (issue tracking #13126)

## ✨ Yêu cầu tính năng

**Providers:**
- Perplexity search (#13061) - tác giả từ Perplexity
- LowRefusal model (#13129)
- TrustedRouter model (#13057)

**Discord:**
- Thread mode cho mentions (#12762)
- Slash commands (#12771)

**Desktop:**
- Computer use confirmation protocol (#13010 - RFC #7155)

**Matrix:**
- Thread-scoped sessions (#12439)

**Tools:**
- Async sessions_message (#12259 - từ 6/11)
- SSH task broker (#12438)
- Subprocess memory watchdog (#11456)

## 💬 Phản hồi người dùng

Không có discussion/comment đáng chú ý. Issues mới có 0-1 comments.

## 🗺️ Backlog & Roadmap

### Trackers được reference:

- #11119 - Async sessions_message (PR #12259)
- #9390 - Emergency stop (#12977 đề xuất authority row)
- #12697 - Observability extraction (PR #13096 là phase 1)
- #11015 - Desktop computer_use (#13010)
- #5896 - Full-duplex voice (closed, #12940 xóa protocol không dùng)

### Blocking cần review:

- 26 PRs có label `needs-maintainer-review` hoặc `needs-author-action`
- #10915 - Add Jordan to CODEOWNERS (maintainer process)

### Vấn đề process:

- Nhiều PRs lớn (size:XL, risk:high) chờ >1 tháng
- #10412 SessionBackend (8/27) - core security/architecture change
- Firmware lockfiles riêng workspace → serde_json outdated (#13127)

---

**Nhận xét:** Dự án đang tích lũy technical debt với nhiều PRs cũ chưa merge. Activity tập trung thêm providers và sửa bugs nhỏ. Cần tăng tốc review cho foundational PRs (#10412, #10407, #12438).

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 2026-12-08

## 1. Tóm tắt hôm nay

Ngày đóng cửa backlog: 7 PRs/issues cũ bị đóng (cả năm từ tháng 3-11/2026). Không có release mới. Hai PR còn mở đều bị đánh [stale] - Telegram flood control fix và i18n PT-BR update.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**PRs đóng hôm nay:**
- #1546, #1559, #1543: merge batch fixes từ tháng 3/2026
- #2810: sync 1095 commits từ upstream, forward-port magicform customizations
- #2379: Telegram codex orchestrator (feature branch từ tháng 4)

**PRs mở (stale):**
- #3482: Telegram flood control - fix tool-feedback animation không dừng (chạy 9 giờ sau khi turn hoàn thành), respect Telegram rate limits
- #3478: i18n - dịch "device code" sang PT-BR nhất quán

Dự án đang dọn technical debt từ Q1-Q2/2026. Không thấy development tích cực mới.

## 4. Điểm nổi bật cộng đồng

#3470 (đóng hôm nay): yêu cầu thêm LLMTR provider - 3 comments nhưng 0 upvotes. User đã tự solve bằng custom OpenAI endpoint.

Không có PR/issue nào có tương tác cao. Cộng đồng rất im lặng.

## 5. Ổn định & Bugs

**Telegram channel có vấn đề:**
- Tool feedback messages không cleanup sau completion
- Flood control không được honor → spam Telegram API
- Ảnh hưởng: message edit spam trong 9 giờ, có thể trigger Telegram rate-limit ban

**i18n incomplete:**
- PT-BR device code flow còn lẫn English strings

## 6. Yêu cầu tính năng

#3470: thêm LLMTR gateway support - rejected/closed do user có workaround.

Không có feature request mới trong 24h qua.

## 7. Phản hồi người dùng

Không thấy user feedback. Issue/PR activity đều từ maintainers/contributors, không phải end users.

## 8. Backlog & Roadmap

Không có roadmap mới. Maintainers đang:
- Đóng PRs cũ hàng loạt (cleanup backlog từ Q1/Q2)
- Để stale bot đóng các PR/issue không active

**Tín hiệu:**
- Dự án có thể trong maintenance mode
- 2 stale PRs còn mở là fixes nhỏ, chưa được review/merge
- Không thấy development plan công khai

---

**Nhận định:** Ngày 2026-12-08 là backlog cleanup day, không phải development day. Telegram channel có bug chưa fix. Cộng đồng không active.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 2026-12-07

## 1. Tóm tắt hôm nay

PR chính đóng: Linux Docker support (#24) sau 10 tháng. iMessage local backend đang được viết lại hoàn toàn sang native (`@spectrum-ts/imessage-local`) để fix lỗi gửi tin nhắn thất bại (#4648, #4649). Dependabot nâng cấp dependencies.

## 2. Releases

Không có release mới.

## 3. Tiến độ dự án

**iMessage backend: đại tu kiến trúc**

- **#4648** (OPEN): Chuyển từ `chat-adapter-imessage` sang `@spectrum-ts/imessage-local` để fix lỗi tin nhắn không đến hoặc gửi nhầm qua SMS thay vì iMessage
- **#4649** (OPEN): Cập nhật `/add-imessage` skill để cài native backend + migrate installs cũ
- **#3109** (OPEN, từ 7/20): Fix đọc attachment (HEIC→JPEG) ở chế độ local
- **#4647** (OPEN): Document lỗi `chat-adapter-imessage@0.1.1` gửi nhầm service, không có upgrade path

**Container images**

- **#4646** (OPEN): Bump agent image từ `v2026.11.0` → `v2026.11.0-20261207T0638`

**Platform support**

- **#24** (CLOSED): Linux Docker runtime đã merge sau 10 tháng

**Dependencies**

- **#4645** (OPEN): Bump dev deps: `@types/node`, `typescript-eslint`, `vite`, `@electron-toolkit/eslint-config`
- **#4644** (OPEN): `cron-parser` 5.5.0 → 5.10.7
- **#4643** (OPEN): Agent-runner dev deps: `@types/bun`, `@types/node`
- **#4595** (OPEN): GitHub Actions: `setup-go` 7.0.0→7.1.0, `create-github-app-token` 2.0.1→2.0.2
- **#4609**, **#4606** (CLOSED): Dependabot merges trước đó

## 4. Điểm nổi bật cộng đồng

Không có issue/PR nào có reactions cao. Activity tập trung vào infrastructure fixes, không có feature requests từ users.

## 5. Ổn định & Bugs

**iMessage local mode: 3 issues liên quan**

1. **#2088** (4/29, cập nhật 12/7): Outbound sends thất bại im lặng vì launchd-managed node không được Automation permission trên macOS
2. **#4647** (12/7): `chat-adapter-imessage@0.1.1` pins `@photon-ai/imessage-kit@0.0.3`, gửi nhầm service (bare buddy thay vì iMessage/SMS), không có upgrade path
3. **#4648** solution: Viết lại backend natively trên `@spectrum-ts/imessage-local` để kiểm soát routing và permissions

**Root cause**: Container-based adapter không access được macOS internals đúng cách. Solution: Chuyển sang native TypeScript module chạy trực tiếp trên host.

## 6. Yêu cầu tính năng

**#4068** (10/9): OneCLI 2.x gateway support để có Google Docs edit scope. Hiện pin ở OneCLI 1.42.0 chỉ có `drive.file` và `drive.readonly`, không đủ để edit docs.

## 7. Phản hồi người dùng

Không có comments hoặc discussion mới trong 24h qua. Activity chủ yếu từ maintainers (@amarcin-ai) và bots (dependabot, nanoclaw-image-refresh).

## 8. Backlog & Roadmap

**Ưu tiên cao**: 
- Complete iMessage native rewrite (#4648, #4649)
- Merge attachment fix (#3109) sau khi backend ổn định

**Backlog**:
- OneCLI 2.x upgrade (#4068)
- Dependabot PRs chờ review (#4645, #4644, #4643, #4595)

Dự án đang focus vào stability (fix iMessage regression) thay vì new features.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# Báo cáo NullClaw - 08/12/2026

## 1. Tóm tắt hôm nay

Hoạt động yên ắng. Không có issue mới, không có release. Chỉ có PR #1091 về tích hợp Keenable search provider đang chờ xử lý (mở từ 03/11, cập nhật lần cuối 07/12).

## 2. Releases

Không có.

## 3. Tiến độ dự án

**PR #1091 - Tích hợp Keenable web search provider**
- Tác giả: @KGKallasmaa
- Trạng thái: OPEN (đã 35 ngày, cập nhật 1 ngày trước)
- Điểm nổi bật:
  - Provider không cần API key - sử dụng endpoint public miễn phí
  - Hỗ trợ cả chế độ có key (endpoint `/v1/search`) và không key (`/v1/search/public`)
  - Viết bằng Zig (`src/tools/web_search_providers/keenable.zig`)
- Vấn đề: PR đã "cũ" (5 tuần), không có bình luận, không có reaction - khả năng cao bị bỏ quên hoặc chờ review

**Xu hướng**: Dự án đang mở rộng khả năng tìm kiếm web với nhiều provider. Keenable là lựa chọn tốt cho use case không có budget (free tier).

## 4. Điểm nổi bật cộng đồng

Không có. PR #1091 không nhận được tương tác nào (0 👍, không có bình luận).

## 5. Ổn định & Bugs

Không có thông tin về bugs trong 24 giờ qua.

## 6. Yêu cầu tính năng

PR #1091 về bản chất là feature request đã được implement - thêm provider tìm kiếm web mới không cần authentication.

## 7. Phản hồi người dùng

Không có phản hồi rõ ràng. Việc PR #1091 không nhận được attention cho thấy:
- Contributor có thể cần ping maintainer
- Hoặc feature không phải priority cao
- Hoặc team đang bận việc khác

## 8. Backlog & Roadmap

Không có thông tin roadmap public trong data. 

**Gợi ý cho maintainer**: Review PR #1091 - provider miễn phí giúp onboarding dễ hơn, giảm friction cho new user.

---

**Kết luận**: Ngày rất im lặng. Dự án có vẻ đang trong giai đoạn ổn định hoặc team focus vào việc khác. PR về Keenable cần attention.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# Báo cáo IronClaw - 2026-12-08

## 1. Tóm tắt hôm nay

Ngày đóng gói lớn: 11 PR merged sau nhiều tháng review (Aug-Sep → Dec 7), hầu hết tác giả `@serrrfirat`. Không có release mới. 1 issue QA còn mở về sandbox security boundary (shell tool bypass workspace limit).

## 2. Releases

Không có release trong 24h qua.

## 3. Tiến độ dự án

**Merged PRs (11/12 closed ngày 7/12):**

- **Runtime architecture overhaul** (#7648, #7908, #8075): 
  - ACP harness executor thay vì hard-code Rust executor
  - Canonical loop chạy trong persistent user sandbox (Docker)
  - Pi sandbox loop giờ là default cho fresh startup
  - Scheduler + auth + storage ở trusted host, executor trong sandbox

- **Memory pluggable** (#7661): MCP-backed memory provider, bind bằng config thay vì factory arm compiled. Tách `native` và `mem0` ra khỏi hardcode.

- **Context window management** (#7975, #7976, #7978):
  - Compaction dựa model window với 16k reserve
  - Oversized single turn: giữ tool calls + results, summarize prefix
  - Bound cumulative summarizer input (cumulative summary + delta)
  - Cut ở user/assistant boundary, reject tool-result-first suffix

- **Learning system** (#7958): Shared review router thay IRONCLAW_SKILL_LEARNING_MODEL, bounded memory proposals, skip/distill decision, run evidence sealed.

- **Channels** (#7396): Generic progressive previews cho Slack/Telegram, channel-neutral contract.

- **CLI fix** (#7455): Fall back to default workspace khi cwd overlap skill roots (closes #7431).

- **Thread safety** (#7974): Project untagged observations safely, omit legacy shape trong model projection.

- **Release** (#8110): Cut 1.4.1-rc.2, OAuth fix + lockfile refresh (wasmtime 47.0.4, rustls 0.23.45).

**Xu hướng:** Sandboxing + pluggability. Executor, memory, learning đều tách khỏi core. Security boundary rõ ràng (trusted host vs user sandbox).

## 4. Điểm nổi bật cộng đồng

Không có PR/issue nào có interaction cao. Tất cả PRs 👍: 0, issues 👍: 0. Dự án này internal-team-driven, không có community engagement public.

## 5. Ổn định & Bugs

**#8175 [OPEN]:** Shell tool writes outside workspace, `write_file` refuses same path. Docs nói workspace limit nhưng chỉ apply cho file-tools, shell tool bypass. QA phát hiện 2026-11-26, still open.

Severity: Medium-High. Shell tool = sandbox escape vector nếu attacker control command.

**Fixed trong merged PRs:**
- #7974: Untagged observations crash
- #7975: Oversized turn compaction fail
- #7455: cwd overlap skill roots → wrong workspace mount

## 6. Yêu cầu tính năng

Không có feature request mới trong data. Merged PRs đều implement tính năng đã planned trước (ACP executor, MCP memory, Pi sandbox default).

## 7. Phản hồi người dùng

Không có user feedback public. Issue #8175 từ QA, không phải end-user.

## 8. Backlog & Roadmap

Không có roadmap info trong data. 

**Suy từ merged PRs:** Priority là security boundary (sandbox), pluggability (MCP/ACP), context management. Next step likely: fix #8175 (shell tool workspace escape), enforce taint propagation cho all tools.

**RC2 cut nhưng chưa final release:** 1.4.1 đang ở RC phase, có thể sắp GA.

---

**Risk flag:** #8175 open 9 days, shell tool bypass workspace limit. High-risk nếu untrusted input reach shell commands. Cần confirm trước khi deploy 1.4.1 final.

</details>

<details>
<summary><strong>Qwen-Paw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# Báo cáo QwenPaw 2026-12-08

## 1. Tóm tắt hôm nay

Không có release. Team tập trung sửa bug hệ thống core: channel delivery isolation, SSH remote agent connection, và timestamp normalization. 30 PR đang review (nhiều fix nhỏ cho video memory, JSON parser, path handling Windows). Cộng đồng report QQ channel silent drop, Windows path corruption, favicon indicator mất.

---

## 2. Releases

Không có release mới trong 24h.

---

## 3. Tiến độ dự án

### Core Fixes (ưu tiên cao)

**#9109** (size/XXL) - Isolate channel delivery errors  
Bug lớn: lỗi gửi tin (CHANNEL_NOT_CONNECTED, MEDIA_FILE_NOT_FOUND) kill cả agent turn, mất response đã gen. PR tách delivery layer ra, fail riêng không ảnh hưởng runtime.

**#9111** (size/XXL) - SSH remote agent connection  
Feature mới: thêm agent từ máy khác qua SSH vào console web. Người dùng chọn host → login → chọn agent. Local và remote agent share selector.

**#9118** (size/XL) - Gate bundle eval on shared host SDK install  
Console load trực tiếp vào `/mcp` crash page. Root cause: MCP plugin evaluate trước khi shared SDK ready. PR thêm gate check install.

**#9114** (closed, size/M) - Normalize legacy naive timestamps  
Chat cũ có `updated_at` không offset → crash khi compare với aware datetime. PR normalize at read time. Closed để review later.

### Infrastructure & Optimization

**#9081** - Gzip console assets  
Console JS/CSS không compress vì chỉ gzip `application/json`. PR thêm `application/javascript` và `text/css`. Save ~200KB mỗi load.

**#9090** (size/M) - Guard optimistic history cursors  
Frontend chạy `loadNewerHistory` với cursor lỗi → crash pagination. PR thêm guard và cap retry loop.

**#9110** (size/XXXL) - Migrate website Vite → Next.js  
Website chuyển từ Vite SPA sang Next.js App Router với `output: "export"`. Deploy vẫn GitHub Pages, chỉ đổi build output.

### Lots of Small Fixes (video memory, JSON parsing, path handling)

8 PR từ @passionworkeer sửa edge cases:
- **#8917**: JSON parser chọn longest valid span thay vì first balanced
- **#8915**: Validate balanced JSON trước khi return
- **#8911**: Handle `allOf` trong schema string check
- **#8909**: Drop null trong `as_list` thay vì stringify thành `'None'`
- **#8907**: Skip empty text block trong `_first_text_in_list`
- **#8905**: Enforce RFC 6901 array index (block negative index)
- **#8932**: Cap segment duration tại `max_scene_sec`
- **#8933**: Coerce root themes to str, guard null trong graph payload

**#9100** (size/L) - Windows file send fail  
`send_file_to_user` trên Windows bị 2 bug: `\\?\` prefix corrupt thành `/?/`, và truyền staging dir thay vì file path. Fail mà report success cho model → kill turn.

**#9050** (size/S) - ZIP timestamp clamp  
File có mtime trước 1980 → backup abort. PR clamp timestamp về ZIP epoch (1980-01-01).

---

## 4. Điểm nổi bật cộng đồng

### Nhiều tương tác

**#9113** (2 comments) - `--model` flag bị ignore  
User dùng `qwenpaw task --model deepseek/deepseek-flash` nhưng agent vẫn reload config và drop override. Builder load config sau khi parse CLI.

**#9107** (3 comments) - Feature request: channel online/offline notify  
User muốn toggle cho thông báo "QwenPaw đã online ✅ / đã offline ❌" trong channel. Mục đích: phân biệt "agent đang bận" vs "agent không chạy".

**#9019** (4 comments) - Integration request: zleap decision model  
User hỏi có thể tích hợp zleap (domestic decision model) không.

### User Pain Points

**#9101** - QQ channel drop all group messages khi `require_mention=true`  
Plugin không đánh dấu `bot_mentioned`, và `GROUP_MESSAGE_CREATE` không support. → Message không reach agent, silent fail.

**#9099** - Graceful reload fail sau khi sửa channel config  
Edit `agent.json` trigger reload nhưng fail (SOURCE_REVISION_MISMATCH / CHANNEL_DRAIN_TIMEOUT). Config mới không apply cho đến khi restart.

**#9098** - Channel delivery error cancel entire turn  
Lỗi gửi message kill cả agent turn, mất answer đã gen. User thấy bot dừng giữa chừng không hiểu tại sao.

**#9096** - Regression: browser tab favicon indicator removed  
v2.3.0.post1 có running indicator trong favicon, v2.3.1b2 mất. User request restore.

---

## 5. Ổn định & Bugs

### Critical Bugs (đang fix)

1. **Channel delivery kills agent turn** (#9098, #9109 fixing)
2. **Windows file send corrupt path** (#9100)
3. **QQ channel silent drop** (#9101)
4. **Reload fail sau channel config change** (#9099)
5. **Legacy timestamp crash session lookup** (#9024, #9114 closed)

### Medium Bugs

- **Console load `/mcp` direct crash** (#9118 fixing)
- **ARM64 UOS 20 console UI laggy** (#9116)
- **CLI `--model` flag ignored** (#9113)
- **Pagination cursor error** (#9071, #9090 fixing)
- **Browser explicit timeout=0 not preserved** (#9015, #9088 fixing)

### Low Priority

- Tool card header jitter khi finish (#9063, #9092 fixing)
- Video memory null handling, JSON parser edge cases (8 small PRs)

---

## 6. Yêu cầu tính năng

**#9117** - Responses API server-side continuation  
Request support `previous_response_id` + `store` để không gửi lại full history mỗi turn. Use case: upload nhiều ảnh rồi iterate, hiện tại mỗi turn phải re-encode base64 toàn bộ.

**#9107** - Toggleable online/offline notification  
Builtin switch cho thông báo khi bot connect/disconnect channel.

**#9019** - zleap model integration  
Request tích hợp domestic decision model zleap.

**#8611** - Delete mode trong model management  
UI để xóa duplicate hoặc unwanted model entries. PR đã có, đang review.

---

## 7. Phản hồi người dùng

### Tích cực

- SSH remote agent connection (#9111) giải quyết multi-machine workflow
- Gzip console assets (#9081) cải thiện load time

### Tiêu cực

- **QQ channel không hoạt động đúng** (silent drop, #9101)
- **Windows path handling broken** (#9100)
- **Reload mechanism unreliable** (#9099)
- **UX regression**: favicon indicator mất (#9096)
- **ARM64 UOS performance issue** (#9116)

### Confusion

- User không hiểu tại sao message không reach agent (silent fail)
- CLI flag behavior không rõ ràng (#9113)

---

## 8. Backlog & Roadmap

### In Progress (high priority)

1. Channel delivery isolation (#9109) - prevent turn cancellation
2. SSH remote agents (#9111) - multi-machine support
3. Console bundle eval gate (#9118) - fix MCP crash
4. History cursor guards (#9090) - fix pagination
5. Windows path fixes (#9100)

### Needs Review

- 30 PRs pending review (nhiều small fixes)
- PowerContext v1.4.1 integration (#8376) - prepared context & Artifact APIs
- PostgreSQL async storage (#7954, closed) - multi-instance support
- Reranker model center (#8472) - memory & retrieval enhancement

### Backlog Issues

- Feishu @all handling (#9022)
- Embedding config reload (#8969, #9094)
- Model discovery `max_input_tokens` (#8890, #8974)
- Browser SDK timeout preservation (#9015, #9088)

### Technical Debt

- Legacy timestamp normalization (#9024)
- Video memory edge cases (nhiều small PRs)
- JSON parsing robustness (nhiều small PRs)
- UI contribution policy (#9104) - establish workflow

### Not Prioritized Yet

- Responses API continuation (#9117)
- zleap integration (#9019)
- Delete mode UI (#8611)

---

**Tình hình tổng thể**: Team đang tập trung stability fixes. Nhiều bug Windows-specific và channel-related. Cộng đồng report nhiều silent failures gây confusion. SSH remote agent và delivery isolation là 2 feature/fix lớn trong pipeline.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*