# Bản tin Hệ sinh thái Hermes Agent 2026-12-09

> Issues: 199 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-09 02:00 UTC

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

# Báo cáo Hermes Agent - 2026-12-09

## 📌 Tóm tắt hôm nay

Release v1.0.0 "Olympus" ra mắt ngày 08/12 với tính năng Computer Use và remote execution. Hôm nay tập trung sửa bugs post-release: 11 PR merged/đang review, xử lý admission queue deadlock (#166476), Teams file consent (#166526), profile isolation trong multiplexed gateway.

---

## 🚀 Releases

### **v1.0.0 — The Olympus Release** (08/12/2026)

Milestone lớn đánh dấu production-ready:

- **Computer Use**: Remote agent điều khiển máy local qua Desktop app (#165743) - người dùng Cloud/SSH giờ chạy command trên laptop riêng
- **Desktop redesign**: UI mới, composer improvements, TUI theme switching (#166525)
- **Gateway stability**: Session admission fixes, hosted-room CPU optimization
- **Platform expansion**: WhatsApp bridge retry (#166243), Telegram/Discord reconnect (#166517)

⚠️ Release waive 3 test: Gemini e2e (provider đã move sang plugin), meta-ai flake, Windows x64 update harness race

---

## 🔧 Tiến độ dự án

### **High-priority fixes (hôm nay)**

1. **#166519** - Session admission queue deadlock: 32/32 slots full → vĩnh viễn queue_full, chat chết
   - Root cause: full FIFO không wake worker, refusal không log
   - Fix: wake on queue_full + log rejected messages

2. **#166526** - Teams file consent: Local documents fail `400 Unknown attachment type` 
   - Thiếu DM file consent flow, bot gửi inline bytes thay vì consent card

3. **#166516** - MCP servers không reload trong Bot Chat sessions
   - Profile thay credential/add server → Bot Chat giữ snapshot cũ

4. **#166517** - Platform handlers mất sau plugin reload
   - Directory plugin reload → factory không re-wire → Telegram/Discord mất

### **Core improvements merged**

- **#166515**: Multiplexed gateway sync secondary-profile skins (Webapp + Desktop)
- **#166524**: Boot/cron workers survive publication recovery failures
- **#166512**: `/diff` show staged changes thay vì "No changes"
- **#166523**: Delegate báo đúng model cho subagent (composer + notices)

### **Performance wins**

- **#166527**: Commands catalog dùng stale-while-revalidate → chat mới mở instant
- **#149223** [CLOSED]: Hosted-room driver từ 1 CPU core → 5s pass interval (fix sqlite re-open mỗi settled task)

---

## 💬 Điểm nổi bật cộng đồng

### **Top issues theo engagement**

1. **#163973** (46 bình luận) - Canary red tracking: 7 jobs fail mỗi build, install-e2e automation issue
2. **#105758** (35 bình luận) - Lifecycle guard false-positive: Block CLI bundles như `obsidian-headless` vì 64-KiB scan budget
3. **#158538** (25 bình luận) - Proactive scheduling: User nhắc deadline/appointment → Hermes tự tạo job với approval card

### **Pain points người dùng**

- **Profile isolation gaps** (#75996): Memory, terminal, dashboard share state cross-profile trong Docker
- **Matrix macOS breakage** (#131425, #134265): `matrix` extra gate `sys_platform == 'linux'` → mỗi update xóa mautrix
- **WhatsApp permanent disable** (#166243): 1 transient bridge failure → platform chết tới restart
- **Approval bypass** (#60505): Non-interactive contexts auto-approve dangerous commands, không có fail-closed

---

## 🐛 Ổn định & Bugs

### **Critical (P1-P2)**

| Issue | Vấn đề | Trạng thái |
|-------|--------|-----------|
| #166476 | Admission queue deadlock (32/32 full forever) | PR #166519 đang review |
| #150588 | Worker prune long transcript → invalid_params/outbox_full | Open, chờ fix |
| #147400 | Webapp sticky-prompt clip break khi zoom ≠ 100% | Open (8 comments) |
| #143653 | Kanban worker `chat -q` fail session.create với inherited labels | Open |

### **Security fixes merged**

- **#165098** [CLOSED]: `approvals.deny` không enforce khi config.yaml corrupt + no backup
- **#156227** [CLOSED]: Crashed cron script echo output vào provider failure alert
- **#164650** [CLOSED]: `vision_analyze` ignore `model.base_url` override → 401 at built-in endpoint

### **Platform-specific**

- **Windows**: Desktop 1.0 agent rows mất "new chat" button trên touch (#166495)
- **macOS**: 1Password unlock fail "no session token" khi desktop integration on (#107998)
- **Linux**: Canary releases red 7 jobs mỗi build (#163973)

---

## 🎯 Yêu cầu tính năng

### **Hot requests**

1. **#158538** (25👍) - Proactivity: Tự động schedule jobs từ user mentions (flights, deadlines, appointments)
2. **#150345** (4👍) - PWA manifest cho Webapp: Android install proper
3. **#44140** (5👍) - Desktop GUI: Auto-scroll streaming, sidebar overlap fix, custom session groups
4. **#70547** (2👍) - Kanban external workers: Configurable spawn cho Claude Code, Codex CLI

### **Infrastructure**

- **#28555** - Queue depth API cho `busy_input_mode: queue`
- **#70713** - Desktop SSH mode support Docker-based installs
- **#101366** - Matrix history backfill on mention-time

---

## 📊 Phản hồi người dùng

### **Positive**

- Computer Use (#165743) được đón nhận tốt: "game-changer for Cloud/SSH workflows"
- Turkish i18n pack complete (#166520, #166372)
- Gateway stability improvements đáng kể sau 0.23.x

### **Frustrations**

1. **Context compaction hangs**: Sessions wedge at "Summarizing..." khi auxiliary compression timeout (#100602)
2. **Platform flakiness**: WhatsApp/Telegram permanent disable sau 1 failure
3. **Profile isolation**: Docker multi-profile leak state (#75996 - 4 comments, tagged `sweeper:risk-session-state`)
4. **Credential confusion**: xAI OAuth routes subscription token sai endpoint (#137690)

### **Documentation gaps**

- Plugin credentials route unclear (Google Workspace tokens, #137924)
- Approval gate fail-closed options không document (#60505)
- Remote computer-use setup không có guide

---

## 📋 Backlog & Roadmap

### **Near-term (đang active)**

- **Post-1.0 stabilization**: 11 PRs đang review, focus admission/session bugs
- **Platform reliability**: Reconnect logic cho WhatsApp, Feishu websocket (#149817)
- **Profile isolation**: Fix memory/terminal/dashboard cross-contamination (#75996)

### **Medium-term**

- **Proactive scheduling** (#158538): Auto-job creation với approval cards
- **Delegated runtimes** (#163847): ACP-backed providers, external harnesses
- **Vision improvements**: Concise prompts for targeted questions (#158699)

### **Known ceilings**

- Gemini video analysis chưa accept `video_url` parts (#27311)
- Lifecycle guard 64 KiB scan budget gây false positives (#105758)
- Hardline blocklist match function definitions/backticks (#132444)
- Concurrent turns on same session duplicate side effects (#84235)

---

## 🔍 Technical debt

**Identified this cycle:**

1. Prompt cache clock broken cho `process://` routes (#163323)
2. `_carry_parent_timestamps` no-op trong compaction (#138355)
3. Gateway busy-loop khi host 2+ rooms (#136619)
4. Browser tab leaks khi shared browser sessions end (#166522 - fix đang review)

**Sweeper-tagged risks:**

- `sweeper:risk-session-state`: 5 issues
- `sweeper:risk-message-delivery`: 3 issues  
- `sweeper:risk-security-boundary`: 2 issues
- `sweeper:risk-compatibility`: 7 issues

---

## So sánh hệ sinh thái chéo

# Báo cáo So Sánh Hệ Sinh Thái AI Agent - 2026-12-09

## 1. 📊 Tổng Quan Hệ Sinh Thái

Hệ sinh thái AI agent chia rõ 3 tier:

**Tier 1 - Production-grade** (Hermes, OpenClaw): release lớn, 180+ issues, 500 PRs. Focus stability sau 1.0.

**Tier 2 - Active development** (NanoBot, Zeroclaw, QwenPaw): 8-50 PRs, velocity cao, chưa ra 1.0. Fix bugs + features song song.

**Tier 3 - Dormant/niche** (PicoClaw, NanoClaw, NullClaw, IronClaw): PRs cũ hoặc zero activity. Maintenance mode hoặc chết.

## 2. 📈 Bảng So Sánh Hoạt động

| Dự án | Issues | PRs | Releases | Activity hôm nay | Mức độ tương tác |
|-------|--------|-----|----------|------------------|------------------|
| **Hermes Agent** | 199 | 500 | 1 | ⭐⭐⭐⭐⭐ Release 1.0 + 11 bugfix PRs | 🔥 Cao (46 comments/issue) |
| **OpenClaw** | 180 | 500 | 3 | ⭐⭐⭐⭐⭐ 3 betas, session persistence | 🔥 Cao (42 comments/issue) |
| **NanoBot** | 8 | 31 | 0 | ⭐⭐⭐⭐ 15 PRs merged, perf fixes | ⚡ Trung bình (3 comments/PR) |
| **Zeroclaw** | 10 | 50 | 0 | ⭐⭐⭐⭐ 11 security PRs merged | 🔥 Cao (19 comments RFC) |
| **QwenPaw** | 16 | 50 | 0 | ⭐⭐⭐ 7 race-condition fixes | ⚡ Trung bình |
| **NanoClaw** | 0 | 8 | 0 | ⭐⭐ 4 router fixes merged | ❄️ Thấp (0 comments) |
| **PicoClaw** | 0 | 8 | 0 | ⭐ Đóng PRs cũ 9 tháng | ❄️ Không hoạt động |
| **NullClaw** | 0 | 0 | 0 | ❌ Zero | ❄️ Chết |
| **IronClaw** | 0 | 0 | 0 | ❌ Zero | ❄️ Chết |

## 3. 🎯 Vị Thế Hermes Agent

**Dẫn đầu về:**
- **Production readiness**: v1.0 "Olympus" với Computer Use, remote execution - tính năng flagship chưa ai có
- **Scale**: 199 issues tích cực (không phải backlog chết), maintainers xử lý admission deadlock trong ngày
- **Community trust**: 46 comments/issue, nhiều enterprise pain points (WhatsApp bridge, gateway CPU)

**Weakness exposed:**
- **Platform flakiness**: WhatsApp/Telegram permanent disable sau 1 failure - OpenClaw/Zeroclaw handle better
- **Credential isolation**: Profile leak (#75996) - security gap OpenClaw/Zeroclaw đã patch
- **Test flake**: Release waive 3 tests including Gemini e2e - kém Zeroclaw (strict CI)

**Position**: Market leader về features, nhưng stability debt lớn. Post-1.0 focus đúng hướng (11 bugfix PRs) nhưng chậm hơn OpenClaw (3 betas trong 4 ngày).

## 4. 🔧 Hướng Kỹ Thuật Chung

### Convergence patterns:

**Session persistence** (cả 3 tier-1):
- Hermes: Gateway admission queue (#166519)
- OpenClaw: Restart survival (#211352, #212145)
- NanoBot: RSS optimize với archived history (#7070)

**Security hardening** (Zeroclaw dẫn, OpenClaw/Hermes theo):
- Credential path blocks (macOS Keychain, shell history)
- MCP tool description scrubbing (#12950 Zeroclaw)
- Approval bypass fixes (#60505 Hermes, #189434 OpenClaw)

**Platform bridges reliability**:
- WhatsApp retry (Hermes #166243)
- Telegram reconnect (Hermes #166517, OpenClaw implied)
- Matrix macOS breakage (Hermes #131425 - chưa ai fix tốt)

**Memory/context optimization**:
- Hermes: Hosted-room 1 CPU core → 5s (#149223)
- NanoBot: RSS scale với history (#7070)
- QwenPaw: Auto-memory queue strand (#9145)

### Divergence:

**Remote execution architecture**:
- Hermes: Desktop app Computer Use (#165743) - proprietary
- QwenPaw: Enterprise đề xuất Platform-Worker (#9143) - OSS approach
- NanoBot: ACP stdio subprocess (#7050) - lightweight

**Plugin systems**:
- Zeroclaw: Signature-mode strict (#11817) + multi-registry (#12216)
- OpenClaw: Capability consent (#212637)
- Hermes: Directory reload bugs (#166517) - immature

## 5. 🎨 Điểm Khác Biệt

### Chiến lược

| | Hermes Agent | OpenClaw | Zeroclaw | NanoBot |
|---|---|---|---|---|
| **Release cadence** | Milestone-driven | Rapid iteration | Patch-focused | Rolling (no tags) |
| **Feature vs stability** | Features first → debt | Balanced | Stability first | Performance first |
| **Breaking changes** | Waive tests để ship | Migration careful | Backport security | Deprecate fast |

### Cộng đồng

**Hermes** (199 issues):
- Enterprise pain points vocal (gateway CPU, WhatsApp production)
- Feature requests hot (#158538 proactive scheduling - 25👍)
- Maintainers responsive nhưng backlog lớn

**OpenClaw** (180 issues):
- Migration hell dominant theme (WAL verification, schema checks)
- Cross-platform users active (Windows, macOS, Linux distinct issues)
- Contributor quality cao (11 security PRs merged/ngày)

**Zeroclaw** (10 issues):
- Security-focused community (@sanketpatel32, @tidux)
- RFC-driven (operator credentials #12422 - 19 comments)
- Small issue count = tight scope hoặc private tracker

**NanoBot** (8 issues):
- Context leak #7084 nghiêm trọng nhưng 0 comments - red flag
- WebUI improvements vocal (#7044 search popular)
- Small community, fast merges

**QwenPaw** (16 issues):
- Enterprise fork feedback (#9143 remote execution)
- Deployment blockers ignored (#8359 containerized Hub)
- High bug density, systematic fixes (7 race conditions/ngày)

**Tier-3** (0 issues):
- NanoClaw: internal team only (0 reactions)
- PicoClaw/NullClaw/IronClaw: abandoned

### Tính năng flagship

**Hermes**: Computer Use - remote desktop control
**OpenClaw**: Session persistence qua restart - production stability
**Zeroclaw**: Security hardening - enterprise compliance
**NanoBot**: Memory optimization - long conversation performance
**QwenPaw**: Pluggable storage (#9154) - distributed architecture prep

## 6. 🌱 Mức Độ Trưởng Thành Cộng Đồng

### Mature (Hermes, OpenClaw)
✅ 180+ issues với discussions  
✅ Contributor ngoài core team active  
✅ Enterprise use cases documented  
✅ Release process established  
⚠️ Backlog management struggling (Hermes test waives, OpenClaw migration debt)

### Growing (Zeroclaw, QwenPaw)
✅ RFC process (Zeroclaw #12422)  
✅ Security contributions external  
✅ Systematic bug hunting (QwenPaw 7 race fixes)  
⚠️ Documentation gaps (Hermes #60505 approval docs, QwenPaw #8359 container setup)  
⚠️ Stalled large PRs (QwenPaw #8648 local engine 1 tháng)

### Early (NanoBot, NanoClaw)
✅ Fast merge velocity  
⚠️ Low engagement (0-3 comments/issue)  
⚠️ Critical bugs ignored (NanoBot #7084 context leak)  
❌ Roadmap unclear

### Dead (PicoClaw, NullClaw, IronClaw)
❌ No activity hoặc PRs cũ 9 tháng  
❌ Zero community interaction  
❌ No maintenance signal

## 7. 🔮 Tín Hiệu Xu Hướng

### Near-term (Q1 2027)

**1. Post-1.0 stability sprint** (Hermes, OpenClaw dẫn):
- Session admission/persistence bugs priority
- Platform bridge reliability (WhatsApp, Telegram)
- Profile isolation fixes (#75996 Hermes, OpenClaw implied)

**2. Security tightening** (Zeroclaw dẫn, OpenClaw theo):
- Credential path blocking standard
- Approval gate fail-closed (#60505 Hermes, #189434 OpenClaw)
- MCP tool description scrubbing

**3. Remote execution architecture** (all tier-1 converge):
- Hermes: Desktop app proprietary
- QwenPaw: Enterprise Platform-Worker OSS
- NanoBot: ACP stdio lightweight
→ **Prediction**: OSS standard emerge, Hermes pivot or fork

**4. Memory/context optimization** (performance ceiling hit):
- NanoBot RSS fixes (#7070)
- QwenPaw race conditions (#9145)
- Hermes gateway CPU (#149223)
→ **Pattern**: long conversations reveal scaling gaps

### Mid-term (H1 2027)

**1. Distributed agent systems**:
- QwenPaw pluggable storage (#9154)
- OpenClaw Platform-Worker (#9143 reference)
- Hermes Computer Use → multi-machine orchestration

**2. Plugin ecosystem maturity**:
- Zeroclaw multi-registry (#12216)
- OpenClaw capability consent (#212637)
- Hermes directory reload fixes (#166517)

**3. Proactive/autonomous features**:
- Hermes proactive scheduling (#158538 - 25👍)
- QwenPaw parallel chat_agents (#9134)
- Cross-agent coordination standards

**4. Consolidation wave**:
- Tier-3 projects die hoặc merge
- Tier-2 pick winner (Zeroclaw vs QwenPaw security focus)
- Tier-1 duopoly (Hermes features vs OpenClaw stability)

### Risks

**Hermes Agent**:
- Technical debt từ 1.0 rush (test waives, platform flake)
- Community frustration nếu stability không improve (#166243 WhatsApp permanent disable)
- Proprietary Computer Use bị OSS alternatives bypass

**OpenClaw**:
- Migration hell (#197083 WAL, #213334 ownership) gây failed updates → churn
- 500 PRs overwhelming reviewers → stalled features
- Cross-platform matrix expensive (Windows, macOS, Linux distinct bugs)

**Zeroclaw**:
- Small issue count = adoption thấp hoặc private → không scale community
- Security focus niche → features lag competitors

**NanoBot**:
- Critical bugs ignored (#7084 context leak) → trust loss
- Zero-comment culture → contributors leave
- No 1.0 roadmap → perception immaturity

**QwenPaw**:
- Bug density cao (7 race fixes/ngày) → code quality questions
- Enterprise feedback ignored (#8359 container) → fork risk
- Large PRs stall (1 tháng #8648) → contributor burnout

---

## 🎯 Kết Luận Chiến Lược

**Hermes Agent vị trí**: Market leader về features, nhưng post-1.0 stability debt lớn. Computer Use unique nhưng proprietary approach risky khi QwenPaw/NanoBot push OSS remote execution.

**Winning move**: Sprint stability 2-4 tuần (fix admission, platform bridges, profile isolation), sau đó pivot Computer Use sang plugin architecture before OSS alternatives mature. Nếu không, risk fork như QwenPaw enterprise (#9143).

**Watch**: OpenClaw session persistence + migration fixes nếu succeed → standard bearer. Zeroclaw security hardening nếu adopted widely → compliance moat. NanoBot performance wins nếu documented → reference impl long conversations.

**Avoid**: Hermes test waive culture, OpenClaw migration complexity, QwenPaw ignored deployment blockers, NanoBot community silence.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw - 2026-12-09

## 1. Tóm tắt hôm nay

OpenClaw phát hành 3 bản beta/stable (2026.12.5, 2026.12.6-beta.2/3) tập trung vào reliability: session persistence qua restart, TLS certificate renewal liền mạch, fix lỗi auth/compaction. Cộng đồng đẩy mạnh sửa UX friction (216+ issues/PRs active), nhiều P0 blocker về SQLite migration, update ownership detection, và cross-platform quirks.

## 2. Releases

### v2026.12.5 (stable)
- **TLS certificate renewal không ngắt kết nối**: Gateway giữ cert cũ trong khi cert mới chưa valid/expired (#212733, #212837)
- **Tool permissions theo session**: Direct requests, MCP Apps, ACP agents tôn trọng quyền requester
- **Ổn định**: Sửa 6 cert-related issues

### v2026.12.6-beta.2/3
- **Session persistence qua restart**: Giữ follow-ups đã ack, child-agent results, và requester access (#211352, #212145)
- **Cloud session improvements**: Fresh sessions giữ first queued turn, child waits đóng đúng lúc (#214186, #213880)
- **Install/update fixes**: Git installs verify commit, npm giữ registry/beta version đúng

## 3. Tiến độ dự án

### PRs đang merge (ưu tiên cao)

**P0/P1 - Release blockers:**
- #216242: Claude subscription login không thay API access - fix critical auth flow
- #216495: Cross-OS packaged upgrade restore bundles từ tarball (failed CI)
- #216498: ACP editor hiện parallel Claude reads sau reconnect
- #216506: Codex chats continue sau project move request

**P2 - UX/Security:**
- #215411: Reuse saved secrets khi connect models/SMS - giảm paste token
- #216048: Telegram hide tool names khi `toolProgress=off` - production 24/7 Gateway
- #210715: Slack native task cards mang progress - tránh duplicate posts
- #216254: Distinguish unconfirmed plugin credential saves

**Optimization:**
- #216500: Giảm Gateway memory churn khi publish session events

### Xu hướng
- **Error messaging overhaul**: 10+ PRs (#216255, #216281, #216282, #216317-323) làm sạch UI notices, tách confirmed failure vs unknown outcome
- **Security tightening**: Plugin capability consent (#212637), removed tool args không leak vào approved calls (#214807)
- **Cross-platform polish**: SQLite FTS5 schema (#216202), Windows npm ownership (#213334), macOS managed update (#207878)

## 4. Điểm nổi bật cộng đồng

### Issues nhiều tương tác (7-42 comments)

**🦞 P0 - 42 comments: #197083**  
Post-install Doctor WAL verification bỏ 11.3 update ở trạng thái partial. Upgrade từ 2026.11.1→11.3 fail `SQLite WAL commit publication could not be verified`, updater từ chối rollback với `state-migrated-no-rollback`. Gateway phục vụ 11.3 nhưng external plugins broken.

**🐚 P1 - 13 comments: #187264**  
Caller-scoped scheduling cho non-owner channel requests. Shared Slack builder bắt đầu task được nhưng không persist CI/review checkpoint cho cùng conversation sau Gateway restart.

**🦞 P0 - 7 comments: #214065**  
Feature request: Offer matching saved secrets khi connect model/service trong Control UI. User không phải tìm lại original token đã save.

**🦞 P2 - 7 comments: #215021** (đã đóng)  
First turn sau fresh Gateway startup reject `--thinking low` hoặc bỏ request fields. OmniRoute live-catalog provider issue.

## 5. Ổn định & Bugs

### Critical bugs (P0)

**Database/Migration:**
- #197083: WAL verification leaves update partially finalized - 42 comments, chưa fix
- #216202: SQLite 3.55.0 reports FTS5 hidden column as BLOB, schema check từ chối every agent DB - **đã đóng với PR**
- #215330: Release validation timeout trong large SQLite inspection (fixed 180s deadline)
- #214403: Update failure `database-schema-preflight` (2026.11.2)

**Update/Install:**
- #213334: Update ownership detection fail cho npm global→managed trên Windows - 5 comments
- #207878: macOS managed Gateway update từ chối serving LaunchAgent, để prior version chạy

**Session/Runtime:**
- #211005: Setup accepts local models với context quá nhỏ cho first chat turn - 4 comments
- #216366: Native ACP chat không continue sau rewind, cả không fork - 3 comments, **P1**
- #216019: User message aborts running heartbeat turn trên claude-cli, tool calls killed - 3 comments, **P1**

### Platform-specific

**iOS:**
- #216420: Sending message reevaluates chat container không cần (đã đóng)
- #216238: Opens toast window trước khi có notification
- #216372: Pauses khi switch giữa long chats

**macOS Safari:**
- #206775: Control UI pins WebContent 100% CPU ~90s, renders blank

**Android:**
- #194324: Talk stops ngay khi app backgrounded/phone locked

## 6. Yêu cầu tính năng

### Security/Auth
- #187264 (🌊 P2): Caller-scoped scheduling cho non-owner channel - 13 comments
- #189434 (🌊 P2): Setting remove "allow-always" từ exec approvals giữ allowlist auto-approval
- #212637 (🌊 P2): Plugin manage own sessions/automations với capability consent

### UX improvements
- #138614 (P2): iOS Chat support hardware keyboard Return/Cmd+Return send - 4 comments
- #214065 (🦞 P0): Offer matching saved secrets khi connect model/service - đang fix trong #215411
- #198506 (🦞 P2): Mac Control UI offers "Update now" cho app-managed Gateway - failed with error

### Developer experience
- #127770 (🦐 P2): Explicit OpenAI native PDF document opt-in - PR open từ 2026-08-22

## 7. Phản hồi người dùng

### Positive
- Gateway certificate renewal logic được khen: giữ connection liền mạch trong production 24/7 setups
- Session persistence improvements đáp ứng pain point lớn: lost work sau restart

### Pain points
- **Migration hell**: WAL verification, schema checks, ownership detection gây nhiều failed updates
- **First-run friction**: Setup accepts invalid model configs, fresh sessions lỗi ngay turn đầu
- **Cross-platform inconsistencies**: Windows npm detection, macOS LaunchAgent, iOS keyboard shortcuts
- **Memory/performance**: Transcript worker retirement add 3.6s latency, Safari CPU spin, session event churn

### Production blockers
#216048 (🦞 P2): "We run 24/7 multi-agent Gateway, ~30 persistent agents, Telegram main channel. Tool progress edits push us into rate limits. `toolProgress=false` không hide tool names → still leak internal details."

## 8. Backlog & Roadmap

### Immediate (P0 blockers cho release)
- WAL publication verification fix (#197083)
- SQLite 3.55 FTS5 schema compatibility (đã fix #216202)
- Update ownership detection cho migrated installs (#213334)
- Session continuation sau rewind (#216366)

### Short-term (P1/P2 merged soon)
- Claude subscription login flow (#216242) - in review
- Saved secrets reuse (#215411) - large PR
- Error messaging consistency rollout (10+ PRs) - staged merge
- Memory search improvements (#214497) - linked PR open

### Long-term
- Plugin capability consent system (#212637) - needs security review
- Property-based tests cho reply delivery (#216503)
- Local embeddings dependency flattening (#216287) - transitive deps dropped

### Stale/needs-triage
- #191214 (🦞): Twilio notify calls restart playback, hang up sau 3s - stale tag
- #199216 (🦞): Bundled hooks không load khi package files hard-linked - stale, linked PR
- #143351 (🦪 P1): iMessage inbound photo spins Gateway event loop - needs info

---

**Trend:** OpenClaw đang transition từ feature velocity sang stability/polish. 500 PRs active, nhưng focus vào cross-platform edge cases, migration paths, và production reliability hơn là new capabilities. Error messaging overhaul signal chú trọng UX maturity.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot 2026-12-09

## 1. Tóm tắt hôm nay

Ngày bận rộn với 31 PR, merge 15 cái. Tập trung fix performance cho session dài (RSS tăng theo lịch sử chat) và hành vi lỗi khi model hit `finish_reason="length"`. WebUI được cải thiện: tìm kiếm trong lịch sử cũ, sửa compaction UI, thêm filter/group chats. Dọn code: xóa JSONL legacy, unused paths, tổng cộng -2800 dòng.

## 2. Releases

Không có release mới hôm nay.

## 3. Tiến độ dự án

### Performance & Memory
- **#7070 MERGED**: Session dài load lại chỉ decode suffix chưa archive thay vì toàn bộ → giảm RSS
- **#7067 MERGED**: Giảm 4 transcript draft xuống còn 1 khi queue turn
- **#7062 OPEN**: Issue về RSS tăng theo history size, đã fix một nửa (archived load), nửa còn lại đang chờ

### Critical Bugs Fixed
- **#7063 MERGED**: Recovery từ `finish_reason="length"` khi model hết token giữa chừng reasoning → không crash nữa
- **#7064 OPEN**: Harden AgentRunner cho trường hợp tool call bị truncate
- **#7066 OPEN**: Preserve compaction progress nếu archive fail, unblock edit sau khi run kết thúc
- **#7076 MERGED**: Windows service + interactive CLI cùng account giờ share lock được (ACL fix)
- **#7074 MERGED**: IPv6 address được parse đúng trong health probe và bootstrap URL

### WebUI Improvements
- **#7044 MERGED**: Tìm kiếm text trong persisted conversation, jump đến message match
- **#7061 MERGED**: Toolbar compact với group-by và filter cho active chats panel
- **#7065 MERGED**: Show divider "Response stopped" khi user cancel response
- **#7078 MERGED**: Fix submitted prompt anchor, không bị che bởi topbar nữa
- **#7056 MERGED**: Refresh context estimate sau compaction (manual/idle)

### New Features
- **#7050 MERGED**: ACP client chạy nanobot qua stdio subprocess, không cần gateway
- **#6714 OPEN**: Continue channel conversation (Telegram, etc.) từ WebUI Overview
- **#5234 OPEN**: Integrate mst-python metasearch (DuckDuckGo + Google + Brave + Bing RRF merge)

### Cleanup
- **#7075 MERGED**: Xóa unused runtime paths, client state, locale entries
- **#7052 MERGED**: Retire JSONL history, chỉ dùng SQLite từ 0.5.1
- **#5498 CLOSED**: Agent TUI onboarding unify, net -2800 dòng

## 4. Điểm nổi bật cộng đồng

- **#7084 OPEN (0 comment)**: Context leak giữa các room/channel từ v0.5.0 → nghiêm trọng nhưng chưa ai response
- **#7077 OPEN (3 comment)**: MCP server tools không được call trong 0.5.0
- **#7073 OPEN (0 comment, 1 👍)**: Windows PermissionError khi install lock
- **#7079 OPEN (0 comment)**: OpenAI stream phát answer text trước reasoning trong cùng delta

## 5. Ổn định & Bugs

### Đã fix
- RSS scaling với history size thay vì cache count (#7070)
- Length-truncated archive checkpoints recovery (#7063)
- Windows lock permission cross-elevation (#7076)
- IPv6 parsing (#7074)
- Idle compaction rejection do fresh estimate vượt budget (#7057)
- OpenAI transcription default từ `whisper-1` (shutdown Feb 2027) sang `gpt-transcribe` (#7069)

### Đang xử lý
- Context leak giữa rooms (#7084) → chưa có PR
- MCP tools không call (#7077) → chưa có PR  
- Reasoning exhaustion trong normal agent loop (#7064) → PR open
- Compaction progress loss (#7066) → PR open

## 6. Yêu cầu tính năng

- **#7058 OPEN**: Cho phép config `yield_time_ms` default cho exec tool (hiện hardcode 1000ms)
- **#7082 CLOSED → REOPENED**: WebUI hiển thị channel-sourced sessions (Telegram, etc.)
- **#6240 OPEN**: Model preset descriptions (usage notes metadata)

## 7. Phản hồi người dùng

### Tích cực
- WebUI search cải thiện (#7044): giờ tìm được old messages trong closed conversations
- ACP stdio mode (#7050): không cần gateway nữa, dễ integrate

### Vấn đề
- Context leak (#7084): sessions "merge" không riêng biệt
- MCP tools không hoạt động (#7077): regression từ 0.5.0
- Windows permission (#7073): service account vs user account conflict

## 8. Backlog & Roadmap

### In Progress
- Channel conversation continuation từ WebUI (#6714)
- Metasearch integration (#5234)
- AgentRunner length recovery hardening (#7064)
- Compaction state preservation (#7066)

### Planned (từ PR descriptions)
- Full config editor contract sharing với WebUI (#5497 closed → conflict, có thể reopen)
- Agent TUI onboarding rebuild (#5498 closed → conflict)

### Technical Debt Paid
- JSONL removal (#7052): 0.5.1 SQLite-only
- Unused code removal (#7075)
- Net -2800+ lines từ onboarding refactor

---

**Tín hiệu tốt**: Performance fixes đang ship liên tục, cleanup aggressive. **Tín hiệu xấu**: Context leak (#7084) nghiêm trọng nhưng chưa được ưu tiên, MCP regression (#7077) ảnh hưởng tool ecosystem.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo Zeroclaw ngày 2026-12-09

## 1. Tóm tắt hôm nay

Dự án tập trung đóng bugs bảo mật và stability. 11 PR merged trong ngày, chủ yếu fix security holes (shell policy, file access, MCP tool descriptions) và migration issues. Backport security fixes sang v0.9.1 đang prep cho patch release.

## 2. Releases

Không có release mới. Đang chuẩn bị v0.9.1 patch:
- #13158: backport shell path security fix GHSA-c465-588p-7gpc
- #13157: bump wasmtime, serde_json, pin-project-lite
- #13160: retire Lucid memory backend

## 3. Tiến độ dự án

**Security hardening (ưu tiên cao):**
- ✅ #13076: Block macOS credential paths (`~/Library/Keychains`, `~/Library/Application Support`) + Unix dotfiles (`.netrc`, `.git-credentials`, `.npmrc`, shell history)
- ✅ #12950: Fence MCP tool descriptions - scrub secrets, strip control chars, bound length
- ✅ #13097: Fix Windows ACL check accept `TOKEN_OWNER` for elevated admins
- ✅ #13104: Fix supervised SOP skip approval gate khi step 1 decide=no

**Plugin system:**
- ✅ #13105: Serialize legacy migration với `.zeroclaw-package-lock-v1`
- ✅ #13102: Report strict-refused packages trong `plugin info` và `list --verify`
- 🔄 #12216: Multiple plugin registry origins (needs maintainer review)

**Provider/model support:**
- ✅ #13149: Add Lunomi provider (OpenAI-compatible)
- 🔄 #12578: Qwen MP4 video input support
- 🔄 #12579: Route MCP MP4 resources sang Qwen video
- ✅ #13095: Preserve composition sibling constraints trong schema cleaning

**Memory/runtime:**
- ✅ #13109: Bound unlimited memory recall + follow channel config reloads
- 🔄 #12508: Preserve individual agent autosave messages (UUID keys thay vì fixed)

**Config/migration:**
- ✅ #12981: Refuse migration write duplicate channel roots
- ✅ #13161: Fix V2 migration lose channels khi dùng `[channels_config]`

## 4. Điểm nổi bật cộng đồng

**Issue có tương tác:**
- #12422 (19 comments): RFC operator-managed service credentials - scoped token injection không expose cho model
- #11817, #11358: Plugin signature_mode=strict issues - cả hai vừa closed

**Security focus:**
- Nhiều contributor (@sanketpatel32, @tidux, @JordanTheJet) active trên security PRs
- Community quan tâm path traversal và credential leakage

## 5. Ổn định & Bugs

**Fixed hôm nay:**
- Shell policy từ chối quoted heredocs chứa parentheses/globs/`$VAR` (#13154 - still open)
- WebP decode không enforce `max_alloc` trong WhatsApp preview (#12848)
- GitHub installation repos chỉ fetch page đầu (#12984)
- Skill creation bỏ qua prompt-mode tool calls (#13008)
- Serde 1.0.229 yanked (#13159, #13153)

**Đang theo dõi:**
- #12979: Terminal state write failure để lại session `running`
- #13154: Shell policy quá strict với heredocs

## 6. Yêu cầu tính năng

**Active RFCs:**
- #12422: Operator-managed service credentials (19 comments - đang design)

**Features in progress:**
- #11869: Opt-in SSH transport reuse cho delegate/shell tools
- #12216: Multiple plugin registries (private + public)
- Qwen video support (#12578, #12579)

## 7. Phản hồi người dùng

**Pain points:**
- Plugin migration unsafe (không có lock, race conditions) → fixed #13105
- Strict signature mode hide installed packages → fixed #13102
- Config migration break setup với dual channel roots → fixed #12981, #13161
- Default forbidden_paths thiếu macOS secrets → fixed #13076

**Positives:**
Không có feedback trực tiếp, nhưng velocity cao (11 PRs merged/ngày) cho thấy maintainers responsive.

## 8. Backlog & Roadmap

**v0.9.1 patch scope:**
- Security fixes backport (shell, deps)
- Retire Lucid memory backend
- Target: gần sẵn sàng (3 PRs open)

**Master branch priorities:**
1. Security hardening (MCP, file access, shell)
2. Provider expansion (Lunomi added, Qwen video WIP)
3. Plugin system stability
4. Memory backend improvements

**Technical debt:**
- #13096: Extract observability crate (refactor series #12697)
- #12962: rcgen 0.13→0.14 bump (dependency cleanup)

---

**Trend:** Sprint tập trung stability + security trước khi ship v0.9.1. Master branch song song develop features mới (video, multi-registry). Codebase đang mature - ít breaking changes, nhiều safety rails.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 2026-12-09

## 1. Tóm tắt hôm nay

Không có hoạt động mới. 8 PR cũ được đóng (tạo tháng 2-4, đóng ngày 8-9/12). Không có issue, release, hay commit mới.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**8 PR đóng (tất cả cũ):**

- **#257** (tạo 2/2026, đóng 9/12): Tắt nén UPX vì tăng gấp đôi memory
- **#2363** (tạo 4/2026, đóng 8/12): Fix WebSocket auth và chuẩn hóa header - bug channel
- **6 PR merge** (#1546, #1543, #1551, #1558, #1555, #1559) - tác giả @xuwei-xy, tạo 3/2026, đóng 8/12: Gộp nhiều PR cũ (#1467-#1520, #1417-#1428, #1313-#1390)

**Nhận xét:**
- Dọn dẹp backlog PR cũ (9 tháng tuổi)
- Không có development mới
- Có thể dự án đang ngưng hoặc chuyển sang maintenance mode

## 4. Điểm nổi bật cộng đồng

Không có. Các PR đóng có 0 reaction, không có bình luận.

## 5. Ổn định & Bugs

**Đã fix:**
- WebSocket auth headers (#2363)
- UPX compression memory leak (#257)

Không có bug report mới.

## 6. Yêu cầu tính năng

Không có.

## 7. Phản hồi người dùng

Không có tương tác. 0 comment, 0 reaction trên tất cả PR.

## 8. Backlog & Roadmap

Không rõ. Dự án trông như đang hibernate:
- PR cũ 9 tháng mới đóng
- Không có activity mới
- Không có thông tin roadmap

**Khuyến nghị:** Kiểm tra commit history và discussions để xác nhận tình trạng dự án.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 2026-12-09

## 1. Tóm tắt hôm nay

Ngày tập trung vào sửa lỗi và cải thiện định tuyến tin nhắn. 4 PR đã merge trong ngày xử lý các bug về permissions, cross-session context, và router logic. Có 2 PR về tính năng mới đang mở: Linear Agents API integration và iMessage native backend.

## 2. Releases

Không có release chính thức. Có 2 PR bot (#4656, #4651) cập nhật hardened agent images cho `v2026.11.0`, nhưng đây là refresh image chứ không phải version mới.

## 3. Tiến độ dự án

**Đã merge (4 PRs):**

- **#4654** - Router gate cho restrict-only per-wiring. Thêm extension point giữa engagement evaluation và `deliverToAgent` cho rate limits và routing policies per-agent.

- **#4653** - Cross-session context giờ mang `platformMessageId` trên live sibling echoes, giúp wake-context providers biết session đã có message nào.

- **#655** - Router giờ drop admin slash commands bị deny khi `wake=false` (trên `ignored_message_policy: 'accumulate'`). Trước đó non-admin dùng `/clear` vẫn trigger lỗi dù message không wake agent.

- **#4652** - Name-prompt interceptor chỉ upsert user khi prompt match. Trước đó mọi message trong unwired channel đều trigger DB write không cần thiết.

**Đang mở (4 PRs):**

- **#4650** - Linear Agents API mode (opt-in qua `LINEAR_MODE=agent-sessions`). OAuth app có thể @-mention thay vì reply mọi comment. Lớn, cần review kỹ.

- **#4648** - iMessage local backend chạy native trên `@spectrum-ts/imessage-local`. Fix vấn đề message không tới một số contact hoặc tới dạng SMS thay vì iMessage.

**Xu hướng:** Tối ưu định tuyến và giảm DB overhead. Mở rộng sang các platform adapter mới (Linear, iMessage cải tiến).

## 4. Điểm nổi bật cộng đồng

Không có issues hoặc PRs với nhiều reaction/comment. Các PRs đều 0 👍, không có discussion thread. Có vẻ team nhỏ hoặc nội bộ.

## 5. Ổn định & Bugs

**Đã fix:**
- Permissions module trigger DB write không cần thiết trên unwired channels
- Admin slash commands leak lỗi khi `wake=false`
- Cross-session context thiếu `platformMessageId` trên live echoes
- iMessage reliability issues (đang trong PR #4648)

**Đang xử lý:**
- #4648 chưa merge, iMessage vẫn gửi tin nhắn không ổn định

## 6. Yêu cầu tính năng

- **Linear Agents API** (#4650): Cho phép agent hoạt động như Linear agent chính thức, @-mention driven thay vì comment-driven
- **Router engagement gates** (#4654 - đã merge): Cho modules định nghĩa routing policies, rate limits per-wiring

## 7. Phản hồi người dùng

Không có phản hồi trực tiếp từ users trong dữ liệu. Các PRs do team core tạo và merge nhanh (cùng ngày).

## 8. Backlog & Roadmap

Không có roadmap công khai. Dựa vào PRs:
- Tiếp tục mở rộng platform adapters (Linear, iMessage)
- Tinh chỉnh router và engagement logic
- Giảm DB overhead (pattern thấy trong #4652)

---

**Kết luận:** Ngày phát triển ổn định, tập trung chất lượng. 4 bugfixes merge, 2 tính năng mới đang review. Không có drama hoặc breaking changes.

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

# Báo cáo QwenPaw - 2026-12-09

## 📊 Tóm tắt hôm nay

Không có release mới. 30 PRs mở (trên tổng 50), tập trung sửa bug race condition, memory leak, truncation logic, và thêm pluggable session storage. Issue nổi bật: đề xuất multiple chat agents song song (#9134).

---

## 🔄 Releases

Không có.

---

## 🚀 Tiến độ dự án

### Vá lỗi nghiêm trọng (High-impact fixes)

**Race conditions & resource leaks** (cùng tác giả @0204zll, cùng ngày):
- #9153: delivery group isolation → crash khi ACL fail
- #9152: QPM quota leak khi cancel trước khi dispatch
- #9147: usage history xóa nhầm khi transient read error
- #9146: cron job desync khi cancel giữa chừng
- #9145: auto-memory queue strand khi backend task cancel
- #9142: SQLite connection leak khi recovery fail
- #9140: QPM quota tính nhầm (issue kèm)

→ **Insight**: batch fix về concurrency correctness. Contributor có vẻ audit codebase theo systematic pattern (cancel safety, cleanup path).

**Data corruption fixes**:
- #9151: `read_file` đếm trailing newline → off-by-one (#9150)
- #9149: re-truncation cắt giữa dòng → model đọc thiếu data (#9148)
- #8933: video_memory themes coercion → null crash (#8931)
- #8932: video segmentation không cap max_scene_sec (#8930)
- #8905: JSON pointer negative index → ghi sai phần tử
- #8907: empty text block trong structured output → extract fail

**Provider fixes**:
- #8061: custom gateway reject prompt_cache_key (#8058, đóng sau 2 tháng)
- #8974: OpenAI-compatible gateway bỏ sót `max_input_tokens` (#8890)
- #8615: gateway context-overflow 400s không nhận ra

### Tính năng mới

**#9154: Pluggable session storage** (XL size)
- Agent config giờ chọn được storage provider từ plugin
- Default vẫn là SQLite append-only
- Missing provider hoặc sai config → fail explicit

→ **Mục đích rõ**: mở đường cho distributed storage (issue #9143 đề cập Platform-Worker architecture).

**#9141: Desearch web search provider** (first-time contributor @Chkhikvadze)
- Thêm Desearch vào Agent → Tools → Web Search
- API key từ per-agent credential store

**#8648 + #8647 + #8649: Local engine + GPU controls** (3-PR stack, size XXL total)
- llama.cpp GPU controls + runtime auto-update
- Managed MLX engine
- Console UI cho cả 3

→ Chưa merge, review chậm (tạo từ 2026-11-09).

### Cải thiện UX

**#8434: Quick Add Model button** (mở từ 2026-10-26)
- Thêm model vào provider cũ: trước đây 5 bước, giờ 1 modal
- Review chậm → contributor có vẻ bỏ cuộc (không reply từ lần review cuối)

**#8961: Markdown strikethrough double-tilde** (#8893 related)
- Fix `~` đơn parse thành `<del>` → ranges như `600~1500 t/s` bị gạch ngang
- Requires `~~text~~` đúng spec GFM

**#8917: JSON extraction longest-valid scan**
- Extract JSON từ LLM output: trước chỉ slice rfind → fail khi prose bracket trailing
- Giờ scan longest valid span

### Infrastructure

**#9050: Clamp ZIP timestamps to 1980** (#9026)
- Backup abort nếu skill-pool file có mtime < 1980
- Clamp về ZIP epoch thay vì crash

**#9049: Windows mypy fix** (đóng)
- Pre-commit mypy fail trên Windows (10 errors local_sandbox.py)
- Linux CI pass → Windows contributors bị block

**#9016: Browser timeout=0 preserve**
- Explicit `timeout=0` bị replace thành 30s default
- Fix: pass zero unchanged tới Playwright

**#9022: Feishu ignore @all** (first-timer @ZpitQ)
- Group broadcast trigger bot ngay cả khi không mention
- Thêm switch "Ignore @Everyone" (default off)

---

## 🔥 Điểm nổi bật cộng đồng

**#9134: Multiple Chat Agents** (mới hôm nay, @wheza99)
> Agent gọi `chat_agents` nhiều lần, song song, không cần chờ finish.

→ **Yêu cầu rõ**: parallelism trong agent-to-agent calls. Hiện tại chưa có reply từ maintainer.

**#8359: Hub trong container → Docker runtime fail** (mở 2026-10-21, 3 comments)
> Readiness probe hardcode 127.0.0.1 → Errno 111 khi Hub chạy trong container.

→ Deployment blocker cho containerized setup. Chưa có fix.

**#9076: Linux browser detection sai** (đóng hôm nay)
> Default browser probe nhầm non-browser (`kfmclient`) thành Chromium → browser tool chết hoàn toàn.

→ Maintainer hỏi "can you try latest?" → user không reply → đóng.

**#9143: Remote tool execution proposal** (mới hôm nay, @wenjunlong)
> Tách Agent Runtime vs tool execution environment. Enterprise đã implement, muốn upstream.

→ **Strategic**: maintainer đã suggest direction này ở #8959. Giờ có impl sẵn chờ integrate.

---

## 🐛 Ổn định & Bugs

### Critical (ảnh hưởng production)

- **Race conditions**: 7 PRs cùng ngày fix cancel/cleanup path
- **Data loss**: usage history overwrite (#9147), JSON pointer wrong-element write (#8905)
- **Deployment blockers**: Hub containerized fail (#8359), Linux browser detection (#9076 đóng chưa confirm fix)

### Medium

- **Tool accuracy**: read_file off-by-one (#9151), truncation skip line (#9149)
- **Provider compat**: prompt_cache_key reject (#8061), max_input_tokens missing (#8974)
- **UX bugs**: Markdown strikethrough (#8961), empty text block (#8907)

### Low (edge cases)

- ZIP timestamp < 1980 (#9050)
- Timeout=0 không preserve (#9016)

**Trend**: bug density cao. 7 concurrency fixes cùng ngày → suggest audit hoặc test coverage push.

---

## 💡 Yêu cầu tính năng

### Mới hôm nay

1. **#9134: Parallel chat_agents** → không có design discussion yet
2. **#9143: Remote tool execution** → enterprise impl sẵn, maintainer đã có hướng

### Pending lâu

1. **#8648 stack: Local engine GPU controls** (XXL, 1 tháng chưa merge)
2. **#8434: Quick Add Model** (1.5 tháng, review stalled)

**Pattern**: feature PRs lớn review chậm, small fixes merge nhanh hơn.

---

## 💬 Phản hồi người dùng

### Deployment pain

- **#8359**: Hub containerized setup broken → không có ETA fix
- **#9076**: Linux browser tool completely unusable → đóng mà chưa có confirmation

### Developer experience

- **#9044**: Windows pre-commit mypy fail → breaking DX cho Windows contributors
- **#8961**: Tilde strikethrough → Chinese ranges `600~1500` vỡ UI

### Enterprise adoption

- **#9143**: Enterprise đã fork để tách tool execution → muốn upstream
- **#8061**: Custom gateway reject cache params → blocking 2 tháng mới có fix

**Sentiment**: production users gặp blocker không có timeline, nhưng active contributors fix bug nhanh.

---

## 📋 Backlog & Roadmap

### Merged/closed hôm nay

- 3 PRs đóng: #9049 (Windows mypy), #8061 (prompt_cache_key), #8893 (console model scope)

### Blockers chưa resolve

1. Hub containerized deployment (#8359)
2. Parallel chat_agents API (#9134 mới)
3. Remote tool execution architecture (#9143)

### In-flight large features

1. Local engine stack (#8648/8647/8649) → 1 tháng chưa merge
2. Pluggable session storage (#9154) → mới hôm nay

**Insight**: maintainer focus vào correctness (7 race-condition fixes) hơn là feature velocity. Large feature PRs stall lâu.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*