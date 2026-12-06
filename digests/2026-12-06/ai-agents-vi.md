# Bản tin Hệ sinh thái Hermes Agent 2026-12-06

> Issues: 127 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-06 02:00 UTC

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

⚠️ Tạo tóm tắt thất bại.

---

## So sánh hệ sinh thái chéo

# Báo cáo So sánh Hệ sinh thái AI Agent - 2026-12-06

## 1. Tổng quan hệ sinh thái

Hệ sinh thái chia 3 tier rõ:

**Tier 1 - Production-grade** (OpenClaw): 153 issues, 500 PRs, 3 releases/ngày. Session reliability + tool policy + SQLite perf. Beta ship session sharing + iPhone redesign. Extended-stable channel ổn trên October base.

**Tier 2 - Active development** (Zeroclaw, NanoBot, QwenPaw): 20-50 PRs, focus kiến trúc + UX polish. Zeroclaw tái cấu trúc runtime + durable sessions. NanoBot polish WebUI + CI. QwenPaw fix cross-platform (Linux, Windows).

**Tier 3 - Low activity** (NanoClaw, PicoClaw, IronClaw, NullClaw): 0-4 PRs. Maintenance mode hoặc stale. PicoClaw cleanup backlog. IronClaw merge PR 6 tháng tuổi.

**Hermes Agent**: 127 issues, 500 PRs, 0 releases. Tóm tắt thất bại → không có visibility.

## 2. Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Mức độ tương tác | Trạng thái |
|-------|--------|-----|----------|------------------|-----------|
| **OpenClaw** | 153 | 500 | 3 | 🔥 Cao (24 comments/issue top) | Production, multi-channel ship |
| **Hermes Agent** | 127 | 500 | 0 | ❓ Không rõ (tóm tắt fail) | Unknown |
| **Zeroclaw** | 7 | 50 | 0 | 🟡 Trung bình | Refactor lớn (runtime + sessions) |
| **NanoBot** | 3 | 20 | 0 | 🟢 Tích cực (WebUI polish) | UX improvements + CI speed |
| **QwenPaw** | 3 | 12 | 0 | 🟢 Responsive (bug→PR cùng ngày) | Cross-platform fixes |
| **NanoClaw** | 0 | 3 | 0 | ⚪ Yên tĩnh | Maintenance (leak fix) |
| **PicoClaw** | 2 | 4 | 0 | 🔴 Thấp (stale bot) | Cleanup backlog |
| **IronClaw** | 0 | 1 | 0 | 🔴 Rất thấp | Merge PR 6 tháng |
| **NullClaw** | 0 | 0 | 0 | ⚫ Không hoạt động | Dormant |

## 3. Vị thế Hermes Agent

**Vấn đề lớn**: Tóm tắt thất bại → không đánh giá được.

**Giả định từ chỉ số**:
- 127 issues + 500 PRs: scale tương tự OpenClaw
- 0 releases: hoặc không ship, hoặc ship qua channel khác
- Nếu là Tier 1: cần release cadence + community report minh bạch
- Nếu là Tier 2-3: 500 PRs quá cao cho dev phase

**Risk**: Không có summary visibility → cộng đồng không track được tiến độ. OpenClaw ship 3 releases/ngày với 500 PRs. Hermes 500 PRs mà 0 releases = stuck pipeline hoặc private development.

## 4. Hướng kỹ thuật chung

