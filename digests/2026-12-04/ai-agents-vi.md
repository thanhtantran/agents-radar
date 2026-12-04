# Bản tin Hệ sinh thái Hermes Agent 2026-12-04

> Issues: 173 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-04 02:00 UTC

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

# Báo cáo Hermes Agent - 2026-12-04

## 📋 Tóm tắt hôm nay

Không có release mới. Dự án tập trung xử lý bugs nghiêm trọng: disk đầy gây hang session, MCP server restart fail, provider safety refusal nhầm lẫn với bad API key. Nhiều PR sửa Desktop UI/UX (session routing, contrast WCAG AA). Catalog thêm 2 plugin mới (US Government Bids, UnleashedAPI).

## 🚀 Releases

Không có.

## 📈 Tiến độ dự án

### PRs quan trọng đã merge/đang review:

**Sửa bugs nghiêm trọng:**
- #163819: Disk đầy → chat turn hang mãi, giờ kết thúc ngay với warning rõ ràng
- #163815: MCP server restart → lỗi "No valid session ID" mãi, giờ reconnect tự động
- #158061: Provider safety refusal nhầm thành "bad API key" / "malformed request" (OpenRouter, Gemini, OpenAI)
- #163253: CLI hoàn toàn không dùng được khi disk đầy, giờ còn chạy được và hồi phục

**Desktop UX:**
- #160435, #160441, #149018: Session resume/pin nhảy gateway sai → giờ routing đúng owner
- #163784: Model picker effort menu trôi khi scroll → giờ đóng lại
- #163339: Enforce WCAG AA contrast baseline cho tất cả themes
- #163635: Tool drawer mở → giờ tự đóng khi agent chuyển bước

**Agent/Provider:**
- #153142: Reasoning loop cut → retry 1 lần với reasoning off
- #163821: Encrypted replay rejected 2 lần → tắt replay
- #163302: Kanban phân biệt provider outage vs quota fail

**Features mới:**
- #158218: Plugin-served skill catalogs qua Skills HTTP API
- #7658: Edit custom provider đã lưu (không cần xóa rồi tạo lại)

### Xu hướng:
- **Reliability focus**: 4 PRs xử lý edge cases nghiêm trọng (disk đầy, MCP restart, provider refusal)
- **Desktop polish**: 6 PRs sửa routing, contrast, UX bugs
- **Multi-gateway/profile**: Session routing bugs lộ thiết kế phức tạp hơn khi hỗ trợ nhiều gateway

## 🔥 Điểm nổi bật cộng đồng

**Issues hot nhất (theo bình luận):**

1. **#143379** (120 comments): RFC về doc-chain substrate network — tranh luận thiết kế dài, chưa đóng
2. **#146643** (23 comments): Gateway re-read toàn bộ session history mỗi thay đổi → CPU cao, Desktop timeout. Nghiêm trọng với store lớn
3. **#138836** (18 comments): Desktop Kanban lifecycle gaps (notify/wake, compaction, attention events)
4. **#123345** (15 comments): `notify=true` (boolean) bị validator reject — validator bug kỳ lạ

**Vấn đề người dùng quan tâm:**
- **Performance với large stores**: #146643 (gateway CPU), #145705 (sidebar rebuild mỗi poll), #150838 (profile config lưu N lần trong state_meta)
- **Multi-gateway UX**: #160434 (session resume nhảy gateway), #163187 (avatar chia sẻ sai), #162955 (cron runs lẫn vào chat list)
- **Windows bugs**: #148036 (Desktop crash khi `hermes update`), #154335 (gateway auto-start fail trên MSIX)

## 🐛 Ổn định & Bugs

