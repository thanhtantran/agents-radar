# Bản tin Hệ sinh thái Hermes Agent 2026-12-24

> Issues: 117 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-24 02:00 UTC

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

# Báo cáo Hermes Agent - 2026-12-24

## 🎯 Tóm tắt hôm nay

v1.1.0 vừa ra. Headline: video generation với custom cast. Desktop/mobile bug fixes liên tục. Community plugins đổ vào (3 PRs mới). Gateway performance issues được tackle.

## 🚀 Releases

### v1.1.0 "The Marquee Release" (23/12/2026)

**Scale khủng:**
- ~9,880 commits từ v1.0.0
- ~2,250 PRs merged
- 810+ issues closed
- 850+ contributors

**Features chính:**
- **Video generation** - directed video với custom actors/objects
- **Python SDK beta** - plugin development có proper SDK giờ
- Chi tiết release notes chưa đầy đủ trong dữ liệu

**Canary build:** `canary.20261223T203905Z-v1.1.0` - stable release + nightly fixes

## 📊 Tiến độ dự án

### High-priority fixes (đang merge ngày 24/12)

**Performance critical:**
- #175156 - checkpoint prune block cả fleet (git gc per snapshot, kills cron) - P2
- #174469 - TUI notification pollers burn 0.4 core idle - P2  
- #173645 - mid-turn compaction vô hiệu hoá (reply-anchor re-inserts whole turn) - P1

**Mobile app blockers:**
- #175538 - Android reject `login_id` (iOS work, v1.0.8 work) - breaking change f6e8f6bb82
- #171167 - iOS audio work, agent handoff fail - P1
- #171166 - Android voice message = plain file, no STT - P2

**Provider/model fixes:**
- #175537 - Gemini errors qua OpenAI endpoint = raw JSON blocks
- #175539 - `ollama_num_ctx` apply cho cloud providers (1M → 65k silent)
- #175453 - GPT-6.1 Terra reasoning bị cap ở `xhigh` thay vì `max`

### Community plugins (3 PRs active)

- #175532 - `cron-recall` - cron post list → user reply → agent recall context
- #175531 - `model-sickbay` - auto-quarantine flaky models per profile  
- #175272 - `pnl-hyperliquid` - Hyperliquid trader PnL (read-only)

Tất cả tier `community`, waiting 3-day hold + review.

### Desktop stability

- #175495 - Mac terminal handle leak (511 limit → system-wide terminal death)
- #175497 - commit message draft survive panel close
- #174809 - Review pane hide build/vendor changes, Revert/Commit destroy them (data loss) - P1

## 🔥 Điểm nổi bật cộng đồng

### Nhiều tương tác nhất

**#143379** (154 comments) - RFC: doc-chain substrate
- Durable record survive compression với provenance
- Agent re-read thay vì user repeat
- Design discussion rất active

**#20859** (21 comments, 46 👍) - Mistral provider support
- User base lớn, voice models integrated
- Cộng đồng demand cao

**#171167** (26 comments, 12 👍) - iOS GPT-Live handoff fail
- Audio work, agent never receive task
- Reproduced after explicit GPT-Live select

### Pain points lặp lại

1. **Context window confusion** - #99943: Ollama `num_ctx` leak vào cloud providers
2. **Email channel** - #94254: cannot disable, marks all unread
3. **Windows Desktop** - #173074: every shutdown = "unclean quit" notice

## 🐛 Ổn định & Bugs

### Critical (P1)

- **#173645** - compaction ineffective → context exceeded (reply-anchor undoes compress)
- **#174809** - Review Revert all destroy hidden changes (build/vendor folders)
- **#171167** - iOS agent handoff broken

### High-priority (P2)

**Session/state:**
- #175441 - resume re-persist user message (duplicate `message_uid`)
- #175156 - checkpoint prune block profiles (serial git gc)
- #161043 - compaction promote quoted steer marker to user request (security)

**Provider integration:**
- #174256 - relay_llm stream error → thread stuck in ssl.read (100% CPU, thermal risk)
- #150851 - Teams proactive cards fail (SDK 2.1.1 removed `ActivitySender`)

**Mobile:**
- #174565 - Android reject `login_id` after Nous sign-in
- #171171 - iOS push notifications delivered twice (App Store over TestFlight)

### Platform-specific

**Windows:**
- #164071 merged approach - Git Bash init defer, file/search portability
- #147719 - device paths (`\\.\nul`) crash autocomplete

**macOS:**  
- #153705 - Homebrew report missing tools despite working binaries

## 💡 Yêu cầu tính năng

### Config/UX (P3)

- #169506 - hide Overview tab / choose default tab (Desktop redesign)
- #156989 - `repetition_guard` không có cách disable (hardcoded thresholds)
- #125853 - `${VAR:-default}` syntax trong config.yaml (shell-style fallback)

### Authentication & security

- #89853 - broker-verifiable approval receipt (dangerous command guard)
- #103093 - email Authentication-Results trust boundary hardening
- #91572 - cross-profile model capability sharing (fleet use case)

### Integration

- #20859 - Mistral native support (high demand, 46 upvotes)
- #63060 - Mistral Vibe API key support (closed: not planned)

## 👥 Phản hồi người dùng

### Positive signals

