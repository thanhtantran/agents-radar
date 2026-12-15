# Bản tin Hệ sinh thái Hermes Agent 2026-12-15

> Issues: 99 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-15 02:00 UTC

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

# Báo cáo Hermes Agent - 2026-12-15

## 📊 Tóm tắt hôm nay

Release v1.0.4 ra mắt với 480 commits kể từ v1.0.3. Team đẩy 7 PR mới trong 24h qua, tập trung vào bảo mật browser, cron rehearsal, và project isolation. Activity cao: 30 PR mở, 99 issues đang track.

## 🚀 Releases

**v1.0.4** (2026-12-14)
- Patch release tổng hợp 146 PRs từ v1.0.3
- Desktop apps (macOS/Windows/Linux), Microsoft Store, CLI, Docker, Cloud
- Note chi tiết đầy đủ ship với v1.1.0

## 🔨 Tiến độ dự án

**PRs nổi bật hôm nay:**

- **#170178** - Browser shield cho sign-in/payment pages: giữ credentials khỏi model's view cho đến khi user cho phép
- **#170175** - Cron rehearsal: test job supervised trước khi chạy unattended, tránh fail bất ngờ
- **#170154** - Project-only recall: cô lập history/memory trong project (⚠️ chưa verify đủ, chưa dùng cho confidential data)
- **#169744** - Spend allowance: giữ budget cho scheduled jobs, hold subagents vào 1 limit

**Merged gần đây:**
- #168742 - `/compress` dùng summary đã prepare sẵn, không tính lại
- #166983 - Desktop git reads không chạy programs từ repo config (security fix)
- #94839, #94840, #122186 - Desktop UX fixes từ contributor Nicolas-Formenton

**Xu hướng:** Strong focus security (browser shield, git safety) + cost control (spend allowance) + productivity (cron rehearsal, compression speed).

## 💬 Điểm nổi bật cộng đồng

**Top issues theo comments:**

1. **#137924** (28 comments) - Plugin credentials route cho Google Workspace tokens, catalog rule 11 compliance
2. **#163051** (14 comments) - Desktop redesign regression tracker: bugs/UX problems sau #152168
3. **#130797** (12 comments) - Slow CLI/gateway startup sau v0.21.4 canary trên multi-profile host

