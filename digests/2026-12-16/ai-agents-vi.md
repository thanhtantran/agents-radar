# Bản tin Hệ sinh thái Hermes Agent 2026-12-16

> Issues: 124 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-16 02:00 UTC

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

# Báo cáo Hermes Agent — 2026-12-16

## 1. Tóm tắt hôm nay

Release canary mới (v1.0.4). Team focus vào Desktop stability, session management bugs, và prompt-cache perf. High activity: 50 issues, 30 PRs active.

## 2. Releases

**v1.0.4+canary.20261215T065603Z** (2026-12-15)
- Desktop builds: macOS ARM64, Windows x86-64
- Canary channel — testing ground cho stable

## 3. Tiến độ dự án

**Hot fixes đang merge:**
- #170799: delegation failure report bị mất khi manual dispatch fail
- #170784: rejected delegations replay loop — worker retry ID đã refuse
- #170794: `prompt_cache_generation()` count slow (no index on `compacted`)
- #170748: trigram FTS backfill crash — INSERT dùng `tool_name` column không tồn tại
- #170790: Desktop boot fail khi gateway cold start > 60s; thêm recovery cho remote connections
- #170796: test lock leak — SQLite writer không close trước reopen

**Features mới:**
- #170775: exclude meeting sessions from auto-discovery (tagged recall control)
- #170685: Desktop in-person meeting notes + local recording với consent flow
- #169921: session-control API — plugins list/pause running turns
- #170774: Desktop image correction markup — mark spots, send all corrections together

