# Bản tin Hệ sinh thái Hermes Agent 2026-12-18

> Issues: 112 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-18 02:00 UTC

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

# Báo cáo Hermes Agent ngày 2026-12-18

## 1. Tóm tắt hôm nay

Hermes Agent phát hành canary v1.0.6, tập trung hardening bảo mật OAuth/token + durability của managed workers. 15+ PRs merged/opened xử lý session-state corruption, quota errors, và cross-platform bugs Desktop.

---

## 2. Releases

### canary.20261217T064500Z-v1.0.6
Release canary build mới. Không có release notes chi tiết, build tự động từ main branch. Desktop builds cho macOS ARM64 + Windows x64 available.

---

## 3. Tiến độ dự án

**Hot PRs (vừa merged/đang review):**

**Security + Auth hardening:**
- #172070: MCP OAuth tokens giờ tie với server URL, không dùng lại token cũ khi đổi endpoint
- #172223: Delegation không gửi API key của parent lên unrelated custom base_url
- #172167: Dashboard health probe không copy Bearer token sang redirect origins
- #172097: Installers bỏ repo URLs khỏi logs

**Managed-worker durability (HACORE-896/897 cluster):**
- #172048: Tool results persist ngay khi complete, không đợi batch
- #171554: Detached managed workers survive gateway restart với pending-save reconciliation
- #172049: Paused queues stay paused across restarts; reserve child report capacity trước khi launch
- #172047: Durable tool-dispatch evidence ghi trước mỗi handler
- #170799: Keep failure report khi manual dispatch refused
- #170784: Rejected delegations stay rejected on replay
- #170779: Register toàn bộ split trước khi start bất kỳ child nào

**Desktop UX fixes:**
- #171918: Handle localStorage quota errors, evict stale pendingSubmissions
- #172211: Cho phép branch session từ last completed turn (đã merge)
- #172216: File edits match text khác nhau chỉ ở Unicode normalization
- #166968: Relative file links route tới preview, bỏ "[blocked]" suffix (đã merge)
- #172221: Drag-reorder custom agent sections trong sidebar

**Provider/model:**
- #130154: MoA async aggregator streams work với sync consumers (đã merge)

**Infra:**
- #161934: BYO OpenTelemetry collector export với privacy fence
- #172094: **Hermes Light** — remote-only Desktop build, không bundle local runtime

---

## 4. Điểm nổi bật cộng đồng

**Top issues theo bình luận:**

1. **#64231 (33 comments)**: Lifecycle-event catalog + hook taxonomy — triage pending observer-hook PR cluster. Quyết định architecture lớn, nhiều stakeholders.

2. **#4335 (22 comments, 7👍)**: Cross-platform session context sharing (CLI ↔ Telegram). Gateway architecture isolated sessions, user muốn unified memory.

3. **#163051 (19 comments, 4👍)**: Desktop redesign tracker — bugs/UX regressions sau #152168. Active triage, nhiều row đã resolved.

4. **#152798 (19 comments, 4👍)**: Unpinned sessions re-pin khi client khác start. Stale local pin list push lên server.

5. **#171166 (8 comments, 2👍)**: Android voice message arrives như file attachment, không qua STT.

**Trending topics:**
- Desktop redesign stability (nhiều UX bugs post-launch)
- Multi-client session sync issues (pins, drafts, context)
- Voice/STT/TTS edge cases (mobile, desktop)
- MCP + OAuth + delegation security boundaries

---

## 5. Ổn định & Bugs

**Critical/P1:**
- #150588: Worker prune transcript fails `invalid_params`/`outbox_full`, ending card

**High-priority (P2) đang fix:**
- #171916 → PR #171918: `QuotaExceededError` aborts prompt send
- #148860: Desktop right column layout bug trên new chat
- #156888: Windows Desktop recurrent 2–4s main-process stalls
- #163340: Remote gateway refuses local Windows cwd với `invalid_params`
- #158390: iOS Live Activity không nhận relay /activity reports
- #143657: macOS headless gateway abort vì launchctl returns 125
- #152506: MCP circuit breaker rejects never-tried different-args calls
- #172074: Background-process heartbeats không wake idle Desktop session (Windows)

**Medium bugs (P3):**
- #164657: Code block không render khi lines start với `- `
- #148859: Dollar sign trong inline code span render với literal backslash
- #165406: Desktop voice conversation gửi turns nobody spoke (silence/reply audio)
- #170785: Skills Guard false-positive trên Google `chrome-extensions` skill

**Root causes:**
- LocalStorage quota exhaustion (Desktop/Webapp)
- Unicode normalization mismatches (file edits)
- Cross-process session-state sync gaps (pins, drafts)
- Circuit-breaker/retry logic overly aggressive
- Windows-specific IPC/process management edge cases

---

## 6. Yêu cầu tính năng

**Hot requests:**

**Voice + real-time:**
- #126292 (5 comments): Native Android/iOS apps — location consent, real-time voice, push notifications
- #150255 (5 comments): GPT-Live voice chat với ChatGPT subscription, không chỉ API key
- #170370 (5 comments, 1👍): Live desktop copilot (voice + real-time screen), Skydive-style

**Cross-platform context:**
- #4335 (22 comments, 7👍): Session context sharing CLI ↔ Telegram/Discord

**Agent/memory/hooks:**
- #101910 (6 comments, 1👍): Universal continuation-capable `before_final` hook cho retrieval/policy gates
- #163929 (3 comments): Pass explicit `turn_origin` to memory providers

**Desktop/UX:**
- #170991 (3 comments, đã closed → merged): Setting tắt composer history ghost-text
- #169882 (2 comments): Tell agent which app user đang dùng (mobile/Webapp/Desktop)
- #172130 (2 comments, đã closed): Voice progress asides off switch

**Security/config:**
- #164768 (2 comments): `hermes -z` auto-approves dangerous commands bất chấp `approvals.mode: manual`

---

## 7. Phản hồi người dùng

**Pain points:**

1. **Multi-client sync chaos**: Pins, drafts, session state không consistent. Users dùng CLI + Desktop + mobile, state bị overwrite hoặc stale.

2. **Desktop redesign regressions**: Layout bugs, settings không persist, composer placeholders English-only. #163051 tracker có 19 comments.

