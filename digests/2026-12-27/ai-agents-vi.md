# Bản tin Hệ sinh thái Hermes Agent 2026-12-27

> Issues: 134 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-27 02:00 UTC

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

# Báo cáo Hermes Agent 2026-12-27

## 📊 Tóm tắt hôm nay

Hai canary releases mới (v1.1.1). Team tập trung vào nâng cấp hiệu suất và sửa lỗi nặng: SQLite blocking, compaction bugs, Windows gateway supervision. Cộng đồng ồ ạt báo cáo lỗi iOS/Desktop, nhiều requests cho local model support và live voice features.

## 🚀 Releases

**canary.20261226T205946Z-v1.1.1** và **canary.20261226T064437Z-v1.1.1**:
- Hai builds canary cùng ngày, build sau cùng thời điểm 20:59 UTC
- Desktop bundles cho macOS (ARM64), Windows (x64 MSIXBUNDLE), Linux (AppImage)
- Chưa có changelog chi tiết release notes

## 🔨 Tiến độ dự án

### PRs quan trọng mở gần đây:

**Hiệu suất:**
- #176958: Skip schema drift check khi không đổi → đọc DB nhanh hơn vài giây
- #176957: Load chat dài trong 1 SQLite step, không bị block bởi GIL → giảm từ phút xuống giây
- #177005: Memory provider sẵn sàng ngay sau reply, không còn đợi 14s
- #164039: Gateway download catalog 1 lần thay vì mỗi profile 1 lần

**Bugs nặng được fix:**
- #177022: Compaction IndexError khi head covers transcript
- #177021: Windows SSH remote paths (D:\) bị hiểu nhầm relative
- #147542: Windows gateway không auto-restart khi chết → thêm launcher supervision
- #177019: Cron bot-chat failure notice spam owner mỗi run vì không book incident
- #177006: Cache keep-alive không chạy cho external process (Claude Code)

**Features mới:**
- #176987: Share screen trong Gemini Live calls (phần copilot #170370)
- #177012: Agent Parking plugin (desktop parking-lot control)
- #177008: Cartesia Voice plugin (community tier)
- #176482: Lossless PNG passthrough cho vision (opt-in)

### Xu hướng:

