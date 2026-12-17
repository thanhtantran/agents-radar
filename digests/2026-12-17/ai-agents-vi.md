# Bản tin Hệ sinh thái Hermes Agent 2026-12-17

> Issues: 178 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-17 02:00 UTC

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

# Báo cáo Hermes Agent — 2026-12-17

## 📌 Tóm tắt hôm nay

Hai patch releases (v1.0.5, v1.0.6) ship vào ngày 16/12. Mobile push notifications trên Cloud đã sửa. Dọn dẹp lỗ hổng CodeQL: 20+ PR security fix trùng nhau chạy liên tục, chủ yếu log sanitization và prototype pollution. Desktop optimization PR lớn (#170512) đang review.

---

## 🚀 Releases

### v1.0.6 (16/12)
**Mobile push notifications fix:** Gateway relay mode giờ giữ kết nối push, restart không mất state nữa. User setup failed cần retry sau khi gateway update.

### v1.0.5 (16/12)  
Roll-up 358 PR từ v1.0.4. Hỗ trợ macOS (ARM/Intel), Windows Universal, Linux (x64/ARM64), Android/iOS beta. Notes đầy đủ chờ v1.1.0.

---

## 🏗️ Tiến độ dự án

### Security sweep (CodeQL)
20+ PR từ @c2h5oh fix CodeQL findings:
- **Log injection** (#171394, #171395, #171396, #171398, #171400, #171402): profile/scope names vào format string → dùng fixed placeholders
- **Prototype pollution** (#171406, #171410, #171413): plain object indexed bởi remote data → dùng `Map` hoặc `Object.create(null)`
- **Path traversal** (#171341, #171377, #171425): containment check sau `is_file()` → đảo lại
- **Credential exposure** (#171370, #171371, #171380, #171392): API key previews trong setup logs → xóa hết

Tất cả đều merged hoặc đang chờ CI pass. Pattern lặp lại chứng tỏ codebase có debt từ rapid growth.

### Desktop performance (#170512)  
Batch unread updates, index transcript gaps, bound filesystem crawl. Giải quyết stall khi sidebar lớn + nhiều sessions ack cùng lúc. Chỉ chạm `apps/desktop`, không đụng backend. Review đang chờ.

### Feature PRs
- **#171317**: Memory Graph traceability — right-click memory → xem original chat + files read turn đó. Read-only transcript trong graph, 200 msg. Nice UX improvement.
- **#171447**: `/usage` show model endpoint + tool host locations. Clear nhất khi mix local tools với cloud model.
- **#171393**: Desktop routine history mark "From Run now" cho manual triggers. Giải quyết timestamp collision khi scheduled run trùng click.

---

## 🔥 Điểm nổi bật cộng đồng

### #163051 — Desktop redesign tracker (19 comments, 4 👍)
Tracking bug list từ redesigned UI (#152168, merged 2/12). Nhiều regression: auto-scroll, session state, tab behavior. Active discussion, nhiều user report vấn đề thực tế.

### #94018 — `@bot` handoff regression (11 comments, 4 👍)  
Desktop sessions không forward được `@bot` mentions nữa. Middleware resolve bot nhưng `message_agent` chỉ inject vào Bot Chat canonical. Use case: hand off task giữa chuyện thường. Chưa fix.

### #11911 — Native mobile voice calling (25 comments, 18 👍)
Feature request lâu nhất còn open (tháng 4). User muốn real-time voice call như ChatGPT Voice. Needs-decision label, chưa có timeline. High engagement.

---

## 🐛 Ổn định & Bugs

### Critical
- **#170860** (P2): Messages vanish mid-session sau WS reconnect hoặc background-review interrupt. Chỉ app restart mới thấy lại. Backend giữ đủ trong `state.db`, frontend loss. High risk.
- **#168807** (P2): Parked profiles khiến `gateway attach --start` đợi 67s timeout, Desktop retry làm Mac mini load ~10 với 25 profiles. Multiplexer không serve parked profiles.
- **#141822** (P2): Internal wake events starve human messages. FIFO queue không phân biệt priority, background-process completion block user follow-ups.

### Medium
- **#170752** (P2): Transcript auto-scroll lại fail ở long sessions, dù có #38221/#40433/#45663 fixes. Windows 11, source build.
- **#171166** (P2): Android voice message gửi thành file attachment, không chạy STT. iOS có vấn đề khác (#171167): audio works nhưng không handoff agent.

### Low/UX
- **#164657** (P2): Code block với language tag không render nếu line bắt đầu "- " (Markdown list marker).
- **#166391** (P2): Simplified sidebar bot card không show trạng thái working/finished/needs-input. All expanded cards nhìn như selected.

---

## 💡 Yêu cầu tính năng

### High interest
- **#158538** (30 comments): **Proactivity** — Hermes tự đặt job khi user mention moment cần help (flight, deadline, reply). Approval card trước khi chạy.
- **#114691** (8 👍, 3 comments): Remote gateway cho CLI/TUI (thin client). Desktop đã có, terminal users muốn tương đương.

### Mobile UX  
- **#148447**: Voice message bubbles, bigger agent avatar, cleaner chat screen (Android beta).
- **#167877**: Dictation button record background + transcribe vào composer. Wispr Flow cover nửa màn hình, iOS dictation mất scroll.
- **#148341**: i18n cho mobile beta. Desktop có 17 ngôn ngữ, mobile stuck English-only.

### Desktop/CLI polish
- **#143113**: Interactive session resume picker + slash autocomplete. Hiện phải copy ID từ `hermes sessions`.
- **#168644**: Unified Inbox cross-agent với agent filter. Hiện mỗi agent riêng Inbox, user không biết job nào từ ai.
- **#59425**: Unified provider quota/usage center. User manage nhiều providers cần central view.

---

## 📣 Phản hồi người dùng

### Positive
- Memory Graph traceability (#171317) và `/usage` location display (#171447) nhận được feedback tốt trong review comments.
- Mobile v1.0.6 fix push notifications giải quyết setup failed issue nhiều user gặp.

### Pain points
- **Multi-platform sync gap**: Desktop có remote gateway, mobile beta chỉ self-hosted, CLI/TUI không có thin client mode. User muốn canonical cross-platform session (#62780, 11 comments).
- **Bot Mode UX**: Group chat prompts ingested làm user speech (#141333), `@bot` handoff broken (#94018). Multi-agent workflows chưa smooth.
- **Windows issues**: WSL2 mirrored networking fail Bot Screen (#123130), auth.json file-lock conflict (#100723, needs-repro).
- **Mobile RTL**: Arabic layout incomplete (#147338), list bullets wrong side.

---

## 📋 Backlog & Roadmap

### Immediate (security/stability)
- CodeQL findings đang được dọn systematic, còn vài PR chờ merge.
- Desktop performance optimization (#170512) sẽ vào soon.
- Message vanishing bug (#170860) needs urgent investigation.

### Near-term (Q1 2027?)
- Proactivity feature (#158538) có nhiều discussion, likely roadmap item lớn.
- Mobile app parity: i18n, voice bubbles, inbox unification.
- CLI/TUI remote gateway (#114691) để complete cross-platform story.

### Long-term
- Canonical cross-platform session (#62780): architecture change lớn, nhiều client types.
- Native mobile voice calling (#11911): needs-decision, high demand nhưng chưa commit.

### Catalog expansion
Plugin catalog tiếp tục grow: #171443 add 1688-sourcing (vision+MCP), #171162 bump AMD TokenLab (Qwen4-35B-A3B).

---

**Nhìn chung:** Project trong phase stability cleanup post-rapid-growth. Security debt được xử lý systematic, mobile platform catching up với desktop features, community engaged ở multi-agent workflows + voice interaction. Performance và session reliability là focus chính hiện tại.

---

## So sánh hệ sinh thái chéo

# Báo cáo So sánh Hệ sinh thái AI Agent - 2026-12-17

## 1. 📊 Tổng quan hệ sinh thái

Hệ sinh thái AI agent đang ở giai đoạn **consolidation sau rapid growth**. 7/9 dự án trong phase stability cleanup, chỉ NullClaw inactive và IronClaw ở early-stage architecture work.

**Pattern chung:** Security debt cleanup, Windows compatibility fixes, context/memory management improvements, channel/messaging stability. Ít feature mới, nhiều hardening.

**Phân hóa rõ:** 
- **Enterprise track** (Hermes, OpenClaw): Multi-platform sync, remote gateway, proactive AI
- **Developer tools** (NanoBot, ZeroClaw): Self-hosted, plugin system, automation workflows  
- **Niche/experimental** (PicoClaw, NanoClaw, IronClaw, QwenPaw): Specialized use cases

---

## 2. 📈 Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Activity | Community | Maturity |
|-------|--------|-----|----------|----------|-----------|----------|
| **Hermes Agent** | 178 | 500 | 2 (v1.0.5/6) | 🔥🔥🔥 High | ⭐⭐⭐ Active | 🏢 Production |
| **OpenClaw** | 142 | 500 | 2 (beta) | 🔥🔥🔥 High | ⭐⭐⭐ Active | 🏢 Beta/production |
| **NanoBot** | 20 | 11 | 0 | 🔥🔥 Medium | ⭐⭐ Growing | 🚧 Development |
| **ZeroClaw** | 3 | 50 | 0 | 🔥🔥 Medium | ⭐ Low | 🚧 Refactoring |
| **PicoClaw** | 0 | 2 | 0 | 🔥 Low | ⭐ Minimal | 🛠️ Maintenance |
| **NanoClaw** | 1 | 8 | 0 | 🔥 Low | ⭐ Minimal | 🛠️ Maintenance |
| **IronClaw** | 1 | 0 | 0 | 🔥 Very low | ⭐ Minimal | 🌱 Early-stage |
| **QwenPaw** | 24 | 39 | 0 | 🔥🔥 Medium | ⭐⭐ Growing | 🚧 Active dev |
| **NullClaw** | 0 | 0 | 0 | ❄️ None | ❄️ Inactive | 💀 Dormant |

**Chỉ số hoạt động:** PRs merged/mở trong 24h + issue comments + release frequency  
**Community:** Reaction counts, comment discussions, external contributors  
**Maturity:** Production stability, versioning, breaking changes frequency

---

## 3. 🎯 Vị thế Hermes Agent

### Dẫn đầu về:
✅ **Scale deployment**: 2 patch releases trong 24h, 500 PRs (nhiều nhất cùng OpenClaw)  
✅ **Multi-platform coverage**: Desktop (macOS/Win/Linux), Mobile (Android/iOS beta), CLI/TUI  
✅ **Enterprise features**: Remote gateway, memory graph traceability, cross-agent workflows  
✅ **Community engagement**: 25 comments trên #11911 (native voice), 19 comments #163051 (desktop redesign)

### Điểm yếu:
⚠️ **Technical debt**: 20+ CodeQL security PRs (log injection, prototype pollution, path traversal)  
⚠️ **Multi-agent UX chưa smooth**: Bot handoff regression (#94018), group chat prompts ingested sai (#141333)  
⚠️ **Mobile gap**: Không có i18n, voice bubbles, inbox unification như desktop  
⚠️ **Session reliability**: Messages vanish bug (#170860 P2), WS reconnect loss

### So với đối thủ:
- **vs OpenClaw**: Cùng scale nhưng OpenClaw có MCP auth issues, Gateway OOM problems. Hermes ổn định hơn delivery layer.
- **vs QwenPaw**: Hermes có roadmap rõ hơn (proactivity #158538), QwenPaw nhiều Windows quirks và Hub 2.3.0 incompatibility.
- **vs NanoBot**: Hermes enterprise-grade, NanoBot self-hosted developer tool (không cạnh tranh trực tiếp).

**Vị trí:** **Market leader trong enterprise AI agent**, nhưng đang giải quyết debt từ rapid growth. Competitor chính là OpenClaw (tương đương scale nhưng beta maturity).

---

## 4. 🔧 Hướng kỹ thuật chung

### Xu hướng được 5+ dự án áp dụng:

**🔐 Security hardening**
- CodeQL findings cleanup: Hermes (20+ PRs), NanoClaw (type-check expansion)
- Input validation: OpenClaw (MCP auth), ZeroClaw (tool args parsing)

**💾 Context/Memory management**
- Token budget compaction: Hermes (turn summarization), ZeroClaw (restore proactive compression #10780)
- Memory backends: IronClaw (MCP pluggable memory), QwenPaw (session storage pluggable #9154), NanoBot (subagent isolation #7386)

**🪟 Windows compatibility**
- Path handling: OpenClaw (env.vars restart #192088), QwenPaw (verbatim paths #9197), NanoClaw (openSUSE TLS #4692)
- Lifecycle fixes: NanoBot (UTF-8 BOM #7380), QwenPaw (ProactorEventLoop #5417), ZeroClaw (Gemini args #13458)

**📱 Multi-platform sync**
- Remote gateway: Hermes (mobile push fix v1.0.6), OpenClaw (sessions-as-user #222611), NanoBot (cron subagent #7386)
- Thin client mode: OpenClaw (CLI/TUI #114691), Hermes (mobile beta)

**🔌 Plugin/Extension architecture**
- MCP protocol: ZeroClaw (pluggable memory #7664 draft), IronClaw (Mnesis Core integration), OpenClaw (MCP server auth #222571)
- Skill systems: QwenPaw (catalog metadata #9323), ZeroClaw (tool pairing Goal V1), Hermes (plugin catalog growth)

### Stack choices pattern:
- **SQLite** cho local storage: QwenPaw, NanoBot, OpenClaw
- **Rust** cho performance-critical paths: ZeroClaw, NanoClaw
- **Electron/WebView2** cho desktop UI: Hermes, QwenPaw

---

## 5. 🎨 Điểm khác biệt

### Chiến lược sản phẩm

| Dự án | Positioning | Target user | Monetization signal |
|-------|-------------|-------------|---------------------|
| **Hermes** | Enterprise AI assistant | Business users, teams | Cloud service (Hub), premium features |
| **OpenClaw** | Developer productivity | Developers, power users | Self-hosted + managed option |
| **NanoBot** | Automation platform | DevOps, scripters | Open-source, extension ecosystem |
| **ZeroClaw** | Modular agent framework | Researchers, tinkerers | Library/framework model |
| **QwenPaw** | Qwen model runtime | Qwen ecosystem users | Model marketplace tie-in |

### Tính năng đặc trưng

**Hermes Agent:**
- 🎯 Proactivity (#158538): Agent tự đặt job khi user mention deadline/event
- 🧠 Memory Graph traceability: Right-click memory → xem original chat
- 📞 Native mobile voice calling plan (#11911, 25 comments)

**OpenClaw:**
- 🎛️ Computer tool click named controls (#225425): UI automation không cần screenshot mỗi step
- 🔐 Trusted agent message workers as you (#223843): Security-sensitive delegation
- 📊 Kanban board + async worker vision (#7389): Durable multi-step orchestration

**NanoBot:**
- 🔄 Cron → subagent (#7386): Scheduled task isolation, không leak memory
- 📬 Message queue + debounce (#7391): Burst handling, không cancel nhau
- 🗂️ Desktop import (#7387): Migrate data between local installs

**ZeroClaw:**
- 🧩 Hindsight memory backend (#13369): Isolated banks, reflection, scheduled retention
- 🌐 Webapp chat channel (#13313-#13316): Self-hosted PWA, không phụ thuộc third-party
- 🖼️ read_image tool (#13421): Local image vào visual context

**QwenPaw:**
- 🔌 Pluggable session storage (#9154): SQLite default, plugin custom backend
- 📋 Background task lifecycle (#9207): Persistent, ownership, cancellation, artifacts
- 🛠️ Streamed tool call recovery (#9052): Reconstruct split deltas (OpenAI format)

### Khác biệt kiến trúc

**Monolith vs Modular:**
- Hermes/OpenClaw: Integrated platform (desktop + mobile + cloud)
- ZeroClaw/NanoBot: Composable modules (runtime + skills + channels riêng)

**Sync strategy:**
- Hermes: Cloud-first, remote gateway optional
- OpenClaw: Self-hosted primary, managed option plan
- NanoBot/ZeroClaw: Pure self-hosted

**Agent model:**
- Hermes: Single-agent + multi-agent collaboration (Bot Mode)
- OpenClaw: Subagent hierarchy (parent-child fencing)
- NanoBot: Cron subagent isolation, main chat không ảnh hưởng
- ZeroClaw: Goal V1 worker turns với policy enforcement

---

## 6. 👥 Mức độ trưởng thành cộng đồng

### Tier 1 (Mature): Hermes, OpenClaw
- **Indicators**: 100+ issues, 500 PRs, multi-contributor reviews, feature voting, roadmap transparency
- **User participation**: Bug reports với repro steps, feature discussions 10+ comments
- **Contributor onboarding**: First-time contributor PRs merged (OpenClaw #225478 verify ClawHub release)
- **Communication**: Release notes đầy đủ, changelog 100+ commits, security advisories

### Tier 2 (Growing): QwenPaw, NanoBot
- **Indicators**: 20-40 issues/PRs, rapid bugfix response (8 PRs merged 24h QwenPaw), active refactoring
- **User participation**: Pain points báo cáo (Windows issues, upgrade friction), ít feature discussion
- **Contributor onboarding**: First-time contributor welcome (QwenPaw #9266), nhưng chưa nhiều external PRs
- **Communication**: Tech-heavy, ít user-facing docs updates

### Tier 3 (Minimal): ZeroClaw, PicoClaw, NanoClaw, IronClaw
- **Indicators**: <10 issues, 0-50 PRs, 0 reactions, 0-3 comments, maintainer-only activity
- **User participation**: Không có external bug reports hoặc feature requests
- **Contributor onboarding**: Không có signal
- **Communication**: Commit messages only, no release notes

### Tier 4 (Inactive): NullClaw
- No activity

### Community health signals

**🟢 Positive patterns:**
- Hermes: Proactive feature discussion (#158538 proactivity 30 comments), user advocate cho missing features
- OpenClaw: Contextual feedback (#191203 reaction feedback 9 comments), workboard restore (#183966 9 comments)
- QwenPaw: Fast response time (8 bugs → 8+ fixes trong 24h), contributor-friendly

**🟡 Warning signs:**
- ZeroClaw: 0 reactions trên 50 PRs → community không engaged
- PicoClaw: PR #3502 critical race condition 0 comments → ai review?
- NanoClaw: TLS blocker openSUSE (#4692) 0 comments → user base nhỏ hoặc không vocal

**🔴 Red flags:**
- NullClaw: 0 activity → abandoned hoặc private fork
- IronClaw: Issue #7664 tracking 4 tháng, 0 reactions → internal project, not community-driven

---

## 7. 🔮 Tín hiệu xu hướng

### Short-term (Q1 2027)

**🎯 Proactive AI**
- Hermes #158538 (30 comments), OpenClaw Goal V1 stack → AI tự trigger tasks theo context
- Prediction: Feature này sẽ lan rộng, differentiate enterprise vs basic agents

**🧠 Memory management maturity**
- 4 dự án xử lý context compression, memory backends, session storage
- Prediction: Pluggable memory (MCP protocol) sẽ thành standard, nhiều memory providers compete

**🪟 Windows first-class support**
- 5 dự án có Windows-specific fixes trong 24h
- Prediction: Windows quirks sẽ được absorb vào framework/stdlib, không còn per-project fixes

**📱 Mobile parity**
- Hermes mobile gap (i18n, voice bubbles), OpenClaw WhatsApp features
- Prediction: Desktop features sẽ port đủ sang mobile trong 2-3 tháng

### Mid-term (2027)

**🔐 Security-by-default**
- CodeQL findings cleanup pattern → tools sẽ integrate vào CI/CD
- Prediction: Security linters thành mandatory gate, không còn manual review 20 PRs

**🔌 MCP protocol adoption**
- IronClaw, ZeroClaw dùng MCP cho memory/skills
- Prediction: MCP sẽ thành de-facto standard cho agent tool integration, thay thế proprietary plugin APIs

**🌐 Self-hosted resurgence**
- ZeroClaw webapp channel (#13313 PWA), NanoBot pure self-hosted
- Prediction: Privacy concerns + cloud costs → self-hosted options sẽ compete với managed services

**🤖 Multi-agent orchestration**
- Hermes Bot Mode UX issues, OpenClaw subagent hierarchy, NanoBot cron subagent
- Prediction: Multi-agent coordination sẽ cần standards (message routing, context passing, ownership), hiện tại mỗi project tự build

### Long-term (2027+)

**🧬 Agent specialization**
- Hiện tại: General-purpose agents + skills
- Future: Domain-specific agents (legal, medical, finance) với certified knowledge bases + compliance controls

**🔗 Agent-to-agent protocols**
- Hiện tại: Subagent trong 1 system
- Future: Cross-system agent federation (agent A từ Hermes gọi agent B từ OpenClaw qua standard protocol)

**📊 Observability standards**
- Hermes `/usage` (#171447), QwenPaw diagnostics
- Future: OpenTelemetry-style tracing cho agent reasoning chains, cost attribution, A/B testing agent behaviors

**🎓 Transfer learning for personalization**
- Memory systems hiện tại: RAG + embeddings
- Future: Fine-tuned personal agents học từ user interactions, không chỉ retrieve context

---

## 8. 💡 Strategic insights

### For Hermes Agent:

**🎯 Maintain leadership:**
- ✅ Security cleanup nhanh, ship 2 patches trong 24h → tốt
- ⚠️ Mobile gap cần address trước khi competitor catch up
- ⚠️ Multi-agent UX (#94018 bot handoff) là pain point → ưu tiên sửa

**🚀 Opportunities:**
- Proactivity (#158538) là killer feature → prioritize, ship trước OpenClaw Goal V1
- Voice calling (#11911) có demand cao → explore MVP

**⚡ Threats:**
- OpenClaw scale tương đương, beta stability catching up
- QwenPaw fast iteration (8 fixes/24h) có thể overtake nếu Hermes slow

### For ecosystem:

**Collaboration > competition:**
- MCP protocol adoption → interop benefits tất cả
- Security tooling (CodeQL patterns) có thể share
- Windows fixes có thể upstream vào libs

**Avoid fragmentation:**
- 9 projects, 7 active → consolidation sẽ xảy ra
- Likely outcome: 2-3 survivors (Hermes, OpenClaw + 1 niche player)

**Investment signals:**
- Production releases (Hermes v1.0.x) > beta (OpenClaw)
- Community size (500 PRs, 25-comment discussions) > solo maintainer projects
- Cross-platform coverage > single-platform specialists

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw 2026-12-17

## 1. 📋 Tóm tắt hôm nay

Phát hành 2 beta releases (v2026.12.15-beta.2, v2026.12.13). 30 PRs mới, tập trung vào bugfix stability. Issue #224812 (Google Interactions malformed_response loop) và #222571 (MCP server authentication block non-interactive runs) là P1 mới. Optimization CI testing và refactor fixtures chiếm 40% PRs.

---

## 2. 🚀 Releases

### v2026.12.15-beta.2 (2026-12-16)
- Delivery check chờ retry thay vì gửi duplicate reply (#201525)
- Scheduled job results gửi về chat gốc (#223071)  
- Gateway restart OK sau crash với sessions-as-user (#222611)
- Phone notification forward vào chat

### v2026.12.13 (2026-12-16)
- 162 commits, 121 PRs, 49 contributors
- Full changelog tại docs.openclaw.ai

---

## 3. ⚙️ Tiến độ dự án

**Optimization/Refactoring (8 PRs)**
- #225473: Speed up hourly test planning (CI performance)
- #225469/#225467/#225470: Share test fixtures (cleanup)
- #225479: Prune unused provider fixtures

**Bugfix Critical (6 PRs)**
- #225468: Bound checkpoint history by active model window
- #225464: Give first turn time before plugin update (lean Gateway)
- #225478: Verify ClawHub release before install
- #223106: Keep background commands running after plugin wake
- #225456: Keep failure alerts working when recurring reports move channels

**Features (3 PRs)**
- #225425: Computer tool click named controls, type without screenshot each step (P2 gold shrimp)
- #223843: Trusted agent message workers as you (P2 platinum hermit, security-sensitive)
- #223912: Switch to Knowledge, import memories for every agent (P2 platinum hermit)

**Xu hướng**: 
- Heavy refactor → code quality phase
- Gateway stability fixes (memory, service lifecycle)
- MCP/agent communication polish

---

## 4. 🔥 Điểm nổi bật cộng đồng

**Issues hot nhất (theo bình luận):**

1. **#191944** (41 bình luận): Gateway stop fails macOS "Process ancestry could not be fully inspected" → stale, needs security review

2. **#192547** (33 bình luận): Gateway RAM spike trên ARM64 hosts (1GB limit) → đang active, nhiều repro data

3. **#184803** (14 bình luận): WhatsApp realtime Talk disable/replace spoken receipt → closed stale

4. **#191690** (7 bình luận): Codex thread stays "claimed" after turn, wedge Discord session → P0 release blocker, needs info

**PRs nhiều discussion:**
- Chủ yếu internal review, không có community flame wars

---

## 5. 🐛 Ổn định & Bugs

**P0 Blockers (2):**
- #191690: Codex thread leak block Discord sessions
- #222571: MCP auth fail block non-live runs (cron, cross-session) → "Claude Code started without OpenClaw MCP server"

**P1 Critical (3):**
- #224812: Google Interactions malformed_response loop, 300s timeout trước khi fallback
- #193028: Gateway OOM killed (5.5GB RSS) sau slow session reads
- #219387: 2026.12.10 lean profile: usage-refresh fail → replace shared worker host → unrelated turns crash

**P2 Major (40+):**
- Gateway lifecycle: #191944 (stop fails macOS), #192088 (env.vars edit restart Gateway)
- Memory: #192547 (ARM64 OOM), #193025 (recovery cleanup block stale inodes)
- Delivery: #191496 (Telegram bot spam after stop request), #191214 (Twilio calls cut after 3s)
- Auth: #189206 (stale CLI device token cannot clear), #191215 (runtime model params read as legacy allowlist)

**Pattern**: Gateway resource mgmt (RAM, process control) và auth/token lifecycle cần cleanup.

---

## 6. ✨ Yêu cầu tính năng

**Mới/Hot:**
- #191203 (9 bình luận): Contextual reaction feedback for agents (không phải emoji commands)
- #183966 (9 bình luận): Workboard restore "Add to Workboard" in session menus
- #189815 (8 bình luận): WhatsApp progress drafts (edit action)
- #206611 (4 bình luận): Opt-in semantic search Knowledge (vector search fallback keyword)

**Long-term (nhiều bình luận, P2-P3):**
- #186263: Realtime Talk fallback chain (primary + fallbacks như model config)
- #187037: Session-only control restore Automatic account selection
- #188475: Control UI image viewer thumbnail strip
- #192040: Gateway-owned incremental memory reindex (không stop service)

**Pattern**: UX polish (WhatsApp features, UI enhancements) và flexibility (fallback chains, session controls).

---

## 7. 💬 Phản hồi người dùng

**Pain points thường gặp:**

1. **Gateway lifecycle phức tạp**: Stop fails (#191944), service detection issues (#222767), update flow fragile (#191855)

2. **Resource constraints**: ARM64 hosts OOM (#192547), lean profile crashes (#219387)

3. **Auth/credential gaps**: 
   - Stale tokens không clear được (#189206)
   - MCP auth block cron/subagents (#222571)
   - Cross-device token rotation withheld (#189206)

4. **Missing platform parity**: 
   - WhatsApp thiếu progress drafts so với Discord/Telegram (#189815)
   - Android/iOS không persist unsent drafts (#191195)

5. **Control UI friction**: 
   - Model picker collapse 1 model (#188469)
   - Image viewer no prev/next (#188475)
   - Subagent counts disagree (#187866)

**Positive sentiment**: Các PR fix delivery checks (#201525), scheduled job routing (#223071) được welcome.

---

## 8. 📅 Backlog & Roadmap

**Roadmap signal từ PR labels:**

**Security-sensitive (needs review):**
- #223843: Trusted agent message workers as you
- #206611: Semantic search Knowledge
- #223514: Authorize external recovery ownership

**Merge-risk HIGH (breaking changes):**
- #225425: Computer tool click named controls (compatibility risk)
- #221329: Stop repeated compaction (compatibility risk)
- #223843: Agent worker messaging (session-state risk)
- #221541: Keep older Linux profile services working (compatibility risk)

**Status "ready for maintainer":**
- 10 PRs chờ maintainer review (mostly bugfixes)

**Next priorities (suy từ labels):**
1. P0 blockers (#191690 Codex thread, #222571 MCP auth)
2. P1 stability (#224812 Google loop, #193028 OOM, #219387 lean crash)
3. Security reviews (3 PRs pending)
4. Merge high-risk PRs (4 cần validation kỹ)

**Long-term themes:**
- Gateway stability maturation (memory, auth, lifecycle)
- Platform parity (WhatsApp, mobile, Control UI)
- MCP/agent orchestration polish
- Semantic/vector features (Knowledge search)

**Notable close rate**: 10 issues closed hôm nay (mix fixes + stale), tốc độ triage cao.

---

**🎯 Bottom line**: Dự án ở phase polish stability sau feature growth. Heavy bugfix, test optimization, auth/credential gaps. Community concerns tập trung Gateway resource mgmt và missing platform features. 2 beta releases show velocity OK. P0/P1 issues cần resolve trước next stable.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot - 2026-12-17

## 📊 Tóm tắt hôm nay

16/12 đóng 6 PR (UI polish, refactor, Telegram i18n), merge vào main. 17/12 mở 3 feature PR lớn: cron chạy trong subagent (#7386), message queue khi agent bận (#7391), Desktop import data (#7387). Bug tập trung vào file trùng tên cross-channel và setup validation.

---

## 🚀 Releases

Không có release chính thức. Build nội bộ liên tục.

---

## 📈 Tiến độ dự án

### PR đang mở (3 cái quan trọng)

- **#7386** [P1] – Cron → subagent. Mỗi scheduled task spawn 1 subagent riêng, tách context khỏi main chat. Retire `Heartbeat` thread cũ. Giải quyết #1445, #4410, #7249. Thay thế #6520 cũ bị đóng.
- **#7391** – Message queue khi busy + debounce burst text. Config `busyPolicy: steer | queue`. Giải quyết #7388 (Telegram/WebUI đánh liên tục cancel nhau). Cho phép user gửi nhiều task xếp hàng.
- **#7387** – Desktop import chat/settings từ local install khác. Scan known data folders, pick nguồn, copy over. UX thuận tiện khi migrate.

### PR đã merge (16/12)

- #7371: Telegram command language override (fix #7370) – admin chọn 1 ngôn ngữ cho tất cả user thay vì theo client language.
- #7383: Xóa dead code, unused exports, legacy shims. 77 files, -641 lines.
- #7382: Dark vibrancy blend cho Liquid Glass + media scrims (plus-lighter composite, không phải source-over).
- #7384: Overview batch actions responsive (phone hẹp không bị tràn).
- #7385: Xóa watermark logo to trên composer mới.
- #7369: Provider icon blend + preset pill align trong composer.
- #7368: Folded message shadow liền qua "Show more" tab.

---

## 🌟 Điểm nổi bật cộng đồng

- **#3292** (10 bình luận) – Session-level focus tool: persistent task awareness khi interrupt/compaction. User muốn agent nhớ main task như human.
- **#7388** (3 bình luận) – Queue mode cho busy session. Hiện tại steer cancel turn đang chạy, user muốn queue nhiều task.
- **#4166** (2 bình luận) – Subagent không có MCP tools, khó hoàn thành task. Yêu cầu config cho subagent dùng MCP.

---

## 🐛 Ổn định & Bugs

### Bug vừa báo cáo (12/16-12/17):

- **#7393** [P1] – Fresh install + Anthropic key → first preset save fail 409 "preset exists" (gateway nói convert existing default, không khớp UI).
- **#7380** – `config.json` UTF-8 BOM → JSON parse fail. Windows PowerShell 5.1 mặc định ghi BOM.
- **#7392** – macOS WebUI remote SSH: pinned host-key path có space → break SSH multiplexing + host-key verify.
- **#7379** – Mattermost thread: `@bot /trigger` đầu tiên → chat thường, lần 2 mới thành command.
- **#7378** – Matrix password sai → channel status vẫn "running" (không sync).
- **#7377** – Local trigger: claimed delivery chưa start, restart nhiều lần → mark failed.
- **#7376** – Email `postAction: move` + empty `postActionMoveMailbox` → setup check pass, start fail.
- **#7375** – Email MOVE batch: UID đầu fail → các UID khác không move (đã remove khỏi deferred trước).
- **#7374** – WeCom 2 file trùng tên → cùng path, message đầu đọc được file sau.
- **#7373** – QQ 2 file trùng tên download overlap → dùng chung `.part`, message 1 nhận file 2, message 2 không nhận gì.
- **#7372** – Feishu rich-text 2 attachment trùng tên → cùng path, file đầu mất.

**Pattern**: File trùng tên, path collision, partial validation, race condition. Team đang fix channel edge cases.

### Bug đang fix:

- **#6688** [conflict, 11/17] – Goal không block sau terminal execution failure. PR fix settle terminal failures, block sustained goals.
- **#7358** – Tool call ID reuse cross-response → result dropped.

---

## 💡 Yêu cầu tính năng

### Đang thảo luận:

- **#7389** – SQLite WAL Kanban board + async MCP worker dispatcher + WebUI tab. Persistent background tasks, dependency order, resource lock, approval gate. Vision lớn: durable multi-step orchestration.
- **#5511** – Crash-safe task ledger cho multi-step agent. Hiện tại restart → mất progress, user phải restate. Proposal: `tasks.json` atomic write.
- **#5909** – Server-side message queue (waiting room) khi agent busy. User muốn queue message, không drop.
- **#3292** – Session-level focus tool (persistent task anchor). Agent giữ main goal qua interruptions.
- **#4166** – Subagent truy cập MCP service.
- **#7390** – Add Latvian (`lv`) locale (WebUI, channel setup, command menus).

---

## 💬 Phản hồi người dùng

- Telegram burst messages cancel nhau → frustrating. #7388 → PR #7391 giải quyết.
- Cron task chung context → memory leak, không scale. #7386 fix bằng subagent isolation.
- File trùng tên across channels → silent data loss. 5 bug reports (#7372-7375, #7374) → critical issue cluster.
- Desktop không import được chat từ local install → barrier khi migrate. #7387 đáp ứng.

---

## 🗺️ Backlog & Roadmap

### In progress (PR mở):

- Cron → subagent (#7386) [P1]
- Message queue + debounce (#7391)
- Desktop import (#7387)

### Planned (feature requests):

- Kanban board + async worker (#7389) – lớn, chưa có PR.
- Crash-safe task ledger (#5511)
- Subagent MCP access (#4166)
- Session focus tool (#3292)

### Backlog cleanup:

- #7383 đã xóa 641 dòng dead code. Team đang tích cực refactor.

---

**Nhận xét**: Team focus vào 3 trục: (1) **reliability** – fix channel file collision bugs cluster, (2) **concurrency** – message queue/cron subagent cho scale, (3) **DX** – Desktop import, dead code cleanup. Momentum tốt: 6 PR merge 1 ngày, 3 feature PR lớn đang review.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo ZeroClaw ngày 2026-12-17

## 1. Tóm tắt hôm nay

Không có release. Hoạt động tập trung vào refactor runtime architecture (tách skills, SOP, cron tools khỏi core), mở rộng providers (AI/ML API, OpenAI-compatible image gen), và sửa bugs quản lý context. Stack PR Goal V1 (11 PRs chain) vẫn đang review.

---

## 2. Releases

Không có release trong 24h.

---

## 3. Tiến độ dự án

### Refactoring runtime architecture
- **#13422** (open): Tách skills tools (`read_skill`, `skill_http`, `skill_manage`, `skill_tool`) ra khỏi agent/core. Giữ backward compat qua pub use.
- **#13424** (closed → reopen chờ CI): Tách 6 SOP tools vào `zeroclaw-runtime/src/sop/tools/`.
- **#13425** (closed → reopen chờ CI): Tách 8 cron tools vào `zeroclaw-runtime/src/cron/tools/`.
- **Mục tiêu**: Module hóa, giảm coupling. Runtime không còn phụ thuộc agent/composition.

### Context management fixes
- **#13123** (closed, kết hợp vào #12038): Turn-end summary compaction khi token vượt threshold.
- **#12038** (closed): Summarize turns cũ thay vì drop. Đã hợp nhất upstream.
- **Issue #10780** (open, P1, high risk, in-progress): Context compression đã bị xóa từ v0.8.5 (#8196). Chỉ còn message-count trim. Cần restore proactive token-budget compaction. 6 bình luận, chưa xong.

### Memory backend improvements
- **#13399** (open): SQLite `memory clear` để lại data, `memory reindex` phục hồi lại. Fix: check in-memory xem có conflict với previous snapshot.
- **#13393** (open): SQLite từ chối update entry khi category/namespace đầy. Fix: cho phép in-place update entry hiện tại.
- **#13369** (open, XL): Thêm Hindsight backend opt-in với isolated banks, recall, reflection, scheduled retention. Xử lý turn trong SQLite riêng.

### Provider & tools expansion
- **#13396** (open, XL): Cho phép `image_gen` trỏ đến named OpenAI-compatible providers (kể cả self-hosted). Default vẫn là fal.ai.
- **#13272** (open): Thêm AI/ML API provider (OpenAI-compatible) tại `https://api.aimlapi.com/v1`, filter catalog theo `type = "openai/chat-completions"`. Thêm web search backend.
- **#13421** (open, XL): Thêm tool `read_image` đưa local image vào visual context. Agents có `file_read` cho text, users có `/attach`, nhưng thiếu tool cho local images.
- **#13460** (open): Nâng cấp zune-jpeg 0.5.15 → 0.5.17, kiểm tra lại JPEG projection.

### Channel improvements
- **#13313** + **#13330** + **#13316** + **#13315** (tất cả open, XL): Series 4 PRs cho private webapp chat channel MVP:
  - #13313: Thêm self-hosted web channel (không phụ thuộc third-party messaging).
  - #13330: PWA support (service worker, install chrome, offline).
  - #13316: Giới hạn chat history (default 24h, 1h-7d).
  - #13315: Markdown render cho webapp (bold, italic, code, fences, lists).
- **#13121** (open): Fold message text vào media caption (Telegram, WhatsApp). Trước đây media và text luôn tách 2 tin nhắn.
- **Issue #11553** (open, P2, medium risk): Merge split inbound messages (Signal gửi file + comment thành 2 tin nhắn). Đề xuất per-channel debounce, preserve attachments.

### Goal V1 stack (11 PRs chain, cập nhật 2026-12-16)
Chain dài từ #11884 → #11889, hiện đang ở #13373 (draft).
- **#11884** (open): Expose Goal commands qua RPC và ZeroCode.
- **#11885** (open): Fence policy cutovers, reconcile device grant và Goal policy.
- **#11886** (open): Enforce tool pairing, foreground child fences.
- **#11887** (open): Project localized status, accounting totals.
- **#11888** (open): Test coverage cross-surface Goal conformance.
- **#11889** (open): Document lifecycle, component ownership.
- **#12973** (open): Preserve fallback sau Anthropic rejection.
- **#12995** (open): Edit objectives, start paused.
- **#13092** (open): Collect post-publication fixes/improvements.
- **#13371** (open): Pause on `ask_user`, ZeroCode users chọn answer.
- **#13373** (open): Worker turns có ordinary session context.

Tất cả đều draft, chờ upstream merge. Stack size XL.

### Config & gateway
- **#13459** (open): Cho phép delete TTS/transcription providers với reference cleanup. Trước đây unused provider vẫn trigger `op_not_supported`.

---

## 4. Điểm nổi bật cộng đồng

- **Issue #10780** (6 bình luận): Context compression bị loại bỏ, chỉ còn message-count trim. Priority P1, nhiều người quan tâm.
- **Issue #11553** (4 bình luận): Signal và một số channel gửi tin nhắn tách rời (file + comment), cần merge logic.
- **Issue #13458** (mới, 0 bình luận): Gemini top-level tool arguments bị discard thay vì parse. S1 severity (workflow blocked).
- Stack Goal V1: 11 PRs phụ thuộc nhau, nhiều labels (agent, channel, config, cron, daemon, gateway, provider, runtime, skills, tool...). Scope rất lớn, chưa có tương tác công khai nhiều.

---

## 5. Ổn định & Bugs

### Critical
- **#13458** (S1): Gemini tool call arguments ở top level thay vì nested → bị discard thay vì parse. Block workflow.

### High priority
- **#10780** (P1, high risk): Context compression không còn. Cần restore token-budget proactive compaction.

### Medium priority
- **#13399**: `memory clear` không xóa sạch SQLite, `reindex` phục hồi lại.
- **#13393**: SQLite từ chối update entry khi category/namespace đầy.
- **#13459**: TTS/transcription provider delete bị block ngay cả khi chưa dùng.

### Closed/merged
- **#13123**, **#12038**: Context summarization đã merge upstream.
- **#13424**, **#13425**: Refactor PRs đóng để reopen, chờ CI.

---

## 6. Yêu cầu tính năng

### Đang implement
- **Hindsight memory backend** (#13369): Isolated banks, scheduled retention, reflection.
- **Webapp chat channel** (#13313, #13330, #13316, #13315): Self-hosted, PWA, markdown, history limit.
- **read_image tool** (#13421): Đưa local image vào visual context.
- **OpenAI-compatible image gen** (#13396): Named providers, self-hosted support.
- **AI/ML API provider** (#13272): OpenAI-compatible, web search backend.
- **Goal V1 stack** (#11884–#13373): RPC exposure, policy fencing, tool pairing, pause/resume, testing.

### Requested
- **Issue #11553**: Per-channel merge split messages, preserve attachments.
- **Issue #10780**: Restore proactive context compression.

---

## 7. Phản hồi người dùng

- **Context management**: Người dùng thấy turn cũ bị drop mất thông tin, không có summary. Issue #10780 phản ánh nhu cầu rõ ràng.
- **Webapp channel**: Nhu cầu self-hosted, không phụ thuộc third-party messaging (Telegram không E2EE).
- **Tool arguments parsing**: Gemini tool call format không nhất quán, ZeroClaw chưa xử lý top-level args → block workflow.
- **Memory bugs**: SQLite `clear` không xóa sạch, `reindex` phục hồi → gây nhầm lẫn.

---

## 8. Backlog & Roadmap

### In progress
- **Runtime refactor**: Tách skills, SOP, cron tools → module hóa.
- **Context management**: Restore proactive compression.
- **Goal V1**: Stack 11 PRs, feature set lớn (RPC, policy, pause/resume, testing, docs).
- **Memory**: Hindsight backend, SQLite fixes.
- **Channels**: Webapp chat (MVP + PWA + markdown + history), merge split messages.
- **Providers & tools**: AI/ML API, OpenAI-compatible image gen, `read_image`.

### Chưa bắt đầu
- **Issue #11553**: Channel debounce, attachment-preserving merge.
- **Issue #13458**: Gemini top-level tool args parsing.

### Merged/closed gần đây
- Context summarization (#12038).
- Persistent session prompt attachments (#10407, nằm trong backlog lớn).

---

**Nhận xét tổng quan**: Dự án đang trong giai đoạn refactor lớn (runtime architecture) và mở rộng feature set (Goal V1, Hindsight memory, webapp channel, providers). Context management là điểm đau lớn (P1, high risk). Nhiều PRs XL size, chain dependencies → review/merge chậm. Bug fixes nhỏ (memory, provider delete) được xử lý song song. Cộng đồng quan tâm context compression, tool parsing bugs, channel improvements.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 2026-12-17

## 1. Tóm tắt hôm nay

Hoạt động thấp. Một PR mới về race condition trong channel workers (#3502). Một PR cũ từ tháng 3 được đóng (#1550). Không có issue mới, không có release.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**PR #3502** (mới, đang mở):
- **Vấn đề**: Race condition giữa việc enqueue message và đóng worker queue
- **Nguyên nhân**: `UnregisterChannel` và `StopAll` đóng `w.queue` và `w.mediaQueue` trong khi 3 điểm gửi vẫn có thể đang gửi data
- **Tác động**: Panic khi send on closed channel
- **Giải pháp**: Thêm cơ chế đồng bộ ngăn enqueue khi worker đang shutdown
- **Đánh giá**: Fix critical concurrency bug. Quan trọng cho stability của hệ thống channel

**PR #1550** (đã đóng):
- Merge nhiều PR fix từ tháng 3 (#1442, #1435, #1434, #1430)
- Đóng sau 9 tháng mở → có thể đã lỗi thời hoặc conflict nhiều

**Xu hướng**: Dự án đang ở giai đoạn ổn định/bảo trì. Focus vào fix bug concurrency, không có feature mới.

## 4. Điểm nổi bật cộng đồng

Không có. Cả 2 PR đều 0 reaction, không có comment. Hoạt động cộng đồng rất thấp.

## 5. Ổn định & Bugs

**Bug đang fix**:
- 🔴 **Race condition trong channels** (#3502): Critical bug với concurrency. Send on closed channel → panic → crash service
- Liên quan đến worker lifecycle management và message dispatching
- Cần review kỹ vì đụng đến core concurrency logic

**Bug đã bỏ qua**:
- PR #1550 đóng mà không merge → các fix trong #1442, #1435, #1434, #1430 vẫn chưa được áp dụng (trừ khi đã merge riêng)

## 6. Yêu cầu tính năng

Không có feature request mới.

## 7. Phản hồi người dùng

Không có interaction từ người dùng. Dữ liệu không đủ để đánh giá.

## 8. Backlog & Roadmap

Không có thông tin roadmap. Dựa vào dữ liệu:
- **Ưu tiên ngắn hạn**: Fix race condition #3502
- **Backlog tiềm ẩn**: Review lại các fix trong PR #1550 xem có cần apply không
- **Trạng thái dự án**: Low activity → maintenance mode hoặc development chuyển sang nơi khác

---

**Kết luận**: Ngày rất yên tĩnh. Chỉ có một fix concurrency bug đáng chú ý. Cộng đồng inactive. Dự án có vẻ đang trong giai đoạn ổn định hoặc giảm phát triển.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 17/12/2026

## 1. Tóm tắt hôm nay

Ngày bảo trì kỹ thuật. Không có release. Tập trung sửa lỗi TLS trên openSUSE/SLES, cải thiện CI pipeline (kiểm tra umask, type-check mở rộng), tối ưu hiệu suất (giới hạn buffer OpenCode, tối ưu truy vấn mailbox). 2 image refresh tự động, 1 PR merged (#4588).

## 2. Releases

Không có release mới.

## 3. Tiến độ dự án

### Issues mới
- **#4692** (mở): OneCLI không đặt `SSL_CERT_FILE` trên openSUSE/SLES → curl/git/Python agent fail TLS. Node chạy được (dùng `NODE_EXTRA_CA_CERTS`). Blocker cho distro này.

### PRs quan trọng

**Merged:**
- **#4588** (đóng): Fix CLI parser đọc `--name=value` giống `--name value`. Trước đây `--rebuild=true` thành flag `rebuild=true` → command bỏ qua không báo lỗi.

**Open - Hardening/CI:**
- **#4694**: CI chạy test ở umask 002 + 022. GitHub runner dùng 022, Debian/Ubuntu user dùng 002 → test pass CI nhưng fail máy user.
- **#4690**: Type-check `setup/` và `scripts/`. Trước chỉ check `src/` và container. `setup/` chạy mỗi install/update nhưng không được kiểm tra → risk lỗi runtime.
- **#4559**: CI fail khi `channels` branch cài version khác với skill pin trên `main`. Chờ #4560 merge trước.

**Open - Performance:**
- **#4637**: Giới hạn stdout/stderr buffer của OpenCode server. Hiện tại buffer toàn bộ output suốt đời container → tốn RAM, re-split chuỗi mỗi chunk.
- **#4384**: Host poll đọc lại toàn bộ message history mỗi lần. Session DB không prune, 2 poll `SELECT *` scan hết row mỗi giây → chậm dần theo thời gian.

**Auto-refresh:**
- **#4695**, **#4693**: Bot refresh agent image v2026.11.0 → hardened snapshot mới.

### Xu hướng
Giai đoạn tăng cường độ tin cậy: sửa lỗi distro-specific, cải thiện coverage type-check, tối ưu hiệu suất truy vấn/buffer. Ít tính năng mới, nhiều hardening.

## 4. Điểm nổi bật cộng đồng

Không có issue/PR nào có tương tác cao (hầu hết 0 comment, 0 reaction). Phần lớn PR từ maintainer (@glifocat) và bot.

## 5. Ổn định & Bugs

**Bugs đang fix:**
- #4692: TLS fail openSUSE/SLES (critical cho distro này)
- #4588: CLI parser bỏ qua optional flag (đã fix)
- #4637: Memory leak OpenCode buffer
- #4384: Performance degradation mailbox poll

**Hardening:**
- Mở rộng CI coverage (umask, type-check, channels pin check)
- Tăng surface area kiểm tra trước khi deploy

## 6. Yêu cầu tính năng

Không có feature request mới trong 24h qua.

## 7. Phản hồi người dùng

Không có discussion/comment từ community trong dataset. Activity chủ yếu internal team.

## 8. Backlog & Roadmap

**Backlog hiện tại (từ open PRs):**
- Chờ #4560 merge để unblock #4559
- Performance optimization pipeline: #4637, #4384
- CI improvements pipeline: #4694, #4690, #4559

**Roadmap:** Không có thông tin cụ thể. Dựa vào pattern PRs → tập trung vào stability, performance, và developer experience (CI/tooling) thay vì tính năng mới.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# Báo cáo Phân tích IronClaw - 2026-12-17

## 📌 Tóm tắt hôm nay

Không có hoạt động mới trong 24 giờ qua. Issue #7664 về pluggable memory qua MCP protocol được cập nhật ngày 2026-12-16 (hôm qua), hiện đang tracking tiến độ tích hợp Mnesis Core làm memory provider đầu tiên.

## 🚀 Releases

Không có.

## 📊 Tiến độ dự án

**Issue #7664 - Pluggable Memory qua MCP**
- Trạng thái: OPEN, enhancement
- Mục tiêu: Cho phép binding external memory system qua config, Mnesis Core làm consumer đầu tiên
- Draft PR #7661 đã có provider crate `ironclaw_memory_mcp` map IronClaw memory layer
- 3 comments, 0 reactions → tương tác thấp, có thể là internal work
- Cập nhật gần nhất 2026-12-16, tạo từ 2026-08-14 → tracking issue dài hạn (4 tháng)

**Xu hướng**: Dự án đang mở rộng kiến trúc memory với MCP protocol để tích hợp external systems. Draft PR cho thấy implementation đang tiến triển.

## 🌟 Điểm nổi bật cộng đồng

Không có. Issue #7664 có 0 thumbs up, 3 comments likely từ maintainers. Không có signal về community engagement.

## 🐛 Ổn định & Bugs

Không có bug reports mới trong 24h qua.

## ✨ Yêu cầu tính năng

#7664 là enhancement request về pluggable memory architecture:
- Cho phép swap memory backends qua config thay vì hardcode
- MCP (Model Context Protocol) làm integration layer
- Mnesis Core là memory system đầu tiên được support

Ý nghĩa: Tăng flexibility, cho phép users chọn memory solution phù hợp với use case.

## 💬 Phản hồi người dùng

Không có feedback công khai. Issue được tạo bởi @serrrfirat (likely maintainer), không có external user participation visible.

## 🗺️ Backlog & Roadmap

Từ issue #7664:
- **Đang làm**: Provider crate trong PR #7661 (draft)
- **Tiếp theo**: Wire provider vào main system, land Mnesis integration, publish contract/interface cho external memory providers
- Tracking issue từ 08/2024 cho thấy đây là multi-month effort, có thể là foundational work cho memory subsystem

**Nhận định**: Ngày yên tĩnh, không có activity surge. Dự án có vẻ đang trong giai đoạn development ổn định với focus vào architecture refactoring hơn là feature rush.

</details>

<details>
<summary><strong>Qwen-Paw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# Báo cáo QwenPaw 2026-12-17

## 📊 Tóm tắt hôm nay

Không có release mới. 24 issues và 39 PRs hoạt động, chủ yếu xử lý bugs nghiêm trọng: channel reload thất bại, desktop đơ, memory phình ra. Nhiều fix cốt lõi merged trong 24h qua (backup recompression, pre-commit mypy, desktop cold start). Hai vấn đề mới về SIP channel và SiliconFlow API key.

---

## 🚀 Releases

Không có.

---

## 🔧 Tiến độ dự án

### PRs merged trong 24h:
- **#9282**: Fix mypy lỗi `parent_pid` type trong shutdown command (Windows)
- **#9294**: Backup nhanh 2x - không recompress files khi sign metadata
- **#8921**: Tag index unhealthy → hiện thông báo + nút rebuild (không cần embedding model)
- **#9171**: Channel reload không còn `SOURCE_REVISION_MISMATCH` / `CHANNEL_DRAIN_TIMEOUT` (fix #9099)
- **#8719**: Console chạy được dưới reverse-proxy base path như `/app/qwenpaw/web/`
- **#9276**: Session rename focus không còn bị menu cancel
- **#8398**: Desktop cold start nhanh hơn, WebView không còn frozen
- **#7795**: Multi-agent collaboration skill mở rộng trigger keywords
- **#7794**: DeepSeek V4 Flash capabilities (image input, 1M context)
- **#9266**: Plugin reinstall không còn `DEPENDENCY_ORIGIN_INVALID` khi tool có `config_fields`
- **#5417**: Uvicorn không còn crash trên Windows ProactorEventLoop

### PRs mở quan trọng:
- **#9154** (XXXL): Pluggable session storage - SQLite default, plugin có thể thêm backend khác
- **#9207** (XXXL): Background task lifecycle đầy đủ - persistent, ownership, cancellation, artifacts
- **#9052** (XL): Recover streamed tool calls bị split across deltas (OpenAI-style)
- **#9272** (XL): Plugin startup trên Windows không còn stall
- **#9306** (XL): Outbound routing error classification chính xác (không còn INTERNAL_ERROR giả)
- **#9309** (L): Channel reply/proactive send trả replayable targets
- **#9197** (XL): Windows verbatim paths (`\\?\`) + special filenames trong file delivery

### Xu hướng:
- **Reliability**: 10+ PRs sửa race conditions, startup timing, error classification
- **Windows compatibility**: Nhiều fix cho path handling, ProactorEventLoop, desktop lifecycle
- **Extension system**: Session storage pluggable, background tasks persistent
- **Performance**: Backup, desktop cold start, plugin startup

---

## 💬 Điểm nổi bật cộng đồng

### Top issues theo bình luận:
1. **#8882** (4 comments): Long-term memory không có TTL/decay → stale entries pile up → "keeps forgetting"
2. **#8092** (3 comments): Ali-style gateway content inspection false positive → `data_inspection_failed` classified `bad_request` → no retry, turn killed
3. **#8115** (3 comments): Desktop console hang 11s cold start, degraded view 16-25s, WebView2 die nhưng backend còn sống

Các issue đều về **reliability** và **performance**, không có feature request hay discussion chung.

---

## 🐛 Ổn định & Bugs

### Bugs nghiêm trọng đã fix:
- Channel reload thất bại (#9099 → #9171) ✅
- Desktop startup hang (#8115 → #8398) ✅
- Backup recompress 2x (#4678 → #9294) ✅
- Plugin reinstall `DEPENDENCY_ORIGIN_INVALID` (#9265 → #9266) ✅

### Bugs mới báo cáo (2026-12-16/17):
- **#9316**: Hub 2.3.0 console call `/api/agents/backends`, older runtimes → "Agent 'backends' not found"
- **#9320**: `qwenpaw update` hard-coded port 8088 probe → false positive; uv venv không có pip → installer fail
- **#9310**: MCP stdio first-connection timeout → permanently disabled (no auto-retry)
- **#9312**: SIP channel: TTS 0 bytes, `SOURCE_REVISION_MISMATCH`, no response sau 1 lần, đọc thinking content, lag
- **#9314**: SiliconFlow new API key `pk-` rejected (chỉ advertise `sk-`)
- **#9315**: Text box không clear sau send (UI race)
- **#9317**: PawApp loader import plugin trước `window.QwenPaw` ready → "did not register its app route"
- **#9318**: Hub 2.3.0 reject `runtime.docker.gpu: true` ("Extra inputs not permitted") → GPU passthrough mất
- **#9319**: Runtime image upgrade recreate `workspace/plugin_runtime` → PawApps `status=failed` (missing deps)

8 bugs mới trong 24h, chủ yếu từ Hub 2.3.0 upgrade và SIP/MCP channels.

---

## ✨ Yêu cầu tính năng

- **#9323**: Skill catalog level-1 metadata support budget/diagnostics/on-demand load (89 skills = 22.6k chars catalog > 15.2k workspace prompts)
- **#8882**: Reference-counted archival cho long-term memory (TTL, decay, không xóa)
- **#4439**: Plugin form tích hợp external memory systems như Hindsight

Không có feature request mới ngoài #9323 (vừa tạo).

---

## 👥 Phản hồi người dùng

### Pain points chính:
1. **Upgrade friction**: Hub 2.3.0 incompatible với older runtimes, reject existing config, PawApps fail sau image upgrade
2. **Windows reliability**: Desktop hang, path handling, uvicorn crash (nhiều đã fix)
3. **Channel stability**: Reload fail, MCP no retry, SIP multiple issues
4. **Memory bloat**: Stale entries không decay, skill catalog phình

### Sentiment:
- Nhiều bugs báo cáo nhưng **response time nhanh** (8+ PRs merged trong 24h)
- First-time contributor (#9266) → contributor-friendly
- Không có complaint về support hay documentation

---

## 📋 Backlog & Roadmap

Không có roadmap chính thức trong dữ liệu. Infer từ PR labels:

### Under Review (chờ merge):
- #9154: Pluggable session storage
- #9207: Background task lifecycle
- #9052: Streamed tool call recovery
- #9164: Markdown CJK emphasis trong code blocks

### Likely priorities:
1. **Stability**: 10+ PRs đang xử lý race conditions, error classification, reload logic
2. **Extension system**: Session storage, background tasks → framework cho 3rd-party extensions
3. **Windows polish**: 5+ fixes merged/open
4. **Hub 2.3.x compatibility**: 4 bugs về runtime version mismatch

---

## 🔍 Technical insights

- **Concurrency bugs**: Memory reindex race (#9313), channel reload timing (#9171) → cần single-flight patterns
- **Error classification**: Outbound routing `OUTBOUND_TARGET_UNKNOWN` downgraded `INTERNAL_ERROR` → retry storm (#9216)
- **Windows ecosystem**: ProactorEventLoop quirks, verbatim paths, WebView2 lifecycle → nhiều platform-specific code
- **Upgrade path**: Hub 2.3.0 broke older runtimes → cần versioned API contracts

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*