# Bản tin Hệ sinh thái Hermes Agent 2026-12-10

> Issues: 165 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-10 02:00 UTC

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

# Báo cáo Hermes Agent - 2026-12-10

## 📋 Tóm tắt hôm nay

Ngày 10/12 tập trung vào **bảo mật đa-profile** và **sửa lỗi Desktop trên Windows**. 11 PR mới merge/mở, chủ yếu fix session authority, credential isolation, và Docker mount guards. Release canary mới nhất: `v1.0.0+canary.20261209T065445Z`.

---

## 🚀 Releases

**canary.20261209T065445Z-v1.0.0** (09/12/2026)
- Desktop builds cho macOS (ARM), Windows (x64)
- Chưa có changelog chi tiết trong dữ liệu

---

## 📊 Tiến độ dự án

### Security tightening (5 PRs mới hôm nay)

**#167163** [OPEN] - `hermes proxy` credential guard
- Yêu cầu caller token trước khi attach provider credential
- Chặn local process khác ăn trộm creds qua `/v1` endpoint
- Breaking: client phải set `AUTHORIZATION: Bearer <token>`

**#167141** [MERGED] - A2A peer isolation
- Named peers không còn đọc/cancel task của nhau
- `ListTasks` chỉ trả task của caller
- Mỗi peer giờ own riêng conversations

**#167199** [MERGED] - Block credential files trong remote media
- Gateway từ chối fetch file credentials qua `MEDIA:` sandbox paths
- Bảo vệ cả root home lẫn named profiles

**#167201** [OPEN] - Docker cwd mount guard
- Chặn bind home/HERMES_HOME làm container workspace
- Ngăn container expose `~/.hermes/state.db`

**#167203** [OPEN] - Docker reuse validation
- Không reuse container có cwd bind bị mount guard cấm

### Desktop/Gateway fixes (4 PRs)

**#167182** [OPEN] - Bot Chat adoption fix
- Fix #147377: legacy Bot Chat rows với login stamp giờ được move aside
- Owner mở Bot Chat được luôn

**#167129** [BUG] - Windows Desktop `permission_denied` sau gateway restart
- Multiplex gateway restart → chat mới reject prompt với `subscription` field error
- Text bounce về composer, chat view blink
- Chưa có PR fix

**#167170** [OPEN] - Queue `/goal` trong turn
- `/goal <text>` khi agent busy giờ queue thay vì reject
- Chạy sau khi turn hiện tại xong

**#167196** [OPEN] - Webapp draft URL sync
- Fix agent picker không update URL `?profile=` → reload revert agent
- HADESK-647

### Model/Provider fixes

**#167204** [OPEN] - grok-4.7 timeout fix
- Thêm 300s reasoning stale-timeout floor cho `grok-4.7`
- Hiện tại fall through 90s → xAI calls bị kill sớm

**#167046** [BUG] - Grok 4.7 no reasoning timeout floor
- Root cause: missing entry trong `agent/reasoning_timeouts.py`
- Slow reasoning calls fail over at 90s

---

## 🔥 Điểm nổi bật cộng đồng

### Top issues theo bình luận

**#158538** (26 comments) - Proactivity: auto-schedule jobs
- User mention event → Hermes tự tạo cron job
- Approval card trước khi chạy
- Chưa implement, P3

**#121095** (23 comments) - `browser_exec` zombie daemons
- Mỗi call để lại `browser_harness.daemon` process
- Không timeout, không tự shutdown
- P1 bug, chưa fix

**#137924** (18 comments) - Google Workspace token flow
- Catalog rule 11: credentials qua `agent.secret_scope.get_secret`
- Gmail plugin chưa block nhưng cần documented route

### Hot PRs

**#161933** (nhiều activity) - Portal secret intake
- Private secret flow cho Slack/Telegram/Desktop/Teams
- Depends on Portal PR #2415 (chưa merge)
- Out-of-band intake endpoint `/api/v1/secrets/intake/<intentId>`

**#167064** - Desktop bundle migration
- Migrate off source installs → Stable bundles
- In-place upgrade cho Windows/macOS
- HACORE-860

---

## 🐛 Ổn định & Bugs

### P1 bugs chưa fix

**#167160** [NEW] - macOS computer_use driver rejected
- Bundled cua-driver signed by Nous (763K57MW7Z)
- Bị signer allowlist reject
- Desktop app 1.0.0, macOS 27.2.1

**#121095** - Browser daemon leak (23 comments)
- Stale `browser_harness.daemon` sau mỗi `browser_exec`
- Không tự dọn

**#143845** - Dashboard delete cron session 404
- Delete finished cron session → 404 `not_found`
- Row vẫn tồn tại trong `state.db`
- CLI delete cùng id thành công

### P2 bugs active

**#163323** - Prompt cache clock broken cho DirectSDK
- `process://` routes classified nhầm → cache không có expiry
- Subprocess transport bug

**#147482** - Gemini thought summaries leak vào reply
- Vertex OpenAI-compat: `extra_content.google.thought` bị ignore
- User thấy thought blocks trong Telegram

**#158366** - Stall guard never fires
- Detector quá narrow để match real stalls
- `_degenerate_final/ack` gated off silently

---

## 💡 Yêu cầu tính năng

**#158538** (P3) - Proactive scheduling
- Auto-create jobs từ user mentions (flights, deadlines, appointments)
- Approval cards
- 26 comments, 0 👍

