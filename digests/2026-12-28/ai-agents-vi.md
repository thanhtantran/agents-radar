# Bản tin Hệ sinh thái Hermes Agent 2026-12-28

> Issues: 174 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-28 02:00 UTC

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

# Báo cáo Hermes Agent - 2026-12-28

## 🔥 Tóm tắt hôm nay

Nhóm phát hành 6 PR sửa lỗi quan trọng trong 24h qua: Kanban không còn đốt tiền retry vô hạn với task triage, nén context không còn đẩy lại tool result cũ, editor chat giờ nhận tool từ editor. Desktop iOS group chat bug được báo nhiều. Catalog nhận 8 plugin mới.

---

## 📦 Releases

**canary.20261227T064431Z-v1.1.1** (27/12):
- Build hàng ngày, không có changelog chi tiết
- Có DMG (Mac ARM), MSIXBUNDLE (Windows x64)

---

## ⚙️ Tiến độ dự án

### PR Hot (merged hoặc đang review)

**#177640** - Kanban không còn auto-retry task triage vô hạn:
- Trước: card triage bị decomposer lấy lại → gửi worker → fail → triage → loop, mỗi lần tốn 1 LLM call
- Sau: escalated card giữ nguyên `triage`, decomposer bỏ qua. Task fail model retry có backoff
- Fix #75444, #79728, #109566 (3 bug cùng pattern)

**#177628** - Nén context không còn đẩy lại tool result cũ:
- Bug: mid-turn compression → `_ensure_compressed_keeps_last_assistant_reply` nhét lại turn trước → token không giảm → `blocked:ineffective` → crash
- Fix: chỉ giữ phần reply còn fit, không nhét lại tool result đã nén
- Patch #173645, #141569

**#177600** - Editor chat nhận tool server từ editor:
- Editor (Zed/JetBrains) gửi tool server qua HTTP/SSE → gateway không accept → tool bị bỏ
- Thêm 1 tool server chết → cả reply fail
- Fix: gateway accept remote tool, tool server offline không làm fail reply khác

**#177608** - Desktop image viewer đóng khi tool drawer rút:
- `vision_analyze` → zoom ảnh → agent next step → drawer rút → viewer unmount (vì mount bên thumbnail)
- Fix: viewer mount độc lập, không phụ thuộc drawer

### Xu hướng

