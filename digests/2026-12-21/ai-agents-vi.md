# Bản tin Hệ sinh thái Hermes Agent 2026-12-21

> Issues: 201 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-21 02:00 UTC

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

# Báo cáo Hermes Agent — 2026-12-21

## 📋 Tóm tắt hôm nay

Phát hành v1.0.8 tổng hợp 416 PR từ v1.0.7. Tập trung sửa bug Desktop (auto-scroll, session block, SSH retry storm), cải thiện Windows (file search, signed artifacts), và ổn định gateway (session FIFO, streaming TTS timeout). Nhiều issue P2 về UX Desktop và session state.

## 🚀 Releases

### v1.0.8 (2026-12-20)
- **416 PR merged** từ v1.0.7
- Desktop: macOS (Apple Silicon), Windows (Universal), Linux builds
- CLI: cải thiện package manager, gateway stability
- Microsoft Store build: file search fix, signed runtimes
- Docker + Hermes Cloud updates
- Full notes trì hoãn đến v1.1.0

### Canary builds
- `canary.20261220T080916Z-v1.0.8` và `canary.20261220T064359Z-v1.0.7`: nightly testing builds

## 🔨 Tiến độ dự án

### Desktop UI/UX (top priority)
- **Auto-scroll** (#173751, #173745): chat follow live edge sau scroll nhỏ (<64px), fix zoom fractional
- **Session jam** (#173788, #172887): fix double-render reply, fold "Worked for" không nuốt content
- **Streaming** (#169624): pre-tool text không còn biến mất khi finalize
- **SSH overload** (#173773): giảm retry storm khi gateway busy
- **Webapp nested URL** (#173744): fix blank page tại `/webapp/` với proxy
- **Bot Chat storage** (#173608): fix wedge khi policy desync

### Core fixes
- **Session FIFO block** (#171048, #169377): unknown_execution rows chặn queue vĩnh viễn → cần manual `/discard`
- **Gateway restart** (#142254): Desktop `--replace` SIGKILL gateway giữa turn, amputate in-flight work
- **Compression boundary** (#88758): preserve durable watermark qua replay cleanup
- **TTS streaming** (#138022): fix 10s timeout cắt long voice reply

### Windows platform
- **File search** (#173739): MS Store build dùng pinned ripgrep, fix permission denied
- **Signed artifacts** (#173422): fetch từ signed mirror fail-closed, SAC block diagnosis
- **write_file** (#126622): stat/fstat st_ctime_ns mismatch → refuses vĩnh viễn

### Infrastructure
- **Webapp listener isolation** (#173291): isolated acceptor + fail-closed pause guard
- **MCP reconnect** (#173884): handle SDK "Connection closed" signal
- **Bot avatar localStorage** (#171589): strip data URLs, drop legacy bot-meta v1

## 💬 Điểm nổi bật cộng đồng

### Top engagement issues

1. **#163051** (23 comments, 👍4): Desktop redesign regression tracker — classic shell bugs post-#152168
2. **#171167** (22 comments, 👍9): iOS GPT-Live audio works nhưng không handoff agent
3. **#148341** (20 comments, 👍3): Mobile app thiếu i18n — Desktop/web có 17 ngôn ngữ
4. **#99943** (20 comments): Compressor clamp `ollama_num_ctx` → 1M window drop 65,536 trên cloud
5. **#112639** (18 comments): RFC script-speed computer use qua semantic state + runahead

### User pain points
- **Desktop stability**: session block, auto-scroll drop, SSH retry storm
- **Mobile gaps**: no i18n, Gemini Live/Grok Voice/ElevenLabs missing, iOS freeze iPad Pro
- **Cross-platform**: Windows file permission, macOS local gateway still start on remote primary
- **Bot Chat**: storage_unavailable wedge, roster sync refuse `profile` param

## 🐛 Ổn định & Bugs

### P2 bugs đang active
- **Session state** (8 issues): FIFO block (#171048), compression (#99943), unknown_execution (#169377)
- **Desktop** (12 issues): auto-scroll (#172596, #173059), session jam (#171048), SSH retry (#151519)
- **Streaming** (4 issues): TTS timeout (#138022), pre-tool text loss (#169624)
- **Windows** (3 issues): write_file refuse (#126622), PM gc delete Python (#146823)
- **Gateway** (5 issues): restart SIGKILL (#142254), cron refused during PM sync (#146278)

### Critical patterns
- **Session recovery**: restart leave unknown rows → permanent block
- **Resource exhaustion**: SSH retry storm, gateway attach overrun
- **Data loss**: SIGKILL mid-turn, compression boundary
- **Platform gaps**: Windows stat mismatch, macOS local gateway force-start

## 🎯 Yêu cầu tính năng

### High-value requests (P3)
1. **#170370** (👍4): Live desktop copilot (voice + real-time screen), Skydive-style
2. **#169214** (👍2): Mobile thêm Gemini Live/Grok Voice/ElevenLabs
3. **#47803** (👍2): Regenerate session title button (multi-language)
4. **#141180**: session.resume recent-message window (long session 10-20s open)
5. **#136691**: pdf_create col_widths field (auto-width too wide)

### RFC & design
- **#112639**: script-speed computer use (semantic state + runahead + autoresearch)
- **#93389**: pre_compression hook cho plugins

## 📊 Phản hồi người dùng

### Tích cực
- v1.0.8 ship 416 PR → ổn định hơn v1.0.7
- Desktop fixes giải quyết top frustrations (auto-scroll, session jam)
- Windows signed artifacts → trust improvement
- SSH retry backoff → fewer gateway crashes

### Tiêu cực
- Mobile app chưa i18n (English-only vs Desktop 17 languages)
- Session jam cần manual `/discard` → no bulk recovery
- iPad Pro freeze (30-80s, 0x8BADF00D watchdog)
- Gateway restart still kill in-flight turns (#142254 chưa fix)

### Friction points
- **Setup**: RPi 3B+ OOM (#41354), doctor suggest đã-enable auto_prune (#83933)
- **Auth**: Bitwarden vault no Telegram path (#108316), custom endpoint Save removes key (#108785)
- **Kanban**: duplicate decompose (#79728), PR acceptance fail free repos (#149143)

## 🗺️ Backlog & Roadmap

### Immediate (v1.0.9 target)
- Gateway restart graceful drain (fix #142254 SIGKILL)
- Session FIFO bulk discard UI (#169377)
- Desktop auto-scroll remaining edge cases
- Mobile i18n parity (#148341)

### Short-term (v1.1.0)
- Full curated notes cho v1.0.8's 416 PRs
- Compression hook API (#93389)
- session.resume window (#141180)
- Windows platform parity (write_file #126622)

### Medium-term
- Live desktop copilot (#170370)
- Script-speed computer use RFC (#112639)
- Kanban cross-provider review fix (#138109)
- Bot Chat multi-profile fixes (#167510)

### Long-tail
- 201 open issues (50+ P2)
- Desktop redesign regression tracker (#163051) → 23-item list
- RPi memory optimization (#41354)
- Telegram Bitwarden integration (#108316)

---

**Tín hiệu tổng thể**: Dự án ưu tiên ổn định Desktop + session recovery sau redesign. Release cadence tốt (416 PR/release), nhưng backlog P2 cao (50+ bugs). Mobile app tụt hậu về feature parity. Windows support cải thiện đáng kể. Gateway stability vẫn còn edge cases (restart, overload).

---

## So sánh hệ sinh thái chéo

# Báo cáo So sánh Hệ sinh thái AI Agent - 2026-12-21

## 1. 📊 Tổng quan hệ sinh thái

Hệ sinh thái AI agent 2026 chia 3 tier rõ:

**Enterprise tier** (Hermes, OpenClaw): Scale lớn, 150-200 issues, 500 PRs, cộng đồng nghìn users. Desktop/mobile/cloud đầy đủ. Release cycle đều (v1.0.8 ship 416 PRs).

**Mid-tier** (Zeroclaw, QwenPaw): 50-150 issues. Focus vertical (Zeroclaw security/enterprise, QwenPaw WeChat/China). Development nhanh nhưng backlog pile up.

**Niche/Stealth** (NanoBot, PicoClaw, NanoClaw): 1-6 issues/PRs. Niche deep (NanoBot UI polish, PicoClaw edge security). Minimal công khai activity, maintainer-driven.

**Ghost tier** (NullClaw, IronClaw): 0 activity. Dead hoặc private.

**Xu hướng ngày**: Maintenance day, không có major release. Bug fixes scale với tier (enterprise 50+ fixes, niche 3-6 fixes).

---

## 2. 📈 Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Mức độ tương tác | Scope | Community |
|-------|--------|-----|----------|------------------|-------|-----------|
| **Hermes Agent** | 201 | 500 | 3 | 🔥🔥🔥 Cao (23 cmt/issue) | Full stack (Desktop/CLI/Cloud) | Enterprise |
| **OpenClaw** | 150 | 500 | 0 | 🔥🔥 Trung bình (16 cmt/issue) | Full stack + multi-platform | Enterprise |
| **Zeroclaw** | 3 | 50 | 0 | 🟢 Thấp (8 cmt/issue) | Security-first backend | Pro/Enterprise |
| **QwenPaw** | 16 | 13 | 0 | 🟢 Trung bình (7 cmt/issue) | Messaging (WeChat/Line) | China/Asia |
| **NanoBot** | 3 | 6 | 0 | 🟡 Minimal (2 dup issues) | UI polish, MCP | Niche |
| **PicoClaw** | 1 | 6 | 0 | 🟡 Minimal (0 cmt) | Edge security | Internal |
| **NanoClaw** | 1 | 3 | 0 | 🟡 Minimal (3 cmt old) | Hardened runtime | Stealth |
| **NullClaw** | 0 | 0 | 0 | ❌ Không | Unknown | Dead |
| **IronClaw** | 0 | 0 | 0 | ❌ Không | Unknown | Dead |

**Insight**: Chỉ Hermes release (3 trong cycle). OpenClaw nhiều PRs như Hermes nhưng 0 release → bottleneck ở integration testing hoặc governance. Zeroclaw/QwenPaw active development nhưng không stable enough để tag.

---

## 3. 🏆 Vị thế Hermes Agent

### Leadership position

**Market dominance:**
- Duy nhất ship release trong ngày (v1.0.8)
- 416 PRs/release → throughput cao nhất ecosystem
- Desktop redesign complete (#163051 tracker có 23 issues) → risk nhưng commit full

**Community engagement:**
- 23 comments/issue (cao nhất) → active userbase
- Cross-platform coverage (macOS/Windows/Linux/Cloud) → no competitor match
- 17 languages i18n Desktop → global ready

### Challenges

**Stability debt:**
- 50+ P2 bugs open (session FIFO block, gateway SIGKILL, SSH retry storm)
- Desktop redesign regression tracker #163051 chứa 23 bugs
- Mobile app no i18n, features missing (Gemini Live/Grok Voice/ElevenLabs)

**Scale problems:**
- Gateway restart kill in-flight turns (#142254)
- Compression boundary lose durable watermark (#88758)
- RPi 3B+ OOM (#41354) → low-end devices struggle

**Position**: Market leader nhưng pay tax cho complexity. Ship fast, clean slow. Competitors learn từ Hermes mistakes (OpenClaw fix session state early, Zeroclaw sandbox policy tight).

---

## 4. 🔧 Hướng kỹ thuật chung

### Convergent patterns

**1. Session state management**
- **Hermes**: FIFO block bug (#171048), unknown_execution rows
- **OpenClaw**: media redelivery (#229165), tool inventory drift (#229166)
- **QwenPaw**: background task không persist (#9207 XL PR)
- **Takeaway**: Stateful agents hard. Persistence layer critical, often undertested.

**2. MCP server sprawl**
- **OpenClaw**: #72591 per-agent scoping (12 agents × 10 servers = 120 processes)
- **NanoBot**: #7483 Health Vietnam preset
- **QwenPaw**: #9385 zero-auth remote MCP example
- **Takeaway**: MCP adoption bùng nổ. Keyless presets common pattern. Performance concern từ OpenClaw signal future bottleneck.

**3. Security hardening**
- **Zeroclaw**: 3 XL PRs (sandbox policy #7821, per-agent scope #9746, ACP cutover #12654)
- **PicoClaw**: 3 security PRs same day (PTY bypass, cron policy, media leak)
- **NanoClaw**: file descriptor anchoring (#4063)
- **Takeaway**: 2026 = security year. Trust boundaries được audit lại. File access, command injection, policy bypass top 3.

**4. Gateway lifecycle bugs**
- **Hermes**: SIGKILL mid-turn (#142254), SSH retry storm (#173773)
- **OpenClaw**: gateway status 16-22s hang (#200351)
- **Zeroclaw**: channel reload mất data_dir (#13540)
- **Takeaway**: Gateway = single point of failure. Restart không graceful = data loss. Monitoring slow = bad UX.

**5. Cross-platform pain**
- **Hermes**: Windows file search permission, write_file stat mismatch (#126622)
- **OpenClaw**: Windows path >260 chars (#200610), Scheduled Task verify fail
- **QwenPaw**: exFAT SQLite init fail (#9383)
- **Takeaway**: Windows/macOS platform gaps underestimated. File systems, permissions, path limits bite production.

### Divergent choices

**Desktop UI:**
- **Hermes**: Full redesign (#152168 regression tracker) → big bang risk
- **OpenClaw**: Incremental polish → slower but stable
- **QwenPaw**: Minimal console, focus messaging channels → different UX paradigm

**Release strategy:**
- **Hermes**: Ship fast, fix public (v1.0.8 có 50+ P2 bugs)
- **OpenClaw**: 500 PRs merged, 0 release → cautious
- **Zeroclaw/QwenPaw**: Continuous merge, no tags → rolling release model

**Community model:**
- **Hermes/OpenClaw**: Public-first, GitHub issues/PRs transparent
- **NanoBot/PicoClaw/NanoClaw**: Low-comment, maintainer-driven, internal discovery
- **Zeroclaw**: Security-first, long review cycles (3 tháng #5718)

---

## 5. 🎯 Điểm khác biệt

### Hermes Agent

**Strengths:**
- Release velocity (416 PRs/cycle)
- Cross-platform coverage
- i18n (17 languages Desktop)
- Cloud + Desktop + CLI tích hợp

**Weaknesses:**
- Stability debt (50+ P2 bugs)
- Mobile app tụt hậu (no i18n, missing voice features)
- Gateway restart không graceful
- Low-end device (RPi) struggle

**Strategy:** Move fast, fix later. Desktop redesign big bet. Accept technical debt để maintain market lead.

---

### OpenClaw

**Strengths:**
- 500 PRs merged như Hermes nhưng bug ít hơn → quality gate tốt
- Windows focus (long path, Scheduled Task, gateway status)
- Multi-agent MCP scoping awareness (#72591) → foresee scale problem

**Weaknesses:**
- 0 release → chưa confidence ship
- Update pipeline fragile (nhiều users report fail)
- MCP overhead chưa solve (120 processes)

**Strategy:** Quality over speed. Cautious release. Fix platform gaps (Windows) trước khi scale.

---

### Zeroclaw

**Strengths:**
- Security-first (sandbox policy, ACP auth, per-agent scoping)
- Architecture clean (3 XL PRs refactor major subsystems)
- Provider expansion aggressive (TrustedRouter, Gemini Interactions, Context.dev)

**Weaknesses:**
- Low issue count (3) → ít user feedback hoặc private testing
- Long review cycles (3 tháng #5718 OpenRouter image gen)
- No public roadmap

**Strategy:** Enterprise-grade security. Build trust boundaries tight trước deploy. Slow public, fast internal.

---

### QwenPaw

**Strengths:**
- Messaging vertical (WeChat/Line) → China/Asia market
- Background task PR #9207 (XL) → async workflows foundation
- MCP examples (ProveCart, Health Vietnam) → community-driven

**Weaknesses:**
- WeChat tight-loop (#9368 25 req/s) → production risk
- Memory "forgets" (#8882) → core promise broken
- exFAT bug (#9383) → platform testing gap

**Strategy:** Vertical deep (messaging), horizontal later. China-first, global second. Community contribute docs/examples.

---

### Niche tier (NanoBot/PicoClaw/NanoClaw)

**NanoBot:**
- UI polish only (animation, timing, lazy load)
- AgentHook deny capability request → policy enforcement gap
- Multilingual presets (Health Vietnam)

**PicoClaw:**
- Security sprint (3 PRs same day: PTY, cron, media)
- Internal discovery (issue #3494 no comments)
- Stale bug fixes (3 PRs 2 weeks no review)

**NanoClaw:**
- File descriptor hardening (#4063)
- Container automation (bot refresh image)
- Prompt injection (#411) 10 tháng ignore → doc debt

**Pattern:** Maintainer-driven. Low public engagement. Focus narrow (security hoặc UI). Slow burn.

---

## 6. 🌱 Mức độ trưởng thành cộng đồng

### Tier 1: Enterprise community (Hermes, OpenClaw)

**Indicators:**
- 15-23 comments/issue
- Video bug reports, reproduction steps
- Cross-reference issues (Desktop redesign tracker #163051)
- Multi-language users (Chinese complain English-only template)
- Production deployment pain (RPi OOM, iPad Pro freeze)

**Maturity:** Developers + end-users. Bug reports quality cao. Feature requests có use cases. Friction từ scale (not toy projects).

---

### Tier 2: Pro community (Zeroclaw, QwenPaw)

**Indicators:**
- 7-8 comments/issue
- Security-aware (prompt injection, policy bypass)
- Architecture discussions (MCP scoping, memory archival)
- Contribution offers (ProveCart example, Health Vietnam MCP)

**Maturity:** Mostly developers. Technical depth cao. Ít end-user complaints, nhiều design debate.

---

### Tier 3: Maintainer-driven (NanoBot, PicoClaw, NanoClaw)

**Indicators:**
- 0-3 comments/issue
- Issues từ internal discovery
- PRs từ 1-2 authors
- No roadmap discussion

**Maturity:** Pre-community. Private alpha hoặc corporate internal. Public activity = tip of iceberg.

---

### Community health signals

**Hermes:** Vocal users → product-market fit. Nhiều complaints → scale pains real.

**OpenClaw:** Patient users → trust maintainers. Waiting for release → not DIY fork.

**Zeroclaw:** Silent users → enterprise private deployments. Few issues không mean few users.

**QwenPaw:** Regional focus → China market có voice (WeChat critical). English-only template = barrier.

**Niche tier:** No external contributors. Single maintainer risk. Bus factor = 1.

---

## 7. 🔮 Tín hiệu xu hướng

### Short-term (Q1 2027)

**1. Security consolidation**
- PicoClaw 3 bypass fixes signal audit wave
- Zeroclaw sandbox policy canonical schema (#7821)
- NanoClaw file descriptor hardening
- **Prediction:** More CVEs disclosed. Ecosystem-wide security sprint.

**2. MCP server optimization**
- OpenClaw #72591 per-agent scoping demand
- NanoBot/QwenPaw keyless presets proliferate
- **Prediction:** MCP registry emerge. Shared server pools. Quota systems.

**3. Mobile app parity push**
- Hermes mobile no i18n, missing voice (#148341, #171167)
- OpenClaw Android nested chat bug (#200095)
- **Prediction:** Mobile catch-up phase. Voice features (Gemini Live/Grok) table stakes.

**4. Gateway stability focus**
- Hermes SIGKILL (#142254), SSH retry storm (#173773)
- OpenClaw status hang (#200351)
- Zeroclaw reload bugs (#13540)
- **Prediction:** Gateway rewrite discussions. gRPC hoặc HTTP/3 migration proposals.

---

### Medium-term (H1 2027)

**1. Real-time agent UX**
- Hermes live desktop copilot request (#170370)
- QwenPaw Skydive-inspired Computer Use (#9382)
- **Prediction:** Screen capture + voice guidance standard. Latency < 100ms threshold.

**2. Multi-agent orchestration**
- OpenClaw A2A dispatch (#200344)
- Zeroclaw per-agent ownership (#9746)
- **Prediction:** Agent-to-agent protocols standardize. Discovery, routing, quota enforcement built-in.

**3. Memory architecture redesign**
- QwenPaw reference-counted archival (#8882 "keeps forgetting")
- Hermes compression boundary (#88758)
- **Prediction:** Vector DB + graph hybrid. Semantic decay policies. Retrieval < 50ms.

**4. Platform convergence**
- Hermes/OpenClaw both 500 PRs, similar features
- **Prediction:** Fork hoặc merge discussions. API compatibility layers. User migration tools.

---

### Long-term (H2 2027+)

**1. Edge deployment**
- Hermes RPi struggle (#41354)
- NanoClaw hardened containers
- **Prediction:** WebAssembly agents. Cloudflare Workers-style edge. <10MB runtime.

**2. Regulatory compliance**
- Zeroclaw ACP auth, audit trails
- Security-first architecture common
- **Prediction:** SOC2/GDPR compliance built-in. Audit log retention 7 years default.

**3. Vertical specialization**
- QwenPaw WeChat/China
- Hermes enterprise desktop
- **Prediction:** Fork explosion. Healthcare agent (HIPAA), finance agent (PCI-DSS), education agent (FERPA).

**4. Developer tooling maturity**
- Context engine docs (#200712)
- Script-speed computer use (#112639)
- **Prediction:** Agent IDE. Visual workflow builder. One-click deploy. Observability dashboards standard.

---

## 🎓 Kết luận chiến lược

**Hermes Agent = iPhone của AI agents:**
- Market leader, ship fast, polish sau
- Full-stack vision (Desktop/Cloud/Mobile)
- Complexity tax cao (50+ P2 bugs)
- **Risk:** Stability debt → competitor đuổi kịp nếu không clean backlog

**OpenClaw = Android của AI agents:**
- Quality-first, cautious release
- Platform parity focus (Windows gaps)
- **Risk:** 0 release too long → momentum loss

**Zeroclaw = Enterprise Linux:**
- Security-first, long review cycles
- Architecture clean, trust boundaries tight
- **Risk:** Slow public adoption, miss consumer wave

**QwenPaw = WeChat Mini Program:**
- Vertical deep (messaging), China market
- Community-driven examples
- **Risk:** Regional lock-in, platform dependency (WeChat API)

**Niche tier = Specialized distros:**
- Maintainer-driven, narrow focus
- Low public engagement
- **Risk:** Bus factor = 1, sustainability question

---

**2026-12-21 snapshot:** Maintenance day, security fixes, no major releases. Hermes maintain lead nhưng pay complexity tax. Competitors learn, specialize, narrow focus. MCP ecosystem bùng nổ, security audit wave starting, real-time UX next frontier.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw - 2026-12-21

## 📊 Tóm tắt hôm nay

Không release mới. Dự án tập trung sửa bug UI, session state và tối ưu hiệu suất. Nhiều fix cho browser profile conflicts, Knowledge UI, permission timing, và Gateway lifecycle. Cộng đồng quan tâm: multi-agent MCP scoping (#72591), A2A dispatch failures (#200344), context window warnings.

## 🚀 Releases

Không có.

## 📈 Tiến độ dự án

### PRs quan trọng merged/sắp merge:

**UI & Session State:**
- #228534 - Fix streamed reply visibility, chat jump khi turn end
- #229165 - Accept restaged media on redelivery (fix media loss)
- #229166 - Rebuild tool inventory sau catalog refresh
- #229153 - Resume recurring automation khi tắt idle-only

**Browser & Multi-session:**
- #228597 - Isolate concurrent browser sessions trên 1 profile (prevent cross-session tab control)

**Remote Access Upgrade:**
- #228979 + #228982 - Upgrade OpenClaw ID v1→v2 không mất address (breaking change, P1)

**Performance & Logging:**
- #228910 - Avoid scanning unrelated logs khi ack trajectory exports
- #200439 / #229102 - Fix empty error object logging `{error={}}`

### Xu hướng:
- Security: remote access upgrade path an toàn
- Stability: session state bugs (media, tool inventory, automation timing)
- UX polish: scroll/focus bugs, visibility issues
- Performance: log scanning overhead

## 🔥 Điểm nổi bật cộng đồng

**Top issues theo bình luận:**

1. **#199617 (16 comments)** - Windows update fail verify Scheduled Task, `gateway-stop-unverified`
2. **#198050 (13 comments)** - Cron job recovered tool warning vẫn báo failed + repeat report
3. **#200610 (9 comments)** - Windows updater runtime path >260 chars, không xóa được bằng standard tools
4. **#199621 (9 comments)** - Switch "All owners" sidebar restore agent filter ngầm
5. **#72591 (8 comments, 👍1)** - **Feature request: per-agent MCP server scoping** - 12 agents × 10 servers = 120 processes, nhiều server không cần

**Vấn đề người dùng quan tâm:**
- MCP server spawning overhead (mỗi agent spawn tất cả servers)
- Windows path length limits block cleanup
- Silent failures (cron recovery warnings, gateway status hangs)
- Browser multi-session tab conflicts

## 🐛 Ổn định & Bugs

**Critical bugs đang fix:**

1. **Session State Loss:**
   - #229165 - Redelivered media bị reject (fix ready)
   - #200344 - A2A dispatch failures không suppress receipts
   - #131166 - Pending operator approvals reclaimed as stalled

2. **UI Bugs:**
   - #228088 → #228534 - Streamed replies disappear mid-answer
   - #200095 - Android "New chat" creates nested child (không pin được)
   - Knowledge date filters covered by suggestions

3. **Gateway/Update:**
   - #200261, #200556, #200547, #200404 - Multiple update failures (doctor-failed, package-install/backup)
   - #200351 - `gateway status` takes 16-22s Windows (tasklist.exe hang)

4. **Tool/Context:**
   - #199537 - Malformed tool call không continue nếu last tool returned error
   - #200712 - Context engine docs thiếu capture-only example
   - #200619 - `view_image` under Codex code mode return base64 text, không phải image

## 💡 Yêu cầu tính năng

**Feature requests chính:**

1. **#72591 - Per-agent MCP scoping** (8 comments, security review needed)
   - Cho phép chỉ định MCP servers cho từng agent
   - Giảm 120 processes → ~40 cho 12-agent setup

2. **#200344 - One-way A2A dispatch** (8 comments)
   - Suppress failure receipts cho A2A calls
   - Avoid infinite failure loops

3. **#199611 - Matrix auto-join by inviter** (4 comments)
   - `autoJoin` mode: join invite từ allowFrom người dùng
   - Thay vì `always` (join tất cả) hoặc `allowlist` (room IDs)

4. **#200753 - WhatsApp media batching** (3 comments)
   - Batch photos/voice/videos trong debounce window
   - Thay vì mỗi media = 1 turn riêng

5. **#200112 - Resumable bootstrap** (5 comments)
   - Bounded acceptance receipts
   - Rerunnable fresh install trên small hosts

## 👥 Phản hồi người dùng

**Trải nghiệm tích cực:**
- Context engine plugin system hoạt động, cần docs tốt hơn
- Browser control improvements (tab isolation)
- Knowledge UI polish (date filters, claim browsing)

**Pain points:**

1. **Windows users:**
   - Update paths >260 chars cannot delete
   - Scheduled Task verification fails randomly
   - `gateway status` hang 16-22s

2. **Multi-agent setups:**
   - MCP overhead (120 processes)
   - Tool inventory drift sau catalog refresh
   - Concurrent browser sessions conflict

3. **Mobile (Android):**
   - "New chat" tạo nested child → không pin được
   - Sidebar + button behavior inconsistent

4. **Cron/Automation:**
   - Recovery warnings không clear sau success
   - Idle-only không resume khi turn off

## 📋 Backlog & Roadmap

**Ưu tiên cao (P1-P2):**

1. **Remote Access v2 migration** (#228979, #228982) - Sắp merge
   - Upgrade OpenClaw ID không mất address
   - Browser-based setup không lưu recovery kit trên Gateway

2. **Session State Stability:**
   - Media redelivery fix (#229165)
   - Tool inventory drift (#229166)
   - Operator approval stalling (#131166)

3. **Windows Compatibility:**
   - Long path cleanup (#200610)
   - Update verification (#199617)
   - Gateway status performance (#200351)

**Medium term:**
- Per-agent MCP scoping (#72591) - needs product + security decision
- Context engine docs overhaul (#200712)
- Trajectory retention config (#222044) - PR open

**Low priority (P3):**
- UI polish (focus, scroll, visibility bugs)
- Test stability (timer counting, mock scoping)

**Chờ maintainer decision:**
- A2A dispatch modes (#200344)
- Matrix auto-join by inviter (#199611)
- WhatsApp media batching (#200753)

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot - 21/12/2026

## 🎯 Tóm tắt hôm nay

Ngày tập trung vào **polish WebUI**. Merge 4 PR fix giao diện (animation theme, composer jump, topic active time, lazy load timing). Có 2 issue duplicate về **AgentHook** cần quyền từ chối tool call. 1 PR feature **OpenRouter image gen API** từ 3 tháng trước vẫn đang review.

---

## 📦 Releases

Không có.

---

## 🚀 Tiến độ dự án

### PR merged ngày hôm nay

**4/6 PR merged** - tất cả bug fix UI ưu tiên P2:

- **#7479** ✅ Fix lazy load retry sớm, stabilize gallery + theme tests  
  CI pass 1688/1689 test. Gallery test chạy 5.17s thay vì 5s.

- **#7472** ✅ Animate Sunset + Paper theme, smooth Topics expansion  
  Sunset horizon giờ theo list xuống, panel expand mượt thay vì nhảy 1 frame.

- **#7480** ✅ Topic active kéo dài 8 tiếng sau user send  
  Trước đây topic biến mất sau 30 phút reply, giờ gateway renew sau mỗi user message.

- **#7481** ✅ Composer không jump khi first message tạo chat  
  Fast `attached` response hủy animation. Giờ lock composer position trong chat creation.

### PR đang open

- **#7482** 🟡 Fix theme background split pane  
  Trước có 2 sun trong Sunset, 2 shadow trong Paper khi split. Giờ workbench vẽ 1 background chung.

- **#5718** 🟡 **OpenRouter image gen** (mở từ 09/09)  
  OpenRouter có Images API rồi. PR thêm support qua `generate_image` tool. Đợi review 3+ tháng.

**Xu hướng**: Team focus **UX polish** - animation, timing, visual consistency. Code quality cao (test coverage, CI gating).

---

## 💬 Điểm nổi bật cộng đồng

**Duplicate issue #7477 + #7478**: User @West-support chạy nanobot như long-lived agent, nhiều conversation song song. Cần **policy per conversation** - một số cho phép tools tự do, một số chỉ chat, tools nhạy cảm (send message, change data) cần extra check.

Hiện tại `AgentHook` chỉ **observe**, không deny được. User muốn hook có quyền:
- Deny tool call **trước khi execute**
- Stop turn nếu policy fail

Issue đóng #7478, giữ #7477 open → team đang xem xét.

---

## 🐛 Ổn định & Bugs

Tất cả bug fix **UI/animation** P2 merged trong ngày:

✅ Composer jump first message  
✅ Topic expire sớm  
✅ Lazy load timing  
✅ Theme animation + split pane background  

CI stable 1688/1689 test pass. Không có bug critical.

---

## ✨ Yêu cầu tính năng

### #7483 - Health Vietnam keyless MCP preset

User @pluginmd đề xuất thêm **Health Vietnam MCP preset** vào `mcp_presets.json`. 

**Lý do**: 
- Repo đã có keyless `streamableHttp` presets (Firecrawl, Parallel Search, Exa, Microsoft Learn)
- Chưa có multilingual health tool nào
- Health Vietnam API cung cấp health info bằng tiếng Việt, không cần API key

**Impact**: Mở rộng coverage multilingual, đặc biệt thị trường châu Á.

---

## 👥 Phản hồi người dùng

User @West-support dùng nanobot production-like (long-lived agent). Pain point rõ ràng:

> "Policy differs per conversation: in some the agent may run tools freely, in others it may only answer"

Cần **per-conversation guardrails**, không chỉ global policy. Hook hiện tại thiếu **enforcement capability**.

---

## 📋 Backlog & Roadmap

Từ activity hôm nay:

**Short-term** (đang làm):
- Polish WebUI animation/timing (4 PR merged)
- OpenRouter image gen (#5718 - blocked ở review 3 tháng)

**Mid-term** (feature request mới):
- AgentHook deny capability (#7477 - architecture change)
- Multilingual MCP presets (#7483 - low-hanging fruit)

**Pattern**: Team ưu tiên **stability + polish** trước khi thêm feature lớn. PRs nhỏ merge nhanh, feature PR lớn review lâu.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo Zeroclaw 2026-12-21

## 1. Tóm tắt hôm nay

Zeroclaw xử lý 3 bug quan trọng (channel hot reload mất data dir, delegate tool model switch không hoạt động, Telegram thiếu context). Nhiều PR lớn gần hoàn thành: ACP cutover cho dashboard, security sandbox policy, voice cho OIDC, cron job control Slack previews.

## 2. Releases

Không có release mới.

## 3. Tiến độ dự án

**PR gần merge (cập nhật trong ngày):**

- #13542 [XS] - Fix channel hot reload mất resolved data directory, `Config` skip serde cho `data_dir`
- #13541 [S] - Delegate ẩn `model_switch` tool vì không xử lý được `ModelSwitchRequested` 
- #13499 [L] - Cron job control `unfurl_links`/`unfurl_media` cho từng Slack message
- #13502 [XS] - Test coverage cho memory search, document session_id folding
- #13528 [M] - Context.dev keyless web search backend
- #13531 [L] - Throng 0.6.0 shell verification (giảm false completion 17→3 trên 72 task)

**PR scope lớn đang review:**

- #12653 [XL] - ACP OIDC auth, principal scoping, reconnect replay cho dashboard
- #12654 [XL] - Gateway cutover `/ws/chat` → `/acp`, import legacy `gw_*` conversations
- #11301 [XL] - Durable rename recovery cho CLI/gateway/RPC, fix agent rename orphan state
- #9746 [XL] - Per-agent ownership scope cho session tools và discord_search
- #7821 [XL] - Canonical `SandboxPolicyConfig` schema với app-layer enforcement

**Xu hướng:**

- Security hardening tiếp tục: sandbox policy, per-agent scoping, DPoP routing (#13529 Gemini Interactions)
- ACP migration gần hoàn thành (dashboard transport switch)
- Provider expansion: TrustedRouter #12742, Gemini Interactions #13529, Context.dev #13528
- Cron và tool control tăng: unfurl control, SSH reuse #11869, run history CLI #11935

## 4. Điểm nổi bật cộng đồng

**Issue nổi bật:**

- #13540 - Channel hot reload bug S2 severity (mới tạo, fix nhanh trong #13542)
- #13539 - Delegate tool bug S1 workflow blocked (fix trong #13541)
- #12181 - Web document upload (Phase 2 Web slice, 6 comments, cần RuntimeIngress từ #12821)

**PR nhiều activity:**

- #12459 - Browser voice cho OIDC (blocked, need device-pairing-free flow)
- #11670 - Provider token count preservation (reasoning tokens, cost tracking)
- #10446 [XL] - Reject leaked tool-call envelopes (security risk, parser fix)

## 5. Ổn định & Bugs

**Bugs fix hôm nay:**

- Channel hot reload drop `data_dir` → empty `PathBuf` (#13540 → #13542)
- Delegate expose `model_switch` không apply được (#13539 → #13541)

**Bugs đang xử lý:**

- #10600 - Channel report success cho outbound send failed (nhiều path sai)
- #12197 - Telegram reply thiếu media caption và voice path context
- #10446 - Tool-call envelope leak vào prose (render thay vì reject, security risk)

**Stability issues:**

- #11301 - Agent rename orphan state khi commit config trước workspace/memory
- #13382 - Landlock sandbox báo available trên kernel không implement

## 6. Yêu cầu tính năng

**Mới/đang xây:**

- #12181 - Web managed document upload (attachments under `<data_dir>`, FileId ref)
- #10698 - Guided cron schedule editor (5 field validation, human readable)
- #11935 - CLI `zeroclaw cron runs` read retained output
- #13537 - Scheduled dispatch jitter (placement exception proposal)

**Provider/tool expansion:**

- #12742 - TrustedRouter provider (TEE routing, 600+ models)
- #13529 - Gemini Interactions API + per-user quota DPoP
- #12844 - Codex backend cho web search (opt-in OpenAI)
- #13528 - Context.dev keyless search

**Security/access control:**

- #11286 - Bind pairing tokens to roster users (user-scoped auth)
- #9420 - Anthropic OAuth profiles (stored credentials)

## 7. Phản hồi người dùng

**Pain points từ issues:**

- Delegate không xử lý được model switch request → workflow blocked
- Channel reload reset config fields → lose runtime state
- Telegram reply thiếu context cho voice/media
- Cron output chỉ có trên UI, CLI không đọc được

**Improvement requests:**

- Web document upload cho dashboard chat
- Guided cron editor thay textbox raw
- Voice support cho OIDC sessions (blocked device pairing)

## 8. Backlog & Roadmap

**Near-term (PRs gần merge):**

1. ACP cutover hoàn tất (#12653 + #12654) - dashboard migration
2. Security hardening merge: sandbox policy #7821, per-agent scope #9746
3. Provider expansion: TrustedRouter, Gemini Interactions, Context.dev
4. Cron control: Slack unfurl, CLI run history

**Long-term (parking lot/blocked):**

- #10698 - Guided cron editor (parking lot)
- #12459 - OIDC voice (blocked device pairing architecture)
- #11879 - Goal V1 configuration (2/12 proposals, dormant config ready)

**Architecture focus:**

- Agent ownership scoping đang được enforce toàn bộ stack
- Security policy model đang consolidate (sandbox, pairing, secrets)
- Channel migration `/ws/chat` → `/acp` với OIDC auth
- Runtime verification tăng (Throng 0.6.0, shell safety)

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 21/12/2026

## 1. Tóm tắt hôm nay

Ngày tập trung vá lỗ hổng bảo mật. 3 PR security-critical đóng các bypass: PTY session không kiểm tra ownership (remote channel truy cập session nội bộ), cron tool chấp nhận `command_confirm` từ model bỏ qua policy, media store mất tham chiếu khi gateway reload. Issue #3494 đã đóng, nhưng các fix chưa merge.

## 2. Releases

Không có release.

## 3. Tiến độ dự án

**Security fixes (3 PR, tất cả từ @barry31-dev, 20/12):**

- **#3505** - PTY session bypass: session background không lưu channel/chat context → remote channel list và write vào session nội bộ, bỏ qua `allowRemote` và `guardCommand`. Fix: ghi ownership khi tạo session, kiểm tra khi thao tác.
- **#3504** - Cron policy bypass: model gửi `command_confirm=true` override `tools.cron.allow_command=false` → schedule command execution khi tool bị tắt. Fix: `allow_command` thành hard gate, không nhận confirm từ model.
- **#3503** - Media store leak: gateway reload tạo `FileMediaStore` mới, channel giữ store cũ → reference không resolve được, file không cleanup. Fix: share store singleton qua reload, chỉ stop cleaner cũ.

**Bug fixes đang stale (3 PR, chưa merge từ 2-12/12):**

- **#3491** - Concurrent write collision: 2 goroutine cùng timestamp → temp file conflict. Fix: UUID trong tên file thay vì chỉ timestamp.
- **#3490** - Skill description truncation: đếm byte thay vì rune → cut giữa UTF-8 character, skill mất khỏi list khi description 342 ký tự tiếng Trung. Fix: đếm rune, cắt đúng 1024 ký tự.
- **#3483** - DuckDuckGo snippet misalignment: result không có snippet → snippet của result sau hiển thị cho result trước. Fix: giữ snippet với result, không tách list.

**Xu hướng:** Maintainer ưu tiên security regression trước UX bug. 3 PR security merged cùng ngày, 3 PR bug không động từ tuần trước.

## 4. Điểm nổi bật cộng đồng

Issue #3494 không có comment/reaction nhưng sinh 3 PR cùng ngày → internal discovery hoặc private report. Không có discussion công khai. 3 PR stale không có review/comment → thiếu reviewer hoặc chờ release window.

## 5. Ổn định & Bugs

**Critical:**
- PTY session bypass cho phép remote channel thực thi command bỏ qua policy
- Cron tool chạy command khi đã disable
- Media store leak sau reload

**Medium:**
- Concurrent write race trên macOS
- UTF-8 handling sai cắt skill description
- Search result snippet ghép sai

Tất cả có fix, chưa release. Project thiếu gate test cho security boundary (remote policy, command guard).

## 6. Yêu cầu tính năng

Không có feature request. Tất cả PR là bug/security fix.

## 7. Phản hồi người dùng

Không có feedback công khai. Issue #3494 tìm ra lỗ hổng nhưng không có reproduction case hoặc impact report từ user thật. Các stale PR không có "this broke my workflow" signal.

## 8. Backlog & Roadmap

Không có roadmap công khai. Backlog hiện tại:
- Merge 3 security fix → release
- Review 3 stale bug fix
- Thêm integration test cho tool policy enforcement (không có PR nhưng cần thiết dựa trên pattern lỗi)

**Next:** Chờ maintainer merge security batch và tag release.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 2026-12-21

## 1. Tóm tắt hôm nay

Ngày bình yên: một PR merge (fix bảo mật file descriptor), hai PR mới (nâng cấp image hardened và skill MCP mới), issue cũ về prompt injection vẫn mở. Không có release, không có drama.

## 2. Releases

Không có.

## 3. Tiến độ dự án

### PR đã merge
- **#4063** (đóng 20/12): Fix bảo mật - mở directory bằng descriptor thay vì path
  - Scope: session, skill, run-log directories
  - Tác động: giảm TOCTOU race condition, hardening file access
  - Vùng ảnh hưởng: core, containers, security, CLI

### PR mới chờ review
- **#4715**: Image refresh tự động - v2026.11.0-20261220T1830
  - Bot tự động, chỉ update SHA container image
  - Hardened image mới cho agent

- **#4714**: Skill `/add-spork-tool` - remote MCP sandbox
  - Mô hình như `/add-tavily-tool`
  - Keyless access, 10 free credits/tuần
  - Upgrade path qua OneCLI vault

**Xu hướng**: Tích hợp MCP ecosystem, tự động hóa container security, bot maintain image stability.

## 4. Điểm nổi bật cộng đồng

Yên tĩnh. Issue #411 có 3 comment nhưng không hoạt động hôm nay. PR mới chưa có interaction.

## 5. Ổn định & Bugs

### Đã fix
- **File descriptor leak/race condition** (#4063): Code cũ mở directory nhiều lần, giờ dùng anchored descriptor. Giảm surface attack, tăng reliability.

### Còn mở
- **Indirect prompt injection** (#411 - mở từ 23/02): 
  - Nanoclaw dễ bị nhiễm prompt qua untrusted data
  - Tagged `good first issue`, `priority/medium`
  - Yêu cầu: thêm warning vào docs + security consideration
  - Chưa ai nhận, 10 tháng không giải quyết

## 6. Yêu cầu tính năng

**#4714 - Spork MCP integration**: Cho phép agent access remote sandbox tool qua MCP protocol. Free tier + upgrade path. Mở rộng tool ecosystem không cần host local.

## 7. Phản hồi người dùng

Không có feedback mới trong 24h. Issue #411 từ security researcher (@wunderwuzzi23) chỉ ra lỗ hổng prompt injection nhưng không có phản ứng gấp từ team.

## 8. Backlog & Roadmap

**Priority item**: 
- Issue #411 cần close - security doc thiếu, low-hanging fruit (good first issue)
- MCP skill ecosystem đang mở rộng (Spork sau Tavily)
- Container hardening workflow đã tự động (bot refresh image)

**Gap**: Prompt injection warning vẫn không có trong docs sau 10 tháng. Medium priority nhưng bỏ lơ lâu.

---

**Insight**: Dự án ổn định, automation tốt (bot image, descriptor safety), nhưng documentation debt tích tụ. Security awareness gap: fix code nhanh (#4063 merged), fix docs chậm (#411 stale).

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

# Báo cáo QwenPaw 2026-12-21

## 🔥 Tóm tắt hôm nay

Không có release mới. Tập trung sửa bugs hệ thống: Console model picker flicker, background task không persist, session isolation trên exFAT. 13 PRs đang xử lý, chủ yếu fix lỗi. 16 issues mở, 3 đóng.

## 📦 Releases

Không có.

## 🚀 Tiến độ dự án

### PRs quan trọng (đang review):

**#9207** [Under Review, XXXL] - Background task lifecycle hoàn chỉnh
- Vấn đề: Task chỉ ở memory, mất khi restart, không notify chat khi xong
- Fix: Persist tasks, thêm ownership/lifecycle/cancellation/artifacts, push completion về chat
- Impact lớn: core infrastructure cho async workflows

**#9394** [XL] - Share Platform account giữa Console và Community
- Hiện tại phải login 2 lần (Console và Community riêng biệt)
- Reuse session từ Console cho Community login

**#9393** [L] - Hosted Console login không cần Relay
- Route qua Platform session thay vì khởi Relay enrollment
- Block Relay trong sandbox environments

**#9392** [XS] - Fix model picker flicker (#9378, #9331)
- Picker liên tục thay options bằng loading indicator
- Mỗi catalog response trigger fetch mới → loop
- Giải pháp: Handler chỉ depend vào picker mode, stabilize callbacks

**#9383** [S] - SQLite init safe trên exFAT
- exFAT thay đổi inode sau first write → `SQLITE_READONLY_DBMOVED`
- Catalog creation và WAL switch fail
- Fix: Safe initialization sequence cho volumes không stable inode

**#9386** [M] - Background fork preserve responses khi cancel
- Fork registers worktree trước POST child task
- 409 response vẫn để pending entry, cancel DROP response dù request success
- Fix: Keep rejected 409 visible, replay completion vào đúng chat

**#9389** [S] - Blocked conversations inherit agent default (#9377)
- Saved model không còn usable (provider disabled/removed)
- Chat bị pin vào invalid model, khó recover trên IM channels
- Thêm `/model inherit` command reset về agent default

**#9388** [S] - Mission workers isolated, merge trước verify (#9359)
- Workers gửi về source checkout để switch branch dù đã có worktree
- Commit command thiếu new files
- Fix: Workers dùng relative paths trên assigned fork, include new files

**#9387** [S] - Reject non-string batch tasks trước dispatch (#8789)
- Validation check string repr, nhưng dispatch gửi original value
- Bad task fail sau khi valid sibling đã start
- Fix: Require all tasks là non-empty string trước dispatch

**#9381** [S] - Preserve special chars trong attachment paths (#9289)
- File có `#`, `?`, `%20` trong parent dir → 404 preview hoặc sai path gửi agent
- Lỗi khi convert upload response paths thành URLs
- Fix: Proper encoding cho file paths

**#9380** [XS] - Clarify pip prerequisite cho source installs (#9379)
- Source install fail nếu pip < 26.2.2
- Plugin installer bootstrap old pip qua `ensurepip` rồi reject nó
- Fix: Document `pip>=26.2.2`, error message có upgrade command

**#8804** [L] - Lazy import speed up first reply
- Khởi động → chat reply đầu tiên chậm
- Import Anthropic/Gemini/Playwright khi dùng thay vì upfront
- OpenAI-compatible text chat khởi nhanh hơn

### Issues nổi bật:

**#8882** [Design] - Reference-counted archival cho long-term memory
- README hứa "Never forgets" nhưng user report agent "keeps forgetting"
- Distilled entries không có TTL, reference tracking, decay
- Stale entries pile up, fresh entries bị compress out
- Đề xuất: Reference-counted archival system với staged decay

**#8710** [Feature] - Per-conversation session binding cho messaging channels
- WeChat: 1 transport identity = 1 conversation permanent
- Không thể mở conversation thứ 2, quay lại old conversation, `/new` không rotate session
- Đề xuất: `/chats` list, `/switch <id>`, `/new` thực sự tạo session mới

**#9368** [Bug] - WeChat plugin 0.1.2 getupdates errcode=-14 tight-loop
- Session timeout → poll loop ~25 req/s per instance
- Flood logs, không trigger QR re-auth
- 2 agents share cùng account → 1 cái timeout cả 2 bị ảnh hưởng

**#9382** [Feature] - Skydive-inspired real-time Computer Use
- Đề xuất: Incremental actions, continuous screen capture với keyframe selection
- Immediate user steering, on-screen annotations, streamed voice guidance
- Cross-platform Windows/macOS/Linux

**#9391** [Docs] - ProveCart transaction-conformity example
- Maintainer muốn contribute shopping/booking workflow example
- Combine QwenPaw skill import + remote MCP setup
- Short, opt-in, focused example

**#9385** [Docs] - Zero-auth Remote MCP example
- Thêm live MCP example (như Health Vietnam) thay placeholder `api.example.com`
- User có thể verify Settings→MCP JSON Import không cần provision API key

## 📊 Điểm nổi bật cộng đồng

**#9378**, **#9331** - Console model picker flicker phổ biến (2 reports, 1👍)
- Video demo: list options liên tục flash
- Ảnh hưởng UX trực tiếp, blocker cho memory config

**#9368** - WeChat tight-loop nghiêm trọng (1👍)
- 25 req/s flood, affects shared accounts
- Production impact

**#9377** - Stale model override bricks conversation
- Hard to recover, đặc biệt trên IM channels
- 4 comments discussion

## 🐛 Ổn định & Bugs

### Đã fix (PRs merged/closed):
- **#9206** Background task records lost → **#9207** PR
- **#8745** PawApp mobile issues (session isolation UI, send error, keyboard overlap) → closed
- **#9376** Decision model compaction không drop → closed (ReMe phrasing issue)

### Đang fix (PRs open):
- Model picker flicker (#9392)
- exFAT SQLite init (#9383)
- Background fork cancellation (#9386)
- Blocked model inheritance (#9389)
- Mission worker isolation (#9388)
- Batch task validation (#9387)
- Attachment path encoding (#9381)
- WeChat tight-loop (#9368 - chưa có PR)

### Rủi ro cao:
- WeChat plugin production downtime (#9368)
- Background tasks mất data khi restart (đang fix #9207)
- Console blocked conversations khó recover (#9377, fix #9389)

## ✨ Yêu cầu tính năng

**High demand:**
- **#8882** Reference-counted memory archival (7 comments) - giải quyết "forgets" issue
- **#8710** Per-conversation session binding (2 comments) - critical cho messaging channels
- **#9382** Real-time Computer Use - ambitious, Skydive-inspired

**Community contributions:**
- **#9391** ProveCart transaction example (documentation)
- **#9385** Zero-auth MCP example (documentation)

**Infrastructure:**
- **#9394** Platform account session sharing - reduce login friction
- **#9393** Hosted Console without Relay - simplify managed deployments

## 💬 Phản hồi người dùng

**Pain points rõ ràng:**
1. Console model picker unusable (flicker) → immediate fix PR #9392
2. Messaging channels rigid (1 session per transport ID forever) → feature request #8710
3. WeChat plugin production issues → needs urgent attention
4. Memory system "forgets" → design discussion #8882

**Positive signals:**
- Community willing contribute examples (ProveCart, Health Vietnam MCP)
- Detailed bug reports với videos/repro steps
- First-time contributors active (#9393, #9383, #9380)

**Usability issues:**
- Chinese speakers complain về English-only issue template (#9378)
- Mobile app session isolation misleading UI (#8745)
- Attachment paths fragile với special chars (#9289)

## 📋 Backlog & Roadmap

**Immediate (đang PR review):**
- Background task infrastructure (#9207) - foundational
- Model picker fixes (#9392) - UX blocker
- File system compatibility (#9383) - stability

**Short-term (issues open, no PR):**
- WeChat plugin stability (#9368)
- Memory archival design (#8882)

**Medium-term (design discussions):**
- Multi-conversation support (#8710)
- Real-time Computer Use (#9382)

**Documentation:**
- MCP examples (#9391, #9385)
- pip prerequisite clarity (#9380)

**Closed/Won't fix:**
- Mobile app issues (#8745) - addressed elsewhere
- Decision compaction false positive (#9376) - ReMe upstream issue

---

**Nhận xét tổng thể:** Maintenance phase với focus bug fixes. Background task PR #9207 là infrastructure change lớn nhất. Community engagement tốt (bug reports chi tiết, contribution offers). WeChat plugin cần attention gấp. Memory system cần rethink architecture (#8882).

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*