**#61095** (P3, 2👍) - MCP apps support
- Render MCP server UIs trong sandboxed iframe
- [Spec here](https://apps.extensions.modelcontextprotocol.io/api)

**#166965** (P3) - Per-model tool policy
- Model cards deny tools (e.g. block `execute_code` cho models loop trên nó)
- 2 use cases: cost/blast radius, model-specific correctness

**#64968** (P3) - Hide dotfiles trong sidebar
- File browser cluttered với `.git`, `.config`
- Setting để ẩn

---

## 👥 Phản hồi người dùng

### Pain points

**Desktop Windows issues:**
- #167129: Permission denied sau restart (multiplexed gateway)
- #148036: `hermes update` crash Desktop với SIGTRAP khi app đang mở
- #145332: Bot Chat adoption lỗi với legacy `cwd: '/'`

**Gateway multiplexing:**
- #163457: Default-plugins settled chỉ match 1 profile → others re-read catalog mỗi start
- #145267: Checkpoint prune chỉ chạy ở launch home → served profiles không bao giờ prune
- #151261: Auto-TTS skipped silently khi provider dùng `resolve_provider_secret`

**Docker/container:**
- #91412: Docker mount `~/.hermes` expose `state.db` read-write
- Multiple PRs today harden mount guards

### UX gaps

**#166727** - Desktop group-chat issues:
- Stop/Activity controls hầu như invisible (size:xs ghost button)
- Reasoning mode không hiển thị
- UI-only 6-agent cap (backend allows 32)
- Nested projects flat trong sidebar
- blob: image paste broken

**#142161** - TUI silent interrupts:
- System-interrupted turns render như normal end
- Agent "just stops", no error
- User nghĩ hang/crash

---

## 🗺️ Backlog & Roadmap

### In progress (PRs mở)

**Security hardening:**
- Multi-profile credential isolation (#167163, #167141, #167199)
- Docker mount guards (#167201, #167203)
- System service config isolation (#167190)

**Desktop stability:**
- Bundle migration (#167064)
- Session adoption fixes (#167182, #167170)
- Reconnect resume (#164361)

**i18n:**
- European Portuguese catalog (#161071)

### Planned (design issues)

**#97044** - MCP tools trong `execute_code`
- Design captured, deliberately NOT implemented
- hermes_tools stubs → RPC → handle_function_call

**#158538** - Proactivity
- Design phase, approval flow sketched
- P3, không urgent

### Stalled/needs decision

**#5768** - Wide toolsets burn tokens
- Sub-agents inherit tất cả tools của parent
- Partial fix: #64366 (narrow default child toolsets)
- Chưa có per-task tool filtering

**#136167** - Token bloat với local models
- Ollama/small VRAM systems
- User đã decrease một phần, còn nhiều
- Needs repro + profiling

---

## 📈 Thống kê

- **Issues mở:** 165 (50 shown)
- **PRs mới hôm nay:** 11
- **PRs merged hôm nay:** 3+ (security fixes)
- **P1 bugs:** 3 active
- **P2 bugs:** 15+ active
- **Community engagement:** #158538 (26 cmt), #121095 (23 cmt), #137924 (18 cmt)

Trend: Security tightening cho multi-profile setups, Desktop Windows stability, Docker isolation.

---

## So sánh hệ sinh thái chéo

# 📊 Báo cáo So sánh Hệ sinh thái AI Agent - 2026-12-10

## 1. Tổng quan hệ sinh thái

Hệ sinh thái AI agent đang chuyển từ **feature race sang stability hardening**. Các dự án lớn focus vào:
- **Security tightening**: credential isolation, secret management, container guards
- **Memory optimization**: leak fixes, worker cleanup, storage compaction
- **Multi-profile/multi-user**: role-based access, automation permissions
- **Windows support**: path handling, symlink issues, desktop stability

**Velocity cao nhất**: NanoBot (30 PRs/ngày), OpenClaw (30 PRs), QwenPaw (30 PRs pending) - ecosystems lớn với nhiều contributors. **Velocity thấp**: PicoClaw (cleanup mode), NullClaw/IronClaw (dormant).

## 2. Bảng So sánh Hoạt động

| Dự án | Issues | PRs | Releases | Hot Topics | Community Health |
|-------|--------|-----|----------|------------|------------------|
| **Hermes Agent** | 165 | 500 | 1 (canary) | Multi-profile security, Desktop Windows bugs, gateway memory leak | 🔥 Active (26 cmt/issue max) |
| **OpenClaw** | 176 | 500 | 3 (beta/stable) | Gateway memory ARM64, secrets in MCP, automation permissions | 🔥 Very Active (32 cmt/issue) |
| **NanoBot** | 9 | 50 | 0 | Context leaking, MCP OAuth, ACP stdio mode | ⚡ Hypergrowth (30 PRs merged/day) |
| **ZeroClaw** | 11 | 50 | 0 | Prompt cache bust fix, security property tests, crate refactor | 🛠️ Mature (cleanup phase) |
| **PicoClaw** | 1 | 4 | 0 | QQ auth broken, closing stale PRs | 💤 Maintenance mode |
| **NanoClaw** | 2 | 16 | 0 | Claude refusal poison, Signal adapter fixes | 🐛 Bug-focused |
| **QwenPaw** | 17 | 50 | 0 | Transcript bloat 30×, Windows path bugs, QQ silent failures | 🔧 Polish phase |
| **NullClaw** | 0 | 0 | 0 | — | 💀 Dormant |
| **IronClaw** | 0 | 0 | 0 | — | 💀 Dormant |

## 3. Vị thế của Hermes Agent

**Strengths:**
- **First-mover maturity**: 500 PRs, established workflows, canary releases
- **Enterprise focus**: multi-profile credential isolation, gateway multiplexing
- **Security-first**: 5 PRs hôm nay về credential guards, Docker mount isolation
- **Windows parity effort**: Desktop app, permission_denied bugs being addressed

**Weaknesses:**
- **Desktop Windows pain**: #167129 multiplexed gateway crashes, #145332 Bot Chat adoption fails
- **Memory leaks unresolved**: #121095 browser daemon zombies (23 comments, P1), gateway RSS growth
- **Gateway complexity**: multiplexing edge cases (#163457 plugin settling, #145267 checkpoint prune skipped)

**Position:** **Tier-1 production-grade agent** với focus vào corporate/multi-user scenarios. Cạnh tranh trực tiếp với OpenClaw ở enterprise segment. Ahead về security hardening, behind về community velocity (OpenClaw 32 cmt/issue vs Hermes 26).

## 4. Hướng Kỹ thuật Chung

### 🔐 Security Hardening (All Tier-1)
- **Hermes**: credential guard cho proxy (#167163), A2A peer isolation (#167141), Docker cwd mount guard (#167201)
- **OpenClaw**: SecretRef trong MCP env (#217336), automation permission scoping (#215545)
- **ZeroClaw**: 60 property tests cho shell/path/SSRF guards (#13209)

### 💾 Memory Management (Critical Issue Cluster)
- **Hermes**: #121095 browser daemon leak (P1), #158366 stall guard never fires
- **OpenClaw**: #182369 Gateway RSS +0.1 GiB/h (P1), #159858 worker isolates 650 MB
- **QwenPaw**: #9061 transcript bloat 30× (203 MB → 6 GB)

### 🪟 Windows Support Struggles
- **Hermes**: Desktop permission_denied (#167129), SIGTRAP crash (#148036)
- **QwenPaw**: path bugs stack (#9100, #8696), symlink privilege (#9178), mypy failures
- **Pattern**: Windows second-class citizen across projects, desktop apps chưa production-ready

### 🤖 MCP Ecosystem Adoption
- **OpenClaw**: MCP secrets (#217336), tool catalog bloat fix (#216885)
- **NanoBot**: MCP OAuth fixes (#7106), stdio mode (#7050)
- **ZeroClaw**: property tests cho MCP security controls

### 🧠 Reasoning & Context
- **NanoBot**: Reasoning Shell redesign Git-history style (#7102), context leaking fix (#7084)
- **NanoClaw**: Claude refusal poison bug (#4625) - 1 safeguard refusal kills chat
- **Hermes**: grok-4.7 timeout floor missing (#167204, #167046)

## 5. Điểm Khác Biệt

### Strategy Divergence

**Hermes Agent**: Enterprise/gateway-first
- Multi-profile multiplexing
- System service integration
- Credential management depth
- **Tradeoff**: complexity cao, desktop Windows bugs

**OpenClaw**: Scale/stability-first
- 3 releases/2 days, canary + stable tracks
- ARM64 memory optimization focus
- Backup includes Codex state + threads
- **Tradeoff**: 32-comment issues chưa resolve, memory leaks persist

**NanoBot**: Velocity/UX-first
- 30 PRs merged/day, hyper-responsive
- Full-text search, motion primitives, ACP stdio local mode
- Breaking changes fast (retire JSONL #7052)
- **Tradeoff**: context leaking critical bug (#7084) chưa fix

**ZeroClaw**: Quality/property-testing-first
- 60 security property tests added
- Crate refactor cho reusability
- Telegram forum topics support
- **Tradeoff**: fewer releases, slower feature velocity

**QwenPaw**: China-market-first
- QQ/WeChat channel focus
- Zhipu GLM models catalog
- Windows localization effort
- **Tradeoff**: silent failures phổ biến, transcript bloat chưa fix

### Feature Differentiation

**Unique to Hermes:**
- Proactivity auto-scheduling (#158538) - approval cards cho auto-cron jobs
- Portal secret intake (#161933) - out-of-band Slack/Telegram private secrets
- MCP apps support (#61095) - sandboxed iframe cho MCP UIs

**Unique to OpenClaw:**
- Google Workspace token flow documented (#137924)
- 1Password Agentic Autofill preview (#191921)
- Dreaming removal (#215381) - conflicts với Knowledge, refactoring

**Unique to NanoBot:**
- ACP stdio mode (#7050) - local subprocess, no gateway
- Reasoning Shell Git-history UI (#7102)
- Motion primitives (#7108) - micro-interactions choreography

**Unique to ZeroClaw:**
- Property-based security testing (60 tests #13209)
- ZeroRouter provider với campaign tracking (#13148)
- Rapid-MLX Apple Silicon example (#12827)

### Community Patterns

**High engagement:**
- Hermes: 26 comments max (#158538 proactivity)
- OpenClaw: 32 comments (#192547 ARM64 memory)
- NanoBot: 8 comments (#7084 context leak)

**Bug responsiveness:**
- NanoBot: 3 PRs/1 bug (#4625 Claude refusal) in 1 week
- ZeroClaw: prompt cache bust fix 1 day (#11698)
- QwenPaw: Windows bugs stack, chưa systematic fix

**Documentation:**
- ZeroClaw: migration guides (#13200 Hermes→Zero)
- OpenClaw: Notion scribe request (#206845)
- Hermes: catalog rule 11 (Gmail plugin #137924)

## 6. Mức độ Trưởng thành Cộng đồng

### 🏆 Tier 1: Production-Grade
**Hermes Agent**, **OpenClaw**
- 500 PRs, established release cadence
- Multi-profile/enterprise features
- Security-first culture (credential guards, property tests)
- **Gap**: memory leaks, Windows desktop stability

### ⚡ Tier 2: Hypergrowth
**NanoBot**
- 30 PRs/day velocity
- Fast feature iteration (ACP stdio, full-text search)
- Breaking changes tolerance (JSONL retirement)
- **Risk**: critical bugs slip through (context leak #7084)

### 🛠️ Tier 3: Mature/Specialized
**ZeroClaw**
- Quality-first (property tests, crate refactor)
- Niche focus (Telegram topics, Rapid-MLX)
- Good docs (migration guides)
- **Tradeoff**: slower release cadence

### 🔧 Tier 4: Polish Phase
**QwenPaw**, **NanoClaw**
- Edge-case fixing (JSON parsing, path escape)
- Platform parity work (Windows support)
- **QwenPaw gap**: silent failures, transcript bloat
- **NanoClaw gap**: Claude refusal poison

### 💤 Tier 5: Maintenance/Dormant
**PicoClaw** (closing stale PRs), **NullClaw/IronClaw** (no activity)

## 7. Tín hiệu Xu hướng

### 📈 Emerging Patterns

**1. Security nhảy lên P0**
- Multi-profile credential isolation (Hermes #167163, OpenClaw #217336)
- Property testing cho security controls (ZeroClaw #13209)
- Docker/container hardening (Hermes mount guards #167201, #167203)
- **Insight**: sau wave adoption, teams realize security debt

**2. Memory optimization critical path**
- Gateway leaks across 3 projects (Hermes #121095, OpenClaw #182369, #197512)
- Transcript/storage bloat (QwenPaw #9061 30×, OpenClaw checkpoint prune)
- Worker cleanup (OpenClaw #159858 650 MB idle)
- **Insight**: agents run long-lived, memory leaks compound over days

**3. Windows parity effort intensifies**
- Desktop apps chưa stable (Hermes permission_denied, QwenPaw path bugs)
- Symlink/path handling edge cases stack
- **Prediction**: 2027 Q1 sẽ có focused Windows sprint hoặc drop support

**4. MCP ecosystem consolidation**
- OAuth flows, secret management, stdio mode
- Tool catalog bloat fixes (OpenClaw #216885)
- Security property tests (ZeroClaw)
- **Insight**: MCP adoption → security/performance issues surface

**5. Gateway multiplexing complexity**
- Hermes: plugin settling, checkpoint prune per-profile
- OpenClaw: memory ARM64 limits, npm update 19-min downtime
- **Trend**: multi-tenant agent architectures hit scaling walls

### 🔮 Predictions 2027 Q1

**Short-term (1-3 months):**
- Hermes: Desktop Windows bugs resolve hoặc deprecate Windows builds
- OpenClaw: Gateway memory leak fix hoặc architecture redesign
- NanoBot: Context leaking fix, v0.5.1 release
- QwenPaw: Windows support overhaul hoặc deprioritize

**Medium-term (3-6 months):**
- Security property testing becomes standard (ZeroClaw model)
- Memory profiling tools added to all projects
- MCP security best practices document emerges
- Desktop apps consolidate hoặc shift to web-first

**Technology shifts:**
- Local-first agents (NanoBot ACP stdio) gain traction
- Reasoning transparency UIs mature (NanoBot Git-history shell)
- Multi-agent/role-based access becomes table stakes
- Gateway architecture rethink (serverless, edge compute)

### ⚠️ Risk Signals

**Hermes**: Desktop Windows issues drag, community patience thin (23-26 comments/bug)
**OpenClaw**: Memory leak chưa root-cause sau 32 comments, trust erosion risk
**NanoBot**: velocity unsustainable, critical bugs slip (#7084)
**QwenPaw**: silent failures pattern, transcript bloat chưa prioritize

**Ecosystem risk**: Windows support effort vs adoption unclear - nếu <20% users Windows, có thể drop support cluster-wide.

---

**Kết luận chiến lược:**

Hermes Agent ở **Tier 1 enterprise segment**, ahead về security hardening, competitive với OpenClaw. Cần resolve:
1. Desktop Windows stability (Q1 2027 deadline)
2. Gateway memory leaks (ARM64 parity với OpenClaw)
3. Community velocity (learn từ NanoBot 30 PRs/day)

Opportunity: **property testing leadership** - adopt ZeroClaw model, differentiate qua security guarantees.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# 📊 Báo cáo OpenClaw - 2026-12-10

## 1. Tóm tắt hôm nay

Phát hành 3 beta/stable (2026.12.9-beta.2, 2026.12.7, 2026.12.6) với 209-5134 commits. Hoạt động mạnh: 30 PR mới, focus security (secrets trong MCP, role access, automation permission), memory/storage optimization, và UI fixes. Gateway memory leak (#182369, #192547, #197512) vẫn hot.

---

## 2. 🚀 Releases

### v2026.12.9-beta.2 (2026-12-09)
- **Git reinstall giữ unpushed commits** khi cài lại từ branch (#216574)
- **Auto rollback** khi system service fail start Gateway (#215144)
- **Backup bao gồm Codex state + thread history** (#216213)
- **Fix Solid runtime freeze** UI tabs (#215200)
- **SQLite 3.55** nâng cấp

### v2026.12.7 & v2026.12.6
- 209 commits (12.7), 5134 commits (12.6)
- 178-3422 PRs
- 50-217 contributors

---

## 3. 📈 Tiến độ dự án

### Security & Permissions (Ưu tiên cao)
- **#217336** [OPEN] Secrets trong MCP server env (SecretRef support) - follow-up #217315
- **#215545** [OPEN] Automation giữ access của requester, không escalate
- **#215599** [OPEN] MCP approval card hiện đủ arguments trước khi approve
- **#134446** [OPEN P1 🦞] SecretRef exec từ chối root-owned commands → macOS keychain fail

### Memory & Performance
- **#215381** [OPEN XL] Remove Dreaming khỏi stock OpenClaw (conflict với Knowledge)
- **#216885** [OPEN M] Codex: MCP tool catalog không bloat mỗi request (~17.8k tokens)
- **#205040** [OPEN P2 🦞] `transcript_events` column order gây 538x read amplification
- **#211784** [OPEN P1 🦪] Cold transcript selection 5-130s/pass (SQL không lock)
- **#217268** [OPEN P1 🐚] Cold-maintain giữ agent store 15-213s, timeout send RPCs

### UI & UX
- **#217329** [OPEN XL] Chat reading position giữ nguyên với 1 owner
- **#217230** [OPEN S] Android settings giải thích role-limited access
- **#210036** [OPEN S] Chat app link prompts giữ lại khi write fail
- **#216951** [OPEN S] Keyboard focus giữ khi retry storage check

### Codex & Sessions
- **#217332** [OPEN S] Codex yield parent turn dừng sau tools khác finish
- **#217226** [OPEN P2 🦞] Cron NO_REPLY fail khi nested native tool không có result
- **#215852** [OPEN S] Mid-turn status replies không end compacted tasks
- **#217204** [OPEN M] Knowledge không lưu old workspace facts làm user quotes

---

## 4. 🔥 Điểm nổi bật cộng đồng

### Top Issues (theo comments)
1. **#192547** [32💬 P2 🦪] Gateway startup memory trên ARM64 hosts (1 GiB limit)
2. **#181662** [17💬 P2 🦪] npm update giữ Gateway stopped ~19 phút
3. **#76493** [15💬 P2 🦞] SecretRef không được phép trong `mcp.servers[].env`
4. **#182369** [14💬 P1 🦪] Gateway RSS tăng ~0.1 GiB/h off-heap, không fire monitor
5. **#144336** [13💬 P1 🦞] Deferred config-reload restart fail: "service child cleanup identity lost"

### Trending Topics
- **Memory leaks** (#182369, #197512, #159858): Worker isolates giữ ~650 MB, MCP groups không reap
- **Telegram/Discord/WhatsApp** channels: album split (#188353), DM notifications (#217335), dmPolicy blocks (#214734)
- **Secrets management**: exec SecretRef (#134446), MCP env support (#76493, #217336)

---

## 5. 🐛 Ổn định & Bugs

### Critical (P0-P1)
- **#210913** [P0 🦪] Google AI Ultra OAuth blocked: Error 403 unverified app
- **#214279** [P0 🐚] macOS app không có menu bar/window sau launch
- **#211203** [P1 🦞] `gateway restart --safe` ENOENT crash trong createCaptureDirectory
- **#215215** [P1 🦐] Gateway child exit silent (exitCode=1) sau main-thread stalls
- **#187041** [P1 🦪] CLI trong gateway container stall main thread ~160s/invocation

### Database & State
- **#183802** [P1 🦐] Agent SQLite tx completion stall 35-61s
- **#191242** [P1 🦪] Slow SQLite commits block startup history reads → watchdog abort
- **#216232** [P2 🦞] Cron mất completed run khi verify state DB ownership fail

### Model & Providers
- **#148789** [P1 🦞] Fallback chain exhaust tất cả models khi harness-level session fail
- **#215733** (#215735 fix PR): Gemini failure load cả upstream error body (20 MiB HTML)

---

## 6. 💡 Yêu cầu tính năng

### High Interest
- **#217189** [P2 11💬 🌊] Configure model catalogs theo role/person
- **#159858** [P1 10💬 🐚] Idle worker isolates release memory (~650 MB resident)
- **#217295** [P3 2💬 🌊] Cho model biết elapsed time vs turn budget
- **#205845** [P3 2💬 🌊] Bounded low-latency dictation refinement
- **#203494** [P3 2💬 🌊] Keyboard navigation giữa sessions (Cmd+1-9, Ctrl+Tab)

### Provider & Integration
- **#217340** [NEW] Malibu model provider plugin
- **#215605** [P3 2💬] Vora Compute provider (EU OpenAI-compatible)
- **#206845** [P2 5💬 🌊] Knowledge: "Learn from Notion" scribe
- **#191921** [OPEN XL] 1Password Agentic Autofill preview

### Desktop & Mobile
- **#217270** [P2 🦞] iOS New Chat defaults agent ngoài user's role
- **#217263** [P2 L] Apple Watch UI refresh + Chinese localization

---

## 7. 📣 Phản hồi người dùng

### Pain Points
1. **Memory consumption** unbounded trên small hosts (ARM64, <2 GiB RAM)
2. **npm update downtime** ~19 phút mỗi release (#181662)
3. **Multi-agent setups**: role-based access chưa rõ ràng (#217189, #217270)
4. **Telegram albums** split vì media-group window 500 ms không đủ (#188353)
5. **Control UI sessions sidebar** chỉ hiện agent headers, không hiện session rows (#200781)

### Positive
- Git reinstall giữ uncommitted work (#216574) - đáp ứng workflows
- Auto rollback (#215144) - giảm risk khi upgrade
- 1Password autofill (#191921) - preview được chờ đợi

---

## 8. 🗺️ Backlog & Roadmap

### In Progress (linked PRs)
- **#217336** MCP stdio secrets support (stacked follow-up)
- **#217131** Plugin-contributed scribes trên Knowledge tab
- **#215545** Automation permission scoping
- **#216885** Codex MCP tool catalog bloat fix

### Queued (fix-shape-clear)
- **#216232** [P2 🦞] Cron state ownership verification
- **#200075** [P2 🦞] Deleted cron-session archives đếm làm eligible memory
- **#199463** [P2 🦞] CLI loopback toolsAllow áp dụng sau tool construction

### Needs Decision (needs-product-decision)
- **#217189** Role/person model catalog config
- **#214734** WhatsApp DM block reply message
- **#215679** opencode-go usage/quota adapter
- **#203494** Desktop keyboard nav shortcuts

### Technical Debt
- **Dreaming removal** (#215381) - conflicts với Knowledge, đang refactor
- **Column order optimization** (#205040) - 538x read amplification cần schema migration
- **Worker memory release** (#159858) - 650 MB idle workers, cần opt-in mechanism

---

## 🎯 Tổng kết

**Focus ngày 10/12**: Security hardening (MCP secrets, automation permissions), memory optimization (worker isolates, cold-storage), và UI polish (Android/iOS role access, Apple Watch).

**Risk cao**: Memory leaks (#182369, #197512), startup crashes (#214279, #215215), OAuth blocks (#210913).

**Momentum tốt**: 3 releases 2 ngày, 30 PRs active, community engagement cao trên memory/security issues.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# 📊 Báo cáo NanoBot ngày 2026-12-10

## 🎯 Tóm tắt hôm nay

Ngày làm việc cực kỳ sôi động với **30 PRs merged** (21 fixes + 9 features), tập trung vào stability và UX polish cho v0.5.1. Không có release mới nhưng có nhiều cải tiến quan trọng: MCP OAuth fixes, WebUI motion primitives, reasoning shell redesign theo Git-history style, và ACP stdio integration.

## 🚀 Releases

Không có release trong 24h qua. Chuẩn bị cho **v0.5.1** với breaking change: retire JSONL history (#7052).

## 📈 Tiến độ dự án

### Major PRs merged (30 total)

**Stability & Bug fixes (21 PRs):**
- #7098 🔴 Preserve reasoning budgets - `xhigh`/`max` cho ít budget hơn `high`, fixed
- #7096 🔴 Fix integer message IDs crash subagent reload (closes #7053) - normalize IDs trước khi tạo subagent
- #7106 Fix MCP OAuth resource parameter loss sau restart
- #7097 Test flakiness - wait for QR scan state
- #7092 QQ attachment upload timeout 5s → 120s
- #7090 IME confirmation Enter gửi draft sớm, fixed
- #7057 Idle compaction reject long sessions sai, dùng saved `_last_usage`
- #7049 Context ring placement tách khỏi `compactControls` threshold
- #7020 Split long messages không copy suffix nữa - performance boost

**Features merged (9 PRs):**
- #7050 🎉 **ACP stdio mode** - clients chạy `nanobot acp --workspace <project>` local, no gateway needed
- #7044 🔍 **Full-text search** persisted conversations + jump to matching message
- #7061 Compact group-by/filter toolbar cho chats panel
- #6909 Workspace folder picker show host locations (Windows drives, macOS volumes)
- #5405 Manual-only skill invocation - `disable-model-invocation: true`
- #7101 Built-in icons cho chat channels không có logo
- #6832 Preserve inline references khi paste attachments

**Breaking change queued:**
- #7052 Retire JSONL history cho v0.5.1 - SQLite only, không migrate nữa

### Open WIP drafts (3 PRs)

- #7102 **Reasoning Shell redesign** - Git-history trajectory style, full implementation
- #7110 Vivid translucent project folders cho attention
- #7108 Motion primitives + spatial choreography - micro-interactions polish

## 🔥 Điểm nổi bật cộng đồng

**Top issues theo engagement:**

1. **#7084** (8 comments) 🚨 **Context leaking between rooms** từ v0.5.0 - critical bug, agent trả lời chat A với context từ chat B
2. **#7019** (2 comments) Groq reject `reasoning_content` từ provider khác trong history
3. **#7100** (1 comment) Dream/Heartbeat mất run history sau gateway restart

Cộng đồng quan tâm: multi-room isolation (leak nghiêm trọng), provider compatibility, automation persistence.

## 🐛 Ổn định & Bugs

**Bugs fixed hôm nay:**
- Context leaking (#7084) - **OPEN**, chưa fix
- Integer message IDs crash (#7053) - **CLOSED** via #7096
- Reasoning budget wrong (#7098) - **CLOSED**
- MCP OAuth issues (#7104, #7105) - 2 open, 1 PR in review

**Regression caught:**
- #7098 reasoning budget - `xhigh`/`max` cho ít hơn `high`
- #7049 context ring placement - decoupled từ legacy threshold

Quality bar: test coverage tăng (#7097 fix flakiness), performance optimizations (#7020).

## 💡 Yêu cầu tính năng

**Merged:**
- ACP stdio mode (#7050) - local subprocess integration
- Full-text conversation search (#7044)
- Manual-only skills (#5405)

**Open proposals:**
- #7103 MCP OAuth CIMD support - cho servers không có open registration
- #7107 Per-conversation `x-session-affinity` cho OpenAI gateways
- #7099 Preview queued photos trước upload - **CLOSED** (không merge)

## 👥 Phản hồi người dùng

**Pain points:**
1. Context leaking (#7084) - "intermittent, rooms lose focus" - critical UX issue
2. Provider compatibility - Groq từ chối `reasoning_content` (#7019)
3. Automation reliability - Dream/Heartbeat mất history (#7100)

**Positive signals:**
- 30 PRs merged 1 ngày - velocity cao
- Detailed bug reports với reproduction steps
- Community testing bắt regressions sớm

## 🗺️ Backlog & Roadmap

**v0.5.1 prep:**
- Breaking: retire JSONL (#7052) - SQLite migration hoàn tất
- MCP OAuth stability fixes
- Context isolation fix (#7084) - highest priority

**In progress (drafts):**
- Reasoning Shell redesign (#7102) - Git-history UI
- Motion primitives (#7108) - UX polish
- Project folder attention UI (#7110)

**Themes:**
- Stability first - fix leaks, OAuth, automation persistence
- UX refinement - motion, search, visual hierarchy
- Integration depth - ACP stdio, manual skills, host locations

---

**Contributors hôm nay:** @chengyongru (10 PRs), @Re-bin (13 PRs), @yu-xin-c, @IndigoC  
**Credits refresh:** #7060 cập nhật 392 → 481 unique contributors

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo ZeroClaw ngày 2026-12-10

## 📊 Tóm tắt hôm nay

Merge 11 issues và 20 PRs. Trọng tâm: sửa performance (prompt cache bust), tăng cường bảo mật (property tests cho security controls), refactor runtime architecture (tách crates). Không có release mới.

## 🚀 Releases

Không có releases.

## 📈 Tiến độ dự án

### Runtime refactoring (2 PRs mở)
- **#13208** - Tách `zeroclaw-service` crate riêng, move restart logic vào `zeroclaw-infra`
- **#13205** - Move trust/routines/migration từ `zeroclaw-runtime` lên root crate
- **Mục đích**: giảm coupling, tái sử dụng code giữa daemon/gateway/CLI

### Performance đã fix
- ✅ **#11698** merged - System prompt rebuild mỗi turn → gây cache miss, tốn token cost
  - **Fix**: cache personality files per session, chỉ reload khi session mới
  - **Impact**: giảm prompt cache bust, tiết kiệm chi phí API

### Security hardening
- **#13209** (mới mở) - Thêm 60 property tests cho 3 security controls:
  - Shell command policy
  - Path policy  
  - SSRF/egress guard + credential scrubbing
  - **Lý do**: 3 controls này đã fix nhiều lần, cần coverage chặt

### Provider fixes
- ✅ **#12781** merged - Pair damaged tool results với remaining calls
- **#13207** (mới) - Ollama timeout bug: unset `timeout_secs` → chặn ở 120s thay vì dùng 600s default
- **#13206** (mới) - Anthropic: stream requests dài ngay cả khi turn không stream → tránh timeout

## 💬 Điểm nổi bật cộng đồng

### Telegram topics support
- ✅ **#13089** merged - `trusted_groups` giờ hỗ trợ forum topics: `chat_id:thread_id`
- Chế độ topic-only: chỉ topic được list → active, phần còn lại của group bị ignore

### Documentation expansion
- ✅ **#13200** merged - Guide migration từ Hermes Agent → ZeroClaw
- ✅ **#13148** merged - Link ZeroRouter signup trong provider catalog (có campaign tracking)
- ✅ **#12827** merged - Example config cho Rapid-MLX (Apple Silicon MLX inference server)

## 🐛 Ổn định & Bugs

### Đã fix
- ✅ **#13187** merged - Test flakiness: config lock retry thay vì guard process starts
- ✅ **#13062** merged - `op://` responsiveness check chạy trong subprocess thay vì mutate env trong tokio runtime
- ✅ **#12908** merged - Web dashboard: giữ `?q=` prompt đến khi nhấn Enter, không auto-send khi dictation pause

### Bugs còn mở
- **#12043** - `glob_search` drop matches ngoài workspace dù authorized, reject absolute patterns
- **#13178** (closed hôm nay) - ZeroCode cancel watchdog disarmed khi stream frames tới sau Esc

## 🎯 Yêu cầu tính năng

### Runtime/Skills
- **#13203** (mới) - Tắt built-in `zeroclaw-docs` skill mặc định, bật qua `builtin_skills = true` trong runtime profile
  - **Lý do**: mỗi agent gánh skill này dù không cần, tốn tokens

### ZeroCode TUI improvements
- **#11622** (open) - Hiện message times trong transcript: dividers cho day change/15min gap, duration footer cho turns ≥1 phút
- **#11501** (open) - Config UI: readable labels, bounded value previews, full field details trong Help view
- **#11502** (open) - Multi-select editors cho alias-reference arrays với schema metadata

### Security/Auth
- **#11264** (open) - Password auth provider: verify roster passwords (#8076 slice 1)

## 📢 Phản hồi người dùng

- **SOP runtime disabled warning** (#13072 merged): warn khi có `SOP.toml` nhưng SOP runtime bị tắt
- **Dashboard channel status** (#13180 fixed): channels không compiled hiện "not_compiled" thay vì red "failed"
- **Telegram forum support** request được fulfill nhanh (5 ngày từ issue → merge)

## 🗺️ Backlog & Roadmap

### Goal V1 proposal (12-slice series, nhiều PRs open)
- 7/12 đến 12/12 đang draft, chưa merge
- Tập trung: lifecycle documentation, conformance tests, RPC exposure, tool pairing enforcement

### Merge queue adoption
- **#11084** (merged) - Skills repo chuyển sang GitHub merge queue (squash, batched testing)

### Property testing expansion
- Security controls coverage tăng lên (60 tests mới)
- Pattern: test các components đã fix nhiều lần

---

**Tổng kết**: Ngày tập trung cleanup technical debt (refactor crates, fix flaky tests) và strengthen security (property tests). Nhiều community requests được fulfill (Telegram topics, migration guides). Goal V1 proposals vẫn pending.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 2026-12-10

## 🔄 Tóm tắt hôm nay

Ngày dọn dẹp backlog: đóng 4 PR cũ (3-9 tháng tuổi) và 1 issue về lỗi QQ channel auth. Không có phát triển tính năng mới hay release.

## 📦 Releases

Không có.

## 🚧 Tiến độ dự án

**4 PR đã đóng - tất cả cũ, không merge:**

- **#1558, #1551** (3/2026): merge nhiều PR fix khác, tác giả @xuwei-xy - bỏ không xử lý
- **#2516** (4/2026): tắt cron sync-rebase tự động, giữ manual trigger - @sushi30 - không merge
- **#2810** (5/2026): sync 1095 commits từ upstream + forward-port customizations (agent loop, tools reorg) - @nuestraai - không merge

**Xu hướng:** đang loại bỏ các PR outdated thay vì merge. Có thể fork này ít maintain hoặc đang consolidate trước khi sync upstream lớn.

## 💬 Điểm nổi bật cộng đồng

Issue #3472 có tương tác (5 bình luận, đóng 2026-12-09):
- Lỗi QQ channel auth error 11241
- Root cause: botgo v0.2.1 expect resty v2.6.0, nhưng project pull resty v2.17.1 → header format incompatible
- Tag [stale] → đóng không fix

Không có PR hay issue nào khác có nhiều 👍 hay discussion.

## 🐛 Ổn định & Bugs

**#3472 - QQ channel auth fail:**
- Lỗi: `Authorization header format error (11241)`
- Nguyên nhân: dependency version conflict (botgo cũ + resty mới)
- Trạng thái: đóng là stale, chưa fix
- Impact: QQ channel integration bị break

Các PR fix khác (#1344, #1342, #1341, #1331, #1428, #1422, #1417) được reference nhưng không merge → bug vẫn tồn tại.

## ✨ Yêu cầu tính năng

Không có feature request mới trong ngày.

## 📣 Phản hồi người dùng

@redbrotherchen báo lỗi QQ channel (issue #3472) nhưng bị mark stale và đóng. Phản hồi âm: bug report bị ignore.

## 🗺️ Backlog & Roadmap

Không rõ roadmap. Dấu hiệu:
- Nhiều PR cũ đóng không merge
- Issue bug được mark stale thay vì fix
- PR #2810 có sync upstream lớn (1095 commits) nhưng không merge

**Khả năng:** fork đang inactive hoặc maintainer chuyển sang strategy khác (merge toàn bộ upstream thay vì cherry-pick).

---

**Kết luận:** ngày maintenance cleanup, không có development. QQ channel integration vẫn bị lỗi chưa fix.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 2026-12-10

## 1. Tóm tắt hôm nay

Không có release. Hoạt động tập trung vào sửa bug Claude safeguard refusal (#4663, #4660, #4640) - vấn đề làm chat bị "poison" sau khi Claude từ chối phản hồi. 3 PR mới mở, 1 đóng, bot refresh image chạy 5 lần.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**Bug fixes quan trọng:**

- **#4663** (mới): Xử lý refused turn sạch. Stop reason "refusal" từ Claude bị hiểu nhầm là reply chưa gửi → poll loop retry vô hạn. Fix: kết thúc turn đúng cách, route message qua send_message.

- **#4660** (mới): Phục hồi Claude chat sau safeguard refusal. Vấn đề: refused turn ở lại transcript → Claude chuyển sang fallback model → tất cả turn sau chạy lại history đó → refusal lặp lại. Fix: rewind continuation về parent của refused turn.

- **#4640** (đóng): Trùng với #4660, đã close.

**Hardening & maintenance:**

- #4522: Restamp đọc file agent-writable qua descriptor không theo symlink (security)
- #4484: Update cutover check disk space trước khi stop service (tránh kill agent khi disk đầy)
- #4559: CI fail khi channels install version khác skills pin

**Features:**

- #4442: `/add-antigravity` skill cho Google Antigravity CLI + Gemini models

**Channels:**

- #3837, #3838: Fix Signal adapter (attachments, DM routing, outbound queue) + docs

**Bot activity:**

- nanoclaw-image-refresh[bot] mở 5 PR refresh image hardened cho v2026.11.0

## 4. Điểm nổi bật cộng đồng

**Issue #4625** - bug làm chat Claude chết sau 1 lần refusal, chỉ hồi khi gửi `/clear`. Đang triage, chưa resolve. Trigger 3 PR sửa trong ngày (#4663, #4660, #4640).

Không có issue/PR nào có interaction cao (reactions, comments).

## 5. Ổn định & Bugs

**Critical:**

- **Claude refusal poison** (#4625): 1 safeguard refusal → tất cả message sau fail cho đến khi `/clear`. Có 2 PR đang fix (#4663, #4660).

**Medium:**

- **#3457**: Session DB UNIQUE constraint crash khi retry delivery cùng message ID → duplicate message. 1 comment, chưa fix.

**Security/hardening:**

- #4522: Agent-writable files có thể exploit symlink/named pipe → restamp đọc sai data. PR đang review.

## 6. Yêu cầu tính năng

**#4442**: Thêm Antigravity provider (Google Gemini). PR đang open, chưa merge.

## 7. Phản hồi người dùng

Issue #4625 report từ @glifocat - user WhatsApp hỏi unlock speaker → Opus 5.5 từ chối → mọi message sau fail. Bug ảnh hưởng UX nặng (phải clear session).

#3457 report từ @DawoudIO - duplicate message khi network retry. Chưa có follow-up từ maintainer.

## 8. Backlog & Roadmap

Không có thông tin roadmap public.

**Backlog ưu tiên** (inferred):

1. Merge fix Claude refusal (#4663 hoặc #4660)
2. Close #4625
3. Fix session DB unique constraint (#3457)
4. Merge hardening PR (#4522, #4484, #4559)
5. Review Antigravity provider (#4442)
6. Signal adapter fixes (#3837, #3838)

---

**Xu hướng**: Team focus vào stability (5/16 PR open là hardening/fix). Bot refresh image liên tục → chuẩn bị cho security patch hoặc dependency update. Claude safeguard issue trigger response nhanh (3 PR trong 1 tuần).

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

# Báo cáo QwenPaw 2026-12-10

## 📋 Tóm tắt hôm nay

Ngày fix bugs phân tán - 30 PR chờ merge, hầu hết size/S, focus vào edge-case handling (JSON parsing, path escape, null coercion). Zero release. Hot issues: transcript storage bloat 30×, QQ channel silent failures, Windows path bugs stack và làm vỡ file delivery.

## 🚀 Releases

Không có.

## 📊 Tiến độ dự án

**Merged gần đây:**
- #9166: Recover missing conversations vào task mới - fix lỗi "New Task" không navigate được khi chat fail mount
- #9161: Thêm GLM-5.3/5.4 context windows vào Zhipu catalog - fix fallback về 128k mặc định
- #9131: Fix CI Nightly 203 regressions

**PR chờ merge (đáng chú ý):**
- #9154 (XXL): Pluggable session storage - thêm extension point cho storage backends ngoài SQLite
- #9159 (XXL): Recover legacy migrations - join incomplete imports lại, validate sources, replace disposable storage
- #9171 (XXL): Scope channel config reloads - relax full-directory SHA checks, giải quyết #9099 (graceful reload fail)
- #9082 (XXL): Welcome appearance settings page - custom greeting/description, restore-to-defaults

**Trend:** Hệ sinh thái ổn định dần - không còn big feature, chủ yếu polish edge cases và developer experience (Windows support, error visibility, config flexibility).

## 🔥 Điểm nổi bật cộng đồng

**#9061 - Transcript bloat 30× (203 MB → 6 GB):**  
Sau upgrade 2.3.1b2, per-chat transcript DBs phình to khủng khiếp. 1 chat đơn ăn 5.7 GB. Issue đã close nhưng chưa thấy fix PR → cộng đồng có thể vẫn đang observe.

**#8962 - QQ channel reconnect crash:**  
Websocket cleanup error làm supervisor exit vĩnh viễn, worker ready nhưng disconnected. PR #8963 fix minimal QQ-only - không touch upstream framework. Issue note: complete self-healing design chỉ là suggestion, chưa implement.

**#9178 - Windows symlink privilege:**  
2 app unit tests fail `WinError 1314` trên Windows khi contributor không có symlink privilege. Chặn local pytest run → barrier cho Windows contributors.

**#9099 - Channel config reload fail:**  
Edit `agent.json` channel config trigger graceful reload nhưng fail với `SOURCE_REVISION_MISMATCH` / `CHANNEL_DRAIN_TIMEOUT`, phải restart manual. PR #9171 đang fix.

## 🐛 Ổn định & Bugs

**Critical:**
- #9100: `send_file_to_user` fail trên Windows - `\\?\` prefix bị corrupt thành `/?/` và pass staging directory thay vì file → channels không deliver được file
- #9172: QQ inbound attachments download fail được swallow silent, message vào session với empty body → user thấy "gửi ảnh nhưng bot nhận empty"
- #8696: Workspace path có `#` làm attachment resolve fail - Windows URI encoding issue

**Medium:**
- #9181: Local server OOM rejection report sai là "context length exceeded", không retry
- #9180: Tool calls recovered từ `<tool_call>` text đều được id `text_call_0` → chỉ call đầu execute, còn lại drop
- #9176: Windows mypy fail trên shutdown parent PID narrowing - `int | None` type không narrow được
- #9175: Chat keyboard smoke test assert trước khi history mount xong

**Low:**
- #8880: Skill scanner mode `warn` cho CRITICAL findings pass through, scan timeout cũng fail open
- Stack JSON parsing bugs (#8915, #8917, #8905, #8907, #8909, #8911, #8930-#8933) - hầu hết đã có PR fix

## 💡 Yêu cầu tính năng

**#9179 - Harden skill scanner:**  
Request thêm detection cho disguised prompt injection (invisible/lookalike chars) và remote-payload scripts. Hiện tại scan chỉ catch plain phrases.

**#9154 - Pluggable session storage:**  
Đang implement extension point cho storage backends - cho phép thay SQLite bằng providers khác (Redis, Postgres...).

**#8732 → #9082 - Welcome appearance settings:**  
Request custom welcome greeting/description - PR đang implement slice đầu với override + restore defaults.

## 💬 Phản hồi người dùng

**Pain points lặp lại:**
- **Silent failures phổ biến** - QQ attachments (#9172), file delivery (#9100), skill scan (#8880) đều swallow errors không log
- **Windows second-class citizen** - path bugs (#9100, #8696), symlink privilege (#9178), mypy issues (#9176) chặn contributors
- **Graceful reload không graceful** - channel config change fail reload (#9099), disabled provider không fallback (#8579 → #8825)

**UX requests:**
- #9173: Chat UI tool-call consistency - collapsed steps styling không đồng nhất
- #8630: Partial channel update reset `enabled` về default → channel tắt silent
- #8628: Model fallback metadata - không biết model nào actually answered khi fallback

## 📅 Backlog & Roadmap

**Immediate (có PR):**
- Pluggable storage (#9154)
- Welcome customization (#9082)  
- Channel reload stability (#9171)
- Legacy migration recovery (#9159)

**Near-term (có issue, chưa PR):**
- Transcript storage optimization (#9061)
- Skill scanner hardening (#9179)
- Windows path handling overhaul (nhiều related issues)

**Long-term speculation:**
- Self-healing channel reconnect framework (noted trong #8962 nhưng chưa commit implement)
- Storage backend ecosystem (pluggable foundation đã có, provider implementations chưa thấy)

---

**Tín hiệu tổng quan:** Dự án đang polish stability và developer experience sau khi core features đã settle. Focus chuyển từ "build new things" sang "make existing things robust trên mọi platform". Windows support và silent-failure visibility là 2 theme lớn nhất tuần này.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*