- Community plugin submissions tăng (3 PRs trong 2 ngày)
- Mobile app adoption (iOS App Store release 16/12)
- Desktop redesign feedback constructive (#169506 feature request có use case rõ)

### Friction points

**Mobile experience:**
- Voice workflows broken cross-platform (iOS handoff, Android STT)
- Push notification duplication (TestFlight → App Store upgrade path)
- Sidebar/roster mismatches với Desktop

**Setup complexity:**
- Email channel auto-enable, cannot disable properly
- Homebrew detection false negatives
- MCP timeout issues (#60687 no timeout on `list_tools`)

**Power user blockers:**
- Context window silent downgrades (#99943 Ollama leak)
- No config for repetition guard (#156989)
- Checkpoint prune block cron (#175156 serial gc)

## 📋 Backlog & Roadmap

### Immediate (v1.1.x patch track)

Dựa trên P1/P2 fixes đang merge:
1. Mobile auth/voice recovery (#175538, #171167, #171166)
2. Performance - compaction, checkpoint, TUI pollers
3. Desktop data-loss guards (#174809)

### Medium-term (inferred từ RFC + feature requests)

- Doc-chain substrate (#143379 RFC active)
- Mistral integration (demand signal strong)
- Cross-profile capability sharing (#91572 fleet use case)
- MCP reliability hardening (#60687, #119038, #150207)

### Community ecosystem

Plugin catalog phát triển:
- Tier structure established (community/verified)
- 3-day hold policy enforced
- Python SDK beta enable custom tooling

---

**Tín hiệu tổng thể:** v1.1.0 ship stable. Team focus vào mobile parity + performance regression. Community plugin ecosystem đang scale. Desktop experience polish tiếp tục.

---

## So sánh hệ sinh thái chéo

# Báo cáo So sánh Hệ sinh thái AI Agent - 24/12/2026

## 1. 🌐 Tổng quan hệ sinh thái

Hệ sinh thái AI agent ngày 24/12 đang trong giai đoạn **ổn định sau kỳ nghỉ lễ**. Các dự án lớn vừa ship releases quan trọng (Hermes v1.1.0, OpenClaw beta.2, QwenPaw 2.3.2 track), focus chuyển sang **bugfix + polish** thay vì features mới.

**Điểm chung:**
- Mobile experience là chiến trường chính (iOS/Android bugs chiếm 40%+ issues)
- Performance regression sau major releases (gateway startup, context reads, plugin loads)
- Security hardening tăng (sandbox escape, auth bypass, PII leakage)
- MCP ecosystem đang mature nhưng reliability issues lan rộng

**Tín hiệu macro:**
- Enterprise adoption tăng (multi-agent deployment feedback, fleet use cases)
- Community plugin systems bùng nổ (Hermes 3 PRs/2 ngày, NanoBot integration proposals)
- Native client push (desktop consolidation, Android Kotlin rewrites)

---

## 2. 📊 Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Hoạt động 24h | Mức độ tương tác | Độ trưởng thành |
|-------|--------|-----|----------|---------------|------------------|-----------------|
| **Hermes Agent** | 117 | 500 | 2 | 🔥🔥🔥 High | 154 comments (highest) | Production-ready |
| **OpenClaw** | 159 | 500 | 2 | 🔥🔥 Medium-High | 39 comments (critical bugs) | Beta, scaling issues |
| **NanoBot** | 10 | 10 | 0 | 🔥 Medium | 5 comments | Mature, polish phase |
| **Zeroclaw** | 4 | 50 | 0 | 🟢 Low | 6 comments | Stable, low-volume |
| **PicoClaw** | 0 | 1 | 0 | ⚫ Dormant | 0 comments | Stale/holiday |
| **NanoClaw** | 3 | 36 | 1 | 🔥 Medium | 2 comments | Active beta cycle |
| **NullClaw** | 0 | 1 | 0 | 🟢 Low | 0 comments | Security audit phase |
| **IronClaw** | 0 | 0 | 0 | ⚫ Dormant | - | Unknown/inactive |
| **QwenPaw** | 19 | 48 | 0 | 🔥🔥 Medium-High | 24 comments (top feature req) | Active development |

**Chỉ số velocity (PRs merged/day estimate):**
1. Hermes: ~8-10 PRs/day
2. OpenClaw: ~5-7 PRs/day
3. QwenPaw: ~3-5 PRs/day
4. NanoBot, Zeroclaw, NanoClaw: ~1-2 PRs/day
5. PicoClaw, NullClaw, IronClaw: <1 PR/day

---

## 3. 🎯 Vị thế Hermes Agent

### Điểm mạnh

**Velocity + scale:**
- v1.1.0: 9,880 commits, 850+ contributors → ecosystem leadership
- Community plugin system hoạt động (3-day review, tier structure)
- Python SDK beta → developer-friendly expansion

**Community engagement:**
- Highest comment density (154 comments/issue on RFC #143379)
- Multi-platform support mature (desktop redesign, mobile apps launched)
- Documentation + tooling investment (config system, troubleshooting)

**Technical depth:**
- Video generation với custom cast (unique feature)
- Context management sophisticated (doc-chain RFC, compaction strategies)
- Cross-platform native apps (Homebrew, App Store releases)

### Điểm yếu so với competitors

**Mobile stability lagging OpenClaw:**
- iOS handoff broken (#171167)
- Android auth regression (#175538)
- OpenClaw có more polished mobile UX (inline replies, notifications)

**Performance regression visible:**
- Context reads 19-25s lag (OpenClaw #185111 same issue)
- Plugin loads stall Gateway (OpenClaw #211588 đã tackle)
- Checkpoint prune blocks fleet (#175156)

**Documentation lag:**
- Config examples outdated (community complaint pattern)
- Not as bad as OpenClaw (docs/stable version mismatch critical)

### Market position

**Leader trong:**
- Scale (contributors, commits, releases)
- Feature breadth (video gen, multi-modal, voice)
- Ecosystem maturity (plugin catalog, Python SDK)

**Niche competitors:**
- **QwenPaw**: CJK market dominance, local LLM focus
- **NanoBot**: Desktop polish + web hosting (simpler stack)
- **OpenClaw**: Enterprise multi-agent (Linear, Slack integrations)

---

## 4. 🔧 Hướng kỹ thuật chung

### Native client consolidation
- **NanoBot** #7550: Merge macOS/Windows/Linux hosts
- **OpenClaw** iOS/Android native rewrites
- **QwenPaw** #9425: Unified chat UI opt-in
→ **Trend**: Web-first architectures pivot to platform-native UX

### Context management crisis
- **Hermes** #173645: Compaction ineffective (reply-anchor undoes compress)
- **OpenClaw** #185111: Session reads scan full transcript (19-25s)
- **QwenPaw** #9401: Base64 images in history no compression
→ **Shared pain**: 1M+ context windows create I/O bottlenecks

### Plugin/MCP ecosystem instability
- **Hermes** community plugins active, 3-day review enforced
- **OpenClaw** #157989: Plugin capture write 1.4GB/command → SSD wear
- **QwenPaw** #9410: GitHub MCP server `503: inactive` widespread
→ **Immaturity signal**: Ecosystem expand faster than reliability

### Security hardening wave
- **NullClaw** #1107: Sandbox bypass in subagent
- **QwenPaw** #9453: Obfuscation detection (zero-width chars, remote exec)
- **Zeroclaw** #13623: Transcript data-loss in concurrent writes
→ **Post-production pattern**: Teams audit after initial enterprise adoption

### Mobile as priority battleground
- **Hermes**: iOS/Android bugs block v1.1.0 adoption
- **OpenClaw**: Voice workflows broken cross-platform
- **NanoClaw** #4650: Linear mobile opt-in mode
→ **Market signal**: Desktop-first era ending

---

## 5. 🎨 Điểm khác biệt

### Chiến lược phát hành

**Hermes**: Canary + stable dual-track
- Nightly canary builds (`canary.20261223T...`)
- Stable releases infrequent, polished
- Beta không prominent

**OpenClaw**: Beta-first rapid iteration
- Beta.2 rollback safety explicit
- 295 commits/release (high churn)
- Docs lag behind → trust issues

**QwenPaw**: No formal releases, continuous merge
- Version numbers in issues (2.3.2 track)
- Chinese market → different distribution model

**NanoBot**: Minimal releases, stability over speed
- 10 PRs → thoughtful merge
- Native backend migrations (iMessage rewrite)

### Tính năng độc quyền

**Hermes**:
- 🎬 Video generation directed với custom actors
- 📄 Doc-chain substrate (RFC stage, durable provenance)

**OpenClaw**:
- 📊 Automation delivery fallback cross-channel
- 🔗 Linear Agents API mode (agent-sessions opt-in)

**QwenPaw**:
- 🌏 CJK token estimation correct (bytes/4 → custom factor)
- 🎨 Plugin theme extension (24-comment feature request)

**NanoBot**:
- 📱 Spork MCP tool (keyless remote, 10 credits/week free)
- 🧠 Context graph với lazy keyboard controls

**Zeroclaw**:
- 🔄 Live daemon reload (config changes no restart)
- 📏 Binary size discipline (64 MiB cap tracked)

### Cộng đồng culture

**Hermes**: Broad, international, developer-centric
- RFC-driven design (doc-chain 154 comments)
- Plugin tier system (community/verified)
- Upvote-driven priorities (Mistral 46👍)

**QwenPaw**: Chinese-first, production feedback heavy
- Multi-agent deployment 21-issue batch (#9401)
- 国家超算互联网 provider support
- WeChat integration prominent

**OpenClaw**: Enterprise early adopters, pain-driven
- Gateway downtime complaints vocal (28 comments)
- Plugin SSD wear critical bug (26 comments)
- Docs trust broken → negative spiral

**NanoBot**: Design-focused, small contributor base
- Safari mobile rendering polish (3 UI bugs)
- Native backend quality over quantity
- Low PR volume, high thoughtfulness

---

## 6. 🌱 Mức độ trưởng thành cộng đồng

### Tier 1: Production ecosystems
**Hermes, OpenClaw, QwenPaw**
- Enterprise usage confirmed (fleet deploys, multi-agent feedback)
- Security audits active (sandbox, auth, data-loss)
- Contributor base >100
- Pain points = scale issues (performance, mobile, docs)

### Tier 2: Stable niche players
**NanoBot, Zeroclaw, NanoClaw**
- Focused use cases (desktop polish, daemon efficiency, beta cycles)
- Small maintainer teams (10-50 contributors inferred)
- Quality over velocity
- Pain points = feature gaps, platform coverage

### Tier 3: Maintenance/dormant
**PicoClaw, NullClaw, IronClaw**
- Zero activity or single-PR days
- Holiday effect or low active maintenance
- Security fixes stale (PicoClaw race condition 7 days)
- Unclear viability

### Community health indicators

| Dự án | Response time | Issue triaging | Breaking change handling | Docs quality |
|-------|---------------|----------------|-------------------------|--------------|
| Hermes | Fast (P1 same-day) | Explicit priority labels | Canary rollback | Good, some lag |
| OpenClaw | Medium (P1 2-3 days) | Active but overwhelmed | Beta rollback safety | **Poor, critical gap** |
| QwenPaw | Fast (CJK hours) | Batch triaging (#9401) | No formal process | Chinese-first bias |
| NanoBot | Slow (thoughtful review) | Low volume, manual | Migrate gracefully | Concise, accurate |
| Zeroclaw | Variable | Low issue count | Live reload minimizes | Minimal |

---

## 7. 📈 Tín hiệu xu hướng

### Ngắn hạn (Q1 2027)

**Mobile parity sẽ quyết định winners:**
- Hermes, OpenClaw race to fix iOS/Android blockers
- Voice workflows critical (GPT-Live handoff, STT)
- Push notifications, offline support table stakes

**MCP reliability crisis:**
- GitHub server failures (#9410) affect entire ecosystem
- Timeout issues (#60687 Hermes) unresolved
- Plugin ecosystem growth pause until stable

**Context window arms race hits physics:**
- 19-25s reads unsustainable (OpenClaw, Hermes)
- Compression strategies primitive (base64 images no-op)
- Providers silent downgrade contexts (#99943 Ollama leak)

### Trung hạn (2027)

**Native client dominance:**
- Web-first models (Electron, React Native) legacy
- Platform APIs (macOS Shortcuts, iOS Handoff) integrate
- Desktop consolidation (#7550 NanoBot pattern) spreads

**Enterprise multi-agent:**
- OpenClaw Linear mode, Hermes fleet use cases validate
- Cross-profile capability sharing (#91572) becomes standard
- Cost control (#4696 QwenPaw research blowup) mandatory

**CJK market divergence:**
- QwenPaw specialized tokenization, local models
- WeChat/QQ integrations Western tools lack
- Regulatory compliance (国家超算) shapes features

**Community plugin maturity:**
- Hermes tier system (community/verified) becomes template
- Review processes formalize (3-day hold, security scan)
- MCP spec gaps filled (MRTR #9440 QwenPaw)

### Dài hạn (2028+)

**AI agent consolidation:**
- 3-5 survivors from current 9+ projects
- Likely winners: Hermes (scale), QwenPaw (CJK niche), 1-2 specialized tools
- Rest absorbed or archived

**Platform integration:**
- OS-level agent APIs (iOS 20, Windows 15, GNOME 50)
- Standalone agent apps niche (developer tools, privacy-focused)
- Hermes ecosystem advantage if plugin catalog scales

**Technical debt reckoning:**
- Projects with doc lag (OpenClaw), plugin performance (OpenClaw #157989) lose trust
- Security audit survivors (Zeroclaw, NullClaw patterns) gain credibility
- Context management breakthroughs (doc-chain?) differentiate

---

## 🎯 Kết luận chiến lược

**Hermes đang lead nhưng không xa cách:**
- Scale + velocity advantage rõ (v1.1.0 massive)
- Mobile stability lag OpenClaw → risk losing enterprise users
- Plugin ecosystem mature early → long-term moat nếu reliability fix

**OpenClaw là challenger nguy hiểm:**
- Enterprise feedback loop strong (Linear, Slack native)
- Docs trust crisis cần fix urgent
- Performance issues (plugin I/O, Gateway downtime) critical

**QwenPaw độc tôn CJK:**
- Western tools không compete được (tokenization, integrations)
- Security + performance investments solid
- English market penetration limited

**Niche players stable:**
- NanoBot (desktop polish), Zeroclaw (daemon efficiency) serve specific needs
- Not challengers, coexist với leaders

**Dormant projects at risk:**
- PicoClaw, NullClaw, IronClaw cần activity surge hoặc declare maintenance mode
- Holiday effect hay structural decline? Q1 2027 sẽ rõ.

**Xu hướng quyết định:**
1. Mobile experience quality (iOS/Android parity)
2. MCP ecosystem stability (GitHub, timeout issues)
3. Context management breakthroughs (compression, reads)
4. Native platform integration depth
5. Documentation + onboarding friction

Hermes giữ vị thế nếu tackle mobile + performance regression trong Q1 2027. OpenClaw threat real nếu fix docs + stability. QwenPaw secure trong CJK. Rest depend on niche defense hoặc pivot.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw 2026-12-24

## 1. Tóm tắt hôm nay

Phát hành 2 beta releases (v2026.12.21-beta.2 và v2026.12.19). Team xử lý 30 PRs mở mới, tập trung sửa lỗi giao diện (Android/iOS/Web), stability (gateway crashes), delivery (message loss), và cải thiện UX. Nhiều lỗi liên quan plugin load performance, session state, và auth providers.

## 2. Releases

**v2026.12.21-beta.2** (2026-12-23):
- 🔄 Rollback safety: giữ chats được import nếu upgrade fail, có thể đọc trên phiên bản cũ
- 🧹 Update cleanup bảo vệ archived chats thiếu trong database

**v2026.12.19** (2026-12-23):
- 295 commits, 273 PRs, 98 contributors
- Release notes: https://docs.openclaw.ai/releases/2026.12.19

## 3. Tiến độ dự án

**Performance & Stability** 🔥:
- #185111 [P1]: Session context reads quét full transcript, 19-25s lag (39 comments)
- #181662 [P2]: npm update dừng Gateway 19 phút (28 comments)
- #157989 [P1]: Plugin capture ghi 1.1-1.4 GB mỗi CLI command, 6.5 GB mỗi Gateway start → SSD wear (26 comments)
- #211588 [P1]: Plugin loads copy toàn bộ packages lên main thread, stall 2.5-11.7s (19 comments)

**Message Delivery**:
- #173650 [P2]: Private subagent update không gửi sau completion (11 comments)
- #203484 [P2]: Completion delivery fail vì Telegram session's `to` = chính nó (6 comments)
- #230957 [P1]: Block streaming > 15s skip các blocks sau, final reply bị suppress (3 comments)

**Core Fixes (PRs merged gần nhất)**:
- #231192: Android pause progress sau chat work xong
- #231663: Billing errors hiện 1 lần trong automation details
- #231666: Giữ tmux discovery hoạt động qua stale sockets
- #231675: Thêm Abliteration Arlen-1 và Large Flash v2

## 4. Điểm nổi bật cộng đồng

**Nhiều tương tác**:
- #185111 (39 bình luận): Large-session context reads quá chậm
- #181662 (28 bình luận): npm update downtime tăng mỗi release
- #157989 (26 bình luận): Plugin source capture gây SSD wear nghiêm trọng
- #211588 (19 bình luận): Plugin loads stall Gateway main thread

**User pain points**:
- Gateway restart/update downtime quá dài
- Plugin performance vấn đề lớn (disk I/O, memory copy)
- Session state corruption sau restart
- Message delivery failures (Telegram, automation alerts)

## 5. Ổn định & Bugs

**Critical (P0-P1)**:
- #214616 [P0]: Gateway self-kill sau WAL identity mismatch, checkpoint zeroes pages
- #167072 [P0]: Tailscale NeedsLogin crash Gateway startup, restart loop
- #217274 [P1]: Gateway startup reject SQLite maintenance lock trên macOS
- #231159 [P1]: Host read preflight exhaust libuv filesystem pool trên stalled volume

**Session State**:
- #211007 [P2]: session.reset daily/idle không roll session nhận turns qua sessions_send
- #210960 [P2]: Active Memory inject recall helper reasoning khi reply kết thúc "NONE" sau câu

**Auth Providers**:
- #228360 [P1]: Claude CLI trả HTTP 400 third-party usage trên 2026.12.15/16
- #196248 [P2]: Fable 5.2 unsupported: không có catalog row, identity below Anthropic floor
- #148559 [P2]: gpt-5.4-nano resolve indeterminate route, reject mọi credential

## 6. Yêu cầu tính năng

**UX Improvements**:
- #225224 [P2]: iOS hiện long replies inline, không cần "Open Full Message"
- #222435 [P3]: Custom acpx agents vào WebChat installed-agent picker
- #224257 [P3]: Reminders experience riêng, checklist-style UX (tách Automations)
- #231444 [P2]: Find related chats cross-language với local embeddings (Labs)

**Voice & Calls**:
- #217074 [P2]: Apple Watch voice ignore AirPods, chỉ chơi từ Watch speaker
- #215889 [P2]: Configurable WebRTC endpoints với Gateway-owned control

**Delivery & Reliability**:
- #223203 [P2]: Cross-channel delivery fallback cho automation (primary down → secondary route)
- #203607 [P2]: web_fetch trả published/modified dates

## 7. Phản hồi người dùng

**Positive**:
- Release cadence cao, team phản hồi nhanh
- Beta releases bảo vệ rollback tốt (#230341)

**Negative**:
- Docs outdated nghiêm trọng: #227116, #227686, #227678, #227114 (P2 Docs Bugs) - stable version reject keys từ docs
- Gateway stability kém: frequent crashes, long restart times
- Plugin ecosystem performance terrible: disk I/O, memory duplication
- Mobile (iOS/Android) UX còn nhiều friction

**Recurring themes**:
- "Tôi chạy update, Gateway down 19 phút"
- "Plugin install ghi mấy GB, SSD chết sớm"
- "Config theo docs, Gateway refuse start"
- "Message delivery fail im lặng, không có logs"

## 8. Backlog & Roadmap

**Immediate priorities (inferred from P0/P1 issues)**:
1. Plugin load performance (#211588, #157989) - architecture refactor needed
2. Gateway restart/update downtime (#181662) - activating phase quá lâu
3. Session context reads optimization (#185111) - model-context limits logic
4. Docs sync với stable releases - critical trust issue

**Near-term (high-comment P2s)**:
- MCP runtimes deduplication (#95506)
- Voice experience improvements (Apple Watch, GPT Live)
- Cross-channel delivery fallback
- Mobile UX polish (iOS inline replies, Android progress)

**Long-term (P3 features)**:
- Reminders as first-class citizen
- Local embeddings for semantic search
- Custom agent marketplace integration

---

**Nhận định**: Project có velocity cao (295 commits, 273 PRs) nhưng technical debt tích lũy nhanh. Plugin architecture cần refactor gấp - hiện tại gây SSD wear và multi-second stalls. Docs lag behind releases tạo trust issues. Team responsive nhưng backlog grows faster than fixes. Cần prioritize stability over features.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot - 24/12/2026

## 1. Tóm tắt hôm nay

Ngày làm việc tích cực với 10 PR merged, tập trung vào native desktop apps (macOS/Windows/Linux consolidation), mobile Android client WIP, và loạt bugfix cho WebUI + provider compatibility. Không có release mới.

## 2. Releases

Không có release trong 24h qua.

## 3. Tiến độ dự án

**Desktop & Mobile Native - Chiến lược mới:**

- **#7550** [OPEN]: Hợp nhất native hosts (macOS/Windows/Linux) vào `desktop/` directory
  - Mục tiêu: PR chỉnh title bar có thể sửa cả native window + WebUI toolbar cùng lúc
  - Dễ test cross-platform changes
  
- **#7562** [OPEN/WIP]: Android client native bằng Kotlin + Jetpack Compose
  - Stack trên #7463 (mobile LAN pairing)
  - Đang draft, chưa production-ready

**Merged PRs quan trọng:**

- **#7557**: Fix Claude 5.5/5.6 lỗi với `reasoningEffort: "none"` → gửi `disabled` thay vì giá trị không hợp lệ
- **#7559**: Fix scroll bug - không scroll được lên prompt đầu tiên khi reply buffered
- **#7558**: Fix type checker cho `types-jsonschema` 4.26.1
- **#7547**: Performance - lazy mount keyboard controls trong context graph (tránh mount 500 controls cùng lúc, gây blocking 170ms)
- **#7548**: UX - giữ node details trong viewport khi pan graph, xử lý Escape ngay sau Enter
- **#7553**: WeChat QR code giờ serve từ preview (không cần PR `main` mỗi 7 ngày)

**CI/CD:**

- **#7561** [CLOSED]: Enforce giới hạn 10 PR/candidate maintainer, retire post-release TUI uploads

## 4. Điểm nổi bật cộng đồng

**Issues có interaction:**

- **#7549** (3 comments): Bug Safari iPhone - glass background bị "竖缝" (vertical seam), text phía dưới lộ ra
- **#7365** (5 comments): OpenAI adapter gửi `image_url` trong tool messages (không hợp spec)
- **#6802** (3 comments): Đề xuất tích hợp Lexmount Web Fetch cho `web_fetch` tool

**New issues - UX polish:**

- **#7556**: Mobile "More" button highlight bị off-center sau tap
- **#7563**: Connection dot màu xám ở light mode (dark mode OK)
- **#7564**: Focus outline kéo dài full window width sau Ctrl+K search

## 5. Ổn định & Bugs

**Đã fix:**

- Claude 5.5/5.6 reasoning effort compatibility
- WebUI scroll history regression
- Type checking errors blocking CI
- Context graph performance với large graphs (500+ nodes)

**Đang mở:**

- **#7560**: macOS desktop app không load remote instance - WKWebView block iframe navigation
- **#7551**: Cron replay bypass `restrictToWorkspace`, lấy `access_mode` từ `cron/jobs.json` thay vì session
- Safari mobile glass background rendering issues

## 6. Yêu cầu tính năng

**Tích hợp bên thứ ba:**

- **#6802**: Lexmount Web Fetch option cho web_search (tương tự Jina Reader)
- **#7554**: Ateve search provider option (tránh expose duplicate MCP tool)

**Native clients:**

- Android app đang được phát triển
- Desktop consolidation để dễ maintain cross-platform

## 7. Phản hồi người dùng

**Pain points:**

- Safari mobile rendering glitches (glass backdrop bugs)
- Remote instance loading trên macOS app bị block
- Security concern: cron replay có thể bypass workspace restrictions

**UX polish requests:**

- Focus states, connection indicators, button highlights cần consistent
- Mobile experience cần attention (3 UI bugs mới report)

## 8. Backlog & Roadmap

**Từ PR/issue patterns:**

- Native mobile clients (Android WIP, iOS chưa thấy mention)
- Desktop app consolidation → easier cross-platform maintenance
- Third-party integrations (search providers, file readers)
- Security hardening (workspace restrictions, cron isolation)
- WebUI polish cho mobile Safari

**Không có public roadmap document** trong data provided.

---

**Nhận xét:** Project đang mature - focus shift từ core features sang polish (native apps, mobile UX, provider compatibility). Team responsive với bugfix (nhiều PR same-day merge). Community engagement tốt với integration proposals từ vendors (Lexmount, Ateve).

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo Zeroclaw - 2026-12-24

## 📊 Tóm tắt hôm nay

Zeroclaw đóng 2 issues và merge 1 PR trong ngày. Tập trung vào hạ tầng daemon reload động, sửa lỗi data-loss ở transcript rewrite, và cải thiện trải nghiệm cross-profile delegate. Không có release mới.

## 🚀 Releases

Không có releases.

## 📈 Tiến độ dự án

**Live reload infrastructure** – chuỗi PR lớn từ @JordanTheJet đang chuẩn bị v0.9.2:
- #13356: daemon nhận file edit số bounded không cần reload
- #13406: CLI route resource edit đến daemon đang chạy  
- #13432: Telegram/Slack listener toggle qua daemon
- #13337: publish history/cost limits động
- #13386: hand-off gateway port không downtime

**Data integrity** – 3 PR critical từ @joalvaradon:
- #13623 **[MERGED]**: fix transcript rewrite dropping concurrent rows (closes #13620 S0 data-loss bug)
- #13627: bounded delegate chạy target policy thay vì caller's
- #13625: retry 429 trên fallback candidate cuối

**Channel expansion**:
- #10768: Sendblue iMessage/SMS (parking lot, cần rebase)
- #10430: Gemini speech-to-speech broker (PR1 core)
- #13508: WeChat iLink mid-turn steering opt-in

**Zerocode UX**: #13477 provider picker per-session vs agent default

**Bugfixes merged today**:
- #13598 **[CLOSED]**: daemon log file name vào stderr at startup (#10821)
- #13624: strip JSON Schema conditionals cho Gemini (if/then/else → 400)

## 🔥 Điểm nổi bật cộng đồng

#11580 – x86_64 binary còn 0.7 MB dưới 64 MiB cap (1%). Cần quyết định policy headroom cho release tiếp. 6 comments, tagged release-gate + risk:high.

#13620 → #13623 – data-loss bug được detect và fix trong <24h. Gateway WebSocket/RPC Chat rewrite transcript từ memory, drop rows từ writer khác. Fix: cursor-based patch writes.

## 🐛 Ổn định & Bugs

**Closed**:
- #10821: daemon stderr stale (fixed via #13598)
- #9915: coding CLI sandbox selection pre-invocation (closed, implemented)

**Active**:
- #13620: transcript data-loss (đã fix #13623, chờ merge)
- #11580: binary size cap (cần maintainer decision)

## ✨ Yêu cầu tính năng

**New**:
- #13608: Exa search provider cho web_search (needs-author-action)
- #13508: WeChat mid-turn steering opt-in
- #13477: zerocode provider picker per-session

**In progress**:
- #12654: ACP cutover cho dashboard WebSocket
- #11322: forward plugin webhooks qua RPC
- #12259: async sessions_message với delivery ID

## 💬 Phản hồi người dùng

Không có discussion/comment mới nổi bật trong dataset. PRs lớn đang ở review stage với maintainer.

## 🗺️ Backlog & Roadmap

**v0.9.2 track** (từ PR labels):
- Live reload suite: #13337, #13347, #13348, #13352, #13353, #13354, #13356, #13385, #13386, #13404, #13406, #13432
- Target: config changes apply không restart daemon

**Parking lot** (do-not-merge/status:parking-lot):
- #10768: Sendblue channel (XL, cần rebase)
- #10430: Gemini speech broker PR1 (XL, experienced contributor)
- #11289: RPC denial reason identifiers (do-not-merge tag)

**Security/Architecture**:
- #9915 closed, follow-up items đã implement
- #11322 plugin webhook RPC forwarding (XL, needs-author-action)

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo phân tích PicoClaw - 24/12/2026

## 1. 📊 Tóm tắt hôm nay

Hoạt động yên ắng. Một PR cũ (#3502) được đánh dấu stale, xử lý race condition trong channel workers. Không có issue mới, không có release, không có tương tác cộng đồng.

## 2. 🚀 Releases

Không có.

## 3. 📈 Tiến độ dự án

**PR đáng chú ý:**

- **#3502** (stale, mở từ 16/12): Fix race condition giữa `UnregisterChannel`/`StopAll` và 3 điểm send vào `w.queue`/`w.mediaQueue`
  - Vấn đề: Worker đóng queue trong khi `dispatchOutbound` vẫn đang enqueue → panic hoặc deadlock
  - Trạng thái: Stale sau 7 ngày, không có review/comment
  - Xu hướng: Contributor ngoài (@abu-tahir-0) fix bug concurrency, nhưng maintainer không phản hồi

**Tín hiệu tiêu cực:**
- PR quan trọng (concurrency bug) bị bỏ quên
- Không có hoạt động maintainer trong 24h qua
- Dự án có thể trong trạng thái bảo trì thấp hoặc nghỉ lễ

## 4. 💬 Điểm nổi bật cộng đồng

Không có. PR không có tương tác (0 👍, 0 comment).

## 5. 🐛 Ổn định & Bugs

**Bug đang xử lý:**
- Race condition trong channel worker lifecycle (PR #3502)
- Mức độ: Critical (panic/deadlock trong concurrent operations)
- Tình trạng: Có fix nhưng chưa được review

**Rủi ro:**
- Bug concurrency ảnh hưởng stability nếu không merge
- Thiếu CI/review process rõ ràng

## 6. ✨ Yêu cầu tính năng

Không có thông tin.

## 7. 🗣️ Phản hồi người dùng

Không có hoạt động từ người dùng trong 24h.

## 8. 🗺️ Backlog & Roadmap

Không có thông tin roadmap. Backlog có ít nhất 1 stale PR cần xử lý.

---

**Kết luận:** PicoClaw trong trạng thái trì trệ ngày 24/12. Bug concurrency quan trọng chưa được xử lý. Khả năng cao là nghỉ lễ hoặc dự án ít maintainer active. Cần theo dõi xem PR #3502 có được merge sau lễ không.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw 2026-12-24

## Tóm tắt hôm nay
Beta 1 của v2026.12.0 phát hành. 36 PR đang mở, nhiều fix quan trọng: memory management, timezone, permission security. Issues focus vào cost control cho research và scheduled message reliability.

## Releases

### v2026.12.0-beta.1 (2026-12-23)
- **Idle agent wake fix**: Message agent idle 30 phút giờ nhận response
- **Thread preservation**: Scheduled task giữ thread gốc khi reply
- **Claude Code update**: 2.1.352 với Codex 0.179.0
- **Beta channel**: `stable` ở 2026.11.0, dùng `/update-nanoclaw` để switch

## Tiến độ dự án

**Core fixes (priority cao):**
- #4728: Memory management - startup memory giữ dưới CLI hook cap, tidy background
- #4740: Timezone resolver - per-session timezone hook, per-task `--timezone`, dynamic clock update
- #4709/#4710: Permission security - resolve sender chỉ từ platform ID, ngăn spoofing

**Provider/Integration:**
- #4650: Linear Agents API mode - opt-in `LINEAR_MODE=agent-sessions`, @-mention thay vì reply all comments
- #4713: GitHub App auth - post as `<app>[bot]` thay user account
- #4648/#4649: iMessage native backend - migrate sang `@spectrum-ts/imessage-local`

**Skills:**
- #4714: Spork MCP tool - keyless remote MCP, 10 free credits/week
- #4674: OneCLI upgrade - gateway 1.45 → 3.3.1 với bug fixes

**Developer experience:**
- #4690: Type-check `setup/` và `scripts/` trong CI
- #4694: Test umask 002 ngoài 022 để catch permission bugs sớm

## Điểm nổi bật cộng đồng

**#4696 - Research cost control** (1 comment, @hadarbas):
- Gemini provider: 1 research turn = 524 `tavily_search` calls, không limit
- Cần: small search results, per-turn budget
- Impact: cost blowup trên non-Claude providers

**#4742 - Scheduled message loss** (@glifocat):
- Scheduled task reply mất khi thread bị xóa
- Thread deletion race condition trong Teams

**#4736 - DST time bugs** (@xuexiaowengh):
- `--process-after` shift 1 giờ gần DST change
- Millisecond double-count

## Ổn định & Bugs

**Critical fixes merged:**
- Memory overflow (startup memory >16KB bị truncate xuống 2KB preview)
- Wake leaving orphan containers cho closed sessions
- Git `scheduled_tasks.lock` conflicts blocking updates
- OpenCode spawn burst timeout (10s → 45s)
- Format hook chạy toàn bộ `src/` cho empty staged files

**Security hardening:**
- Sender ID spoofing fix - chỉ accept platform ID, migrate existing IDs
- Permission resolver đóng handle-based bypass

**Platform compatibility:**
- openSUSE/SLES CA bundle detection
- Proxy forwarding cho per-group image builds
- umask 002 test coverage

## Yêu cầu tính năng

**Agent Plugins 1.1.0 support** (#4745):
- Accept template schema 1.1.0 ngoài 1.0.0
- Official examples bị refuse

**Timezone improvements** (#4740):
- Pluggable per-session resolver
- Multi-timezone session support
- Per-task explicit timezone

**Research cost guard** (#4696):
- Tavily result size limit
- Per-turn search budget
- Non-Claude provider parity

## Phản hồi người dùng

**Pain points:**
- Cost control thiếu cho research workflows
- Thread management race conditions
- DST handling unreliable
- Update conflicts với dependency changes
- Permission system có bypass holes (đã fix)

**Positive:**
- Native iMessage backend cải thiện reliability
- GitHub App mode giảm friction
- OneCLI upgrade mang bug fixes quan trọng

## Backlog & Roadmap

**Beta cycle focus:**
- Stability fixes trước stable release
- Multi-timezone support hoàn thiện
- Security hardening (permission, auth)
- Provider parity (cost control, reliability)

**Post-beta priorities:**
- Agent Plugins 1.1.0 full compatibility
- Research assistant cost optimization
- Thread lifecycle reliability
- Scheduled task edge cases

**Infrastructure:**
- CI coverage mở rộng (setup/, scripts/ type-check)
- Test environmental parity (umask, proxy)
- Image hardening pipeline active

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# Báo cáo NullClaw - 24/12/2026

## 1. Tóm tắt hôm nay

Hoạt động yên ắng. Một PR duy nhất sửa lỗ hổng bảo mật: subagent chạy shell command bỏ qua sandbox đã config. Không có issue, release, hay tương tác cộng đồng.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**PR #1107** - Fix sandbox bypass trong subagent
- **Vấn đề**: SubagentManager spawn subagent → subagent tạo ShellTool → không truyền `sandbox_backend` config → shell command chạy ngoài sandbox
- **Giải pháp**: Wire `security.sandbox.backend` và enabled flag từ SubagentManager qua TaskRunRequest xuống subagentTools
- **Trạng thái**: OPEN, chưa được review/merge
- **Độ quan trọng**: Cao - lỗi bảo mật cho phép code execution thoát khỏi sandbox

**Xu hướng**: Dự án đang ở giai đoạn ổn định, focus vào security hardening và edge cases thay vì tính năng mới.

## 4. Điểm nổi bật cộng đồng

Không có. PR không có reaction hay comment nào. Cộng đồng im lặng trong 24h qua.

## 5. Ổn định & Bugs

**Sandbox escape bug** (PR #1107):
- Subagent có thể thực thi shell command bên ngoài sandbox environment đã config
- Root cause: Config không được propagate qua spawned agent
- Impact: Medium-to-high security risk nếu subagent chạy untrusted code
- Fix đang pending review

Không có bug report khác từ users.

## 6. Yêu cầu tính năng

Không có feature request mới.

## 7. Phản hồi người dùng

Không có phản hồi từ community trong 24h qua. Dự án có vẻ đang trong chu kỳ low-engagement (holiday season effect có thể).

## 8. Backlog & Roadmap

Không có thông tin roadmap public từ data. Dựa vào PR pattern: team đang audit security model và sửa các lỗ hổng sandbox/isolation.

---

**Đánh giá tổng quan**: Ngày yên tĩnh. PR duy nhất là security fix quan trọng nhưng chưa có signal về priority (không có urgent label, review activity). Cần theo dõi xem PR này merge khi nào và có hotfix release không.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>Qwen-Paw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# Báo cáo QwenPaw 2026-12-24

## 1. Tóm tắt hôm nay

Ngày 24/12: 3 PR mới merge, tập trung vào bảo mật runtime và đa ngôn ngữ CJK. Đóng 5 bugs quan trọng (backup thất bại, IPv6, context overflow). Cộng đồng báo nhiều vấn đề về MCP, cron DST, và voice chat notification sai session.

---

## 2. Releases

Không có release chính thức. Nhiều fix đang chờ merge vào 2.3.2.

---

## 3. Tiến độ dự án

### PRs chính đang merge/review:

**#9458 [XXL] - Core runtime & security hardening**
- Fix ACP lifecycle: ephemeral provider giữ memory, không ghi disk
- AST shell governance: block command injection patterns
- Multimodal capability: đúng metadata khi query tools

**#9398 [XXXL] - Refresh model catalogs**
- 31 providers, 252 models
- Xóa models đã retired (GPT-3.5-turbo-16k, Gemini 1.0 Pro)
- Cập nhật free-tier routes, verify theo vendor docs

**#9456 - Session model override cho harness**
Console model picker không apply lên harness turns. Fix: pass `meta.runtime_context.model` vào harness settings.

**#9455 - CJK token estimation**
Bytes/4 heuristic sai với CJK (3-4 bytes/char nhưng ~1 token/char). Fix: riêng factor cho CJK scripts.

**#9454 - Per-subagent model selection**
Cho phép spawn child với model khác parent (rẻ cho file list, đắt cho code review). Đáp ứng #4901.

**#9453 - Security: obfuscation detection**
Scanner miss zero-width chars và remote payload download. Add rules:
- `OBFUSCATION_SUSPICIOUS_CODEPOINTS`
- `MALICIOUS_REMOTE_EXECUTION`

**#9451 [XXXL] - Chat scroll & history pagination**
Scroll up trong khi reply → history window snap về bottom. Fix: preserve reading position, complete messages across pages.

**#9425 [XXXL] - Unified chat UI (opt-in)**
Run recovery, per-chat tool isolation, messages gắn đúng chat khi switch agents. Legacy chat vẫn default.

**#9449 - WeChat polling loop**
WeChat iLink `errcode=-14` skip retry delay → 25 req/s flood. Fix: exponential backoff kể cả khi missing `ret`.

---

### Issues đóng hôm nay:

**#9218 - Standalone agent với IPv6 `::1`**
Tool build URL `http://::1:port` → HTTPX reject. Fix #9224: bracket IPv6 hosts.

**#9209 - STRATA context overflow không trigger Scroll**
Error "leaves no room to answer" return 400 nhưng không match overflow patterns. Fix #9210: thêm pattern.

**#9184 - Backup succeed khi staging write fail**
Worker catch `OSError` như source inaccessible → silent skip file. Fix #9278: abort khi destination write fail.

**#2312 - 国家超算互联网 API không hoạt động**
Closed không giải thích. Có thể do endpoint format không chuẩn OpenAI.

**#7841 - Desktop Console blank panels at startup**
UI load trước khi backend ready → model list và plugins trống. Fix #9305: poll `/plugins` cho đến ready.

---

## 4. Điểm nổi bật cộng đồng

**#9401 [8 bình luận] - Multi-agent deployment feedback**
21 platform issues + 5 doc questions từ production usage:
- Base64 images trong history không compact
- Audio attachments không trigger auto-scroll
- `/compact` không giải thích decisions
- Background task notification gửi sai session

**#9410 [6 bình luận] - MCP GitHub server failed to activate**
Tất cả GitHub MCP connections → `503: status=inactive`. Forum feedback cũng "奇葩". Chưa có workaround.

**#9440 [3 bình luận] - MCP MRTR (input_required) chưa implement**
2026-07-28 spec có multi-round tool request nhưng QwenPaw chưa advertise capability. Blocking interactive MCP servers.

**#9412 [3 bình luận] - Background task notification đến sai chat**
Task finish → notification đến wrong session, tạo new chat, force approval off. Race condition trong notification sweep.

---

## 5. Ổn định & Bugs

### Critical fixes merged:

✅ **Backup silent failure** (#9278) - staging write error không abort
✅ **IPv6 URL invalid** (#9224) - `::1` không bracket
✅ **STRATA overflow không recovery** (#9210) - missing pattern
✅ **Thinking leak qua SIP** (#9325) - raw completed text bypass visibility setting
✅ **Goal completion false error** (#9415) - Scroll headline cuối cùng → empty-answer error

### Open bugs:

🔴 **#9457 - DST repeat schedule mất lần cuối**
Spring DST transition → count-limited repeat mất final run. Timezone library issue.

🔴 **#9447 - Console cron reminder không hiện trong chat**
`delivery_status=success` nhưng message chỉ vào Inbox, không vào target chat history.

🔴 **#9435 - API keys hiện plain text trong config**
Creator plugin `api_key` không redact. Security risk khi share logs.

🔴 **#9215 - Orphan transcript catalog row crash workspace**
`transcript_catalog.db` có row nhưng file `.db` missing → entire workspace fail start `unable to open database file`.

---

## 6. Yêu cầu tính năng

**#8071 [24 bình luận] - Plugin theme extension point**
Plugins chỉ có `colorPrimary` knob. Request: semantic token override layer để plugins tuỳ chỉnh sâu hơn (hover, background, surface).

**#4901 - Per-task model selection**
Hiện parent model apply cho tất cả subagents. Request: spawn với model khác (đang implement #9454).

**#9420 - Skill command model binding**
Cho phép bind model vào explicit skill commands (`/summarize` dùng qwen-turbo, main chat dùng qwen-max).

**#9421 - `/history compact` explain**
Request tool explain last Scroll compression check (threshold, overflow margin, decisions).

---

## 7. Phản hồi người dùng

**Production pain points** (#9401):
- Base64 images chiếm context vô hạn
- `/compact` magic box, không biết nó làm gì
- Background task notifications gây confusion (sai session)
- MCP GitHub connections đều fail (#9410)

**Desktop UX** (#7841):
- Startup timing race: UI sẵn trước backend
- Model list và plugins blank cho đến refresh
- Fix #9305 cải thiện nhưng vẫn còn stalls (#9272)

**Voice chat** (#9447):
- Cron reminder delivery status lie
- Console full-duplex voice (#9417) đang develop nhưng notification đến sai chat

---

## 8. Backlog & Roadmap

### Đang phát triển (PRs lớn in-review):

**Voice & unified chat:**
- #9417 - Full-duplex voice với agent handoffs
- #9425 - Unified chat UI (opt-in) với run recovery

**Core infra:**
- #9398 - Model catalog refresh (31 providers, 252 models)
- #9458 - Runtime hardening (ACP, AST, multimodal)

**UX polish:**
- #9451 - Chat scroll preservation
- #8804 - Startup performance (first reply latency)

### Cần triaging:

- #9401 (21 issues) → split thành sub-issues
- #9440 - MCP MRTR spec compliance
- #9406 - Creator redact cloud signed-URL params
- #9316 - Hub 2.3.0 console vs 2.2.2 runtime compatibility

### Low-hanging fruit:

- #9158 - Add qwen4-max to DashScope catalog (ready)
- #8936 - IPv6 cron commands (ready)
- #9452 - Bump llamacpp 1.1.1, QQ 0.1.5 (trivial)

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*