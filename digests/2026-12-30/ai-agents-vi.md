# Bản tin Hệ sinh thái Hermes Agent 2026-12-30

> Issues: 120 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-30 02:00 UTC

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

# Báo cáo Hermes Agent 2026-12-30

## 📊 Tóm tắt hôm nay

Release canary v1.1.2 (29/12). Team fix 10+ PR trong 24h, focus bảo mật + stability. Nhiều bug credential leak, compaction edge case, platform integration.

## 🚀 Releases

### canary.20261229T064713Z-v1.1.2
- Build December 29
- Desktop update (DMG macOS ARM64, MSIXBUNDLE Windows x64)
- Stability patches, security hardening
- Incremental improvements trên v1.1.1

## 🔧 Tiến độ dự án

### Security fixes (ưu tiên cao)
- **#179560** mask credentials trong vision/video error messages → API key leak khi provider refuse call
- **#179546** mask credentials trong `cli.exec` output → provider keys visible trong RPC response
- **#179112** `hermes doctor` output leak API keys khi connection check fail
- **#178618** tool result quoted `/steer` markers bypass prompt injection defense

### Platform bugs
- **#179563** Discord relay retry malformed stored chat labels (JSON object keys → label text)
- **#179562** Desktop stored reply adoption loses leading chars khi whitespace mismatch
- **#176291** Windows Store v1.1.1 message_agent delivery works nhưng notification exit 126
- **#179473** DeepSeek trên OpenRouter 400s — Hermes send unsigned thinking block trong Anthropic Messages format

### Core behavior improvements
- **#177118** strip synthetic "Attached Context" footer khỏi compaction user quotes
- **#167918** TUI `@` completion walk breadth-first (non-git folders) → tìm được file trong shallow folders
- **#177685** Desktop terminal restored history mất trên Windows (ConPTY clear screen khi replay)

### Infrastructure & tooling
- **#179548** kanban auto-stop rework after 3 consecutive review rejections (prevent infinite loop)
- **#179180** saved corrections expire khi corrected file updated (avoid stale feedback)
- **#179536** refuse bundle tên trùng built-in command (`/review`)

## ⚠️ Ổn định & Bugs

### Critical open issues
- **#91097** (11💬) Windows Scheduled Task không restart được gateway watchdog → `wscript.exe` launches VBS, task monitor process cha không phải gateway
- **#74885** (9💬) Desktop update loop — `git reset --hard` destroy local commits → infinite "behind origin" cycle
- **#160525** (7💬, CLOSED) Gateway follow-up load wrong profile transcript khi restored profiles share session ID → cross-profile data leak
- **#108163** (5💬, CLOSED) Smart approvals max_tokens=16 không đủ cho reasoning models → empty guardian answer → escalate everything
- **#87036** (5💬) Sticky composer reasoning_effort no safety valve → un-clearable, 400 mọi new session nếu model không support

### Platform-specific
- **#177496** (5💬) macOS kanban dispatch max_in_progress=None → spawn whole backlog once
- **#135036** (3💬) Windows launcher ACL-denied interpreter probe raises PermissionError thay vì treat "not bound"
- **#14897** (2💬, CLOSED) WSL `hermes dashboard` không open browser → xdg-open fail

## 💡 Yêu cầu tính năng

### High-value
- **#14853** (8💬, 6👍) Multi-agent Discord collaboration — history injection + cascade prevention (3 specialized instances, shared channels)
- **#14821** (7💬, 1👍) Named/resumable sessions cho cron jobs → avoid 72 new sessions/day cho every-20-min job
- **#141451** (6💬, 8👍) Pause button kanban board → stop in-progress tickets khi adjust provider load params
- **#165036** (6💬) Shared persistent browser profile selectable per task (local=true honor browser.user_data_dir)

### Medium priority
- **#172200** (4💬, 1👍) Mobile Android "Read replies aloud" toggle (parity với Desktop)
- **#174487** (4💬) Auto-update plugins without success popup (mỗi profile raise sticky notice)
- **#171543** (3💬) Hide automatic plugin update notices trong multi-profile setups (clients không muốn thấy technical messages)
- **#127962** (3💬) Distribute Desktop qua WinGet + Microsoft Store (simpler distribution)

## 👥 Phản hồi người dùng