- **Compression bugs**: 4 PR liên tiếp fix context compression (#177628, #174219, #173645, #141569) → đây là pain point lớn với tool-heavy chat
- **Kanban auto-decompose**: tính năng này đốt tiền user (#109566: 4653 calls/4 ngày ≈ ¥70), giờ được fix hoàn toàn
- **Editor integration**: LSP/MCP tool server support đang hoàn thiện (#177600)

---

## 👥 Điểm nổi bật cộng đồng

**#163051** (27 comments, P2): Desktop redesign tracker — 23 bug được list, 7 resolved
- Regression sau redesign #152168 (02/12)
- Còn: session menu biến mất với duplicate gateway, spellcheck không có suggestion

**#171167** (28 comments, P1): iOS GPT-Live không handoff sang Hermes chat
- Audio work, nhưng task không đến agent
- Self-hosted gateway, iOS app official

**#148341** (26 comments, P1): Mobile app (iOS/Android) chỉ có tiếng Anh
- Desktop/web đã có 17 ngôn ngữ
- Beta vẫn hardcode English-only

---

## 🐛 Ổn định & Bugs

### Critical (P1)

**#176104** (5 comments): Linux AppImage update fail khi `/home` là symlink
- Bazzite/Silverblue: gateway loop 203/EXEC sau update
- Fallback #168565 không match symlink case

**#148380** (9 comments): Anthropic `json_mode=True` luôn 400
- `json_response_format` thiếu `additionalProperties` trong schema
- Affect mọi plugin dùng `ctx.llm.complete_structured(..., json_mode=True)`

**#173645** (6 comments): Reply-anchor guard làm vô hiệu hóa nén
- Mid-turn compression → anchor guard nhét lại previous turn → token không giảm → `blocked:ineffective`
- Fixed trong #177628

### Medium (P2)

**#176911** (4 comments): Desktop gửi text file dạng `@file:` path → remote gateway đọc file trên server
- Security: 2 machine cùng path → đọc sai file
- Cần upload bytes thay vì gửi path

**#161023** (6 comments, CLOSED): Windows Desktop Ctrl+C/V không work
- Merged fix, closed 28/12

---

## 💡 Yêu cầu tính năng

**#119120** (13 comments, P3): Windows Desktop — decouple minimize khỏi tray-hide
- Hiện tại: "Minimize to tray" gộp 2 behavior
- Request: minimize → taskbar button giữ lại, close → tray

**#142248** (5 comments, P2): Desktop Group Chat mất cross-machine room, reply-in-thread, @ picker
- Regression sau #106742
- Docs vẫn promise 3 tính năng này

---

## 💬 Phản hồi người dùng

**Pain points lặp lại:**

1. **Context compression instability**: 5+ issues về compression fail, ineffective, hoặc làm mất message (#176571, #173645, #141569)
2. **Windows update flow**: MSIX update để lại gateway cũ → Desktop connect gateway đã xóa → 29 phút failed turns (#168592)
3. **Mobile stability**: iOS freeze sau 30-80s (#164734), group chat không sync (#177335)
4. **Kanban automation cost**: auto-decompose đốt tiền (#109566: ¥70/4 ngày), giờ đã fix

**Positive:**

- 8 plugin catalog PR trong 2 ngày (CaptureBatch, WorkNext, Thine, MailmanAPI, Monolith, Agent Threads, Re:bots, Rebots)
- Security fix nhanh: #176258 (remote-hands 0.5.4) đã merge

---

## 📋 Backlog & Roadmap

**Từ PR/issue patterns:**

- **Desktop redesign cleanup**: #163051 tracker còn 16 open bug
- **Mobile i18n**: #148341 — beta vẫn English-only, cần port 17-language UI
- **Compression stability**: sau 4 PR liên tiếp, cần integration test cho tool-heavy long session
- **Windows installer**: update flow (MSIX/AppImage) có nhiều edge case (#168592, #176104, #159631)

**Plugin ecosystem:**
- 8 plugin submissions trong 2 ngày → catalog đang growth nhanh
- MCP/LSP tool server integration (#177600) → đường vào editor market

---

## 📊 Số liệu

- **Issues**: 174 total, 50 shown (top by comments)
- **PRs**: 500 total, 30 shown
- **Hot threads**: #163051 (27 cmt), #171167 (28 cmt), #148341 (26 cmt)
- **P1 open**: ~8 issues
- **Merged today**: ~3 PR (compression fix, Kanban fix, editor tool)

---

## So sánh hệ sinh thái chéo

# Báo cáo So sánh Hệ sinh thái AI Agent - 2026-12-28

## 1. 🌍 Tổng quan hệ sinh thái

Hệ sinh thái AI agent 2026 chia 3 phân khúc rõ:

**Enterprise platforms** (Hermes, OpenClaw, Zeroclaw): focus multi-channel, context management, production reliability. Activity cao (500+ PRs), cộng đồng lớn, nhiều pain point phức tạp.

**Specialized tools** (NanoBot, QwenPaw): target workflow cụ thể. Activity trung bình (8-27 PRs), owned chủ yếu maintainer, ít external contributor.

**Niche/dormant** (PicoClaw, NullClaw, IronClaw, NanoClaw): <6 PRs, zero tương tác, không roadmap public.

Trend chung: **stability over feature**. Compression bugs, message delivery, auth boundaries được ưu tiên hơn tính năng mới.

---

## 2. 📊 Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Hoạt động 24h | Mức độ tương tác | Trạng thái |
|-------|--------|-----|----------|---------------|------------------|------------|
| **Hermes Agent** | 174 | 500 | 1 | 6 PR merged, 8 plugin submissions | Cao (28 cmt/issue top) | 🟢 Active |
| **OpenClaw** | 143 | 500 | 0 | 30 PR, nhiều session/auth fixes | Cao (16 cmt/issue top) | 🟢 Active |
| **Zeroclaw** | 11 | 50 | 0 | 15 PR merged + 10 open | Trung bình (7-31 cmt RFC) | 🟢 Active |
| **QwenPaw** | 5 | 27 | 0 | 27 PR mở, nhiều first-timer | Cao (5+ cmt, enterprise user) | 🟢 Active |
| **NanoBot** | 8 | 8 | 0 | 8 PR merged same-day | Thấp (0-1 cmt/PR) | 🟡 Maintained |
| **NanoClaw** | 0 | 6 | 0 | 4 PR cập nhật (tồn 3+ tháng) | Không có | 🟠 Low activity |
| **PicoClaw** | 0 | 1 | 0 | 1 PR error handling | Không có | 🟠 Low activity |
| **NullClaw** | 0 | 1 | 0 | 1 PR provider mới | Không có | 🟠 Low activity |
| **IronClaw** | 0 | 0 | 0 | Không hoạt động | Không có | 🔴 Dormant |

---

## 3. 🏆 Vị thế Hermes Agent

**Thống trị phân khúc enterprise:**

- Activity scale lớn nhất: 500 PRs, 174 issues, 1 release/ngày (canary build)
- Plugin ecosystem phát triển: 8 submissions trong 2 ngày
- Multi-platform: Desktop (Mac ARM, Windows x64), iOS beta, web

**Pain points enterprise-grade:**

- Context compression stability (4 PR liên tiếp fix → đây là ceiling hard)
- Kanban auto-decompose đốt tiền (¥70/4 ngày #109566) → đã fix
- Cross-platform parity: iOS/Android thiếu i18n, desktop regression sau redesign

**Competitive edge:**

- MCP/LSP tool server integration (#177600) → vào được editor market (Zed, JetBrains)
- Gateway architecture cho self-host
- 17 ngôn ngữ UI (mobile chưa có)

**Weakness vs competitors:**

- OpenClaw có PostgreSQL path (Hermes chưa thấy backend options)
- QwenPaw có enterprise pilot 100-user (Hub org-level catalog) → Hermes chưa thấy org management features public
- Zeroclaw có messaging channel depth (WhatsApp, iMessage, Matrix, Telegram, Discord) → Hermes không focus messaging integrations

---

## 4. 🛠️ Hướng kỹ thuật chung

**Context management = chiến trường chính:**

- Hermes: 4 PR compression fix, ineffective compaction, tool result re-push
- OpenClaw: PostgreSQL 7s lag ở 18k events, mid-turn compression fail
- QwenPaw: Console history jump sau mỗi turn

→ **Insight**: Large-context models (200k+) vẫn chưa đủ. Các dự án phải manual compress/window, nhưng logic này brittle. Chưa ai solve elegantly.

**Message delivery reliability:**

- OpenClaw: background exec results mất, voice reply cut off
- Zeroclaw: WhatsApp documents không persist, cron_result miss
- NanoClaw: iMessage fallback sang SMS
- QwenPaw: Telegram timeout không retry

→ **Pattern**: Multi-channel architecture → race conditions giữa worker handoff, session lifecycle, delivery confirmation. Đây là distributed systems problem, không phải AI problem.

**Tool/Plugin isolation:**

- Hermes: editor tool server accept remote (#177600)
- OpenClaw: plugin hooks không reliable (#167862, #203582)
- QwenPaw: MCP tool arguments binding (#9518)
- Zeroclaw: execution scope composition (#13083)

→ **Trend**: Security boundary đang shift từ "trust all tools" sang "scoped credential + approval". Prompt injection via tool arguments = threat model mới.

**Provider expansion strategies:**

- Hermes: MCP/LSP (editor-driven)
- QwenPaw: Maritaca (Brazil-focused), Keenable search
- NullClaw: TrustedRouter (confidential compute gateway)
- Zeroclaw: Xindu, Seltz

→ **Divergence**: Hermes bet on **editor integration** (developer market), others bet on **model gateway diversity** (arbitrage/privacy). Khác hẳn chiến lược.

---

## 5. 🔍 Điểm khác biệt

### Chiến lược sản phẩm:

**Hermes**: Đầu tư heavy vào Desktop UX (redesign #163051, 23 bugs), editor integration, canary releases hàng ngày. Target: **developer workflow**.

**OpenClaw**: Focus session state correctness, PostgreSQL backend. Dreaming (memory system) bị retire không có replacement → community confused. Target: **enterprise self-host**.

**QwenPaw**: First-timer friendly (nhiều first-contributor PRs), i18n (pt-BR), enterprise pilot 100 users. MLX engine + GPU controls đang merge. Target: **global enterprise + on-prem GPU**.

**Zeroclaw**: Channel breadth (6 messaging platforms), execution scope RFC, operator-managed credentials. Target: **messaging-first agent**.

**NanoBot**: Mobile optimization suite, subagent execution isolation. Owned chủ yếu 2 maintainer (@chengyongru, @shakewingo). Target: **workflow automation**.

### Governance models:

- Hermes: closed-core (canary build có DMG/MSIX, không có source release notes)
- OpenClaw, Zeroclaw, QwenPaw: open RFC cho breaking changes (OpenClaw #12422 credentials, Zeroclaw #13083 scope, QwenPaw #9300 Hub)
- NanoBot, nhóm dormant: không có governance public

### Cộng đồng makeup:

- Hermes: user complaints về cost (#109566: ¥70/4 ngày), desktop bugs, mobile parity
- OpenClaw: developer frustration về compression, plugin hooks unreliable
- QwenPaw: enterprise deployment pain (cron state loss, Telegram timeout)
- Zeroclaw: power-user contributions (channel integrations)
- Nhóm dormant: không có external contributor

---

## 6. 🌱 Mức độ trưởng thành cộng đồng

### Tier 1: Hermes, OpenClaw

- 500 PRs, 140+ issues
- Multi-year backlog (#109566 từ 2024?)
- Enterprise pain points (cost, stability, multi-platform)
- Vibrant discussion (28 comments/issue)

**Ceiling**: Governance chưa rõ. Hermes không có RFC public. OpenClaw retire Dreaming không có migration path → trust damage.

### Tier 2: Zeroclaw, QwenPaw

- 10-50 PRs, <15 issues
- Active RFC cho breaking changes
- External contributions (QwenPaw nhiều first-timer, Zeroclaw có channel integrations)
- Enterprise pilot (QwenPaw 100-user)

**Ceiling**: Scale. Chưa thấy 500-PR backlog như Tier 1.

### Tier 3: NanoBot

- 8 PRs, owned maintainer
- Quality execution (8 PRs merged same-day)
- Zero external tương tác

**Ceiling**: Community growth. Không có external contributor, không có roadmap public.

### Tier 4: Dormant (PicoClaw, NullClaw, NanoClaw, IronClaw)

- 0-6 PRs, không tương tác
- NanoClaw có 4 PRs tồn 3+ tháng không merge

**Signal**: Hobby projects hoặc internal tools không public roadmap.

---

## 7. 🔮 Tín hiệu xu hướng

### 1. **Context management sẽ là moat**

Compression bugs = recurring pain across **all active projects**. First project solve này elegant (không phải band-aid manual window) win developer trust.

**Hypothesis**: Semantic compression (summarize old turns, keep tool schemas) thay vì mechanical truncation. Chưa ai ship.

### 2. **Messaging-first vs editor-first divergence**

- **Messaging camp** (Zeroclaw, NanoClaw): deep channel integrations, focus message delivery reliability, cron/scheduled checks
- **Editor camp** (Hermes): LSP/MCP tool servers, focus developer workflow

Hai market khác hẳn. Messaging có network effects (nhiều platform = nhiều users), nhưng commoditize nhanh. Editor có lock-in (developer habits), nhưng TAM nhỏ hơn.

**Bet**: Messaging win consumer, editor win enterprise developer tools.

### 3. **Tool security = next frontier**

Prompt injection via tool arguments (#9518 QwenPaw, #13083 Zeroclaw scope) = threat model mới. Projects chưa solve.

**Gap**: Chưa có standard. Mỗi dự án invent riêng (scoped credentials, approval capture, context binding). Cần cross-project protocol.

### 4. **Enterprise governance features underbuilt**

QwenPaw #9300 (Hub org catalog), OpenClaw retirement Dreaming → enterprise users demand:
- Org-level tool/skill catalog
- Multi-tenancy
- Audit logs
- Migration paths cho breaking changes

Hermes, OpenClaw chưa có public roadmap cho này.

### 5. **GPU/on-prem = coming wave**

QwenPaw MLX engine (#8647), self-hosted gateway (Hermes, OpenClaw) → enterprises muốn:
- Run models on-prem
- Control data locality
- Fine-tune models

Cloud-only agents sẽ lose enterprise deals.

### 6. **i18n = unlock global market**

Hermes có 17 ngôn ngữ (desktop/web), QwenPaw thêm pt-BR (#9513), nhưng:
- Hermes mobile chỉ English (#148341)
- OpenClaw không thấy i18n mentions

**Signal**: Brazil, China markets demand native language. First-mover advantage lớn.

### 7. **Provider arbitrage commoditize**

Nhiều dự án thêm gateway providers (TrustedRouter, Xindu, Seltz, Maritaca). Feature này sẽ commoditize nhanh. Differentiation phải ở:
- Tool ecosystem (Hermes plugin catalog)
- Context management
- Enterprise governance

Provider count không còn là moat.

---

## 🎯 Kết luận chiến lược

**Hermes Agent = leader nhưng có gaps:**

✅ **Strengths**: Scale, plugin ecosystem, editor integration, multi-platform
❌ **Gaps**: Enterprise governance, context compression stability, mobile i18n

**Threats từ competitors:**

- OpenClaw: PostgreSQL path, session correctness focus
- QwenPaw: Enterprise pilot 100-user, on-prem GPU, first-timer friendly community
- Zeroclaw: Messaging depth, execution scope RFC

**Recommendations cho Hermes:**

1. **Ship semantic compression** trước competitors (moat lớn)
2. **Public roadmap + RFC** cho breaking changes (trust recovery post-#109566 cost bug)
3. **Enterprise features**: org catalog, audit, multi-tenancy
4. **Mobile i18n** ship nhanh (17 languages đã có, port sang mobile)
5. **Keep editor bet** nhưng watch messaging-first competitors (có thể acqui-hire Zeroclaw team cho channel integrations?)

**Wild card**: First project ship **agentic code review** (LSP + MCP + git hooks) win developer market. Hermes #177600 đã có LSP foundation, cần push này aggressive.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw - 2026-12-28

## 1. Tóm tắt hôm nay

Không có release mới. Dự án tập trung sửa lỗi ổn định, bảo mật và UX: 30 PR mới, nhiều về session state, message delivery, auth provider. Issues nổi bật về memory indexing bị abort, UI lock ở 100% CPU, và chat.inject notes bị bỏ qua.

## 2. Releases

Không có release trong 24 giờ qua.

## 3. Tiến độ dự án

**Pull Requests chính:**

- **Session stability** (#234287): `/stop` giờ hủy được `/compact` bị treo, tránh lock session vô hạn
- **Member security** (#234256): Xóa member dừng ngay tất cả commands của họ, không đợi cleanup
- **Message delivery** (#234340, #234246): Surface runId và correlation data lên `message_sent` hooks; sửa background results mất sau worker handoff
- **Auth & credentials** (#233134): Jobs giữ subscription đã lưu sau upgrade, không chuyển sang shared key
- **PostgreSQL performance** (#222728, #218648): Giảm blocking giữa sessions; nhưng mỗi turn vẫn re-project toàn bộ transcript trong SQL (7s ở 18k events)

**Xu hướng:**
- Nhiều fix về message loss, session lock, auth boundary
- PostgreSQL optimization đang được ưu tiên
- Automation lifecycle và tool call reliability được cải thiện

## 4. Điểm nổi bật cộng đồng

**Top issues theo bình luận:**

1. **#196505** (16 bình luận): Memory index abort với "worker task capacity reached" thay vì retry — corpus 864 MiB không bao giờ hoàn thành
2. **#196820** (15 bình luận): Control UI lock ở ~100% CPU trong `Element.getAnimations()` loop (macOS, Edge) — regression sau 2026.11.2
3. **#203582** (15 bình luận): `chat.inject` notes không đến model — agent trả lời reply đầu mà không thấy message được inject
4. **#167862** (14 bình luận): `before_agent_finalize` "revise" bị ignore sau tool call — plugin reject draft nhưng core vẫn finalize

**Vấn đề người dùng quan tâm:**
- Memory/embedding features bị hoặc chậm
- UI performance regression
- Message injection và plugin lifecycle không đáng tin cậy

## 5. Ổn định & Bugs

**Bugs nghiêm trọng đang sửa:**

- **Crash/hang**: UI lock 100% CPU (#196820), memory index abort (#196505), PostgreSQL turn start chậm 7s (#218648)
- **Message loss**: Background exec results mất (#234246), voice replies cut off (#234312), `chat.inject` blind (#203582)
- **Auth/security**: Jobs dùng nhầm credential sau upgrade (#233134), member removal không dừng commands ngay (#234256)
- **Session state**: Manual compaction lock session (#234287), agent selection không reset sau switch Gateway (#234380)

**Patterns:**
- Nhiều race conditions quanh session lifecycle và worker handoff
- PostgreSQL path có perf issues so với SQLite
- Plugin và automation hooks không đủ reliable

## 6. Yêu cầu tính năng

**Nổi bật:**

- **#206611** (9 bình luận): Semantic search cho Knowledge, dùng memory embedding settings, fallback về keyword
- **#228058** (4 bình luận): Review daily notes để đề xuất diff cho `MEMORY.md` sau khi xóa Dreaming promotion
- **#222030** (4 bình luận): Làm `web_search` output budget configurable — hardcoded 20k chars bỏ phí context với large models
- **#200149** (4 bình luận): Gate background exec completion wakes — escalate failures, skip silent successes
- **#109370** (5 bình luận): Surface delivery correlation data lên `message_sent` hooks (đang có PR #234340)

**Themes:**
- Memory system cần rebuild sau Dreaming removal
- Output budgets cần tunable cho large-context models
- Background automation cần smarter wake policies

## 7. Phản hồi người dùng

**Positive:**
- Fix attempts được merge nhanh (nhiều PRs trong 1-2 ngày)
- Maintainers responsive với repro và proof requests

**Pain points:**
- **#234270** (4 bình luận, closed same day): 2026.12.21 retire nightly Dreaming promotion không có replacement — docs point đến Knowledge nhưng Knowledge **không có embeddings**. Người dùng bối rối.
- **#167862, #203582**: Plugin hooks không reliable — users mất trust vào custom workflows
- **#196820**: UI regression nghiêm trọng — macOS users bị lock 100% CPU

**Quote đáng chú ý từ #234270:**
> "The docs point users at Knowledge, whose own documentation says it has **no embeddings and no semantic search**"

Community muốn clarity về memory strategy sau breaking changes.

## 8. Backlog & Roadmap

**Từ issues/PRs:**

**Short-term focus (evidence từ PR activity):**
- PostgreSQL performance (#222728, #218648) — blocking độc lập sessions, giảm SQL load
- Message delivery reliability (#234246, #234312) — sửa worker handoff và voice interruption
- Auth boundary cleanup (#233134, #234256) — credential isolation, member removal

**Medium-term gaps (từ feature requests):**
- Memory system rebuild post-Dreaming (#228058, #206611)
- Automation lifecycle (#198425) — explicit scoping, prevent silent repurposing
- Large-context model support (#222030) — configurable budgets thay vì hardcoded limits

**Long-term themes (từ issue labels):**
- Plugin reliability (#167862, #203582, #198667) — hooks execution guarantees
- Multi-platform parity (iOS #196202, Android #233448) — mobile-specific bugs
- NFS/Kubernetes support (#232438, #230161) — doctor performance trên network storage

**No explicit roadmap document** trong data. Priorities được suy từ P0/P1 labels và merge activity.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot ngày 2026-12-28

## 📊 Tóm tắt hôm nay

Ngày làm việc tập trung vào polish WebUI và sửa bugs cốt lõi. 8 PR merged, cleanup code chết và refactor UI cho mobile. Không có release mới.

## 🚀 Tiến độ dự án

### PRs đã merge (8/8)

**UX polish - WebUI mobile optimization:**
- #7624: Cải thiện confirmations, editors, connection panels cho màn hình nhỏ
- #7626: Fix activity graph chiếm quá nhiều không gian khi có nhiều task song song
- #7625: Xóa spinner trùng lặp ở subagent panel header
- #7623: MCP tool descriptions giờ expandable, simplify skill deletion dialog
- #7616: Highlight matching text khi jump đến search result

**Core bugs:**
- #7608 (priority: p2): **Critical fix** - Local triggers chạy trong isolated subagent như scheduled checks. Trước đây trigger report empty response và fail với `empty_final_response` hoặc `(NO_REPLY)`
- #7627 (security, p2): Fix display local Markdown images ngoài workspace. Trước đây show "Attachment unavailable"

**Technical debt:**
- #7622: Xóa dead code cross Python, WebUI, TUI, locales sau refactors gần đây

### Xu hướng phát triển

Sprint hiện tại focus:
1. Mobile UX (confirmations, panels, search highlighting)
2. Subagent stability (isolation, status display)
3. Code health (dead code removal)

## 🔥 Điểm nổi bật cộng đồng

**Không có hot issues** - Các issue mới chưa có tương tác cao:
- #7609: Feature request completion sounds selectable + custom upload (1 comment)
- #7630, #7629: Bug reports từ @wuyan1232132 về subagent và scroll (0 comment)

Cộng đồng yên tĩnh, team internal đang execute backlog.

## 🐛 Ổn định & Bugs

### Đã fix (closed):
- ✅ #7579: Local triggers report model failure khi check thành công
- ✅ #7572: Duplicate spinner ở subagent panel
- ✅ Trigger isolation bug (#7608) - **quan trọng nhất**, fix kiến trúc sai

### Đang mở:
- 🔴 #7630: **Subagent nhầm lẫn dispatch rules** - Subagent apply dispatch rule của main session, cố tạo nested subagent → `you cannot create subagents` → task fail
- 🟡 #7629: **Scroll bug trong long session** - Context compaction fail → không scroll up được lịch sử, nhưng search vẫn hit được. Tự recover sau 20 phút

Cả 2 bug mở từ user Trung Quốc (@wuyan1232132), chưa được team nhìn vào.

## 💡 Yêu cầu tính năng

### Mới:
- #7609: **Completion sounds customization** - 9 built-in sounds + upload MP3/M4A/WAV/OGG, preview trong Settings → Notifications

### Đã implement:
- #7628: Thêm Seltz MCP preset (web search + page fetch) - closed nhanh

## 🗣️ Phản hồi người dùng

**Positive signals:**
- Search UX improvement (#7576 → #7581 → #7616) đi theo feedback của @chengyongru
- MCP tool description UX (#7623) giải quyết vấn đề "long description che mất tools" trên mobile

**Pain points:**
- Subagent dispatch rules confusing (#7630) - user phải manually clarify "you are executor, don't nest"
- Long session scroll breaks (#7629) - nhưng self-heal

## 📋 Backlog & Roadmap

Không có roadmap public. Suy từ labels:

**Priority P2 items đã clear:**
- Security (image display)
- WebUI mobile UX suite
- Trigger isolation architecture

**Good first issues:**
- Đã close hết (#7572, #7579)

**Tiếp theo có thể là:**
- Fix #7630 (subagent dispatch confusion)
- Fix #7629 (scroll recovery)
- Implement #7609 (completion sounds)

---

**Insight:** Team đang polish product fit. 8 PRs trong 1 ngày, focus mobile UX và architecture bugs. Không push features mới, refine existing. Tốc độ merge cao (same-day), owned chủ yếu bởi @chengyongru và @shakewingo. Cộng đồng Trung Quốc active (2 issues tiếng Trung), nhưng response time chưa rõ.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo Zeroclaw ngày 2026-12-28

## 1. Tóm tắt hôm nay

Zeroclaw merge 15 PR sửa lỗi quan trọng: Matrix/WhatsApp/iMessage xử lý tin nhắn, web tool byte-limit bug, dashboard refresh. Mở 6 issue mới về timeout local model, MySQL 8 support, cron notification. 1 PR lớn (#13083) về execution scope đang review.

## 2. Releases

Không có release.

## 3. Tiến độ dự án

**Merged hôm nay:**

- #13759: DingTalk forward richText messages
- #13748: macOS test build fix
- #13741: Dashboard usage panel 1 refresh button
- #13736: WhatsApp persist documents + markers
- #13716: web_fetch/text_browser byte-count fix (was char-count)
- #13715: tool_search scoring ignore stop words
- #13704: http_request show response header values (bug: printed key name twice)
- #13703: iMessage skip tapback rows
- #13347: Refresh prompt/tool limits between turns
- #13356: Hot-reload numeric config (timeout, max_tasks, max_concurrent) no restart
- #13386: Gateway loopback port handoff
- #13274: Rerank min_score filter low candidates
- #13433: Scoped listener lifecycle doc

**Open - review nặng:**

- #13083 (31 bình luận): Execution scope composition + approval capture - core infrastructure change
- #12478 (review): Anthropic fallback accounting
- #10687: Custom OpenAI-compatible default native tool calling
- #12220: Shell command reap process group

**Open - mới merge sớm:**

- #13795: Chat WebSocket subscribe before first frame (fix cron_result miss)
- #13793: Dashboard refresh on turn end
- #13792: Matrix preserve quoted text
- #13790: Xindu provider + harden OpenAI-compatible SSE
- #13789: Seltz web search provider
- #13787: Telegram skip bot command menu flag
- #13785: Memory preserve preference provenance
- #13763: CI parallelize + trim tests
- #13731: MCP OAuth multiple accounts per server
- #13622: Channel transcript cursor prevent rewrite race

## 4. Điểm nổi bật cộng đồng

**#12422** (31 bình luận, RFC): Scoped operator-managed outbound credentials - vẫn đang thiết kế, security layer lớn.

**#13786** (mới): Skills dropped silent khi vượt 64000-char budget với all tools enabled - S2 severity, production pain.

**#10755** (7 bình luận): Memory preference provenance lost on consolidation - high-risk bug, đã có fix #13785.

**#9198** (5 bình luận): Discord typing indicator stuck sau reload - closed, likely fixed gián tiếp.

## 5. Ổn định & Bugs

**Fixed:**

- WhatsApp documents không persist → merge #13736
- iMessage tapback rows trigger agent → merge #13703
- Matrix reply strip legitimate quotes → merge #13792 open
- web_fetch byte limit tính nhầm chars → merge #13716
- http_request header values in ra key name thay vì value → merge #13704
- Dashboard không refresh sau turn → #13793 open
- Chat WebSocket miss cron_result trước first frame → #13795 open

**Active:**

- #13779: llama.cpp/vLLM/LM Studio timeout 120s khi unset (should 600s like Ollama)
- #13786: Skill budget 64000 không đủ cho all tools
- #10755: Memory preference provenance (fix #13785 pending)
- #11917: Web chat không nhận cron_result đến first reply

## 6. Yêu cầu tính năng

**New issues:**

- #13794: Dashboard notification cho unbound cron_result thay vì spam vào mọi chat
- #13761: MySQL 8.4 LTS official support (hiện chỉ MariaDB backend alias)
- #13258: Switch agent model live v0.9.2 V4 (đã merge #13336)
- #13788: Document GreenPT custom endpoint model-specific output budget

**New PRs:**

- #13790: Xindu provider (xindu.xyz gateway)
- #13789: Seltz web search provider
- #13787: Telegram register_commands flag opt-out
- #13731: MCP OAuth multiple accounts per server

## 7. Phản hồi người dùng

**Pain points:**

- Local model timeout 120s → operators phải set manual (#13779)
- Skill silent drop khi budget vượt → không có warning, production issue (#13786)
- Dashboard 2 refresh button confusing → đã fix (#13741)
- Cron result spam all chats → muốn 1 notification (#13794)

**Workflow improvements merged:**

- Hot-reload numeric config no restart (#13356)
- Gateway port handoff no downtime (#13386)
- Refresh prompt/tool limits between turns (#13347)

## 8. Backlog & Roadmap

**High-priority open:**

- #13083: Execution scope + approval (core infra, 31 comment)
- #12478: Anthropic fallback accounting
- #12220: Shell process group cleanup
- #10687: Custom provider native tool default
- #13622: Channel transcript cursor race

**Security/Infrastructure:**

- #12422 RFC: Operator-managed credentials (31 comment)
- #13358: Bubblewrap sandbox Linux
- #13731: MCP OAuth multiple accounts

**Goal Mode V1:**

- #11881: Provider attempts across Goal execution (slice 4/17, stacked)

---

**Trend:** Focus stability + UX polish. Many small channel fixes merged. Big infra PRs (#13083, #12478, #12422) slow review. Community active reporting budget/timeout pain points.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 28/12/2026

## 1. Tóm tắt hôm nay

Hoạt động yên tĩnh. Một PR duy nhất (#3509) xử lý vấn đề error handling trong WebSocket communication. Không có issue mới, không có release.

## 2. Releases

Không có release.

## 3. Tiến độ dự án

**PR #3509** - Fix error frame emission cho provider failures
- **Vấn đề**: WebSocket client nhận provider/agent error dạng text thông thường trong `message.create`, không phân biệt được với response hợp lệ → client có thể lưu/hiển thị error message như completed reply
- **Giải pháp**: Emit error frame riêng biệt, structured, có correlation với failed message
- **Trạng thái**: OPEN, chưa có review/comment
- **Tác động**: Cải thiện error handling và UX, client xử lý error chính xác hơn

**Xu hướng**: Focus vào reliability và error handling infrastructure.

## 4. Điểm nổi bật cộng đồng

Không có interaction. PR #3509 có 0 reactions, 0 comments → chưa thu hút attention hoặc tác giả tự phát hiện/fix.

## 5. Ổn định & Bugs 🐛

**Bug đang fix**:
- Error reporting trong WebSocket protocol không rõ ràng
- Client confusion giữa actual response và error message
- Thiếu cơ chế correlation cho failed messages

**Mức độ**: Medium severity - ảnh hưởng UX và data integrity (error được treat như valid output).

## 6. Yêu cầu tính năng

Không có feature request mới.

## 7. Phản hồi người dùng

Không có feedback công khai trong 24h qua.

## 8. Backlog & Roadmap

Không có thông tin roadmap từ dữ liệu hiện tại.

---

**Nhận xét**: Ngày rất quiet, chỉ một infrastructure fix. Có thể do holiday season (gần Tết Dương lịch) hoặc dự án đang trong stable phase. PR #3509 quan trọng cho production readiness nhưng cần review/merge để đánh giá impact thực tế.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# 📊 Báo cáo NanoClaw - 2026-12-28

## 1. 🎯 Tóm tắt hôm nay

Hoạt động tập trung vào sửa bug kênh WhatsApp và iMessage. 6 PR cập nhật, không có issue hay release mới. Chủ yếu maintenance và fix lỗi xử lý tin nhắn.

## 2. 🚀 Releases

Không có.

## 3. 📈 Tiến độ dự án

**Pull Requests đang hoạt động:**

- **WhatsApp bug fixes (3 PRs - mở từ tháng 9, cập nhật hôm nay):**
  - #3752: Giữ tất cả `ask_question` card trong chat answerable, không chỉ cái mới nhất. Bug: `pendingQuestions` chỉ lưu 1 entry/chat, card thứ 2 ghi đè card đầu
  - #3751: Lọc JID `@newsletter` (WhatsApp Channel broadcasts) ở inbound boundary thay vì route như DM
  - #4416: Parse đúng slash command khi có note hoặc RTL mark. `/approve` + note bị treat như chat thường

- **iMessage backend fix (#4648 - mở 07/12):**
  - Chạy local backend native trên `@spectrum-ts/imessage-local`
  - Bug: tin nhắn không đến một số contact hoặc gửi SMS thay vì iMessage

- **Đã đóng:**
  - #4771: Update 2026.11.0 (merge 27/12)
  - #4770: Refactor test Slack mentions dùng member IDs thay vì fake names

**Xu hướng:**
- Focus vào stability của messaging channels (WhatsApp, iMessage)
- Các bug tồn đọng lâu từ tháng 9 mới được attention
- Maintenance work: refactor test, update dependencies

## 4. 💬 Điểm nổi bật cộng đồng

Không có interaction đáng kể. Tất cả PR đều 0 👍, không có comment.

## 5. 🐛 Ổn định & Bugs

**WhatsApp issues:**
- Pending questions management: map 1-1 chat-to-question gây mất khả năng answer nhiều card
- Newsletter broadcast filtering: chỉ filter `status@broadcast`, miss `@newsletter`
- Slash command parsing: strict matching fail khi có whitespace, RTL mark, hoặc multiline

**iMessage issues:**
- Message delivery không reliable
- Fallback sang SMS thay vì iMessage cho một số contact
- Backend native compatibility với `@spectrum-ts/imessage-local`

## 6. ✨ Yêu cầu tính năng

Không có feature request mới trong data.

## 7. 👥 Phản hồi người dùng

Không có feedback user hoặc discussion trong 24h qua. PRs chỉ có activity từ contributors, không có external engagement.

## 8. 🗺️ Backlog & Roadmap

Không có roadmap info. Dựa vào open PRs:

**Backlog hiện tại:**
- 4 bug PRs chờ review/merge (WhatsApp x3, iMessage x1)
- Lâu nhất từ 09/09, chưa được priority cao

**Inference:**
- Project trong maintenance mode
- Focus: fix messaging channel stability
- Velocity thấp - PRs tồn 3+ tháng

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# Báo cáo NullClaw - 2026-12-28

## 1. Tóm tắt hôm nay

Hoạt động yên ắng. Một PR mới thêm TrustedRouter làm provider tương thích OpenAI. Không có issue, release, hay tranh luận nào.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**PR #1109** - Thêm TrustedRouter provider
- Tác giả: @jperla
- Trạng thái: OPEN (mới 1 ngày)
- Tương tác: 0 bình luận, 0 upvote

TrustedRouter là gateway encrypted thay thế OpenRouter, dùng confidential computing với attestation. Mô hình tương tự OpenRouter và Eden AI gateway đã có sẵn.

Xu hướng: mở rộng danh sách provider tương thích OpenAI. Pattern lặp lại - thêm gateway thay vì model trực tiếp.

## 4. Điểm nổi bật cộng đồng

Không có. PR chưa nhận tương tác nào.

## 5. Ổn định & Bugs

Không phát hiện bug report trong 24h qua.

## 6. Yêu cầu tính năng

TrustedRouter là tính năng mới được đề xuất qua PR, không phải issue. Tập trung vào privacy/security với encrypted gateway.

## 7. Phản hồi người dùng

Chưa có phản hồi. PR mới được mở, chờ review.

## 8. Backlog & Roadmap

Không có thông tin roadmap từ dữ liệu hiện tại. PR đơn lẻ không tiết lộ hướng phát triển tổng thể.

---

**Nhận xét**: Ngày rất yên tĩnh. Một đóng góp nhỏ về provider gateway. Cần theo dõi thêm ngày để thấy trend rõ hơn.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>Qwen-Paw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# Báo cáo QwenPaw 2026-12-28

## 📊 Tóm tắt hôm nay

Không có release mới. Dự án tập trung sửa bug hệ thống core (cron state persistence, Telegram startup timeout, Console history loading) và thêm tính năng provider/tool (Maritaca provider, Keenable search, context-bound MCP arguments). 27 PR đang mở, 5 issue mới/cập nhật, cộng đồng hoạt động mạnh với nhiều contributor lần đầu.

## 🚀 Releases

Không có.

## 🔨 Tiến độ dự án

**Core fixes (ưu tiên cao):**

- **#9494** - Cron job state mất sau restart. `CronJobState` chỉ sống trong memory, không restore từ DB → job hiện "never ran" sau mỗi lần restart.
- **#9514** - Telegram channel fail startup trên máy chậm. Worker miss deadline, không retry, channel chết vĩnh viễn.
- **#9522** - Console xóa history range sau mỗi message → scrolling up dừng tại boundary cũ thay vì load tiếp.

**Provider/Tool expansion:**

- **#9515** - Thêm Maritaca AI provider (OpenAI-compatible, Brazil-focused).
- **#9517** - Thêm Keenable web search (công khai hoặc authenticated).
- **#9521** - Share quota across models của cùng provider. Free tier 20-40 req/min bị vượt khi mỗi model đếm riêng 600 QPM.

**Governance & Security:**

- **#9518** - Bind MCP tool arguments vào trusted identity để chặn prompt injection thay đổi user context.
- **#9520** - Cho phép disable built-in ASK rules (bash sudo, etc.). Trước đây không tắt được.
- **#9453** - Detect obfuscation (zero-width, homoglyph) và remote payload download trong skills.

**UX improvements:**

- **#9516** - Desktop app mở/reveal workspace files (docx, xlsx, pptx) thay vì chỉ download.
- **#9519** - `qwenpaw storage report` và `qwenpaw storage compact` để quản lý SQLite bloat (239 MB file, 9 MB data live).
- **#9513** - Brazilian Portuguese console translations + agent templates.

**Long-running feature PRs:**

- **#8647, #8648** - MLX engine + GPU controls. Chờ merge #8647 trước khi merge #8648 (Console UI).
- **#8376** - PowerContext v1.6.2 integration (prepared context, Artifact APIs).
- **#8770** - Reject chats during background startup để tránh agent half-initialized → hang.

## 🌟 Điểm nổi bật cộng đồng

**Nhiều first-time contributors:**

- @matheushrc: #9515 (Maritaca), #9513 (pt-BR i18n).
- @nepoffo: #9512 (cron update fix).
- @frf12: #8376 (PowerContext).
- @jerry1993-tech: #8476 (per-job reasoning), #8770 (startup race).

**Issues hot:**

- #9514 (Telegram timeout) - Windows desktop user, production blocker.
- #9494 (cron state loss) - deployment pain point, 5 comments.
- #9300 (Hub org-level catalog) - enterprise feature request, 100-user deployment.

## 🐛 Ổn định & Bugs

**Critical:**

- Cron state không persist (#9494).
- Telegram worker timeout không retry (#9514).
- Console history jump sau mỗi message (#9505, #9522).
- Cron update text→agent crash (#9510, #9511, #9512) - đã có 2 PR fix cùng issue.

**Medium:**

- Video/audio count limit không retry (#9525).
- MCP tool panel đóng khi save (#9229).
- FastAPI 0.168.5 route matching crash (#9526).

**Low:**

- Feishu multi-message spam (#9524 - closed, review later).
- Console reply timing không hiện (#9523 - closed, review later).

## 💡 Yêu cầu tính năng

**Enterprise/Production:**

- #9300 - Hub org-level catalog cho Agent/Skill/Tool. 100 users chuẩn bị production.
- #9238 - Configure Scroll summary model riêng để không ăn quota conversation model.
- #8476 - Per-job `thinking_level` cho cron jobs.

**Developer experience:**

- #9519 - Storage report/compact CLI.
- #9516 - Desktop file open/reveal.
- #9230 - `--port 0` publish bound port trước startup.

**Security:**

- #9518 - MCP context binding chặn prompt injection.
- #9453 - Skill obfuscation detection.

## 💬 Phản hồi người dùng

**Pain points:**

- Free tier quotas bị exhaust nhanh (mỗi model đếm riêng) → #9521.
- Cron state mất sau restart → khó tin cậy cho production (#9494).
- Telegram fail trên máy chậm, không recovery (#9514).
- Console history UX broken sau nhiều turns (#9505, #9522).

**Positive:**

- Nhiều contributor mới, PRs chất lượng (Maritaca, pt-BR, context binding).
- Enterprise đang pilot (100 users, 10+ systems) → Hub catalog request (#9300).

## 📋 Backlog & Roadmap

**High priority (suy từ activity):**

1. Merge cron state persistence (#9494).
2. Fix Telegram startup timeout (#9514).
3. Console history fixes (#9522, #9505).
4. MLX engine backend (#8647) → Console UI (#8648).

**Medium:**

- Quota sharing (#9521).
- MCP context binding (#9518).
- Storage management CLI (#9519).
- Brazilian Portuguese i18n (#9513).

**Long-term features:**

- PowerContext v1.6.2 (#8376).
- Per-job reasoning (#8476).
- Startup race fix (#8770).
- Hub org catalog (#9300).

**Closed/deferred:**

- Feishu text merge (#9524).
- Console reply timing (#9523).
- Governance disable built-in rules (#9520 - review later signal).

---

**Nhận xét**: Dự án ổn định, cộng đồng lành mạnh (nhiều first-timer quality PRs), tập trung fix production pain (cron, Telegram, Console) và mở rộng ecosystem (providers, tools, i18n). Enterprise adoption (100 users) đang thúc đẩy governance/Hub features.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*