**Session & State Management**:
- OpenClaw: Durable history across entrances (#13084)
- Zeroclaw: Session coordinator kernel + recovery (#12967)
- Trend: Long-lived context, crash recovery

**Tool Policy & Security**:
- OpenClaw: ACP helpers, MCP bundle projection, tool approval fix (#10968)
- NanoBot: Sandboxing request (#2569), secret boundary (#6992)
- Trend: Sandbox execution, secret isolation

**Cross-platform Reliability**:
- QwenPaw: Linux browser detection (#9078), Windows shell (#9074)
- OpenClaw: Windows ACL hardening (#13097)
- NanoBot: Bun compatibility (#7010)
- Trend: Desktop parity (Linux, Windows, macOS)

**Performance Optimization**:
- OpenClaw: SQLite archive pruning (#213133)
- NanoBot: Test Impact Analysis (#6999)
- QwenPaw: Asset compression 69.5% (#9080)
- Trend: Build speed + storage efficiency

**Provider Expansion**:
- Zeroclaw: OpenAI thinking (#12059), Qwen video (#12578)
- OpenClaw: Model fallback improvements (v2026.12.3)
- Trend: Multimodal + reasoning levels

## 5. Điểm khác biệt

### Chiến lược Release

**OpenClaw**: Ship 3 channels (stable, extended-stable, beta). Release hàng ngày. Changelogs chi tiết.

**Zeroclaw/NanoBot/QwenPaw**: No releases. Focus architecture + UX. Ship khi ready.

**PicoClaw/IronClaw**: Maintenance mode. Merge cũ, không ship mới.

### Community Engagement

**OpenClaw**: 24 comments/issue top. Silver/platinum badges. Hot topics (WhatsApp backfill #50093, session watchdog).

**QwenPaw**: Responsive (bug→PR cùng ngày). Data-driven (69.5% compression).

**Zeroclaw**: Low interaction. Internal focus.

**NanoBot**: 3 comments max. Small community hoặc private Slack.

### Technical Ambition

**Zeroclaw**: Largest refactor. Runtime modularization (#12697) + durable sessions (#13084) = multi-month effort.

**OpenClaw**: Incremental stability. Session reliability + tool policy + SQLite perf.

**NanoBot**: Polish wave. WebUI UX (10/20 PRs trong 24h).

**QwenPaw**: Cross-platform parity. Linux, Windows pains.

### Security Posture

**NanoBot**: Security backlog visible (#2569 sandboxing, #6992 secrets). Chưa implement.

**OpenClaw**: Security shipped (approval fix #10968, ACL hardening #13097, MCP warnings #213651).

**QwenPaw**: Validation gaps (null usage #9077).

## 6. Mức độ trưởng thành cộng đồng

### Mature (OpenClaw)
- Badges (silver, platinum, off-meta)
- Multi-channel releases
- Pain point tracking (#50093 - 22 comments)
- Documentation feedback loop

### Growing (NanoBot, QwenPaw)
- Active PRs
- Responsive maintainers
- Backlog visible
- Chưa có structured community programs

### Early (Zeroclaw)
- Internal-first
- Low external interaction
- Large refactors without community prep

### Maintenance (PicoClaw, IronClaw)
- Stale bot active
- 6-month PR merges
- No roadmap visibility

### Dormant (NullClaw)
- Zero activity

**Hermes**: Unknown. 127 issues nhưng không có summary → hoặc tooling broken hoặc private development.

## 7. Tín hiệu xu hướng

### Hội tụ về Standards

**ACP Protocol**: OpenClaw cutover gateway webchat (#12654). Zeroclaw ACP session store fixes (#11675). Trend: Shared protocol cho agent communication.

**Durable Sessions**: OpenClaw entrance-wide (#13084), Zeroclaw coordinator kernel (#12967). Trend: Long-lived memory, crash recovery.

**Tool Sandboxing**: NanoBot #2569 (sandlock/bubblewrap), OpenClaw approval enforcement (#10968). Trend: OS-level isolation thay vì regex deny-list.

### Phân hóa Platform

**Desktop-first** (QwenPaw): Linux browser, Windows shell. Desktop parity pain.

**Server-first** (OpenClaw, Zeroclaw): Gateway, channels (Telegram, WhatsApp, Matrix). Gateway restart survival.

**Hybrid** (NanoBot): WebUI polish + TUI + automation. Multi-interface.

### Performance Ceiling

**SQLite limits**: OpenClaw archive pruning (#213133 - 70MB overflow). Zeroclaw integrity check (#212926 - >300s block).

**CI speed**: NanoBot Test Impact Analysis (#6999). QwenPaw asset compression (#9080).

Trend: Optimization khi scale. SQLite không đủ cho high-volume sessions → migration sang distributed stores?

### Security Maturity Gap

**OpenClaw**: Shipped fixes (approval, ACL, MCP warnings).

**NanoBot/QwenPaw**: Backlog visible, chưa implement. Sandboxing, secrets, validation.

Trend: Security debt accumulate ở younger projects. Cần address trước production scale.

### Ecosystem Fragmentation Risk

9 dự án, 4 tiers, không có shared roadmap. OpenClaw ship 3 releases/ngày. Zeroclaw refactor multi-month. PicoClaw stale. Hermes unknown.

**Risk**: Effort duplication. Incompatible protocols. Community split.

**Opportunity**: Standards emerge (ACP, durable sessions). Collaboration potential nếu maintainers align.

---

## Kết luận

**OpenClaw**: Leader. Production-grade, multi-channel, community-driven.

**Zeroclaw/NanoBot/QwenPaw**: Active. Focus khác (architecture vs UX vs cross-platform).

**Hermes**: Unknown. 500 PRs + 0 releases = blocker hoặc private. Cần visibility.

**PicoClaw/IronClaw/NullClaw**: Low/no activity. Maintenance hoặc dormant.

**Ecosystem health**: Hội tụ về standards (ACP, durable sessions, sandboxing) nhưng fragmentation risk cao. Cần shared roadmap + collaboration.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# 📊 Báo cáo OpenClaw - 2026-12-06

## 1. Tóm tắt hôm nay

OpenClaw ship 3 release (2026.12.3 stable, 2026.10.35 extended-stable, 2026.12.6-beta.1). Nhiều PR merged fix session state, security, Gateway restart. Issues focus on tool policy bugs, Telegram stability, SQLite performance.

## 2. 🚀 Releases

### v2026.12.3 (Stable)
- **Plugin install safety**: Plugin từ interrupted install block cho tới khi capabilities được approve
- **Messaging access rules**: WhatsApp/Matrix deny khi allowlist empty, linked senders preserve role
- **Model fallback improvements**: Không còn duplicate completion requests

### v2026.10.35 (Extended-Stable/LTS)
Gateway-only patch từ October 2026 + security updates + reliability fixes + new model support

### v2026.12.6-beta.1
- **Session sharing granular**: Invite per-session với role limits, manage qua UI hoặc iPhone
- **iPhone chat redesign**: Sidebar show pinned/active chats, native sheet chọn model/effort, follow từ Lock Screen/Dynamic Island

## 3. 📈 Tiến độ dự án

### PRs merged/active hôm nay:

**High priority fixes:**
- #213653 (closed): Worker reserve refill at admitted commit → fix cloud worker scheduling race
- #213476 (closed): Child agents survive graceful Gateway restart → không mất work của sub-agent
- #212391 (closed): First npm→dev switch finish correctly → migration không fail halfway
- #210838 (closed): Doctor canonicalize legacy session rows sau schema upgrade → 2026.9.x→2026.11.13 migration complete
- #211870 (closed): Session dispatch work với hardlinked bundles → npm install layout no fail

**Active critical PRs:**
- #213579: Retire bundled Dreaming preserve existing memory → breaking change có migration path
- #213523: Runtime context append-only → stability cho Google cached prefix + Interactions
- #213553: Usage sum fix khi sessions behind transcript → SQLite busy stores show overview
- #213542: Claude CLI deliver answer before pause → `sessions_yield` không clear text

**Security/safety:**
- #213638: Ollama stream diagnostics consistent → provider explanation match other failures
- #213651: MCP connection warnings show server origin only → không leak full endpoint
- #213656: Debug capture redaction match request redaction → safe sharing
- #213100: Question answer ownership enforcement → no one can submit others' `ask_user` answer
- #146138: SQL injection prevention in memory schema params → reject unsafe identifiers

## 4. 🔥 Điểm nổi bật cộng đồng

### Issues nhiều comments:
1. **#196199** (24 bình luận, 🦪 silver): Codex helper completions fail resume parent → lock users khỏi assistant. Regression từ 2026.10.10
2. **#205007** (22 bình luận, 🦪 silver): Security concern về device takeover, GO BSD license leak
3. **#50093** (22 bình luận, 🐚 platinum): WhatsApp backfill missed messages sau reconnection → lost messages không recover được

### Hot topics:
- **Session stability**: 5+ issues về session controller watchdog, cleanup deadlock, async scope closed errors
- **Telegram reliability**: Issues về hot restart fail, 10-min disconnect cadence, group history auth
- **Tool policy bugs**: ACP helpers no tools, presence tool fail, MCP bundle bypass profile

## 5. 🐛 Ổn định & Bugs

### Critical bugs đang fix:
- **#212925**: Model runtime deadlock storeWriterQueue timeout 360s while `/readyz` 200 → silent failure
- **#212926**: SQLite integrity check >300s trigger permanent cleanup_pending block → no new sessions
- **#208686**: `AsyncWorkScopeClosedError` sau scheduler job drain → session permanently stuck
- **#213571**: Telegram hot restart fail on disabled account SecretRef → whole Gateway restart

### Regressions:
- **#193377**: 2026.10.10 Codex local-relay 502 recur → merged fix absent từ bundle
- **#205566**: Control UI replies timeout → 360s watchdog abort pre-flight compaction on long sessions

### SQLite performance issues:
- **#213133**: Archive pruning read 70MB overflow pages mỗi pass khi 0 rows expired → 10-13.5s wasted

## 6. ✨ Yêu cầu tính năng

### High-priority requests:
- **#151178** (🌊 off-meta): Active Memory delegate escalation to plugin provider → plugin control deep recall
- **#56349** (🐚 platinum): Unbypassable outbound policy enforcement → pre-send validation guarantee
- **#192888** (🌊 off-meta): Scoped RBAC cho multiplayer → contributor access contract

### Product decisions needed:
- **#130247**: Cron jobs cần `--until` / `--max-runs` / expire flag → no end condition hiện tại
- **#209231**: Docs drift across PRs → PR review + Docs Agent see one slice only
- **#131897**: Plugin update availability trong `plugins list` / UI → no visibility hiện tại

## 7. 💬 Phản hồi người dùng

### Trải nghiệm tích cực:
- Release launcher conversion smooth (npm/Homebrew → releases)
- Session sharing + iPhone redesign well-received trong beta
- Plugin install safety tăng confidence

### Pain points:
- **WhatsApp**: 503 drops silently lose messages → no backfill (#50093)
- **Windows**: Gateway startup timeout unreliable detection → false failures (#213414)
- **Linux AppImage**: Dashboard blank on GNOME/Wayland → unusable (#175745)
- **Tool confusion**: Available tools rejected "not available in this turn" sau checkpoint (#213148)

### Documentation gaps:
- Proxy attribution 403 no hint về loopback fix (#213486)
- npm install inside nvm misdetected as Git checkout → wrong update advice (#213161)

## 8. 🗺️ Backlog & Roadmap

### Immediate pipeline (P0-P1):
- Gateway restart stability (worker adoption, session controller)
- Tool policy consistency (MCP bundle projection, ACP helper tools)
- Telegram reliability (hot restart, disconnect cadence)
- SQLite performance (archive pruning, maintenance failure logging)

### Design proposals active:
- **#187891**: Retained protected content for Codex coding → security foundation review
- **#213428**: Scoped Discord thread creation → scheduled event job portal claim

### Technical debt:
- Dreaming retirement migration (#213579) → major breaking change
- Runtime context refactor (#213523) → wire role stability
- Cron end conditions (#130247) → scheduler completeness
- Plugin update visibility (#131897) → operator UX gap

---

**Trend**: Team focus on **session reliability** (restart survival, watchdog tuning) + **tool policy correctness** (MCP, ACP, bundle projection) + **SQLite optimization**. Beta channel test session sharing + iPhone redesign. Extended-stable channel steady on October base + security patches.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot - 2026-12-06

## 📊 Tóm tắt hôm nay

Không có release mới. Hoạt động tập trung vào cải thiện WebUI (UX flow, validation, error handling), tối ưu CI/CD (Test Impact Analysis, caching), và bắt đầu xử lý backlog security (sandboxing, secret boundary). 20 PRs trong vòng 24h, chủ yếu polish và perf.

---

## 🚀 Releases

Không có.

---

## 🔨 Tiến độ dự án

### Merged hôm nay (10 PRs)

**WebUI Polish Wave:**
- #7004: Chats panel không auto-pin trên màn hình nhỏ nữa (NAN-622)
- #7003: Model setup validation tốt hơn, 401/403 auth error hiện đúng thay vì "not_configured" (NAN-618)
- #7005: Guard unsaved runtime config trước khi thoát Settings, thêm restart toast (NAN-620)
- #7006: Model setup feedback rõ ràng hơn (không còn silent fail), disconnect recovery guidance (NAN-619)
- #6922: Topic titles tự update theo task thay vì cố định sau reply đầu
- #6988: Optional reply preview trong browser notification
- #6998: Trigger commands copy đúng gateway, show latest message
- #7009: ESLint rule bắt buộc dùng shared Toast thay vì custom alert banners
- #7000: Docs - update release link, improve README readability
- #6993: README streamline - bỏ boilerplate "Why nanobot", giữ showcase + quick start

**CI/CD Speed:**
- #6999: Test Impact Analysis (module-level), parallel job, cache - giảm CI time, giữ nguyên coverage
- #7007: Fix Python 3.14 coverage failure (ctrace core với `--cov-context`)

**TUI:**
- #7001: Double Esc edit previous message
- #7008: OSC 7501 status report (pane working/idle/needs attention)

**Channel:**
- #7002: WebSocket static validation errors giờ surface rõ ràng (NAN-621)

### Open PRs (5 PRs)

- #7010 (mới): Source TUI reuse Bun 1.3.6 thay vì download 1.3.13 khi timeout
- #6997: WebUI perf - giảm rendering work (chat, settings, navigation)
- #5609: Microsoft delegated OAuth cho Office365/Outlook (thay basic auth)
- #5606: Email filter by recipient alias
- #6032: Local trusted extension surface (conflict flag)

### Xu hướng

**Short-term:** WebUI UX polish gần xong (10/20 PRs trong 24h là WebUI). Setup flow, error feedback, navigation đã được xử lý kỹ.

**Mid-term:** Security hardening bắt đầu (sandboxing #2569, secret boundary #6992), channel expansion (OAuth email #5609, recipient filter #5606).

---

## 💬 Điểm nổi bật cộng đồng

**#2569 (👍 1, 3 comments):** OS-level sandboxing cho tool execution - regex deny-list không đủ, cần sandlock/bubblewrap. Nhiều discussion về bypassable paths.

**#6996 (2 comments):** Feature request - chạy scheduled script trực tiếp không qua LLM. User muốn monitoring job đơn giản, hiện tại mỗi run = LLM call tốn token.

**#6992 (1 comment):** Secret boundary - agent dùng được credential nhưng không đọc được. Hiện tại credential trong `config.json`, env, hoặc file đều leak.

Các PR merge không có comment thread lớn - mostly internal team work.

---

## 🐛 Ổn định & Bugs

### Fixed
- **WebUI setup flow:** 4 silent failure paths đã fix (#7003, #7006) - unconfigured model send, auth error misreport, local model load
- **Context preservation:** Unsaved runtime config guard (#7005)
- **CI regression:** Python 3.14 coverage fail (#7007)
- **TUI launcher:** Bun version compatibility (#7010)
- **WebSocket errors:** Static validation messages giờ surface (#7002)

### Ongoing
Không có open bug PR ngoài #7010 (vừa mở).

---

## ✨ Yêu cầu tính năng

**Security (2 issues - critical):**
- #2569: OS-level sandboxing - bypassable regex deny-list → sandlock/bubblewrap
- #6992: Secret boundary - agent use credential mà không read được

**Automation:**
- #6996: Scheduled scripts chạy trực tiếp không qua LLM

**Channel:**
- #5609 (PR open): Microsoft OAuth cho Office365
- #5606 (PR open): Email recipient alias filter

**Extension:**
- #6032 (PR open, conflict flag): Local trusted extension surface

---

## 👥 Phản hồi người dùng

**Pain points:**
- **Security concerns:** Regex-based tool blocking không đủ (#2569), credentials leak qua nhiều paths (#6992)
- **Resource waste:** LLM call cho simple monitoring job (#6996)
- **Setup friction:** Silent failures trong WebUI setup (đã fix #7003, #7006)

**Quality of life wins:**
- WebUI polish wave đáng kể (setup flow, error messages, topic naming)
- TUI edit previous message (#7001)
- CI faster (#6999)

---

## 📋 Backlog & Roadmap

**Immediate (đang active):**
- WebUI perf (#6997 open)
- TUI Bun compatibility (#7010 open)

**Security queue (high priority, chưa start):**
- Sandboxing implementation (#2569)
- Secret boundary system (#6992)

**Channel expansion (PRs open, cần review):**
- Microsoft OAuth (#5609)
- Email alias filter (#5606)

**Extension system (conflict):**
- #6032 cần resolve conflict trước khi merge

**Unknown timeline:**
- LLM-free automation (#6996 - vừa request, chưa estimate)

---

**Nhận xét:** Dự án trong giai đoạn polish sau major release. WebUI UX đã xử lý nhiều rough edges. Security backlog (#2569, #6992) critical nhưng chưa có timeline rõ. CI optimization (#6999) là win lớn cho contributor velocity.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo Zeroclaw ngày 2026-12-06

## 1. Tóm tắt hôm nay

Zeroclaw đang trong giai đoạn tái cấu trúc lớn: tách runtime thành các crate nhỏ hơn (#12697), triển khai hệ thống session lâu dài (#13084, #13083, #12967, #12999), và chuyển đổi gateway webchat sang giao thức ACP (#12654). Bug quan trọng về ApprovalManager trong unattended agents đã được đóng (#10968).

## 2. Releases

Không có release mới.

## 3. Tiến độ dự án

### Tái cấu trúc Runtime (#12697)
- **PR #13096**: Tách `zeroclaw-observability` ra khỏi runtime (gom observability, process_stats, cost tracking)
- **Mục tiêu**: Runtime nhỏ hơn, dễ maintain, tái sử dụng modules độc lập

### Hệ thống Session Lâu dài
Chuỗi PR lớn đang được review:
- **#13084**: Kích hoạt durable history trên tất cả entrance (CLI, RPC, ACP, gateway, channels)
- **#13083**: Compose execution scopes, capture approval replies
- **#12999**: Preserve structured output từ providers (reasoning, tools, usage, failures)
- **#12967**: Coordinator kernel cho serialized execution và recovery

Đây là **cải tiến kiến trúc lớn nhất** hiện tại - cho phép agent nhớ context qua nhiều turns và recover sau crash.

### ACP Webchat Cutover (#12654)
- Gateway có thể switch dashboard từ `/ws/chat` sang ACP protocol
- Import legacy conversations, advertise ACP, return 410 cho legacy endpoint
- Chờ maintainer review

### Provider Features
- **#12059**: OpenAI thinking support (runtime-profile reasoning levels)
- **#12578**: Qwen MP4 video input (data:video/mp4;base64)
- **#13095**: Fix schema cleaner bỏ constraints bên cạnh anyOf/oneOf (#13094)

### Plugin Webhooks qua RPC
- **#11322, #11320, #11319**: Forward plugin webhooks từ gateway → core qua RPC
- Đang blocked/cần maintainer review

## 4. Điểm nổi bật cộng đồng

### Issues có nhiều tương tác
- **#12697** (1👍, 5 comments): Tracker cho runtime split - cộng đồng quan tâm đến module hóa
- **#10341** (2 comments): Goal Mode roadmap - feature phức tạp đang được theo dõi

### PRs quan trọng
- **#12995**: Edit Goal objectives và start paused - cải thiện UX cho Goal Mode
- **#13092**: Các fixes nhỏ cho Goal Mode post-publication
- **#12886**: `ask_user` và `escalate_to_human` trên `/ws/chat` - tool quan trọng cho interaction

## 5. Ổn định & Bugs

### Bugs đã fix (closed hôm nay)
- **#10968**: ApprovalManager null trong unattended turns (cron, heartbeat, headless SOP) → risk-profile tool approvals bị vô hiệu
- **#11675**: ACP session store re-stamps created_at khi replace transcript
- **#12766**: Gateway không answer /health khi MCP tools đang connect → liveness probes restart daemon

### Bugs active
- **#13094**: Tool schema cleaner bỏ constraints bên cạnh anyOf/oneOf → PR #13095 đang fix
- **#12287**: Peer-relay chains không bound qua recipient turns (A→B→A)

### Fixes trong PRs
- **#13097**: Windows ACL hardening accept TOKEN_OWNER
- **#12714**: Remove docker shell containers khi timeout
- **#12839**: Giữ created_at của retained rows khi replace ACP transcript
- **#12835**: Carry tool_call_dedup_exempt qua delegate fallback
- **#12819**: Quickstart model discovery dùng entered provider URL
- **#12847**: Install script fail khi prebuilt release lỗi
- **#12841**: Persist conversation history cho webhook channels
- **#13020**: Restore chat input focus sau reconnect

## 6. Yêu cầu tính năng

- **#12287**: Bound peer-relay chains (A→B→A) với hop count limit
- **#12459**: Browser voice cho OIDC sessions (blocked, do-not-merge)
- **#11313**: Publish authorization edits từ `config set/patch` vào running daemon

## 7. Phản hồi người dùng

### Pain points
1. **ApprovalManager bug (#10968)**: Unattended agents bypass risk approvals - đã fix
2. **Gateway health check (#12766)**: Restart loop khi MCP outage - đã fix  
3. **Schema cleaning (#13094)**: Mất constraints → models produce invalid JSON

### Requests
- **#12827**: Thêm Rapid-MLX example vào docs (custom provider slot cho Apple Silicon)
- **#11322**: Plugin webhooks cần forward qua RPC thay vì gateway-only

## 8. Backlog & Roadmap

### Phase hiện tại: Architecture Improvements
1. **Runtime modularization** (#12697): Đang tách observability, tiếp theo là security, tool modules
2. **Durable sessions** (#13084 stack): Lớn nhất, ảnh hưởng toàn bộ codebase
3. **ACP migration** (#12654): Gateway webchat cutover preparation

### Trackers dài hạn
- **#10341**: Goal Mode roadmap (V1, V2 accepted; V3 future)
- **#12697**: Runtime split tracker (nhiều PRs phase 1-3)

### Blocked/Need Review
- #11322, #11320, #11319: Plugin webhooks (need maintainer)
- #11313: Config authorization publish (need maintainer, risk:high)
- #12459: OIDC voice (blocked, risk:medium)

---

**Nhận định tổng thể**: Zeroclaw đang trong đợt refactor lớn cả về kiến trúc (runtime modules, durable sessions) lẫn protocols (ACP cutover). Nhiều bugs quan trọng về security và stability đã được fix. Durable session system là thay đổi lớn nhất, enable agent memories và recovery - sẽ là foundation cho features phức tạp sau này.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 2026-12-06

## 📊 Tóm tắt hôm nay

Không có hoạt động mới. Dọn dẹp backlog: đóng 5 PR cũ (từ tháng 3-4) và 1 issue stale. Bot stale tự động đánh dấu issue #3477 cần attention.

## 🚀 Releases

Không có.

## 📈 Tiến độ dự án

**PR đóng (batch cleanup):**
- #2516: Tắt cron sync-rebase, chỉ giữ manual trigger
- #1555, #1560: Merge fixes từ PR cũ hơn
- #2363: Fix WebSocket auth + chuẩn hóa header casing

**Xu hướng:** Maintainer dọn backlog. Không có code mới.

## 💬 Điểm nổi bật cộng đồng

Không có. Issues đóng là stale bot auto-close.

## 🐛 Ổn định & Bugs

**#3338 [CLOSED]:** Slack media upload fail - `FileSize` không set → SDK reject. Đã stale close.

**#3477 [OPEN, stale]:** Telegram download file bypass proxy setting. Bot API dùng proxy OK, nhưng file download connect direct → hang ở network có restriction. Chưa fix.

## ✨ Yêu cầu tính năng

Không có.

## 🗣️ Phản hồi người dùng

#3477: User @vervolk report proxy issue, chưa được resolve. Stale bot đánh dấu nhưng vẫn open.

## 🗺️ Backlog & Roadmap

Không rõ. Maintainer focus housekeeping, không thấy roadmap discussion.

---

**Insight:** Dự án trong giai đoạn maintenance mode. Stale bot active, cleanup backlog nhưng không thấy development mới. Issue #3477 cần attention - proxy bypass là security/network concern.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 2026-12-06

## 1. Tóm tắt hôm nay

Ngày bảo trì kỹ thuật. Ba PR mở đều là fixes: image refresh tự động, tối ưu pre-commit hook, và fix memory leak trong OpenCode provider. Không có release, không có issue mới.

## 2. Releases

Không có.

## 3. Tiến độ dự án

### PR #4639 - Agent Image Refresh
- Bot tự động bump image từ `v2026.11.0` → `v2026.11.0-20261205T0436`
- Hardened image mới: `sha256:9c73bf66...`
- Quy trình CI/CD đang hoạt động, đẩy image định kỳ

### PR #4638 - Pre-commit Hook Optimization  
- **Vấn đề**: Hook chạy `pnpm run format:fix` toàn bộ `src/` mỗi commit, kể cả khi không có file TypeScript nào staged
- **Fix**: Exit sớm khi `$staged` rỗng
- **Tác động**: Giảm thời gian commit cho những thay đổi không phải TS (docs, config, tests)

### PR #4637 - OpenCode Memory Leak
- **Vấn đề nghiêm trọng**: `spawnOpencodeServer()` append mọi stdout/stderr vào một string, không giới hạn, trong suốt vòng đời container
- **Hậu quả**: Memory leak tích lũy theo thời gian chạy
- **Fix**: Bound output buffer, chỉ giữ phần cần thiết
- **Code smell**: Split toàn bộ string mỗi chunk mới → vấn đề hiệu năng O(n²)

## 4. Điểm nổi bật cộng đồng

Không có interaction đáng kể. Ba PR đều 0 👍, không có comment. Hoạt động nội bộ maintainer.

## 5. Ổn định & Bugs

**OpenCode memory leak (PR #4637)** là vấn đề production nghiêm trọng nhất:
- Ảnh hưởng: mọi container chạy OpenCode provider
- Độ ưu tiên: cao (leak tích lũy dài hạn)
- Trạng thái: đang review

Pre-commit hook issue nhỏ hơn, chỉ ảnh hưởng DX (developer experience).

## 6. Yêu cầu tính năng

Không có feature request mới.

## 7. Phản hồi người dùng

Không có phản hồi public. Cộng đồng yên tĩnh hôm nay.

## 8. Backlog & Roadmap

Không có thông tin roadmap trong dữ liệu. Ba PR đều là reactive fixes chứ không phải planned work.

---

**Nhận xét**: Ngày bảo trì chất lượng. Memory leak fix quan trọng cho stability dài hạn. Thiếu tương tác cộng đồng cho thấy hoặc dự án đang ổn định, hoặc cộng đồng nhỏ/kín.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# Báo cáo IronClaw - 2026-12-06

## 1. Tóm tắt hôm nay

PR #4264 đóng sau 6 tháng mở. Thêm endpoint tạo automation Reborn qua REST API. Không có issue, release, hay PR mới.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**PR #4264** (đóng 2026-12-05):
- Thêm `POST /api/webchat/v2/automations` - authenticated endpoint tạo automation trực tiếp
- Routing qua `RebornServicesApi` và `AutomationProductFacade`
- Shared trigger creation logic
- Size XL, risk low
- Scope: channel/web, docs, dependencies
- Contributor mới (@ccw10)
- Mở từ 2026-05-31, merge sau 6 tháng

**Xu hướng**: Mở rộng API automation, cải thiện integration Reborn với web channel. PR XL từ contributor mới cho thấy onboarding process có thể cải thiện (6 tháng review).

## 4. Điểm nổi bật cộng đồng

Không có tương tác ghi nhận (0 👍 trên PR duy nhất).

## 5. Ổn định & Bugs

Không có bug report trong 24h qua.

## 6. Yêu cầu tính năng

Không có feature request mới.

## 7. Phản hồi người dùng

Không có feedback ghi nhận.

## 8. Backlog & Roadmap

Không có thông tin roadmap từ dữ liệu.

---

**Insight**: Hoạt động yên ắng. PR duy nhất là cleanup backlog (merge PR 6 tháng tuổi). Không có tín hiệu phát triển tích cực trong 24h. Cần kiểm tra xem dự án có đang tạm ngưng hay chuyển sang kênh khác.

</details>

<details>
<summary><strong>Qwen-Paw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# Báo cáo QwenPaw - 2026-12-06

## 🎯 Tóm tắt hôm nay

Không có release. Hoạt động tập trung tối ưu hiệu suất (nén Console assets giảm 69.5% dung lượng) và sửa lỗi đa nền tảng (browser tool trên Linux, Windows shell test). 3 issues mới, 12 PR đang mở - tỷ lệ PR/issue cao (4:1) cho thấy team chủ động fix bug.

## 📦 Releases

Không có.

## 🚀 Tiến độ dự án

### Performance & Infrastructure
- **#9081 + #9080**: `ResponseCompressionMiddleware` chỉ nén `application/json` và `text/plain`, bỏ qua JS/CSS bundles của Console. PR mở rộng sang `text/*`, `application/javascript`, `+json`. Bundle lớn nhất từ 2MB → 615KB (giảm 69.5%).
- **#9073**: Gateway trả HTTP 200 + SSE error "overloaded" (không có status code) làm OpenAI SDK raise `APIError`. QwenPaw classify "unknown" → không retry. PR thêm retry cho statusless overload.

### Cross-platform Fixes
- **#9078 + #9076**: Linux desktop URL handler (vd: KDE `kfmclient`) bị nhận nhầm là Chromium → Playwright truyền browser flags vào wrong executable → browser tool fail hoàn toàn. PR filter bằng allowlist (chromium/chrome/firefox/webkit).
- **#9074**: Windows integration test dùng POSIX `printf`/`true` → fail khi subprocess chạy PowerShell. PR chuyển sang native commands (`cmd /c echo`, `cmd /c exit 0`).
- **#9068**: Plugin lifecycle test timeout trên Windows 11 (host-module evidence collection lặp mỗi fresh process). PR tăng deadline từ 30s lên 60s.

### Documentation & Config
- **#9072**: Pre-commit CI dùng `.[dev]` nhưng CONTRIBUTING.md bảo contributor cài `.[dev,test,full]` → dependency mismatch. PR thêm hướng dẫn reproduce exact CI environment.
- **#9069**: Envs API docs thiếu `PUT` vs `PATCH` behavior (`PUT` replace toàn bộ, `PATCH` merge). PR document đầy đủ `/envs`, `/envs/catalog`, `/envs/reset`.

### Open PRs (older)
- **#8834**: Response routes đầy khi đạt `RESPONSE_SCOPE_LIMIT` → channel permanently full. PR reclaim stale routes dựa vào timestamp.
- **#8626**: Cron jobs inherit agent `thinking_level` → pipeline jobs (data collection, format conversion) phải chịu full reasoning latency/tokens. PR thêm per-job override.
- **#8029**: Playwright inject `--disable-extensions` → extensions trong persistent profile không load. `BrowserConfig.args` chỉ append được. PR thêm `args_remove` list.
- **#8061**: Custom gateway không declare được OpenAI prompt cache params (`prompt_cache_key`, `prompt_cache_retention`) → cache không dùng được. PR thêm `cache_capabilities` vào ProviderInfo.

## 🔥 Điểm nổi bật cộng đồng

- **#9076** (Linux browser): @uternet báo lỗi critical - browser tool hoàn toàn không dùng được trên KDE Plasma. Response time nhanh: issue mở 2026-12-05, PR fix #9078 cùng ngày.
- **#9080** (asset compression): @Marlin-Phone phát hiện Console assets không nén → 2MB bundle mỗi load. Có số liệu cụ thể (69.5% reduction) → PR merged dễ.

## 🐛 Ổn định & Bugs

### Critical
- **#9077**: `agent2api` provider (deepseek-web) model turn fail với `ValidationError` trên `input_tokens`/`output_tokens` khi usage fields null. Chưa có PR fix.
- **#9076**: Linux browser tool hoàn toàn fail (nhầm URL dispatcher thành browser). PR #9078 đang review.

### Medium
- Statusless stream overload errors không retry (#9073).
- Windows integration tests fail với PowerShell (#9074).
- Plugin tests timeout trên Windows 11 (#9068).

## ✨ Yêu cầu tính năng

- **Console asset compression** (#9080): Từ bug report → feature request (mở rộng compression middleware).
- **Per-job thinking_level** (#8626): Giảm cost cho pipeline jobs không cần reasoning.
- **Playwright args removal** (#8029): Enable extensions trong persistent profile.
- **Custom gateway cache support** (#8061): Cho phép gateway tự khai báo cache capabilities.

## 💬 Phản hồi người dùng

- @uternet (Linux): Frustrated với browser tool không hoạt động. Bug report chi tiết (Debian 13, KDE, Python 3.13, error trace).
- @Marlin-Phone: Measured data (2MB → 615KB) → yêu cầu rõ ràng, dễ prioritize.
- @kellanfan: Model usage null handling thiếu → validation error mỗi request.

## 📋 Backlog & Roadmap

Không có roadmap công khai. Dựa vào open PRs:

**High priority** (cần review):
- Asset compression (#9081)
- Linux browser detection (#9078)
- ValidationError với null usage (#9077 - chưa có PR)

**Medium priority** (đang review):
- Retry statusless overload (#9073)
- Windows test fixes (#9074, #9068)
- Docs updates (#9072, #9069)

**Low priority** (feature requests):
- Response route reclaim (#8834)
- Cron thinking_level override (#8626)
- Playwright args control (#8029, #8061)

---

**Insight**: Team responsive (bug → PR cùng ngày) nhưng PR queue dài (12 open). Cần merge velocity cao hơn. Cross-platform issues (Linux, Windows) show test coverage gaps.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*