3. **Voice edge cases**: Mobile voice messages không qua STT (#171166), desktop gửi phantom turns (#165406), progress asides annoying (#172130).

4. **Self-hosted friction**: 
   - #171399: Android mobile app rejects mọi self-hosted address
   - #143657: macOS headless fails vì service manager detection
   - #164768: One-shot `-z` bypasses approval config

5. **LocalStorage quota**: #171916 — users với large session history hit quota, prompt send aborts.

**Positive signals:**
- Community contributing plugins: #172226 (pr-queue-check), #171938 (Knowz memory)
- Security hardening được merge nhanh (OAuth, token leakage fixes)
- Managed-worker durability cluster showing maturity

---

## 8. Backlog & Roadmap

**Infra tracks:**
- **Hermes Light** (#172094): Remote-only Desktop client, no local runtime bundle
- **BYO OTel** (#161934): Customer-controlled telemetry export
- **Detached workers** (#171554): Linux-only opt-in, gateway restart durability

**Agent/memory evolution:**
- Universal `before_final` hook (#101910)
- Cross-platform session context (#4335)
- `turn_origin` for memory providers (#163929)

**Platform expansion:**
- Native mobile apps (Android/iOS) với location/voice (#126292)
- GPT-Live với ChatGPT subscription (#150255)
- Live desktop copilot mode (#170370)

**Cleanup/hardening:**
- Lifecycle-event catalog (#64231) — quyết định lớn, affects plugin ecosystem
- Kanban rate-limit requeue strategy (#127495) — respect provider reset time
- MCP circuit breaker logic (#152506)

**Notable decisions pending:**
- #64231: Hook taxonomy (33 comments, nhiều stakeholders)
- #4335: Cross-platform session sharing architecture
- #101910: `before_final` hook design

---

**Tổng kết**: Build vững về durability + security, nhưng Desktop redesign còn nhiều UX debt. Voice/mobile experience cần attention. Community plugin ecosystem growing.

---

## So sánh hệ sinh thái chéo

# 📊 Báo cáo so sánh hệ sinh thái AI Agent - 2026-12-18

## 1. Tổng quan hệ sinh thái

**9 dự án, 3 phân khúc rõ rệt:**

**Tier 1 - Mature Enterprise (Hermes, OpenClaw, QwenPaw):**
- 100+ issues, 500+ PRs
- Release cadence đều, canary/beta/stable
- Security hardening active
- Multi-platform (desktop/mobile/CLI)

**Tier 2 - Active Development (NanoBot, ZeroClaw, NanoClaw):**
- 10-50 issues, 10-50 PRs
- Refactoring lớn, stability sprint
- Beta-stage, chưa 1.0
- Community nhỏ nhưng engaged

**Tier 3 - Stalled/Security Crisis (PicoClaw, NullClaw, IronClaw):**
- <5 issues, 0 PR hoạt động
- 3 security bugs nghiêm trọng mỗi dự án (cùng auditor @Tardfyou)
- Maintainer không respond 4+ ngày
- **Red flag: abandoned or unmaintained**

---

## 2. Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Hoạt động 24h | Community | Trạng thái |
|-------|--------|-----|----------|---------------|-----------|-----------|
| **Hermes Agent** | 112 | 500 | 1 (canary) | 15+ PR merged/opened | ⭐⭐⭐⭐⭐ Cao (33 comments top issue) | 🟢 Active |
| **OpenClaw** | 95 | 500 | 2 (beta+stable) | 2 release, PRs chờ author | ⭐⭐⭐⭐ Trung bình-Cao | 🟢 Active |
| **QwenPaw** | 23 | 31 | 0 | Nhiều PR review, bugs critical | ⭐⭐⭐ Trung bình | 🟡 Stability crisis |
| **NanoBot** | 12 | 38 | 0 | 29 PR merged 1 ngày (sprint) | ⭐⭐ Thấp | 🟢 Active refactor |
| **ZeroClaw** | 3 | 50 | 0 | Nhiều PR polish/tools | ⭐⭐ Thấp | 🟢 Active |
| **NanoClaw** | 5 | 7 | 0 | Bug fixes lifecycle | ⭐ Rất thấp | 🟡 Stabilizing |
| **PicoClaw** | 3 | 1 | 0 | 0 (security audit stale) | ⭐ Rất thấp | 🔴 Stalled |
| **NullClaw** | 3 | 0 | 0 | 0 (security audit stale) | ⭐ Rất thấp | 🔴 Stalled |
| **IronClaw** | 3 | 0 | 0 | 0 (security audit stale) | ⭐ Rất thấp | 🔴 Stalled |

---

## 3. Vị thế Hermes Agent

### **Lãnh đạo về infrastructure maturity:**

✅ **Điểm mạnh:**
- **Security-first**: 5 PR OAuth/token hardening merged trong 1 ngày (#172070, #172223, #172167, #172097, #172048)
- **Durability engineering**: HACORE-896/897 cluster - managed workers survive gateway restart, durable tool dispatch
- **Multi-platform polish**: Desktop redesign đã ship (#152168), bugs được fix liên tục
- **Provider ecosystem**: MCP OAuth, delegation boundary, ChatGPT subscription support
- **Community scale**: Top issue 33 comments, nhiều stakeholders quan tâm architecture decisions (#64231)

⚠️ **Pain points:**
- **Desktop redesign debt**: #163051 tracker 19 comments, nhiều UX regressions
- **Multi-client sync chaos**: Pins/drafts/session state inconsistent CLI ↔ Desktop ↔ Mobile
- **Voice edge cases**: Mobile voice messages không qua STT, phantom turns, progress asides annoying
- **Self-hosted friction**: Android reject self-hosted addresses, macOS headless fails

### **So với competitors:**

**vs OpenClaw:**
- Hermes ship features nhanh hơn (15+ PR/ngày vs OpenClaw chờ author)
- OpenClaw có stable release docs (docs.openclaw.ai), Hermes chưa formalize docs
- Hermes focus security hardening, OpenClaw focus session-state correctness

**vs QwenPaw:**
- Hermes không có context explosion bug (QwenPaw CJK token đếm sai 5-7×)
- QwenPaw có pluggable storage architecture (#9154), Hermes chưa thấy extensibility layer
- Hermes UI/UX polish hơn (QwenPaw bị phàn nàn #8817 "UI tệ nhất")

**vs NanoBot/ZeroClaw:**
- Scale lớn hơn (500 PR vs 38/50), nhưng move chậm hơn (NanoBot merge 29 PR/ngày sprint)
- Hermes có managed workers, Tier 2 chưa có orchestration layer

---

## 4. Hướng kỹ thuật chung

### **Convergence trends:**

**🔐 Security hardening (5/9 dự án):**
- **Hermes**: OAuth token scope, delegation boundaries, installer log sanitization
- **PicoClaw/NullClaw/IronClaw**: Security audit phát hiện hook bypass, PTY access control, shell escape (nhưng không fix)
- **OpenClaw**: Tool limit bypass (#226329), session forks security

**🧠 Memory architecture:**
- **NanoBot**: Hindsight integration proposal (#7432) - long-term memory với embedding
- **QwenPaw**: Plugin memory system request (#4439)
- **ZeroClaw**: Session prompting/messaging (#12258-9)
- **Hermes**: Universal `before_final` hook (#101910), cross-platform context (#4335)

**📱 Multi-platform expansion:**
- **Hermes**: Desktop (shipped), mobile (iOS Live Activity issues), voice (real-time requests)
- **OpenClaw**: Phone call routing (#212013), Control UI improvements
- **QwenPaw**: Mobile app rejected (#7976), community-driven efforts
- **NanoBot**: Desktop app prep (#7367, #7387)

**🔧 MCP ecosystem:**
- **Hermes**: MCP OAuth (#172070), circuit breaker issues (#152506)
- **OpenClaw**: MCP `get_reply` report broken (#226361)
- **QwenPaw**: MCP timeout permanent disable (#9310)
- **NanoBot**: MCP `tool_search` params fix (#7426)

**⚙️ Managed workers/background tasks:**
- **Hermes**: Detached workers survive restart (#171554), durable tool dispatch
- **OpenClaw**: Yielded commands persistence (#214626 Phase 2)
- **QwenPaw**: Background task lifecycle (#9207 XXXL)
- **NanoClaw**: Task lifecycle tracking fixes (#4700)

---

## 5. Điểm khác biệt

### **Architecture philosophy:**

**Hermes - Enterprise durability:**
- Gateway-centric, managed workers, restart-safe
- Security boundaries (OAuth scope, delegation, token leakage)
- Multi-client sync issues → phức tạp distribution

**OpenClaw - Session correctness:**
- PostgreSQL trajectory runtime events (nhưng có bug SUM() return text → data loss #226309)
- Matrix thread separation, approval reclaim logic
- Stable release cycle (beta → stable), formal docs

**QwenPaw - Extensibility:**
- Pluggable storage (#9154), harness switching (#9165)
- Plugin theme API (#8787)
- Nhưng: stability crisis (context explosion, MCP fail, UI/UX tệ)

**NanoBot - Rapid iteration:**
- 29 PR merged/ngày sprint mode
- Maintainer @chengyongru dominant (25/29 PR) → SPOF risk
- Desktop app prep aggressive

**ZeroClaw - Feature breadth:**
- Webapp channel (4 PR liên tục MVP → PWA), Nostr DM, WeChat
- Gemini native tool calling, thinking, prompt caching
- SearchApi, session prompting async

**Tier 3 - Security debt unpaid:**
- PicoClaw/NullClaw/IronClaw cùng pattern bugs:
  - Hook bypass khi interceptor fail
  - PTY/approval authorization skip
  - Shell escape, model control execution policy
- Maintainer không active → **không dùng production**

---

## 6. Mức độ trưởng thành cộng đồng

### **Tier 1 - Mature:**

**Hermes (5/5):**
- Architecture decisions có nhiều stakeholders (33 comments #64231)
- Cross-platform users (CLI, Desktop, Telegram) báo sync issues
- Plugin ecosystem growing (pr-queue-check, Knowz memory)
- Self-hosted community vocal (Android reject, macOS headless fail)

**OpenClaw (4/5):**
- 44 contributors stable release, 104 PRs
- Community triage active (16 comments Matrix duplicate #196802)
- Update UX feedback chi tiết (Git-to-npm migration)

**QwenPaw (3/5):**
- Context explosion report kỹ thuật (3.49M tokens, 68 fail requests)
- Regional needs (Vietnam Zalo Bot, SiliconFlow)
- UI/UX phàn nàn thẳng (#8817 "tệ nhất competitors")

### **Tier 2 - Growing:**

**NanoBot (3/5):**
- Bug reports quality cao (repro steps, edge cases)
- Feature requests có use case cụ thể
- Nhưng: external contributions ít, maintainer SPOF

**ZeroClaw (2/5):**
- Developer-focused (Gemini parser fix S1 priority)
- Webapp channel được ưu tiên (4 PR @nicois)
- Community nhỏ, interaction thấp

**NanoClaw (2/5):**
- Self-hosted use case rõ (Raspberry Pi, Docker, systemd)
- Cost-sensitive ($78 Tavily bill report)
- Community rất nhỏ

### **Tier 3 - Absent:**

**PicoClaw/NullClaw/IronClaw (0/5):**
- Security auditor duy nhất (@Tardfyou)
- 0 upvote, 0 comment issues
- Maintainer không respond → abandoned signals

---

## 7. Tín hiệu xu hướng

### **🚀 Accelerating:**

**1. Security as infrastructure (không phải afterthought):**
- Hermes ship OAuth scope, token boundaries liên tục
- Tier 3 audit phát hiện bypass bugs → industry-wide awareness tăng
- **Prediction**: Security audit sẽ thành standard gate trước release

**2. Memory architecture evolution:**
- File-based (NanoBot) → embedding + DB (Hindsight proposal)
- Cross-platform context sync (#4335 Hermes 22 comments)
- **Prediction**: Federated memory protocols xuất hiện (ví dụ: session context federation standard)

**3. Desktop app surge:**
- Hermes shipped, bugs being fixed
- NanoBot prep aggressive (#7367, #7387)
- **Prediction**: Desktop become first-class platform, không phải electron wrapper

**4. MCP ecosystem consolidation:**
- Nhiều dự án hit same issues (timeout, circuit breaker, OAuth)
- **Prediction**: MCP v2 spec addressing retry, health checks, auth boundaries

### **🐌 Stagnant:**

**1. Mobile app reluctance:**
- QwenPaw reject official app (#7976)
- Hermes iOS Live Activity broken (#158390)
- **Prediction**: Community forks dominate mobile, vendors focus desktop/CLI

**2. Self-hosted friction:**
- Hermes Android reject self-hosted (#171399)
- OpenClaw npm-to-git migration bugs
- **Prediction**: Bifurcation: cloud-native agents vs self-hostable forks

**3. Voice/real-time:**
- Hermes voice bugs (#171166, #165406)
- QwenPaw không có native voice push
- **Prediction**: Voice remain niche use case, text-first dominates

### **⚠️ Warning signals:**

**1. Context window management crisis:**
- QwenPaw 3.49M tokens bug (CJK đếm sai 5-7×)
- Hermes không có public report tương tự → hoặc handle tốt hơn hoặc chưa hit scale
- **Risk**: Token cost explosion khi agent hit production scale

**2. Maintainer burnout/abandonment:**
- Tier 3 stalled hoàn toàn
- NanoBot SPOF (@chengyongru 25/29 PR)
- **Risk**: Projects collapse khi key maintainer leave

**3. UI/UX debt accumulation:**
- Hermes Desktop redesign 19-comment tracker (#163051)
- QwenPaw "tệ nhất competitors" (#8817)
- **Risk**: User churn khi competitors ship polished UX

---

## 🎯 Kết luận chiến lược

**Hermes Agent vị trí:**
- **Lãnh đạo infrastructure maturity** (security, durability, multi-platform)
- **Chậm hơn competitors trong polish/UX** (Desktop debt, multi-client sync)
- **Community scale lớn nhất** nhưng satisfaction có gaps (self-hosted, voice)

**Cơ hội:**
- Formal docs (OpenClaw có, Hermes chưa)
- Memory federation protocol (lead industry standard)
- Desktop polish (đã ship, giờ fix debt → become reference implementation)

**Rủi ro:**
- Context management crisis (learn từ QwenPaw)
- Multi-client sync complexity (unique vì scale lớn)
- Self-hosted friction (community vocal, cần address)

**Xu hướng ngành:**
- Security-first architecture thành norm
- Desktop app first-class (không phải webapp afterthought)
- MCP ecosystem mature (v2 spec sắp cần)
- Memory architecture evolve (file → embedding + DB → federated)
- Tier 3 die-off → consolidation around 3-5 mature projects

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo phân tích OpenClaw - 2026-12-18

## 1. Tóm tắt hôm nay

Phát hành 2 beta builds (12.15-beta.3 + stable 12.14). Team tập trung sửa session-state bugs, context loss, và auth. PRs chủ yếu fix quality issues, không có feature lớn mới.

## 2. Releases

### v2026.12.15-beta.3 (2026-12-17)
- **Gateway stability**: Large session stores giờ start đáng tin. Background prewarming không block model prep nữa (#223582, #218343)
- **Scheduler fix**: Chỉnh one-time watcher đang chạy không fire hai lần (#219506, #223876)
- **Model switching**: Đổi model không rớt chat khỏi save-point nữa

### v2026.12.14 (2026-12-17)
- 177 commits, 104 PRs, 44 contributors
- Stable release. Docs chính thức tại docs.openclaw.ai

## 3. Tiến độ dự án

### PRs nóng (merge-critical):
- **#226190** [OPEN]: Matrix thread separation fix. Control UI collapse threads giống nhau (`$Ab` vs `$ab`). Duplicate message risk. Status: đang chờ author (found 2 more defects)
- **#226329** [OPEN]: Phone calls từ group chat bypass group tool limits. Security-sensitive. Status: waiting on author
- **#226543** [OPEN]: OpenClaw ID v2 claw invite + tool node connect. Mở khóa v2 workflows cho shared gateways

### Infrastructure improvements:
- **#225562**: Preference save gây plugin reload không cần thiết. Fix credential lookups
- **#226422**: Build fail vì JS size limits tùy tiện (116-byte headroom, bị 1146-byte over). Đang refactor checks
- **#226421**: Codex long retry cho surviving background commands. 9+ phút retry vô ích

### Context/Memory fixes:
- **#226552**: Mid-turn context assembly mất `contextEnginePluginId` → plugin LLM override bị từ chối
- **#226539**: Claude CLI mid-turn session forks fall back recap-only, mất cache reuse + tool visibility

## 4. Điểm nổi bật cộng đồng

### Issues tương tác cao:

**#196802** (16 comments, 🦞 diamond): Matrix `429 Server unavailable` report fail nhưng message đã delivered → agent resend → duplicates. Cần maintainer review + product decision.

**#213239** (11 comments): Language Conversation Partner welcome stalls với failed Automations calls on local Gemma. UX friction.

**#203582** (11 comments, 🦞 diamond): `chat.inject` notes không reach model. Agent-opened conversation answer blind trong first reply.

**#213334** (10 comments, 🦞 diamond): npm global install → managed release migration fail ownership detect trên Windows. Update command sai classify package.

## 5. Ổn định & Bugs

### Critical bugs (P0-P1):
- **#226377** [P1]: WebChat retry busy Codex thread 9 phút per send, không có cách stop background command
- **#131166** [P1]: Pending operator approvals bị reclaim làm stalled replies trước khi expire
- **#226309** [P1]: PostgreSQL store **xóa trajectory runtime events cũ** khi append mới. SUM() return NUMERIC text → string concatenation bug trong `prepareSqliteTrajectoryRuntimeWindow`. Data loss risk.

### High-impact bugs (P2):
- **#226527**: `openclaw update --yes` exit 1 on malformed SQLite, không identify database nào hoặc recovery steps
- **#226451**: Discord message drop khi `channels.modelByChannel` edit restart Discord provider
- **#226361**: MCP `get_reply` report `running` sau khi Gateway log terminal auth failure

### Regression fixes merged:
- **#220945** [CLOSED]: Cron automation false failure alert khi recoverable tool error + silent final reply
- **#204679** [CLOSED]: Update status captures "unreadable" với unnamed reasons, circular next action

## 6. Yêu cầu tính năng

### Phone/notification routing:
**#212013** (6 comments, P2): Gateway setting cho agent/session để forward phone notifications đến. Hiện tại `agents.defaults.systemAgent` gộp 2 jobs: upkeep ownership + default unowned traffic owner. Operators dùng dedicated maintenance agent không send user-facing traffic riêng được.

### Model management:
**#223244** (4 comments, P3): Show managed node runtime precedence trong exact-tag update previews. Hypothetical A<B<C, A→B upgrade có thể để C selected. Người dùng cần biết node launcher sẽ pick version nào.

**#226031** (3 comments, P3): Add TransRouter làm built-in OpenAI-compatible provider.

### Transcript/session improvements:
**#223396** (3 comments, P2): Control UI distinguish saved permissions vs active Codex approvals sau khi picker close. Mid-turn Full access approval có thể look unsuccessful khi command approval khác xuất hiện.

## 7. Phản hồi người dùng

### Pain points:

**Update experience**: 
- #217883: Git-to-npm beta update report success nhưng configured SMS lost plugin
- #226527: Malformed SQLite exit 1 không có diagnostic info
- #226558: Update run record timestamps inconsistent (waiting-for-active-work end trước start 2.2s)

**Tool reliability**:
- #199886: Twilio inbound call accepted nhưng silent 30s pause, caller nghe voicemail
- #203484: Completion delivery fail Telegram-channel session vì stored `to` là chính session key

**Local model UX**:
- #213262: Local Gemma automation request loop đến 32k token cap, không create job (18m51s)
- #210733: System prompt không byte-stable, usage-ranked tool schema ngồi cache boundary → defeat local prefix caching

### Positive signals:
- v2026.12.14 stable release với 44 contributors
- Community active triaging (16 comments on Matrix duplicate issue)

## 8. Backlog & Roadmap

### In progress:
- **Phase 2 of #214626**: Design cho yielded commands survive Gateway restarts (#225739). PR #214626 đã handle explicit `background: true`, giờ làm normal commands yield after initial wait.

### Technical debt:
- **#226545**: Reduce JPEG payload growth khi resize images for model prompts. 2 production JPEGs grow 51.8% và 55.8% sau resize (#205642).
- **#226549**: Muse approval harness truncate display fields bằng raw `String.prototype.slice` → lone surrogates khi cut astral characters
- **#226422**: Size limit checks arbitrary, fail working builds

### Docs gaps:
- #195511: Spawned child session key unclear trong session-tool docs
- #219863 [CLOSED]: MCP transports page document retired `workingDirectory` alias
- #219864 [CLOSED]: CLI index omit `openclaw database` subcommands

---

**Tổng quan**: Project ở stabilization phase. Nhiều P2 bugs trong session-state, auth, và message delivery. Team focus quality over features. Beta releases frequent, stable release vừa ra. Community feedback về update UX và local model pain points. Major architectural work: yielded command persistence across restarts.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot 2026-12-18

## 🎯 Tóm tắt hôm nay

Ngày 18/12 - NanoBot chốt giai đoạn tái cấu trúc lớn với 29 PR merged, tập trung fix UX WebUI và tối ưu hiệu năng. Điểm nhấn: scheduled tasks chạy trong subagents (#7386), cải thiện accessibility, và loạt bỏ dead code (#7421 xóa 1,422 dòng).

---

## 📦 Releases

Không có release chính thức. Dựa vào volume merge, staging cho v0.x tiếp theo.

---

## 🚀 Tiến độ dự án

### Merged PRs quan trọng

**#7386 - Scheduled tasks → subagents (priority: p1)**
- Scheduled reminders/reports chạy subagent riêng, ko dùng session chính
- Retire Heartbeat (job đặc biệt cũ)
- Nền tảng cho #7388 (queue mode config)

**#7427 - Performance bundle**
- Cron check bottleneck: giới hạn admission, batch SQLite writes
- WebUI bundle size, font weight, reflow optimization
- Skills query lazy-load

**#7421 - Dead code cleanup**
- 288 files, -1,422 dòng
- Xóa code chết Python, WebUI, TUI, CI
- Giảm maintenance burden

**#7417 - WebUI refactor**
- Tách AppShell/Composer/Thread theo behavior
- Từ 2,628 dòng xuống modules 200-300 dòng
- Dễ AI agent maintain hơn

### Series bugfix UX (#7397 → #7418)

9 PR liên tiếp fix:
- Boot/session error recovery
- RTL/Hebrew, zh-Hans locale coverage
- Lightbox trap, file preview focus
- Touch targets, z-index, contrast (accessibility)
- Settings auto-save lock, toast migration
- Overview batch ops, search, remote connections
- Thread history, prompt rail, message edit
- Channel form validation, QR/OAuth polling
- Math/Mermaid/ANSI/diff rendering

Pattern: nhiều PR nhỏ, isolated scope, merge nhanh. Maintainer @chengyongru dominant (25/29 PR).

---

## 🔥 Điểm nổi bật cộng đồng

### #7388 (4 bình luận)
Telegram/WebUI gửi message khi đang xử lý → cancel turn trước (steer). User muốn queue behavior (followup).

**Trạng thái**: OPEN, chờ #7386 merge xong.

### #5256 (3 bình luận)
`/goal` message → reply loop bất thường, chỉ dừng khi user ngắt hoặc model detect loop.

**Trạng thái**: OPEN, 4 tháng chưa fix. Loop logic phức tạp.

### #7100 (2 bình luận)
Restart gateway → Dream/Heartbeat mất run history, job thường giữ được.

**Trạng thái**: OPEN, related #7386 retired Heartbeat nhưng chưa đóng issue.

---

## 🐛 Ổn định & Bugs

### Closed bugs (priority: p2)

- **#7393**: Fresh install + Anthropic key → 409 conflict (closed, không thấy fix PR trực tiếp)
- **#7392**: macOS SSH tunnel chậm do space trong host-key path → #7416 fix (quote path)
- **#7396**: `list_dir` skip file tên `build`/`dist` → user miss file → #7426 (MCP fix)
- **#7422**: MCP `tool_search` miss params trong then/else schema → #7426 fix

### Open bugs

- **#7433** (NEW): Enable enabled cron → đổi deadline/drop reminder. Idempotency issue.

### Xu hướng
Bugs report chất lượng cao (repro steps rõ, edge cases cụ thể). Team respond nhanh (< 1 ngày).

---

## 💡 Yêu cầu tính năng

### #7432 - Hindsight memory backend
Author từ Hindsight AI đề xuất tích hợp memory backend có search/recall. nanobot hiện file-based + Dream consolidation.

**Trạng thái**: OPEN, chưa trao đổi. Nếu adopt cần architecture cho pluggable memory.

### #7404 - QQ C2C streaming
Tencent có SDK streaming mới, nanobot hiện gửi complete message.

**Trạng thái**: OPEN. Related #3333 đã closed vì thiếu API, nay có endpoint rồi.

### #7402 - "No tools called" indicator
User bị hallucinate content (agent claim `docs/AGENTS.md` không tồn tại). Đề xuất indicator rõ ràng "không gọi tool turn này".

**Trạng thái**: OPEN. Trust signal quan trọng.

### #7398 - Preserve complete listings
`list_dir` trả 2 file, agent chỉ show 1. Yêu cầu không được drop filename user yêu cầu liệt kê complete.

**Trạng thái**: OPEN. Consistency issue.

---

## 👥 Phản hồi người dùng

Từ issues:
- **Pain point**: Session interruption behavior (#7388) - cần configurable
- **Confusion**: Tool vs hallucination (#7402) - cần transparency
- **Trust**: Complete data (#7398) - không được silent drop
- **Integrations**: Memory backend (#7432), streaming channels (#7404)

Positive signals:
- Bug reports chi tiết → user nghiêm túc test
- Feature requests có use case cụ thể
- Không thấy complaints về performance sau #7427

---

## 📋 Backlog & Roadmap

### Từ open PRs

**#7387** - Desktop import local data
Import chats/settings từ local nanobot installations. Cho desktop standalone build.

**#7367** - Isolate desktop build
Prep cho top-level `desktop/` directory, tách khỏi PyPI/Docker context.

Pattern: nanobot chuẩn bị Desktop standalone distribution (không phải webapp).

### Priority issues

**P1**: Scheduled tasks subagent (#7386) - done
**P2**: 
- Queue mode config (#7388) - blocked by #7386
- Loop detection (#5256) - technical debt
- Cron idempotency (#7433) - new

### Implicit roadmap

1. **Desktop app**: #7367, #7387 đang prep infrastructure
2. **Memory architecture**: #7432 chờ review
3. **Channel streaming**: #7404 (QQ), có thể expand sang Telegram
4. **UX polish**: 29 PR merged → staging cho stable release

---

## 📊 Insight

**Volume**: 29 PR merged 1 ngày - sprint mode hoặc backlog burn-down.

**Focus shift**: Từ feature dev → polish/refactor/perf. Chuẩn bị release lớn.

**Maintainer**: @chengyongru carry 25/29 PR. Single point of failure risk nếu không scale team.

**Community**: Vài user active report bugs quality, nhưng contributor PR ít (chỉ @Re-bin desktop work). Chưa thấy external contributions.

**Next milestone**: Desktop app + stable release (suy từ prep work).

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# 📊 Báo cáo ZeroClaw - 2026-12-18

## 1. Tóm tắt hôm nay

Không có release. Hoạt động tập trung vào ba trục: (1) polish giao diện ZeroCode TUI/PWA, (2) mở rộng khả năng công cụ (ảnh, search providers, session prompting), (3) cải thiện độ ổn định (Gemini tool parsing, WeChat login, OIDC token refresh).

---

## 2. Releases

Không có release trong 24h qua.

---

## 3. Tiến độ dự án

### 🔧 Refactoring hệ thống
- **#13473** (mới): Chuyển composition ratchet từ runtime sang kernel — tách dependency, chuẩn bị cho split crate (#12697)
- **#12697** (tracker): Split `zeroclaw-runtime` thành nhiều crate nhỏ — dự án lớn, 7 bình luận, đang điều phối

### 🎨 ZeroCode TUI/PWA
- **#13380**: Làm mới toàn bộ chrome TUI — borderless, theme-painted, responsive layouts
- **#13330**: Thêm PWA cho webapp chat — offline capability, install as app
- **#13315**: Markdown rendering cho webapp chat — bold, italic, code, links
- **#13316**: Giới hạn lịch sử chat webapp — cấu hình retention window (1h-7d)
- **#13462**: OIDC token refresh chung — xử lý reconnect, mid-session recovery

### 🛠️ Tools mới
- **#13421** (đóng): `read_image` tool — đưa ảnh local vào visual context
- **#12938**: SearchApi provider cho web search
- **#12258 / #12259**: Session prompting (sync) và messaging (async) giữa các agent

### 🌐 Channels
- **#13313**: Private webapp chat channel (MVP) — không phụ thuộc third-party messaging
- **#13384**: Fix WeChat CLI login — giữ alias, relink directory đúng
- **#13359**: Nostr DM delivery — gửi tin nhắn bị mất khi offline
- **#13398**: WeChat iLink native formatting — opt-in Markdown conversion

### 🧠 Memory & Provider
- **#13318**: Switch tắt auto recall memory theo agent
- **#13317**: Fix autosave input chiếm recall slots
- **#13279**: Gemini native tool calling, thinking, prompt caching
- **#12059**: OpenAI reasoning effort theo runtime profile

### 📋 Khác
- **#10407**: Persistent session attachments (opt-in SQLite)
- **#11589**: Operator override cho cost limit vượt mức
- **#11731**: ZeroCode cấu hình session cap per-pane

---

## 4. Điểm nổi bật cộng đồng

- **#13421** (read_image): 0 upvote nhưng đóng nhanh — tool đơn giản, cần thiết
- **#12697** (split runtime): 1 upvote, 7 bình luận — quan tâm kiến trúc
- **#13313 / #13315 / #13316 / #13330**: Webapp channel có 4 PR liên tiếp từ @nicois — push MVP ra nhanh

---

## 5. Ổn định & Bugs

### ✅ Đã fix
- **#13458** (đóng): Gemini top-level tool arguments bị bỏ qua → #13463 fix parser
- **#13426** (đóng): MCP Streamable HTTP coi notification là response
- **#13463** (đóng): Parser không giữ flat arguments trong tool calls

### 🔧 Đang fix
- **#13384**: WeChat CLI login không nhất quán
- **#13359**: Nostr DM bị mất khi offline
- **#13317**: Autosave chiếm recall slots
- **#13362**: Gateway báo sai scheme (http vs https)

---

## 6. Yêu cầu tính năng

- **#13318**: Tắt auto recall memory — user muốn kiểm soát
- **#13398**: WeChat native formatting — giữ link destinations
- **#11731**: ZeroCode session cap — worktrees nhiều hit limit
- **#10407**: Persistent session attachments — restart không mất

---

## 7. Phản hồi người dùng

- **Webapp channel**: @nicois đẩy 4 PR liên tục (MVP, history limit, markdown, PWA) — user muốn chat không phụ thuộc third-party
- **Gemini tool parsing**: @PeterHero report S1 (blocked workflow) → fix nhanh
- **Memory recall**: @pgqihere mở #13318 — user muốn switch off, không muốn `recall_limit = 0` nghĩa "unlimited"

---

## 8. Backlog & Roadmap

### Đang tiến hành
- **#12697**: Split runtime crate — refactor lớn, nhiều PR phụ thuộc
- **#13141 + #12744**: Literal argv cho skills — đợi ADR exception approval

### Chờ tác giả
- **#12258 / #12259**: Session prompting/messaging — `needs-author-action`
- **#13384**: WeChat login fix — `needs-author-action`
- **#13362**: Gateway scheme announce — `needs-author-action`

### Risk cao
- **#13462**: OIDC token refresh — `risk:high`, XL size
- **#12059**: OpenAI thinking profile — `risk:high`, breaking change
- **#11589**: Cost limit override — `risk:high`, security-sensitive

---

**Nhận xét**: Dự án đang đa tuyến — polish UX (ZeroCode TUI/PWA), thêm tools (image, session prompting), fix stability bugs. Webapp channel được ưu tiên (4 PR liên tục). Runtime split là mục tiêu kiến trúc dài hạn.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 2026-12-18

## 🔍 Tóm tắt hôm nay

**Không có hoạt động mới**. Dự án nhận 3 security issues được tạo từ 2026-12-14, cập nhật lần cuối 2026-12-17. 1 PR stale về WhatsApp fix. Hôm nay (2026-12-18) chưa có activity.

## 📦 Releases

Không có.

## 🚧 Tiến độ dự án

### Security audit findings (3 issues)

**#3495 - Hook bypass khi interceptor fail**
- `HookManager.BeforeTool` trả `HookActionContinue` khi interceptor error/timeout
- Tool call chạy tiếp dù interceptor muốn chặn → security hole
- 2 comments, chưa có fix

**#3494 - PTY actions skip security checks**  
- `ExecTool` PTY actions (`list`/`write`/`read`/`kill`) bỏ qua `allowRemote` và `guardCommand`
- Remote channel (telegram) vẫn list được internal PTY sessions dù `allowRemote=false`
- 0 comments, chưa được triage

**#3493 - Model control bypass approval**
- `command_confirm: true` trong model output override `allow_command=false`
- `ExecuteJob` chạy shell command thẳng, bỏ qua approval hooks
- 0 comments, chưa được triage

**Xu hướng**: Security-focused audit đang diễn ra. 3 issues cùng tác giả (@Tardfyou), cùng pattern: authorization bypass.

### PR stale

**#3488 - WhatsApp Native fix (405 Client Outdated)**
- Tạo 2026-12-10, tagged `[stale]`
- Không có review activity
- Bug fix không breaking change

## 🎯 Điểm nổi bật cộng đồng

**Không có tương tác cao**. 3 issues có 0 👍, chỉ #3495 có 2 comments. Cộng đồng chưa phản ứng với security findings.

## 🐛 Ổn định & Bugs

### Critical security issues

Cả 3 issues đều authorization bypass:
- Hook failure modes unsafe (fail-open)
- PTY management skip access control
- Model output control execution policy

**Chưa có timeline fix**. Maintainer chưa respond.

### WhatsApp integration broken

405 Client Outdated error. PR mở 8 ngày, chưa được merge.

## ✨ Yêu cầu tính năng

Không có. Activity hiện tại toàn security/bug fixes.

## 💬 Phản hồi người dùng

**Rất ít engagement**. Security issues được report nhưng community chưa upvote hoặc comment → hoặc:
- User base nhỏ
- Issues mới được phát hiện qua audit, chưa gặp trong production
- Maintainer chưa acknowledge nên users chưa theo dõi

## 📋 Backlog & Roadmap

**Không có thông tin roadmap public**.

**Backlog hiện tại**:
- 3 security issues cần priority fix
- 1 integration bug (WhatsApp) đang stale

**Recommendation**: Security issues cần urgent response. Fail-open behavior (#3495) và authorization bypass (#3493, #3494) là high severity khi agent có shell/cron access.

---

**Risk assessment**: Project có agent hooks + shell execution + cron scheduling. 3 security holes cho phép:
- Bypass interceptors khi chúng fail
- Remote channels access internal PTY
- Model control execution policy

Nếu dùng production, cần review 3 issues này ngay.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw ngày 2026-12-18

## 1. Tóm tắt hôm nay

Ngày tập trung vào sửa bug task lifecycle và memory management. 7 PR (6 open, 1 bot refresh image), 5 issue (1 đóng, 4 open). Hai PR quan trọng fix task tracking và container cleanup. Hai đề xuất tính năng: long-term memory tích hợp Hindsight và research cost guard cho Tavily.

## 2. Releases

Không có release.

## 3. Tiến độ dự án

**PR chính:**

- **#4700** - Fix `ncl tasks list` hiển thị run status realtime thay vì đợi sweep tiếp theo. Đọc từ `processing_ack` outbound thay vì chỉ `messages_in`.

- **#4699** - Fix container orphan khi wake closed session. Session đóng trước khi reap container → wake spawn container mới không ai quản → idle chạy mãi. Giờ wake check session state trước.

- **#4703** + **#4704** - Task answer reply về thread gốc thay vì channel top-level. Fallback channel nếu thread bị xóa. Cần adapter phân biệt deleted-thread error.

- **#4637** - Bound OpenCode server output buffer. Trước đó buffer toàn bộ stdout/stderr suốt container lifetime → memory leak. Giờ limit buffer size.

- **#4705** + **#4701** - Bot auto-refresh hardened agent image từ v2026.11.0 base.

**Xu hướng:** Stabilization phase. Focus bug fix lifecycle, resource leak, container management. Không có feature PR lớn.

## 4. Điểm nổi bật cộng đồng

Không có issue/PR nào có interaction cao. Tất cả 0 reaction, comment tối đa 2.

## 5. Ổn định & Bugs

**Bug đang fix:**

- **#4698** - Task pending hiển thị sai sau run xong (đã có PR #4700)
- **#4697** - Container orphan không dừng (đã có PR #4699)
- **#4642** - onecli error handling wrong. Mọi lỗi đều hiển thị thành "default password error". Đóng nhưng unresolved.

**Root cause chung:** State tracking giữa host sweep, container lifecycle, message queue không sync. Nhiều logic đợi sweep tiếp theo thay vì event-driven.

## 6. Yêu cầu tính năng

**#4702 - Hindsight long-term memory**
- Tích hợp Hindsight (MIT license, self-hosted hoặc cloud)
- NanoClaw hiện dùng markdown files, không có embedding/database
- Đề xuất: expose như skill cho agent
- Tác giả: @benfrank241 (developer của Hindsight)

**#4696 - Research cost guard cho Tavily**
- Problem: Non-Claude provider (Gemini qua OpenCode) không limit Tavily calls
- 1 turn → 524 `tavily_search` calls → $78 Tavily bill
- Đề xuất: 
  - `max_results=5` default thay vì unlimited
  - Per-turn research budget cap
  - Tavily có charging bug nên cần guard cả hai phía

## 7. Phản hồi người dùng

**Pain points từ issues:**

- Task status tracking confusing (run đã xong nhưng hiển thị pending)
- Container cleanup không đáng tin cậy (orphan containers)
- Error message vague/misleading (onecli báo sai lỗi)
- Research cost explosion với non-Claude provider

**Deployment context:** 
- User chạy Raspberry Pi arm64, Docker, systemd service
- Self-hosted, long-running scheduled tasks
- Cost-sensitive (research budget concern)

## 8. Backlog & Roadmap

**Từ PR pattern:**

Ưu tiên: lifecycle correctness > cost control > extensibility

**Tiếp theo có thể:**
- Finish stabilize task/container lifecycle (2 PR pending)
- Thread reply support merge
- Evaluate Hindsight integration (community-driven)
- Research cost guardrails (business-critical cho non-Claude users)

**Technical debt xuất hiện:** 
- State sync giữa components dựa polling (sweep) thay vì event
- Error classification/propagation cần refactor system-wide
- Buffer management nhiều chỗ (OpenCode fix là local patch)

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# Báo cáo NullClaw - 2026-12-18

## 🔍 Tóm tắt hôm nay

Không có hoạt động mới. 3 security issues từ @Tardfyou (tạo 2026-12-14) vẫn mở, chưa có phản hồi team. Dự án trong trạng thái im lặng.

## 🚀 Releases

Không có.

## 📊 Tiến độ dự án

**Không có PR hoặc commit mới.**

Xu hướng: Đang stall. Issues quan trọng về security chưa được xử lý.

## ⭐ Điểm nổi bật cộng đồng

Không có tương tác. Cả 3 issues:
- 👍 0
- 💬 0
- Chưa được assign

Dấu hiệu: maintainer không active hoặc chưa review backlog.

## 🐛 Ổn định & Bugs

**3 security bugs nghiêm trọng** (tất cả từ @Tardfyou):

### #1102: Cron jobs chạy shell không có security policy
- **Vấn đề**: `CronScheduler.setShellPolicy()` tồn tại nhưng không được gọi trong production
  - `src/daemon.zig:538-544` và `src/tools/cron_add.zig:107-111` skip bước này
  - Chỉ unit tests gọi function
- **Rủi ro**: Scheduled jobs bypass toàn bộ security enforcement
- **Mức độ**: 🔴 Critical

### #1101: Tool dispatch logic mismatch
- **Vấn đề**: Tool lookup trim whitespace (`"shell"`) nhưng gate check dùng raw string (`"shell "`)
  - `src/agent/root.zig:3110-3156`: trim để match tool
  - Line 3145: `isExecToolName(call.name)` dùng untrimmed string
- **Hậu quả**: Tool được dispatch nhưng `execBlockMessage` không fire
- **Mức độ**: 🟡 High

### #1100: Security policy bypass qua input redirection
- **Vấn đề**: 
  - `containsUnsafeRedirection` chỉ check `>`, bỏ qua `<`
  - `extractBasename` parse sai: `</bin/ls <blocked>` → phân loại là `ls` (low-risk)
- **Exploit**: Attacker inject input redirection để bypass allowlist
- **Mức độ**: 🔴 Critical

**Phân tích kỹ thuật**:
- Cả 3 bugs đều ở security layer
- Root cause: implementation không khớp design intent
- Pattern: validation logic có gap giữa các stage (parse → classify → enforce)

## 💡 Yêu cầu tính năng

Không có feature request mới.

## 💬 Phản hồi người dùng

Không có phản hồi. Issues được báo cáo bởi 1 contributor duy nhất.

## 🗺️ Backlog & Roadmap

**Backlog hiện tại**:
- 3 security issues chưa được triage
- Không có roadmap công khai

**Khuyến nghị ưu tiên**:
1. #1102 và #1100 cần hotfix ngay (critical security holes)
2. #1101 fix trong sprint tiếp theo
3. Audit toàn bộ security policy enforcement pipeline

---

**Tín hiệu rủi ro**: Dự án có 3 security bugs nghiêm trọng không được xử lý trong 4 ngày. Nếu đang production, cần review manual trước khi deploy scheduled jobs hoặc shell tools.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# Báo cáo IronClaw - 2026-12-18

## 🔴 Tóm tắt hôm nay

Dự án im lặng. Không có PR, release, hay issue mới. Ba issue bảo mật nghiêm trọng từ 2026-12-14 vẫn mở, chưa phản hồi từ maintainer.

## 📦 Releases

Không có.

## 📊 Tiến độ dự án

**Không có hoạt động phát triển trong 24h qua.**

Dự án đang ở trạng thái stall. Issues từ 4 ngày trước không được xử lý, không có commit mới, không có PR đang review.

## ⚠️ Điểm nổi bật cộng đồng

**Im lặng hoàn toàn.** Ba issue bảo mật của @Tardfyou:
- Zero comments
- Zero reactions  
- Zero maintainer response sau 4 ngày

Cờ đỏ về tình trạng maintain project.

## 🐛 Ổn định & Bugs

### **Ba lỗ hổng bảo mật nghiêm trọng chưa fix:**

**#8181 - Shell escape bypass**
- Component: `shell-core`
- Root cause: Parser xử lý `\` trong single quote sai khác POSIX
- Impact: Attacker inject command qua `echo '\'; cat ~/.ssh/id_rsa`
- Shell guard parse sai → trả `None` (allow) → command chạy

**#8180 - Auto-approve bypass**  
- Component: `approvals`
- Root cause: `global_auto_approve` default `None` → short-circuit `profile_gate`
- Impact: `ApprovalPolicy` set `profile_requires_approval = true` bị ignore
- User chưa config → system auto-approve mọi thứ

**#8179 - Consent bypass**
- Component: `host-runtime` 
- Root cause: `builtin.trace_commons.onboard` check consent qua `input.confirmed` do model control
- Impact: Model tự set `confirmed: true` → bypass consent gate
- Permissions: `ReadFilesystem`, `WriteFilesystem`, `Network`, `ExternalWrite` đều bị bypass

**Severity: Critical.** Ba bugs đều bypass security boundary. Kết hợp lại → full RCE + data exfil.

## ✨ Yêu cầu tính năng

Không có.

## 💬 Phản hồi người dùng

Không có interaction nào. Issues report chi tiết, có PoC, nhưng không ai quan tâm.

## 🗺️ Backlog & Roadmap

Không có thông tin. Dựa vào tình trạng hiện tại:
- Maintainer không active
- Security issues không được prioritize
- Project có thể đang abandoned

**Khuyến nghị cho users: Không deploy production. Chờ response từ maintainer hoặc fork project để tự patch.**

</details>

<details>
<summary><strong>Qwen-Paw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# Báo cáo QwenPaw 2026-12-18

## 📊 Tóm tắt hôm nay

Không có release mới. Dự án tập trung sửa bugs liên quan UI/UX (input box không xóa text, cài đặt model nhấp nháy), context window overflow (CJK token đếm sai 5-7×), và hệ thống nền tảng (MCP timeout, ChatGPT subscription cache miss, session storage trên exFAT). PR chủ lực: refactor storage, harness switching, và lifecycle quản lý task nền.

## 🚀 Releases

Không có.

## 🔧 Tiến độ dự án

**Core fixes đang review:**
- **#9339** (M): OpenViking + PowerContext chung logic recall budget
- **#9338** (L): checkpoint tool chain dài trong 1 turn (tránh overflow khi agent gọi liên tiếp nhiều tool)
- **#9337** (S): recall đủ tool arguments qua nhiều page (fix bug chỉ lưu call ID cuối)
- **#9333** (S): ChatGPT subscription gửi `session-id` header để cache hit tăng (hiện 0%)

**Infrastructure & lifecycle:**
- **#9207** (XXXL): background task lifecycle hoàn chỉnh (ownership, cancellation, artifacts, notification)
- **#9165** (XXXL): switch Harness (built-in agent ⇄ Codex ⇄ Claude Code) trong 1 chat
- **#9154** (XXXL): pluggable session storage (SQLite default, cho phép plugin thay thế)

**UI/UX & local models:**
- **#8787** (XXXL): plugin theme API expose semantic color roles
- **#8647 + #8648 + #8649** (3-part feature): llama.cpp + MLX GPU controls, auto-update runtime
- **#9082** (XXL): Welcome appearance settings page (greeting, description override)

**Channels & safety:**
- **#9306 + #9309**: RPC error classification + replayable outbound targets (fix #9216)
- **#9325** (S): `show_thinking=false` giờ apply cho raw completed replies (SIP không nói thinking text)
- **#9228** (S): WebSocket upgrade không duplicate Date header

## ⚠️ Điểm nổi bật cộng đồng

**Top interaction issues:**

1. **#9295** (3 comments): **Context window phát nổ** – CJK text làm compact trigger đếm thiếu 5-7×, 42 msg → 3.49M tokens (13× model window). Root cause: 3 lỗi chồng lên: (1) `_estimate_tokens()` đếm thiếu CJK, (2) `scroll/state.py` cache broken vì tool result re-encode mỗi turn, (3) #7965 media reclaim chỉ chạy khi compact trigger → vô dụng vì trigger sai.

2. **#9336** (2 comments): **exFAT drive fail** – workspace trên exFAT (macOS external volume) → `transcript_store` ném `PermissionError: attempt to write readonly database`. Upgrade từ 2.3.0.post1 → 2.3.1 gây lỗi.

3. **#9310** (3 comments): **MCP stdio timeout vĩnh viễn disable client** – MCP client timeout lần đầu → không tự retry, session sau cũng không inject tool. Dù dependencies đã cài sẵn.

4. **#9323** (2 comments): **Skill directory overhead** – 89 skill → 22.6k chars catalog (mỗi turn), vượt toàn bộ workspace prompt files (15.2k). Đề xuất: budget stats, description length lint, lazy load mode.

5. **#8817** (2 comments): **UI/UX tệ** – phàn nàn UI không nhất quán (style, spacing, alignment), adaptive kém, performance tải chậm khi switch session, nhiều thành phần "AI smell".

**Desktop bugs:**
- **#9259** (closed): composer giữ text sau khi gửi (localStorage restore sai timing)
- **#9315**: text box không xóa sau gửi (đôi khi)
- **#9331**: settings model picker nhấp nháy, không chọn được

**Provider issues:**
- **#9328** (2 comments): ChatGPT subscription 0% cache hit vì thiếu `session-id` header
- **#9329** (2 comments): fallback không trigger khi ChatGPT subscription limit đạt
- **#9314**: SiliconFlow new API key bị reject trước khi test connect

## 🐛 Ổn định & Bugs

**Critical:**
- Context overflow: #9295 (CJK undercount 5-7×, 3.49M tokens quan sát thực tế)
- MCP client self-heal fail: #9310 (timeout → permanent disable)
- exFAT workspace: #9336 (readonly DB error)

**Medium:**
- Tool result re-truncate skip line: #9148 → PR #9149 (fix đang review)
- IPv6 host bracket: #9224 (fix đang review)
- Telegram `/new` không reset session: #6966 (closed, hardcode `telegram:{chat_id}`)
- Relay WSS 503 sau verify: #9327 (node stuck offline)

**UI:**
- Composer text persist: #9259 (closed)
- Settings picker flicker: #9331
- File cards mất khi agent switch tool: #9321 (PR open)
- Quote container overflow: #9330 (PR open, thiếu `box-sizing: border-box`)

## 🎯 Yêu cầu tính năng

**New channels:**
- **#5168** (closed): Zalo Bot (popular tại Vietnam) – team từ chối vì không ưu tiên
- **#7976** (closed): mobile app chính thức (Android ít nhất) – team từ chối, refer tới community efforts

**UX improvements:**
- **#9070**: isolate harness files vào `.qwenpaw/` folder (giảm clutter project root)
- **#4439**: plugin tích hợp memory system bên ngoài (vd. hindsight)

**Infrastructure:**
- **#9334**: SSH vào AgentScope Platform instance (free tier no public IP, hỏi Tailscale/cloudflared)
- **#9323**: skill catalog budget + lazy load

## 💬 Phản hồi người dùng

**Positive:**
- Harness hoạt động tốt, nhưng cần giảm file clutter (#9070)
- Local model support được đón nhận (PR #8647-9 đang review)

**Pain points:**
- **UI/UX tệ nhất so với competitors** (#8817): không nhất quán, kém responsive, performance chậm
- **Context management thảm họa** (#9295): 1 session 42 msg → 3.49M tokens, 68 request fail liên tục
- **MCP không ổn định** (#9310): timeout → permanent fail
- **exFAT không work** (#9336): macOS external drive phổ biến nhưng bị block

**Regional needs:**
- Vietnam users cần Zalo Bot (#5168) – rejected
- SiliconFlow new key format incompatible (#9314)

## 📋 Backlog & Roadmap

**Merge queue (review gần xong):**
- Context fixes: #9339, #9338, #9337 (recall, checkpoint, budget)
- ChatGPT cache: #9333 (session-id header)
- Channel error handling: #9306, #9309
- UI polish: #9325 (thinking visibility), #9321 (file cards), #9230 (port publish)

**Big features in progress:**
- Background task lifecycle: #9207 (XXXL)
- Harness switching: #9165 (XXXL)
- Pluggable storage: #9154 (XXXL)
- Local model GPU controls: #8647-9 (3-part XXXL)
- Plugin theme API: #8787 (XXXL)

**Blockers:**
- #9295 context explosion: needs `_estimate_tokens()` fix + cache fix + early reclaim trigger
- #9336 exFAT: needs SQLite flag/driver investigation
- #9310 MCP: needs retry + health check logic

**Won't do:**
- Zalo Bot (#5168)
- Official mobile app (#7976)

---

**Nhận định:** Dự án đang xử lý nhiều stability issues nghiêm trọng (context, MCP, storage) song song với infrastructure upgrades lớn. UI/UX debt lớn (#8817) nhưng chưa có PR tackle root cause. Community phàn nàn nhưng team focus vào technical correctness trước.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*