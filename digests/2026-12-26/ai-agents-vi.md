# Bản tin Hệ sinh thái Hermes Agent 2026-12-26

> Issues: 202 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-26 02:00 UTC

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

# Báo cáo Hermes Agent - 2026-12-26

## 📊 Tóm tắt hôm nay

Phát hành canary build mới (v1.1.1). Hoạt động tập trung vào sửa lỗi Desktop UI/UX sau redesign, tối ưu hiệu năng rendering markdown, fix session compression bugs làm mất message history. Cộng đồng report nhiều vấn đề trên Windows platform và với non-UTF-8 file handling.

## 🚀 Releases

**canary.20261225T064627Z-v1.1.1** (25/12/2026)
- Build DMG cho macOS Apple Silicon, MSIXBUNDLE cho Windows x64
- Chưa public changelog chi tiết

## 🔨 Tiến độ dự án

**PRs chính đang merge:**

- **#176607** ✅ Merged: Fix model picker sau fallback - chọn backup model không switch được chat
- **#176591** ✅ Merged: Giữ line endings & encoding khi save file Windows (#174736)
- **#115515**: Sandbox subagent output - không để web content inject vào main chat
- **#175122**: Perf bundle - async I/O, incremental markdown render, lazy loading (fixes 5 issues)
- **#147031**: Background git status không block `git add/commit` nữa

**Xu hướng:**
- Security hardening: subagent isolation, MCP server verification
- Performance: streaming UI, database write contention
- UX polish: Desktop redesign regressions cleanup

## 🔥 Điểm nổi bật cộng đồng

**Hot issues (theo comment count):**

1. **#163051** (27 comments, 4👍): Tracker tổng hợp bugs Desktop redesign
2. **#174894** (17 comments): Plugin host ModuleNotFoundError sau `hermes update` - secondary profile import fail
3. **#175915** (14 comments): Black panel trong chat sau upgrade - CSS/rendering issue
4. **#102811** (14 comments): Skills prompt quá aggressive load context → token waste

