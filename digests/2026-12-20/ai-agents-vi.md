# Bản tin Hệ sinh thái Hermes Agent 2026-12-20

> Issues: 97 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-20 02:00 UTC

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

# Báo cáo Hermes Agent — 2026-12-20

## 1. Tóm tắt hôm nay

Release canary v1.0.7. Surge PR liên quan desktop UX bugs, gateway stability, tool safety. Cộng đồng gắn với desktop redesign regressions (#163051: 22 bình luận), mobile voice/STT bugs, session state corruption.

## 2. Releases

**canary.20261219T064340Z-v1.0.7** (2026-12-19)
- Desktop build cho macOS ARM64, Windows x64 (DMG, MSIXBUNDLE)
- Canary channel — testing nhánh trước stable
- Không public changelog; theo dõi merged PRs: bot-chat admission fix, approval pre-screen, file-read perf

## 3. Tiến độ dự án

### PRs hoạt động mạnh:

**Desktop shell & sessions:**
- #162848: preserve draft sau send rejection → keep user context
- #173419: fix chat split close, Settings nav loops (HADESK-1136, HADESK-998)
- #172606: mobile webapp double-submit messages → duplicate replies

**Gateway & state:**
- #144701: bounded control reads off serial queue → cut webapp latency
- #166701: back off sau OpenRouter catalog fetch fail → không block mọi call
- #165628: `search_files` không spawn process per match → 5.1s → 0.7s
- #168675: share gateway state across channel cards → no duplicate config loads

**Tool safety & approvals:**
- #172269 + #172884: decision-model pre-screen cho shell commands (log-only → enforce)
- #173425: preserve global tool restrictions sau preview restart
- #171527: không assume Hermes Desktop cho computer_use devices

**Rust rewrite:**
- #172721: 17-crate pure-Rust rewrite, tracking main @ f3effc8d, Rust 1.100+ Edition 2024

### Xu hướng:
- Desktop redesign (#152168) gây regression wave → bug tracker #163051 với 22 bình luận
- Performance: file ops, gateway polling, catalog fetch → nhiều perf PRs
- Safety: approval model pre-screen, tool restriction persistence
- Mobile: voice STT fail (#171166), double-submit (#172606), no i18n (#148341)

## 4. Điểm nổi bật cộng đồng

**Top issues theo bình luận:**

1. **#163051 (22💬, 4👍):** Desktop redesign bugs tracker — sessions orphaned, chat splits trapped, Settings nav broken
2. **#148341 (19💬, 3👍):** Mobile app English-only, desktop/web có 17 ngôn ngữ
3. **#155151 (13💬):** Compaction duplicate transcript rows → search/memory bloat [CLOSED]
4. **#171166 (11💬, 3👍):** Mobile Android voice message → plain file, không STT
5. **#145705 (9💬):** Sidebar cache invalidated mỗi WAL write → rebuild 0.6–60s

**Concerns:**
- Desktop UX regressions sau redesign merge (2026-12-02)
- Mobile app lagging: no i18n, voice broken, double-submit
- Session state corruption: compaction bugs, admission conflicts, WAL reliability

## 5. Ổn định & Bugs

### Critical/P1:

**Đã đóng:**
- #155151: compaction duplicate rows [CLOSED]
- #155563: bot-chat orphaned title → admission_conflict [CLOSED via #173178]
- #172641: multiplexed gateway prompt refused as permission_denied [CLOSED]
- #171916: localStorage full → QuotaExceededError abort prompt [CLOSED]

**Đang mở:**
- #171166 (P2): Android voice → không STT
- #157091 (P2): v0.23.2 replay encrypted reasoning → HTTP 400
- #170860 (P2): rendered messages vanish mid-session sau WS reconnect

### Infra & state:

- #111389: state.db WAL reliability wave (landing-evidence style)
- #82304: unattended missions lack resource lifecycle → GPU lost
- #161347: context compression re-activate stale task (internal_notification rejected)

### Gateway & multiplexing:

- #150397: local terminal backend overwrite profile cwd
- #167510: bot_relay refuse `profile` param → invalid_params
- #173356: `gateway attach --start --json` block under load → fork storm

## 6. Yêu cầu tính năng

**Mới (P3):**
- #169352 (5💬, 3👍): configurable voice reply length cap (fix 60 words)
- #173357: configurable ty subprocess timeout (hard-code 300s)
- #140975 (4💬): plugin offer Desktop/CLI approvals qua messaging channel
- #151893 (4💬): native mTLS/client cert support cho custom providers
- #57497: Cloudflare Access protected preview URLs

**Catalog additions:**
- #171008: hermes-mempalace (MemPalace over MCP)
- #172239: Initial D Fan Club (7 desktop themes)
- #168134: plugin screen providers cho Bot Screen

## 7. Phản hồi người dùng

### Frustrations:

**Desktop redesign (since #152168, 2026-12-02):**
- Chat splits cannot close (#171669)
- Settings nav drop back vào unrelated screen
- Sidebar targeting unclear
- Sessions orphaned, approval UI broken

**Mobile app gaps:**
- English-only (desktop/web có 17 languages)
- Voice message không STT (Android)
- Double-submit mọi message (webapp)
- Finished sessions keep "running" timer

**Gateway multiplexing:**
- Profile-routed terminal cwd overwritten
- Admission conflicts sau session reset
- Bot-chat delivery outage không logged (7.5h silent)

### Positives (inferred):

- Rust rewrite PR (#172721) → community excited re: perf/safety
- Approval pre-screen (#172269) → control-focused users happy
- File perf fixes (#165628) → dev UX improvement

## 8. Backlog & Roadmap

**Near-term (PRs in review):**
- Desktop shell fixes (#173419, #162848) → redesign regressions
- Gateway perf (#144701, #166701, #165628) → latency cuts
- Tool safety (#172269, #172884, #173425) → approval model
- Mobile bugs (#172606 double-submit, voice STT blocked upstream)

**Mid-term:**
- Rust rewrite (#172721) tracking main → production switch TBD
- state.db reliability wave (#111389) → WAL corruption fixes
- Mobile i18n (#148341) → ship 17-language UI
- Unattended missions (#82304) → resource lifecycle, supervised jobs

**Community plugins:**
- Catalog PRs steady: mempalace MCP, desktop themes, MCP server bumps
- Official skills misclassified as community (#73099) → audit logic fix

**No explicit roadmap document** trong dataset. Backlog extracted từ P1/P2 issues + active PR themes.

---

## So sánh hệ sinh thái chéo

# Báo cáo so sánh hệ sinh thái AI Agent — 2026-12-20

## 1. Tổng quan hệ sinh thái

Hệ sinh thái AI agent 20/12 phân cực rõ: **Hermes Agent** + **OpenClaw** dẫn về hoạt động (500 PR), **NanoBot** ổn định UX (27 fix/ngày), **Zeroclaw** polish tools + channels, **QwenPaw** vật lộn với context bugs. **NanoClaw** tập trung no-config integration. **PicoClaw**, **NullClaw**, **IronClaw** đứng im hoặc chết.

**Pattern chung:** Desktop/mobile redesign gây regression wave (Hermes #163051, 22 bình luận), context accounting lỗi nghiêm trọng (QwenPaw #9295: 3.49M token overflow), channel stability (Telegram/Signal/WeChat tight-loop bugs). Rust rewrite + tool safety + webapp chat là 3 xu hướng lớn.

## 2. Bảng so sánh hoạt động

| Dự án | Issues (Open) | PRs | Releases | Hot topic | Độ trưởng thành |
|-------|---------------|-----|----------|-----------|-----------------|
| **Hermes Agent** | 97 | 500 | 1 (canary) | Desktop redesign regression (#163051, 22💬) | 🔥🔥🔥 Production, breaking changes |
| **OpenClaw** | 136 | 500 | 2 (beta) | Claude CLI auth fail (#228360), transcript crash (#228389) | 🔥🔥🔥 High iteration, 2 beta/2 ngày |
| **NanoBot** | 24 | 34 | 0 | Context budget loop (#7448 → #7457 fix) | 🔥🔥 Stable, 27 fix/ngày |
| **Zeroclaw** | 9 | 50 | 0 | Tool recovery (#11911), webapp chat MVP (#13313) | 🔥🔥 Stability focus |
| **QwenPaw** | 10 | 16 | 0 | Context overflow 3.49M token (#9295) | 🔥 UX bugs + accounting crisis |
| **NanoClaw** | 0 | 4 | 0 | GitHub App auth (#4713), keyless MCP (#4714) | 🌱 Niche, low engagement |
| **PicoClaw** | 0 | 1 (closed stale) | 0 | — | 💀 Maintenance mode |
| **NullClaw/IronClaw** | 0 | 0 | 0 | — | 💀 Inactive |

## 3. Vị thế Hermes Agent

**Leader về scale:** 500 PR, cộng đồng lớn (desktop redesign 22 bình luận, mobile i18n 19 bình luận). Desktop-first strategy với Rust rewrite (#172721, 17 crate). **Canary channel** cho early testing.

**Pain points lớn:**
- Desktop redesign (#152168, 2026-12-02) gây regression wave: sessions orphaned, chat splits trapped, Settings nav loops (#163051 tracker)
- Mobile lag: English-only (#148341), voice broken (#171166), double-submit (#172606)
- Gateway performance: file search 5.1s → 0.7s (#165628), bounded reads (#144701)

**Strength:** Tool safety pre-screen (#172269), approval model, Rust perf rewrite, desktop native apps (DMG, MSIX). Canary release model filter risk trước stable.

**Weakness:** UX regressions nhiều sau big redesign, mobile platform bị bỏ rơi, session state bugs (compaction #155151, admission_conflict #155563).

## 4. Hướng kỹ thuật chung

### Rust rewrite wave
- **Hermes:** #172721 (17-crate, Rust 1.100+, Edition 2024)
- **Lý do:** Performance (file search 5.1s → 0.7s), memory safety, control

### Tool safety + approval model
- **Hermes:** Decision-model pre-screen (#172269, #172884), global restrictions persistence (#173425)
- **Zeroclaw:** PowerShell command allowlist (#12485), workspace file scoping (#12578)
- **Pattern:** Shift-left security vào tool call phase, không block ở execution

### Context budget crisis
- **QwenPaw:** #9295 — 42 msg → 3.49M token, compact disabled do undercount
- **NanoBot:** #7457 fix adaptive budget — scale theo model window + history
- **Root cause:** CJK token estimation 5-7× sai, media embedding không reclaim
- **Solution:** Dynamic output budget, aggressive compaction trigger

### Webapp chat + E2EE
- **Zeroclaw:** #13313 MVP (SQLite, E2EE optional), #13330 PWA shell
- **OpenClaw:** Bounded control reads (#144701), share gateway state (#168675)
- **Trend:** Self-host alternative cho Telegram/Discord, offline-first PWA

### Channel stability focus
- **OpenClaw:** Telegram/Matrix/Mattermost streaming fixes (#7357, #7378, #7379)
- **NanoBot:** WeCom/Feishu file collision (#7372, #7374), Telegram typing (#7476)
- **Zeroclaw:** Signal health reporting (#11955), message debounce (#11553)
- **Pattern:** Legacy platforms (email, WeChat) nhiều edge case, cần per-channel quirks

## 5. Điểm khác biệt

### Hermes vs OpenClaw
- **Hermes:** Desktop-native (macOS ARM64, Windows x64 builds), canary channel, Rust rewrite in progress
- **OpenClaw:** Iteration speed cao (2 beta/2 ngày), mobile focus (Android share #228364), gateway latency war (bounded reads #144701)
- **Strategy:** Hermes = desktop power users + Rust rewrite, OpenClaw = cross-platform + rapid fix

### NanoBot: UX polish king
- 27 fix merged 20/12 (7 WebUI, 6 channels, 3 providers)
- WebUI stable (sunset/paper backgrounds, topics panel, archived labels)
- Context budget adaptive (#7457) giải quyết GLM loop vô hạn (#7448)
- **Insight:** Không scale lớn như Hermes/OpenClaw nhưng **polish ở mức production**

### Zeroclaw: Tool + channel depth
- Tool recovery (#11911): preserve completed results qua retries, không re-execute
- Multi-message delivery (#13247): Discord/Matrix pre-tool narration
- Webapp chat stack (5 PR): E2EE, PWA, history retention, managed uploads
- **Insight:** Technical depth cao, focus correctness over velocity

### QwenPaw: Context crisis
- #9295 nghiêm trọng: 42 msg → 3.49M token, 68 lần timeout
- UI bugs nhiều: memory model picker loop (#9256, #9378), jerky scroll (#9375)
- 15+ PR size XXXL chờ review từ Oct-Nov (#9165 harness switching, #9207 background tasks)
- **Insight:** Ambition lớn (harness switching, reranker center) nhưng **foundation không ổn**

### NanoClaw: No-config integration
- GitHub App auth (#4713): bot chạy dưới `<app-slug>[bot]`, không cần user token
- Keyless MCP (#4714): Spork hosted sandbox (10 credits/tuần free)
- Task thread control (#4711): `--top-level` flag cho scheduled tasks
- **Insight:** Friction reduction strategy, **lower barrier-to-entry**

### PicoClaw/NullClaw/IronClaw: Dead zone
- PicoClaw: 1 PR stale (#3485 MiniMax-M4) đóng sau 15 ngày, 0 maintainer response
- NullClaw/IronClaw: 0 activity
- **Insight:** Không có cộng đồng = không có momentum

## 6. Mức độ trưởng thành cộng đồng

### Tier 1: Production-grade (Hermes, OpenClaw)
- **Engagement cao:** 22 bình luận (#163051), 19 bình luận (#148341)
- **Multi-channel:** Desktop redesign, mobile, gateway, tools
- **Release discipline:** Canary (Hermes), beta (OpenClaw)
- **Pain points visible:** Regression tracker, long-running perf issues (#185111 large session 19-25s)
- **Sign:** Cộng đồng demand quality, không silent accept bugs

### Tier 2: Stable niche (NanoBot, Zeroclaw)
- **Focused scope:** NanoBot = UX polish, Zeroclaw = tool correctness
- **Responsive:** 27 fix/ngày (NanoBot), tool recovery PR deep review (Zeroclaw)
- **Low noise:** Issue quality cao, không spam feature requests
- **Sign:** Mature users, biết priority, không demand everything

### Tier 3: Struggling (QwenPaw)
- **Tech debt visible:** Context accounting lỗi production (#9295)
- **Review backlog:** 15+ PR XXXL chờ từ Oct-Nov
- **UX complaints:** Issue template dài, bắt tiếng Anh (#9378 user phàn nàn)
- **Sign:** Ambition > execution capacity, cộng đồng frustrated

### Tier 4: Minimal/dead (NanoClaw, PicoClaw, Null/Iron)
- **NanoClaw:** 0 issue, 4 PR, 0 reaction → niche use case, internal tool vibes
- **PicoClaw:** Bot auto-close stale PR, maintainer không xuất hiện
- **Null/Iron:** 0 activity → abandoned hoặc private fork
- **Sign:** Không có network effect, không viral

## 7. Tín hiệu xu hướng

### 2027 Q1 predictions:

**Rust production switch (Hermes):**
- #172721 tracking main @ f3effc8d → expect stable switch Q1
- Rust 1.100+ Edition 2024 cho thấy long-term bet
- Perf wins clear (file ops 5.1s → 0.7s) → justify rewrite cost

**Context accounting overhaul (ecosystem-wide):**
- QwenPaw #9295 expose systemic undercount → mọi agent tool cần audit
- NanoBot #7457 adaptive budget = temporary fix, cần protocol-level solution
- **Predict:** OpenAI/Anthropic thêm server-side token tracking API, không trust client estimation

**Webapp chat vs platform channels:**
- Zeroclaw #13313 E2EE webapp, OpenClaw bounded gateway reads
- **Trend:** Self-host > third-party platforms (Telegram blocks, WeChat censors, Discord rate limits)
- **Predict:** Mọi agent framework ship native web client 2027, Telegram optional

**Tool safety standardization:**
- Hermes pre-screen (#172269), Zeroclaw allowlist (#12485), approval UI scattered
- **Need:** Industry standard cho tool approval UX, không phải mỗi agent tự build
- **Predict:** OpenAI/Anthropic ship reference approval UI, agents adopt

**Mobile platform divergence:**
- Hermes mobile broken (voice #171166, double-submit #172606, no i18n #148341)
- OpenClaw mobile focus (Android share #228364)
- **Insight:** Desktop-first agents (Hermes) treat mobile afterthought → lose mobile-first users → OpenClaw/NanoBot capture
- **Predict:** Hermes fix mobile Q1 hoặc lose ground

**Channel stability < new channels:**
- Bug fixes dominate (email #11750 autoresponders, WeChat #9368 tight-loop, Telegram #7476 typing)
- **Insight:** Legacy platform quirks = maintenance tax, không scale
- **Predict:** Agent frameworks drop niche channels (email, WeChat), focus webapp + major platforms (Telegram, Slack, Discord)

**Review backlog crisis (QwenPaw pattern):**
- 15+ PR XXXL chờ Oct-Nov → contributor burnout, fork risk
- **Predict:** QwenPaw lose contributors to Hermes/OpenClaw nếu không improve review velocity

**No-config integration win (NanoClaw #4713, #4714):**
- GitHub App auth, keyless MCP = zero friction
- **Predict:** Winner = agent với fewest setup steps, không phải most features

---

## Kết luận chiến lược

**Leaders:** Hermes (desktop power + Rust), OpenClaw (iteration speed + mobile)  
**Stable niche:** NanoBot (UX polish), Zeroclaw (tool correctness)  
**At risk:** QwenPaw (tech debt > feature velocity)  
**Dead:** PicoClaw, Null/Iron (no community = no future)

**Key insight 2026-12-20:** Desktop redesign regression wave (Hermes), context accounting crisis (QwenPaw), channel stability bugs = **foundation problems under growth pressure**. Winners 2027 = who fix foundation first, not who ship most features.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo phân tích OpenClaw — 2026-12-20

## 1. Tóm tắt hôm nay

20/12 rất bận: 2 beta release, 50+ PR mới, nhiều bug quan trọng được fix về auth, session state, Android share, transcript handling. Tập trung chính: sửa regression Claude CLI auth (#228360), transcript checkpoint crash (#228389), và nhiều cải tiến UX cho browser, Knowledge, voice.

## 2. Releases

### v2026.12.18-beta.2 (2026-12-19)
- **Gemini Helium** (`google/gemini-helium`) qua Google API key, có thinking levels minimal → xhigh
- Nhận NemoChonk Nano/Flash + Mistral 5 names, provider report đúng image input + reasoning dù chỉ list model ID
- Scheduled work tiếp tục sau Gateway restart

### v2026.12.16 (2026-12-19)
- 288 commits, 239 PR, 66 contributor
- Release notes + changelog đầy đủ

## 3. Tiến độ dự án

### PR nổi bật đã merge/sắp merge:

**Auth & Security:**
- #228464: Fix media model account mất khi chọn alias (`gemini-3-flash` vs `gemini-3-flash-preview`)
- #228360: **Regression P1** — Claude CLI 400 "third-party usage" trên 2026.12.15/16, nguyên nhân gốc từ auth profile routing
- #228413: `/tools` leak usage text trước khi check auth, fix bằng `defineAuthorizedToolsCommand`

**Session & State:**
- #228389: **P1 Crash** — Codex transcript checkpoint retry fail → OOM SQLite worker. Fix: bail fast
- #228328: Session controller claim release không timeout → abandoned run wedge `mailbox.claim` vĩnh viễn
- #228298: Audio transcript render inconsistent (4 cách khác nhau giữa Web dictation, Web upload, Telegram audio). PR thống nhất UI

**Browser & Tools:**
- #218594: Agent yêu cầu user sign in ngay tab hiện tại (không gửi password qua chat)
- #228486: First search với external plugin block Gateway >2s, fix bằng async plugin load
- #228397: WhatsApp mentions stale khi group membership thay đổi, fix cache logic

**UX Improvements:**
- #228364: Android share sheet nhận OpenClaw để gửi chat export (WhatsApp .zip/.txt)
- #228382: Send recordings tới Gemini + dictate trên text-only models
- #228484: Chat link-only được rename theo first reply (không còn "Openclaw pull 12345" vô nghĩa)
- #228485: `openclaw update` show progress "Checking database compatibility" (không silent nữa)

**Performance:**
- #228477: Skip repeat cleanup scans cho archived chats lớn (65k+ rows)
- #228478: Transcript append từ 3 worker requests → 1

## 4. Điểm nổi bật cộng đồng

**Nhiều bình luận (>10):**
- #185111 (34💬): Large session context read scan full transcript trước khi apply limits → 19-25s
- #181662 (26💬): `npm update` giữ Gateway stopped ~19 phút mỗi release
- #150238 (22💬): Skill Workshop Experience Review cần skip policy cho oversized sessions
- #211588 (14💬): Plugin loads recopy toàn bộ packages + deps lên main thread → 2.5-11.7s stalls

**Vấn đề người dùng quan tâm:**
- iOS APNs relay registration không hoạt động (#146791, 11💬)
- Mid-turn context maintenance invalidate prompt cache (#209249, 10💬)
- Gateway update cleanup không retire pre-startup-migration backups (#198514, 6💬)

## 5. Ổn định & Bugs

### Critical bugs đang fix:
- **P0:** iOS APNs relay (#146791) — app pair OK nhưng không publish registration
- **P0:** Browser bootstrap không có self-service link (#159660)
- **P0:** macOS app Reload không clear WKWebView cache (#228040) → JS import failed

### P1 bugs:
- #227551: Per-agent `tools.deny` không remove MCP tools (regression 2026.12.15)
- #225369: Watchdog abort turn → auto-retry dù tools đã chạy, process không stop
- #228360: Claude CLI regression auth (đã nêu trên)
- #214687: Codex harness thread locked "already has active writer" sau `openclaw update` restart
- #131166: Pending operator approvals bị reclaim như stalled replies

### P2 bugs nhiều:
- Context/cache issues: #185111, #209249
- Plugin/registry: #211588, #218404
- Database/migration: #216984, #211218
- WhatsApp: #186914, #228397

## 6. Yêu cầu tính năng

**Mới đề xuất:**
- #228348: Voice call optional "processing" sound khi agent thinking
- #228363: Android share OpenClaw trong share sheet cho chat export
- #209246: Audio-capable models nghe voice notes gốc (giữ transcript bên cạnh)

**Đang thảo luận:**
- #159660: Self-service browser pairing từ Control UI (không cần terminal)
- #167341: Override user-facing copy cho classified model failures
- #198002: Shared browser tabs biến mất khi Chrome blocks debugger

## 7. Phản hồi người dùng

### Trải nghiệm tích cực:
- Voice Wake + Android share sheet PR được community ủng hộ
- Browser sign-in flow (#218594) giải quyết pain point lớn

### Frustrations:
- **Gateway update thời gian chết**: 19 phút downtime (#181662), không có progress feedback
- **Large session slowness**: Context reads quét full transcript (#185111)
- **Plugin performance**: Recopy packages mỗi load (#211588)
- **Auth confusion**: Model aliases làm mất account (#228464), Claude CLI regression (#228360)
- **Audio UX inconsistency**: 4 loại transcript rendering khác nhau (#228135)

### Documentation feedback:
- #226234: Giải thích rõ khi nào local plugin archive qualify cho agent activation

## 8. Backlog & Roadmap

**Immediate priorities (nhiều P0/P1):**
- Fix iOS APNs relay registration (P0)
- Resolve Claude CLI auth regression (P1)
- Address Codex transcript checkpoint crashes (P1)
- Fix MCP tools.deny bypass (P1)

**Performance focus:**
- Large session optimization (#185111, #150238)
- Plugin registry caching (#211588)
- Update downtime reduction (#181662)

**UX improvements pipeline:**
- Browser self-service pairing (#159660)
- Android share sheet (#228363, #228364)
- Voice call "thinking" sound (#228348)
- Consistent audio transcript rendering (#228298, merged)

**Maintenance:**
- Database migration backups cleanup (#198514)
- Context compaction edge cases (#228372)
- Vitest 5.1.2 upgrade (#218040)

**Notable "stale" issues cần product decision:**
- #150238: Skill Workshop skip policy
- #167341: Override model failure copy
- #195256: Usage footer deduplication
- #198002: Browser tab disappearance

---

**Xu hướng:** Team đang cân bằng stability (nhiều auth/session bugs) và UX polish (Android share, voice, browser sign-in). Release frequency cao (2 beta trong 2 ngày) cho thấy iteration nhanh. Performance issues (#185111, #211588) là technical debt lớn cần giải quyết.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot 2026-12-20

## 📊 Tóm tắt hôm nay

Ngày fix bugs lớn với **27 PR merged** (20+ fixes về WebUI, channel, provider). Không có release. Hoạt động chủ yếu là ổn định hóa: sửa lỗi Telegram/WeCom/Matrix streaming, cải thiện UX WebUI, tối ưu context budget cho LLM.

---

## 🚀 Releases

Không có.

---

## 📈 Tiến độ dự án

### PRs merged quan trọng

**WebUI UX polish** (7 PRs):
- #7467: Sunset/Paper background sửa hiển thị mobile
- #7464: Topics panel không còn đẩy composer lên xuống
- #7465: Archived actions không đè lên labels nữa
- #7462: Search result giữ trong viewport khi resize
- #7461: Sunset landscape liên tục phía sau chat

**Channel fixes** (6 PRs):
- #7355: Email reply headers đúng thread (trước gửi nhầm In-Reply-To)
- #7357: Telegram streaming không mất text khi edit returns "not modified"
- #7378: Matrix channel status báo đúng khi login fail
- #7379: Mattermost `/trigger` trong thread bị nhầm là chat message
- #7359: Matrix file upload error giờ raise thay vì im lặng

**Agent & Provider** (3 PRs):
- #7457 ⭐: Output budget adaptive theo model context (fix #7448 GLM infinite loop)
- #7471: DeepSeek search query giờ chấp nhận 10K chars (trước chỉ 128)
- #7456: Dream skill format thống nhất (trigger vào description)

**Core stability** (3 PRs):
- #5357: Session delete giờ cancel turn trước
- #6681: Native continuation replay passive history (SDK import)
- #7133: Model discovery không leak API keys qua fallback endpoints

**Performance** (2 PRs):
- #7458: Remove dead code, reuse cursor history
- #7453: Usage/Updates/Marketplace cache data, không reload vô ích

### PRs đang mở

- #7444 ⭐: Plugin framework cho interactive pages + background tasks
- #7463 ⭐: LAN QR pairing cho mobile clients
- #5234: Meta-Search Tool (mst-python) aggregator
- #4919: Telegram custom Bot API base URL

### Issues mới

**Channel bugs** (mở):
- #7476: Telegram typing indicator trong topic hiện nhầm chỗ
- #7474: `exec` reject URL khi container có proxy
- #7475: Telegram topic title dùng chat model thay vì model rẻ
- #7470: WeCom tool hints loading animation không dừng
- #7372, #7374: Feishu/WeCom file trùng tên ghi đè nhau

**Đã sửa**:
- #7448: AgentRunner truncated tool calls loop vô hạn → đã fix #7457
- #7445: DeepSeek search 128 char limit → fix #7471

---

## 🔥 Điểm nổi bật cộng đồng

**#7448** (3 comments): @gola báo GLM-5.3 36 requests x 8192 tokens, không final answer. Root cause: output budget cứng. → Fix #7457 adaptive budget (p1).

**#7469** (1 comment): @Kenneth-Pan đề xuất guide credits trial cho third-party API (OpenRouter/Anthropic). Maintainer từ chối (không unpaid promo).

---

## 🐛 Ổn định & Bugs

### Fixed hôm nay
- **Context exhaustion** (#7457): Output budget giờ scale theo model + context còn lại
- **Streaming stability**: Telegram #7357, WeCom #7356, Matrix #7359
- **Thread/reply headers**: Email #7355, Mattermost #7379
- **Data loss prevention**: Session delete #5357, file overwrites #7372/#7374

### Open
- Feishu/WeCom file name collision (#7372, #7374) → cần unique path
- Telegram typing indicator trong topic (#7476)
- WeCom tool hints animation (#7470)

---

## ✨ Yêu cầu tính năng

**Plugin system** (#7444): Interactive pages + background agents cho memory/task board plugins. Đang review.

**LAN pairing** (#7463): QR code cho mobile clients, không leak gateway secret. Đang review.

**Meta-search** (#5234): Aggregator DuckDuckGo/Google/Brave. Đang review lâu (từ Aug).

**Telegram custom API** (#4919): Self-hosted Bot API server. Đang review lâu (từ Jul).

---

## 💬 Phản hồi người dùng

**Positive**:
- WebUI UX stabilization được đánh giá cao (7 UI fixes merged)
- Context budget fix (#7457) giải quyết pain point lớn

**Concerns**:
- File collision bugs (Feishu/WeCom) có thể mất data
- Telegram typing indicator lỗi ảnh hưởng UX topic feature mới
- 2 PR lớn (meta-search #5234, custom Telegram #4919) pending 4-5 tháng

---

## 🗓️ Backlog & Roadmap

**High priority** (đang review):
- Plugin framework (#7444)
- Mobile pairing (#7463)
- Output budget adaptive (#7457 merged)

**Medium** (pending review):
- Meta-search provider (#5234, 5 tháng)
- Telegram custom API (#4919, 5 tháng)

**Low** (open issues):
- Feishu/WeCom file collision
- Telegram typing/topic title minor bugs

**Pattern**: Team focus bug fixes + UX polish. Feature PRs pending lâu (4-5 tháng). Có thể thiếu reviewer hoặc priority thấp.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo phân tích Zeroclaw - 2026-12-20

## 1. Tóm tắt hôm nay

Zeroclaw đóng 4 PR quan trọng: hỗ trợ video Qwen (#12578), sửa lỗi PowerShell email CLI (#12485), thêm SpecStream search (#12994), và fix SQLite memory overwrite (#13310). Hoạt động chính tập trung vào stability fixes, channel improvements (webapp chat PWA, Signal health), và runtime optimization (thinking levels, tool streaming).

## 2. Releases

Không có release mới trong 24h.

## 3. Tiến độ dự án

**Merged PRs (4):**
- #12578: Qwen video support - gửi MP4 qua `video_url` base64, scope file reads vào workspace
- #12485: Fix PowerShell `@` rejection - cho phép email args trong allowlisted commands
- #12994: SpecStream search provider - tier 1 speed, structured outputs
- #13310: Fix SQLite memory bug - `superseded_by` link giờ cleared khi reuse key

**Active critical work:**
- #11911 (tool recovery): Preserve completed tool results qua retries, prevent re-execution
- #13247 (multi-message): Deliver pre-tool narration trên Discord/Matrix bằng cách flush trước `\n\n`
- #12992 (whitespace): Normalize seams giữa tool-call rounds (trim trailing newlines)
- #13481 (Anthropic effort): Apply profile thinking level vào Claude bridge turns

**Webapp chat expansion (5 PRs stacked):**
- #13313: Base MVP - self-hosted chat, SQLite store, E2EE optional
- #13330: PWA shell - service worker, install prompt, offline capability
- #13316: History retention - 24h default, 1h-7d range
- #13315: Markdown render - safe subset (bold/italic/code/lists)
- #12181: Document upload - managed files, `FileId` refs

## 4. Điểm nổi bật cộng đồng

**Top issues:**
- #11553 (6 comments): Merge split inbound messages - per-channel debounce, preserve attachments (Signal forwards)
- #12005 (5 comments, closed): PowerShell `@` rejection broke mail CLI - fixed by #12485
- #12181 (4 comments): Web managed uploads - phase 2 of #9488, cần cho production webapp use
- #11917 (3 comments): Web chat không nhận cron results cho đến khi reply - gateway streaming bug

**User pain points:**
- Webapp chat thiếu document attach (#12181) và voice input (#12459, blocked)
- Signal listener health không exposed (#11955) - `/health` endpoint và dashboard status cần sync
- Cron recursion guard thiếu (#13522) - `cron_run` trong prompt-cron job tạo loop
- `HEARTBEAT_OK` sentinel leak (#13521) - WeChat và prompt-cron vẫn gửi raw text

## 5. Ổn định & Bugs

**Fixed bugs:**
- PowerShell email CLI unusable (#12005/#12485) - `@` regex too strict
- SQLite memory superseded overwrite (#13310) - `superseded_by` link persist khi không nên
- FTS rebuild claim (#13512) - in progress, avoid "rebuilt" claim khi 0 re-embeddings

**Active bugs:**
- #11917: Web SSE không push events until first user reply - race trong gateway subscription
- #13522: Cron recursion - `cron_run` tool trong prompt-cron job không có depth guard
- #13521: Heartbeat sentinel leak - `HEARTBEAT_OK` delivered verbatim thay vì suppressed

**Reliability improvements:**
- #11911: Tool recovery - preserve completed results, bounded retries
- #12511: Cron polling - keep polling while jobs run thay vì block batch
- #11843: Nostr gift-wrapped acks - optional reaction confirmation cho NIP-17 DMs

## 6. Yêu cầu tính năng

**High priority:**
- #12181: Web managed document upload - attachments stored once, referenced by `FileId`
- #11955: Signal listener health reporting - `Channel::listener_health()` impl
- #13345: SOP cron timezone - IANA tz support cho DST-aware scheduling
- #11553: Per-channel message debounce - merge split messages (Signal forwards + comments)

**Medium priority:**
- #12459: Browser voice for OIDC sessions (blocked - cần security review)
- #13124: Auto thinking level - pick từ request difficulty (low/medium/high)
- #13125: Send thinking level as reasoning effort - OpenAI `reasoning_effort` param
- #11577: Model route subagent - spawn child trên specific `[[model_routes]]` entry

## 7. Phản hồi người dùng

**Pain points:**
- Email channel answer autoresponders (#11750) - out-of-office loops
- Email attachments không persist (#11746) - bytes only, `text/*` dropped
- Locale fallback broken (#11774) - `fr-FR` không match `fr/` catalogue
- Truncated workspace file instructions conflict (#11772) - header vs footer mismatch

**Positive traction:**
- Webapp chat MVP (#13313) - E2EE alternative to Telegram
- Markdown support (#13315) - safe subset, no raw `**bold**` shown
- PWA capability (#13330) - install prompt, background sync

## 8. Backlog & Roadmap

**Near-term (v0.9.1 scope):**
- #12511: Cron polling fix - release blocker
- #11911: Tool recovery - stability critical
- Webapp chat stack (#13313-#13330) - 5 PRs ready for review

**Medium-term:**
- #10407: Persistent session attachments - large refactor, 20+ files
- #11577: Subagent model routing - security-sensitive, needs policy review
- #13124/#13125: Thinking level automation - profile-based effort selection

**Research/investigation:**
- #11403: Codex prompt-cache affinity - manual testing needed
- #12459: OIDC voice - blocked on security review
- Signal/Nostr channel improvements - health reporting, ack reactions

**Security focus:**
- PowerShell command grammar hardening (#12485 merged)
- Workspace file truncation instructions (#11772)
- Email autoresponder loops (#11750)
- Cron recursion guards (#13522)

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo Phân tích PicoClaw - 2026-12-20

## 1. 📊 Tóm tắt hôm nay

Hoạt động yên ắng. Một PR cũ (#3485) về tích hợp MiniMax-M4 bị đóng do stale. Không có issue, release, hay PR mới. Dự án đang trong giai đoạn ít hoạt động hoặc nghỉ lễ cuối năm.

## 2. 🚀 Releases

Không có release mới.

## 3. 📈 Tiến độ dự án

**Pull Request đóng:**
- **#3485** - Thêm hỗ trợ MiniMax-M4 vào direct provider
  - Tác giả: @octo-patch (bot/automation)
  - Lý do đóng: stale (không hoạt động từ 2026-12-04)
  - Nội dung: Fix lỗi direct MiniMax provider bỏ `thinking_level` khi build request cho MiniMax-M4, và loại bỏ reasoning khi trả tool result
  - Trạng thái: PR bị bỏ hoang 15 ngày, không merge

**Xu hướng:**
- Dự án có hệ thống auto-close PR stale
- Không có contributor nào review/tiếp tục PR này → có thể thiếu maintainer active hoặc tính năng không ưu tiên

## 4. 💬 Điểm nổi bật cộng đồng

Không có tương tác cộng đồng đáng chú ý. PR #3485 có 0 reaction, không có comment từ maintainer hoặc user khác.

## 5. 🐛 Ổn định & Bugs

Không có bug report mới. PR #3485 đề cập bug cũ trong MiniMax-M4 integration nhưng không được fix do bị đóng.

**Vấn đề chưa giải quyết:**
- MiniMax-M4 reasoning bị strip khi trả tool result
- `thinking_level` bị bỏ qua trong request

## 6. ✨ Yêu cầu tính năng

Không có feature request mới. PR #3485 đề xuất thêm MiniMax-M4 vào preset list và launcher suggestion nhưng không được merge.

## 7. 👥 Phản hồi người dùng

Không có feedback từ user trong 24h qua.

## 8. 🗺️ Backlog & Roadmap

Không có thông tin về roadmap. Dựa vào PR bị stale, có thể:
- MiniMax-M4 integration vẫn trong backlog nhưng không priority cao
- Dự án đang tập trung vào direction khác hoặc tạm ngưng phát triển

**Dấu hiệu cần lưu ý:**
- 15 ngày không có hoạt động PR/issue
- Bot tự đóng PR mà không có maintainer check
- Có thể dự án trong giai đoạn maintenance mode hoặc holiday break

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 2026-12-20

## 1. Tóm tắt hôm nay

Ngày tích hợp: 4 PR mới tập trung mở rộng khả năng tích hợp bên ngoài (GitHub App auth, remote MCP sandbox keyless) và cải thiện task scheduling UX. Không có issue mới. Một PR đã merge (task thread control).

## 2. Releases

Không có release.

## 3. Tiến độ dự án

**PR đáng chú ý:**

- **#4713 - GitHub App authentication** 🔐  
  Cho phép channel chạy dưới danh nghĩa GitHub App (`<app-slug>[bot]`), không cần tài khoản user riêng. Giải quyết vấn đề factory hiện chỉ đọc `GITHUB_TOKEN`. Giảm friction setup, tăng tính chuyên nghiệp khi bot tương tác.

- **#4714 - Spork remote MCP skill** 🛠️  
  Thêm `/add-spork-tool` cho keyless access tới Spork hosted MCP sandbox (10 credits/tuần free). Mô phỏng theo `/add-tavily-tool`. Mở rộng skill ecosystem không cần user tự host infra.

- **#4711 - Task top-level flag** ✅ [CLOSED]  
  Thêm `--top-level` flag cho `ncl tasks create` để reply ngoài thread gốc thay vì trong thread. Default giữ nguyên (reply trong thread). UX improvement cho scheduled tasks.

- **#4712 - Agent image refresh** 🤖  
  Bot tự động bump hardened image từ `v2026.11.0` → `v2026.11.0-20261219T0739`. Maintenance thường kỳ.

**Xu hướng:**

- Push mạnh vào **no-config integrations**: GitHub App, keyless MCP access → giảm barrier-to-entry
- Task scheduling flexibility tăng (thread control)
- Image rebuild automation hoạt động ổn định

## 4. Điểm nổi bật cộng đồng

Không có PR/issue nào có high engagement (comment, reaction) trong 24h. Activity đến từ core contributors (@amarcin-ai, @droplister, @Koshkoshinsk).

## 5. Ổn định & Bugs

Không phát hiện bug report mới. #4713 fix friction point (GitHub auth pattern cũ bắt buộc user account) → cải thiện stability của GitHub channel.

## 6. Yêu cầu tính năng

- **Keyless third-party integrations** (đang triển khai qua #4714 - Spork MCP)
- **Task posting flexibility** (đã ship qua #4711)

Không có feature request mới trong 24h.

## 7. Phản hồi người dùng

Không có discussion/feedback từ end-user trong dữ liệu. Activity chủ yếu internal development.

## 8. Backlog & Roadmap

Dựa trên PR pattern:

- **Near-term:** Hoàn thiện GitHub App auth (#4713), merge Spork MCP skill (#4714)
- **Trend:** Mở rộng skill marketplace với zero-config hosted services (theo mô hình Tavily/Spork)
- **Infrastructure:** Agent image automation đã stable, có thể tăng tần suất refresh

Không có roadmap công khai trong dữ liệu.

---

**Nhận định:** Dự án trong giai đoạn **polish integrations**, tập trung giảm setup friction và mở rộng skill ecosystem. Activity ổn định nhưng engagement cộng đồng thấp trong snapshot 24h này.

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

# Báo cáo QwenPaw - 2026-12-20

## 📊 Tóm tắt hôm nay

Không có release. 10 issue mới (8 open, 2 closed), 16 PR hoạt động. Tập trung chính: sửa lỗi context accounting gây tràn token (issue #9295), fix UI loop trong memory model picker (#9256, #9378), cải thiện UX cho Console streaming.

## 🚀 Releases

Không có.

## 🔧 Tiến độ dự án

**PR chính đang review:**

- **#9165** (size/XXXL): Switch execution Harness trong chat - cho phép chuyển giữa built-in agent, Codex, Claude Code trong 1 conversation
- **#9207** (size/XXXL): Background task lifecycle hoàn chỉnh - thêm ownership, persistence, cancellation, artifacts
- **#8472** (size/XXXL): Reranker model center với multi-query precision test, auto-verify

**PR merged/closed hôm nay:**

- **#9372**: Fix model picker loop - thay #9343, stabilize selector bằng cách memoize callbacks
- **#9296**: Clear input ngay sau send, consume draft (#9293)
- **#8846**: Document envs merge/replace semantics
- Closed 4 PR first-time-contributor cũ (#4177-4180) - testing, audio file, async I/O, replace MD5 → SHA256

**Xu hướng:** Nhiều PR size XL-XXXL chờ review lâu (từ Oct-Nov). Focus gần đây vào Console UX polish và memory/retrieval stability.

## ⭐ Điểm nổi bật cộng đồng

**#9295** (👍 0, 4 comments): Bug nghiêm trọng - context accounting sai 5-7× với CJK text, session 42 msg → 3.49M tokens (13× model window), 68 lần timeout. Compact trigger bị vô hiệu hoá do estimator undercount. Version 2.3.0.post1 đã có #7965 media reclaim nhưng vô dụng vì compact không bao giờ trigger.

**#9368** (👍 1): WeChat channel 0.1.2 - getupdates errcode=-14 gây tight-loop ~25 req/s, flood logs, không trigger QR re-auth.

## 🐛 Ổn định & Bugs

**Critical:**
- #9295: Context accounting undercount → unbounded growth, compact disabled
- #9377: Stale session model override (disabled provider) brick conversation
- #9368: WeChat tight-loop on session timeout

**UI bugs:**
- #9256, #9378: Memory model picker loop ~100ms, list flashing - fixed by #9372
- #9376: Decision compaction không bao giờ drop (ReMe phrasing issue) - closed for review later

**Runtime:**
- #8770: Reject chats during background startup - prevent half-initialized agent hang
- #9370: Tolerate null token usage từ OpenAI-compatible endpoints

## 💡 Yêu cầu tính năng

- **#9373**: Thêm sort button cho skill pool data lists
- **#9367** (closed): Đề xuất 3-column layout như OCTOP (left menu, center chat list, right detail)
- **#9375**: Smooth eased scroll khi streaming reply
- **#9374**: Optional smooth text reveal (character-level pacing) thay vì chunk bursts
- **#8628**: Model fallback metadata trong chat response (4 fields: model_used, model_requested, fallback_reason, fallback_sequence)
- **#8476**: Per-job thinking_level cho cron jobs

## 👥 Phản hồi người dùng

- #9373: "技能池这些会出现大量数据列表位置增加排序按钮吧" - cần sort cho large lists
- #9378: "说真的反馈个问题还要填一大堆内容，还都得是英文，真烦" - phàn nàn issue template quá dài, bắt tiếng Anh
- #9367: Web UI khó dùng, muốn 3-column như OCTOP
- #9295: Production deployment thực tế gặp 3.49M token overflow

**Pain points phổ biến:** UI UX chưa polish (picker flashing, jerky scroll), context management không đáng tin ở scale, channel plugins stability.

## 📋 Backlog & Roadmap

**In progress (size XXXL):**
- Harness switching (#9165)
- Background task lifecycle (#9207)
- Reranker model center (#8472)

**Waiting merge:**
- 15+ PR từ Oct-Nov chưa merge (testing, audio support, async I/O, security hardening)

**Tech debt:** Context accounting overhaul cần thiết (#9295 expose 3 compounding bugs), model selection persistence (#9377), channel error handling (#9368).

Không có public roadmap. Backlog lớn, review chậm cho XXXL PRs.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*