Refactor compaction module đang diễn ra (#176915 merged vào #176907). Team đang tối ưu SQLite + GIL blocking path vì nhiều báo cáo slow load/stall.

## 🔥 Điểm nổi bật cộng đồng

**Top issues theo bình luận:**

1. **#171167** (27 💬, 14 👍): iOS GPT-Live không handoff task tới Hermes chat
2. **#53347** (18 💬, 10 👍): Cho phép context_length < 64K trên hardware yếu (Ollama 32K OK cho simple tasks)
3. **#174894** (18 💬): Secondary profile plugin host ModuleNotFoundError sau `hermes update`
4. **#131743** (17 💬): Codex long-task stall 300s chờ first progress

**Desktop/Mobile pain points nhiều người gặp:**
- #168079: Desktop group-chat composer lag nặng (400-1000ms/keystroke, INP 576ms)
- #161059: Desktop chat pane mất messages ngẫu nhiên (DB còn nguyên)
- #169095: Desktop clarify card click "Confirm" nhưng không gửi, turn timeout

## 🐛 Ổn định & Bugs

### Bugs nghiêm trọng đang active:

**Windows:**
- #159631: Gateway boot fails "runtime_exited" sau reboot (recycled PID từ stale gateway.pid)
- #161692: Cold-boot launch fail ~75s deadline (I/O-bound reconcile không visible qua CPU progress heuristic)
- #166860: False positive fatal boot failure khi backend start bị superseded

**Sessions/Compression:**
- #176819: state.db duplicate rows (same message_uid + timestamp) sau reload
- #173652: RoomLink 403 admission_conflict vĩnh viễn sau auto-compression đầu tiên
- #175771: Prepared compaction deferral end turn sớm với "compression lock held"

**Plugins/Platform:**
- #171171: iOS App Store over TestFlight → push notifications delivered twice
- #118863: Cron delivery mirror lưu làm user turn → agent trả lời nhầm
- #53988: Signal attachments fail AttachmentInvalidException khi signal-cli ở container riêng

### Security:

#176977: Cloudflare tokens (cfat_, cfut_, cfk_, cfast_) không bị redact

## 💡 Yêu cầu tính năng

**Hot requests:**

1. **#170370** (12 💬, 5 👍): Live desktop copilot (voice + real-time screen), kiểu Skydive
2. **#114691** (6 💬, 9 👍): Terminal thin client connect remote gateway
3. **#163591**: Run agent turns out-of-process để 1 heavy turn không stall multiplexed gateway
4. **#53347**: Giảm hard minimum context_length từ 64K xuống cho local models

**Local model ecosystem:**
- #133261: Auto-preset 262K ctx OOM 16GB machine, cần edit llama.cpp args
- #175140: Unsloth Studio models báo native_context_length khi chưa load → overflow

## 📢 Phản hồi người dùng

**Trải nghiệm tích cực:**
- TestFlight → App Store migration giữ nguyên settings (iOS #171171)
- Desktop xử lý remote gateway connections tốt

**Pain points phổ biến:**
- Desktop UI performance: lag composer, slow loads, hiển thị sai
- Multi-profile setups gặp nhiều issues (plugin host, session details, catalog downloads)
- Local model UX: hard limits, không edit presets, context discovery sai
- Mobile app thiếu features desktop có (approval cards, usage details non-default profiles)

## 📋 Backlog & Roadmap

Không có roadmap công khai trong data, nhưng priorities rõ từ PR activity:

**Short-term:**
- SQLite/GIL performance (nhiều PRs active)
- Compaction refactor + bugs (vài PRs merged/review)
- Windows reliability (gateway supervision, boot detection)
- Plugin ecosystem (catalog downloads, host isolation)

**Medium-term proposals:**
- Out-of-process agent turns (#163591)
- Terminal thin client (#114691)
- Context length flexibility (#53347)
- Live copilot features (#170370, #176987)

**Backlog lớn:**
97 open PRs, 134+ issues. Team triage với labels P1-P4, `needs-decision`, `needs-repro`.

---

**Nhận xét:** Dự án đang mature, focus optimization + bug fixes hơn là big features. Cộng đồng active, nhiều production deployment feedback. Local model support và UX polish là pain points chính.

---

## So sánh hệ sinh thái chéo

# Báo cáo So sánh Hệ sinh thái AI Agent - 27/12/2026

## 1. 📊 Tổng quan hệ sinh thái

Hệ sinh thái AI agent 2026 chia 2 进营:

**Big players** (Hermes, OpenClaw, ZeroClaw): mature, production-scale, 100+ issues/PRs. Focus stability + polish post-launch.

**Niche/experimental** (NanoBot, PicoClaw, QwenPaw): smaller scope, specific use-case. Active dev nhưng ít community noise.

**Dead/dormant** (NullClaw, IronClaw): không hoạt động hoặc bỏ rơi.

27/12 = cuối năm consolidation day: nhiều bug fix, cleanup PR, ít feature mới. Team dọn backlog trước 2027.

---

## 2. 📈 Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | 👍 Top Issue | Mức độ tương tác | Trạng thái |
|-------|--------|-----|----------|-------------|------------------|-----------|
| **Hermes Agent** | 134 | 500 | 2 canary | 14 (#171167) | 🔥 Cao | Production-ready |
| **OpenClaw** | 116 | 500 | 0 | 9 (#114691) | 🔥 Cao | Production-scale |
| **ZeroClaw** | 5 | 50 | 0 | 1 (#12712) | ⚡ Trung bình | Active dev |
| **NanoBot** | 5 | 6 | 0 | 0 | 🧊 Thấp | Post-refactor consolidation |
| **QwenPaw** | 12 | 17 | 0 | 0 (#9401=12💬) | ⚡ Trung bình | Production feedback-driven |
| **PicoClaw** | 1 | 1 | 0 | 0 | 🧊 Thấp | Maintenance mode |
| **NanoClaw** | 1 | 14 | 0 | 0 | 🧊 Thấp | Bug fix churn |
| **IronClaw** | 1 | 0 | 0 | 0 | ⚠️ Dormant | Security issue bỏ quên |
| **NullClaw** | 0 | 0 | 0 | - | 💀 Dead | Không hoạt động |

**Insight:** 
- Hermes + OpenClaw dẫn đầu về scale (500 PRs) + community engagement (10+ 👍 issues)
- ZeroClaw + QwenPaw active nhưng smaller footprint
- NanoBot doing big refactor (Svelte 5), low noise = focus mode
- 3/9 projects dead/dormant

---

## 3. 🎯 Vị thế Hermes Agent

### Điểm mạnh

**Production maturity leader:**
- Duy nhất có release (2 canary builds 26/12)
- Desktop bundles full platform (macOS ARM64, Windows x64, Linux)
- Enterprise features: gateway supervision, multi-profile, SSH remote

**Community engagement #1:**
- Top issue 27 comments (#171167 iOS GPT-Live handoff)
- Detailed pain point reports (desktop lag INP 576ms, cold boot 75s fail rate)
- Production deployment feedback loop active

**Tech depth:**
- SQLite GIL optimization (#176957 load chat long → giây thay vì phút)
- Compaction module refactor (#176915)
- Gateway download catalog efficiency (#164039)

### Pain points

**Stability tích lũy:**
- 134 issues open, nhiều Windows bugs (boot fail recycled PID, cold launch 75s timeout)
- Desktop UI performance complaints (composer lag 400-1000ms)
- Session bugs (duplicate rows, 403 admission_conflict)

**Local model UX gap:**
- Hard 64K context minimum (#53347: 18💬, 10👍) → kill low-end hardware
- Preset editing blocked (#133261)
- Context discovery sai (#175140)

**Mobile parity:**
- iOS missing desktop features (approval cards, secondary profile details)
- Push notification duplicate (#171171)

### So với rivals

| | Hermes | OpenClaw | ZeroClaw | QwenPaw |
|---|--------|----------|----------|---------|
| **Desktop app** | ✅ Full | ✅ Full | ⚠️ Partial | ✅ Console |
| **Mobile** | ✅ iOS | ✅ iOS/Android | ❌ | ⚠️ WeChat/Feishu |
| **Local models** | ⚠️ 64K min | ✅ Flexible | ? | ✅ MLX (WIP) |
| **Multi-agent** | ❌ | ❌ | ⚠️ Goals V1 | ✅ Production |
| **Voice** | ⚠️ GPT-Live only | ⚠️ Planning | ? | ✅ Full-duplex PR |

**Verdict:** Hermes = most polished general-purpose platform. OpenClaw close second. ZeroClaw targeting power users. QwenPaw = multi-agent specialist.

---

## 4. 🔧 Hướng kỹ thuật chung

### Trend 1: **SQLite optimization wave**

**Hermes:**
- Skip schema drift check (#176958)
- Load chat 1 SQLite step, không block GIL (#176957)
- Memory provider ready after reply, không đợi 14s (#177005)

**OpenClaw:**
- Large-session context reads 19-25s (#185111) → P1 bug
- Embedding-cache eviction hold writer (#207778)

**NanoClaw:**
- Timezone accept all IANA names (#4761)

**Why:** AI agent sessions = 100K+ events, SQLite là bottleneck phổ biến. Everyone hit same wall.

### Trend 2: **Compaction/context management**

**Hermes:**
- Compaction refactor module (#176915)
- IndexError khi head covers transcript (#177022)

**OpenClaw:**
- Experience Review fail khi session lớn (#150238)

**QwenPaw:**
- Base64 media không compact → session đầy (#9509)
- Decision compaction logic yếu (#9496)

**NanoBot:**
- Compaction retry loop (#7621)

**Pattern:** Long-running agents cần aggressive eviction. Current implementations đều thiếu visibility + tuning knobs.

### Trend 3: **Multi-channel integration pain**

**ZeroClaw:** 7 channel adapters có bugs (WhatsApp documents, Matrix rich-reply, Telegram commands, Lark mentions, DingTalk errcode, WeCom chunk)

**QwenPaw:** Feishu thiếu message merge → spam (#9459)

**NanoClaw:** 11/14 PR fix WhatsApp, Signal, Teams bugs

**Root cause:** Mỗi platform có quirks (mention format, file handling, threading). Không test kỹ trước production.

### Trend 4: **Provider compatibility hell**

**ZeroClaw:** 6 providers token counting sai (Bedrock, Azure OpenAI, Gemini, ElevenLabs, Moonshot, Copilot)

**Hermes:** Cloudflare tokens không redact (#176977)

**OpenClaw:** PostgreSQL idle sessions 2h (#233767)

**Takeaway:** OpenAI API "compatible" ≠ compatible. Subtle response format differences break billing + monitoring.

### Trend 5: **Security hardening**

**ZeroClaw:**
- Cron jobs sandbox (#13327)
- Delegate tools bounded policy (#13627)

**NanoBot:**
- `exec_session` bypass sandbox (#7514)
- Stale autosave restore old settings (#7612)

**PicoClaw:**
- Hook fail-open (#3495)

**Pattern:** Initial launches focus features. Production exposes policy bypass holes. Now patch mode.

---

## 5. 🎨 Điểm khác biệt

### Hermes: **Polish + ecosystem breadth**

- Desktop/mobile parity focus (iOS GPT-Live handoff, approval cards)
- Gateway supervision (Windows auto-restart #147542)
- Plugin ecosystem (Agent Parking #177012, Cartesia Voice #177008)
- Lossless PNG passthrough (#176482)

**Strategy:** Cover all platforms, all use-cases. Jack-of-all-trades.

### OpenClaw: **Raw power + flexibility**

- Mattermost thread history (#233519)
- PostgreSQL production-grade (#233767 idle session tuning)
- Skill Workshop (#150238)
- Reaction-triggered turns proposal (#17840)

**Strategy:** Power users first. Advanced features over ease-of-use.

### ZeroClaw: **Multi-channel reliability**

30 PRs trong 1 ngày, 20 PRs = channel/provider fixes. Focus: make integrations actually work.

**Goal V1 epic** (#11882): Epoch supervision, deferred controls, Matrix integration.

**Strategy:** Be the platform enterprises can trust for Slack/Teams/WhatsApp deployments.

### QwenPaw: **Multi-agent production**

#9401 = production deployment feedback (21 platform issues). Team listen + iterate fast.

**MLX engine** (#8647): Apple Silicon local models

**Voice chat + handoff** (#9417): Real-time collaboration

**Strategy:** Niche = multi-agent workflows. Go deep, not wide.

### NanoBot: **Radical simplification**

**Svelte 5 rebuild** (#7607): −312K lines. Modern stack (Vite 6, TailwindCSS v4).

**Dead code cleanup** (#7622): Remove unused branches across Python/WebUI/TUI.

**Strategy:** Small surface area, low complexity. YAGNI đẩy tới cực.

---

## 6. 🌱 Mức độ trưởng thành cộng đồng

### Tier 1: Production-hardened (Hermes, OpenClaw)

**Signals:**
- Detailed bug reports với repro steps
- Performance metrics (INP 576ms, 19s context read)
- Enterprise pain points (Windows boot, PostgreSQL tuning)
- Multi-comment discussions (27💬, 23💬)

**Community type:** Practitioners reporting real deployments.

### Tier 2: Active development (ZeroClaw, QwenPaw)

**ZeroClaw:**
- Maintainer-driven (30 PRs 1 ngày)
- Low external engagement (1👍 max)
- Internal testing > community feedback

**QwenPaw:**
- Production feedback loop (#9401: 12💬)
- Responsive team (fix trong 5 ngày)
- Niche community (multi-agent users)

### Tier 3: Post-launch cleanup (NanoBot, NanoClaw, PicoClaw)

**NanoBot:**
- Big refactor mode (Svelte 5)
- Low noise = focus time
- 0 reactions trên issues

**NanoClaw:**
- Bug fix churn (11/14 PR = channel bugs)
- 0 community interaction
- Likely small team, private comms

**PicoClaw:**
- 1 issue (security), 1 PR (closed after 10 months)
- Maintainer responsive but slow

### Tier 4: Dead/troubled (IronClaw, NullClaw)

**IronClaw:**
- Security issue ignored 24h+ (#8184)
- No SECURITY.md, no private reporting
- Previous issue (#6000) ignored 5 months

**NullClaw:**
- Không hoạt động

---

## 7. 🔮 Tín hiệu xu hướng

### 2027 Q1 predictions

#### 1. **Context management arms race**

Hermes + OpenClaw + QwenPaw đều hit SQLite/compaction wall. Expect:
- Streaming context protocols (không load full history)
- Tiered storage (hot events in SQLite, cold in S3)
- User-facing compaction controls

**Winner:** Who ships visibility + tuning first.

#### 2. **Local model UX breakthrough**

Hermes #53347 (64K min) = 18💬, 10👍. QwenPaw MLX engine WIP. Market wants:
- Low-end hardware support (16GB Mac OK)
- Auto-tune context length
- Preset editing GUI

**Winner:** QwenPaw (MLX native) or Hermes (if drop 64K floor).

#### 3. **Multi-agent consolidation**

QwenPaw production-ready. PicoClaw #423 closed (shelved 10 months). ZeroClaw Goal V1 slow.

**Prediction:** QwenPaw captures niche. Others catch up 2027 H2 or abandon.

#### 4. **Security audit cycle**

ZeroClaw, NanoBot, PicoClaw all patch policy bypasses post-launch. IronClaw ignores reports.

**Trend:** Security becoming table stakes. Projects without audit process (IronClaw) lose trust.

#### 5. **Channel integration maturity**

30 ZeroClaw PRs = wake-up call. WhatsApp/Slack/Teams not "set and forget".

**Prediction:** Consolidation around battle-tested adapters. Smaller projects drop rare channels (Nostr, Lark).

#### 6. **Desktop app convergence**

Hermes + OpenClaw both ship full desktop. NanoBot Svelte 5 modernize. Expect:
- Electron alternatives (Tauri?)
- Offline-first architecture
- Voice-first UX (QwenPaw leading)

#### 7. **Community bifurcation**

**Power users** → OpenClaw, ZeroClaw (advanced features, complexity OK)

**Ease-of-use** → Hermes (polished, mobile parity)

**Specialists** → QwenPaw (multi-agent), NanoBot (minimal)

No "one agent to rule them all". Market fragments by use-case.

---

## 8. 🎓 Lessons từ 27/12

### What worked

✅ **Production feedback loops** (Hermes #171167, QwenPaw #9401): detailed reports drive fixes

✅ **Big refactors with discipline** (NanoBot Svelte 5): −312K lines, ship clean

✅ **Channel reliability focus** (ZeroClaw 30 PRs): unglamorous but critical

### What didn't

❌ **Security neglect** (IronClaw #8184 ignored, PicoClaw #3495 1 comment): loses trust fast

❌ **Feature creep without stability** (PicoClaw #423 closed after 10mo): ship foundations first

❌ **Low community engagement** (NanoClaw 0 reactions): private comms = invisible progress

### Critical gap

**All projects missing:** Compaction visibility + tuning UX.

Sessions hit 100K+ events. Users blind to what's kept/dropped. First to ship diagnostic UI wins enterprise trust.

---

## 9. ⚡ Tóm tắt chiến lược

| Dự án | Chiến lược 2027 | Risk | Opportunity |
|-------|----------------|------|-------------|
| **Hermes** | Polish + mobile parity | Stability debt tích lũy | Local model UX leader |
| **OpenClaw** | Power user features | Complexity barrier | Enterprise niche |
| **ZeroClaw** | Channel reliability | Low community noise | Multi-channel standard |
| **QwenPaw** | Multi-agent specialist | Niche = small market | Voice-first breakthrough |
| **NanoBot** | Radical simplification | Minimal = less flexible | Developer darling |
| **Others** | Survive or die | - | Merge/acquisition targets |

**Winning formula 2027:**
1. Production-grade context management
2. Local model support (≤32GB RAM)
3. Voice-first UX
4. Security-by-default
5. Community feedback loops

Hermes closest to checkboxes. QwenPaw dark horse (voice + multi-agent combo). OpenClaw power user fortress. Rest = niche or fade.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw - 2026-12-27

## 🎯 Tóm tắt hôm nay

Ngày bùng nổ PR: 30 PR mới (19 đang mở), tập trung fixes UX và compatibility. Không có release. Activity chủ yếu: sửa bugs session-state, notifications, và memory search.

## 📦 Releases

Không có releases.

## 🚀 Tiến độ dự án

### PRs quan trọng (mở)

**Session & State:**
- #233760 [P1] - claude-cli subagent bỏ qua tool allowlist → reset session mỗi lần
- #233519 - Mattermost thread replies fail khi thread có history
- #226388 - iOS new chat chọn agent bị exclude

**UX Fixes:**
- #233751 - iOS hiện model button chậm khi reopen chat
- #233749 - iPhone model button missing khi reopening
- #233743 - Android Overview báo sai "Review Gateway" 
- #233653 - Chat scroll nhảy khi reply xong hoặc mở disclosure

**Security & Performance:**
- #233781 - Gửi notes/chats tới embedding provider trước khi user chọn (OpenAI default)
- #233767 - PostgreSQL giữ idle sessions 2 hours khi Gateway mất network
- #207778 - Embedding-cache eviction hold SQLite writer hàng chục giây

**Memory & Search:**
- #233208 - Memory Wiki search fail với Chinese/Japanese không dấu cách
- #233759 - Memory notes với từ ngắn (EU, UK) biến mất khi có 200+ notes

### PRs đã merge/closed hôm nay

- #233734 - Notifications: show 1 row per person thay vì duplicate rows
- #232579 - A2A routing dùng old bindings sau hot reload
- #233187 - `models fallbacks` commands không honor `--json`
- #233646 - macOS gateway stop fail vì ps timeout 2s

### Trends

1. **Stability focus**: 15/30 PRs fix bugs, nhiều P1/P2
2. **UX polish**: iOS/Android UI timing issues
3. **Performance**: Database/cache bottlenecks
4. **Security gaps**: Embedding provider auto-select, unvalidated inputs

## 💬 Điểm nổi bật cộng đồng

### Issues nhiều comments (>20)

**#185111** [46 comments] - Large-session context reads quét full transcript trước khi apply limits → 19-25s mỗi lần
- Impact: 231K-event Telegram session
- Status: P1, có source repro

**#150238** [23 comments] - Skill Workshop Experience Review fail khi session quá lớn
- Closed/stale nhưng vẫn được discuss

**#143387** [21 comments] - Android notification QoL: session-aware alerts, cross-device suppression
- Proposal only, không implement nữa

### Top reactions (👍)

- #17840 [3👍] - Reaction-triggered agent turns (opt-in)
- #101929 [1👍] - Context-overflow estimator over-count 2.3-2.6x

## 🐛 Ổn định & Bugs

### Critical (P0-P1)

**#233760** - claude-cli subagent skip tool allowlist → reset session
- Root cause: completion turns skip stored allowlist
- Impact: session-state corruption

**#185111** - Large-session context reads 19-25s
- 231K events, scan full transcript
- P1, có repro

**#217991** - Update failure 2026.11.7
- P0, UX blocker
- Status: 1 comment chưa resolve

### High-impact (P2)

**#233766** - PostgreSQL idle sessions 2h khi Gateway mất network
- Server default TCP keepalive 7200s
- Fix PR #233767: giảm xuống 10m

**#233754** - Gateway fail start trên Windows 11 26H2
- Error: "filesystem did not enforce private directory DACL"
- Regression, build 26300

**#233689** - acpx Antigravity error parser miss `agy` 1.6.1 errors
- Skip retry và model fallback
- P2, có fix PR

### Memory & Search

**#233759** - Short words (EU, UK) biến mất khi >200 notes
- Trigram search issue
- Fix: adjust min-length threshold

**#233208** - Chinese/Japanese unspaced queries fail
- Treat whole query as 1 term
- Fix: word segmentation before search

## 🎁 Yêu cầu tính năng

### Được discuss nhiều

**#17840** [3👍] - Reaction-triggered agent turns
- Use cases: emoji polling, lazy approval, quick reactions
- Status: opt-in proposal, needs security review

**#151178** - Active Memory delegate escalation tới plugin
- Cho phép plugin quyết định khi nào deep recall
- Status: có linked PR

**#233548** - Least-privilege native node exec auto-review cho headless runs
- Security-sensitive
- Yêu cầu maintainer confirm

### UX improvements

**#233753** - Prepare bounded session history khi client reopen chat
- Giảm wait time từ read → send
- P3 feature request

**#222627** - Control UI show pending messages khi reopen chat
- Tránh duplicate requests
- P2, có source repro

## 💭 Phản hồi người dùng

### Pain points

1. **Performance**: Large sessions (>200K events) → 20s+ reads
2. **Notifications**: Duplicate rows, wrong scope (Android)
3. **Memory search**: Fail với CJK text, short terms biến mất
4. **Session stability**: Tool allowlist reset, idle connections

### Positive signals

- Nhiều community PRs với clear fix shape
- Detailed bug reports với repro steps
- Active maintainer triage (labels, proof requests)

## 📋 Backlog & Roadmap

### Near-term (có PR hoặc clear fix shape)

- [ ] #233760 - claude-cli tool allowlist (P1)
- [ ] #233767 - PostgreSQL session timeout
- [ ] #233759 - Memory short-word search
- [ ] #233208 - CJK memory search
- [ ] #233654 - Stale warnings pause

### Needs product decision

- #17840 - Reaction triggers (security review pending)
- #151178 - Memory escalation delegation
- #222627 - Pending message visibility
- #208424 - Utility model provider derivation

### Stale/closed but monitored

- #150238 - Skill Workshop context budget (23 comments)
- #143387 - Android notifications QoL (proposal only)

---

**Xu hướng**: Ổn định hóa core (session, memory, notifications) trước khi thêm features mới. Security gaps được phát hiện và fix nhanh. Community engagement cao (detailed repros, PRs với tests).

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot ngày 2026-12-27

## 1. Tóm tắt hôm nay

Ngày cuối năm sôi động với **1 refactor lớn** (Svelte 5 rebuild, −312k dòng), **5 issues mới** tập trung vào stability (UTF-8 handling, compaction retry loops, security sandbox bypass) và **6 PRs đóng/mở** xoay quanh WebUI polish, dead code cleanup và UX fixes.

---

## 2. Releases

**Không có release.**

---

## 3. Tiến độ dự án

### Merged PRs (3 đóng ngày 26/12)

- **#7607** – Svelte 5 rebuild toàn bộ WebUI (`webui/` → `app/`), −312k dòng cũ, +60k dòng mới. Tech stack hiện đại: Svelte 5 runes, TailwindCSS v4, Vite 6. Giữ nguyên Python gateway/TUI.
- **#7615** – WCAG contrast, unified typography, margins chuẩn `--page-gutter` responsive. Kèm Before/After visual diffs. Tiếp tục polish sau Svelte 5 migration.
- **#7613** – Fix focus race trong Message navigation menu (narrow screen), tránh focus về body khi keyboard jump.
- **#7612** – **Security P0**: ngăn stale autosave trong settings editor. Bug: chỉnh image limit khi Settings refresh → restore old timeout/access setting. Giờ diff detector skip untouched forms.

### Open PRs (2 mới ngày 26/12)

- **#7622** (P2) – Dead code cleanup: remove `_agent_ui`, `_pairing_command` wire metadata, unreachable WebUI build/prompt branches, unused helpers. Cross-project: Python, WebUI, TUI, locales.
- **#7616** (P2) – Highlight matching text khi jump search result (Ctrl+K/F). Follow-up #7576/#7581. Soft yellow highlight, 4px rounded corners.

**Xu hướng**: Sau Svelte 5 rebuild, team đang polish UX (highlight, focus, margins) và cleanup debt (dead code, stale autosave bugs). Focus WebUI stability + visual refinement.

---

## 4. Điểm nổi bật cộng đồng

**Không có interaction cao** (các issues/PRs ≤3 comments). Đáng chú ý:

- **#7621** (3 comments): Idle compaction retry loop gây traceback mỗi phút. Người dùng @chengyongru report, có potential performance impact lớn.
- **#7514** (2 comments): `exec_session` bypass `restrictToWorkspace` sandbox – security concern nghiêm trọng nhưng ít interaction (mở từ 22/12).

**Nhận xét**: Low engagement có thể do timing (cuối năm) hoặc issues technical, không viral. Security issue #7514 cần priority cao hơn.

---

## 5. Ổn định & Bugs

### Critical

- **#7514** – `exec_session` bypass sandbox: `restrictToWorkspace` block `exec` nhưng không block `input` vào `sh` session. Model có thể chạy arbitrary commands outside workspace.
- **#7612** (đã fix) – Stale autosave có thể restore old security settings (local service access).

### High

- **#7621** – Idle compaction retry loop: conversation với broken model preset gây traceback mỗi phút, không có backoff. Scan mới = 3 provider attempts mới. Waste resources, spam logs.
- **#7618** – Single invalid UTF-8 byte trong `memory/history.jsonl` → Dream history unreadable **and** unwritable. `append_history` chết luôn. Malformed JSON lines đã được handle, nhưng invalid bytes thì không.

### Medium

- **#7613** (đã fix) – Focus race trong Message navigation.

**Xu hướng**: Security + stability là ưu tiên. #7514 và #7618 đều có potential data loss/corruption risks.

---

## 6. Yêu cầu tính năng

- **#7620** – Add DropRouter (prepaid OpenAI-compatible API) làm built-in gateway. Hiện chỉ support qua `custom` provider, model list không clean (hiện cả image/video models).
- **#7616** – Highlight search result text (enhancement của search UX).

**Nhận xét**: Ít feature request mới. Focus team vẫn là polish existing features post-Svelte-5.

---

## 7. Phản hồi người dùng

**Positive**:
- #7615 visual diff boards rất chi tiết, dễ review.
- Svelte 5 rebuild (#7607) giảm codebase 80% (−252k net).

**Pain points**:
- #7621: Background noise from retry loops frustrates users.
- #7618: History corruption loss là show-stopper cho Dream users.
- #7514: Security concern đang ít được chú ý.

---

## 8. Backlog & Roadmap

**Từ issues/PRs**:
1. **Immediate** (P0/P2 open):
   - Fix #7514 sandbox bypass
   - Fix #7621 compaction retry loop
   - Fix #7618 UTF-8 handling
   - Merge #7622 dead code cleanup
   - Merge #7616 search highlight

2. **Next** (không có timeline rõ):
   - #7620 DropRouter gateway
   - Tiếp tục polish WebUI post-Svelte-5 (margins, typography, accessibility)

**Nhận xét**: Roadmap rất tactical (bug fixes, cleanup), không có strategic feature announcement. Có thể team đang consolidate sau big refactor trước khi plan 2027 roadmap.

---

## Kết luận

NanoBot đang trong giai đoạn **consolidation sau Svelte 5 rebuild**. Priority: stability (fix retry loops, UTF-8 corruption, sandbox bypass) và polish (search highlight, margins, dead code cleanup). Security issues cần attention cao hơn. Low community engagement có thể do timing (holidays) hoặc technical nature của changes.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo ZeroClaw ngày 2026-12-27

## 1. Tóm tắt hôm nay

30 PR mới merge/mở, tập trung vào fix channel integration bugs (WhatsApp, Matrix, Telegram, Lark, DingTalk, WeCom) và provider token counting issues (Bedrock, Azure OpenAI, Gemini, ElevenLabs, Moonshot). Core runtime work: cron job security confinement (#13327), session scope composition (#13083), và Goal execution epoch supervision (#11882).

## 2. Releases

Không có release mới.

## 3. Tiến độ dự án

**Core Runtime & Security (risk:high PRs):**
- #13327: Cron jobs và skill tools giờ chạy trong sandbox như shell tool, không còn raw env access. Breaking change cho security hardening.
- #13627: Bounded delegate tools giờ chạy dưới target profile's policy, không dùng caller's policy nữa. Cross-profile security hole.
- #13083: Session scoping foundation — compose execution scopes, capture approval replies trước delivery.

**Goal V1 (#11882, #11883):**
- Epoch supervision, control audit repair, foreground turn boundaries. Still in draft/review.

**Channel fixes:**
- WhatsApp (#13736, #13738): Inbound documents không persist. Fix: save to workspace + inject `[Document: ...]` markers.
- Matrix (#13753): Rich-reply fallback quoted text leak vào body. Strip `> <@user> ...` prefix.
- Telegram (#13752): `/command@bot` trong mention-only groups bị skip. Fix: allow `@` sau `/`.
- Lark (#13754): `@_user_N` placeholders không được replace. Fix: map mentions array.
- DingTalk (#13737): Non-zero errcode trong HTTP 200 response được treat là success. Fix: check errcode.
- WeCom (#13734): Webhook replies ko split over 2048-byte UTF-8 limit. Fix: chunk messages.

**Provider token counting fixes:**
- Bedrock (#13746): Hardcoded `cached_input_tokens: None`, giờ đọc `cacheReadInputTokenCount` / `cacheCreationInputTokenCount`.
- Azure OpenAI (#13745): Ko đọc `prompt_tokens_details.cached_tokens` / `reasoning_tokens`.
- Gemini (#13749): `thoughtsTokenCount` được add vào `output_tokens` thay vì separate.
- ElevenLabs (#13751): 422 validation errors ko được parse từ `{"detail": [...]}` body.
- Moonshot (#13750): `cache_write_tokens` trong `prompt_tokens_details` bị miss.
- Copilot (#13743): Chỉ đọc `tool_calls` từ first choice, miss Claude multi-choice responses.

**Runtime fixes:**
- #13352: Cron và heartbeat workers ko retime on config revision change.
- #13742: Loop notes (repetition warnings) leak vào system prompt thay vì separate user message.
- #13740: Codex calls trong cron turn ko dùng consistent cache hint, mỗi call một key.

**Minor fixes:**
- #13748: macOS build fail vì `TIOCSCTTY` type mismatch (u32 vs c_ulong).
- #13747: Canvas test timeout ko clear, giữ Node alive.
- #13723: SOP step numbers bị duplicate sau deletion.
- #13739: SQLite budget eviction order bị break cross UTC offset vì text comparison RFC3339 strings.

## 4. Điểm nổi bật cộng đồng

**Top issues by engagement:**
- #12712 (9 comments, 1 👍): **Roadmap to v1.0.0** — Release schedule, target dates. Replaces FND-001 §6 plan.
- #10755 (5 comments): **Memory preference provenance** — Consolidation merge lose source tracking khi typed row wins. `risk:high`, `domain:security`.
- #13472 (3 comments): Piper TTS provider gửi OpenAI requests tới Piper's HTTP server (ko compatible).

Không có PR nào có comment count trong data (all `undefined`), nhưng volume (30 PRs) chỉ high activity.

## 5. Ổn định & Bugs

**Critical bugs fixed:**
- **Security leak trong cron (#13327):** Shell jobs chạy với daemon env, có thể đọc provider keys. Giờ confined như shell tool.
- **Cross-profile policy bypass (#13627):** Delegate tools carry caller's policy thay vì target's. Bounded delegates giờ enforce target policy.
- **Channel attachment loss:** WhatsApp documents ko persist (#13736), model không thấy context.
- **Provider token undercounting:** 6 providers (Bedrock, Azure, Gemini, ElevenLabs, Moonshot, Copilot) miss cache/reasoning/thought tokens. Billing & monitoring sai.
- **DingTalk silent failures (#13737):** HTTP 200 + errcode != 0 được treat success.

**Open high-risk issues:**
- #10755: Memory preference provenance loss on consolidation (accepted, `risk:high`).
- #13728: Bedrock text repeat khi `[IMAGE:` marker không close.

## 6. Yêu cầu tính năng

Không có feature requests mới trong data. Tất cả PRs là bug fixes hoặc security hardening.

**Roadmap discussion:** #12712 (v1.0.0 plan) có 9 comments nhưng content ko có trong data.

## 7. Phản hồi người dùng

**Pain points từ bugs:**
- Multi-channel support yếu: 7 channel adapters (WhatsApp, Matrix, Telegram, Lark, DingTalk, WeCom, Nostr) có bugs trong attachment handling, mention parsing, webhooks.
- Provider compatibility: OpenAI-compatible endpoints (Moonshot, Copilot, OpenRouter) có subtle response format differences breaking token counting hoặc error handling.
- Security surface: Cron và delegate execution paths có policy bypass holes (fixed trong #13327, #13627).

## 8. Backlog & Roadmap

**Active epic/tracker:**
- #12712: **Roadmap to v1.0.0** — Release order, dates, feature breakdown. Replaces old FND-001 version plan.

**In-flight work:**
- **Goal V1 stack (#11882, #11883):** Epoch supervision, deferred controls, Matrix integration. Lớn (size:XL), still draft.
- **Session scoping (#13083):** Execution scope composition, approval reply capture. Foundation cho session fork (#13583 closed, needs rebase).
- **Native Turso preview (#12784):** Local backend cho fresh stores, draft for design feedback.

**Dependency policy debate:** #12784 raises question về stock engine pin vs repository policy.

---

**Trend:** High channel & provider fix volume (~20 PRs) chỉ integration testing gaps. Security tightening (cron, delegate confinement) là response tới real policy bypasses. Goal V1 work slow-moving nhưng consistent.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# 📊 Báo cáo PicoClaw - 27/12/2026

## 1. Tóm tắt hôm nay

Hoạt động tập trung vào đóng PR multi-agent collaboration (#423) sau 10 tháng WIP. Issue bảo mật về hook failure (#3495) có update mới từ maintainer. Không có release.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**PR đóng:**
- **#423 - Multi-agent collaboration framework** (đóng 26/12)
  - Mục tiêu: Shared context pool, agent handoff, discovery tools
  - Trạng thái: WIP từ 18/02, đóng sau 10 tháng không merge
  - Lý do đóng: Không rõ, không có comment giải thích
  - Phụ thuộc: PR #213 (provider protocol refactor), #131 (model fallback + routing)
  - **Impact**: Feature multi-agent bị gác lại, cộng đồng có thể muốn tính năng này

**Issue mở:**
- **#3495 - Hook security bug** (update 26/12)
  - Vấn đề: `BeforeTool` hook fail-open khi interceptor error/timeout
  - Hành vi: Interceptor lỗi → continue tool call thay vì block
  - Rủi ro bảo mật: Policy enforcement bị bypass khi hook lỗi
  - Activity: 4 comment, maintainer đang respond

**Xu hướng**: Dự án có vẻ dọn dẹp backlog (đóng PR cũ), tập trung fix bug bảo mật trước khi thêm feature.

## 4. Điểm nổi bật cộng đồng

Không có interaction nổi bật (0 👍 trên cả issue lẫn PR). Community engagement thấp trong 24h qua.

## 5. Ổn định & Bugs

**Bug nghiêm trọng đang active:**

🚨 **#3495 - Fail-open security hole**
- **Severity**: High (security boundary bypass)
- **Scenario**: Tool interceptor dùng để enforce policy (rate limit, auth check, content filter)
- **Bug**: Interceptor crash/timeout → tool vẫn chạy
- **Expected**: Fail-closed (block tool khi không verify được)
- **Status**: Đang discuss, chưa có fix

## 6. Yêu cầu tính năng

**#423 đóng = multi-agent collaboration bị shelve:**
- Shared blackboard
- Agent handoff protocol
- Discovery tools

Không rõ roadmap để revive feature này.

## 7. Phản hồi người dùng

Ít interaction. Issue #3495 có 4 comment cho thấy maintainer responsive với security concern.

## 8. Backlog & Roadmap

Không có thông tin roadmap từ dữ liệu.

**Inference từ hoạt động:**
- Priority: Fix security bug (#3495) trước
- Multi-agent collaboration: Chưa rõ kế hoạch sau khi đóng #423
- Dọn dẹp: Có thể sẽ close thêm PR/issue cũ

---

**Khuyến nghị theo dõi:**
- Issue #3495 - critical security fix
- Announcement về multi-agent feature roadmap (nếu có)

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 2026-12-27

## 1. Tóm tắt hôm nay

Không có release. Hoạt động tập trung vào đóng và merge các PR bug fix nhỏ. 2 PR được merge (#4761 timezone, #4614 update rollback), 1 PR cũ bị đóng (#2529 signal attachments). 11 PR vẫn mở, chủ yếu xử lý lỗi kênh giao tiếp (WhatsApp, Signal, Teams). 1 issue feature request về tích hợp supermemory vẫn chưa có phản hồi.

## 2. Releases

Không có release mới.

## 3. Tiến độ dự án

**Merged/Closed:**
- **#4761** (timezone fix): Chấp nhận tất cả IANA link names (Asia/Istanbul, America/Montreal...), chuẩn hóa về canonical zone. Giải quyết vấn đề user nhập timezone theo tên quốc gia/thành phố.
- **#4614** (update rollback): Fix bug khi retry update cutover - chỉ restore snapshot của lần thử hiện tại, không restore snapshot cũ từ lần thử trước.
- **#2529** (signal attachments - đóng): Bị thay thế bởi #4544 (approach khác).

**Xu hướng:**
- **Hardening messaging channels**: 11/14 PR đang mở liên quan đến fix bugs ở WhatsApp, Signal, Teams, iMessage.
- **Edge case fixes**: Xử lý các tình huống đặc biệt - message delivery trễ, thread bị xóa, RTL text, caption + file, nhiều pending questions.
- **Setup robustness**: Fix Node install trên openSUSE và non-Debian distros.

## 4. Điểm nổi bật cộng đồng

Không có PR hay issue nào có nhiều reactions/comments. Hầu hết PR có 0 👍, 0-1 comment. Dự án có vẻ đang trong giai đoạn maintenance thầm lặng, không có drama hay discussion sôi nổi.

**Issue duy nhất (#4665)**: Feature request từ @heymuskann (Supermemory) đề xuất semantic search cho agent memory. Chỉ có 1 comment, chưa có phản hồi từ maintainers sau 15 ngày. Có vẻ chưa được prioritize.

## 5. Ổn định & Bugs

**Channel reliability đang được tăng cường:**

**WhatsApp:**
- #3752: Giữ tất cả pending questions có thể answer được, không chỉ cái mới nhất
- #4416: Nhận answer từ `/option` kèm note hoặc sau RTL mark (Arabic/Hebrew keyboards)
- #4767: `/reject-with-reason` không match nếu thiếu dấu `…` - fix regex

**Signal:**
- #4544: Inline attachments vào container để agent đọc được (thay vì host path)
- #2695 (cũ hơn, cùng vấn đề): Base64 encode approach - bị bỏ qua vì #4544 đã giải quyết

**Teams:**
- #4765: File + caption gửi được khi original thread bị xóa (fallback to channel)

**Core:**
- #4768: Measure message freshness từ receipt time, không phải platform timestamp - fix idle container bị stop khi message deliver trễ

**Setup:**
- #4483: Node install support openSUSE, clear error message cho distros khác

## 6. Yêu cầu tính năng

**#4665 - Supermemory integration:**
- Semantic search cho agent memory thay vì keyword search (`rg`)
- Lý do: Sau 2 file đầu (docs/memory.md:54), agent phải tự tìm bằng links hoặc `rg` - cần đúng từ khóa
- Đề xuất: Tool recall-by-meaning cho mỗi agent group
- Trạng thái: Chưa có phản hồi từ maintainers (15 ngày)

**#4541 - Deja skill:**
- Container skill để search past coding sessions locally
- Install `@vshulcz/deja-vu` CLI vào agent container
- Trạng thái: Open, chưa merge (35 ngày)

## 7. Phản hồi người dùng

Rất ít tương tác công khai. Các PR hầu như không có discussion trong comments. Có thể:
- Team nhỏ, communication qua kênh khác (Slack/Discord)
- Bugs được phát hiện qua internal testing, không phải user reports
- Community chưa đông

Không có complaint hay praise đáng chú ý trong dataset.

## 8. Backlog & Roadmap

Không có thông tin roadmap rõ ràng trong dataset. Dựa vào backlog:

**Short-term (đang active):**
- Stabilize messaging channels (11 open PRs)
- Cross-platform setup improvements

**Medium-term (dựa vào open issues/PRs):**
- Semantic memory search (#4665)
- Session history tools (#4541)

**Chưa rõ priority:**
- Supermemory integration: Chưa được review sau 15 ngày - có thể không phải priority cao

**Trend:** Dự án đang consolidate existing features thay vì thêm features lớn. Focus vào reliability và edge cases.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# Báo cáo IronClaw - 27/12/2026

## 1. Tóm tắt hôm nay

Không có hoạt động phát triển. Một issue bảo mật mở từ ngày 26/12 vẫn chưa phản hồi. Repo thiếu cơ chế báo cáo lỗ hổng bảo mật.

## 2. Releases

Không có release mới.

## 3. Tiến độ dự án

Không có PR nào được cập nhật. Dự án dừng hoạt động trong ngày.

## 4. Điểm nổi bật cộng đồng

**Issue #8184** - Vấn đề quan trọng nhất:
- Người dùng phát hiện lỗ hổng bảo mật trong Reborn runtime v1.4.1
- Không có kênh riêng tư để báo cáo (không có SECURITY.md, private vulnerability reporting tắt)
- Issue #6000 về cách báo cáo bảo mật mở từ tháng 7, vẫn không giải quyết
- Chưa có phản hồi từ maintainer sau 24h

## 5. Ổn định & Bugs

**Vấn đề bảo mật nghiêm trọng:**
- Lỗ hổng bảo mật trong Reborn runtime chưa được công khai chi tiết (đúng quy trình)
- Repo thiếu quy trình xử lý báo cáo bảo mật chuẩn
- Risk: nếu maintainer không phản hồi nhanh, thông tin có thể bị rò rỉ hoặc khai thác

## 6. Yêu cầu tính năng

Không có yêu cầu tính năng mới. Chỉ có yêu cầu thiết lập kênh báo cáo bảo mật.

## 7. Phản hồi người dùng

Người dùng @90ICEDA thể hiện sự thất vọng về:
- Thiếu cơ chế báo cáo bảo mật chuyên nghiệp
- Issue cũ về vấn đề tương tự bị bỏ quên 5 tháng
- Cho thấy dự án có vấn đề về quản lý bảo mật và phản hồi cộng đồng

## 8. Backlog & Roadmap

Không có thông tin về roadmap. Ưu tiên cấp bách:
1. Maintainer cần phản hồi issue #8184 ngay lập tức
2. Thiết lập SECURITY.md và bật private vulnerability reporting
3. Giải quyết backlog issue #6000 từ tháng 7

---

**Đánh giá:** Ngày yên tĩnh nhưng có tín hiệu cảnh báo về quản trị dự án. Vấn đề bảo mật chưa xử lý + maintainer không phản hồi = risk cao cho cộng đồng.

</details>

<details>
<summary><strong>Qwen-Paw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# Báo cáo QwenPaw 2026-12-27

## 📋 Tóm tắt hôm nay

Không có release. Dev team xử lý nhiều bug tích lũy từ multi-agent deployment: context compaction, media handling, plugin lifecycle. 7 PR mới merge attempt, focus vào stability + UX polish.

## 🚀 Releases

Không có.

## 📊 Tiến độ dự án

**Core stability fixes (6 PR merged/attempted today):**

- **#9509** (OPEN): User inline base64 media giữ nguyên trong scroll context đến khi evict → session đứng sát compaction trigger. Fix: fold completed-turn media ngay.
- **#9500** (OPEN): SKILL.md frontmatter parse lỗi im lặng → skill load với metadata rỗng. Fix: warn rõ ràng.
- **#9497-#9499, #9502-#9504** (5 PR CLOSED "review-later"): Batch fixes cho env masking, plugin dependency self-heal, transient provider retry, decision compaction logic, Feishu text merge. Closed để consolidate review.

**Feature additions (3 PR OPEN, lớn):**

- **#9425** (XXL): Opt-in unified chat view với run recovery + per-chat tool isolation. Legacy chat vẫn default.
- **#9417** (XXL): Full-duplex voice chat + agent handoff trong Console.
- **#8647/#8648** (XXL/XL): MLX engine cho macOS Apple Silicon + GPU controls + runtime auto-update. Stack 3 PR, chờ merge theo thứ tự.

**Security + diagnostics:**

- **#9453** (M): Scan obfuscated text (zero-width, homoglyph) + remote payload download trong skills.
- **#9421** (M): `/history compact` command show compaction decision log.

**Xu hướng:** Shift từ feature-heavy sang stability + operational visibility. Multi-agent feedback (#9401) drive nhiều fix.

## 🔥 Điểm nổi bật cộng đồng

**#9401** (12 comments, 0 👍): Mega-feedback từ production multi-agent deployment — 21 platform issues + 5 doc questions. Drive 6+ fixes trong ngày. Core complaints:

- Base64 media không compact (#9295 → #9508 → #9509)
- Decision compaction không bao giờ drop (#9496 → #9502)
- Compact trigger muộn, không thấy log (#9421, #9503)

**#9410** (8 comments): MCP GitHub connection fail 100% với `503: inactive`. Nhiều user gặp, chưa root cause.

**#9496** (11 comments): ReMe decision model phrasing khiến superseded evidence vẫn "keep" → compaction không hiệu quả. #9502 đổi từ "relevance" sang "droppability".

## 🐛 Ổn định & Bugs

**Critical / high-impact:**

- **Context management cascade**: Media không fold (#9508) + compaction logic yếu (#9496) + trigger muộn (#9401 item 11) → long-lived sessions stall.
- **MCP inactive loop** (#9410): GitHub MCP server saved nhưng status=inactive vĩnh viễn.
- **Desktop plugin miss** (#9464): Frontend plugins load sau initial scan → không hiển thị (openui-lang).
- **Web app login loop** (#9506): `/m` email login thành công nhưng redirect về login page.

**Medium-impact:**

- **Cron state loss** (#9494): `CronJobState` chỉ in-memory → restart = "never ran".
- **Scroll history jump** (#9505): Scroll up trong long session nhảy về history-window boundary.
- **Batch edit file card disappear** (#9321): `run_tool_batch` gọi `edit_file` → file đổi nhưng card mất.

**Low-impact / papercuts:**

- Skill list không sort (#9373).
- `qwenpaw env list` echo plain API keys (#9498 đã fix).
- Plugin dependency wipe sau rebuild → permanent fail (#9497 đã fix self-heal).

## 💡 Yêu cầu tính năng

**UX enhancements:**

- **#9459**: Feishu text merge (giống WeChat #3863) để giảm notification spam.
- **#9373**: Sort button cho skill pool list.

**Platform capabilities:**

- **#8646**: MLX engine + GPU controls cho QwenPaw Local macOS (PR #8647/#8648 implementing).
- **#9425**: Unified chat view opt-in (PR open).
- **#9417**: Voice chat với agent handoff (PR open).

**Developer experience:**

- **#9421**: `/history compact` diagnostic (PR open).
- **#9453**: Security scanning cho disguised instructions (PR open).

## 🗣️ Phản hồi người dùng

**Production pain points** (từ #9401):

1. Media handling ăn token không cần thiết → chi phí cao.
2. Compaction không aggressive đủ → context đầy sớm.
3. Không visibility vào compaction logic → không tune được.
4. Tool result không trim → low-value data giữ lâu.

**Channel integration gaps:**

- Feishu thiếu message merge → mobile notification spam (#9459).
- Desktop plugin loading race condition (#9464).

**Cloud service issues:**

- MCP GitHub permanently inactive (#9410).
- Web `/m` login loop (#9506).
- Model quota error không clear (#9480).

**Sentiment:** Production users chi tiết, kiên nhẫn report. Team responsive (12 comments trên #9401 trong 5 ngày). Frustration về visibility + diagnostics nhiều hơn bugs.

## 📅 Backlog & Roadmap

**Immediate (evidence từ today's PR activity):**

1. Consolidate 5 "close-and-review-later" fixes (#9497-#9499, #9502-#9504) → likely reopen hoặc batch merge.
2. MLX engine stack (#8647/#8648) chờ merge theo thứ tự.
3. Unified chat (#9425) + voice (#9417) review ongoing.

**Short-term (inferred từ open issues):**

- MCP lifecycle debugging (#9410).
- Desktop plugin loading fix (#9464).
- Decision compaction tuning (#9496, #9502).
- Context management polish (media fold #9509, continuation retry #9499).

**Long-term (từ #9401 scope):**

- Audio attachment handling.
- Tool result trimming/eviction policy.
- Streaming + compact interaction.
- Multi-agent coordination patterns.

**Gaps:** Không thấy public roadmap. Priorities infer từ issue triage + PR labels.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*