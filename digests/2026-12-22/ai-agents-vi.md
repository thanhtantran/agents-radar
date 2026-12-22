# Bản tin Hệ sinh thái Hermes Agent 2026-12-22

> Issues: 146 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-22 02:00 UTC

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

# Báo cáo Hermes Agent - 2026-12-22

## 📊 Tóm tắt hôm nay

Ngày 21/12 phát hành **canary v1.0.8**. Hôm nay có 30 PR mới (13 đang mở), tập trung fix bugs Desktop, gateway performance, security holes trong MCP/skills. Issues quan trọng: session state corruption (#173654 - P1), context compaction blocking writes 21-33s (#173523), mobile push pairing fail (#173161).

## 🚀 Releases

### canary.20261221T065238Z-v1.0.8 (21/12/2026)

Release canary, không có changelog chi tiết. Build cho macOS Apple Silicon (DMG), Windows x64 (MSIXBUNDLE manual).

## 🔧 Tiến độ dự án

### PRs quan trọng (đang mở)

**Performance & Stability:**
- #173533: serialize turn admission, fix 13 concurrency bugs trong tui-gateway (session state races)
- #174383: warm imports + skill headers khi session idle → giảm first-turn latency
- #173523: compaction giữ state.db writer mutex 21-33s, chặn turn-lease writes
- #174378: limit mounted history, skip draft-only renders → fix Desktop typing lag trong hosted rooms

**Security fixes:**
- #174385: đọc plugin locale files trong plugin host (sandbox escape nếu dùng `plugins.host.launcher`)
- #174386: install đúng skill version đã preview (TOCTOU attack - user đọc v1, server cài v2)
- #173089: env-scrub thiếu `MCP_OBSIDIAN_API_KEY`, `MS_GRAPH_*` → leak qua terminal/execute_code

**Desktop bugs:**
- #174370: peer-client messages (Mobile → Desktop) không hiện live, chỉ thấy reply
- #173865: Files tree không follow session owner → ENOENT khi chat với profile khác
- #174388: errors > 100KB freeze window; sessions có unusual ids không hiện sidebar

**Tool fixes:**
- #174331: OpenAI-compatible TTS trả WAV thay vì PCM → Desktop playback fail
- #174376: background process completion chứa wrapper control markers (`__HERMES_PIPE_<id>__`)
- #174330: Mattermost thread target (`<channel>:<root_post>`) parse fail → 403

**Merged:**
- #163290: delegation routes có standing instructions + tool cap cho subagents
- #167235: mask Slack refresh/client tokens trong logs (xoxe-, xoxc-, xoxd-)
- #171370: MCP refreshed tokens tạo file với 644 trước khi chmod → race window (CodeQL #2541)

### Issues nổi bật

**P1 - Critical:**
- #173654 (5💬): **switch model giữa chừng xóa toàn bộ context**, turn sau bị treat như first message → compression fail với `error_revision_conflict`

**P2 - High:**
- #163051 (24💬): Desktop redesign tracker - 15+ UX regressions
- #167593 (11💬): answer + background notice fold thành "Worked for" và mất
- #173351 (6💬): write refused bởi `HERMES_WRITE_SAFE_ROOT` vẫn summarize thành "wrote to" sau compaction
- #173161 (4💬): Android push pairing không bao giờ reach host → "Couldn't pair", PLUGIN Unknown
- #173610 (3💬): gateway hygiene compaction đánh dấu read chat thành unread không có reply mới

**Performance:**
- #170560: overflow recovery vẫn chạy model compaction sau khi truncate tool results thay vì retry ngay
- #159245: dashboard change watcher poll mỗi 0.5s mãi mãi sau khi client cuối disconnect

## 💡 Điểm nổi bật cộng đồng

**Yêu cầu nhiều nhất:**
- #148341 (22💬, 3👍): Mobile iOS/Android không có i18n, mặc dù Desktop/web có 17 ngôn ngữ
- #167238 (9💬): Desktop cần group by Agents/Sessions/Projects + Status sort để "Needs input" lên đầu
- #163539 (3💬): Mobile cần swipe-to-reply để quote message (như WhatsApp/Telegram)

**Plugin ecosystem:**
- #174391: thêm `windows-toast` vào catalog (native Windows notifications)
- #173322: bump Advanced plugins (clarify, scout, kanban-enhance)
- #173612: `model-radar` 0.5.0 - watch Hugging Face/GitHub releases cho local models

## 🐛 Ổn định & Bugs

**Session state corruption:**
- #140858: running card với unresolved owner receipt + no worker_bound → unreclaimable mãi mãi
- #164591: cold local restore rebind sai segment của chính lineage nó
- #127671: compressed `--source tool` session tạo lineage mới thay vì giữ 1 lineage

**Desktop stability:**
- #135623: read-aloud đọc lại previous reply sau khi send message mới (intermittent)
- #77253 (18💬): code blocks không có language tag/text/yaml không render (misclassified as prose)
- #151133: profile thứ 2 trên cùng host fail với `JsonRpcGatewayError: profile_mismatch`

**Gateway/Backend:**
- #30708: BlueBubbles adapter thiếu inbound dedup → duplicate processing + 2 parallel sessions
- #133946: `pre_tool_call` approval escalations không reach transport (`_ACTION_GATE transport=False`)
- #169556: Kanban notifier wake-retry livelock - rewind event cursor mỗi 5s mãi mãi

**Docker/Install:**
- #137493: `--storage-opt` probe tạo doomed container mỗi process → dockerd spam
- #137036: `hermes pm install` fail trên ZFS với "Operation not supported (os error 95)"
- #149586: NixOS module tạo group-write hermesHome → CLI reject `unsafe_control_permissions`

## 🎯 Yêu cầu tính năng

**High demand:**
- #145607 (3👍): webapp branding configurable - tab title, favicon/logo, welcome copy
- #156240 (2👍): mobile push set app badge = unread count
- #166022: opt-in fallback khi subscription quota exhausted thay vì fail đến reset

**Workflow:**
- #91030: Desktop sidebar tách Projects/Sessions thành 2 sections với sorting riêng
- #100944: Kanban - deny worker create/link per profile nhưng giữ lifecycle tools
- #29244 (8👍): distributed Kanban - central board observe workers trên nhiều hosts

**Integration:**
- #7368: stream thinking/reasoning trên Telegram với collapsible blockquote
- #171326: Mobile iOS GPT-Live voice call hiện "Invalid value: 'ses...ute'" (mute event unsupported?)

## 👥 Phản hồi người dùng

**Pain points:**

1. **Context/session handling rất buggy:**
   - Switch model mid-session = mất toàn bộ history (#173654)
   - Compression tạo lineage mới khi không nên (#127671, #164591)
   - Gateway hygiene đánh unread không có lý do (#173610)

2. **Desktop UX regressions sau redesign:**
   - 15+ issues tracked (#163051)
   - Không thấy unread/attention signal cho Bot Chat (#163042)
   - Files tree không follow session owner (#173865)
   - Messages từ peer client không hiện live (#174370)

3. **Mobile app thiếu features cơ bản:**
   - Không có i18n (#148341)
   - Messages từ web không sync (#174207)
   - Push pairing fail trên self-hosted (#173161)

4. **Performance issues tích lũy:**
   - Compaction block writes 20-30s (#173523)
   - Dashboard watcher poll mãi khi idle (#159245)
   - Desktop lag trong long hosted rooms (#174378)

**Positive:**
- Plugin catalog mở rộng tốt (windows-toast, model-radar, advanced plugins)
- Security fixes đều có test cases + CodeQL integration
- Standing instructions cho delegation routes (#163290) giải được specialist subagent use case

## 📋 Backlog & Roadmap

**Ưu tiên cao (từ P1/P2 issues):**
- Fix session state corruption cluster (#173654, #164591, #127671, #140858)
- Desktop redesign polish (#163051 tracker - còn nhiều items)
- Gateway concurrency fixes (#173533 - 13 bugs found)
- Mobile parity (i18n #148341, push #173161, sync #174207)

**Tech debt:**
- Context window management (#132780 - không bound được upward, #170560 - recovery không tối ưu)
- Kanban reliability (#169556 livelock, #140858 unreclaimable cards)
- Security hardening (MCP OAuth #165799, env scrub #173089, skill TOCTOU #174386)

**Infrastructure:**
- Distributed Kanban (#29244 - 8👍, nhiều enterprise users quan tâm)
- Webapp customization (#145607 - self-hosted branding)
- Better local model tooling (model-radar plugin addressing this)

**Xu hướng:** focus stability > features - 70% PRs hôm nay là fixes, không có feature PRs lớn ngoài delegation routes đã merge.

---

## So sánh hệ sinh thái chéo

# Báo cáo so sánh hệ sinh thái AI Agent - 2026-12-22

## 1. 📊 Tổng quan hệ sinh thái

Hệ sinh thái agent 2026 chia 3 tier rõ:

**Enterprise tier** (Hermes, OpenClaw): vài trăm issues, 500 PRs, release cadence đều. Focus stability + security hardening. Community active, production feedback nhiều.

**Mid-tier** (NanoBot, Zeroclaw, QwenPaw): 10-50 issues, 50 PRs. Polish features + fix edge cases. Vài user contribute.

**Experimental/niche** (PicoClaw, NanoClaw, NullClaw, IronClaw): <10 issues. Minimal activity hoặc single-contributor.

Chung: security sweep (sandbox escape, OAuth, env leak), performance (context compaction, concurrent turn), channel stability (Telegram/Matrix/WhatsApp).

---

## 2. 🔢 Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | 🔥 Hotness | 👥 Engage | ⚡ Velocity |
|-------|--------|-----|----------|-----------|-----------|-----------|
| **Hermes Agent** | 146 | 500 | 1 | 🔥🔥🔥 | High (20+ 💬) | Moderate (canary) |
| **OpenClaw** | 44 | 500 | 3 | 🔥🔥🔥 | Medium (9 💬) | High (3 release) |
| **QwenPaw** | 10 | 50 | 0 | 🔥🔥🔥🔥 | High (26 item feedback) | Very High (50 PR/day) |
| **NanoBot** | 11 | 50 | 0 | 🔥🔥 | Low (0 💬) | High (23 PR merged) |
| **Zeroclaw** | 9 | 50 | 0 | 🔥🔥 | Low (3-4 💬) | Moderate (11 merged) |
| **NanoClaw** | 8 | 46 | 0 | 🔥 | None (0 💬) | Moderate (11 closed) |
| **PicoClaw** | 9 | 1 | 0 | ❄️ | Very Low (0-4 💬) | Stalled (1 PR stale) |
| **NullClaw** | 0 | 2 | 0 | ❄️ | None | Minimal (2 dep PRs) |
| **IronClaw** | 1 | 0 | 0 | ❄️ | None | Minimal (1 feature request) |

**Chú thích:**
- **Hotness**: activity density 24h
- **Engage**: max comments/reactions per issue
- **Velocity**: PR merge rate + release frequency

---

## 3. 🎯 Vị thế Hermes Agent

### Điểm mạnh

**Mature platform leader:**
- 500 PRs = deepest codebase, nhiều contributor
- 146 issues nhưng có roadmap (Desktop redesign #163051 tracker, delegation routes merged)
- Security proactive: CodeQL integration, standing instructions gating
- Multi-channel: Telegram/Slack/Discord/Mattermost, mobile push pairing
- Plugin ecosystem: catalog mở rộng (windows-toast, model-radar, advanced plugins)

**Production battle-tested:**
- Issues reflect real usage (session state corruption, context compaction 20-30s block)
- Mobile parity roadmap (#148341 i18n, #173161 push)
- Enterprise concerns: distributed Kanban (#29244 - 8👍), webapp branding (#145607)

### Điểm yếu

**Stability debt accumulating:**
- P1 critical: switch model mid-session xóa toàn bộ context (#173654)
- Gateway concurrency: 13 race bugs found (#173533)
- Desktop redesign: 15+ UX regressions (#163051)
- Context management: không bound upward (#132780), overflow recovery không tối ưu (#170560)

**Complexity tax:**
- Session lifecycle bugs (cold restore rebind sai #164591, compression tạo lineage mới #127671)
- 70% PRs hôm nay = fixes, không có big feature ngoài delegation routes

### Kết luận vị thế

Hermes = **incumbent leader gặp scaling pain**. Desktop redesign rushed → regressions. Context system chưa handle edge cases tốt. Nhưng đang address methodically: delegation routes cho subagents, security hardening, plugin ecosystem.

Trade-off rõ: breadth (nhiều channel, mobile, desktop, web) vs depth (ổn định từng piece chưa đủ).

---

## 4. 🛠️ Hướng kỹ thuật chung

### Security hardening wave (tất cả projects)

**Sandbox escape fixes:**
- PicoClaw: 7+ workspace bypasses (#3479, #3480), shell injection CVE (#3500)
- OpenClaw: sandbox docs leak (#229378), OAuth proxy (#203326)
- Zeroclaw: Windows cmd.exe hijack (#12314), skill argv injection (#12744)
- Hermes: MCP OAuth tokens leaked (#171370), env scrub thiếu keys (#173089)

**Pattern:** 2026 Q4 = audit season. Nhiều dự án discover tương tự bugs cùng lúc → có thể shared advisory hoặc security researcher đang scan ecosystem.

### Context/session management

**Common pain:**
- Compaction bugs: QwenPaw 3.49M token leak (#9295), Hermes block writes 21-33s (#173523)
- State corruption: Hermes switch model xóa history (#173654), NanoClaw message drop trên timing races (#4720, #4719)
- Lineage handling: Hermes cold restore rebind sai (#164591)

**Solutions emerging:**
- OpenClaw: model fallback giữ tool results (#227712 fix)
- QwenPaw: compact estimator fix CJK low-count
- Hermes: serialize turn admission (#173533)

### Channel stability focus

**Telegram/Matrix/WhatsApp fixes across projects:**
- Zeroclaw: Nostr NIP-44 split (#13543), Matrix thread approval (#12224), WhatsApp image save (#11259)
- OpenClaw: Talk realtime OAuth proxy (#203326), WebRTC browser fails
- NanoBot: Telegram topic title model preset (#7475)
- Hermes: Mattermost thread parse (#174330), Mobile push pairing (#173161)

**Insight:** Multi-channel support = major differentiation nhưng testing burden cao. Mỗi platform có quirks (Telegram topics, Matrix threads, Nostr DM relays).

### Performance optimizations

**Common targets:**
- Gateway idle polling: Hermes dashboard watcher 0.5s mãi (#159245)
- First-turn latency: Hermes warm imports (#174383), NanoBot fast first reply (#8804)
- Render performance: NanoBot shader/reflow overhead (#7491), Hermes Desktop typing lag (#174378)

---

## 5. 🔀 Điểm khác biệt

### Chiến lược sản phẩm

**Hermes (breadth-first):**
- Multi-platform (Desktop, mobile, web, CLI)
- Multi-channel (8+ adapters)
- Plugin marketplace
- Trade-off: 15+ UX regressions sau Desktop redesign, stability debt

**OpenClaw (depth-first):**
- Gateway-centric, 3 release tiers (stable/beta/LTS)
- Focus session recovery + automation tooling
- Trade-off: update failures nhiều, auth complexity

**QwenPaw (velocity over stability):**
- 50 PR/day, aggressive feature push
- Multi-agent mid-chat switch (#9165), Codex toggle
- Trade-off: bug density cao (3.49M token leak, task routing wrong session)

**Zeroclaw (modular ecosystem):**
- Rust core + skill system
- MCP + native tools hybrid
- Trade-off: security model có gaps (Windows hijack, argv injection)

**NanoBot (polish over features):**
- WebUI performance obsessed
- 3 i18n ngày 22/12 (Swedish, Latvian, Polish)
- Trade-off: minimal external contribution (0 💬)

### Cộng đồng

**Enterprise engagement (Hermes, OpenClaw):**
- Production feedback (distributed Kanban, NFS state issues)
- Compliance concerns (WCAG, OAuth-only OpenAI)
- Self-hosted branding requests

**Developer-first (Zeroclaw, QwenPaw):**
- Security researchers active (CVE reports, bypass PoCs)
- Architecture discussions (Goal Mode tracker, messaging unify)

**Single-team (NanoBot, NanoClaw, PicoClaw):**
- Internal development, minimal external PRs
- Fast iteration nhưng feedback loop hẹp

---

## 6. 📈 Mức độ trưởng thành cộng đồng

### Tier 1: Mature (Hermes, OpenClaw)

**Indicators:**
- 100+ open issues sustained
- Multi-year release history
- Enterprise user feedback
- Security disclosure process
- Roadmap trackers (Hermes #163051 Desktop redesign)

**Challenges:**
- Technical debt accumulation
- Backward compatibility burden
- Update migration failures (OpenClaw 10+ issues)

### Tier 2: Growing (Zeroclaw, QwenPaw, NanoBot)

**Indicators:**
- 10-50 issues, active triage
- Feature velocity high
- Some external contributors
- Security awareness (Zeroclaw Goal Mode tracker, QwenPaw skill scan)

**Challenges:**
- Stability vs velocity trade-off
- Contributor onboarding (documentation gaps)
- Testing coverage thin

### Tier 3: Experimental (PicoClaw, NanoClaw, NullClaw, IronClaw)

**Indicators:**
- <10 issues
- Single or few contributors
- Proposal phase features

**Risk signals:**
- PicoClaw: 8 critical bugs marked stale → maintainer abandoned?
- NullClaw/IronClaw: minimal activity → proof-of-concept stage?

---

## 7. 🔮 Tín hiệu xu hướng

### 1. Security hardening mandatory

Sandbox escape epidemic → insurance policy cho production deploy. Expect:
- Formal verification tools (QwenPaw TLA+ models #9496)
- Penetration testing standard
- CVE disclosure processes

### 2. Context management crisis looming

3.49M token leak (QwenPaw), 21-33s compaction block (Hermes), switch model xóa history (Hermes) → fundamental design flaws.

**Solution paths:**
- Incremental compaction (không hold writer mutex)
- Bounded context windows (hard limits)
- Stateless turn execution (agent không giữ state qua turns)

### 3. Multi-agent coordination emerging

- Hermes delegation routes + standing instructions (#163290)
- QwenPaw messaging unify (#9286)
- OpenClaw automation impact preview (#188850)

**Next:** orchestration patterns, approval gates, task boards.

### 4. Channel adapters commodity

Telegram/Matrix/WhatsApp = table stakes. Differentiation shift to:
- **Quality:** Hermes push pairing, NanoBot topic model preset
- **Ecosystem:** Zeroclaw MCP + native tools
- **Performance:** NanoBot streaming markdown, overlay scrollbars

### 5. Developer experience focus

- Quick Add Model (QwenPaw #8434)
- Fast first reply (NanoBot #8804)
- Session ID copy (QwenPaw #9400)
- Webapp branding (Hermes #145607)

**Trend:** onboarding friction = adoption blocker. 1-click setup wins.

### 6. Search provider fragmentation

4 dự án thêm Context.dev (OpenClaw #203607, NullClaw #1106, IronClaw #8182, QwenPaw #9409). Signals:
- User không muốn self-host search infrastructure
- API key management friction
- Demand for zero-config options

**Prediction:** search abstraction layer standard, mỗi agent support 3-5 providers.

### 7. Mobile parity lag

Hermes #148341 (22💬): mobile không có i18n, Desktop/web có 17 ngôn ngữ.

**Gap widening:** Desktop/web feature velocity > mobile. PWA không đủ, native apps cần investment.

---

## 🎯 Kết luận chiến lược

**Hermes Agent vị trí:** incumbent leader, codebase rộng nhất, enterprise traction. Nhưng stability debt + Desktop redesign regressions = vulnerability window.

**Threat:** QwenPaw velocity (50 PR/day) nếu ổn định bugs → catch up features nhanh. OpenClaw depth-first nếu nail session recovery + automation → enterprise wedge.

**Opportunity:** Plugin ecosystem + delegation routes = moat nếu execute tốt. Mobile parity + context management fixes = defensive moves cần thiết.

**Industry trend:** 2027 consolidation phase. Projects không fix security/context bugs sẽ lose trust. Multi-agent orchestration = next battleground.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw 2026-12-22

## 1. Tóm tắt hôm nay

Phát hành 3 releases (v2026.12.18-beta.3, v2026.12.17, v2026.11.34). Tập trung sửa lỗi critical: model fallback quota (#227712), cron double-run (#227449), sandbox docs leak (#229378). 44 issues open, nhiều liên quan auth/session-state. PRs chủ yếu fix bugs, refactor, OpenTelemetry migration.

## 2. Releases

**v2026.12.17** (stable):
- Model fallback tiếp tục từ tool results khi hết quota, không mất progress
- Sửa cron chạy 2 lần sau Gateway restart
- Apple devices: fork/rewind conversation giữ documents + cảnh báo file missing

**v2026.11.34** (extended-stable/LTS):
- Gateway-only, tháng 11 + security fixes
- Safer config resets, clear credentials

**v2026.12.18-beta.3**:
- Giống v2026.12.17 highlights

## 3. Tiến độ dự án

**Merged PRs:**
- #229138: Stop MaxListenersExceededWarning khi cold archive preparation
- #189667: Migrate OpenTelemetry SDK 3
- #188850: Preview automation impact trước khi đổi default models
- #186890: Session creation recovery sau Gateway restart

**Open PRs quan trọng:**
- #229970: Revert #228715, sửa sandbox docs show up trong Git (1100+ files untracked)
- #229961: Fix OpenClaw ID v2 browsers start child sessions
- #190170: Choose how follow-ups interrupt active work (feature, XL size)

**Xu hướng:**
- Nhiều refactor PRs (simplify config parsing, resolve models together)
- Tăng coverage test (watch-pr-ci, compaction proof)
- Security-sensitive PRs tăng (#229961, #188494)

## 4. Điểm nổi bật cộng đồng

**Issues nhiều bình luận:**
- #192088 (9 comments): config.patch không nói Gateway tự restart
- #203326 (7 comments): Talk realtime consult fail với OAuth-only OpenAI
- #205487 (6 comments): claude-cli không pass --thinking-display, Opus 5.5 thinking empty

**Issues mới P1/P2:**
- #229950: amazon-bedrock không gửi reasoning effort cho OpenAI GPT
- #229953: Cron gửi duplicate alert tới global webhook
- #229960: TUI gửi image của draft tiếp theo với message trước

## 5. Ổn định & Bugs

**Critical bugs fixed:**
- #229102: MaxListenersExceededWarning khi Gateway start
- #227449: Cron run twice sau restart
- #229378: Sandbox docs leak vào Git workspace

**Bugs open chờ fix:**
- #226377: WebChat retry busy Codex thread 9 phút, không stop background command
- #211879: State on NFS fail (sidecar locks, SQLite, migration snapshot)
- #203191: iOS dream diary text không wrap/scroll
- #229956: Active-memory timeout 15s mỗi ACP-bridge turn

**Patterns:**
- Auth/session-state issues nhiều (#203326, #203179, #229961)
- WebRTC/Browser Talk problems với OAuth proxy (#203219)
- Windows-specific issues (#188726 - node exec pending)

## 6. Yêu cầu tính năng

**Feature PRs:**
- #190170: Choose follow-up interrupt behavior (queued PR)
- #188908: Automation tool preparation + runtime defaults
- #203607: web_fetch trả publishedTime/modifiedTime

**Feature requests:**
- #216881: Sort sessions by label (natural order) trong sidebar
- #213549: Opt-in retry khác sign-in khi CLI hit usage limit
- #216928: Matrix auto-treat 2-person room là DM

## 7. Phản hồi người dùng

**Update failures nhiều:**
- 10+ issues update failure (gateway-stop-unverified, package-update)
- Platforms: darwin/arm64, linux/x64
- Versions: 2026.11.x → 2026.12.x

**Pain points:**
- Onboarding khó: #229933 (WSL không mở dashboard), #203224 (--skip-ui mở recovery chat)
- Automation complexity: #203361 (isolated jobs tích lũy unbounded windows)
- NFS/distributed storage issues: #211879

**Positive signals:**
- Model fallback improvements đánh giá cao
- Session recovery cần thiết (#186890 merged)

## 8. Backlog & Roadmap

**Planned work (inferred from open PRs/issues):**
- Personal instructions gating (#188494 - needs proof)
- Attachment file/message size config (#187672)
- OpenAI distribution decoding optimization (#189982)
- Skill Workshop usage counters parity (#229112)

**Blockers:**
- Security reviews pending nhiều PRs
- Proof/screenshots cần cho UI changes
- Windows environment testing (#188726)

**Priorities (label analysis):**
- P1: 3 issues (NFS state, session recovery, agent exec state-dir)
- P2: 35 issues (majority - auth, session-state, ux-friction)
- P3: 6 issues (refactors, test improvements)

---

**Tín hiệu tổng thể**: Mature phase - nhiều stability fixes, refactoring, edge case handling. Community active với update failures + auth complexity feedback. Release cadence ổn định (beta → stable → LTS). Security reviews bottleneck vài PRs lớn.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot 2026-12-22

## Tóm tắt

Ngày polishing WebUI với 23 PR merged. 3 bản i18n mới (Swedish, Latvian, Polish). Cải thiện performance render, streaming markdown, GPU shader. Fix channel form validation, Telegram topics, WeCom tool hints. Zero release.

## Tiến độ dự án

### WebUI Performance & UX (trọng tâm hôm nay)

**Performance improvements:**
- #7491: Giảm overhead shader, streaming markdown, React rerender, layout reflow
- #7487: Cache video byte ranges, reserve space ngăn layout shift (640×360 video không còn push messages xuống 138px)
- #7403: Overlay scrollbar cho bảng rộng

**UX polish:**
- #7486: Center chat composer, smooth drawer/split transitions
- #7488: Fix clipped subagent label (11px text trong 11px line-height → 16px)
- #7485: Distinguish hover/selection/keyboard focus (no more gray strip)
- #7484: Giữ workspace background hiển thị sau sidebar/calendar
- #7395: Quote actions vào composer toolbar trên mobile (không còn bị system menu che)
- #7405: 2 built-in styles (Paper, Sunset) trong Appearance

**Internationalization:**
- #7500: Swedish (sv), Latvian (lv), Polish (pl) cho WebUI + chat commands
- Closes #7497, #7390, supersedes #5767

**Channel improvements:**
- #7498: Fix Telegram topics stream reply conflict (buffer riêng mỗi topic)
- #7499: Stop WeCom tool hints spinning after final answer
- #7411: Fix 13 channel setup bugs (form validation, QR/OAuth polling, secret removal, multi-instance UX)

**Agent infrastructure:**
- #7501: Atomic `apply_patch` lifecycle (thêm `update`, `delete`), coalesce parallel subagents
- #7489: Restore private messaging parent ↔ subtask
- #7490: Limit execution guidance scope (không authorize rerun khi chỉ hỏi verify)

**Settings & tooling:**
- #7413: Fix 9 Settings bugs (auto-save lock, toast migration, token usage heatmap)
- #7410: Fix 10 thread history bugs (overlay, reattach, resize, prompt rail, message edit)
- #7496: Align TLA+ models với WebUI turn-sync behavior
- #7406: Save first model preset sau khi add Anthropic key

**New integrations:**
- #5234: mst-python metasearch provider (DuckDuckGo + Google + Brave + Bing, merge bằng RRF)

### Open issues/PRs

**Features:**
- #7475: Telegram cho phép chọn model preset riêng cho auto topic titles (dùng model rẻ thay vì chat model)
- #7432: Optional Hindsight memory backend (MIT license, self-host hoặc cloud)
- #7389: SQLite WAL Kanban board, async MCP worker dispatcher, WebUI tab
- #7502: TinyFish Search provider
- #7492: Opt-in tool-evidence guard cho silent scheduled jobs
- #7444: Interactive pages + approved background tasks trong gateway (memory plugin, task board)

**Bugs:**
- #7493: Scheduled sends bị drop as 'unknown' (exception → terminal state, cần phân biệt transient/permanent)

## Ổn định & Bugs

**Fixed:**
- Telegram: topics interleave → first message lost
- WeCom: tool hints spin indefinitely
- WebUI: video layout shift, subagent label clip, mobile quote buttons hidden
- Codex: compaction timeout loop (retry interrupted compaction before generation)
- Channel forms: 13 validation/OAuth/QR/multi-instance bugs
- Settings: 9 auto-save/migration/error-recovery bugs
- Thread history: 10 overlay/reattach/resize/edit bugs

**Open:**
- #7493: Scheduled sends `unknown` on any exception (need transient vs permanent logic)

## Yêu cầu tính năng

1. **Telegram topic title model preset** (#7475): Dùng model rẻ cho summarization thay vì chat model đắt
2. **Hindsight memory backend** (#7432): Self-host, search + temporal query
3. **SQLite WAL Kanban** (#7389): Durable task state, dependency ordering, approval gates, WebUI tab
4. **TinyFish Search** (#7502): Agent-first search API
5. **Tool-evidence guard** (#7492): Ngăn silent jobs gửi machine-readable status vào chat
6. **Plugin pages + background tasks** (#7444): Memory plugin, task board backend, không rebuild WebUI mỗi app

## Phản hồi người dùng

**Pain points:**
- Topic title chạy trên chat model tốn tiền + brittle với reasoning settings
- Video push messages down on reload
- Mobile quote buttons bị system menu che
- Scheduled job exceptions → terminal state, không retry
- Channel setup forms phức tạp trên narrow screens

**Positive:**
- 3 bản i18n mới (Swedish, Latvian, Polish)
- Paper/Sunset built-in styles
- Video cache reuse
- Overlay scrollbars

## Backlog & Roadmap

**Plugin ecosystem** (#7444): Interactive pages, approved background tasks → cho phép memory plugin, task board, không patch gateway

**Internationalization**: Swedish, Latvian, Polish merged → thêm coverage châu Âu

**Performance**: Shader/render/reflow overhead giảm → focus tiếp WebUI smoothness

**Agent tooling**: Atomic `apply_patch`, parallel subagent coalesce → ít tool failure, ít LLM turn

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo Zeroclaw - 2026-12-22

## 📊 Tóm tắt hôm nay

Zeroclaw đóng 11 PRs và 7 issues trong 24h qua. Tập trung vào sửa bugs channel (Nostr, WhatsApp, Matrix), hoàn thiện provider integrations (AtmoRouter, TrustedRouter), và cải thiện security (OAuth cho Anthropic, Windows command hijack fix). Không có release mới.

## 🚀 Tiến độ dự án

### PRs đã merge (11)

**Security & Runtime**
- #13541: Ẩn `model_switch` tool khỏi agentic delegates (không xử lý được switch request)
- #13551: Block install suggestions trong unattended turns (scheduler không cần interactive prompts)
- #12438 CLOSED nhưng chưa merge: SSH task broker bằng Rust (thay Python helper)

**Channel fixes**
- #13543: Nostr split long replies để fit NIP-44 limit (~40KB)
- #11259: WhatsApp Web lưu inbound images vào workspace, mark `[IMAGE:<path>]` như Telegram
- #12224: Matrix post approval prompts vào thread thay vì room root
- #13384: WeChat CLI logins giữ đúng alias config (tách credentials khi multi-account)

**Provider improvements**
- #13550: Thêm AtmoRouter (OpenAI-compatible gateway)
- #13545: Ollama dùng 600s timeout default thay vì 120s (local models cần time)
- #11670: Preserve provider `total_tokens` và `reasoning_tokens` (Gemini hidden thinking tokens không bị under-count)

**Testing & CI**
- #13567: Fix parallel runtime test race conditions
- #12526: Windows plugin rename giữ error codes khi recovery

### PRs đang mở quan trọng

**High-risk architecture changes**
- #10341: Goal Mode tracker (V1/V2 accepted, V3 future) - coordination issue
- #7821: Canonical sandbox policy schema với application-layer enforcement
- #12314: Windows cmd.exe working-directory hijack fix (spawn hardening)
- #13488: Refactor cron scheduler, extract `zeroclaw-cron` crate

**Features in review**
- #12083: Memory consolidation validation trước khi store (JSON schema check)
- #12744: Skills pass literal args to executables without shell (tránh injection)
- #9420: Anthropic OAuth profiles (stored credentials)
- #13496: DingTalk emotion reactions (🤔 Thinking / ✅ Done feedback)
- #13529: Gemini Interactions API + per-user DPoP routing

**Dependencies**
- #13568: Migrate rcgen 0.13.2 → 0.14.12 (CA signing API changed)
- #11999: Bump GitHub Actions (9 updates pending)

## 💬 Điểm nổi bật cộng đồng

**Most commented issues**
- #10341 (Goal Mode tracker): 3 comments - coordination hub cho V1/V2 implementation
- #7342 (Azure OpenAI identity auth): 4 comments - security policy yêu cầu không dùng API keys

**User pain points**
- WhatsApp images mất sau 1 turn (#11255) → fixed
- Matrix approval prompts out-of-thread (#12224) → fixed  
- Nostr long replies không gửi được (#13543) → fixed
- Ollama local models timeout sau 120s (#13207) → fixed

## 🐛 Ổn định & Bugs

**Đã sửa**
- Agentic delegate expose tool không handle được (#13539)
- Channel hot reload mất data directory (#13540)
- Voice auto-send gửi nhầm text sau dictation (#12632)
- Discord/Matrix drop narration trước tool calls (#12998)

**Đang xử lý**
- Windows shell command hijack via working directory (#12314)
- Cost ledger under-counts Gemini reasoning tokens (#11613) → fixed #11670

## ✨ Yêu cầu tính năng

**Merged**
- DingTalk emotion reactions cho thinking/done feedback (#13496)
- AtmoRouter provider support (#13550)
- Nostr DM inbox relay publishing + NIP-42 auth (#13552)

**Under review**
- TrustedRouter provider (TEE-based multi-model gateway) (#12742)
- Codex backend cho web search (#12844)
- Jitter cho cron dispatch tránh thundering herd (#13544)
- Web chat relative file links mở đúng workspace (#13322)

## 📋 Backlog & Roadmap

**High-priority trackers**
- Goal Mode V1/V2 implementation (#10341) - accepted, đang phối hợp
- Sandbox policy canonical schema (#7821) - large refactor, needs author action
- SSH native broker (#12438) - closed chưa merge, cần review

**Security improvements in flight**
- OAuth stored profiles (#9420)
- Windows spawn hardening (#12314)
- Skill argv literal args (#12744)

**Testing infrastructure**
- Parallel runtime fixes (#13567, #13569)
- Memory validation with JSON schema (#12083)

---

**Xu hướng**: Team tập trung stability (11 bug fixes merged) và provider ecosystem (3 new providers added/reviewed). Security hardening đang được ưu tiên (Windows hijack, OAuth, argv injection). Goal Mode là epic lớn đang coordinate.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 2026-12-22

## 1. Tóm tắt hôm nay

Không có release mới. Activity tập trung vào security: PR #3500 fix CVE-2026-36045 (exec guard bypass qua shell injection), 8 bug reports về workspace escape và race conditions được đánh dấu stale. 2 feature requests (AI/ML API provider, Context.dev search).

## 2. Releases

Không có.

## 3. Tiến độ dự án

**Pull Request:**
- **#3500** (vinq1911): Fix CVE-2026-36045 - exec tool bypass denylist qua `bash -c`, `sh -c`, `python3 -c`, `curl | sh`. Blocking inline code execution patterns. Status: OPEN, stale tag.

**Critical bugs - đều đánh stale 2026-12-21:**
- **#3480**: Guards không cover đủ - MCP tools bypass workspace restriction, `edit_file`/`append_file` skip subprocess isolation, exec deny pattern fail với quoted commands
- **#3479**: 4 cách escape workspace - allow-path siblings, symlinked directories, shell swap, `.git` pointers
- **#3499**: Media store replaced mỗi reload → orphan references, file leaks
- **#3497**: Race condition - enqueue vào closed channel → panic/message loss  
- **#3496**: Outbound drain giữ manager lock → stall toàn bộ channels
- **#3492**: 6 settings không hoạt động - workspace context files follow symlinks, private-host filter không cover exec, timeout hook vẫn cho tool chạy, reload bỏ hooks một turn, `web.enabled: false` không tắt `web_fetch`

**Trend:** Security hardening phase. Nhiều bypass và race conditions được phát hiện đồng thời, có vẻ từ internal audit hoặc pentest.

## 4. Điểm nổi bật cộng đồng

Không có issue/PR nào có tương tác cao (max 4 comments ở #3484). Community engagement thấp - phần lớn reports từ 2 users: @Android-Login-Analysis (security researcher?) và @LeonardoDiasRR (concurrency issues).

Issue #3506 mới nhất chỉ có 0 comments sau 1 ngày.

## 5. Ổn định & Bugs

**Critical:**
- **CVE-2026-36045** (PR #3500): Shell injection bypass exec denylist
- **Race conditions** (#3497): Send on closed channel panic
- **Deadlock risk** (#3496): Unbounded drain under global lock
- **Memory leak** (#3499): Orphaned media files

**Security model breakdown** (#3479, #3480, #3492): 
- Workspace isolation có 7+ bypass methods
- Guards không consistent giữa code paths
- Settings declared nhưng không enforce

**Severity:** High. Nếu bugs này đúng, PicoClaw hiện tại không sandbox được AI agent.

## 6. Yêu cầu tính năng

- **#3484** (AI/ML API): OpenAI-compatible aggregator, 10k+ models. 400k users claim. Request: add as named provider.
- **#3487** (closed): WhatsApp Business Cloud API - official Meta channel thay vì unofficial WebSocket/whatsmeow
- **#3506**: Context.dev web search provider - explicit choice, key-based routing

Pattern: Integration với external services. Không có core feature requests.

## 7. Phản hồi người dùng

Minimal feedback. Issues được label `stale` sau 1-2 tuần không có maintainer response.

@Android-Login-Analysis và @LeonardoDiasRR contribute detailed security/concurrency analysis nhưng không thấy maintainer engagement trong 24h data.

## 8. Backlog & Roadmap

Không có roadmap info từ data.

**Inferred priorities từ issue pattern:**
1. Fix security model (7+ workspace bypasses, CVE)
2. Fix concurrency primitives (races, deadlocks, panics)
3. Stabilize config system (6 broken settings)
4. Sau đó mới xem xét feature requests

**Risk:** Nếu stale label = "sẽ auto-close", project đang ignore critical security reports. Nếu stale = "acknowledged but low priority", có backlog vỡ trận.

---

**Red flag:** 8/9 open issues là security/stability critical, 1 CVE với PoC, maintainer response không visible trong 24h window. Project cần security audit và concurrency review trước khi ship thêm features.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 2026-12-22

## 1. Tóm tắt hôm nay

Ngày fix bugs, không có release mới. Team đóng được 11 PRs, chủ yếu xử lý các race condition và vấn đề mất message trong agent runner. 4 issues mới mở, tập trung vào message handling và scheduled tasks.

## 2. Releases

Không có release mới. Toàn bộ PRs đang merge vào development branch.

## 3. Tiến độ dự án

### PRs đã đóng (11 PRs)

**Nhóm 1: Message handling fixes** 
- #4159 - Fix reply thread sau `/clear`. Message mới bị trả về thread cũ
- #4568 - Thêm nudge khi turn kết thúc không có answer
- #4572 - Fix mất message khi container idle stop đúng lúc message đến
- Race conditions nghiêm trọng đã được vá

**Nhóm 2: Provider stability**
- #4166 - Fix Codex: retry tự động không còn fail turn
- #4165 - Fix Codex sub-agent: event của sub-agent không còn can thiệp parent turn
- Codex 0.169.0 integration ổn định hơn

**Nhóm 3: Infrastructure**
- #4289 - Fix runner: stored context không còn trigger turn khi đi cùng command
- 30+ agent-image refresh PRs đóng (automated builds từ bot)

### Issues mới (4 issues - tất cả OPEN)

**Critical bugs cần fix:**
- #4721 - Stored message bên cạnh scheduled task bị skip vẫn start turn
- #4720 - Message gửi khi agent đang trả lời bị drop nếu turn đó kết thúc bởi safeguard refusal
- #4719 - Message có platform timestamp cũ vẫn trigger idle stop của container sắp trả lời nó
- #4717 - Scheduled task runs bị mất im lặng khi provider fail trước khi agent answer

Tất cả 4 issues này thuộc nhóm **timing/race condition** trong message processing pipeline.

### PRs đang mở (3 PRs)

- #4718 - Fix OpenCode: tăng timeout start từ 10s→45s cho spawn burst trên host nhỏ
- #4724 - Fix update-nanoclaw skill: chỉ hỏi những gì prepare trả về
- #4723 - Fix add-codex: race trong sweep old login homes
- #4263 - Fix OneCLI: 3 consecutive failed health probes mới end sessions (tránh false positive)

## 4. Điểm nổi bật cộng đồng

Không có interaction (0 comments trên tất cả issues/PRs). Team đang tập trung internal development, chưa có sự tham gia của external contributors.

## 5. Ổn định & Bugs

### Pattern lặp lại: Message lifecycle bugs

Hệ thống đang gặp vấn đề ở **message processing pipeline**:

**Root cause chung:** 
- Race conditions giữa message arrival/container lifecycle/turn state
- Timing assumptions sai (platform timestamp vs actual arrival time)
- State transitions không atomic

**4 issues mới đều liên quan đến:**
- Messages bị drop/lost silently
- Turn state inconsistent 
- Idle timeout logic không handle edge cases

**Đánh giá:** NanoClaw đang trong giai đoạn hardening stability sau major release v2026.11.0. Nhiều edge cases chỉ xuất hiện trong production với real timing constraints.

## 6. Yêu cầu tính năng

Không có feature requests mới. Tất cả công việc đang tập trung vào stability.

## 7. Phản hồi người dùng

Không có external user feedback trong dữ liệu. Issues được mở bởi core team members (@glifocat, @hadarbas) dựa trên production observations.

## 8. Backlog & Roadmap

### Immediate priorities (dựa trên open issues/PRs):

1. **Message handling overhaul** - 4 open issues cùng pattern cần systematic fix
2. **Resource management under load** - OpenCode timeout, OneCLI health probe fixes
3. **Codex integration polish** - Sub-agent handling, error retry logic

### Technical debt visible:

- Message processing pipeline cần refactor để atomic state transitions
- Container lifecycle management cần review timing assumptions
- Health check/probe logic cần debouncing/circuit breaker pattern

**Trend:** V2026.11.0 ra production → edge cases xuất hiện → team đang systematic fix từng race condition. Expect thêm 1-2 tuần bug fixes trước khi stable.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# Báo cáo NullClaw - 2026-12-22

## 📊 Tóm tắt hôm nay

Hoạt động yên ắng. Không có issue mới. Hai PR đang mở: thêm web search provider mới (Context.dev) và cập nhật Docker base image lên Alpine 3.25.

## 🚀 Releases

Không có.

## 📈 Tiến độ dự án

**PR #1106 - Context.dev web search**
- Mục tiêu: thêm search provider không cần API key hoặc self-host
- Config: set `http_request.search_provider` thành `contextdev`
- Default chain không đổi (`auto`)
- Không thêm dependency mới, dùng HTTP transport sẵn có
- Tạo 21/12, chưa merge

**PR #1099 - Alpine bump**
- Dependabot tự động
- Alpine 3.24 → 3.25
- Tạo 14/12, cập nhật 21/12, chưa merge
- Maintenance thường kỳ

**Xu hướng**: tích hợp search provider mới cho user không muốn setup infrastructure. Giảm friction onboarding.

## 🌟 Điểm nổi bật cộng đồng

Không có tương tác cao. PR #1106 chưa có reaction hoặc comment.

## 🐛 Ổn định & Bugs

Không có bug report mới trong 24h qua.

## ✨ Yêu cầu tính năng

PR #1106 là feature request được implement: opt-in search provider không cần credential.

## 💬 Phản hồi người dùng

Không có discussion hoặc feedback trong dữ liệu.

## 🗺️ Backlog & Roadmap

Không có thông tin roadmap public. Từ PR pattern: focus vào tích hợp services bên ngoài với zero-config option.

---

**Kết luận**: ngày yên. Context.dev integration chờ review. Dependabot PR chờ merge. Không có signal về vấn đề lớn.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# Báo cáo phân tích IronClaw - 2026-12-22

## 📊 Tóm tắt hôm nay

Hoạt động yên ắng. Một issue mới về tích hợp Context.dev search. Không có PR hay release. Dự án trong giai đoạn đề xuất/thảo luận tính năng.

## 🚀 Releases

Không có.

## 📈 Tiến độ dự án

**Issue #8182 - Native Context.dev search extension**
- Đề xuất: thêm tool tìm kiếm web qua Context.dev API
- Lý do: team chỉ cần public web search, không muốn chạy riêng MCP server
- Kiến trúc: Rust package, host inject API key, giữ nguyên Exa hiện tại
- Chưa có phản hồi từ maintainer

**Xu hướng**: focus vào extensibility, cho phép user tự chọn search provider. Architecture tiếp tục theo hướng modular (MCP server alternatives).

## 💬 Điểm nổi bật cộng đồng

Issue #8182 chưa có tương tác (0 comment, 0 reaction). Vẫn đợi phản hồi đầu tiên.

## 🐛 Ổn định & Bugs

Không có bug report mới.

## ✨ Yêu cầu tính năng

**Context.dev integration (#8182)**
- **Vấn đề giải quyết**: simplify setup cho team không cần full MCP infrastructure
- **Giải pháp**: optional native tool, API key qua host approval flow
- **Trade-off**: thêm dependency mới vs. flexibility cho user có Context.dev account
- **Chưa rõ**: maintainer stance về multiple search provider support

## 👥 Phản hồi người dùng

Contributor @MENGUEDAVIS chủ động đề xuất. Chưa có feedback từ user khác hay maintainer.

## 🗺️ Backlog & Roadmap

Không có thông tin roadmap public. Từ issue #8182 → có thể dự án đang xem xét mở rộng ecosystem tool/extension, nhưng chưa confirm direction.

**Điểm cần theo dõi**:
- Maintainer response về multi-provider strategy
- Có merge hay reject đề xuất Context.dev
- Pattern cho future tool integration

</details>

<details>
<summary><strong>Qwen-Paw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# Báo cáo QwenPaw - 2026-12-22

## 1. Tóm tắt hôm nay

Ngày bùng nổ: 50 PR (30 hiển thị), 10 issue. Dọn ổn định: compact bug #9295 (3.49M token leak), stdio MCP retry #9360, security redact #9402. Push UI: quick-add model #8434, session ID copy #9400. Advance platform: multi-agent #9286, Codex switch #9165. Dữ liệu: model catalog refresh #9398.

---

## 2. Releases

Không release hôm nay.

---

## 3. Tiến độ dự án

### 🔥 Core platform harden

**#9286** (WIP): xương sống messaging mới. Unify console/channel/task steering — session busy, queue đứng đâu. Keep AgentScope compat, fix race khi work tới agent đang run.

**#9165**: Codex toggle cùng chat QwenPaw. Console chọn agent mid-convo, switch ko ảnh current turn. Draft self-contained QP ↔ Codex.

**#9412** (created hôm nay): bug task notification hit wrong session, tạo chat mới, force approval off. 

**#9360**: stdio MCP server fail connect → đổ. Now retry background sau timeout đầu, server sống lại dùng được. 

**#9321**: file card mất khi agent dùng `run_tool_batch` thay `edit_file`. Match step by index + tool name, card giữ lại.

### ⚙️ Security & correctness

**#9413** (hôm nay): scan_skill timeout trả `None`, block mode pass qua. Fix: drop wait, fail scan = fail check.

**#9402**: redact_url leak fragment token (`#access_token=SECRET`). Scrub fragment, userinfo, cloud-signed param. Follow-up #9406 split out các vendor còn lại (TOS, GCS, COS).

**#9405**: creator `model_slot` semaphore mới khi limit đổi → quên in-flight → concurrent vượt limit (peak 6, limit 3). Keep count qua thay đổi.

**#9403**: subtitle style id traversal `user:..\..\..` escape data root. Validate path safe như `user_templates`.

**#9404**: phân tích panel count số Trung lỗi (`十十`) crash `ValueError`. Treat malform = undeclared, prompt user fix.

### 🧹 Build quality sweep 

Series PR khép #8830 platform hardening:

- **#8787** theme token expose cho plugin (semantic color role)
- **#9397** plugin lifecycle + cross-tab install
- **#8905** JSON pointer RFC 6901 array index (block negative/leading-zero)
- **#8907** skip empty text block `_first_text_in_list`
- **#8909** web_grounding drop `None` thay stringify `"None"`
- **#8911** tool coerce handle `allOf`
- **#8915**, **#8917** `extract_json` scan longest valid, validate balanced candidate
- **#8930**, **#8931**, **#8933** video_memory segment cap, theme coerce str, guard null
- **#8932** video cap folded segment tail

5 PR trên merge xong (#8907, #8909, #8911, #8915, #8917). Còn lại close (merge hoặc supersede).

### 📦 Data & catalog

**#9398** (hôm nay): refresh built-in model catalog → 2026.12.21.2, 31 provider, 252 model. Remove retired (Codex), tighten metadata, verify free tier. Follow strict field set.

**#9203**: catalog update crash khi remote `api.json` có doc provenance ko phải field. Ignore non-field provenance.

**#9197**: Windows verbatim path `\\?\`, URI double-decode, legacy staging URL → attach & history fail. Fix URL generation, decode once, migrate old entry.

### 🧑‍💻 UX ergonomics

**#8434**: Quick Add Model button (fix #4036). Add model cũ 5 click / 3 màn hình. Nút thêm bật modal, pick provider + model, 2 click xong.

**#9400** (#9085 part 1): định giờ task dropdown hiện tên chat, session_id/chat_id hover tooltip + copy. Part 2 (right-click panel) + part 3 (validate ID) chưa làm.

**#8939**: `/model` trong channel update agent default → chat pinned giữ model cũ, lỗi ko escape được. Fix: scope switch tới chat hiện, save per-conversation. Chat mới dùng agent default.

**#8804**: fast first reply. Lazy import Anthropic/Gemini/Playwright. Bump health check, console asset, startup image priority.

**#9292**: backup count all config workspace ID → show 2 agent, restore 1 (vì staging skip). Count actual archive workspace.

### 🤖 Ecosystem

**#9409** + **#9408**: add Context.dev provider cho web_search. Operator có account Context dùng 1 agent, agent khác giữ AnySearch. Opt-in, default unchanged.

**#9407**: thêm Arabic ar-EG. Phân giai đoạn: README → console core + RTL → namespaces. Console hiện 6,128 string / 69 namespace (pt-BR/ru/ja ~86%). Arabic partial OK, fallback English.

---

## 4. Điểm nổi bật cộng đồng

### 🔝 Top engagement

- **#9295** (9 comment, create 2026-12-15): session 42 msg → 3.49M prompt token (13× window 262K), 68 fail (120s timeout). Compact estimator low-count CJK → ko trigger → media reclaim #7965 disabled. 3 overlapping bug tạo unbounded growth.
- **#8787** theme token PR (20+ comment, review): expose semantic color cho plugin theme. Group 1 (31 role) + SDK, Group 2 split #9397.
- **#9165** Codex switch PR: multi-agent mid-chat toggle. Draft discussion.
- **#9398** catalog refresh: 252 model review.

### 📢 User feedback major

**#9401** multi-agent feedback (create 2026-12-21): 21 platform issue + 5 doc question. Nêu tổng hợp từ triển khai multi-agent lâu dài. Chờ maintainer triage / split sub-issue.

**#9410** MCP GitHub server inactive (2026-12-21): tạo MCP GitHub đều `503 inactive`. Forum feedback "odd". Chưa root cause.

**#8725** (`/model` channel switch fail): update 2026-12-21 sau tạo 2026-11-13. User báo ko thoát model pinned khi lỗi. #8939 fix.

**#9219** SDK WebSocket 500 (closed hôm nay): test HTTP pass, WS upgrade fail. Worker + Uvicorn cùng `Date` header collision.

---

## 5. Ổn định & Bugs

### 🛡️ Critical fixed/in-progress

- **#9295** context leak: 3 bug stack. Estimator low-count CJK, compact ko trigger, media reclaim #7965 disabled. Session 42 msg → 3.49M token crash. Fix planned.
- **#9412** task notification wrong session: notify hit khác chat, tạo mới, approval off. Routing bug.
- **#9410** MCP GitHub inactive: 503 all connection. No root cause yet.
- **#9219** SDK WS 500: Date header collision. Closed (fix or repro xong).

### ⚙️ Security & data integrity

- **#9402** (hôm nay): redact_url leak fragment, userinfo, cloud param. PR open.
- **#9403** (hôm nay): subtitle style path traversal. PR open.
- **#9413** (hôm nay): skill scan timeout bypass check. PR open.
- **#9405** (hôm nay): model_slot concurrent vượt limit. PR open.

Tất cả có PR hôm nay.

### 🧪 Correctness sweep

9 PR video_memory/JSON/schema (#8905, #8907, #8909, #8911, #8915, #8917, #8930, #8931, #8933) đều merged or closed. Bug edge case (negative index, `None` stringify, empty block, malformed segment).

---

## 6. Yêu cầu tính năng

### ✅ Merged or PR open

- **#9409** Context.dev web_search: PR open hôm nay.
- **#9407** Arabic i18n: issue open hôm nay, plan 3 phase.
- **#8434** Quick Add Model: PR từ 10-26, review active.
- **#9400** session ID copy định giờ: PR hôm nay.
- **#9165** Codex switch: PR draft 2026-12-09.

### 📋 Planned

- **#9411** git gc throttle: checkpoint shadow repo `git gc --auto` ko limit, saturate host. Throttle + config flag `enable_auto_gc`.
- **#9406** redact_url cloud vendor follow-up: TOS, GCS, COS signature param. Split từ #9402.

---

## 7. Phản hồi người dùng

### 🗣️ Major feedback

**#9401** (create 2026-12-21): 26 item. Media context, audio, model, channel, permission, agent, plugin, MCP, backup, skill, cron, log, federation, telemetry, desktop, security, auth, project. Từ multi-agent production deploy lâu dài. User yêu cầu triage, chỉ known issue / roadmap / sai cách dùng.

**#9410** MCP GitHub inactive: user thử nhiều cách đều lỗi. Forum feedback unclear.

**#8725** `/model` channel stuck: user ko escape model pinned khi sập. #8939 fix.

### 📈 Sentiment

Volume cao (50 PR, 10 issue hôm nay). Platform hardening tiếp tục (security, lifecycle, edge case). Catalog + UX push (quick add, ID copy, Codex switch). User production feedback (#9401) show mature deploy case + pain point. 

---

## 8. Backlog & Roadmap

### 🔮 In progress

- **#9286** messaging unify: WIP, session control tập trung.
- **#9165** Codex toggle: draft, QP ↔ Codex same chat.
- **#8787**, **#9397** plugin theme + lifecycle: Group 1 token (#8787), Group 2 lifecycle (#9397).

### 📝 Triage pending

- **#9401** 26-item multi-agent feedback: chờ split.
- **#9410** MCP GitHub inactive: chưa root cause.
- **#9295** context leak 3-bug: acknowledged, chưa PR.

### 🎯 Feature queue

- **#9411** gc throttle
- **#9406** redact vendor follow-up
- **#9407** Arabic i18n (3 phase)
- **#9408** Context.dev search (#9409 PR)
- **#8434** Quick Add Model (review)
- **#9400** session ID copy (PT 2–3)

### 🚢 Release outlook

Không release gần. Activity density cao, nhiều PR merged/close hôm nay (8 PR close: #8787, #8905, #8907, #8909, #8911, #8915, #8917, #8588). Platform sạch edge case, model catalog cập nhật. Đợi #9286 messaging WIP + #9295 context leak patch → candidate stable release.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*