### Pain points
- **Multi-profile setups**: noise from redundant notifications (#174487, #171543) → 7 profiles = 7 update popups
- **Credential visibility**: nhiều code paths leak keys trong error messages → security audit revealed gaps
- **Cron session bloat**: every invocation = new session → storage + cost explosion (#14821)
- **Discord/Slack multi-agent**: no history injection → agents blind to each other's work (#14853)

### Platform integration issues
- **Windows**: scheduled task restart broken (#91097), ACL handling fragile (#135036), terminal history loss (#177685)
- **Ollama Cloud**: vision models 500 on /v1/chat/completions (#14592) → need native /api/chat adapter
- **OpenRouter**: DeepSeek 400s với Anthropic Messages format (#179473)

### Positive signals
- Strong PR velocity — 10+ merged/active trong 24h
- Quick security response — credential leak patches shipped same day discovered
- Cross-platform coverage — macOS, Windows, Linux, WSL, Docker fixes parallel

## 📝 i18n Progress

Thai translation effort continues (10+ issues open):
- Messaging platforms (Discord, Email, Feishu) #15021
- Getting Started docs #14636
- Features (Hooks, Memory, MCP) #15002, #15003
- Automation guides #15040

## 🛣️ Backlog & Roadmap

### Architectural refactors (open)
- **#75734** Extract authorization cluster khỏi DiscordAdapter (9,841 lines god-file)
- **#20821** Realtime activity ledger (opt-in turn logging)
- **#30939** Propagate chat completion model to Codex provider

### Security hardening in-flight
- Mask credentials across all error paths (vision, CLI, doctor, tool results)
- Prompt injection defense — quoted `/steer` markers sanitization
- Cross-profile session isolation improvements

### Platform expansion
- MCP integration improvements (#15003 docs)
- Webhook ignored actors filter (#42301)
- Persistent browser profiles (#165036)

---

**Trend**: Team shift từ feature velocity → stability + security. Nhiều 1-2 năm issues được CLOSED trong tuần qua. Credential leak audit comprehensive. Desktop Windows experience receiving attention.

---

## So sánh hệ sinh thái chéo

# Báo cáo So sánh Hệ sinh thái AI Agent - 2026-12-30

## 1. 🌍 Tổng quan hệ sinh thái

Ecosystem split rõ: **production clusters** (Hermes, OpenClaw) ship liên tục, fix security aggressive. **Experimental pods** (NanoBot, Zeroclaw) iterate architecture, slow release. **Inactive projects** (NullClaw, IronClaw) dead. **Niche players** (PicoClaw, NanoClaw) solve specific use cases.

30/12 là ngày **hardening**: 6/9 projects đóng security bugs. Zero new features across all. Focus: credential leaks, shell bypasses, race conditions, context isolation.

## 2. 📊 Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Hot Issues | Community | Trạng thái |
|-------|--------|-----|----------|------------|-----------|------------|
| **Hermes Agent** | 120 | 500 | 1 (v1.1.2) | 11 (91K, 74K Windows) | 🔥🔥🔥 High | Production sprint |
| **OpenClaw** | 199 | 500 | 1 (v2026.12.23) | 47 (185K context), 32 (181K update) | 🔥🔥🔥 Active | Stability phase |
| **NanoBot** | 5 | 50 | 0 | 1 (idle compaction) | 🔥 Internal | Polish sprint |
| **Zeroclaw** | 6 | 50 | 0 | 32 (12422 credentials RFC) | 🔥🔥 Engaged | Security audit |
| **PicoClaw** | 7 | 5 | 0 | 1 (3484 AI/ML API) | 🔥 Low | Cleanup wave |
| **NanoClaw** | 2 | 31 | 0 | 1 (4784 Linear leak) | ❄️ Silent | Maintenance |
| **QwenPaw** | 14 | 25 | 0 | 4 (9552 backup) | 🔥🔥 Growing | Bug triage |
| **NullClaw** | 0 | 0 | 0 | - | ❄️ Dead | Abandoned |
| **IronClaw** | 0 | 0 | 0 | - | ❄️ Dead | Abandoned |

**Insight**: Chỉ Hermes + OpenClaw ship release. Các projects khác stuck ở iteration hoặc dead.

## 3. 🎯 Vị thế Hermes Agent

### Leadership metrics
- **Velocity**: 10+ PR merged/24h, nhanh nhất ecosystem
- **Security posture**: 4 credential leak paths patched cùng ngày phát hiện
- **Platform coverage**: macOS, Windows, Linux, WSL, Docker — rộng nhất
- **Community size**: 11-comment issues, 9-47 comment threads — tương tác cao nhất với OpenClaw

### Competitive advantages
1. **Multi-platform mature**: Windows Scheduled Task, WSL xdg-open, macOS ACL — đối thủ chưa solve
2. **Enterprise ready**: 7-profile setups, cron jobs, multi-agent Discord — real-world usage
3. **i18n commitment**: Thai translation 10+ issues — market expansion signal
4. **Desktop app**: DMG/MSIXBUNDLE releases — không ai khác có distribution strategy này

### Gaps vs competition
- **Performance**: OpenClaw context read 19-25s beat Hermes (data thiếu, cần benchmark)
- **Architecture docs**: Zeroclaw RFC culture (32-comment credential thread) > Hermes PR-only approach
- **Local inference**: QwenPaw MLX plugin cho Apple Silicon — Hermes chưa có
- **Voice**: QwenPaw full-duplex voice chat — Hermes không mention

### Market position
**Tier 1 production** cùng OpenClaw. Nhưng OpenClaw có **larger active issue base** (199 vs 120) + **older codebase pain** (19-min update stalls). Hermes younger, cleaner, nhưng **smaller community** (fewer contributors visible in data).

## 4. 🔧 Hướng kỹ thuật chung

### Security patterns (6/9 projects)
- **Credential masking**: Hermes (vision/CLI/doctor), OpenClaw (approval messages), Zeroclaw (shell args), PicoClaw (CVE-2026-36045)
- **Shell injection defense**: universal problem — Zeroclaw normalize args, PicoClaw denylist bypass, Hermes quoted markers
- **Workspace isolation**: PicoClaw symlink bypass, NanoClaw Linear context leak — still unsolved broadly

### Performance bottlenecks (shared)
- **Context compaction**: OpenClaw 19-25s scan 231K events, NanoBot idle retry loop, QwenPaw 5.3K recall waste
- **Main thread stalls**: OpenClaw plugin load 11s, gateway DB hold 6-12s — nobody solved async properly
- **Update downtime**: OpenClaw 19-min `npm update`, Hermes Windows Store notification exit 126

### Architecture trends
- **MCP adoption**: Hermes, OpenClaw, QwenPaw all integrate MCP — standard emerging
- **Multi-agent orchestration**: Hermes Discord cascade, NanoClaw swarm IPC, QwenPaw harness switching
- **Local inference**: QwenPaw MLX, OpenClaw provider expansion — reduce cloud dependency
- **Voice interfaces**: QwenPaw full-duplex, Zeroclaw call language setting — modality expansion

### Technical debt categories
1. **Concurrency**: race conditions everywhere (NanoClaw channel deadlock, Zeroclaw ask_user, PicoClaw file collision)
2. **State management**: session loss (OpenClaw admission failures, Hermes profile transcripts), config drift
3. **Platform abstraction leaks**: Windows-specific (5+ issues Hermes), macOS-specific (OpenClaw kanban), WSL edge cases
4. **Lock management**: SQLite corruption risks (OpenClaw #235020, QwenPaw cleanup pending)

## 5. 🎨 Điểm khác biệt

### Chiến lược phát triển

| Dự án | Release cadence | PR style | Community model |
|-------|-----------------|----------|-----------------|
| Hermes | Canary daily + stable | Fast merge, 10+/day | Enterprise users, support-driven |
| OpenClaw | Milestone (~3 weeks) | Review bottleneck | Developer community, RFC culture |
| NanoBot | Irregular | Solo polish sprints | Internal team, low external |
| Zeroclaw | Undefined | Stacked PRs, long review | Technical contributors, security-focused |
| QwenPaw | Pre-release betas | First-time contributors | Growing, provider partnerships |

### Feature differentiation

**Hermes unique:**
- Multi-profile desktop app (7 concurrent profiles)
- Discord relay + multi-agent collaboration
- Thai i18n (market expansion signal)

**OpenClaw unique:**
- Voice call with language setting (#164965)
- Webhook ignored actors filter
- Persistent browser profiles

**NanoBot unique:**
- Touch-optimized WebUI (24px hit targets, reduced motion)
- Responsive typography (browser font size scaling)
- Accessibility-first design

**Zeroclaw unique:**
- Operator-managed credentials RFC (32-comment design)
- Precondition gates for cron
- Keenable search integration

**QwenPaw unique:**
- Full-duplex voice chat + agent handoff
- MLX plugin for Apple Silicon
- Multi-harness switching (QwenPaw ↔ Codex in 1 chat)

### Cộng đồng

**High engagement:**
- **Hermes**: 11-47 comment threads, real-world pain points (Windows Task, update loop, profile leak)
- **OpenClaw**: 25-47 comment threads, detailed repro steps, profiling data
- **Zeroclaw**: 32-comment RFC, architectural debates

**Low engagement:**
- **NanoBot**: 0 comments on 30 PRs — internal sprint, no external contributors
- **NanoClaw**: 0 reactions on all issues — private beta or silent community
- **PicoClaw**: 0-4 comments, bug-report-only

## 6. 🌱 Mức độ trưởng thành cộng đồng

### Production-ready (Tier 1)
**Hermes Agent**: 
- ✅ Multi-platform distribution (DMG, MSIXBUNDLE)
- ✅ Enterprise features (cron, multi-profile, Discord)
- ✅ Security audit active (4 credential leaks fixed today)
- ✅ Support-driven (Windows issues get attention)
- ⚠️ Smaller visible contributor base than OpenClaw

**OpenClaw**:
- ✅ Largest issue corpus (199), mature codebase
- ✅ Strong RFC culture (32-comment credential thread)
- ✅ Cross-platform testing (macOS, Windows, Linux, iOS)
- ✅ Detailed community engagement (repro steps, profiling)
- ⚠️ Technical debt visible (19-min updates, 19-25s context scans)

### Emerging (Tier 2)
**QwenPaw**:
- 📈 Growing contributor base (5 first-time PR in batch)
- 📈 Provider partnerships (Maritaca AI, Qianwen AI)
- 📈 Innovation (voice full-duplex, MLX local inference)
- ⚠️ Backup/restore not production-ready

**Zeroclaw**:
- 📈 Technical depth (security audit, RFC process)
- 📈 Architectural experiments (Goal Mode 17-slice epic)
- ⚠️ Slow merge velocity (PRs wait weeks)
- ⚠️ Small visible community

### Internal (Tier 3)
**NanoBot**:
- 🔒 Solo developer (@chengyongru), 30 PR/day polish sprint
- 🔒 Zero external engagement
- 🔒 High quality bar (hover delay, touch targets, reduced-motion)
- 🔒 Likely prep for public launch

**NanoClaw**:
- 🔒 Zero comments/reactions on all issues
- 🔒 Internal team-driven or private beta
- 🔒 Active development (31 PR), but silent

**PicoClaw**:
- 🔒 Cleanup wave (6 issues + 5 PR closed today)
- 🔒 Low engagement (0-4 comments)
- 🔒 Security-reactive (CVE fix same day)

### Dead (Tier 4)
**NullClaw, IronClaw**: Zero activity, abandoned.

## 7. 🔮 Tín hiệu xu hướng

### Ngắn hạn (Q1 2027)

**Security hardening universal:**
- Credential masking → compliance standard
- Shell injection → all projects patching
- Context isolation → regulatory pressure (GDPR, data residency)

**Performance optimization wave:**
- Context compaction algorithms (19-25s unacceptable)
- Async everything (main thread stalls kill UX)
- Local inference (reduce cloud cost + latency)

**Voice modality expansion:**
- QwenPaw full-duplex → others follow
- Real-time streaming (WebRTC, low-latency inference)
- Multi-language support (Zeroclaw call language setting)

### Trung hạn (2027)

**Multi-agent orchestration:**
- Hermes Discord cascade → standard pattern
- NanoClaw swarm IPC → coordination primitive
- QwenPaw harness switching → agent specialization

**Local-first inference:**
- QwenPaw MLX → Apple Silicon native
- Ollama Cloud integration (Hermes #14592)
- Edge deployment (reduce cloud dependency)

**Enterprise features:**
- Named/resumable sessions (Hermes #14821 cron jobs)
- Audit trails (OpenClaw #20821 activity ledger)
- Fine-grained permissions (Zeroclaw operator-managed credentials)

### Dài hạn (2028+)

**Agent marketplace:**
- Provider partnerships (QwenPaw Maritaca/Qianwen)
- Plugin ecosystems (NanoBot skills, OpenClaw MCP)
- Skill monetization

**Regulatory compliance:**
- Data residency (workspace isolation fixes)
- Audit logs (every project adding)
- Access controls (credential scoping RFCs)

**Platform convergence:**
- MCP becomes standard
- WebSocket + Server-Sent Events for streaming
- OAuth 2.0 + PKCE for auth

### Dự đoán cụ thể

**Hermes Agent 2027:**
- Voice chat tích hợp (follow QwenPaw)
- Local inference providers (Ollama native)
- Windows experience parity với macOS (fix Task Scheduler, ACL)
- Multi-language support beyond Thai (Việt, Trung, Nhật)

**OpenClaw consolidation:**
- Technical debt paydown (19-min updates, context scans)
- RFC-driven architecture refactor
- Credential scoping design merged
- Performance competitive với Hermes

**QwenPaw growth:**
- Production-ready backup/restore
- MLX becomes flagship local inference
- Provider ecosystem expansion (10+ new)
- Voice becomes default interface

**Ecosystem shake-out:**
- 2-3 tier-1 survivors (Hermes, OpenClaw, 1 dark horse)
- Niche players absorbed or die
- Open-source consolidation around MCP standard

### Risk factors

**Hermes:**
- Smaller contributor base → bus factor
- Desktop distribution complexity → support burden
- Fast velocity → technical debt accumulation

**OpenClaw:**
- Technical debt visible → migration risk
- Slow review → contributor churn
- Large codebase → refactor paralysis

**All projects:**
- Security audit findings → regulatory overhang
- Cloud cost → local inference pressure
- Voice modality → real-time infrastructure gap

---

**Kết luận:** Hermes + OpenClaw dẫn đầu, nhưng QwenPaw đuổi nhanh với innovation (voice, MLX). Security + performance là battlefield hiện tại. Voice + local inference là battlefield tiếp theo. 2027 sẽ có consolidation — 2-3 winners, còn lại chết hoặc bị mua.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw 2026-12-30

## 🎯 Tóm tắt hôm nay

Release v2026.12.23 vừa ra ngày 29/12. 30 PR mới/đang active, focus vào stability: fix session loss, security holes, performance chokes. Issues hot nhất: context read quét full transcript (19-25s hang), plugin loads copy toàn bộ deps trên main thread (11s stall), database write hold 6-12s.

## 📦 Release v2026.12.23

**Phát hành:** 2026-12-29  
**Quy mô:** 209 commits, 183 PRs, 69 contributors

Release notes chính thức tại [docs.openclaw.ai/releases/2026.12.23](https://docs.openclaw.ai/releases/2026.12.23). Changelog markdown có trong repo. Chưa thấy highlight list cụ thể trong data — tài liệu chính là nguồn chính xác.

## 🚀 Tiến độ dự án

**PRs active nổi bật:**

- **#235906** (stop downloading shown messages): Claude Code chat re-download history 4 lần mỗi message, waste 121-141 KB/msg. Fix: cache downloaded ranges. 🐚 platinum hermit rating.

- **#235041** (agent continue after repeated tool): model stuck on tool loop, 20 lần → reply end. Fix: cho agent continue khi earlier results đã có answer. ⚠️ compatibility risk.

- **#235020** (keep SQLite locks): chat file-link checks mở file by path, closing descriptor → fcntl locks released → corruption risk khi concurrent writes. Fix: keep locks hoặc dùng shared handle.

- **#233652** (codex sandbox policy): Codex list denied dir through ancestor alias bypass read policy. Fix: check primary + alternate paths before listing. Security-sensitive.

- **#235917** (run with shown shell): approval card không show shell sẽ chạy. User approve nhưng không biết bash vs zsh, startup opts khác nhau. Fix: approval command include shell info. Security-sensitive.

**Trends:**
- Security: 4+ PRs fix permission checks, approval bypasses, session auth
- Performance: query optimization, skip unused calculations
- UX friction: message duplication, stale cache, approval ambiguity

## 🔥 Điểm nổi bật cộng đồng

**Top issues by comments:**

1. **#185111** (47 comments) - context read scan full transcript: 231k-event session → 19-25s stall mỗi read. Model-context limit apply sau khi scan hết.

2. **#181662** (32 comments) - `npm update` stop Gateway 19 phút trong activating phase, downtime tăng mỗi release.

3. **#211588** (25 comments) - plugin load copy every package + deps trên Gateway main thread → 2.5-11.7s stall.

4. **#156571** (16 comments) - model-catalog worker leak `openclaw-plugin-build-*` trong tmp → 1-3 GB/min, fill disk.

**Sentiment:** frustration về performance hangs, update downtime, disk leaks. Users provide logs, reproduction steps → engagement cao.

## 🐛 Ổn định & Bugs

**Critical:**

- **Gateway crashes** (#155041): provider HTTP 400 → uncaught exception → crash loop → session fragmentation
- **Session loss** (#222571): non-live-interactive runs (new agents, cron, cross-session) fail ngay với MCP auth error
- **Data loss** (#228526): `skills install --force git:./skills/demo` overwrite local repo → Git history + edits gone

**High:**

- **Update stalls** (#164800, #181662): Doctor/update process block 19 min+, không progress
- **Subagent updates lost** (#173650): completion `completionTarget: "parent"` recorded delivered nhưng không send
- **Session admission failures** (#234118): Claude CLI session invalidated → new session spawned nhưng tools lost

Pattern: nhiều race conditions, lock management issues, state sync problems giữa processes/threads.

## ✨ Yêu cầu tính năng

**Hot requests:**

1. **#164965** (call language setting): voice-call always use en-US recognition + TTS, không có cách set language khác
2. **#56349** (unbypassable outbound policy): multiple delivery paths → hooks bypass possible, cần single enforcement point
3. **#197089** (subagent wake policy): hiện tại per-completion hoặc all-settled, request quorum + settle window + deadline
4. **#202706** (show external GitHub access): agent dùng operator-managed GitHub CLI nhưng UI show disconnected
5. **#203607** (web_fetch dates): return published/modified dates từ page metadata, giúp agent judge freshness

**Direction:** better control, visibility, flexibility cho multi-agent workflows, external integrations.

## 💬 Phản hồi người dùng

**Pain points:**

- **Performance:** "gateway holds database 6-12s" (#208896), "turn prep takes minutes" (#208720), "plugin loads stall main thread 11s" (#211588)
- **Reliability:** "update stays blocked" (#199501), "gateway crash-loops on cold start" (#214457)
- **UX confusion:** "approval không show shell" (#235917), "iOS app repeatedly ask trust certificate" (#223271)

**Positive signals:**

- Detailed reproduction steps, logs, profiling data → community invested
- Multiple contributors pick up stale issues, propose fixes
- Cross-platform testing (macOS, Windows, Linux, iOS)

**Friction:** some PRs wait weeks for maintainer review, nhiều issues stuck ở "needs-info" dù có repro

## 📋 Backlog & Roadmap

**Từ labels/status:**

- **P0 blockers:** 5 issues (update failures, gateway crashes, session admission)
- **P1 high:** 15+ issues (security holes, message loss, performance stalls)
- **Stale:** 20+ issues marked stale, cần maintainer decision hoặc live repro

**Themes:**

1. **Stability:** fix crash loops, race conditions, lock management
2. **Security:** enforce sandbox, approval, auth boundaries
3. **Performance:** eliminate main-thread stalls, optimize DB queries, cache smart
4. **Developer experience:** better error messages, clearer docs, fail fast

**Notable pending work:**

- Outbound policy enforcement (#56349) - cần security review
- Voice call language support (#164965) - cần product decision
- Subagent wake policies (#197089) - off-meta, maintainer hold
- Dictation refinement + dictionary (#205845, #205856) - M11 implementation proposals

**Risk:** many compatibility-risky PRs (13+) in queue → merge coordination needed. Security-sensitive changes (10+) need thorough review before ship.

---

**Tín hiệu tổng quan:** project mature, active, nhưng technical debt tích lũy. Community engaged nhưng bottleneck ở maintainer bandwidth. Release cadence steady (mỗi ~3 tuần). Focus: stability > features.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot - 2026-12-30

## 1. Tóm tắt hôm nay

Ngày polish hậu-release lớn. 30 PR mới trong 24h, tất cả từ @chengyongru, tập trung fix UX polish và edge cases. Zero releases. Zero new issues. Activity chỉ có: đóng 2 bugs cũ (#7377, #7669) và comment follow-up trên idle compaction bug.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**Giai đoạn**: Post-launch polish sprint

**30 PRs mới** - tất cả cùng pattern:
- Tác giả: @chengyongru (solo contributor hiện tại)
- Mục tiêu: Fix UX friction từ real-world usage
- Phạm vi: WebUI refinements, accessibility, edge cases

**Nhóm chính**:

**WebUI polish** (20+ PRs):
- #7753: Fix touch target - action icons mất trên touchscreen
- #7723: Responsive typography - reading text scale với browser font size
- #7735: Window management - cho phép 420px min width, fix 50/50 snap
- #7726: Anti-reflow - text không nhảy sau khi stream xong
- #7720: Animation throttle - bỏ blur effect, pause ambient animation
- #7714: Hover intent - delay 200ms trước khi mở menu
- #7713: Hit targets - enlarge sub-24px buttons
- #7754: Search scroll - giữ match in view khi Markdown load

**Safety confirmations** (3 PRs):
- #7704: Confirm trước khi lower security (host access, shell mode)
- #7706: Guard destructive actions (bulk delete, logout, MCP overwrite)
- #7707: Unify settings save - prevent blur autosave on discard

**Information architecture** (5 PRs):
- #7731: Terminology - "Topic" thay "Session", "General" thay "Ungrouped"
- #7711: Navigation - breadcrumbs align, sidebar bridge, deep-link providers
- #7708: Split panes - top-bar order match layout, add pane headers
- #7702: Decouple overview filter from composer workspace
- #7710: Pin state - sync giữa overview và active panel

**Observability** (3 PRs):
- #7727: Message size counter - show inline khi gần 64KB limit
- #7736: Automation calendar - project recurring runs với job timezone
- #7725: Usage charts - improve palette, add context graph legend

Pattern rõ: đây là các fixes từ internal dogfooding. Không có architectural changes. Không có new features. Chỉ có "user cố làm X, nhưng Y không work như expect".

## 4. Điểm nổi bật cộng đồng

**Không có community engagement mới**. 

Issue duy nhất có activity:
- #240 (SimpleX Chat integration) - marked stale 2026-12-29, 👍: 4
- Vẫn open từ Feb 2026, không có progress

Các PRs mới: zero comments, zero reactions. Đây là private polish work trước khi next public push.

## 5. Ổn định & Bugs

**Closed bugs** (2):
- #7377: Local trigger marking failed - fixed, cơ chế cancellation khi gateway restart
- #7669: Disabled cron shows next run - fixed, job state inconsistency

**Open critical** (1):
- #7621: Idle compaction retry loop - mỗi 1 phút, full traceback, không có backoff
  - 3 comments 2026-12-29, đang investigate
  - Root cause: broken model preset → compaction fail → retry ngay không delay

**Open P2** (1):
- #7670: Goal retry race - `/cancel_goal` succeed nhưng in-flight `create_goal` reactivate
  - Timing issue, cần transaction hoặc optimistic lock

Pattern: edge cases từ async operations (cron, idle workers, concurrent commands). Core features stable, bugs ở orchestration layer.

## 6. Yêu cầu tính năng

**Zero new requests**.

Backlog cũ:
- #240: SimpleX Chat channel support (Feb 2026, stale)

Các PRs hiện tại không phải features - chỉ là polish existing surfaces.

## 7. Phản hồi người dùng

**Không có direct user feedback trong 24h**.

Nhưng PRs reveal implicit feedback qua bugs fixed:
- Touch users: icons invisible (#7753)
- Mobile users: can't rename topics (#7728), title action broken (#7729)
- Vision-impaired users: browser font size ignored (#7723)
- Accessibility users: targets < 24px (#7713), reduced-motion ignored (#7721)
- Power users: browser shortcuts trapped (#7732), custom wallpaper contrast poor (#7724)

Đây là "users tried X, found it broken" issues. Quality bar cao - không chỉ "it crashes", mà "hover delay too aggressive" (#7714).

## 8. Backlog & Roadmap

**Không có public roadmap**.

Có thể infer từ PR patterns:

**Current phase**: UX refinement sprint
- 30 fixes in 1 day → đang close out known issues trước next milestone
- Zero architectural changes → foundation stable
- Solo contributor (@chengyongru) → internal team sprint, không phải community sprint

**Next probable phases**:
1. Ship polish PRs (merge 30 pending)
2. Release notes + announcement
3. Community re-engagement (handle stale issues như #240)
4. Next feature cycle

**Technical debt visible**:
- Idle compaction (#7621) - needs backoff + circuit breaker
- Goal concurrency (#7670) - needs proper state machine
- Terminology inconsistency - being fixed (#7731)

**Signals**:
- High PR velocity → prep cho major release hoặc demo
- Zero community engagement → internal sprint, not open development phase
- Extreme focus on polish → product maturity, không phải early-stage scramble

---

**Tóm lại**: Hôm nay là polish day. 30 UX fixes, 2 bugs closed, zero releases, zero community activity. Team đang close out known issues với quality bar cao trước khi next public push. Project mature, stable core, refining edges.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo phân tích Zeroclaw - 2026-12-30

## 1. Tóm tắt hôm nay

Zeroclaw tăng tốc bảo mật và UX cuối năm. Issue #13848 bắt được lỗ hổng bypass allowlist shell qua argument dạng tương đương (`python -c` vs `python3 -c`). PR #13849 fix ngay. Race condition #13847 cho thấy `ask_user` không chặn tool chạy sau trong cùng reply. Cả hai là P1 security.

## 2. Releases

Không có release mới trong 24h.

## 3. Tiến độ dự án

### Security (Ưu tiên cao)

**#13848 + #13849**: Shell tool bypass qua argument equivalents
- Bug: allowlist check `python3` nhưng model gọi `python -c malicious_code` vẫn chạy
- Fix: normalize command + args trước khi check, dùng `which` tìm canonical path
- Risk: HIGH - breaking change, refusal message thay đổi
- 32 bình luận ở RFC #12422 về operator-managed credentials cho thấy security là hot topic liên tục

**#13847 + #13854**: `ask_user` race condition
- Bug: tool sau `ask_user` trong cùng reply chạy trước khi user trả lời
- Fix: cut tool batch tại `ask_user`, queue phần sau
- Test coverage: `test_ask_user_batching_behavior`

### Goal Mode (Epic đang tiến triển)

**#11881, #11888, #11889**: Goal Mode V1 - slices 4, 11, 12/17
- Lifecycle docs, cross-surface conformance tests, component ownership
- Stacked PRs, từ tháng 10, review chậm vì scope lớn
- @vrurg chờ maintainer feedback

### Memory & RAG

**#13851**: Thay `HardwareRag` bằng `DocumentRag`
- Dùng memory backend hybrid search (FTS5 + vector + rerank)
- Bỏ hardware-specific keyword-only approach
- Size: L, merge cần review kỹ

### Web UI polish

**#13823**: Queue follow-up không cancel turn đang chạy
- Giải quyết UX khi user muốn gửi tin tiếp nhưng agent đang xử lý
- Tách queue vs draft

**#13822**: Hiển thị cache reporting + reasoning tokens
- Fix denominator sai khi provider không report cache hits
- Dùng presence marker trong ledger

**#13619 + #13618**: Workspace file preview + download
- Preview PDF, ảnh raster trong Files tab
- Download binary không qua text format
- Không cần external viewer

### Config & Ops

**#13815**: V2→V3 migration bug
- Agent brain di chuyển vào `providers.models.<family>.agent_<id>` nhưng dùng V2 provider string chưa normalize
- Fix: canonical family name

**#13853**: `--pass-env` flag cho `zeroclaw service install`
- Pass env vars vào systemd/launchd service
- Use case: proxy, credentials không muốn hard-code

**#13488**: Extract cron scheduler, add precondition gates
- Refactor `zeroclaw-cron`, tách scheduling logic
- Risk: HIGH - breaking changes

## 4. Điểm nổi bật cộng đồng

**#13855**: Corporate CLA request từ Wagent, LLC
- Muốn contribute model provider cho aiapi.network
- 0 bình luận, mới tạo hôm nay

**#12422**: RFC scoped credentials - 32 bình luận
- Nhiều bàn luận nhất, từ tháng 11
- Vấn đề: operator authorize agent dùng credential mà không expose cho model/chat
- Liên quan #12373 (closed nhưng vẫn discussion)

## 5. Ổn định & Bugs

**P1 Bugs đã fix:**
- #13848: Shell allowlist bypass (PR #13849 đã có)
- #13847: `ask_user` race (PR #13854 đã có)

**Bugs khác:**
- #13842: Web UI không hiện turn failure khi restore chat history sau disconnect
- #13815: Config migration sai family name
- #13554: SQLite `clear_messages` không atomic
- #13802: Gateway test log capture leak, fail slow test

**Test flakiness:**
- #13747: Canvas timeout không clear, Node không exit
- #13802: Global tracing subscriber leak

## 6. Yêu cầu tính năng

**#13844**: Configurable `web_fetch` User-Agent
- Hiện hardcode `ZeroClaw/0.1 (web_fetch)`
- User muốn customize để không bị block bởi site

**#13857**: Doc per-model output budgets cho custom aliases
- Giải thích tại sao không nên reuse `max_tokens` của model lớn cho model nhỏ trên cùng endpoint

**#13856**: Pass optional `objective` cho Keenable search
- Forward model-authored objective vào Keenable API

## 7. Phản hồi người dùng

Ít feedback trực tiếp. Phần lớn PR từ contributors lâu năm (@vrurg, @vadelma-agent, @tidux, @IftekharUddin).

Security issues (#13848, #13847) phát hiện bởi @IftekharUddin - cho thấy có internal testing/audit.

## 8. Backlog & Roadmap

**Goal Mode**: 12/17 slices landed hoặc draft. Còn 5 slices. Epic lớn, review chậm.

**Credential scoping (RFC #12422)**: 32 bình luận, chưa consensus. Blocking #12373 và related security work.

**Cron refactor (#13488)**: Breaking change, risk HIGH, cần careful review.

**Memory backend**: DocumentRag (#13851) là foundation cho RAG features tiếp theo.

**Web UI**: Polish liên tục (queue, preview, download, navigation). Focus UX trước production readiness.

---

**Insight**: Zeroclaw đang harden security layer trước khi scale. 2 P1 bugs cùng ngày cho thấy security audit đang chạy. Goal Mode epic kéo dài, có thể cần split nhỏ hơn để merge nhanh. Web UI đủ mature cho polish pass. Memory backend rewrite signal infrastructure maturation.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 30/12/2026

## 1. Tóm tắt hôm nay

Ngày bảo trì lớn: đóng 6 issues và 5 PRs, chủ yếu fix security holes và race conditions. Không có release mới. Project đang cleanup backlog issues cũ được đánh dấu `[stale]`.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**PRs đã merge/đóng:**

- **#3500** - Fix CVE-2026-36045: exec tool bypass qua `bash -c`, `sh -c`, `python3 -c`, `curl | sh`. Denylist không block shell code injection.
- **#3491** - Fix race condition khi concurrent writes: temp file collision do timestamp trùng
- **#3490** - Fix skill description truncate: đếm runes thay vì bytes, tránh cắt giữa UTF-8 character (quan trọng với tiếng Trung/Việt)
- **#2516** - Tắt cron schedule cho sync-rebase workflow (giữ manual trigger)
- **#1546** - Merge batch các PRs cũ (#1480, #1479, #1478, #1473, #1467)

**Issues đóng:**

- **#3480, #3479** - Security bugs: guards không cover MCP tools, workspace restriction có lỗ hổng qua symlinks/siblings
- **#3497, #3496** - Channel manager deadlocks: unbounded drain giữ global lock, send-on-closed-channel panic
- **#3492** - 6 settings không hoạt động đúng trong v0.3.1

**Pattern:** Dọn dẹp technical debt, focus security và concurrency bugs.

## 4. Điểm nổi bật cộng đồng

**#3484** (mở, 6 comments) - Feature request từ AI/ML API team (400k users): thêm OpenAI-compatible provider cho 10,000+ models. Đây là issue duy nhất còn active discussion.

Phần còn lại: low engagement (0-4 comments), chủ yếu bug reports từ cá nhân.

## 5. Ổn định & Bugs

**Critical fixes hôm nay:**

1. **CVE-2026-36045** - Shell command injection qua exec tool (high severity)
2. **Race conditions** - Channel manager deadlock, concurrent file writes
3. **Security bypasses** - Workspace/path guards có nhiều lỗ hổng:
   - MCP tools không bị restrict workspace
   - `edit_file`/`append_file` không chạy trong subprocess isolation
   - Exec deny patterns bypass khi quote command
   - Symlinks và `.git` pointers thoát workspace restriction

**#3493** (vẫn mở) - `cron` tool bypass `allow_command=false` nếu model set `command_confirm: true`. Security issue chưa fix.

## 6. Yêu cầu tính năng

**#3484** - OpenAI-compatible provider cho AI/ML API (10k+ models, MCP tools). Team có 400k users, muốn integrate vào PicoClaw.

No other feature requests trong 24h.

## 7. Phản hồi người dùng

Bug reports từ users focus vào:
- Security expectations không match thực tế (workspace guards, exec filtering)
- Race conditions trong production usage
- UTF-8 handling issues (skill descriptions)

Tone: technical, detail-oriented. Users biết đọc code và test edge cases.

## 8. Backlog & Roadmap

Không có roadmap statement. Based on activity:

**Short-term:** Tiếp tục fix security holes - #3493 (cron tool bypass) vẫn mở.

**Mid-term:** Có thể xem xét #3484 (AI/ML API integration) - provider request đầu tiên từ team lớn.

**Technical debt:** Channel manager cần refactor (nhiều concurrency bugs), guard system cần audit toàn diện (nhiều bypass paths).

---

**Đánh giá:** Project trong giai đoạn hardening. Nhiều security issues được phát hiện và fix nhanh, nhưng pattern cho thấy guard system thiết kế chưa đủ defensive. Good sign: team respond nhanh với CVE. Bad sign: nhiều assumptions về isolation không hold.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 2026-12-30

## 1. Tóm tắt hôm nay

Ngày bình thường, không có release. Hoạt động chính: fix cross-session context leak trong Linear agent (#4785), close bug về message timestamp (#4768), và loạt PR tự động refresh agent images. Phần lớn PR đóng là dependency bumps và image updates.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**PR quan trọng đang mở:**

- **#4785** (mới hôm nay): Fix cross-session context trong group threads. Trước đây sibling threads nhìn thấy message của nhau, giờ chỉ giao tiếp với top-level session. Ảnh hưởng Linear channel.

- **#4648**: Chuyển iMessage local backend sang `@spectrum-ts/imessage-local`. Fix vấn đề message không tới hoặc rớt xuống SMS.

- **#4587**: WhatsApp adapter đánh dấu send failed là delivered. Đang fix.

- **#4510**: New thread không còn đợi sibling mailboxes, typing indicator show ngay. Cải thiện UX.

**PR đã merge:**

- **#4768**: Message freshness giờ đo từ receipt time, không phải platform timestamp. Fix bug message late bị idle container stop.

- **#1433**: Thêm swarm IPC aggregation. Nhiều subagent trả lời → merge thành 1 reply thay vì flood chat.

**Xu hướng:** 
- Nhiều bug fix về session/thread isolation và message delivery
- Continuous hardening: agent image refresh automation rất hoạt động (10+ PRs trong tuần)
- Dependency updates tích cực

## 4. Điểm nổi bật cộng đồng

Không có PR/issue nào có interaction cao (tất cả 0 comments, 0 reactions). Dự án dường như internal team-driven, ít contribution từ bên ngoài hoặc cộng đồng im lặng.

**Issue đáng chú ý:**
- **#4784** (mới): Linear agent sessions nhận context từ unrelated issues. Bug nghiêm trọng về data isolation.

## 5. Ổn định & Bugs

**Bugs đang active:**

- **#4784**: Cross-session context leak (LINEAR) - open, chưa có fix PR
- **#4587**: WhatsApp send failure misreported - có PR, chưa merge
- **#648**: iMessage reliability issues - có PR, chưa merge

**Bugs đã fix:**
- **#4719**: Late message với old timestamp trigger idle stop - closed via #4768
- Message freshness measurement - fixed

**Pattern:** Nhiều bugs liên quan đến message delivery timing và session isolation. Các channel adapter (WhatsApp, iMessage, Linear) đang được stabilize.

## 6. Yêu cầu tính năng

Không có feature request mới. 

PR #1433 (swarm IPC) là feature nhưng đã merge.

## 7. Phản hồi người dùng

Không có comments hoặc reactions trên bất kỳ issue/PR nào. 

Dự án dường như:
- Closed-source team hoặc private beta
- Hoặc cộng đồng rất nhỏ/inactive
- Hoặc discussion diễn ra ở nơi khác (Discord, internal tracker)

## 8. Backlog & Roadmap

Từ PR labels và descriptions:

**In progress:**
- Channel reliability (WhatsApp, iMessage, Linear)
- Session/thread isolation improvements
- Message delivery correctness

**Technical debt:**
- #4690: Type-check setup/ và scripts/ (CI hardening)
- #4559: Channels dependency version conflicts với skills
- #407: WSL setup bugs (blocked)

**Infrastructure:**
- Agent image automation hoạt động tốt (bot tạo PR mỗi ngày)
- Dependency automation active (dependabot)

Không có roadmap công khai hoặc milestone. Phát triển theo reactive bug fixes và incremental improvements.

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

# Báo cáo QwenPaw 2026-12-30

## 🎯 Tóm tắt hôm nay

Không có release. Hoạt động tập trung sửa lỗi nghiêm trọng: backup/restore hỏng (#9552, #9549), context token lãng phí ~5.3K mỗi request (#9540), background task notification sai session (#9412, #9553). PR lớn thêm voice chat full-duplex (#9417) và switch harness trong cùng chat (#9165).

## 📦 Releases

Không có.

## 🚀 Tiến độ dự án

**Merged gần đây:**
- #9541: bump version 2.3.2b1
- #9543: fix Telegram inline code trong link label (NUL placeholder → text thật)
- #9414: fix background task notification sai owner, force approval_level=off

**PR quan trọng đang review:**

| PR | Mô tả | Size | Trạng thái |
|---|---|---|---|
| #9425 | Console default ChatNext với run recovery + per-chat tool isolation | XXXL | Open |
| #9417 | Voice chat full-duplex + agent handoff | XXXL | Open |
| #9165 | Switch giữa nhiều Harness (QwenPaw ↔ Codex) trong 1 chat | XXXL | Under Review |
| #8647 | MLX standalone provider plugin (Apple Silicon) | XXXL | Under Review |
| #8648 | Console UI cho llama.cpp GPU controls | M | Under Review |
| #9533 | Unify Console settings, cải thiện resource management | XXXL | Open |

**Xu hướng:**
- Console UI đại tu: ChatNext default, voice chat, harness switching
- Local inference: MLX plugin cho Apple Silicon, llama.cpp GPU controls
- Provider ecosystem: Maritaca AI (#9515), Qianwen AI Token Plan (#9555)
- Performance: defer Markdown renderer (#9551), cache timestamp formatter (#9557)

## ⭐ Điểm nổi bật cộng đồng

**Issue nhiều tương tác:**
1. #9552 (4 comments): backup/restore hỏng — không backup workspace, không restore model config
2. #9540 (4 comments): recall_history tool schema chứa ~5.3K text mỗi request, trùng scroll system prompt
3. #9549 (3 comments): xóa chat fail sau restore backup, chặn backup tiếp theo

**Vấn đề người dùng quan tâm:**
- Backup/restore không đáng tin cậy, mất model config sau restore
- Token usage cao vô lý do recall_history text lặp
- Custom provider có thể add decision model nhưng không save được (#9535)

## 🐛 Ổn định & Bugs

**Critical:**
- #9552: backup workspace fail, restore mất model config
- #9549: conversation deletion cleanup pending → block backup
- #9553: background task notification hard-cancel lúc agent đang làm (600s timeout)
- #9540: recall_history waste ~5.3K token mỗi request

**High:**
- #9412: background task notification sai session, tạo chat mới, force approval off (đã merge fix #9414)
- #9535: custom provider add decision model OK nhưng save fail (unsupported_provider)
- #9536: `supports_audio=false` bị ignore, 1 audio block phá session
- #9530: Windows Python subprocess hang vì inherited stdin (có fix #9545)

**Medium:**
- #9508: scroll context giữ inline base64 media cho đến eviction → gần compaction trigger
- #9554: pending notification từ missing chat che valid caller ngoài 500-record window
- #9542: Telegram replace inline code trong link label bằng placeholder (đã fix #9543)
- #9544: MCP card layout không align (có fix #9548)

## ✨ Yêu cầu tính năng

**Mới:**
- #8759 → #9555: Qianwen AI platform preset (Token Plan + pay-as-you-go) — đang có PR
- #9550 → #9551: defer Markdown code renderer cho empty chat — đã có PR

**Đang develop:**
- #9417: voice chat full-duplex với agent handoff
- #9165: switch harness (QwenPaw/Codex) trong 1 chat
- #8020: cooldown cho fallback candidate thay vì retry mỗi request
- #9346: fallback khi subscription usage limit
- #9418: inject per-turn context vào subprocess env

## 💬 Phản hồi người dùng

**Pain points:**
1. Backup/restore không production-ready: mất workspace, mất model config, cần manual reconfigure tất cả model
2. Token waste: recall_history 5.3K mỗi request vô lý, không có cách tắt
3. Custom provider experience lỗi: decision model test OK nhưng save fail không rõ lý do
4. Background task timeout aggressive: 600s hard-cancel giữa chừng công việc

**Positive:**
- Nhiều contributor mới (5 first-time PR trong batch này)
- Maritaca AI, Qianwen AI preset mở rộng provider ecosystem

## 📋 Backlog & Roadmap

**Gần term (2.3.2):**
- Fix backup/restore critical bugs (#9552, #9549)
- Optimize recall_history token usage (#9540)
- Background task notification hardening (#9553, #9554)
- Custom provider decision model support (#9546)

**Mid term:**
- Voice chat full-duplex (#9417)
- Multi-harness switching (#9165)
- MLX local inference (#8647, #8648)
- Console settings unification (#9533)

**Long term:**
- Model fallback cooldown (#8020)
- Memory isolation between agents (#9556, #8881)
- Theme token system (#9474, #8071)

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*