**User pain points:**
- Desktop session switch block 2s per git call trên Windows (#151348)
- computer_use fail macOS: bundled driver signature rejected (#167160)
- Gateway startup trả full maintenance cost mỗi spawn (#168049)

## 🐛 Ổn định & Bugs

**Critical fixes pending:**

- **#170001, #170019, #170002, #170083** - Gateway lifecycle bugs: terminal close resolve sai turn, Discord bot không recover replies, adapter reconnect kill progress bubbles, killed ACP editor leave turn alive
- **#169993** - Tool progress stop sau adapter reconnect
- **#169307** - Model identity sai: 1.0.3 fabricate "Claude Opus 5" thay vì đọc metadata

**Platform-specific:**
- Windows: streaming dies sau event-loop abort WinError 995 (#132606)
- macOS: cua-driver signature issue (#167160)
- SSH/remote: file browser ignore `terminal.cwd` (#136999)

## 💡 Yêu cầu tính năng

**New features merged/in-progress:**

- #170158 - Interrupted routines stay trong run history, marked "Interrupted"
- #169731 - `/review second <route>` cho frozen second opinion
- #158310 - Cut reasoning loop restating itself mid-stream
- #123388 - Pluggable smart router cho per-turn model selection (needs-decision)

**User requests:**
- #114691 (7 👍) - Terminal thin client connect remote gateway
- #68768 - Configurable webhook signature headers per route
- #115402 - Desktop session project assignment UX cải thiện

## 📢 Phản hồi người dùng

**Positive signals:**
- v1.0.4 canary builds available 24h trước stable
- Multi-platform support maintained (macOS arm64/x64, Windows, Linux)

**Pain points:**
- Performance: multi-profile host slow (#130797, #168049)
- UX: Desktop redesign regressions tracked trong #163051
- Confusion: model identity fabrication (#169307)
- Auth: Nous subscription invalidated monthly (#159178)

## 🗺️ Backlog & Roadmap

**High-priority (P1-P2) open issues:**
- 10 P1 issues (không list trong data)
- 36 P2 issues tracked

**Notable needs-decision items:**
- #123388 - Smart routing architecture
- #115402 - Desktop project assignment defaults

**Technical debt:**
- Context compression stability (#136540 - verbatim quotes drop)
- Multi-platform compatibility (#125062 - uv.lock issues)
- Windows-specific quirks (#113667, #143704)

**Security sweep in progress:**
- `sweeper:risk-security-boundary` tag: 4 open issues
- `sweeper:risk-session-state` tag: 6 open issues

---

**Tín hiệu chính:** Team maintain high velocity (7 PR/day), balance features vs. stability. Security hardening active (git safety, browser shield). Desktop UX debt được address. Performance bottlenecks tracked nhưng chưa resolve. v1.1.0 notes sắp ship detail đầy đủ cho 480-commit window.

---

## So sánh hệ sinh thái chéo

# Báo cáo So sánh Hệ sinh thái AI Agent - 2026-12-15

## 1. 🌍 Tổng quan hệ sinh thái

Hệ sinh thái AI agent 2026 split 2 tier rõ:

**Production-grade** (Hermes, OpenClaw, QwenPaw): 
- Activity cao (7-10 PR/day)
- Multi-platform ship
- 3-track release (stable/beta/LTS)
- Security hardening active
- Cộng đồng report chi tiết

**Experimental/Stalled** (PicoClaw, NullClaw, IronClaw):
- Security holes chưa patch
- Maintainer silent
- Fork fragmentation
- 0 release history

**Mid-tier** (NanoBot, Zeroclaw, NanoClaw):
- Niche focus (offline-first, enterprise daemon, edge device)
- Moderate velocity
- Technical audience

---

## 2. 📊 Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Activity/Day | Cộng đồng | Trạng thái |
|-------|--------|-----|----------|-------------|-----------|-----------|
| **Hermes Agent** | 99 | 500 | 3 | 7 PR merged | 28 comments/issue | 🟢 Active |
| **OpenClaw** | 90 | 500 | 3 | 10+ PR | 32 comments top | 🟢 Active |
| **QwenPaw** | 21 | 32 | 0 | 5 issues closed | Multi-lang | 🟡 Growing |
| **NanoBot** | 10 | 24 | 1 | 10 PR merged | Low noise | 🟢 Stable |
| **Zeroclaw** | 9 | 50 | 0 | Arch refactor | Internal | 🟡 Refactor |
| **NanoClaw** | 5 | 15 | 0 | 7 merged | Bot-driven | 🟡 Hardening |
| **PicoClaw** | 8 | 7 | 0 | 0 (5 CVE open) | Fork notice | 🔴 Unmaintained |
| **NullClaw** | 3 | 1 | 0 | 0 (3 CVE open) | Security only | 🔴 Silent |
| **IronClaw** | 3 | 0 | 0 | 0 (3 CVE open) | Zero response | 🔴 Dead |

---

## 3. 🎯 Vị thế Hermes Agent

### Leadership signals

**Velocity**: 7 PR/day, 480 commits trong release window → top-tier momentum

**Security-first**: 
- Browser shield cho credentials
- Git safety hardening  
- Spend allowance control
- Project isolation

**Production-ready**:
- Multi-platform (macOS/Windows/Linux/Cloud)
- Microsoft Store distribution
- Cron rehearsal (test supervised trước unattended)
- Context compression tối ưu

**Community health**:
- 28 comments trên top issue (#137924)
- Chi tiết bug report (profile switching 2s, gateway lifecycle)
- Contributor merge (Nicolas-Formenton desktop fixes)

### So với competitors

**vs OpenClaw**: 
- Hermes ship features faster (browser shield, cron rehearsal NEW)
- OpenClaw focus stability (3-track release, LTS backport)
- OpenClaw có ARM64 memory issue, Hermes không report tương tự

**vs QwenPaw**:
- Hermes enterprise-focused, QwenPaw consumer-friendly (Homebrew, GUI polish)
- Hermes có cloud/gateway architecture, QwenPaw desktop-first
- QwenPaw China market strong (SiliconFlow provider), Hermes global

**vs Niche players**:
- NanoBot: offline-first specialist, Hermes connectivity-required
- Zeroclaw: daemon architecture, Hermes desktop/cloud hybrid
- NanoClaw: edge device target, Hermes full-stack

**vs Stalled projects**:
- PicoClaw/NullClaw/IronClaw có CVE chưa fix → Hermes security audit proactive
- Fork fragmentation (PicoClaw) vs unified Hermes repo

### Weakness signals

**Performance debt**:
- #130797: slow startup multi-profile host
- #168049: gateway maintenance cost mỗi spawn
- Windows session switch 2s block (#151348)

**UX regressions**:
- #163051: desktop redesign tracker 14 comments
- Model identity fabrication (#169307)

**Auth friction**:
- #159178: Nous subscription invalidated monthly

---

## 4. 🔧 Hướng kỹ thuật chung

### Convergence patterns

**1. Security hardening epidemic**

Toàn bộ active projects đang patch trust boundaries:
- **Hermes**: browser shield, git config safety
- **OpenClaw**: session admission, authority loss
- **NanoClaw**: update cutover disk check
- **Zeroclaw**: OIDC refresh, command approval
- **QwenPaw**: AppContainer, path traversal

Stalled projects (PicoClaw, NullClaw, IronClaw) có CVE cluster:
- Command injection (shell escape, approval bypass)
- Fail-open hooks
- Path traversal

→ **Trend**: Security shift từ optional thành mandatory. Projects không patch = chết.

**2. Memory/session management**

Shared pain point:
- **OpenClaw**: session state loss, compaction deadline
- **Zeroclaw**: Qdrant delete-before-upsert data loss
- **Hermes**: context compression, recall isolation
- **NanoBot**: session optimization, checkpoint size

→ **Trend**: Long-context sessions cần transactional memory backend, không chỉ append-only log.

**3. Multi-platform tax**

Windows-specific issues everywhere:
- **Hermes**: event-loop stall, SSH file browser
- **OpenClaw**: RedirectionGuard crash, Scheduled Task priority
- **QwenPaw**: verbatim path, AppContainer stdio, GBK codepage
- **NanoClaw**: WhatsApp relink

macOS edge cases:
- **Hermes**: cua-driver signature
- **QwenPaw**: Homebrew PATH, icon size

→ **Trend**: Cross-platform CI insufficient. Need device farm hoặc bất platform support.

**4. Cost control emergence**

**Hermes**: spend allowance cho scheduled jobs
**Zeroclaw**: cost limit override
**OpenClaw**: baseline replay spawn 5,323 Git processes

→ **Trend**: Token cost tracking từ nice-to-have → core feature. Autonomous agents cần budget guard.

**5. ACP/multi-runtime chaos**

**OpenClaw**: ACP deadlock, session admission, auth fallback
**NanoBot**: subagent → background session refactor

→ **Trend**: Agent-to-agent protocol chưa stable. Mỗi project tự implement = fragmentation.

---

## 5. 🔍 Điểm khác biệt

### Chiến lược phát triển

| Aspect | Hermes | OpenClaw | QwenPaw | Niche (NanoBot/Zero/Nano) |
|--------|--------|----------|---------|---------------------------|
| **Release cadence** | Aggressive (v1.0.4 sau 480 commits) | Conservative (3-track) | Beta-heavy | Patch-driven |
| **Feature velocity** | High (browser shield, cron NEW) | Moderate (stability focus) | High (GPU, storage plugins) | Low (fix > feature) |
| **Security posture** | Proactive (shield, isolation) | Reactive (backport patches) | Catching up (AppContainer) | Variable |
| **Platform strategy** | Cloud-first + desktop | Desktop + gateway | Desktop-first | Specialized (offline/daemon/edge) |
| **Community model** | Open + enterprise | Community-driven | China + global | Small/internal |

### Tính năng đặc trưng

**Hermes uniqueness**:
- Browser shield (sign-in/payment credentials cô lập)
- Cron rehearsal (supervised test trước unattended)
- Project-only recall (history isolation)
- `/compress` prepared summary

**OpenClaw uniqueness**:
- 3-track release (stable/beta/LTS)
- ARM64 gateway support (dù có memory issues)
- Extended-stable backport

**QwenPaw uniqueness**:
- Pluggable session storage (Redis/Postgres-ready)
- Local engine + GPU controls
- Reranker model center
- China-market providers (SiliconFlow)

**NanoBot uniqueness**:
- Bundled vocab (offline-first)
- WebUI reconnect restore reply
- Blur-in streaming

**Zeroclaw uniqueness**:
- Goal Mode (chuỗi 12 PR phụ thuộc)
- Daemon-held OIDC refresh
- Background sessions promotable

### Technical debt patterns

**Hermes**: Performance (multi-profile slow, gateway spawn cost), UX regressions

**OpenClaw**: Concurrency (event loop, multi-agent), platform quirks, ACP integration

**QwenPaw**: React state management (stale closures), validation strictness, local model setup UX

**Zeroclaw**: Memory backend edge cases (Qdrant, SQLite), runtime architecture split

**NanoClaw**: Update mechanism holes (data loss risk), dependency lag (signal-cli)

---

## 6. 👥 Mức độ trưởng thành cộng đồng

### Tier 1: Production communities

**Hermes** (🟢 Mature):
- 28 comments top issue
- Chi tiết repro (profile switching timing, gateway lifecycle)
- Contributor merge (Nicolas-Formenton)
- Pain point articulate (subscription invalidation, model identity)

**OpenClaw** (🟢 Mature):
- 32 comments top issue
- Performance capture attached (50-min trace, 1,094 stalls)
- Workaround sharing (ACP form vs URL mode)
- Patient iteration (waiting on author tags)

**QwenPaw** (🟡 Growing):
- Multi-language engagement (China + global)
- Many first-time contributors
- Platform-specific reports (Windows/macOS edge cases)
- Beta verification weak (issue #9208 no activity)

### Tier 2: Technical communities

**NanoBot** (🟡 Niche):
- Low noise (10 issues, quality over quantity)
- Offline-first focus (bundled vocab)
- Frustration express (#7184 "disappointed")

**Zeroclaw** (🟡 Internal):
- Complex architecture discussion (runtime split)
- Security-focused (Tardfyou reports)
- Small team, high expertise

**NanoClaw** (🟡 Bot-driven):
- Dependabot active
- Internal testing (glifocat bug reports)
- 0 community discussion

### Tier 3: Dead/dying

**PicoClaw** (🔴 Forked):
- Maintainer silent 8+ months
- Community split (original vs fork)
- Security researcher only activity

**NullClaw** (🔴 Silent):
- 3 CVE, 0 response
- PVR disabled → public disclosure forced

**IronClaw** (🔴 Dead):
- 3 CVE, 0 comment, 0 reaction
- Zero community signal

### Community health indicators

| Indicator | Hermes | OpenClaw | QwenPaw | Niche | Stalled |
|-----------|--------|----------|---------|-------|---------|
| Repro quality | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐ |
| Maintainer response | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐ |
| Contributor diversity | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐ |
| Knowledge sharing | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐ |
| Patience level | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | N/A |

---

## 7. 📈 Tín hiệu xu hướng

### Short-term (Q1 2027)

**1. Security consolidation**

Active projects sẽ complete security hardening sprint:
- Hermes: browser shield ship stable
- OpenClaw: session state fixes merge
- QwenPaw: AppContainer + path traversal patch

Stalled projects sẽ fork hoặc die:
- PicoClaw fork (afjcjsbx) gain traction hoặc fragment
- NullClaw/IronClaw abandoned nếu maintainer không response

**2. Performance optimization wave**

Multi-profile, gateway spawn, event loop issues được prioritize:
- Hermes #130797, #168049
- OpenClaw #217697, #192547
- QwenPaw #6380, #6430

→ Cloud-native architecture hoặc local-first architecture sẽ diverge rõ.

**3. Multi-runtime shakeout**

ACP/Codex/native integration chaos sẽ:
- Standards emerge (1-2 protocol win) hoặc
- Fragmentation deepen (mỗi project tự protocol)

OpenClaw ACP issues (#206954, #213785) là canary.

**4. Windows platform tax**

Projects không invest Windows compatibility sẽ lose enterprise market:
- Hermes/OpenClaw/QwenPaw đang patch Windows quirks
- Niche players (NanoBot offline, Zeroclaw daemon) có thể skip

---

### Mid-term (2027)

**1. Consolidation phase**

3-5 projects survive:
- **Leaders**: Hermes, OpenClaw (production-grade)
- **Specialists**: 1-2 niche (offline/edge/enterprise daemon)
- **Dead**: Stalled projects không patch security

**2. Enterprise adoption criteria locked**

Must-have features crystallize:
- Multi-platform (Windows/macOS/Linux)
- Security audit passed
- Cost control built-in
- LTS track available
- Multi-tenant support

Hermes + OpenClaw closest. QwenPaw consumer play.

**3. Agent-to-agent protocol standardize**

ACP hoặc successor protocol stable:
- Session handoff reliable
- Auth profile delegation clear
- Form elicitation không deadlock

Projects không support = isolated ecosystem.

**4. Local vs Cloud split deepen**

**Cloud-native** (Hermes gateway, OpenClaw multi-agent):
- Scale to 100+ concurrent agents
- Shared memory/knowledge base
- Enterprise SSO/RBAC

**Local-first** (NanoBot offline, edge device):
- Bundled models
- No internet dependency
- Privacy-focused

Hybrid approach (Zeroclaw daemon + cloud) might win middle market.

**5. Memory backend maturity**

Transactional memory required:
- Zeroclaw Qdrant data loss (#13377) type bugs unacceptable
- SQLite too slow for large context
- Redis/Postgres session storage standard (QwenPaw #9154 lead)

---

### Long-term (2028+)

**1. AI agent OS emerge**

Winner-take-most trong mỗi tier:
- **Enterprise**: 1 dominant (Hermes candidate)
- **Consumer**: 1 dominant (QwenPaw China play strong)
- **Niche**: 2-3 specialists survive

**2. Security baseline raise**

CVE-free requirement:
- Public security audit report required
- Penetration test results published
- Bug bounty program active

Stalled projects = security liability, không adoption.

**3. Multi-modal integration**

Voice, vision, embodied agents:
- Hermes computer_use foundation
- QwenPaw GPU controls ready
- Offline voice (NanoBot direction)

**4. Cost predictability demand**

Enterprise không accept unbounded token cost:
- Budget enforcement strict
- Model routing optimization
- Caching aggressive

Hermes spend allowance early mover advantage.

**5. Regulation impact**

EU AI Act, China regulations:
- Audit trail mandatory
- Human-in-loop required cho high-risk
- Data residency enforcement

Projects với compliance features (Hermes isolation, OpenClaw LTS) win regulated markets.

---

## 🎯 Kết luận chiến lược

### Hermes Agent positioning

**Strengths**:
- Velocity cao (7 PR/day)
- Security proactive (browser shield, isolation)
- Production-ready (multi-platform, Microsoft Store)
- Enterprise-focused (cost control, project isolation)

**Risks**:
- Performance debt (multi-profile slow, gateway spawn)
- UX regressions (desktop redesign)
- Auth friction (subscription invalidation)

**Recommendation**:
1. Clear performance backlog (P1 issues) trong Q1
2. Desktop UX debt sprint
3. Publish security audit report (differentiate vs stalled projects)
4. Push ACP standardization (leadership opportunity)

### Ecosystem health

**Healthy**: Hermes, OpenClaw, QwenPaw  
**Watch**: NanoBot, Zeroclaw, NanoClaw (niche viable nếu focus)  
**Avoid**: PicoClaw, NullClaw, IronClaw (security risk)

**Winner profile 2027**: Multi-platform, security-audited, cost-controlled, với active community >1000 users và LTS track.

Hermes trajectory: **on track** nếu clear performance + UX debt. OpenClaw competitor chính. QwenPaw China market threat nếu expand global.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw 2026-12-15

## 1. Tóm tắt hôm nay

Ngày bận rộn: 3 release extended-stable (v2026.11.33, v2026.12.11, v2026.12.12-beta.3), 90 issue mở, 500 PR đang xử lý. Tập trung vào stability: sửa crash-loop, memory leak, session state. Cộng đồng report nhiều bug về ACP integration, Windows performance, mobile UX.

---

## 2. Releases

### v2026.12.11 (stable)
- 226 commits, 164 PR, 67 contributor
- Chính: persistent reasoning cho GPT-6.3 Astra, gateway reconnect, priority send during restart
- Fix: compaction deadline restore, tool result delivery post-compaction

### v2026.12.12-beta.3 (beta)
- Tiếp tục polish persistent reasoning
- Gateway recovery improvements
- Control UI reconnection logic

### v2026.11.33 (extended-stable/LTS)
- Gateway-only release
- Backport security patch, stability fix từ 2026.12.x
- Cho user muốn ổn định hơn bleeding-edge

**Ý nghĩa**: Dự án chạy 3-track release (stable, beta, LTS) → sản phẩm mature. Focus vào reliability sau growth phase.

---

## 3. Tiến độ dự án

### High-priority work (P1/P0)

**Session state & messaging**:
- #135704: iMessage reflection bypass echo cache → lose message (P1, 🦞 diamond)
- #217697: Gateway stall từ repeated models.list RPC (P1, crash-loop)
- #167280: Stop on Codex turn stall session 6 phút (P1, session-state)
- #222571: Session admission fail cho non-live run (P1, 🦐 gold) → NEW, block cron/cross-session send

**ACP integration issues**:
- #206954: Form elicitation trong ACP thread deadlock (P1, message-loss)
- #213785: ACP client về idle trước khi reply xuất hiện history (P2 → P1?)
- #222803: Gateway admission miss existing ACP sessions (P2, NEW)

**Security/Auth**:
- #212504: System event turn lose send authority (P1, security + message-loss)
- #143417: OAuth MCP server auth từ Control UI (P0, UX-blocker)

### Xu hướng phát triển

**Stability sprint**: 15+ PR về crash-loop, memory, event-loop stall. Ví dụ:
- #192547: Gateway memory on ARM64
- #152846: Windows 60s event-loop stall
- #210705: Skill Workshop fork OOM

**Windows platform focus**: 5+ issue/PR về Windows-specific (RedirectionGuard crash, Scheduled Task priority, update staging slow).

**Mobile polish**: iOS/Android UX fixes (#222784 iOS setup button, #222723 Android Bluetooth audio, #220219 iOS YouTube embed).

**ACP ecosystem maturation**: Nhiều bug về session handoff, auth profile fallback, form elicitation → feature mới chưa ổn định.

---

## 4. Điểm nổi bật cộng đồng

**Top interaction issues**:

1. **#192547** (32 comments): ARM64 Gateway memory limit → crash before first response. User @vincentkoc detail reproduction với 1 GiB limit, V8 tuning.

2. **#135704** (9 comments): iMessage reply bypass echo cache → duplicate send. @lamkan0210 provide repro với `reply_to_guid` edge case.

3. **#217697** (6 comments): Multi-agent Gateway (30 agents, 10 parallel) → main thread stall 1,048s. @alexph-dev attach 50-minute capture với 1,094 stalls.

**User pain points rõ ràng**:
- Memory constraint trên edge device
- Multi-agent concurrency chưa scale
- iMessage integration edge case

**Positive signal**: User willing invest effort vào detailed repro → cộng đồng engaged.

---

## 5. Ổn định & Bugs

### Critical crashes/hangs
- **Gateway crashes**: RedirectionGuard trên Windows SSH (#222026), ARM64 OOM (#192547, #210705)
- **Event loop stalls**: 60-68s trên Windows (#152846), models.list spam (#217697)
- **Session deadlock**: ACP form elicitation (#206954), Codex Stop hang (#167280)

### Data loss risks
- iMessage echo bypass (#135704) → duplicate send
- Send authority loss (#212504) → refused send still deliver
- Broadcast group break Telegram send (#222794) → NEW, block non-default accountId

### Performance degradation
- Windows update staging 40+ min (#215040)
- Gateway 3x slower từ Scheduled Task (#222704)
- Baseline replay spawn 5,323 Git processes (#222681)

**Pattern**: Nhiều issue về concurrency (event loop, multi-agent), platform-specific (Windows I/O, ARM64 memory), edge case (iMessage, ACP handoff).

---

## 6. Yêu cầu tính năng

### High-demand features

**#143417** (P0, 1👍): OAuth MCP server auth từ Control UI. Currently require terminal access → UX blocker cho non-technical user.

**#218515** (P2): Decision model skip idle proactive check. Heartbeat successor chạy khi scratch checklist empty → waste token.

**#220404** (P2): iOS side chat không interrupt agent. Control UI có, mobile chưa → user muốn hỏi progress mà không stop agent.

### Quality-of-life improvements
- #222218: Remove bundled Dreaming (2,974 candidate, 0 promotion → dead feature)
- #221329: Stop repeated compaction khi tools alone vượt threshold
- #221773: Review public template script trước enable (security UX)

**Insight**: Feature request ít (3-4 notable), focus vào polish existing. User muốn reliability hơn new feature.

---

## 7. Phản hồi người dùng

### Frustration areas

**Setup friction**:
- #222784: iOS setup code paste → "Searching…" confuse user, không rõ phải tap Connect
- #222757: Orphan update capture không retire được → permanent clutter

**Unclear behavior**:
- #210718: tools.media.models fail silent khi fallback succeed
- #217317: Empty response retry show generic error, không try fallback
- #222495: CLI update qua Gateway record sai trigger

### Positive patterns

**Detailed bug reports**: User như @alexph-dev, @stealthybear provide performance capture, stack trace, repro step → high quality input.

**Workaround sharing**: #206954 có user note về form vs URL elicitation mode.

**Community patience**: Issue có nhiều "waiting on author" tag → user accept iteration.

---

## 8. Backlog & Roadmap

### Immediate priorities (inferred từ P1/P0 label)

1. **Session reliability** (5+ P1 issue): Fix admission, Stop hang, authority loss
2. **ACP stability** (3+ issue): Session handoff, auth fallback, form deadlock
3. **Gateway performance** (crash-loop tag): Memory, event loop, Windows I/O
4. **Security boundary** (security-sensitive-changed tag): OAuth MCP, role model limit

### Near-term work (inferred từ PR activity)

**Memory system refactor** (#222218 XL PR): Remove Dreaming, preserve manual import. Big change, merge-risk 🚨 compatibility.

**Native Claude worktree** (#215636 XL PR): Isolated Git worktree với tool authority carryover. Security-sensitive, needs careful review.

**ACP session management** (#222441 XL PR): List/resume/fork ACP agent own sessions. Close gap với native client.

### Long-term themes

**Multi-runtime maturity**: ACP, Codex, native → need better session handoff.

**Platform parity**: Windows, mobile gap với macOS/Linux desktop.

**Scale optimization**: Multi-agent concurrency, memory on edge device.

**Explicit roadmap**: Không có public roadmap document trong data. Infer từ issue milestone, PR merge-risk tag.

---

## Kết luận

OpenClaw trong consolidation phase: 3-track release (stable/beta/LTS), ít feature mới, nhiều stability fix. Cộng đồng active report edge case (iMessage, ACP, Windows). Team focus đúng hướng: reliability trước growth. 

Main risk: ACP integration chưa ổn, Windows performance lag, session state bug có potential data loss. Nếu team clear backlog P1 issue trong 2-3 sprint, product sẽ đạt production-ready level cho enterprise adoption.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot ngày 2026-12-15

## 1. Tóm tắt hôm nay

Phát hành patch v0.5.1 tối ưu long-context sessions và offline capability. Mở 1 PR fix CLI crash từ Rich markup. Hầu hết hoạt động tập trung ngày 14/12 (merge 10+ PR, đóng 4 issues).

## 2. Releases

**v0.5.1** (14/12):
- **Offline token counting**: bundle `cl100k_base` vocab → không cần fetch Azure Blob khi cold start
- **Session optimization**: reuse stable prompt content giữa tool calls, checkpoint nhỏ hơn khi recovery
- **WebUI reconnect**: restore in-progress reply khi reconnect
- **Streaming polish**: line numbers hiện ngay khi code stream, mobile layout fix clipping + rotation lock

Giải quyết triệt để offline failures (#2145, #3647) và mobile UX regressions.

## 3. Tiến độ dự án

### Merged ngày 14/12 (10 PR)
- **#7297**: bundle cl100k_base → offline-first
- **#7288**: restore file paths cho uploaded images, fix message.media regression từ #6720
- **#7298**: PWA respect Android rotation lock (fix chromium FULL_SENSOR override)
- **#7299**: language picker không bị clip ở mobile 320px
- **#7308**: Blur-in streaming + live reading preview (paced reveal)
- **#7312**: code line numbers hiện ngay khi stream
- **#7310**: blend "Show more" tab vào folded message
- **#7309**: shell runner prompt khi command lặp cùng result liên tiếp
- **#7317**: roll live activity timers như subtask timers
- **#7319**: README point to v0.5.1

### Open PR quan trọng
- **#7321** (mở 15/12): fix Rich markup crash khi reasoning chứa `[/\]` (#7316) → render literal text thay vì markup
- **#7306**: rebuild subagents thành background sessions trên AgentLoop (-7,343 LOC) → supersede #7023 với clean-slate approach
- **#216**: A2A protocol support (mở từ 06/02) → agent-to-agent communication, stale 10 tháng

### Xu hướng
Consolidation phase: giảm LOC (-289 Python LOC trong #7023, -7,343 LOC trong #7306), tối ưu core loop thay vì thêm features.

## 4. Điểm nổi bật cộng đồng

- **#7184** (8 comments): unified sessions bị xóa không thông báo rõ ràng → user thất vọng vì breaking change không prominent trong changelog
- **#4231** (4 comments): request `model` parameter cho spawn tool, cho phép subagent dùng model khác main agent
- Mobile regressions (#7283, #7284, #7285) → fix nhanh trong 1 ngày

## 5. Ổn định & Bugs

### Critical fixes ngày 14/12
- **Offline failure**: token counter fetch Azure fail ở cold start → bundled vocab
- **Image forwarding regression**: model thấy PNG nhưng không có path để forward → restore file paths
- **CLI crash**: Rich markup error với `[/` trong reasoning → pending fix #7321

### Open bugs
- **#7311**: `sessions.clear()` giữ lại idle summary trong next system prompt
- **#7314**: MCP tool với chỉ structuredContent trả về "(no output)"
- **#7315**: streaming channels duplicate text + extra LLM call sau `message()` với media
- **#7313**: fallbackModels clamp context window về smallest preset, không warning → sessions uncompactable

## 6. Yêu cầu tính năng

- **#4231**: spawn tool nhận `model` param cho subagent override
- **#7306**: subagents thành promotable background sessions (UI có thể promote subtask lên foreground chat)

## 7. Phản hồi người dùng

**Tích cực**:
- Mobile fixes nhanh (rotation lock, language picker clipping)
- Offline capability mạnh hơn

**Tiêu cực**:
- #7184: "Really disappointed" về unified sessions removal, changelog note quá nhỏ
- Mobile WebUI có nhiều papercut (3 issues cùng lúc)

## 8. Backlog & Roadmap

**Near-term** (dựa trên open PR):
1. Subagent architecture overhaul (#7306) → single execution model, promotable sessions
2. Settings catalog unification (#7303, #7304) → gateway-owned catalog thay vì dual-fetch
3. MCP structuredContent support (#7314)

**Long-term stale**:
- A2A protocol (#216) → 10 tháng không merge, có conflicts
- Exec session fixes (#6426, #6427) → 2 tháng, có conflicts

**Pattern**: team ưu tiên polish existing features (streaming UX, mobile, offline) hơn new protocols/integrations.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo Zeroclaw ngày 2026-12-15

## 🎯 Tóm tắt hôm nay

Zeroclaw tập trung refactor kiến trúc runtime, triển khai Goal Mode V1 (chuỗi 12 PR phụ thuộc), sửa lỗi data loss nghiêm trọng ở Qdrant memory backend. Hoạt động chính: tách runtime thành crate nhỏ, polish ZeroCode TUI, xử lý OIDC refresh cho device session.

## 📦 Releases

Không có release mới trong 24 giờ qua.

## 🚀 Tiến độ dự án

### Kiến trúc & Refactor
- **#13334** [MERGED]: Di chuyển config-backed provider wiring ra khỏi runtime → tách rõ composition layer
- **#12697** [TRACKER]: Split `zeroclaw-runtime` thành crate nhỏ hơn - đang tiến hành, 7 comment, consensus về scope
- **#13346**: Đề xuất placement cho 8 V4 live config consumer - đang review

### Goal Mode (chuỗi phụ thuộc 12 PR)
Stack PR phụ thuộc lớn nhất trong dự án:
- **#11884-#11889**: Core Goal Mode V1 - RPC commands, tool pairing, policy fence, accounting (proposals 7-12/12)
- **#12973-#13092**: Post-launch fixes - Anthropic rejection fallback, timestamp resolution
- **#12995-#13371**: Objective editing, start paused, ask_user pause với ZeroCode selector
- **#13373**: Worker turn context fix - đang draft

Toàn bộ stack vẫn OPEN, chưa merge PR nào → chờ review đồng loạt hoặc rủi ro rebase lớn.

### Security & Auth
- **#13378**: OIDC refresh + sign-out RPC cho device session - triển khai ADR-017
- **#13262**: Fix `auto_approve` không được dùng như command approval cho scheduling tool
- **#12707** [TRACKER]: Daemon-held OIDC refresh grant - đang coordinate

### Runtime Features
- **#13385**: Rebuild eligible knowledge tool giữa các turn - detect config change
- **#13386**: Gateway loopback port handoff - smooth reload không downtime
- **#13387**: Expand V4 file update boundaries - 14 global scheduling/heartbeat/retention config

### ZeroCode TUI
- **#13380**: Polish TUI chrome, borderless layout, theme-painted navigation - full responsive
- **#12515** [MERGED]: Fix typed prompt và stored time sau reload chat
- **#11502**: Multi-select editor cho alias-reference array - needs author action

### Channels
- **#13384**: Fix WeChat CLI login alias persistence - shared directory, alias reuse

## ⚠️ Ổn định & Bugs

### Nghiêm trọng (S0 - data loss)
- **#13377** → **#13381** [FIX]: Qdrant memory update xóa note cũ trước khi upsert → failed write mất data
  - Root cause: DELETE trước PUT, không transactional
  - Fix: DELETE sau PUT success, upsert vào temp point ID mới rồi cleanup

### Degraded (S2)
- **#13309**: Note chứa snapshot key heading bị split thành 2 memory khi recovery
- **#13379**: SQLite `memory clear` bị restore lại từ snapshot cũ khi `memory reindex`
- **#13382**: Landlock sandbox report available trên kernel không support → command chạy không confinement

## 💡 Yêu cầu tính năng

- **#13383**: Add `@reboot` cron job type - run once khi service start (giống agent harness khác)
- **#11589**: Cost limit override cho operator - `cost.allow_override` đã document nhưng chưa implement
- **#11620** [CLOSED]: Show message time trong ZeroCode transcript - đã merge

## 👥 Phản hồi người dùng

- Nhiều issue về memory backend edge case (#13377, #13309, #13379) → cần stability pass
- Request về live config reload (#13346, #13387) → user cần hot-reload không restart daemon
- WeChat channel alias management (#13384) → multi-account scenario đang pain point

## 📋 Backlog & Roadmap

### V1 Goal Mode
- 12-PR stack đang chờ merge, roadmap tracker #10341 coordinate V1/V2/V3
- V3 vẫn là RFC, chưa approve

### Runtime architecture
- Tracker #12697: Split runtime crate - đã có analysis, cần consensus về module boundary
- Placement exception #12234: Multi-registry utility đặt tạm ở plugin, chờ skills extraction

### Security
- ADR-017 OIDC refresh implementation (#12707, #13378) đang tiến hành
- Command approval fix (#13262) đã merge

### Cleanup
- **#13314**: Xóa uncalled `load_skills_with_open_skills_settings` wrapper - technical debt

---

**Nhận xét**: Dự án đang parallel nhiều công việc lớn (Goal Mode stack, runtime refactor, security hardening). Goal Mode V1 stack 12 PR chưa merge tạo dependency hell risk. Memory backend có nhiều edge case data loss/corruption cần priority fix.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 2026-12-15

## 🔥 Tóm tắt hôm nay

Security team tìm 5 CVE nghiêm trọng: command injection bypass, fail-open hooks, unscoped session manager. Community đóng 6 stale PR sau 8-9 tháng. Dự án chính vẫn unmaintained, fork active tại afjcjsbx/picoclaw nhận traction.

## 📦 Releases

Không có.

## 🚀 Tiến độ dự án

**Security critical (hôm nay):**

- #3500 [PR] Block inline-code exec (`bash -c`, `python3 -c`, `curl|sh`) - CVE-2026-36045 đã có patch
- #3493 LLM control `command_confirm: true` bypass `allow_command=false` 
- #3494 ExecTool PTY write/send-keys skip guard, global session manager leak cross-channel
- #3495 HookManager.BeforeTool fail-open (crash/timeout → continue anyway)
- #3496 Outbound drain hold global lock → stall all channels
- #3497 Worker queue close race → send-on-closed panic
- #3498 Single dispatcher block slow destination → delay unrelated channels
- #3499 Gateway reload orphan media refs, file leak

**Xu hướng:** 
- Security audit phát hiện architectural flaw cluster (manager lock contention, fail-open policy, trust boundary hole)
- Không có maintainer response, chỉ có external security researcher @Tardfyou và @LeonardoDiasRR report

**Stale cleanup:**
- 6 PR đóng (#2516, #3478, #1555, #1551, #2810, #2363) - 4-9 tháng tuổi, không merge

## 💬 Điểm nổi bật cộng đồng

#3417 (8 comments) - @afjcjsbx fork notice: "original repo unmaintained, fork đang active". Thread có discussion về migration path, security patch forward-port. Community split giữa chờ upstream vs chuyển sang fork.

## 🐛 Ổn định & Bugs

**Critical security cluster:**
- 3 CWE-863 (authorization bypass): tool execution guard incomplete
- 2 CWE-636/862: fail-open hooks, missing cron authorization
- 3 concurrency bugs: lock contention, queue closure race, send-on-closed panic
- 1 resource leak: media store swap orphan refs

**Root cause pattern:** Trust LLM-supplied flags (`command_confirm`, `action="run"`), partial guard coverage, shared mutable state under coarse lock.

Không có maintainer triage. Security PR #3500 chưa review.

## ✨ Yêu cầu tính năng

Không có.

## 📣 Phản hồi người dùng

#3417: "Repo died, need maintained fork". 8 người discuss migration. Sentiment: frustrated với upstream silence, cautious về fork fragmentation.

Security issues không có user discussion - chỉ technical report.

## 🗓️ Backlog & Roadmap

Không có roadmap. Issue backlog tồn đọng, maintainer không active.

Fork tại github.com/afjcjsbx/picoclaw claim sẽ maintain, nhưng chưa có public roadmap.

---

**⚠️ Risk:** 5 high-severity security issue chưa fix trong main repo. CVE-2026-36045 có patch nhưng chưa merge. Concurrency bugs risk production stability. User nên theo dõi fork hoặc apply patch thủ công.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 2026-12-15

## 1. Tóm tắt hôm nay

Ngày bận rộn với 7 PR merged, tập trung fix bugs nghiêm trọng về update cutover và Claude chat recovery. Bot tự động tạo 3 PR cho dependency updates và hardened images. Không có release mới.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**PRs merged (7):**

- **#4484** - Fix update cutover check disk space trước khi stop service, giải quyết #4478. Trước đây cutover stop service rồi mới check disk → downtime + mất turns nếu hết dung lượng.
- **#4660** - Fix Claude chat bị break sau safeguard refusal (#4625). Refused exchange giờ bị loại khỏi transcript, chat không còn stuck ở fallback model.
- **#4680** - Fix WhatsApp relink (không có chi tiết).
- **#4628** - Fix OpenCode startup plugin install kill first turn. Plugin install block event loop ~1 phút, giờ chạy background không block.
- **#4645, #4593, #4595** - Dependency bumps (TypeScript, Node, GitHub Actions).

**PRs đang mở (8):**

- **#4683** - Fix critical: cutover không còn restore snapshot cũ đè lên data mới (#4605). Nếu cutover fail → rollback start old service → health check fail → update vẫn mở. Cutover thứ 2 restore snapshot cũ → mất data mới. Fix: track highest snapshot mtime, refuse restore nếu service đã chạy sau snapshot đó.
- **#4674** - Upgrade OneCLI 1.45 → 3.3.1 với bug fixes và migration path.
- **#4681** - Teams owner click approval card bị refuse vì click IDs thiếu `teams:` prefix, comparison fail.
- **#4679** - Update signal-cli 0.14.9 → 0.14.11 (bot tạo). Version cũ hơn 3 tháng sẽ stop working.
- **#4684, #4682** - Hardened image refreshes (bot).
- **#4678, #4677, #4643, #4676** - Dependency updates pending.

**Xu hướng:** Sprint fix stability issues. Update mechanism có nhiều edge cases nguy hiểm (data loss, downtime) đang được patch dần.

## 4. Điểm nổi bật cộng đồng

Không có issue/PR nào có tương tác cao (hầu hết 0 reactions). Team nhỏ, internal fixes nhiều hơn community engagement.

## 5. Ổn định & Bugs

**Critical bugs fixed:**
- Update cutover gây downtime không cần thiết (#4478 → #4484)
- Safeguard refusal break Claude chat session (#4625 → #4660)
- OpenCode container first turn chậm (#4628)

**Critical bugs open:**
- **#4605** - Data loss risk nếu retry cutover. Fix pending (#4683).
- **#4681** - Teams approvals broken do ID mismatch.
- **#4679** - signal-cli outdated, có thể stop working.

**Rủi ro:** Update system vẫn có holes. #4683 chưa merge nhưng urgent.

## 6. Yêu cầu tính năng

Không có feature request mới. PRs đều là fixes hoặc upgrades.

## 7. Phản hồi người dùng

Không có discussion hoặc feedback rõ ràng. Issues từ internal testing (@glifocat nhiều bug reports chi tiết).

## 8. Backlog & Roadmap

Không có roadmap công khai. Backlog hiện tại:
- Fix #4605 (data loss) - highest priority
- Fix #4681 (Teams approvals)
- Update signal-cli (#4679)
- Merge OneCLI upgrade (#4674)
- Review dependency updates

**Nhận xét:** Dự án đang phase "harden production" sau v2026.11.0 release. Focus stability over features. Update mechanism cần refactor để tránh edge cases nguy hiểm.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# Báo cáo NullClaw - 2026-12-15

## 🔴 Tóm tắt hôm nay

Nhà nghiên cứu bảo mật @Tardfyou báo cáo 3 lỗ hổng nghiêm trọng: bypass sandbox qua ScheduleTool, bypass trim tool-name, và spoofing basename. Dependabot nâng Alpine 3.24→3.25. Không có release.

## 📦 Releases

Không có.

## 🚧 Tiến độ dự án

**Pull Requests:**
- #1099: Bump Alpine Docker base image 3.24→3.25 (dependabot, chưa merge)

**Issues nghiêm trọng (3 lỗ hổng bảo mật):**

1. **#1102 - ScheduleTool sandbox bypass**: 
   - CronScheduler thiếu sandbox policy
   - Agent có thể schedule command tùy ý không giới hạn
   - Thiếu validation thời gian/frequency
   - Rủi ro: persistent backdoor, resource exhaustion

2. **#1101 - Asymmetric trim bypass**:
   - Tool name validation chỉ `.trim()` đầu vào
   - Không trim tool definition
   - Attacker inject whitespace vào tool definition → bypass blacklist
   - Rủi ro: gọi tool bị cấm qua whitespace padding

3. #1100 - **Input redirection basename spoofing**:
   - Chỉ kiểm tra `basename()` cho file redirection
   - Không validate full path
   - Attacker dùng `../../etc/passwd` bypass check
   - Rủi ro: đọc file ngoài workspace

**Xu hướng**: Lộ ra thiết kế bảo mật chưa đủ chặt. Tool validation, sandbox enforcement, path traversal cần hardening.

## 🔥 Điểm nổi bật cộng đồng

Không có. 3 issues bảo mật chưa có reaction hay comment nào. GitHub PVR bị tắt, researcher buộc public file.

## 🐛 Ổn định & Bugs

**Critical security issues cần fix gấp:**
- Sandbox policy cho scheduled commands
- Symmetric trim cho tool name validation  
- Full path canonicalization cho file operations
- Enable GitHub Private Vulnerability Reporting

**Maintenance:**
- Alpine 3.25 chờ merge (thường patch CVEs)

## ✨ Yêu cầu tính năng

Không có feature request mới.

## 💬 Phản hồi người dùng

Không có discussion/feedback trong 24h qua. 3 security issues chờ phản hồi từ maintainer.

## 🗺️ Backlog & Roadmap

Không có roadmap công khai trong data. 

**Ưu tiên ngắn hạn (suy từ issues):**
- Hardening tool execution sandbox
- Security audit cho agent capabilities
- Path traversal protection
- Input validation layer

**Khuyến nghị:**
1. Enable GitHub PVR ngay
2. Assign security issues cho core team
3. Release security patch trong vòng 7 ngày
4. Viết threat model cho agent tool system

---

**Mức độ nghiêm trọng**: 🔴 HIGH - 3 lỗ hổng có thể dẫn đến RCE, data exfiltration, và persistent compromise. Cần response khẩn.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# Báo cáo phân tích IronClaw - 2026-12-15

## 🔴 Tóm tắt hôm nay

@Tardfyou báo cáo 3 lỗ hổng bảo mật nghiêm trọng trong commit `b0b999d`. Toàn bộ liên quan approval mechanism bị bypass và shell injection risk. Không có PR/release mới - dự án đang im lặng trong khi security issues chưa response.

## 📦 Releases

Không có.

## 📊 Tiến độ dự án

**Nguy cơ cao - Zero activity trên security reports:**

- 3 issues critical mở trong vòng 24h
- 0 comment, 0 reaction từ maintainers
- 0 PR sửa chữa
- Xu hướng: Stalled hoặc team chưa thấy báo cáo

## 🔥 Điểm nổi bật cộng đồng

**Không có interaction.** Issues từ single contributor (@Tardfyou), không có community engagement. Red flag cho dự án:
- 0 upvotes dù severity cao
- 0 discussion dù là security bugs
- Cho thấy user base inactive hoặc team không public triage process

## 🐛 Ổn định & Bugs

**Ba lỗ hổng CWE-level:**

### #8181: Shell Injection via Single-Quote Escape
- **CWE-636, CWE-863** 
- File: `shell_core.rs:306-314,418,448`
- Vấn đề: Code treat `\` như escape char trong single-quote (sai spec POSIX sh)
- Hậu quả: Attacker inject commands qua crafted strings
- Severity: **HIGH** - command injection vector

### #8180: Approval Bypass via global_auto_approve
- **CWE-636, CWE-863**
- Files: `auto_approve.rs:43,96-102`, `profile_gate.rs:391-399`
- Vấn đề: `global_auto_approve` default=true, evaluate trước `ApprovalPolicy` và `OrgPolicyConstraints`
- Hậu quả: User bypass organization security policies
- Severity: **CRITICAL** - policy enforcement broken

### #8179: Approval Gate Exemption Relies on Model Output
- **CWE-862**
- Files: `builtin_capability_policy.toml:50-60`, `trace_commons.rs:81-109,516-563`
- Vấn đề: `builtin.trace_commons.onboard` exempt khỏi approval gate, trust model-controlled `confirmed=true` flag
- Hậu quả: LLM có thể tự authorize filesystem/network write operations
- Severity: **CRITICAL** - untrusted input controls authorization

**Common pattern:** Authorization logic có thiết kế flaws. Không phải bugs đơn giản mà là architectural security issues.

## 💡 Yêu cầu tính năng

Không có.

## 💬 Phản hồi người dùng

Không có feedback ngoài security reports. Community silent hoặc không tồn tại.

## 🗺️ Backlog & Roadmap

Không có thông tin public. Priority nên là:

1. **Immediate:** Patch 3 security issues
2. **Short-term:** Security audit toàn bộ approval/authorization flows
3. **Long-term:** Public security response policy

---

**⚠️ Warning flag:** 24h im lặng trên critical security issues không normal cho active project. Hoặc team chưa review, hoặc private triage, hoặc dự án unmaintained.

</details>

<details>
<summary><strong>Qwen-Paw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# Báo cáo QwenPaw - 2026-12-15

## 📊 Tóm tắt hôm nay

Không có release mới. Hoạt động tập trung sửa bugs Windows/macOS và cải thiện UX Console. 32 PR mở, 21 issue - tỷ lệ issue đóng tăng (5 đóng trong ngày). Team đang xử lý nhiều edge case kỹ thuật (Windows path, AppContainer, IPv6).

---

## 🚀 Tiến độ dự án

### PR quan trọng đang review:

**#9207** - Background task lifecycle (Console)  
- Chuyển `_bg_tasks` dict thành persistent task object
- Thêm ownership, cancellation, artifacts, notifications
- Cho phép users theo dõi/hủy long-running task

**#9154** - Pluggable session storage  
- Cho phép thay SQLite bằng provider khác (Redis, Postgres, etc)
- Workspace-scoped, config qua `session_storage.backend`
- Extension point only - chưa ship provider cụ thể

**#8472** - Reranker model center  
- Mirror embedding model center cho reranker
- Multi-query precision test thay vì single binary check
- Persistent verification history

**#8804** - Startup performance  
- Lazy load Anthropic/Gemini SDK (chỉ load khi dùng)
- Match static routes trước dispatcher
- Giảm thời gian từ `qwenpaw app` → first reply

### Xu hướng:

- **Windows compatibility**: 6 PR sửa Windows-specific issues (paths, AppContainer, codepage)
- **macOS polish**: Icon size fix (#9264), Homebrew PATH fix (#9212)
- **Console UX**: Clear input after send (#9260), tool label alignment (#9248), chunk URL crash (#9268)
- **Platform expansion**: Session storage pluggability, GPU controls (#8648)

---

## 🔥 Điểm nổi bật cộng đồng

### Issues nhiều activity:

**#9253** - SiliconFlow API key reject  
- Built-in provider hard-code `sk-` prefix, thực tế SiliconFlow issue `pk-` keys
- User từ China report - affects both China & International endpoints
- Cần hotfix config

**#9125** - StreamIdleTimeoutError không retry  
- 30s idle timeout terminate conversation dù đã output một phần
- `_wrap_stream` không retry sau first content
- Session kết thúc với `UNKNOWN_AGENT_ERROR`

**#9256** - Memory model picker infinite loop  
- ReMeLight model selector loop `/api/models` mỗi ~100ms
- Never finish loading
- Root cause: recreate `onPick` callback mỗi render

**#9257** - Session stuck sau 100-iteration cap  
- ReAct loop cut off → hint block trong `user` message
- Msg validation fail mọi request tiếp theo
- Session permanently unusable

---

## 🐛 Ổn định & Bugs

### Critical fixes merged/in-review:

**Windows**:
- #9197: Verbatim path (`\\?\`) corruption trong file:// URLs
- #9254: CheckNetIsolation output decode (GBK codepage)
- #9255: AppContainer stdio (NUL device & named pipes fail)
- #9171: Channel config reload stall (SHA check too strict)

**macOS**:
- #6831: Homebrew ffmpeg not found (PATH missing `/opt/homebrew/bin`)
- #4412: App icon oversized trong Dock (cần safe-area margin)

**Console**:
- #9268: Chat history crash khi chunk served với/không version query
- #9260: Input không clear sau send
- #9258: Input giữ text cho đến khi response về (regression #9033)

**Agent/Memory**:
- #9263: Persisted hint block break Msg validation → session unusable
- #9261: Memory model picker infinite loop

### Pattern nhận thấy:

- **Windows path handling**: nhiều component chưa handle verbatim prefix, special filenames (CON, NUL)
- **React state management**: inline callbacks → stale closure/infinite re-render
- **Validation strictness**: SHA checks, Msg validation quá strict → legitimate operations fail

---

## 💡 Yêu cầu tính năng

**#9267** - Per-session model selection cho Codex  
- Hiện tại model là agent-scoped → thay agent = thay tất cả sessions
- Request: session-level model override
- Use case: test khác model trong cùng agent

**#4086** - Auto backup theo schedule  
- Hiện có manual backup
- Request: cron-like scheduled backup
- Low priority (2 👍)

**#8648** - Local engine + GPU controls  
- Console UI cho local LLM engines (llama.cpp, MLX)
- GPU selection & monitoring
- Auto-update cho engines
- Large PR (size/XL), đang review

---

## 👥 Phản hồi người dùng

### Positive:

- #6775: User lo ngại malware (false positive), team phản hồi nhanh với security report link
- Community active report edge cases → nhiều first-time contributors

### Pain points:

**Installation/Setup**:
- #7660: Installation failed (no detail - đã đóng)
- #6380: NAS (HDD) update takes 1.5 hours vs SSD 5-10 mins
- #6430: Startup hang ~85s trên Tauri desktop

**Desktop UX**:
- #8560: Window always-on-top che fullscreen apps (2.3.0-beta.2)
- #4182: Không set được default agent trong desktop version

**Stability**:
- #1445: `nohup copaw app` crash Alibaba ECS (2C2G lightweight)
- #4704: App crash sau upgrade macOS Tahoe 26.5

### Developer experience:

- Nhiều Windows/macOS platform-specific issues → cross-platform testing chưa đủ
- Local model setup (Whisper, ffmpeg) confusing → cần better diagnostics
- Error messages không rõ ràng (#9252, #9251: clarify plugin test host errors)

---

## 📋 Backlog & Roadmap

### Từ PR activity:

**Short-term** (sắp merge):
- Windows compatibility fixes (paths, AppContainer)
- Console UX polish (input clear, label alignment, chunk URL)
- macOS icon + PATH fixes

**Mid-term** (in review):
- Pluggable session storage (#9154)
- Background task lifecycle (#9207)
- Reranker model center (#8472)
- Startup performance (#8804)

**Long-term** (planning):
- Local engine + GPU controls (#8648)
- PowerContext v1.6.2 support (#8376)
- AgentScope 2.0.11 bump (#8467)

### Technical debt visible:

- **Testing**: nhiều platform-specific bugs → cần CI coverage cho Windows/macOS edge cases
- **Documentation**: local model setup (Whisper/ffmpeg) không rõ
- **State management**: React hooks tạo nhiều stale closure bugs
- **Validation**: quá strict ở nhiều chỗ (SHA, Msg, API keys)

### Release cadence:

- Beta 3 (v2.3.1-beta.3) vừa ra ngày 11/12
- #9208: installation verification issue - 0 comments, chưa ai verify
- v2.3.1 stable release notes đang update (#9262)

---

## 🎯 Insight

**Strengths**:
- Team responsive với bug reports
- Many first-time contributors → healthy community
- Clear PR structure (size labels, review status)

**Concerns**:
- Windows/macOS edge cases nhiều → cần automated cross-platform tests
- Console state management bugs recurring → consider state machine pattern
- Local model setup UX poor → cần setup wizard hoặc better diagnostics
- Beta verification process weak (issue #9208 no activity)

**Recommendation**:
- Priority 1: Windows path handling (affects file attachments, history replay)
- Priority 2: Console input state fixes (#9258, #9260 - UX regression)
- Priority 3: Session stuck bug (#9257 - data loss risk)

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*