**Vấn đề người dùng quan tâm:**
- Desktop stability sau redesign (#152168)
- Update process breaking plugins
- Context compression mất messages (#176571 - 2h session mất toàn bộ history)

## 🐛 Ổn định & Bugs

**Critical (P1):**
- **#174894**: Secondary profile plugin dependencies missing - PM runtime site-packages dropped
- **#176104**: Linux AppImage update loop trên Bazzite/Silverblue (symlink `/home`)
- **#176417**: Anthropic auto-title 100% fail - `json_object` without schema rejected 422

**High impact (P2, nhiều reports):**
- **#176571**: Desktop transcript loses messages sau compression - rows stay `active=0` không restore
- **#176360**: Gateway strips vendor prefix (`nous:deepseek/model` → `deepseek/model`) → 404
- **#176036**: Message sent khi `/stop` đang finish bị interrupted và lost
- **#175033**: Reopen long compacted chat silently drops oldest messages
- **#174736**: File preview corrupts non-UTF-8 (Windows-1251, Latin-1) on save

**Platform-specific:**
- Windows: Ctrl+C không work trong host terminal khi gateway detached (#176534)
- Windows: Copy path doubles backslashes `C:\\\\work\\\\file.md` (#175973)
- Linux: SIGILL trên pre-AVX CPU - Electron extract-zip VEX instructions (#174125)

## ✨ Yêu cầu tính năng

**Catalog additions:**
- **#176603-#176605**: 3 Turkish MCP plugins (IPRwise, imzala legal, mali müşavir accounting)

**Core features requested:**
- **#153269** (3👍): Multi-machine computer_use - plugin API cho 2nd backend
- **#146768**: First-class System One decision models (Jev, Clef)
- **#173814**: Select additional Bot Screen không replace managed desktop
- **#149706**: Fallback providers cho Nous 402 usage-window trong cron runs
- **#65715**: Discord role mentions support (not just user @-mentions)

## 💬 Phản hồi người dùng

**Pain points:**

1. **Data loss risks:**
   - Compression dropping messages (#176571, #175033)
   - File encoding corruption (#174736)
   - Lost messages khi interrupt (#176036)

2. **UX regressions (Desktop redesign):**
   - Escape navigation dead-ends tại Settings (#176260)
   - Multi-page plugin settings unreachable (#176438)
   - Project color dots missing sau launch (#176223)
   - Single Enter hard-interrupts running turn (#176205)

3. **Model/provider issues:**
   - Free account defaulting to paid model (#176084)
   - Fallback model stuck repeating (#174389)
   - Vendor prefix stripping (#176360)

**Positive:**
- MCP skills support maturing (#160962)
- Performance work landing (#175122)
- Security improvements (subagent sandboxing)

## 📋 Backlog & Roadmap

**In progress (theo PR stack):**
- Skills context optimization (#173504-#173507): project filters, dense formats, banner images
- TUI tool-trail expand/collapse (#173508)
- Update check improvements (carried branch tracking #173506)

**Blockers:**
- #174894 (plugin imports) blocking secondary profile workflows
- Desktop compression bugs (#176571) critical for long sessions

**Technical debt:**
- Gateway state.json cleanup (#142482 - retired platforms stay `connected`)
- Intent-ack substring matching (#101868 - discards valid replies)
- Emoji reactions persist but never surface (#175651)

---

**Deployment notes:**
- Canary build available, stable channel chưa update từ v1.1.1
- Watch #163051 tracker cho Desktop regression fixes
- Windows users: backup non-UTF-8 files trước khi edit trong preview

---

## So sánh hệ sinh thái chéo

# Báo cáo So sánh Hệ sinh thái AI Agent - 2026-12-26

## 1. Tổng quan hệ sinh thái

Hệ sinh thái AI agent 2026 chia 3 tier rõ:

**Tier 1 - Production mature:**
- Hermes Agent, OpenClaw: 500 PR, 150-200 issue, stable release cadence
- Focus: ổn định production, performance optimization, data integrity
- Community active: 10-27 comment/issue hot

**Tier 2 - Active development:**
- NanoBot: 45 PR, 6 issue, no release
- ZeroClaw: 50 PR, 1 issue, no release
- Focus: feature push, tech debt cleanup, refactor lớn

**Tier 3 - Niche/experimental:**
- PicoClaw (2 issue), NanoClaw (1 issue), QwenPaw (37 PR)
- IronClaw, NullClaw: đóng băng hoàn toàn

Pattern: mature project fight scale pains (database, memory, message loss). Young project fight architecture (hook manager, media store, delivery system).

---

## 2. Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Tương tác/issue | Focus chính |
|-------|--------|-----|----------|-----------------|-------------|
| **Hermes Agent** | 202 | 500 | 1 | 4-27💬 | Desktop UX post-redesign, compression bugs, security hardening |
| **OpenClaw** | 156 | 500 | 2 | 3-12💬 | Rollback safety, performance (database, CPU), search regression |
| **NanoBot** | 6 | 45 | 0 | 0-5💬 | WebUI streaming, Svelte 5 migration, tool call ID fix |
| **ZeroClaw** | 1 | 50 | 0 | 0-2💬 | Live model switching, MCP OAuth, token accounting |
| **PicoClaw** | 2 | 1 | 0 | 2-3💬 | Hook manager fail-open, media store leak |
| **NanoClaw** | 1 | 12 | 0 | 0💬 | Delivery system (clock, rate limit, disconnect) |
| **QwenPaw** | 13 | 37 | 1 | 3-5💬 | Markdown render bugs, Console timing, Windows platform |
| **IronClaw** | 1 | 0 | 0 | 0💬 | Anthropic OAuth blocked (429) |
| **NullClaw** | 0 | 0 | 0 | — | Không hoạt động |

**Insight:**
- Issue/PR ratio: mature project 0.3-0.4 (nhiều PR/issue), young project 0.1-0.2 (nhiều issue/PR)
- Tương tác: Hermes/OpenClaw 10x QwenPaw, 100x NanoBot
- Release: chỉ Hermes, OpenClaw, QwenPaw ship production

---

## 3. Vị thế Hermes Agent

**Strengths:**
- **Community leadership**: 27 comment top issue (#163051 Desktop redesign tracker) → engagement cao nhất
- **Production-first**: canary build v1.1.1 ship nhanh sau redesign, rollout incremental
- **Security mature**: subagent sandboxing (#115515), MCP server verification

**Challenges:**
- **UX debt**: Desktop redesign regression cluster (#163051) → 20+ bug từ single change
- **Data integrity**: compression drop messages (#176571, #175033) → critical production risk
- **Platform gaps**: Windows file encoding (#174736), Linux AppImage loop (#176104)

**Position trong ecosystem:**
- Leader về scale (202 issue = nhiều nhất)
- Comparable với OpenClaw về PR volume (500)
- Vượt trội về community reporting (issue detail + comment thread depth)

**Risk:** Redesign velocity > stability → technical debt spike. OpenClaw rollback-safe approach (#230670) safer.

---

## 4. Hướng kỹ thuật chung

**4.1 Performance optimization (3/9 project)**
- **Hermes**: markdown rendering async (#175122), database write contention
- **OpenClaw**: 255k row replay 47.8s (#233136), Linux memory check 6.76% CPU (#233109)
- **NanoBot**: streaming lag 200+ message (#7610), quadratic token recount (#7587)

Pattern: scale hit → profiling → localize update (CSS selector, token counting, database reads)

**4.2 Message/data integrity (5/9 project)**
- **Hermes**: compression drop (#176571), interrupt loss (#176036)
- **OpenClaw**: partial send (#231811), Talk Mode message loss (#231811)
- **NanoBot**: tool call ID collision (#7594), subagent incomplete flag (#7595)
- **NanoClaw**: delivery rate limit drop (#4227), disconnect waste attempts (#3703)
- **ZeroClaw**: Bluesky thread root (#13713), iMessage tapback (#13703)

Pattern: multi-turn conversation → state machine complexity → message loss edge cases

**4.3 OAuth/provider management (4/9 project)**
- **ZeroClaw**: MCP OAuth remote (#13714), pasted-URL fallback
- **IronClaw**: Anthropic OAuth blocked (SDK marker requirement)
- **OpenClaw**: Anthropic stored OAuth (#9420)
- **Hermes**: vendor prefix strip (#176360) → 404

Pattern: provider API change → breaking auth/routing

**4.4 Security hardening (3/9 project)**
- **Hermes**: subagent sandbox (#115515), MCP verification
- **NanoBot**: autosave race (#7612 P0), shell exec guard (#7584)
- **NanoClaw**: package injection (#4760), AnyDoc CVE (#4553)

Pattern: privilege separation, input validation, dependency audit

**4.5 Platform-specific bugs (all mature projects)**
- **Hermes**: Windows (Ctrl+C, path doubling), Linux (SIGILL pre-AVX)
- **OpenClaw**: Windows chat prep 153622ms, iOS crash loop
- **QwenPaw**: Windows 11 detection Python 3.11 (#9160)

Pattern: cross-platform testing gaps

---

## 5. Điểm khác biệt

**5.1 Architecture philosophy**

| Aspect | Hermes | OpenClaw | NanoBot | ZeroClaw |
|--------|--------|----------|---------|----------|
| **UI** | Desktop-first (Electron redesign) | CLI + Web balanced | WebUI streaming focus | Multi-channel (Telegram, Slack) |
| **State** | Local compression (#176571) | Cloud rollback (#230670) | Svelte 5 reactivity | Live-config (#13258) |
| **Provider** | Gateway strips prefix (#176360) | Usage-limit rotation (#213549) | — | Token rotation (#13400) |
| **Memory** | Skills context (#102811) | Search ranking (#233131) | Inline image cache (#6833) | — |

**Hermes:** Desktop UX premium, local-first → compression complexity  
**OpenClaw:** Production resilience (rollback, error handling) → slower velocity  
**NanoBot:** Tech modernization (Svelte 5) → breaking change acceptable  
**ZeroClaw:** Multi-agent coordination → live-config refactor  

**5.2 Community model**

**Hermes:** High user engagement → nhiều bug report detail (#163051 tracker pattern)  
**OpenClaw:** Balanced dev/user → feature request thoughtful (#213549 auth rotation)  
**NanoBot:** Internal-driven → 0 comment, fast merge  
**ZeroClaw:** Maintainer-driven → undefined comments, stacked PR  

**5.3 Release strategy**

**Hermes:** Canary channel → test trước stable  
**OpenClaw:** Beta → Stable với rollback safety  
**QwenPaw:** Post-release patch (v2.3.1.post1) → bug fix incremental  
**NanoBot/ZeroClaw:** No release → continuous integration  

**5.4 Feature differentiation**

| Feature | Leaders | Laggards |
|---------|---------|----------|
| **Realtime voice** | OpenClaw (Talk Mode fix #231811) | Hermes (chưa có signal) |
| **Multi-agent** | ZeroClaw (live model switch #13258) | NanoBot (async job #7605 draft) |
| **Skills/MCP** | Hermes (catalog Turkish plugins), ZeroClaw (OAuth #13714) | OpenClaw (native runtime #217590 blocked) |
| **Desktop** | Hermes (redesign), OpenClaw (iOS crash #232865) | NanoBot (component gallery #7583) |
| **Search** | OpenClaw (regression #233131), NanoBot (inline image #6833) | — |

---

## 6. Mức độ trưởng thành cộng đồng

**Tier S - Production community (Hermes, OpenClaw):**
- Multi-stakeholder: dev, power user, enterprise
- Issue quality: repro steps, logs, PR links
- Governance: tracker issue (#163051), roadmap signal (#204970 diamond lobster priority)
- Pain-driven: search quality (#233131), data loss (#176571)

**Tier A - Developer community (QwenPaw):**
- First-time contributor welcome (#9495, #9491)
- Fast response: markdown bug report → fix → merge 24h
- Edge-case reporting (#9496 ReMe compaction)

**Tier B - Internal team (NanoBot, ZeroClaw):**
- 0 external comment
- Fast merge (NanoBot 20 PR/day)
- Tech-driven (Svelte 5, live-config)

**Tier C - Niche/stalled (PicoClaw, NanoClaw, IronClaw):**
- Low activity (1-2 issue)
- Architectural bugs unfixed (hook manager, media store)
- No community signal

**Tier F - Abandoned (NullClaw):**
- 0 hoạt động

**Maturity indicator:**
- **Issue template use**: Hermes/OpenClaw có, others không
- **Stale bot**: OpenClaw aggressive, Hermes moderate
- **External PR**: QwenPaw 4 first-time contributor, NanoBot 0
- **Documentation**: Hermes/OpenClaw reference trong issue, others implicit

---

## 7. Tín hiệu xu hướng

**7.1 Consolidation phase (2026 Q4):**
- Mature project slow down feature, focus stability
- Hermes Desktop redesign → 20+ regression
- OpenClaw rollback-safe release → production trust
- Pattern: growth pain → cleanup sprint

**7.2 Performance becomes differentiator:**
- Database: OpenClaw 47.8s replay (#233136), Hermes compression (#176571)
- Rendering: NanoBot streaming lag (#7610), Hermes markdown (#175122)
- Memory: OpenClaw CPU 6.76% (#233109), NanoBot quadratic token (#7587)

Prediction: project không fix này die khi scale. User tolerance giảm.

**7.3 Multi-agent coordination emerging:**
- ZeroClaw live model switch (#13258) → foundation cho agent handoff
- NanoBot async job control (#7605) → concurrent agent
- PicoClaw multi-agent collaboration (#423) → closed nhưng direction right

Prediction: 2027 Q1 see production multi-agent pattern. Single-agent ceiling hit.

**7.4 OAuth/provider fragility:**
- IronClaw Anthropic block (#8183) → 1 API change kill project
- ZeroClaw MCP OAuth (#13714) → container-friendly auth
- Hermes vendor prefix (#176360) → routing break

Prediction: provider dependency risk increase. Fallback/rotation table stakes.

**7.5 Platform parity challenge:**
- Windows: Hermes file encoding (#174736), OpenClaw 153622ms (#208720)
- Linux: Hermes SIGILL (#174125), OpenClaw memory setting (#232646)
- Mobile: OpenClaw iOS crash (#232865)

Prediction: cross-platform testing automation hoặc platform specialization. Universal agent hard.

**7.6 Security hardening mandatory:**
- Hermes subagent sandbox (#115515)
- NanoBot autosave race (#7612 P0)
- NanoClaw package injection (#4760)

Prediction: privilege separation, input validation standard. Monolithic agent security nightmare.

**7.7 Community-driven vs internal-driven split:**
- Community-driven (Hermes, OpenClaw): slow, stable, nhiều feedback loop
- Internal-driven (NanoBot, ZeroClaw): fast, breaking change OK, tech-first

Prediction: community-driven win long-term enterprise. Internal-driven win innovation speed. Ecosystem need both.

**7.8 Search quality regression pattern:**
- OpenClaw #233131: natural-language query ranking drop 2026.9.9 → 2026.12.21
- Signal: scale change search algorithm → user corpus break

Prediction: semantic search optimization = competitive moat. Retrieval quality ceiling cho agent performance.

**7.9 Realtime voice maturity gap:**
- OpenClaw Talk Mode stable (#231811 fix)
- Hermes không có voice signal
- OpenClaw/Google transcript issues (#204933, #206188)

Prediction: voice = next UI battleground. Text-only agent lose accessibility market.

**7.10 Tech debt accumulation crisis:**
- Hermes Desktop redesign regression cluster
- OpenClaw cold storage search 3-way block (#204970)
- NanoBot Svelte 5 rewrite (-312K +60K lines)

Prediction: mature project face rewrite-or-die decision 2027. Incremental patch insufficient.

---

## Kết luận chiến lược

**Hermes Agent position:** Top-tier production project, community leader, desktop-first differentiation. Risk: UX debt spike, data integrity issues. Opportunity: security hardening early, voice mode gap.

**Ecosystem health:** Healthy bifurcation mature/experimental. Consolidation phase = natural selection. Survivors: performance-optimized, multi-agent-ready, provider-resilient, security-hardened.

**2027 prediction:** 3-5 project survive. Winner profile: sub-second response, multi-agent native, voice parity, cross-platform stable, community governance.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw 2026-12-26

## 1. Tóm tắt hôm nay

Release v2026.12.21 và beta v2026.12.24-beta.1 ra mắt với tính năng rollback upgrade an toàn. Team đẩy mạnh sửa lỗi performance (Linux memory check burn CPU, chat history replay 255k rows). 233 issues/PRs tổng, 50 issue hiển thị, 30 PR — focus chính: ổn định trải nghiệm, giảm chi phí token, sửa Talk Mode message loss.

## 2. Releases

### v2026.12.21 (stable, 2026-12-25)
3,361 commit · 1,894 PR · 157 contributor

### v2026.12.24-beta.1 (2026-12-25)

**Highlights:**
- **Rollback an toàn**: upgrade fail giờ rollback giữ chat + `HEARTBEAT.md` (#230670, #214099)
- **Chat message integrity**: gửi đủ answer sau partial send, include revised files, fix missing-reply khi tool đã deliver (#231811, #231728, #195909)
- **Talk Mode ổn định**: message gửi/automation chạy trong Talk không bị mất (#231811)

**Ý nghĩa**: rollback safe là release-blocker fix — giảm rủi ro update. Message integrity fix giải quyết data loss trong production. Beta channel test trước khi vào stable.

## 3. Tiến độ dự án

### PRs quan trọng mở

**Performance:**
- #233136: Code Mode replay fix — 255k–261k row reads chậm 47.8s (#185301 related)
- #233120: chat responsiveness sau Code Mode save lớn (#228008, #232503 related)
- #233109: giảm Linux CPU khi command trong memory budget — 6.76% CPU vào `smaps_account` (#206082, #230008)

**UX/Message delivery:**
- #233050: `openclaw agent` giữ turn active khi agent đợi background command (#232947)
- #232239 + #232238: Talk speech hiện dưới text answer, giữ message during interruption (#231375 related)
- #233142: answer trước, summarize sau — xóa delay phút trong long chat (10x Win Hunt)

**Data integrity:**
- #233080: Codex thread replacement giữ connected app (#159186 related)
- #232774: doctor restore missing Linux memory setting (`MALLOC_ARENA_MAX=2`) (#232646)

### Trends
Team giải quyết technical debt từ scale production: database reads chậm, CPU waste, message loss corner cases. Focus: giảm latency, tăng reliability, giữ trải nghiệm smooth. Memory management + process lifecycle bugs là mục tiêu lớn.

## 4. Điểm nổi bật cộng đồng

**Top issues theo bình luận:**

1. **#204970** (12 bình luận, 🦞 diamond lobster): sessions search không reach cold transcripts — blocked 3 cách (#204970). Impact: search quality production.

2. **#205501** (9 bình luận, 🦞): deep_research swallow search/model error, show generic gap message (#205501). Debug nightmare.

3. **#205487** (8 bình luận, 🦞): claude-cli agent không pass `--thinking-display`, Opus 5.5 thinking empty dù `/reasoning on` (#205487). Linked PR mở.

4. **#233131** (3 bình luận mới, 🦀 challenger crab): **regression alert** — memory search ranking giảm cho natural-language query sau 2026.9.9. 20-query fixed set, top-result hit giảm. Serious degradation.

**Community pain points:**
- Search quality regression (#233131) — user có note corpus 1,718 file, search answer rớt khỏi top.
- Realtime voice bugs (#204933 OpenAI gateway-relay, #206188 Google realtime) — transcript không xuất hiện conversation.
- CLI live session hard-coded memory limit ignore swap (#208245).

## 5. Ổn định & Bugs

### Critical/High-impact mở

**P1:**
- #217590: tool policy block 1 native tool → reject entire turn. Coding profile break Antigravity, Copilot, Kilo Code, Grok Build. Security + provider impact.
- #232865: iOS app crash loop voice mode cho đến restart iPhone.

**P2 regressions:**
- #233131: memory search ranking regressed (2026.9.9 → 2026.11.10 → 2026.12.21 vẫn còn).
- #208720: Windows chat preparation minutes (153622ms `stream-ready`, 161429ms `model-dispatch`).

**Data loss risks:**
- #211962 (CLOSED): cron job removed hand request scope tới queued job → headless script fail.
- #232101: CLI reply failure retry immediate no backoff → page user ~4.5s.

### Stale issues cần attention

Nhiều P2 labeled `stale` nhưng vẫn valid:
- #204933 (OpenAI Talk transcripts), #207443 (memory deep phase blocked), #206625 (dreaming consolidation key/candidateKey mismatch silent degradation).

## 6. Yêu cầu tính năng

**High-value requests:**

1. **#213549** (3 bình luận, 🦞 diamond lobster): opt-in retry same-model khác sign-in khi CLI hit usage limit — trước khi model fallback. Auth-provider rotation smooth.

2. **#203354** (3 bình luận, 🦞): Goal với budget token stop scheduling work sớm, giữ token cho partial handoff status. Better resource management.

3. **#206057** (3 bình luận, 🌊 off-meta): global keyboard shortcut start/stop Talk Mode macOS (như Quick Chat).

4. **#205653** (3 bình luận, 🌊): Nodecode (Cyber v1) làm official provider — abliterated DeepSeek V4.1 Flash cho security work.

5. **#208379** (3 bình luận, 🌊): bind `update cleanup --keep-last <N>` vào approved manifest — safe bulk removal.

**Pattern:** feature request focus productivity (shortcuts, automation) + cost management (usage limit rotation, token budgeting).

## 7. Phản hồi người dùng

### Positive signals từ releases
- Rollback safety (#230670) giải quyết trust issue với updates — user yên tâm upgrade hơn.
- Talk Mode message integrity fix (#231811) xóa production pain point.

### Frustrations

**Performance:**
- Windows user report chat preparation minutes (#208720) — unusable trên device chậm.
- Database reads 47.8s cho Code Mode (#233120, #233136) — team Gateway busy chờ chậm.

**Search quality:**
- #233131 regression — user có 1,718-note corpus, natural-language query không tìm đúng. Broken workflow.

**Realtime voice:**
- OpenAI relay (#204933) + Google (#206188) transcript issues — voice agent không complete request.
- iOS crash loop (#232865) — reboot-to-fix không acceptable.

### Documentation gaps
- #228532: proxy setting persist sau detached daemon — user không biết revoke không apply.

## 8. Backlog & Roadmap

### Từ PRs/issues recent

**Immediate (beta → stable):**
- Performance fixes (#233109, #233120, #233136) — Linux CPU, database reads.
- Talk Mode stability (#232239, #232238) — message delivery + tool call UX.
- Memory search regression (#233131) — restore pre-2026.9.9 ranking.

**Short-term (backlog priority):**
- Native runtime tool policy fix (#217590) — P1 blocker cho acpx providers.
- iOS voice crash (#232865) — P1 mobile.
- Cold storage search (#204970) — 3-way block technical debt.

**Mid-term (feature roadmap signals):**
- Auth-profile rotation improvements (#213549, #206332) — better usage limit handling.
- Goal budget management (#203354) — resource optimization.
- Mobile parity (global shortcuts #206057, iOS stability).

**Long-term (architectural):**
- Control UI simplification (#204819, #204812, #204795, #204791) — reduce lifecycle complexity.
- Test infrastructure (#204374 CI timings, #203632 Node24 timing failures).

### Blockers
- #233131 regression chưa root cause — block search quality recovery.
- #217590 tool policy bug block 4 official providers.
- iOS crash (#232865) needs-info — reproduction blocker.

---

**Tổng quan:** OpenClaw đẩy mạnh ổn định production sau growth phase. Release v2026.12.21 + beta v2026.12.24-beta.1 focus rollback safety + message integrity. Team attack performance bottlenecks (CPU, database), voice mode reliability, search regression. Community phản ánh: Windows/iOS stability issues, search quality drop, realtime voice bugs. Roadmap ưu tiên: performance, native runtime fixes, mobile parity. Scale pains đang được resolve — typical mature project cleanup.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot - 2026-12-26

## 📊 Tóm tắt hôm nay

Không có release mới. Dự án merge 20 PR trong ngày, tập trung vào tối ưu WebUI (hiệu suất streaming, typography, WCAG), sửa lỗi agent (tool call ID trùng, subagent result), và cải thiện CI/CD. 6 issue mới/cập nhật, chủ yếu về trigger UX và caching inline images.

---

## 🚀 Releases

Không có.

---

## 🔧 Tiến độ dự án

### WebUI & Performance

**#7610** [MERGED]: Fix streaming lag khi có 200+ message units. Vấn đề: relational selector CSS trigger toàn bộ subtree recalc mỗi khi thêm 1 span. Giải pháp: tách application state, localize streaming update. Chromium trace xác định bottleneck.

**#7615** [OPEN]: Refine light glass theme, LCD dark palette, typography, margin, WCAG contrast. Kèm Before/After 2× screenshots cho từng thay đổi. Unified `--page-gutter` 12px/16px, fix desktop text lệch phải +24px so với input.

**#7603** [MERGED]: Typography hierarchy cleanup - heading gap từ 16px hai bên → 36px trên + 9.6px dưới. Desktop prose wrap sớm 88px để tránh từ đơn lẻ cuối dòng.

**#7607** [OPEN]: Rebuild WebUI hoàn toàn với Svelte 5. Xóa `webui/` (-312K lines), thêm `app/` (+60K lines). Python gateway/TUI/client packages giữ nguyên. Breaking change lớn.

### Agent & Tool

**#7594** [MERGED]: Fix tool call ID trùng giữa các round. Trước: model reuse ID → result đầu mask result sau, chỉ 1 kết quả lên model. Giờ: track outstanding calls theo message order, ID eligible lại khi call complete.

**#7595** [MERGED]: Flag incomplete subagent result khi wait sync. Trước: parent nhận text giống nhau dù child finish normal hay hết tool iteration. Giờ: prefix result với incomplete status.

**#7605** [OPEN]: In-thread async job control + resumable ask_user cards. Thay thế #7508. Single-stream concurrent job control, live turn handover không cancel, Q&A in-place, 4-part 3-second decision card qua WebUI/slash command.

**#7508** [CLOSED]: Named agent delegation (superseded by #7605). Cho phép delegate work sang named agent với instruction/project/preset/memory riêng.

### Provider & API

**#7611** [MERGED]: Fix DeepSeek Responses stream - keep usage khi `response.failed`. Trước: event này drop usage. `response.completed`/`incomplete`/non-streamed giữ được. Giờ: giữ usage cho failed stream.

**#7602** [MERGED]: Preserve transient server error trong Responses stream. Codex fail trước khi trả answer khi HTTP 200 stream báo `server_error` với message "busy". Giờ: carry server code + retry signal trên exception thay vì drop.

**#3057** [MERGED]: Trim large prompt tránh Copilot gateway 400 Bad Request. Gateway reject body >~1MB. Chat 248 message/1.38MB vượt limit dù token-based context window còn. Giờ: trim prompt fit body limit.

### Trigger & Automation

**#7608** [MERGED]: Fix local trigger silent mode. Model không có cách thống nhất nói "nothing changed". Empty reply recorded `empty_final_response`, WebUI offer Continue dù check đã xong. Giờ: trigger có thể stay silent khi yêu cầu.

**#7597** [OPEN, good first issue]: Pause trigger với queued message → hiện "Needs attention" thay vì "Paused". Gateway skip message đúng nhưng Automation menu báo sai.

**#7579** [OPEN, good first issue]: Local trigger báo model failure khi check thành công nên silent. Check finish + save checkpoint `pending=false` nhưng WebUI show "No final reply" + offer Continue.

### Desktop & CI/CD

**#7614** [OPEN]: Build test installer cho macOS/Windows/Linux trong 1 run. Actions → Build desktop candidates → chọn branch + beta/stable/both. Build gateway/WebUI 1 lần, mỗi native platform riêng.

**#7588** [MERGED]: macOS installer thêm paw trail guide drag nanobot vào Applications. Trước: 2 icon trên nền trắng. Giờ: paw print path chỉ đường.

**#7583** [MERGED]: Redesign component gallery, prune stale preview, thêm daily Pages deploy. Gallery cũ: flat sidebar, preview lỗi thời (flat checkmark Agent activity). Giờ: organized, live preview.

**#7598** [MERGED]: Fix CI skip test khi import changed test helper. PR thay shared helper + 1 caller có thể skip caller khác dù import break. Giờ: follow reverse import qua test file.

**#7546** [MERGED]: Stabilize WebUI test - stop button hover + non-ASCII header check. Test fail trước khi check behavior. Giờ: wait exact idle color sau hover, dùng non-ASCII credential fit HTTP header.

### Config & Security

**#7612** [OPEN, priority p0, security]: Prevent stale autosave trong untouched settings editor. Edit image limit khi Settings refresh có thể silent restore old search timeout/local service access. 1 edit giữ toàn bộ capability form trên cached snapshot. Autosave treat diff trong form chưa touch = user change.

**#4583** [MERGED]: Guard tool-key migration against null section. `dict.get(key, default)` chỉ return default khi key absent. Key present với value `None` → crash migration. Giờ: check `is None`.

**#7593** [MERGED]: Stop held recording on release sau offline. Composer offline khi press-and-hold recording → release button giữ mic live đến manual stop/limit. Disable button clear active hold flag → release handler ignore. Giờ: cancel pending hold timer, active recording không bị drop.

**#7584** [MERGED]: Fix exec block PowerShell Format-Table. Restricted mode reject `Get-ChildItem | Format-Table Name`. Built-in `format` deny pattern match disk `format` command nhưng cũng match `Format-Table`/List/Wide/Custom/Hex. Giờ: pattern chỉ match disk format.

### Memory & Performance

**#7587** [MERGED]: Fix quadratic token recount khi compact oversized chat. Pick archive cut merged + tokenized toàn bộ prefix lại cho mỗi rejected candidate → cost = candidates × transcript. #7578: 1 worker thread 100% trong 25+ phút. Giờ: count transcript 1 lần, track running total thêm message.

### Channels

**#7600** [MERGED]: Clean WebUI request khi listener exit trước shutdown. WebUI operation survive disconnected client cho reconnect reuse. Listener exit trước shutdown → channel mistake empty connection list = completed stop, để operation + delivery task chạy. Giờ: dùng stop event phân biệt clean stop vs listener exit.

**#7599** [MERGED]: Fix MCP register tool từ cancelled discovery. SDK cancel discovery khi list prompt/resource → tool search vẫn offer tool từ failed server. Call dùng closed session. Giờ: collect capability locally, register sau khi discovery complete.

**#7601** [MERGED]: Report Mattermost bot ID error = failed start. Invalid token → channel trông stopped normal. Sau log bot ID failure + close HTTP client, propagate exception để manager báo failed start.

---

## 🌟 Điểm nổi bật cộng đồng

**#6833** [enhancement, p1]: Yêu cầu toggle/format selection/caching cho inline image processing. User frustrated với multi-turn/agentic conversation có inline image. `_inline_images` và `_prepare_copies` thiếu user config + caching → CPU bottleneck cục bộ nghiêm trọng. 5 comment, tạo từ 2026-11-29.

**#7609** [feature]: Proposal completion sound selectable + custom upload. Completion sound hiện tại: single fixed chime. Đề xuất: 9 built-in sound + preview, tùy chọn upload MP3/M4A/WAV/OGG trong Settings → Notifications. 0 comment, vừa tạo ngày 25.

---

## 🐛 Ổn định & Bugs

### Critical

**#7612** [p0, security, OPEN]: Stale autosave có thể silent restore cài đặt cũ (search timeout, local service access) khi edit field khác. Race condition giữa edit + Settings refresh.

### High Priority

**#7594** [p2, MERGED]: Tool call ID trùng → mất result sau.

**#7595** [p2, MERGED]: Subagent incomplete result không flag khi sync wait.

**#7608** [p2, MERGED]: Local trigger không thể silent khi model không reply.

### Good First Issue

**#7597** [OPEN]: Pause trigger với queued message hiện "Needs attention" thay vì "Paused".

**#7579** [OPEN]: Local trigger báo model failure khi check silent thành công.

---

## 💡 Yêu cầu tính năng

**#6833** [p1]: Inline image processing toggle + format selection + caching. User cần control CPU-intensive operation khi handle multi-turn conversation với ảnh.

**#7609**: Completion sound selectable + custom upload. Cho phép user pick sound phù hợp thay vì fixed chime.

**#7615** [p2, OPEN]: WebUI theme refinement - light glass, LCD dark, typography, margin, WCAG contrast. UI polish + accessibility improvement.

**#7607** [p2, OPEN]: Svelte 5 rebuild - modern tech stack, giảm 80% code size (312K → 60K), breaking change lớn.

**#7605** [p2, OPEN]: In-thread async job control + resumable ask_user. Cho phép concurrent async job, live turn handover, Q&A in-place.

---

## 💬 Phản hồi người dùng

Issue #6833: User frustrated với inline image CPU bottleneck trong multi-turn conversation. Thiếu caching + user control. 5 comment discussion từ 2026-11-29 → chưa resolved.

Issue #7597, #7579: Local trigger UX confusing - pause state hiện sai, silent check báo error. Good first issue tag → invite community contribution.

Issue #7609: User muốn personalize completion sound. 0 comment → vừa raise, chưa có feedback.

---

## 📋 Backlog & Roadmap

Không có roadmap public rõ ràng trong data. Dựa vào open PR + issue:

**High Priority**:
- Svelte 5 migration (#7607) - breaking change lớn, giảm codebase 80%
- Inline image caching (#6833) - p1, performance critical
- Security fix stale autosave (#7612) - p0
- Async job control (#7605) - p2, UX improvement

**Good First Issue**:
- Trigger UX bugs (#7597, #7579) - invite community contribution

**Nice to Have**:
- Completion sound customization (#7609)
- WebUI theme refinement (#7615)

Trend: Focus vào performance (streaming, memory compaction), security (autosave race, auth migration), UX polish (typography, trigger feedback), và tech modernization (Svelte 5).

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo ZeroClaw - 2026-12-26

## 1. Tóm tắt hôm nay

Không có release mới. 30 PR mở trong 24h, tập trung vào bugfix nhỏ (token usage, Bluesky threads, iMessage tapbacks, Slack code fences) và sửa OAuth/MCP remote sign-in. Issue #13258 về live model switching đã merge, bây giờ PRs downstream đang tích hợp vào multi-agent context (cost enforcement, Telegram rotation, provider profile edits).

## 2. Releases

Không có release nào.

## 3. Tiến độ dự án

**Core V4 live-config work (chuỗi #13258):**
- #13336 merged (switch model giữa turns không restart daemon)
- Downstream PRs stacked: #13349 (provider profile edits), #13347 (refresh prompt/tool limits), #13400 (Telegram token rotation), #13429 (listener lifecycle), #13387 (bounded V4 file updates), #13357 (pin policy to dispatch revision)
- Risk: high, nhiều refactor runtime/gateway

**Goal mode (proposal 4-5/12):**
- #11881: accounted Goal execution lifecycle
- #11882: supervise epochs + deferred controls
- Chưa merge, còn trong draft/review

**MCP OAuth (#13714):**
- Thêm pasted-URL fallback cho container/remote environments
- CLI: `zeroclaw mcp signin|status|signout`
- Size XL, chạm docs/core/tool/cli

**Bugfixes (20+ PRs nhỏ):**
- OpenAI/OpenRouter reasoning_tokens không lưu (#13710, #13711)
- Bluesky thread root mất khi reply (#13713)
- iMessage tapback rows làm nhiễu poll (#13703)
- Reddit reply target nhầm parent (#13702)
- Slack code fences bị cắt qua section blocks (#13707)
- Email Date offset bị drop (#13709)
- http_request response headers print sai (#13704)
- a2a_send/llm_task params validation (#13701)
- Piper TTS API sai spec (#13532)
- WebUI `chat_template_kwargs` lưu string thay vì object (#13706)
- Workspace files không reload sau `/new` (#13705)
- cost.enforcement.mode bị bỏ qua (#12500, risk:high)

**OAuth/security:**
- #9420: Anthropic stored OAuth profiles (risk:high, stacked)

**Session history (#13084):**
- Durable history across CLI/RPC/ACP/gateway (size XL, risk:high)
- Chưa merge, nhiều conflicts

## 4. Điểm nổi bật cộng đồng

- #13258: 2 comments, feature request hot về live model switching → đã merge
- Phần lớn PRs mới không có comments (undefined), đẩy nhanh

## 5. Ổn định & Bugs

**Token accounting:**
- OpenAI/OpenRouter reasoning_tokens mất → 2 PRs sửa (#13710, #13711)
- Cost enforcement mode bị ignore → #12500 fix (risk:high)

**Channel bugs:**
- Bluesky thread root (#13713)
- iMessage tapbacks (#13703)
- Reddit parent_id (#13702)
- Slack code fences (#13707)
- Email timezone (#13709)

**Tool/config:**
- http_request headers (#13704)
- a2a_send/llm_task type validation (#13701)
- Piper TTS API (#13532)
- chat_template_kwargs serialization (#13706)
- Workspace reload (#13705)

**High-risk fixes stacked:**
- cost.enforcement.mode (#12500)
- provider profile edits (#13349)
- Telegram token rotation (#13400)
- policy pinning (#13357)
- session history (#13084)
- ACP plan persistence (#11572)

## 6. Yêu cầu tính năng

- **MCP OAuth remote (#13714):** pasted-URL fallback cho containers
- **Unified usage popover (#13693):** UI cho active route usage (không chỉ Codex)
- **Goal mode (proposal 4-5/12):** lifecycle + epoch supervision (#11881, #11882)
- **Session history (#13084):** durable context across entrances

## 7. Phản hồi người dùng

Ít interaction trực tiếp. PRs đẩy nhanh với undefined comments → maintainer-driven development. Issue #13258 có 2 comments → merged nhanh.

## 8. Backlog & Roadmap

**Stacked PRs chờ merge:**
- V4 live-config chain (6 PRs: #13349, #13347, #13400, #13429, #13387, #13357)
- Goal mode proposal 4-5/12 (#11881, #11882)
- Session history (#13084)
- Anthropic OAuth (#9420)

**Hướng:**
- Multi-agent context stability (live model/provider changes)
- Goal mode progression
- OAuth/security hardening
- Durable session state

Chưa có roadmap công khai.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 2026-12-26

## 1. Tóm tắt hôm nay

Không có phát hành mới. Hoạt động tập trung vào cập nhật hai issue về lỗi hệ thống: hook manager xử lý sai khi interceptor lỗi, và media store bị thay thế mỗi lần reload gây rò rỉ tài nguyên. PR #423 về multi-agent collaboration đã đóng sau 10 tháng WIP.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**PR đóng:**
- #423 (đóng 2026-12-25): Multi-agent collaboration framework với shared context pool, agent handoff, discovery tools. Đóng sau 10 tháng WIP mà không merge - có thể bị từ chối hoặc tác giả bỏ dở.

**Issues đang mở:**
- Hai bug nghiêm trọng về infrastructure đang được theo dõi
- Cả hai đều có cập nhật trong 24h qua (2026-12-25) nhưng chưa có fix

Xu hướng: Dự án đang xử lý các lỗi nền tảng thay vì phát triển tính năng mới.

## 4. Điểm nổi bật cộng đồng

Không có. Cả hai issue chỉ có 2-3 bình luận, không có reaction. Mức độ tương tác thấp cho thấy:
- Cộng đồng nhỏ
- Hoặc các bug này chỉ ảnh hưởng người dùng nâng cao

## 5. Ổn định & Bugs

### 🔴 #3495: Hook manager fails open khi interceptor lỗi

**Vấn đề:** `HookManager.BeforeTool` trả về `HookActionContinue` (cho phép tool chạy) khi interceptor timeout hoặc lỗi. Interceptor khỏe mạnh trả về `HookActionDenyTool` thì chặn được.

**Tác động:** Fail-open = bỏ qua bảo mật/kiểm soát khi interceptor chết. Rất nguy hiểm nếu interceptor dùng để enforce security policy.

**Trạng thái:** Issue có label `[stale]` nhưng vẫn được cập nhật 2026-12-25. Chưa có patch.

### 🔴 #3499: Media store bị thay thế mỗi lần reload

**Vấn đề:** 
- `gateway.go` tạo `FileMediaStore` mới ở startup (:445) và reload (:693)
- Channels, agent, media jobs giữ reference cũ
- Sau reload: refs publish vào store cũ (không còn được quét), file mồ côi trên disk

**Tác động:** Rò rỉ bộ nhớ và disk space. Dữ liệu media thất lạc.

**Trạng thái:** Cập nhật 2026-12-25, chưa fix.

Cả hai đều là architectural bugs - cần sửa thiết kế, không phải quick patch.

## 6. Yêu cầu tính năng

Không có feature request mới trong 24h.

PR #423 (đã đóng) đề xuất multi-agent collaboration với:
- Blackboard pattern cho shared context
- Agent handoff mechanism
- Discovery tools

Nhưng bị đóng mà không merge - không rõ lý do (conflict với roadmap? code quality? bỏ dở?).

## 7. Phản hồi người dùng

Không có. Issues được báo cáo bởi các contributor có vẻ nội bộ (@Tardfyou, @LeonardoDiasRR), không có phản hồi từ end users.

## 8. Backlog & Roadmap

Không có thông tin roadmap public trong data.

Dựa vào issues: ưu tiên sửa hai bug infrastructure trước khi tiếp tục feature development. Media store và hook manager là core components - phải ổn định trước.

---

**Nhận xét tổng quan:** Dự án đang ở giai đoạn ổn định hóa. Hai bug nghiêm trọng về resource management và error handling cần giải quyết gấp. Mức độ hoạt động cộng đồng thấp - có thể là dự án nhỏ/nội bộ hoặc đang trong giai đoạn development chậm.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 2026-12-26

## 1. Tóm tắt hôm nay

12 PR mới hoặc cập nhật, 1 issue bảo mật. Tập trung chính: sửa lỗi delivery system (clock rollback, rate limiting, disconnect handling), cải thiện channel stability (WhatsApp, Signal), và tăng cường security (package validation). Không có release.

## 2. Releases

Không có release trong 24h qua.

## 3. Tiến độ dự án

**Delivery system đang được gia cố mạnh:**
- **#4764** (mới): delivery loop bị pause khi system clock set back → fix bằng cách track elapsed time thay vì wall clock
- **#4227** (cập nhật): rate-limited/transient send bị drop sau 3 lần thử → thêm exponential backoff, không count transient fail
- **#3703** (cập nhật): adapter disconnected vẫn waste 3 attempts → check `isConnected()` trước khi deliver

**Channel adapter stability:**
- **#4763** (mới): channel adapter fail im lặng, host vẫn chạy thiếu channel → fail startup để service manager restart
- **#4762** (mới): thêm `/webhook/health` endpoint cho monitoring: delivery backlog age, count, channel connection status
- **#4533** (cập nhật): WhatsApp link confirm sớm trước khi credentials write xong → đợi credentials verify trước
- **#4544** (cập nhật): Signal attachments dùng host path, container không mount được → inline attachments thành base64

**Security hardening:**
- **#4760** (mới) + **#4759** (issue): `config add-package` không validate apt/npm package names → enforce `APT_RE`/`NPM_RE` allowlist, isolate docker build context
- **#4553** (cập nhật): AnyDoc 0.1.6 dùng `zip` crate có CVE critical → bump lên 0.2.5

**Core fixes:**
- **#4576** (cập nhật): concurrent arrivals reorder context do backfill/wake-context chạy trước session write → serialize trong write turn
- **#4534** (cập nhật): `ncl` timeout 30s, reply đến sau bị pending mãi → retire abandoned replies
- **#4761** (mới): timezone chỉ chấp nhận canonical names, từ chối link names như `Asia/Istanbul` → chấp nhận tất cả IANA link names, resolve về canonical

## 4. Điểm nổi bật cộng đồng

Không có PR/issue nào có nhiều bình luận. Tất cả đều 0 comment, 0 reactions. Project có vẻ internal hoặc cộng đồng nhỏ, chủ yếu core team contribute.

## 5. Ổn định & Bugs

**Critical bugs được fix:**
- Delivery system bị nhiều race condition và edge case làm mất message (rate limit, disconnect, clock rollback)
- Channel adapters fail quietly → production host chạy thiếu channel mà không biết
- Attachment handling giữa host-container không đồng bộ

**Security vulnerabilities:**
- Package injection qua `config add-package` (allowlist bypass)
- AnyDoc dependency có CVE trong `zip` crate

Hầu hết PRs đều có label `kind/bug` và `PR: Fix`, cho thấy đang trong phase ổn định hóa sau khi thêm features.

## 6. Yêu cầu tính năng

Chỉ có 1 PR `kind/feature`:
- **#4762**: health endpoint cho monitoring delivery backlog và channel status

Phần lớn công việc hiện tại là bug fixes, không có feature request mới trong dataset.

## 7. Phản hồi người dùng

Không có interaction nào từ community (0 comments, 0 reactions trên tất cả issues/PRs). Có thể:
- Project còn rất mới hoặc private
- Core team tự maintain, chưa có external users
- Dataset chưa capture đủ community signals

## 8. Backlog & Roadmap

Dựa vào pattern của PRs:
- **Near-term priority**: hardening delivery system (4+ PRs active về delivery/retry/backoff)
- **Secondary focus**: channel adapter stability và monitoring
- **Ongoing**: security audit (package validation, dependency CVEs)

Nhiều PR cũ (từ tháng 9-11) đang được update trong 24h qua → đang push để merge batch này. Có thể chuẩn bị cho release lớn.

---

**Assessment**: Project đang trong phase "stability sprint". Nhiều bug về message delivery được phát hiện từ production usage, đang được fix systematic. Security cũng được tăng cường. Thiếu community engagement có thể là red flag hoặc do project còn sớm.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# Báo cáo IronClaw - 2026-12-26

## 1. Tóm tắt hôm nay

Không có hoạt động mới. Issue duy nhất (#8183) mở từ 2026-12-25, chưa có phản hồi. Không có PR, release, hay commit nào.

## 2. Releases

Không có.

## 3. Tiến độ dự án

Dự án đóng băng hoàn toàn trong 24h qua. Không có PR nào được merge hay tạo mới.

## 4. Điểm nổi bật cộng đồng

Issue #8183 có 0 bình luận, 0 phản ứng. Không có tương tác nào từ maintainer hay cộng đồng.

## 5. Ổn định & Bugs

**Bug nghiêm trọng chưa xử lý:**

Issue #8183 - Anthropic OAuth bị chặn toàn bộ:
- **Nguyên nhân**: Từ 23/12/2026, Anthropic yêu cầu Agent SDK marker block trong system message đầu tiên khi dùng OAuth token
- **Triệu chứng**: Mọi request trả về HTTP 429 (rate limit giả)
- **Tác động**: Module `anthropic_oauth` không hoạt động được với Claude Pro/Max token
- **Fix đề xuất**: Thêm marker block vào đầu system message

Chưa có thời gian sửa hay phản hồi từ team.

## 6. Yêu cầu tính năng

Không có.

## 7. Phản hồi người dùng

Không có phản hồi mới. Issue #8183 chưa nhận được attention từ maintainer.

## 8. Backlog & Roadmap

Không có thông tin về roadmap. Dựa vào issue #8183:
- **Ưu tiên cao**: Fix OAuth integration với Anthropic API (breaking change từ provider)
- Chưa thấy response time commit từ team

---

**Đánh giá tổng thể**: Dự án trong trạng thái nghỉ lễ. Bug critical chưa được xử lý sau 1 ngày.

</details>

<details>
<summary><strong>Qwen-Paw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# Báo cáo QwenPaw 2026-12-26

## 1. Tóm tắt hôm nay

Release v2.3.1.post1 đánh dấu vòng sửa lỗi post-release, tập trung vào rendering markdown (single `~` xử lý sai là strikethrough, `$` giữa số tiền hiểu nhầm LaTeX). Activity tập trung: sửa Console UI timing bugs (composer clear delay, auto-refresh random), security (shell `-c` wrapper bypass rm guard), cơ sở hạ tầng (ACP sessions không hiện chat list, Windows 11 version detection sai Python 3.11).

## 2. Releases

**v2.3.1.post1** (2026-12-25)
- Fix Console markdown parser: currency amounts `$5 ... $50` không còn render KaTeX (#9484 → #9487, #9488)
- Single tilde `600~1500` không còn strikethrough (#9465 → #9495)
- Composer clear trước khi đợi response headers, Stop button không còn nhầm (#9489 → #9490)
- Bao gồm patches từ 2.3.1: video replica creator, timezone-aware cron deadlines, viewport checks e2e

## 3. Tiến độ dự án

**Merged/Closed PRs:**
- #9487, #9488: Console markdown KaTeX fix (dollar sign math)
- #6429: Xóa `/new` khỏi suggestion panel (redundant với sidebar button)
- #8949: Frontend streaming state không update live → đã đóng (có thể fixed hoặc không repro)
- #9481: Random auto-refresh web UI → đã đóng (người dùng confirm đã mất)

**Active work (open PRs có nhiều scope):**
- #9286 [XXXL]: Unified session messaging/steering across Console, channels, background tasks
- #9444 [XXXL]: Plugin-based web search providers (extend built-in)
- #9425 [XXXL]: Opt-in unified chat với run recovery + per-chat tool isolation
- #9165 [XXXL]: QwenPaw ⇄ Codex switch trong cùng chat session
- #9474 [XL]: Theme tokens (shape, depth, focus) cho plugins

**Bugfix PRs pending merge:**
- #9490: Composer clear sớm (fix #9489 Stop timing)
- #9495: Single tilde strikethrough (fix #9465 numeric ranges)
- #9491: ACP sessions register vào chats.json (fix #9485)
- #9492: Shell `-c` wrapper bypass rm guard + quoted/multiline targets
- #9493: `exempt_file_extensions` pruning inspect ToolCallBlock.input (AgentScope 2.0 format)
- #9482: Windows 11 detection (Python 3.11 `platform.release()` không phân biệt Win10/Win11)
- #8939: `/model` scope to current conversation (channel pinned model recovery)

**Smaller fixes:**
- #9430: Bootstrap pip in uv venv khi thiếu
- #9429: Sort skill pool by name/last_update
- #9486: Thinking controls cho Aliyun catalog models
- #9151: `read_file` total line count trailing newline
- #9149: Re-truncation không skip line cut
- #9433: CLI prune unreferenced tool results offline (closed → có thể rework)

## 4. Điểm nổi bật cộng đồng

**Top issues theo bình luận:**
1. #9377 (5💬): Stale model override bricks conversation → PR #9389 thêm `/model inherit` command
2. #9484 (4💬): Dollar amount KaTeX bug → fixed v2.3.1.post1
3. #9494 (3💬): CronJobState không persist across restarts → pending fix
4. #9481 (3💬): Random auto-refresh → closed (người dùng không còn thấy)
5. #9160 (3💬): Windows version detection → PR #9482

**User pain points:**
- Console markdown parser quá aggressive (tilde, dollar signs)
- Composer timing (clear delay, Stop button nhầm)
- Pinned model không recover khi provider disabled (đặc biệt channels)
- ACP sessions invisible trong chat list

## 5. Ổn định & Bugs

**Critical security:**
- #9492: Shell wrapper bypass (`bash -c "rm -rf /etc"` không detect)
- #5843: `find -delete` bypass file guard (đã merge đầu năm)

**UX bugs trong Console:**
- #9489: Composer clear delay → PR #9490 pending
- #9465: Tilde/dollar markdown render → fixed v2.3.1.post1
- #9485: ACP sessions không hiện list → PR #9491 pending

**Platform:**
- #9160: Windows 11 release detection Python 3.11 → PR #9482 pending
- #9494: Cron state không persist restarts
- #9377: Stale model override bricks chat → PR #9389 `/model inherit`

**Tool/middleware:**
- #9496: ReMe decision compaction never drops evidence (question phrasing)
- #9493: Pruning middleware không inspect ToolCallBlock.input format mới
- #9151, #9149: `read_file` line counting edge cases

## 6. Yêu cầu tính năng

**Merged features:**
- v2.3.1.post1: Video replica + gateway media (creator)
- Timezone-aware cron repeat deadlines

**Pending (open PRs):**
- #9444: Plugin web search providers
- #9425: Unified chat với run recovery
- #9165: QwenPaw/Codex switch trong chat
- #9474: Theme tokens (shape/depth/focus)
- #9429: Skill pool sorting
- #9430: uv venv pip bootstrap
- #9428: Remember Loop mode preference (closed → có thể not merged)

**Proposed (issues không có PR):**
- #9480: MODEL_QUOTA_EXCEEDED error (generic user complaint, không có debug info)

## 7. Phản hồi người dùng

**Positive signals:**
- Markdown bugs (#9484, #9465) được fix nhanh (report → PR → merge trong 24h)
- Multiple contributors first-time (#9495, #9491, #9492, #9493) → community healthy

**Frustration areas:**
- Pinned model recovery trong channels khó (#8725, #9377) → workaround `/model inherit` chưa merge
- ACP server không tích hợp Console đầy đủ (#9485)
- Windows desktop build version detection sai (#9160)
- Cron job state reset mỗi restart (#9494)

**Edge-case reports:**
- #9496: ReMe decision compaction logic không work (technical discussion, không có fix)
- #8949: Streaming state không update (đã đóng, có thể fixed gián tiếp)

## 8. Backlog & Roadmap

**Near-term (PRs pending merge):**
- Security: shell wrapper bypass fix (#9492)
- Console UX: composer timing (#9490), markdown (#9495 nếu chưa merge)
- Platform: Windows 11 detection (#9482)
- Infra: ACP chat registration (#9491)
- Tools: pruning middleware format (#9493), `read_file` line edge cases (#9151, #9149)

**Mid-term (large open PRs):**
- Unified session messaging (#9286)
- Plugin web search (#9444)
- Unified chat opt-in (#9425)
- QwenPaw/Codex switching (#9165)
- Theme tokens (#9474)

**Long-term signals:**
- Plugin ecosystem mở rộng (search providers, theme tokens → foundation cho third-party)
- Multi-agent coordination (QwenPaw/Codex switch, harness work)
- Operational maturity (cron state persistence, ACP integration, Windows desktop quality)

**Gaps:**
- #9494 cron state persistence không có PR
- #9496 ReMe compaction không có fix direction
- #8725 channel model recovery workaround không merge

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*