### Critical bugs đã sửa hôm nay:
- **Disk đầy** (#163819, #163253): Trước đây chat hang mãi hoặc CLI không khởi động, giờ có warning và recovery path
- **MCP reconnect** (#163815): Server restart → tất cả call fail mãi
- **Provider refusal UX** (#158061): Safety refusal báo sai thành API key lỗi

### Bugs còn mở (P2):
- **#146643**: Gateway CPU cao khi nhiều sessions
- **#151351**: Desktop Windows ticket bridge kill python helper sau 10s/30s
- **#162955**: Cron sessions lẫn vào normal chat list (redesigned sidebar)
- **#155563**: Bot chat title orphaned sau `/new` → admission_conflict mãi mãi

### Platform-specific:
- **Windows**: 4 issues (MSIX auto-start, Desktop crash on update, ticket bridge timeout, black screen on session switch)
- **macOS**: 1 issue (kanban worker fingerprint drift → duplicated workers)

## ✨ Yêu cầu tính năng

**Mới hoặc đang review:**
- **#152136** (3👍): Configurable "Send shortcut" cho Desktop composer (nhiều người thích Enter → newline, Shift+Enter → send)
- **#110528**: Kanban escalate blocked tasks to creator agent
- **#64890**: Propagate per-run metadata to MCP tools/call (cho auth/correlation)
- **#39372**: Background/integration runs không nên pollute user session lists

**Features đang implement:**
- #158218: Plugin-served skill catalogs
- #7658: Edit custom provider

## 💬 Phản hồi người dùng

**Positive:**
- Không có feedback rõ ràng trong dataset hôm nay

**Negative/Pain points:**
- **Multi-gateway UX confusing**: #160434, #163187 — users không hiểu session thuộc gateway nào, avatar lẫn lộn
- **Desktop redesign regression**: #162911 (mất grouping/sort controls, giới hạn 3 chats/agent), #162955 (cron lẫn vào chat list)
- **Windows experience rough**: 3 critical bugs active (#148036, #154335, #151351)
- **Performance degradation**: #146643, #145705 — CPU/memory tăng theo store size

**Common requests:**
- Configurable keybinds (Send shortcut #152136)
- Better separation of background/cron runs (#39372)
- Faster sidebar/session list với large stores

## 📊 Backlog & Roadmap

**Không có roadmap công khai trong dataset.**

**Inferred priorities từ PR/issue activity:**

1. **Reliability & edge cases** (highest): Disk full, MCP reconnect, provider errors
2. **Desktop polish**: WCAG contrast, session routing, sidebar UX
3. **Performance**: Gateway/sidebar optimization cho large stores (#146643, #145705, #150838)
4. **Multi-gateway UX**: Routing bugs lộ thiết kế cần rework
5. **Windows parity**: 4 platform bugs còn mở

**Low priority / stalled:**
- #143379 RFC (120 comments, 6 tuần không merge)
- Many P3/P4 bugs không có movement

---

## So sánh hệ sinh thái chéo

# Báo cáo So sánh Hệ sinh thái AI Agent - 2026-12-04

## 1. 📊 Tổng quan hệ sinh thái

Hệ sinh thái AI agent đang ở **pha ổn định và phân hóa**. 9 dự án quan sát, 7 active, 2 silent. Xu hướng: từ feature rush → stability/UX polish.

**Điểm chung:**
- Provider reliability: edge case handling, quota/outage detection
- Context management: overflow, compression, memory backends
- Multi-channel support: Discord, Matrix, Telegram, Feishu, WeChat
- Local inference: llama.cpp, MLX, offline mode
- Desktop apps: session routing, WCAG compliance, glass UI

**Điểm khác:**
- Hermes: multi-gateway architecture, session lifecycle phức tạp
- Zeroclaw: emergency stop, goal mode, credential scoping
- NanoBot: glass UI polish, provider consolidation
- QwenPaw: local engines, PowerContext memory
- NanoClaw: safeguard handling bug critical

## 2. 📈 Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Hoạt động 24h | Mức độ tương tác | Trưởng thành |
|-------|--------|-----|----------|---------------|------------------|--------------|
| **Hermes Agent** | 173 | 500 | 0 | High | Medium | Mature |
| **NanoBot** | 8 | 42 | 0 | Very High (28 PRs) | Low | Polish phase |
| **Zeroclaw** | 7 | 50 | 0 | High | Low-Medium | Active dev |
| **QwenPaw** | 9 | 50 | 1 | Medium | Low | Beta cycle |
| **NanoClaw** | 1 | 12 | 0 | Low | Very Low | Maintenance |
| **OpenClaw** | 222 | 500 | 1 | ⚠️ Failed | Unknown | Unknown |
| **PicoClaw** | 0 | 4 | 0 | Very Low | None | ⚠️ Low maintenance |
| **NullClaw** | 0 | 0 | 0 | None | None | ⚠️ Dormant |
| **IronClaw** | 0 | 0 | 0 | None | None | ⚠️ Dormant |

**Chú thích:**
- Hoạt động: số PR merged/opened, issue reported
- Tương tác: comment, reaction, discussion
- Trưởng thành: phase phát triển (dev/polish/stable)

## 3. 🎯 Vị thế Hermes Agent

### Điểm mạnh:
- **Scale architecture**: Multi-gateway, multi-profile, session ownership phức tạp
- **Desktop focus**: WCAG AA enforcement, glass UI, routing polish
- **Issue transparency**: 173 open issues, nhiều P1/P2 được track công khai
- **Provider breadth**: OpenRouter, Gemini, OpenAI, edge case handling rộng

### Điểm yếu:
- **Performance với large stores**: #146643 (gateway CPU), #145705 (sidebar rebuild)
- **Multi-gateway UX confusion**: Users không hiểu session thuộc gateway nào
- **Windows bugs tích tụ**: 4 platform-specific issues unresolved
- **Context compaction**: sau compaction phải re-confirm state thay vì smooth recovery

### So với competitors:

**vs NanoBot:**
- NanoBot: glass UI polish faster (28 PRs/day), provider consolidation cleaner (#6933)
- Hermes: scale lớn hơn (multi-gateway), nhưng regression nhiều hơn (desktop redesign)

**vs Zeroclaw:**
- Zeroclaw: security-first (emergency stop, credential scoping), external contributions nhiều
- Hermes: desktop UX focus, nhưng thiếu safety features như OTP resume

**vs QwenPaw:**
- QwenPaw: local inference (llama.cpp, MLX), memory backends (PowerContext)
- Hermes: không có local engine, chỉ remote providers

**vs NanoClaw:**
- NanoClaw: gặp safeguard bug critical (#4625) → session stuck, Hermes chưa thấy issue này
- Hermes: provider refusal UX tốt hơn (fix #158061), nhưng error message chưa đủ rõ

### Vị trí trong hệ sinh thái:

**Hermes = "enterprise-scale desktop agent"**
- Target: power users, nhiều profiles/gateways, large session stores
- Trade-off: complexity cao → performance/UX bugs nhiều

**Competitive moat:**
- Multi-gateway architecture (unique)
- WCAG compliance enforcement (accessibility leader)
- Desktop polish volume (nhiều PR sửa routing/contrast/UX)

**Rủi ro:**
- Performance degradation khi scale (#146643) → competitors catch up
- Windows parity lag → lose platform users
- Desktop redesign regression (#162911) → user frustration

## 4. 🔧 Hướng kỹ thuật chung

### Xu hướng được 3+ dự án adopt:

**Provider reliability:**
- Safety refusal vs API error separation (Hermes #158061, QwenPaw JSON parsing stack)
- Quota/outage detection (Hermes #163302, Zeroclaw quota handling)
- Streaming edge cases (NanoBot #6964 usage ValueError, Zeroclaw #12992 whitespace)

**Context management:**
- Overflow detection (Hermes disk full, QwenPaw #8615 gateway 400)
- History compression (NanoBot #6960, Hermes session compaction)
- Memory backends (QwenPaw PowerContext, Zeroclaw retained output)

**Multi-channel:**
- Discord, Matrix, Telegram common (Zeroclaw, NanoClaw)
- WeChat, Feishu (QwenPaw #9055, #9048)
- Proton Mail (NanoClaw #3726)

**Local inference:**
- llama.cpp (QwenPaw #8649)
- MLX Apple Silicon (QwenPaw #8647)
- Ollama (Zeroclaw output handling)

**Desktop apps:**
- Session routing bugs (Hermes #160435, NanoBot không thấy issue này)
- WCAG contrast (Hermes #163339)
- Glass UI (NanoBot #6963, #6961)

### Kỹ thuật hiếm/unique:

**Hermes:**
- Multi-gateway session ownership
- Plugin-served skill catalogs (#158218)

**Zeroclaw:**
- Emergency stop enforcement với OTP
- Credential grants độc lập per origin
- Task-owned SSH reuse (#11869)

**QwenPaw:**
- Base-path deployment cho reverse proxy (#8719)
- PowerContext v1.4.1 integration
- JSON parsing hardening (stack 6 PRs)

**NanoBot:**
- Stable conversation order sync across devices (#6950)
- Compress archived history trong gateway idle time (#6960)

## 5. 🔍 Điểm khác biệt

### Chiến lược phát triển:

**Hermes: Polish existing scale**
- Fix multi-gateway routing bugs (3 PRs)
- WCAG enforcement
- Large store performance
- Không thêm feature mới (MCP server restart fix chỉ là bugfix)

**Zeroclaw: Safety + extensibility**
- Emergency stop (#12797)
- Goal mode pause/objective editing
- External provider integrations (SpecStream, TrustedRouter)
- Security-first mindset

**NanoBot: Consolidation + UX**
- Refactor share logic (#6933) → DRY
- Glass UI polish (6 PRs)
- Compress old data (#6960)
- Không expand features, chỉ polish

**QwenPaw: Offline + memory**
- Local engines (#8649, #8647, #8648)
- PowerContext integration (#8376)
- Base-path deployment (#8719)
- Expand capability thay vì polish

**NanoClaw: Minimal maintenance**
- 2 PR refresh image (automated)
- 1 security fix (CVE)
- 1 logging improvement
- Low activity, reactive mode

### Tính năng độc quyền:

| Dự án | Feature độc quyền | Competitive moat |
|-------|-------------------|------------------|
| Hermes | Multi-gateway session ownership | Medium (phức tạp, ít người cần) |
| Zeroclaw | Emergency stop với OTP | High (enterprise safety) |
| QwenPaw | Local engine management UI | High (offline use case) |
| NanoBot | Gateway idle compression | Low (optimization, easy copy) |
| NanoClaw | - | None |

### Cộng đồng:

**Hermes:**
- 173 issues, nhưng chỉ 2-3 hot issues có 15+ comments
- User pain points: multi-gateway UX, Windows bugs, performance
- Maintainer responsive (4 P1 bugs fixed 1 ngày)

**Zeroclaw:**
- External contributions nhiều (SpecStream, TrustedRouter, SSH reuse)
- Low comment volume, nhưng PR quality cao
- Technical contributors, không có end-user complaints

**NanoBot:**
- 8 issues, Vision image bug #6805 có 8 comments (highest)
- 28 PR merged 1 ngày → team velocity cao
- Ít interaction, polish sprint mode

**QwenPaw:**
- NAS performance regression #9056 (5 comments) → critical cho embedded
- Beta releases nhanh (beta.2 → beta.3)
- Contributor mới @passionworkeer active

**NanoClaw:**
- 1 issue nghiêm trọng (#4625 safeguard loop) chưa có response
- 0 comment → low engagement
- Reactive maintenance

### Platform focus:

| Dự án | Desktop | Web | CLI | Mobile |
|-------|---------|-----|-----|--------|
| Hermes | ✅ Primary | ✅ | ✅ | ❌ |
| Zeroclaw | ❌ | ✅ Primary | ✅ | ❌ |
| NanoBot | ✅ | ✅ | ✅ | ❌ |
| QwenPaw | ✅ | ✅ Console | ✅ | ❌ |
| NanoClaw | ❌ | ❌ | ✅ Primary | ❌ |

## 6. 🌱 Mức độ trưởng thành cộng đồng

### Tier 1: Mature (Hermes, QwenPaw)
- **Hermes:**
  - Issue tracking: 173, nhiều P1/P2 labeled
  - PR process: review cycles rõ ràng, conflict labels
  - User base: nhiều platform pain points (Windows, multi-gateway)
  - Maintainer capacity: 4 P1 bugs fixed 1 ngày
  - Risk: performance regression scale issues (#146643)

- **QwenPaw:**
  - Beta cycle: beta.2 → beta.3, cadence nhanh
  - Issue quality: corner cases chi tiết (JSON parsing 6 PRs)
  - Contributor growth: @passionworkeer mới, active
  - User base: NAS deployment, embedded use cases
  - Risk: performance regression #9056 chưa address

### Tier 2: Active Development (Zeroclaw, NanoBot)
- **Zeroclaw:**
  - External contributions: 3 PRs từ vendors/users
  - Roadmap: Goal Mode tracker #10341, emergency stop phases #9390
  - Code quality: 7-PR series cho output handling
  - User base: technical contributors, không có end-user noise
  - Risk: config migration bugs tích tụ (#12944, #12943, #12932)

- **NanoBot:**
  - Velocity: 28 PR merged 1 ngày
  - Focus: polish sprint, không add features
  - Contributor: 1-2 maintainers chủ yếu
  - User base: nhỏ, Vision bug #6805 chờ fix lâu
  - Risk: low engagement → orphan nếu maintainer rời

### Tier 3: Maintenance (NanoClaw)
- Issue: 1 critical (#4625) chưa có response
- PR: automated refreshes + reactive fixes
- Contributor: solo maintainer?
- User base: không thấy activity
- Risk: safeguard bug → user abandon nếu không fix

### Tier 4: Low/No Activity (PicoClaw, NullClaw, IronClaw)
- **PicoClaw:**
  - 2 dependabot PRs stale
  - Upstream sync PR đóng (#2810) → fork diverged
  - Risk: technical debt tích tụ, CVE unpatched

- **NullClaw, IronClaw:**
  - 0 activity 24h
  - Risk: dormant hoặc private development

### Tier Unknown: OpenClaw
- Báo cáo failed
- 222 issues, 500 PRs, 1 release → scale lớn
- Cần investigate riêng

### Chỉ số trưởng thành:

| Chỉ số | Hermes | Zeroclaw | NanoBot | QwenPaw | NanoClaw | PicoClaw |
|--------|--------|----------|---------|---------|----------|----------|
| Issue quality | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐ |
| PR velocity | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐ |
| Maintainer response | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐ | ⭐ |
| User engagement | ⭐⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐⭐ | ⭐ | ⭐ |
| External contrib | ⭐⭐ | ⭐⭐⭐⭐ | ⭐ | ⭐⭐ | ⭐ | ⭐ |
| Roadmap clarity | ⭐⭐ | ⭐⭐⭐⭐ | ⭐ | ⭐⭐ | ⭐ | ⭐ |

## 7. 🔮 Tín hiệu xu hướng

### Xu hướng ngắn hạn (Q1 2027):

**1. Local inference sẽ tiêu chuẩn hóa**
- QwenPaw: llama.cpp + MLX UI controls
- Zeroclaw: Ollama output handling
- Signal: privacy concerns, offline use cases tăng
- Dự đoán: Hermes sẽ thêm local engine hoặc tụt hậu

**2. Provider reliability từ reactive → proactive**
- Hermes: safety refusal vs API error (#158061)
- Zeroclaw: quota fail vs outage detection
- QwenPaw: JSON parsing hardening (6 PRs)
- Signal: LLM APIs chưa stable, edge cases nhiều
- Dự đoán: provider adapter layer sẽ thành commodity, differentiation là UX

**3. Multi-channel sẽ phân hóa**
- Enterprise: Zeroclaw (emergency stop, credential scoping)
- Consumer: QwenPaw (WeChat, Feishu), NanoClaw (Proton Mail)
- Signal: regulatory compliance (EU AI Act), privacy demands
- Dự đoán: Hermes cần safety features như Zeroclaw để target enterprise

**4. Desktop apps sẽ WCAG mandatory**
- Hermes: enforce WCAG AA (#163339)
- NanoBot: glass UI contrast polish
- Signal: accessibility lawsuits tăng, enterprise procurement yêu cầu WCAG
- Dự đoán: projects không WCAG sẽ mất enterprise deals

**5. Memory/context backends sẽ plugin hóa**
- QwenPaw: PowerContext v1.4.1 (#8376)
- Hermes: session compaction
- Signal: context window giới hạn, users cần long-term memory
- Dự đoán: memory backend sẽ trở thành plugin marketplace (vector DB, graph DB, hybrid)

### Xu hướng trung hạn (H2 2027):

**1. Agent orchestration → standard protocol**
- Hermes: multi-gateway session ownership
- Zeroclaw: goal mode, emergency stop
- Signal: nhiều agents cần phối hợp, thiếu standard
- Dự đoán: MCP (Model Context Protocol) hoặc tương tự sẽ thống nhất

**2. Performance sẽ trở thành bottleneck**
- Hermes: gateway CPU #146643, sidebar rebuild #145705
- NanoBot: gateway idle compression #6960
- QwenPaw: NAS degradation #9056
- Signal: user stores tăng, single-gateway architecture không scale
- Dự đoán: distributed gateway hoặc edge agent architecture

**3. Safety/compliance sẽ bắt buộc**
- Zeroclaw: emergency stop, OTP resume
- NanoClaw: safeguard loop bug #4625
- Signal: regulation tăng (EU AI Act, GDPR), enterprise yêu cầu audit trail
- Dự đoán: projects không có safety controls sẽ bị loại khỏi enterprise

**4. Platform-specific bugs sẽ phân mảnh ecosystem**
- Hermes: 4 Windows bugs
- QwenPaw: desktop external links không hoạt động
- Signal: multi-platform support tốn resources, solo maintainers không theo kịp
- Dự đoán: projects sẽ chọn 1-2 platforms focus, bỏ còn lại

### Rủi ro hệ sinh thái:

**1. Maintainer burnout**
- NanoBot: 1-2 maintainers, 28 PR/day unsustainable
- NanoClaw: solo, safeguard bug không response
- PicoClaw: dependency stale, upstream diverged
- Risk: projects sẽ orphan hoặc slow down

**2. Provider API changes breaking ecosystem**
- Hermes, Zeroclaw, QwenPaw đều dựa vào OpenAI-compatible APIs
- Risk: OpenAI thay đổi API → tất cả break, scramble để fix
- Mitigation: provider adapter layer chuẩn hóa

**3. Fragmentation thay vì consolidation**
- 9 projects quan sát, 7 active, không merge
- Risk: effort duplicate, user confusion, ecosystem không scale
- Signal: không có "industry standard" agent framework

**4. Performance ceiling → architectural rework**
- Hermes: gateway CPU với large stores
- NanoBot: session sync across devices
- Risk: single-gateway design không scale → toàn bộ codebase refactor

### Cơ hội:

**1. Enterprise market mở rộng**
- Zeroclaw safety features → target enterprise
- Hermes WCAG compliance → government/large corp
- Opportunity: projects có compliance features sẽ win deals

**2. Offline/edge deployment**
- QwenPaw local engines
- NAS/embedded use cases (#9056)
- Opportunity: privacy-first markets (EU, healthcare, finance)

**3. Memory backend marketplace**
- PowerContext, vector DBs, graph DBs
- Opportunity: plugin ecosystem như VSCode extensions

**4. Agent-to-agent coordination protocol**
- Hermes multi-gateway, Zeroclaw goal mode
- Opportunity: standard protocol → interop → network effects

### Dự đoán bold:

**2027 Q4: 2-3 projects sẽ consolidate hoặc merge**
- Lý do: maintainer burnout, feature overlap, user confusion
- Candidates: NanoBot + Hermes (desktop focus), Zeroclaw + QwenPaw (safety + local)

**2028: Local inference sẽ chiếm 50% traffic**
- Lý do: privacy regulation, model commoditization, edge compute rẻ
- Winners: QwenPaw (early mover), projects add local engine nhanh

**2029: Enterprise agent platform sẽ ra đời**
- Features: safety controls, audit trails, WCAG, multi-tenant, compliance
- Origin: Zeroclaw-like architecture, Hermes scale, QwenPaw memory
- Risk: open-source projects trở thành "community edition" của commercial platform

---

## 📌 Kết luận

**Hermes Agent:**
- **Vị thế:** Enterprise-scale desktop agent, accessibility leader
- **Thách thức:** Performance với large stores, Windows parity, multi-gateway UX
- **Cơ hội:** WCAG compliance moat, plugin ecosystem, desktop polish
- **Risk:** Không add local engine → tụt hậu QwenPaw, không add safety → lose enterprise to Zeroclaw

**Hành động đề xuất cho Hermes:**
1. Address #146643 gateway CPU → distributed architecture hoặc optimization
2. Add local engine support (llama.cpp) → parity với QwenPaw
3. Implement safety controls (emergency stop, OTP) → target enterprise
4. Rework multi-gateway UX → giảm user confusion
5. Fix Windows bugs → platform parity

**Hệ sinh thái:**
- Pha consolidation sắp tới (maintainer burnout, feature overlap)
- Local inference sẽ tiêu chuẩn hóa trong 6 tháng
- Safety/compliance sẽ trở thành competitive moat
- Performance ceiling sẽ force architectural rework

**Winner prediction:**
- **Short-term (2027):** QwenPaw (local engine early mover) + Zeroclaw (safety first)
- **Mid-term (2028):** Projects có cả 3: local engine, safety, performance scale
- **Long-term (2029):** Consolidation thành 2-3 major platforms

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

⚠️ Tạo tóm tắt thất bại.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot - 2026-12-04

## 📊 Tóm tắt hôm nay

Merge 28 PR trong vòng 24h, tập trung vào bugfix và UX polish. Không có release mới. Repo đang ở pha stabilization sau feature-heavy sprint.

## 🚀 Releases

Không có.

## 📈 Tiến độ dự án

**Merged PRs (28 cái):**

**UI/UX refinement (chiếm đa số):**
- #6967: Xóa notice "restart" khỏi interrupted subtask details
- #6963: Fix select menu bị clip trong glass dialog
- #6962: Ghép project/session menu với tên tương ứng (breadcrumb rework)
- #6961: Show CLI retry success trong activity log (trước chỉ show fail)
- #6957: Ngăn label bị select khi double-click control
- #6955: Reserve image size intrinsic cho hosted image (giảm layout shift)
- #6952: Ẩn session title khi switcher đang mở
- #6949: Show net diff per file per turn (thay vì spam row cho mỗi tool call)
- #6947: Preserve chat title ở grapheme boundary, reveal clipped model label
- #6945: Fix capability form để xài glass chung với dialog
- #6944: Keep Mermaid diagram readable trên glass surface
- #6943: Keep project hover submenu visible và clickable

**Backend & Performance:**
- #6933: **Lớn nhất** - Refactor share logic giữa provider/session/settings. Consolidate retry, context, media handling
- #6960: Compress archived history trong gateway idle time (giảm DB size)
- #6950: Share stable conversation order across devices (gateway quản order thay vì client-side)
- #6956: Apply MCP proxy change automatic (không cần Apply button)
- #6919: Release idle tokenizer, defer interactive CLI import
- #6930: Defer MCP OAuth SDK load until needed

**Bugfix:**
- #6964: Preserve reply khi usage frame có cache count lỗi (trước throw ValueError mất reply)
- #6926: **Priority P1** - Preserve session history khi compaction fail (trước commit raw message slice)
- #6931: Retry compaction không replay tool (tránh duplicate request)
- #6924: Restore composer text inset
- #6951: Fix archive retry test (mock sai method sau #6933)

**Xu hướng:**
- Heavy focus UX polish: glass dialog clipping, selection behavior, layout shift
- Backend consolidation: share code paths, defer expensive import
- Performance: compress old data, release unused resource

## 🔥 Điểm nổi bật cộng đồng

**Issue có nhiều comment:**
- **#6805** (8 comment): Vision image fail silently → provider 502 → retry mất image. User @schadocalex upload iPhone photo (~4MB JPEG), model không nhìn thấy. Issue mở từ 11-25, vẫn đang debug.
- **#6929** (2 comment): Cache count > prompt_tokens raise ValueError, destroy reply. Edge case từ gateway usage frame.

**Tương tác khác:**
- #6966, #6802: Request tích hợp web provider mới (Bowmark, Lexmount) - cả hai đều team của provider pitch integration
- #6965: Report 3 issue cùng lúc - default model có shutdown date, xai_grok send new conv id per request, maxTokens path duplicate

**Closed nhanh:**
- #6925: Local GPU detection - closed sau 1 comment
- #6941: Dropdown clipping bug - merged fix #6963 cùng ngày
- #6928: Free cloud computer via MCP - closed không merge (proposal bị reject)

## 🐛 Ổn định & Bugs

**Critical:**
- **#6926** (P1): Session history loss khi compaction fail. Đã fix.

**High priority đã fix:**
- #6964 (P2): Reply destroyed by usage ValueError
- #6931 (P2): Compaction retry replay tool
- #6956 (P2): MCP proxy change không apply
- #6950 (P2): Conversation order không sync across device

**Open bugs:**
- **#6805**: Vision image silent fail (8 comment, chưa resolve)
- **#6929**: Usage frame validation edge case
- **#6965**: 3 issue - default model deprecation, xai_grok behavior, maxTokens duplicate

**Pattern:** Nhiều bug liên quan provider streaming & usage accounting. Team đang polish edge case sau major provider refactor.

## ✨ Yêu cầu tính năng

**Integration request:**
- **#6966**: Bowmark web_search provider (@Metroxe) - team Bowmark pitch typed function cho live website
- **#6802**: Lexmount Web Fetch reader (@luowenxi76-coder) - team Lexmount pitch alternative cho Jina Reader

**Feature request đã close:**
- **#6925**: Local GPU detection - rejected (1 comment rồi close)
- **#6928**: Free cloud computer via MCP - rejected

**Conflict PR:**
- **#6714**: Continue channel session from sidebar - vẫn open, có label [conflict]

## 💬 Phản hồi người dùng

**Pain point:**
- Vision image fail silently (#6805) - user frustrated vì không có error message rõ ràng
- Glass dialog clipping (#6941, #6963) - UX issue khi scale lớn

**Positive signal (implicit):**
- 28 PR merged trong 24h cho thấy team responsive
- Nhiều P2 bugfix cho thấy polish phase

**Provider feedback:**
- 2 vendor pitch integration trong cùng ngày (#6966, #6802) - signal adoption tăng

## 🗓️ Backlog & Roadmap

**Không có public roadmap** trong dữ liệu.

**Inferred priority từ label:**
- P1: Session stability
- P2: Provider reliability, UX polish, performance

**Open conflict:**
- #6714 (continue channel session) - feature có vẻ gần done nhưng conflict với code khác

**Trend:** Từ feature-heavy → stability phase. Repo ưu tiên fix edge case, refactor duplicate logic, polish UX thay vì ship feature mới.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo Zeroclaw ngày 2026-12-04

## 📊 Tóm tắt hôm nay

Không có release. Hoạt động tập trung vào cải tiến provider output handling (7 PRs liên quan), sửa bugs config và channel, và mở rộng tính năng Goal Mode. 6 bugs mới được báo cáo về config migration, live logs, và message handling.

## 🚀 Releases

Không có.

## 📈 Tiến độ dự án

### Provider & Model Handling (Nhóm PRs chính)
- **#12987-#13000**: Chuỗi 7 PRs refactor output observation
  - Mục tiêu: Giữ lại metadata gốc từ providers (thinking blocks, cache metrics, tool args, media)
  - Scope: OpenAI-compatible, Ollama, Bedrock Converse, OpenRouter, ACP
  - Pattern: Normalize schema trước khi project ra response
  - Lý do: Hiện tại mất thông tin sau khi convert sang internal format

### Goal Mode (#12995, #10341 tracker)
- Thêm `/goal objective` command - đọc/sửa mục tiêu runtime
- Start paused mode - operator approve trước khi chạy
- Theo roadmap V1/V2 đã accept (#8303, #9702)

### Security & Safety
- **#12797**: Emergency stop enforcement (phase 1 của #9390)
  - Daemon giờ là owner của estop state
  - Block cron, SOP, tool dispatch khi active
  - OTP cho resume command
- **#12596**: Browser credential grants độc lập
  - Tách quyền username/password vs TOTP per origin
  - Permissions panel trong web UI

### Infrastructure
- **#12819**: Web Quickstart dùng entered URL cho model discovery (không dùng default)
- **#12691**: Codex usage panel trong web chat
- **#11935**: CLI `zeroclaw cron runs` - đọc retained output

### Bug Fixes quan trọng
- **#12992**: Normalize whitespace tại tool-call stream seams (models thêm `\n\n` trước tool, concat tạo gap)
- **#12070**: Re-apply system prompt cap sau skill refresh
- **#12197, #12404, #12405**: Telegram reply context - bao gồm media captions, documents, photos/videos thành files

## 🔥 Điểm nổi bật cộng đồng

### External Contributions
- **#12994**: SpecStream tích hợp web search provider (từ @Specstreamai)
- **#12742**: TrustedRouter provider (từ @jperla, routes 6B+ tokens/day)
- **#11869**: Task-owned SSH reuse (từ @CastelloBrancoTecnologia, needs maintainer review)

### High-interaction PRs
- #12459: Browser voice cho OIDC sessions - blocked, cần rework session handling
- #12596: Browser auth scoping - 2-week review cycle, nhiều security discussion

## 🐛 Ổn định & Bugs

### Bugs mới (ngày 2026-12-04)
1. **#12998**: Discord/Matrix multi-message drop pre-tool narration (regression từ #12992)
2. **#12958**: Live Logs trống sau failed first page, không retry
3. **#12956**: Empty skill directory block skill name vĩnh viễn
4. **#12944**: `config migrate` giữ cả `channels` và `channels_config`, fail load
5. **#12943**: Empty channel section không có schema_version → broken alias
6. **#12932**: Config test mutate env trong multi-thread runtime

### Patterns
- Config migration (V3→V4) có nhiều edge cases chưa handle
- Channel streaming có race conditions (whitespace normalization, multi-message mode)
- Tool/skill lifecycle cleanup chưa đầy đủ

## 💡 Yêu cầu tính năng

### Đang implement
- Goal Mode objective editing
- Provider output fidelity (7-PR series)
- Emergency stop enforcement

### Pipeline
- Task-owned SSH reuse (#11869) - đợi maintainer review
- Local Turso backend (#12784) - draft, chờ design feedback
- Browser voice OIDC (#12459) - blocked on session rework

## 👥 Phản hồi người dùng

Không có discussion posts hoặc user feedback comments trong dataset. Issues tập trung vào technical bugs từ developers/contributors.

## 🗓️ Backlog & Roadmap

### From #10341 tracker
Goal Mode roadmap:
- ✅ V1: Basic implementation (#8303)
- ✅ V2: Enhanced features (#9702)
- 🔄 Current: Objective editing, pause mode (#12995)
- ⏳ V3: Future work (#9703) - chưa approve

### From #9390
Emergency stop phases:
- 🔄 Phase 1: Daemon enforcement (#12797)
- ⏳ Phase 2+: TBD

### Infrastructure priorities
- Config migration stability
- Provider output preservation
- Channel streaming reliability
- Credential scoping model

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 2026-12-04

## 📊 Tóm tắt hôm nay

Ngày yên tĩnh. Hai PR dependency cũ bị đánh dấu stale. Hai PR cũ (#1558, #2810) bị đóng sau nhiều tháng mở.

## 🚀 Releases

Không có.

## 📈 Tiến độ dự án

**PR đóng:**
- **#1558** (mở từ 2026-03-14): Merge nhiều fix từ PR cũ (#1344, #1342, #1341, #1331). Đóng sau 9 tháng không merge.
- **#2810** (mở từ 2026-05-07): Sync 1095 commits từ upstream + forward-port customization cho magicform. Đóng sau 7 tháng. Cho thấy fork này không còn sync với upstream nữa hoặc đã sync qua cách khác.

**PR mở (stale):**
- **#3474**: Bump AWS SDK v2 từ 1.42.0 → 1.48.0 (Go)
- **#3473**: Bump Azure SDK azcore từ 1.22.0 → 1.24.0 (Go)

Cả hai từ dependabot, mở từ 2026-11-26, cập nhật cuối 2026-12-03 (đánh stale).

**Xu hướng:**
- Dự án Go-based, dùng AWS + Azure SDK
- Dependabot đang chạy nhưng PR dependency không được merge kịp → tích tụ technical debt
- Việc đóng PR sync upstream lớn (#2810) báo hiệu fork đã diverge hoặc maintainer thay đổi chiến lược

## 💬 Điểm nổi bật cộng đồng

Không có. Các PR không có comment hay reaction (👍: 0).

## 🐛 Ổn định & Bugs

Không có issue hay PR bug mới trong 24h. PR #1558 merge nhiều fix cũ nhưng đã bị đóng không merge → các bug đó vẫn tồn tại trong codebase chính.

## ✨ Yêu cầu tính năng

Không có.

## 🗣️ Phản hồi người dùng

Không có hoạt động từ cộng đồng. Repo thiếu engagement.

## 🗓️ Backlog & Roadmap

**Backlog:**
- 2 PR dependency stale cần review/merge
- Fix từ #1558 bị bỏ lại

**Roadmap:**
Không có thông tin. Dựa vào việc đóng PR sync upstream, có thể dự án đang shift sang phát triển riêng hoặc giảm maintenance.

---

**⚠️ Cảnh báo:** Dự án có dấu hiệu low maintenance. Dependency updates tích tụ, PR cũ đóng không merge, không có hoạt động community.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw ngày 2026-12-04

## 1. Tóm tắt hôm nay

Không có release mới. Hoạt động chính tập trung vào bảo mật (bump cross-spawn fix CVE), cải thiện logging (thêm date vào log entry), fix bug agent-to-agent message delivery, và 2 PR refresh image tự động. Phát hiện bug nghiêm trọng: Claude safeguard refusal phá chat session cho đến khi `/clear`.

## 2. Releases

Không có release mới trong 24 giờ qua.

## 3. Tiến độ dự án

**Merged/Closed:**
- 🔒 #4630: bump `cross-spawn` 7.0.6 → 7.1.2 fix CVE-2026-137199 (đã merge)
- ❌ #4626: attempt giới hạn cross-session context khi message refer tới nó (closed - approach không đúng)

**Active PRs quan trọng:**
- 🐛 #4628: fix OpenCode plugin install kill first turn của container mới (startup blocking)
- 📝 #4627: thêm date vào mọi log entry (hiện tại chỉ có time, khó đọc log cũ)
- 🔧 #4032: báo agent khi message fail deliver permanently thay vì im lặng
- ⚙️ #4599: bump eslint 9.39.4 → 10.15.0 (dependency maintenance)

**Feature PRs chờ review:**
- 🚀 #4442: `/add-antigravity` skill chạy agent trên Google Gemini + Antigravity CLI
- 📧 #3726 + #4218: Proton Mail channel qua Bridge (skill + adapter, split 2 PR)
- 🔍 #4541: `/add-deja` skill search past sessions locally

**Bot automation:**
- #4629, #4624: auto-refresh agent image (v2026.11.0 → hardened variants)

## 4. Điểm nổi bật cộng đồng

🔥 **#4625 - Bug nghiêm trọng**: Claude safeguard refusal một lần → toàn bộ chat session hỏng cho đến khi user gửi `/clear`. Opus 5.5 từ chối reply về unlock smart speaker, sau đó mọi message đều lỗi. 0 comment, mới mở, cần attention cao.

## 5. Ổn định & Bugs

**Critical:**
- #4625: safeguard refusal breaking session - chưa có fix, 0 activity

**Active fixes:**
- #4628: OpenCode plugin install block event loop ~1 phút, kill first turn
- #4032: delivery failure không reach agent, agent tưởng message đã gửi
- #4627: log thiếu date, misread old error thành current

**Bảo mật:**
- CVE-2026-137199 đã fix (cross-spawn bump)

## 6. Yêu cầu tính năng

- **Antigravity provider** (#4442): run agent trên Google Gemini, switch per group
- **Proton Mail channel** (#3726, #4218): native IMAP/SMTP qua Bridge container
- **Session search** (#4541): `/add-deja` search past coding sessions local

## 7. Phản hồi người dùng

#4625 phản ánh vấn đề UX nghiêm trọng: một safeguard trigger → agent stuck hoàn toàn. User phải biết workaround `/clear`. Chưa thấy response từ maintainer.

## 8. Backlog & Roadmap

Không có roadmap update ngày hôm nay. 

**Trend quan sát:**
- Provider expansion (Antigravity/Gemini)
- Channel expansion (Proton Mail)
- Container tooling (OpenCode fix, session search)
- Security hardening (CVE patch, delivery feedback)
- Observability (logging improvement)

**Vấn đề cần attention:**
- #4625 critical - safeguard bug
- #4032 delivery notification - open từ 2 tháng
- #3726, #4218 Proton Mail - open từ 3 tháng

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

# 📊 Báo cáo QwenPaw ngày 2026-12-04

## 1. Tóm tắt hôm nay

Phát hành beta.2 (v2.3.1-beta.2) và chuẩn bị beta.3. Tập trung sửa lỗi nhỏ: JSON parsing, context overflow recognition, console UX. Hoạt động chủ yếu maintainer merge và cleanup, không có tương tác cộng đồng lớn.

## 2. 🚀 Releases

**v2.3.1-beta.2** (2026-12-03):
- Sửa plugin RPC error logging (#8818)
- Dừng tool configuration refresh loop (#8862) 
- Đếm Anthropic cache tokens trong context meter
- Cleanup test leaks (#8031)

Beta release trung gian, focus chất lượng và ổn định trước phát hành chính thức.

## 3. 📈 Tiến độ dự án

### PRs đang review (quan trọng):

**#8719** - Runtime base-path deployment (size/XXXL)
- Hỗ trợ `QWENPAW_BASE_PATH` cho reverse proxy
- Console và API chạy dưới prefix tùy chỉnh
- Giải quyết vấn đề deploy behind gateway

**#8649, #8647, #8648** - Local model engine (stack 3 PRs)
- llama.cpp GPU controls + auto-update
- Managed MLX engine cho Apple Silicon
- Console UI controls cho local engines
- Cho phép chạy model offline, tự động cập nhật runtime

**#8376** - PowerContext v1.4.1 integration (size/XXXL)
- API prepared context và Artifact
- Reuse profiles, topic memories, atomic memories
- Large-scale memory backend

### Bugfix PRs merged/đang merge:

- #8615: Gateway context-overflow 400s recognition
- #8974: `max_input_tokens` trong OpenAI discovery
- #8907: Skip empty text blocks trong response extract
- #8905: JSON pointer RFC 6901 compliance (array index)
- #8932: Video memory segment cap
- #8917, #8915, #8911, #8909, #8933: JSON parsing và validation fixes
- #9058: Configurable browser screenshot directory
- #9027: Reclaim leaked channel routes
- #9054: Honor persisted CORS origins
- #9048: Feishu WebSocket reconnection recovery

**Xu hướng**: Hardening existing features. JSON parsing rework, edge case handling, resource cleanup. Nhiều PR từ @passionworkeer (contributor mới?), maintainer review nhanh.

## 4. 💬 Điểm nổi bật cộng đồng

**#9056** - Performance degradation trên NAS (5 comments, mới nhất):
> "Phiên bản hiện tại chậm hơn, không mượt như trước. Có phải do thêm quá nhiều tính năng chiếm RAM?"

Người dùng báo giảm hiệu năng. Chưa có câu trả lời từ maintainer. Issue quan trọng cho embedded/low-spec deployments.

**#8184** - Doom-loop gate kills legitimate polling (5 comments):
Doom-loop detection cắt task hợp lệ đang chờ background job. Vấn đề logic phức tạp, chưa resolve.

**#8979** - `chats.json` empty, session untouched (3 comments):
Người dùng mất session data. Liên quan migration hoặc lỗi serialization.

**#5101** - Optimize agent loop for stable long tasks (2 comments):
Đề xuất cải thiện stability cho long-running automation workflows.

Tương tác thấp. Cộng đồng nhỏ hoặc người dùng chủ yếu passive.

## 5. 🐛 Ổn định & Bugs

### Bugs đang fix:

**JSON parsing** (nhiều PRs #8917, #8915, #8909):
- Extract JSON từ unstructured output thất bại với trailing prose
- `extract_json` lấy substring sai khi có stray brackets
- `_find_balanced_json` không validate candidate
- Ảnh hưởng creator và video memory modules

**Context/memory**:
- #8615: Gateway không nhận diện context overflow 400
- #8974: Model discovery bỏ sót `max_input_tokens`
- PowerContext integration (#8376) để mở rộng capacity

**Channels**:
- #9027: Leaked active routes gây capacity error
- #9055: WeChat split long text mid-sentence
- #9048: Feishu WebSocket không reconnect sau lỗi

**Console UI**:
- #9033: Session switching race condition, stale submission
- #9035: `crypto.randomUUID` lỗi trên plain HTTP
- #8978: Desktop external links không hoạt động (window.open)

**Deployment**:
- #9054: `QWENPAW_CORS_ORIGINS` config không apply sau restart

### Vấn đề lớn chưa giải quyết:

- #9056: NAS performance degradation
- #8184: Doom-loop gate false positive
- #7775: `max_iters` ends turn without warning

## 6. ✨ Yêu cầu tính năng

**#9058** - Configurable screenshot directory:
Browser screenshots ghi vào project directory, trộn với source. Cho phép set `browser.screenshot_dir`.

**#8610** - Compact tool call display:
Tool calls chiếm nhiều dòng trong IM. Thêm format `name_only` và `compact` (80 char preview).

**#7880** - Escalation-only tool policy hooks:
Cho phép plugin hook vào pre-tool-call policy (external classifiers, org checks).

**#8719** - Runtime base-path:
Deploy console/API dưới reverse proxy prefix (`/qwenpaw/*`).

**Local model engines** (#8649, #8647, #8648):
llama.cpp GPU, MLX engine, console controls. Tăng khả năng offline.

**PowerContext memory** (#8376):
Prepared context, artifact APIs, reuse memories.

## 7. 🗣️ Phản hồi người dùng

Phản hồi ít. Issue #9056 quan trọng nhất (performance regression trên low-spec hardware). Người dùng Trung Quốc báo NAS deployment chậm, chờ response từ team.

#8184 phản ánh doom-loop gate quá aggressive, cắt legitimate polling tasks. Vấn đề thiết kế, cần điều chỉnh heuristics.

Nhiều bug reports từ corner cases (JSON parsing edge cases, channel reconnect, desktop app links). Chất lượng QA cần cải thiện hoặc test coverage chưa đủ.

## 8. 🛤️ Backlog & Roadmap

**Beta.3 đang prepare** (#9047):
Bump version sau beta.2. Release cadence nhanh, sprint ổn định.

**Ưu tiên ngắn hạn** (từ open PRs):
- Base-path deployment (#8719) - large PR, nhiều adoption requests
- Local model engines (#8649, #8647, #8648) - stacked PRs, feature lớn
- PowerContext v1.4.1 (#8376) - memory scalability

**Tech debt cleanup**:
- JSON parsing hardening (đang merge nhiều fixes)
- Channel protocol reliability (#9027, #9048)
- Console UX polish (#9033, session switching)

**Chưa address**:
- Performance regression (#9056) - critical cho embedded use cases
- Doom-loop heuristics (#8184) - cần rework logic
- Max iterations silent failure (#7775)

No explicit public roadmap. Backlog inferred từ open PRs và issues.

---

**Nhìn chung**: Maintenance mode, hardening phase trước release lớn. Focus JSON parsing, channel reliability, deployment flexibility. Cộng đồng nhỏ, nhiều contribution từ 1-2 active maintainers. Performance regression issue quan trọng, cần tracking.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*