**Desktop regression tracking (#163051):**
- #170752: auto-scroll bottom break
- #168326: rendered reply vanish at turn end
- #166351: persisted assistant messages drop from transcript
- #170422: sidebar expanded project hide new sessions after "Show more"
- #170621: `TranscriptRowKeys.resolve()` duplicate React keys → orphaned DOM nodes

**Compression issues:**
- #169875: iterative summary snowball — previous summary re-inject up 160K chars
- #163357: prompt cache break at 30/60min, DeepSeek hold ~90min
- #141460: `execute_code` failure outcomes lost in compacted stubs

## 4. Điểm nổi bật cộng đồng

**Top interaction issues:**
- #163051 (18 comments, 👍4): Desktop redesign regression tracker — gom 10+ UX bugs
- #158538 (29 comments): Proactivity — Hermes tự schedule jobs từ user mentions
- #137924 (30 comments): Google Workspace token route cho plugins

**User pain points:**
- Desktop transcript stability (vanishing messages, duplicate renders, scroll breaks)
- Gateway session admission conflicts after reset
- Remote connection recovery slow/fail

## 5. Ổn định & Bugs

**Critical (P1):**
- #143653: `chat -q` fail từ kanban/cron worker — session source label reject
- #147820: WeChat gateway restart pause FIFO conversation — 18h silence

**High-priority (P2) đang fix:**
- #170750: aux reasoning-floor recovery không fire qua router relay
- #170699: Bot Chat refuse cron delivery sau auto-reset (admission_conflict)
- #170694: Discord-linked session model switch không update gateway
- #167667: Claude prompt-cache keep-alive send shorter prompt → repeated writes
- #159376: reasoning model healthy stream killed by wall-clock watchdog

**Performance:**
- #163987: prompt-cache generation lookup mỗi inactive row (seconds + 100MB reads)
- #160495: Desktop Archive pagination re-fetch offset 0 mỗi page (250 requests cho 10k rows)
- #170786: `session.usage` refresh Nous portal mỗi call

## 6. Yêu cầu tính năng

**Hot requests:**
- #158538 (P3): Proactive job scheduling — agent tự setup reminders/tasks
- #170665 (P3): Structured Context Renewal — agent-authored session succession alternative to in-place compression
- #170370 (👍1): Live desktop copilot (voice + real-time screen), Skydive-style
- #169352 (👍1): Configurable spoken-reply length cap (fixed 60 words today)
- #165394: Desktop setting disable edge-hover sidebar reveal

## 7. Phản hồi người dùng

**Desktop UI/UX:**
- Sidebar hover reveal annoying (dual-monitor setup)
- Session disappear from expanded projects
- Transcript auto-scroll unreliable

**Gateway/sessions:**
- Remote connection recovery chậm, timeout 60s không đủ cho MCP cold start
- Bot Chat admission conflicts sau reset block cron deliveries
- Discord model switch không propagate

**Performance gripes:**
- Long session operations (archive pagination, prompt-cache count) chậm
- Unnecessary OAuth account refreshes (Nous portal spam)

## 8. Backlog & Roadmap

**Near-term focus (infer từ PR labels):**
- Desktop stability — resolve #163051 regression cluster
- Session management — admission/routing/recovery fixes
- Prompt-cache optimization — indexing, TTL accuracy
- Gateway resilience — boot timeout, remote recovery

**Medium-term (feature PRs open):**
- Proactive scheduling (#158538)
- Context engine plugin interface (#170665)
- Live copilot mode (#170370)
- Meeting notes + local recording (#170685)

**Plugin ecosystem:**
- Catalog bumps active: opendockit 0.4.3, hermes-mesh 2.1.1, supersearch 0.13.1
- New entries: capability-leases, datalyst

---

**Status:** High velocity. Desktop client polish + core stability fixes dominate. Performance optimization và feature expansion parallel track. Canary channel active.

---

## So sánh hệ sinh thái chéo

# Báo cáo So sánh Hệ sinh thái AI Agent — 2026-12-16

## 1. 🌐 Tổng quan hệ sinh thái

Hệ sinh thái AI agent hôm nay cho thấy **sự phân tầng rõ rệt** giữa các dự án production-grade và experimental:

**Nhóm dẫn đầu** (Hermes Agent, OpenClaw, NanoBot): velocity cao (500 PR), release thường xuyên, focus stability + UX polish. Desktop client, multi-channel, session management là battlefield chính.

**Nhóm niche** (ZeroClaw, QwenPaw): focus platform-specific (ZeroClaw: private deployment, QwenPaw: CJK optimization). Activity vừa phải nhưng targeted.

**Nhóm experimental** (NanoClaw, PicoClaw): security hardening, niche integration. Activity thấp, chưa rõ product-market fit.

**Nhóm đóng băng** (NullClaw, IronClaw): không hoạt động → abandoned hoặc private fork.

---

## 2. 📊 Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Engagement¹ | Velocity² | Focus Area |
|-------|--------|-----|----------|-------------|-----------|------------|
| **Hermes Agent** | 124 | 500 | 1 | ⭐⭐⭐⭐ | 🔥🔥🔥 | Desktop UX, session stability, prompt-cache |
| **OpenClaw** | 121 | 500 | 2 | ⭐⭐⭐⭐ | 🔥🔥🔥 | iOS auth, session state, large-context perf |
| **NanoBot** | 20 | 50 | 0 | ⭐⭐⭐ | 🔥🔥 | WebUI refactor, streaming channels, desktop polish |
| **ZeroClaw** | 27 | 50 | 0 | ⭐⭐ | 🔥 | Security scoping, Windows support, multi-user authz |
| **QwenPaw** | 20 | 50 | 1 | ⭐⭐⭐ | 🔥🔥 | CJK context bug, Mobile Web App, plugin API |
| **NanoClaw** | 4 | 12 | 0 | ⭐ | 🔥 | Container security, async bugs, type safety |
| **PicoClaw** | 0 | 2 | 0 | - | - | Telegram flood control (stale) |
| **NullClaw** | 0 | 0 | 0 | - | - | Không hoạt động |
| **IronClaw** | 0 | 0 | 0 | - | - | Không hoạt động |

¹ **Engagement**: comment count, reactions, community discussion  
² **Velocity**: PR merge rate, release cadence

---

## 3. 🎯 Vị thế Hermes Agent

**Leader trong production stability:**
- Highest velocity: 50 issues + 30 PRs active mỗi ngày
- Release canary thường xuyên (v1.0.4+canary)
- Desktop redesign regression tracker (#163051) gom 10+ UX bugs → systematic quality tracking

**Strength:**
- **Session management architecture** phức tạp nhất: delegation failure report, rejected replay loop, admission conflicts
- **Prompt-cache optimization** sâu: generation count slow, TTL accuracy, compression issues
- **Desktop client polish**: auto-scroll, transcript persistence, sidebar UX

**Pain points:**
- Large session performance chưa tối ưu (#185111: 19-25s scan full transcript)
- Context compression bug (#169875: summary snowball 160K chars)
- Gateway remote connection recovery chậm (#170790: 60s timeout không đủ)

**Vị trí:** **Mature production platform** với focus vào **enterprise stability** (long session, multi-channel, delegation). Trade-off: complexity cao → nhiều edge case.

---

## 4. 🔧 Hướng kỹ thuật chung

**4 trend lớn:**

### a) **Session State Management** (5/9 dự án)
- Hermes: delegation loops, admission conflicts
- OpenClaw: session state corruption, message loss
- NanoBot: WebUI client core refactor cho reconnect handling
- ZeroClaw: config flush race, emergency stop chỉ CLI-side
- QwenPaw: compact trigger bug → context explosion

→ **Insight:** Session state là **hardest problem**. Distributed state + async + UI sync → race conditions everywhere.

### b) **Desktop Client Wars** (Hermes, OpenClaw, NanoBot)
- Hermes: redesign regression tracker, transcript stability
- OpenClaw: Side Chat iOS, steering mid-turn
- NanoBot: toolbar layout, local project document open

→ Platforms chuyển từ **web-first** sang **native-first**. Mobile parity (OpenClaw iOS, QwenPaw Mobile Web App) là next wave.

### c) **Prompt Cache Optimization** (Hermes, OpenClaw)
- Hermes: generation count slow, TTL break at 30/60min
- OpenClaw: cache prefix churn 5 patterns → 21.3M token waste

→ **Cost optimization** trở thành P0. Large session với cache không tốt = **production killer**.

### d) **Multi-Channel Stability** (NanoBot, ZeroClaw)
- NanoBot: streaming bugs trên 6 channels (Telegram, WeChat, Email, Matrix)
- ZeroClaw: Telegram approval callback, MCP HTTP notification

→ Channel abstraction **leaky**. Mỗi platform có quirks riêng (Telegram flood control, WeChat reply threading, Email In-Reply-To).

---

## 5. 🔀 Điểm khác biệt

### Chiến lược sản phẩm:

| Dự án | Target User | Moat | Trade-off |
|-------|-------------|------|-----------|
| **Hermes** | Enterprise dev teams | Session complexity + delegation | High learning curve |
| **OpenClaw** | Power users | Feature velocity | Stability issues (iOS auth, state) |
| **NanoBot** | Developers | Multi-channel breadth | Per-channel bugs |
| **ZeroClaw** | Security-conscious orgs | Private deployment + tool scoping | Smaller community |
| **QwenPaw** | CJK markets | CJK optimization + plugin API | Context accounting bugs |

### Tính năng khác biệt:

**Hermes:**
- Proactive scheduling (#158538): agent tự setup reminders
- Structured Context Renewal (#170665): agent-authored session succession
- Meeting notes + local recording (#170685) với consent flow

**OpenClaw:**
- Side Chat iOS (#220405): hỏi mid-task không ngắt agent
- Steering mid-turn (#218270): sửa lệnh real-time
- Download local model từ UI (#212713)

**NanoBot:**
- Text-to-speech (#4010): voice output (đang request nhiều)
- Spicrawl MCP preset (#7344): web scraping, cloud browser

**QwenPaw:**
- Pluggable session storage (#9154): SQLite default, plugin custom backend
- Switchable Harness (#9165): 1 chat chạy built-in/Codex/Claude Code

### Cộng đồng:

**Hermes:** Highest engagement (163051: 18 comments, 👍4). Community vocal về UX.

**OpenClaw:** Pain-driven (185111: 29 comments về large session). Users tolerate bugs vì feature richness.

**NanoBot:** Dev-centric. Voice output (#4010: 6 comments, 4 👍) top request.

**ZeroClaw:** Security-focused. Windows CI (#7462: 19 comments) chiếm nhiều attention.

**QwenPaw:** CJK users báo bugs chi tiết (9295: 3-bug chain analysis, 9173: 4000px screenshot).

---

## 6. 📈 Mức độ trưởng thành cộng đồng

### Tier 1 (Production-grade):
**Hermes Agent, OpenClaw:**
- 500 PR active, release thường xuyên
- Regression tracking systematic (#163051)
- Community engagement cao (20+ comment threads)
- **Maturity signal:** Canary channels, feature flags, A/B rollout

### Tier 2 (Growing):
**NanoBot, QwenPaw:**
- 50 PR active, occasional releases
- Fast bug turnaround (<2 weeks)
- Community present nhưng smaller
- **Growth signal:** Refactors lớn (NanoBot WebUI core, QwenPaw plugin API)

### Tier 3 (Early/Niche):
**ZeroClaw, NanoClaw:**
- 10-50 PR, không release regular
- Maintainer-driven, low external contribution
- **Early signal:** Security hardening > features

### Tier 4 (Stale/Abandoned):
**PicoClaw, NullClaw, IronClaw:**
- Minimal/no activity
- **Red flag:** PRs đóng không merge (PicoClaw #3482)

---

## 7. 🔮 Tín hiệu xu hướng

### A) **Native Client Mandatory** (6-12 tháng)
Hermes, OpenClaw, NanoBot đều đầu tư heavy vào desktop. **Web-only platforms sẽ thua** vì:
- Voice input/output cần native OS integration
- Screen capture/control cần permission APIs
- Local model execution (QwenPaw #212713, OpenClaw download model)

→ **Predict:** Dự án chưa có native client (ZeroClaw, PicoClaw) phải pivot hoặc niche.

### B) **Context Budget Crisis** (đang xảy ra)
Hermes, OpenClaw, QwenPaw đều gặp large-session performance hell:
- Hermes: 19-25s scan (#185111)
- OpenClaw: 21.3M token cache churn (#143017)
- QwenPaw: 3.49M token overflow (#9295)

→ **Predict:** Next 6 tháng sẽ có **context engine arms race**. Winners có:
- Incremental context compression (Hermes #170665 Structured Context Renewal)
- Smart cache invalidation
- Tiered storage (hot/warm/cold context)

### C) **Plugin Ecosystem Shift** (12-18 tháng)
QwenPaw plugin API (#8787 theme, #9154 storage, #9165 harness) là **leading indicator**. Hermes có plugin catalog bumps nhưng chưa API mở.

→ **Predict:** 2027 platforms sẽ split **monolith vs plugin-first**:
- Monolith (Hermes, OpenClaw): tích hợp sâu, control chất lượng
- Plugin-first (QwenPaw): ecosystem rộng, chất lượng không đồng đều

Trade-off: monolith win enterprise, plugin-first win long tail use cases.

### D) **Security Hardening Mandatory** (6 tháng)
ZeroClaw (#8279 delegate bypass, #9247 shell symlink), NanoClaw (#4687 container ID tracking) đang fix **tool scoping bugs**.

→ **Predict:** Các platforms khác sẽ gặp security incidents. **Demand cho private deployment** (ZeroClaw-style) tăng mạnh nếu Hermes/OpenClaw có breach.

### E) **CJK Market Divergence**
QwenPaw là **only serious CJK-optimized platform**. Context accounting bug (#9295) show CJK cần special handling (tokenization, compression).

→ **Predict:** Global platforms (Hermes, OpenClaw) sẽ **fork CJK versions** hoặc **lose Chinese market** to QwenPaw.

---

## 🎓 Kết luận chiến lược

**Hermes Agent vị trí:** **Market leader trong enterprise segment**. Session complexity + desktop polish + delegation model = **moat cao** nhưng **learning curve cao**.

**Threats:**
1. OpenClaw feature velocity: Steering mid-turn, Side Chat iOS là **UX innovations** Hermes chưa có
2. QwenPaw plugin ecosystem: Nếu mature, sẽ **commoditize agent platforms**
3. Context budget crisis: Hermes chưa có radical solution (Structured Context Renewal mới proposal)

**Opportunities:**
1. Desktop client polish edge → **expand to mobile** (iOS like OpenClaw)
2. Proactive scheduling (#158538) + meeting notes (#170685) → **enterprise workflow integration**
3. Prompt-cache optimization done right → **cost moat** vs OpenClaw

**Recommendation cho Hermes:**
- **Short-term (3 tháng):** Fix desktop regressions (#163051), optimize prompt-cache
- **Mid-term (6 tháng):** Ship iOS parity, solve context budget (radical approach, không patch)
- **Long-term (12 tháng):** Plugin API or double down monolith? Decision định positioning 2027.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw - 2026-12-16

## 1. Tóm tắt hôm nay

Ngày rất bận. 2 release beta ra + 1 stable (2026.12.12). Đội fix 50+ PR, tập trung security + session state. Auth bugs trên iOS gây pain lớn. IMAP watcher reconnect loop nghiêm trọng.

## 2. Releases

### v2026.12.15-beta.1
- **Side Chat iOS**: Hỏi về chat đang chạy mà không ngắt agent (#220405)
- **Steering mid-turn**: Sửa lệnh khi ACP agent đang chạy, nó điều chỉnh ngay (#218270)
- **Download local model**: Tải model qua llmman/Ollama từ Settings → Models (#212713)

### v2026.12.12 (stable)
- 2,017 commits, 1,278 PRs, 200 contributors
- Major stability release, không list feature cụ thể

## 3. Tiến độ dự án

### High-Priority PRs (P0-P1)
- **#223958**: Fix subagent fallback bị mất khi spawn worker với explicit model
- **#223932**: Validate JSON trong approval policies - tránh silent data loss
- **#223260**: Skills với API keys crash Gateway qua `process.env` manipulation
- **#223972**: CLI session mất request đầu tiên khi history dài

### Trending
- **Session state**: 15+ issues về state corruption, message loss
- **Auth provider**: iOS multi-Gateway pairing lỗi nặng (#223264, #223271)
- **Model routing**: ACPX chỉ list 1 model khi cold start (#223637)

## 4. Điểm nổi bật cộng đồng

### Issues nhiều comments nhất
1. **#185111** (29 bình luận): Session lớn scan full transcript trước khi apply context limit - đợi 19-25s mỗi lần
2. **#143017** (25 bình luận): Persistent session viết lại cache prefix 5 cách khác nhau - 21.3M token đo được
3. **#155119** (19 bình luận): Subagent answer bị mất (truncated-by-retention), `deliveryStatus` stuck pending

### Pain points phổ biến
- Large session performance thảm họa
- Cache churn gây cost explosion
- iOS app auth không stable với 2+ Gateways

## 5. Ổn định & Bugs

### Critical (P0)
- **#203134**: Session wedged "SQLite changed before upsert" - chỉ Gateway restart clear
- **#200920**: Setup verify model OK nhưng first message fail Context overflow
- **#223264**: iOS mất token của macOS Gateway mỗi khi restart iPhone

### Major patterns
- **SQLite conflicts**: 3+ issues về concurrent write
- **Auth persistence**: iOS keychain không reliable
- **Gateway lifecycle**: Shutdown hang khi SIGTERM đến lúc plugin reload (#223791)
- **IMAP watcher**: Reconnect 2s loop sau oversized FETCH (#223465)

## 6. Yêu cầu tính năng

### Mới được propose
- **#223901**: Automation tự repair khi check fail - gọi creating session fix
- **#223970**: GPT-6.3 Astra native audio/video understanding
- **#223814**: Teams SharePoint folder configurable (phần còn lại của #136271)
- **#219835**: A2A channel push notifications

### Đang review
- **#205512** (closed): Realtime call check-in trước khi hangup - tránh cúp máy khi im lặng
- **#196154**: PostgreSQL update không dừng Gateway - chỉ stop lúc swap/migrate

## 7. Phản hồi người dùng

### Trải nghiệm tích cực
- Side Chat iOS được đón nhận tốt
- Local model download từ UI tiện lợi

### Frustrations
- **Setup misleading**: Model verify pass nhưng first use fail
- **iOS multi-Gateway**: Token loss + cert re-trust mỗi lần switch
- **Large session**: Unusable performance với 231k-event transcript
- **Skill Library**: Slash menu không show skill cho đến first turn (#223544)

## 8. Backlog & Roadmap

### Queued fixes (có PR)
- Settings → Models load forever khi thiếu `operator.read` (#223259)
- SMS replies không vào chat history (#214718)
- Desktop scroll fail COMPUTER_STALE_FRAME khi không có coordinate (#223803)

### Investigation needed
- **#216522**: Gateway heap growth 1 GiB/hour
- **#223989**: Host compaction drop history dù có large-context summarizer
- **#223999**: Windows desktop-control không release lease khi run end bad

### Stale issues (cần decision)
- 10+ issues marked `clawsweeper:needs-product-decision`
- 5+ về session maintenance mode không bound store (#112638)

---

**Key takeaway**: Team shipping fast (500 PRs active) nhưng quality issues tăng. iOS auth + large session performance cần address ngay. Session state corruption pattern lặp lại - cần architectural fix thay vì patch từng case.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot ngày 2026-12-16

## 1. Tóm tắt hôm nay

Ngày làm việc cực kỳ bận rộn với **50 PR và 20 issue**. Team tập trung refactor WebUI client core, fix streaming bugs trên nhiều channel (Telegram, WeChat, Email, Matrix), và cải thiện UX cho desktop app. Đóng được **21 PR** trong vòng 24 giờ.

---

## 2. Releases

Không có release mới.

---

## 3. Tiến độ dự án

### Refactor WebUI core (high priority)
- **#7364**: Điều phối stop requests và waiting prompts
- **#7350**: Chia sẻ live reply và history replay logic
- **#7347**: Giữ thứ tự send message qua reconnect
- **#7341**: Giữ gateway requests trong client core, chỉ replay pending work
- **#7343**: Tách history và draft theo gateway

→ **Tín hiệu**: WebUI đang được refactor mạnh để fix race condition, duplicate messages, và state management qua reconnect.

### Desktop app improvements
- **#7363**: Mở document từ local project (closed → reopen #7367)
- **#7346**: Đưa toolbar xuống dưới native window controls
- **#7170**: Hỗ trợ window controls ở cả hai bên (macOS/Windows)
- **#6975**: Ẩn "Sign out" trong managed desktop window

→ Desktop app đang được polish cho production.

### Channel fixes (nhiều bug được phát hiện và fix)
- **#7328** (merged): Fix Markdown images và keep replies sau progress updates
- **#7342** (merged): Telegram group tool hints, silence progress, auto-name topics
- **#7349**: Fix generated image trên Windows (CommonMark escaping bug)
- **#7356**: WeCom reply sai message
- **#7355**: Email `In-Reply-To` header sai
- **#7357**: Telegram streaming mất text khi "Message is not modified"
- **#7359**: Matrix ghi nhận sent khi room reject file
- **#7365** (open): OpenAI adapter gửi `image_url` trong tool message

→ Nhiều edge case về message routing, reply threading, và attachment handling đang được xử lý.

### Provider/API improvements
- **#7171** (merged): Group provider endpoints, verify API key
- **#7174, #7176**: TUI support provider endpoint selection

### Performance wins
- **#7260**: Session checkpoint chỉ ghi recovery state → **~2x faster** (213µs vs 428µs)
- **#7258**: Tránh Python loop khi clean text → **~10x faster** (136µs vs 1329µs)
- **#6997**: Reduce rendering work trong chat, settings, navigation

---

## 4. Điểm nổi bật cộng đồng

### Top issues theo engagement:
1. **#4010** (6 comments, 4 👍): Text-to-speech/voice output support
2. **#7365** (4 comments): OpenAI adapter gửi image_url trong tool message → **DeepSeek issue #6584** là related case
3. **#7344** (2 comments): Add Spicrawl MCP preset (scrape, crawl, cloud browser)

→ Voice output được nhiều người quan tâm. Vision tool support đang có bug với OpenAI-compatible APIs.

---

## 5. Ổn định & Bugs

### Critical bugs fixed
- **#7315** (closed by #7328): Streaming channels duplicate text và run extra LLM call sau `message()` tool
- **#7278** (closed by #7328): `message` tool suppress final reply

### Open high-priority bugs
- **#7365**: Image trong tool message break một số OpenAI-compatible backends
- **#7354**: Bedrock gửi failed tool call với `status: "success"`
- **#7358**: Tool result dropped khi provider reuse tool call ID
- **#7353**: WhatsApp attachment over limit recorded as sent nhưng không gửi

→ Tool result handling và streaming channels có nhiều edge case cần fix.

---

## 6. Yêu cầu tính năng

### New features proposed
1. **#4010**: Text-to-speech / voice output (đã có voice input, cần voice out)
2. **#7344**: Spicrawl MCP preset (web scraping, browser automation)
3. **#7362**: Pin external web apps beside chat trong WebUI
4. **#7352**: Treg MCP preset (compare tool inputs & prices)
5. **#7339** (closed, duplicate): Browser automation

→ Voice output và web scraping là hai hướng feature được đề xuất nhiều.

---

## 7. Phản hồi người dùng

### Pain points
- Streaming channels có nhiều bug (duplicate text, lost messages, extra LLM calls)
- Provider API key validation chưa tốt (MiniMax region mismatch, public model list làm invalid key có vẻ work)
- Desktop app UX chưa polish (toolbar bị che, không open document từ project)

### Positive signals
- Team response nhanh (nhiều issue reported ngày 15/12 đã có PR fix ngày 16/12)
- Refactor lớn đang diễn ra để fix root cause thay vì patch

---

## 8. Backlog & Roadmap

### Từ PR patterns
- Desktop app đang được ưu tiên (nhiều UX polish PR)
- WebUI client core đang được refactor mạnh (state management, reconnect handling)
- Channel reliability đang được cải thiện (fix edge cases trên 6+ channels)

### Có thể sắp tới
- Desktop app release (nhiều polish PR đã merge)
- Voice output feature (issue có nhiều engagement)
- MCP preset ecosystem expansion (Spicrawl, Treg được đề xuất)

---

**Tổng kết**: Ngày làm việc production-focused. Team đang fix debt (streaming bugs, state management) và polish desktop app. Velocity cao (21 PR merged trong 24h). Community active với feature requests.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo ZeroClaw ngày 2026-12-16

## 1. Tóm tắt hôm nay

Không có release mới. 2 issue mới mở: Telegram approval callback xử lý action không hiển thị (#13427), MCP HTTP transport nhầm notification là response (#13426). Nhiều PR merged: SQLite list fix (#13375), embedding cache stale write fix (#13391), UTF-8 byte measure fix (#13394), kilocli timeout fix (#13370), delegate tool unused setter removal (#13411).

## 2. Releases

Không có release trong 24h qua.

## 3. Tiến độ dự án

**PR merged gần đây:**
- #13375: SQLite `list()` bỏ limit 1000, fetch tất cả matching entries
- #13391: Skip stale embedding cache writes sau khi swap provider
- #13394: SQLite stats dùng byte size thay vì character count
- #13370: KiloCli provider honor configured timeout thay vì hardcode 120s
- #13411: Xóa `DelegateTool::with_originator_chain` setter không ai gọi

**PR đang active:**
- #13384: WeChat CLI login giữ alias riêng (needs author action)
- #13313 + #13330 + #13316 + #13315: Private webapp chat channel MVP + PWA + history retention + markdown support (4 PR stack)
- #12020: Env-defined agents load fix + tool removal block (stacked on #9745)
- #9745: Per-agent knowledge graph scoping (blocked by review)
- #11847: Native Rust XMPP channel với OMEMO (needs maintainer review)

**Trend:** Nhiều fix nhỏ cho memory backend (SQLite). Webapp chat channel đang được push nhiều feature liền.

## 4. Điểm nổi bật cộng đồng

**Issue có nhiều tương tác:**
- #7462 (19 comments): 74 test fail trên Windows – Unix-only commands, path semantics, console encoding. P1, in-progress.
- #7432 (17 comments): Tracker cho runtime/dashboard sign-in/gateway delivery. Release v0.9.1 scope.
- #8794 (9 comments): Stop agent mid-work xóa tool calls và thinking khỏi context. S1 severity.

**Issue mới (hôm nay):**
- #13427: Telegram approval callback map action không có trên card
- #13426: MCP streamable HTTP treat notification as response

Cộng đồng quan tâm Windows compatibility, security (tool scoping, delegate bypass), memory growth.

## 5. Ổn định & Bugs

**Critical bugs open:**
- #8279: Delegate bypass parent tool allowlist – sub-agent chạy tools bị excluded
- #9247: Shell tool bypass workspace boundary qua symlink
- #9390: Emergency stop chỉ là CLI state file, runtime không đọc
- #9284: Config flush race – concurrent writes bị overwrite
- #8642: MCP/tool-schema clone → unbounded RSS growth
- #9333: ACP failed turns biến mất sau switch session
- #9191: Cron jobs không có wall-clock timeout, in-flight locks chỉ clear khi restart
- #9421: Incomplete terminal responses report là successful
- #9646: Session/channel tools (sessions_list, discord_search) không có per-agent ownership check

**Vừa fix:**
- SQLite memory backend: list limit, stale cache, byte measure
- KiloCli timeout config
- Unused delegate setter

**Tracking:** 27 open issues, 15 cái P1 risk:high. Nhiều security/data-loss bugs chưa close.

## 6. Yêu cầu tính năng

- #3767: TOTP cho cross-channel approval của critical tools
- Webapp chat channel (đang implement): MVP + PWA + retention + markdown (#13313, #13330, #13316, #13315)
- #11847: Native Rust XMPP channel với OMEMO (needs maintainer review)

## 7. Phản hồi người dùng

Nhiều bug report từ production use cases:
- Windows user gặp 74 test failures, zombie port binding (#7462, #8800)
- WSL2 user gặp restart storm, OOM (#8642 split từ #5542)
- Cron user gặp silent failures, không có execution record (#10599)
- Multi-user scenarios expose ownership/scoping bugs (#9646, #8279)

User cần stable cross-platform, security scoping chặt chẽ, observability tốt hơn.

## 8. Backlog & Roadmap

**v0.9.1 scope (từ tracker #7432, #8289, #8290):**
- Runtime/gateway delivery
- OIDC canonical principals (core merged v0.9.0, còn per-principal isolation + authz)
- Multi-user per-sender authz

**Blocked/long-term:**
- #5869: rumqttc TLS advisories – blocked upstream
- #8627: WhatsApp Web linking broken by SHORTCAKE gate
- #10599: Cron execution recording – blocked

**Maintenance debt:**
- Windows CI coverage (#7462)
- Security scoping bugs (#8279, #9247, #9646)
- Memory growth (#8642)
- Context compaction edge cases (#8794, #9333)

Roadmap focus: multi-user identity/access, security hardening, Windows support.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo Phân tích PicoClaw - 2026-12-16

## 1. 🗓️ Tóm tắt hôm nay

Hoạt động yên ắng. Hai PR được đóng ngày 15/12: sửa lỗi Telegram flood control và một PR về "passive notice ingest" không có mô tả rõ. Không có issue mới, không release.

## 2. 📦 Releases

Không có.

## 3. 🔨 Tiến độ dự án

**Pull Requests đóng:**

- **#3482** (đóng 15/12, tạo 30/11): 
  - Sửa bug Telegram client - progress message tiếp tục edit sau khi turn hoàn thành (quan sát thấy message bị edit liên tục 9 giờ)
  - Thêm logic tôn trọng flood cooldown của Telegram API
  - PR bị đánh dấu `[stale]` → có thể bị từ chối do không hoạt động lâu

- **#3501** (đóng 15/12, tạo cùng ngày):
  - Tiêu đề "Passive notice ingest" - không đủ thông tin từ template
  - Checklist trống, không có mô tả chi tiết
  - Đóng nhanh → có thể draft/WIP hoặc bị reject

**Xu hướng:** Dự án đang xử lý các bug edge-case trong tích hợp Telegram. Chất lượng PR không đồng đều.

## 4. 💬 Điểm nổi bật cộng đồng

Không có tương tác đáng kể (0 reactions, không có comment count rõ ràng). Cộng đồng inactive trong khung 24h này.

## 5. 🐛 Ổn định & Bugs

**Telegram integration issues:**
- Orphaned feedback animations vẫn chạy sau khi task hoàn thành
- Flood control không được tuân thủ đúng → risk bị Telegram rate-limit/ban
- Vấn đề đã có fix trong #3482 nhưng PR bị đóng (chưa rõ merge hay reject)

Nếu #3482 không được merge, vấn đề vẫn tồn tại trong production.

## 6. ✨ Yêu cầu tính năng

Không có feature request mới trong dữ liệu.

## 7. 👥 Phản hồi người dùng

Không có feedback trực tiếp. Activity thấp cho thấy:
- Dự án có thể ở giai đoạn chững lại
- Hoặc cộng đồng tập trung vào các kênh khác (Discord, internal tracking)

## 8. 🗺️ Backlog & Roadmap

Không có thông tin roadmap từ dữ liệu hiện tại. Cần kiểm tra:
- Project board
- Milestones
- Pinned issues

---

**Kết luận:** Ngày 15-16/12 rất yên tĩnh. Hai PR đóng liên quan đến Telegram client stability, không rõ kết quả merge. Không có tín hiệu phát triển tính năng mới. Khuyến nghị kiểm tra changelog và commit history để xác định PR #3482 có được merge không - đây là bugfix quan trọng.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 2026-12-16

## 1. Tóm tắt hôm nay

Ngày tích cực cho security và stability. Đóng 4 PRs fix critical bugs (async await missing, snapshot rollback, test flakiness, ESLint enforcement). Mở 2 issues hardening mới về container ID tracking và credential exposure trong docs. CI coverage mở rộng sang setup/ và scripts/.

## 2. Releases

Không có release chính thức. 2 PRs bot (#4691, #4685) bump hardened agent images từ base `v2026.11.0` lên snapshot builds ngày 15/12.

## 3. Tiến độ dự án

**Merged/Closed PRs quan trọng:**

- **#4589** (closed): Fix #4345 - `setup/container.ts` thiếu `await reconcileDerivedImages()`. Setup lúc pull image log false error. Regression từ #3334 khi func async hoá. 
- **#4683** (closed): Fix #4605 - retry update có thể restore snapshot cũ, mất data mới. Root cause: service khởi lại sau failed health check, cutover retry dùng lại snapshot ID cũ. Fix: check `last_cutover_id` trước restore, tránh roll back state đã chạy.
- **#4688** (closed): Test `opencode.config.test.ts` assume umask 022, fail trên môi trường khác. Fix: dùng actual mode thay vì hardcode `0o755`.
- **#4689** (closed): Enable ESLint trong CI. Trước đây `pnpm run lint` tồn tại nhưng không workflow nào chạy. Rules `error` (unawaited promises, unused vars) chỉ catch khi dev tự chạy local.
- **#4690** (open): Extend type-check sang `setup/` và `scripts/`. Trước chỉ check `src/` và container code. 2 folder này chạy mỗi install/update nhưng bỏ qua CI.

**Issues mới:**

- **#4687** (open, hardening): Agent container ID không record. Khi EDR/AV flag file ở overlay rootfs path, không trace lại session nào. Proposal: lưu container ID vào state.
- **#4686** (open): Skills docs (`add-gchat`, `add-github`, v.v.) hướng dẫn paste raw credentials vào prompt/CLI examples. Security risk. Cần refactor sang placeholder hoặc secret refs.

**PRs pending lớn:**

- **#4674** (open): Upgrade OneCLI gateway từ 1.45 lên 3.3.1 (latest). Migration path cho existing installs. Chưa refactor, chỉ adapt new API requirements.
- **#2651** (open, từ 30/5): Validate `ask_user_question` response origin. Response phải match chat/thread nơi question được gửi. Hardening chống abuse flow.

**Dependabot backlog:**

3 PRs deps bump từ tháng 11 vẫn open (#4307, #4306, #4279). Không conflicts nhưng chưa merge.

## 4. Điểm nổi bật cộng đồng

Không có issue/PR nào có reactions hoặc nhiều comments. Activity chủ yếu từ maintainers (@glifocat 4 PRs/issues, @arsalankhan786777 1 PR, @simonc6372, @Dimooyoyo, @guyb1 mỗi người 1 contribution).

## 5. Ổn định & Bugs

**Đã fix:**

- ✅ Setup không đợi derived image reconcile (#4345 → #4589)
- ✅ Update retry có thể rollback snapshot và mất data (#4605 → #4683)
- ✅ Test flakiness do umask assumption (#4688)
- ✅ ESLint không chạy trong CI (#4689)

**Đang theo dõi:**

- 🔧 Type safety gaps trong setup/ và scripts/ (#4690 mở PR fix)
- ⚠️ Container ID tracking thiếu, không trace overlay rootfs (#4687)

Tốc độ fix nhanh: bug report 30/11 (#4605), PR fix 14/12, merge 15/12.

## 6. Yêu cầu tính năng

Không có feature requests thuần túy. #4687 và #4686 là hardening asks, không phải features.

OneCLI upgrade (#4674) là technical modernization, không phải user-facing feature.

## 7. Phản hồi người dùng

Không có discussion threads hoặc user feedback issues trong data.

#4686 (credential paste warning) phản ánh internal security review, không phải user report.

## 8. Backlog & Roadmap

**Backlog ưu tiên:**

1. Merge #4690 (type-check setup/scripts) - hygiene critical
2. Triage #4687 (container ID tracking) - observability gap
3. Fix #4686 (credential exposure in docs) - low-hanging security win
4. Review #4674 (OneCLI upgrade) - dependency freshness

**Dependabot debt:**

3 PRs deps bump từ 2-3 tuần trước chưa merge. Cần sweep hoặc policy rõ cho minor bumps.

**Long-term open:**

#2651 (validate question response origin) từ tháng 5 - hardening PR chưa prioritize merge.

---

**Xu hướng:** Team focus vào stability và security hardening. CI coverage tăng (ESLint, type-check setup/). Bug turnaround time tốt (<2 tuần). Thiếu user-facing communication (no changelog notes, no release).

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

# Báo cáo QwenPaw 2026-12-16

## 📊 Tóm tắt hôm nay

Phát hành **v2.3.1** với Mobile Web App. Team đóng 10 PR/issue, xử lý bugs tích lũy từ 2.3.0.post1. Trọng tâm: sửa regression UI Console, PATH detection macOS/Windows, context accounting bug gây token overflow 13×.

---

## 🚀 Releases

**v2.3.1** (2026-12-15)

Tính năng chính:
- **Mobile Web App**: truy cập chat, approval từ điện thoại. QR sign-in từ Console desktop (#8793)
- **Context fixes**: sửa compact trigger undercounting CJK 5-7× (#9295 → PR unknown)
- **Desktop patches**: macOS Dock icon aligned (#9264), Homebrew PATH detection (#9212)

Ý nghĩa: bước đầu mobile-first, giảm friction remote approval. Context fix critical — 1 session 42 msg đã đạt 3.49M tokens (13× model window), gây timeout 68 request liên tiếp.

---

## 🏗️ Tiến độ dự án

**Merged (10 close events):**

Bugfixes shipped:
- **#9260**: Console input không clear sau send → sửa race condition giữa SDK revision & localStorage draft
- **#9264**: macOS app icon quá lớn Dock → thêm 96px margin
- **#9212**: FFmpeg missing khi launch từ Finder → append `/opt/homebrew/bin` vào PATH
- **#9189**: Windows upload path `\\?\C:\` break preview URL → normalize
- **#9198**: 403 video_not_available crash session → detect "Send text/images instead" message
- **#9223**: CLI `chats create` gửi `id: ""` → skip empty id inline
- **#9205**: naive/aware datetime mix trong cron reject → so sánh UTC epoch thay vì `<=` trực tiếp
- **#9247**: E2E keyboard scroll test flaky → wait message list visible trước assert

Infra:
- **#9074**: Windows integration test chạy POSIX `printf`/`true` trên PowerShell → dùng `echo`/`exit 0`
- **#9284**: bump → 2.3.2b1

**Active PR (20 open):**

Feature-heavy:
- **#8787** (size/XXXL, 🔥 nhiều review): expose semantic color roles plugin API → theme extension point đầy đủ
- **#9154** (size/XXXL): pluggable session storage → SQLite default, plugin cung cấp backend khác (Postgres/cloud)
- **#9165** (size/XXXL): switch Harness trong chat → 1 chat chạy built-in/Codex/Claude Code
- **#9286** (size/XXXL, WIP): unify session messaging/steering → Console/channels/background tasks 1 execution coordinator
- **#8367** (size/XXL): keyword + agentic conversation search → title-only filter miss nội dung
- **#8719** (size/XXXL, Under Review): runtime base-path deployment → reverse proxy `/app/qwenpaw/web/` không cần rebuild
- **#9207** (size/XXXL): background task lifecycle → persistent object, ownership, artifacts, cancel

Bugfixes/improvement:
- **#9296** (size/S): Console 发送后清空输入框 → `beforeSubmit` trả `clear`, consume draft ngay
- **#9294** (size/S): backup agent count sai → chỉ đếm workspace có file trong archive
- **#9292** (size/XS): backup đếm workspace rỗng → dùng restore helper count distinct
- **#9291** (size/M): MCP plugin page header lộn xộn → unify management bar + PageHeader
- **#9288** (size/M): PowerPoint COM `$app.Quit()` đóng file người dùng → tạo hidden instance
- **#9224** (size/XS): IPv6 `::1` không bracket → httpx reject `http://::1:18765`
- **#9052** (size/L, Under Review): tool call split across delta → `<tool_call>` không parse được

Admin/settings:
- **#8410** (size/M, Under Review): model pool không xóa được deprecated model → thêm Remove action
- **#8921** (size/L, Under Review): Windows tag index empty → explain + rebuild button không cần embedding model
- **#9171** (size/XXXL): channel config reload không apply → scope SHA check per-channel, relax runtime match

Xu hướng: nhiều XXXL PR xử lý plugin ecosystem (#8787, #9154, #9165) + multi-tenancy infra (#8719, #9286). Team chuẩn bị cho v3 hoặc major architecture shift.

---

## 🔥 Điểm nổi bật cộng đồng

**#9295** (👁️ critical): compact trigger undercount CJK 5-7×
- User báo 1 session 42 msg đạt **3.49M prompt tokens** (window 262K), gây 68 timeout liên tiếp
- Root cause: compact trigger estimator (`estimate_tokens`) đếm thiếu CJK → không bao giờ trigger → #7965 media reclaim không chạy
- v2.3.0.post1 đã có #7965 fix nhưng vô dụng vì compact không bao giờ gọi
- **Impact cao**: deployment production CJK-heavy bị

**#9259** (regression 2.3.1-beta.3): Desktop composer giữ text sau send
- 4 comment, user report tích cực sau #9260 merge
- Linked vào #9293 (Console cùng bug)

**#9283** (container issue): rebuild wipe plugin deps
- `/app/venv` reset mỗi lần recreate container → `qwenpaw-creator` plugin fail permanent
- Host chỉ mount workspace, không mount venv → pip install mất
- Workaround: volume mount venv hoặc pre-bake deps vào image

**#9173** (UI consistency): tool call折叠步骤 không align
- 1 comment, user gửi 4000px screenshot markup chi tiết CSS issues
- Minor nhưng thể hiện attention to detail cao

---

## 🐛 Ổn định & Bugs

**Critical:**
- **#9295** (CJK context explosion): compact trigger sai → 3.49M tokens → 68 timeout. Chưa có PR fix

**Regression 2.3.1-beta.3:**
- **#9259/#9293** (input không clear): → fixed #9260
- **#9290** (MCP page header lộn xộn): → PR #9291 open

**Long-standing:**
- **#4678** (backup slow >800MB): → PR #9294 optimize recompression
- **#6831** (macOS FFmpeg detection): → fixed #9212
- **#8967** (Windows Desktop 3 bugs): pasted image path `\\?\C:\` → fixed #9189; Chinese date format, table clip → open
- **#9289** (Console upload break với `#?%20` trong path): open, không có PR
- **#9285** (modified file link mất sau nhiều lần update): open, UX improvement

**Channel/config:**
- **#9099** (channel config reload fail): → PR #9171 XXL, Under Review

**Provider/agent:**
- **#9183** (video 403 crash session): → fixed #9198

---

## 💡 Yêu cầu tính năng

**Plugin ecosystem (đang build):**
- **#8071** → PR #8787: theme extension API đầy đủ
- **#9154**: pluggable session storage
- **#9165**: switchable Harness (Codex, Claude Code)

**Search/discovery:**
- **#8367**: keyword + agentic search trong conversation history

**Multi-tenant/deployment:**
- **#8719**: runtime base-path cho reverse proxy
- **#9207**: background task lifecycle đầy đủ
- **#9286**: unified session control

**Backup/admin:**
- **#8410**: xóa model khỏi pool
- **#8921**: rebuild tag index không cần embedding model

**New request (empty template):**
- **#9299, #9298, #9297**: user @m77895923-collab mở 3 issue trống, chưa fill

---

## 💬 Phản hồi người dùng

**Tích cực:**
- v2.3.1 Mobile Web App được community đón nhận (implicit từ release notes)
- #9260 fix Console input → user @li8380 xác nhận resolved nhanh

**Pain points:**

1. **CJK context explosion (#9295)**: production deployment gặp outage nghiêm trọng. User @zsea2000 báo chi tiết 3 bug tích lũy:
   - `estimate_tokens` đếm thiếu CJK
   - compact không trigger
   - media reclaim (#7965) không chạy vì phụ thuộc compact
   
2. **Container plugin deps (#9283)**: rebuild mất dependencies, plugin fail permanent. Workaround cồng kềnh

3. **Backup slow (#4678)**: >800MB mất vài phút, user @codelast đề xuất parallel + incremental

4. **UX friction**:
   - **#9285**: file link mất sau nhiều update → phải scroll history
   - **#9173**: tool call UI không consistent
   - **#9290**: MCP page header lộn xộn

5. **Platform-specific**:
   - macOS: Dock icon quá lớn (#4412), FFmpeg detection (#6831) → đã fix 2.3.1
   - Windows: upload path, date format, table clip (#8967, #9289) → 1 phần fixed

---

## 📋 Backlog & Roadmap

**Immediate (2.3.2):**
- Fix #9295 CJK context (critical)
- Merge #9291 MCP header
- Close #9289, #9285 UX issues

**Near-term (đang review):**
- #8787 theme API → plugin v2
- #9154 session storage plugins
- #9165 Harness switching
- #8719 base-path deployment
- #9171 channel config reload
- #9052 tool call delta recovery

**Long-term (XXXL scope):**
- #9286 unified session control → architecture shift lớn
- #9207 background task lifecycle → async foundation
- #8367 conversation search → RAG-like feature

**Technical debt:**
- Backup performance (#4678)
- Windows integration test coverage (#8970 closed, more needed)
- Tag index health check (#8921)

**Ecosystem maturity:**
- Plugin API stabilization (theme, storage, harness)
- Multi-tenant deployment support
- Mobile parity (Web App v1 shipped, Desktop/native TBD)

Roadmap ngầm: hướng tới **v3** với plugin-first architecture, multi-runtime (Codex/Claude Code), mobile-first. v2.3.x đang close gaps từ v2.3.0 technical debt.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*