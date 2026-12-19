# Bản tin Hệ sinh thái Hermes Agent 2026-12-19

> Issues: 172 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-19 02:00 UTC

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

# Báo cáo phân tích Hermes Agent — 2026-12-19

## 1. Tóm tắt hôm nay

v1.0.7 release hôm 18/12 consolidate 148 PRs từ v1.0.6. 172 issues open, 500 PRs. Hot spots: Desktop redesign regressions (#163051), context compression leaks untrusted tool results into summaries (#164041), Windows Store WebSocket drops mỗi 30s (#171300). Active development trên multiplatform stability, mobile i18n gap (#148341), kanban worker crashes after compaction (#172204).

## 2. Releases

### v1.0.7 (18/12/2026)
Patch release. 148 PRs merged. All channels covered: Desktop (macOS/Windows/Linux), MS Store, CLI, Docker, Cloud. Full notes chờ v1.1.0.

### canary.20261218T064609Z
Nightly build same day. Desktop downloads available cho macOS (ARM64), Windows (MSIXBUNDLE).

## 3. Tiến độ dự án

### High-priority merges
- **#172939**: Fix systemd ANSI-C quoted env values decode (#142207). `environment_pairs()` reject env chứa backslash.
- **#172730**: Windows Startup-folder gateway auto-restart after exit 75. Trước đó script chạy once, không restart khi gateway yêu cầu.
- **#172933**: Fix Desktop reader-hold latch on layout-driven scrollTop drops (#171390). Chat viewport freeze during streaming.
- **#172936**: Skip `__init__.py` load cho desktop/dashboard-only plugins (#172932). `cron-bulletin`, `subagent-viewer` không có Python component.

### Key open PRs
- **#166474**: Native video/YouTube/audio/PDF/direct-to-model media + Settings UI. Build on #169673 (GPT-6.3 Astra/Codex audio/video). Full multimodal pipeline.
- **#170945**: CI run stop tại estimated spend threshold. Not hard billing cap, call in progress có thể vượt.
- **#146693**: One malformed MCP tool không crash whole server. `hermes mcp test` name skipped tool + reason. Salvage #101804.
- **#172928**: Agents clean up through Trash trên Linux. Approval prompt, host receipt, no rm fallback.

### Xu hướng
- **Stability**: Windows platform fixes (Store, Startup folder, path handling)
- **UX**: Desktop chat scroll behavior, reader-hold false positives
- **Multimodal**: Video/audio/PDF native support expanding
- **Safety**: Trash/approval workflows, spend thresholds

## 4. Điểm nổi bật cộng đồng

### Top engagement
1. **#163051** (20 comments, 👍4): Desktop redesign tracker. Bugs, UX regressions since #152168. Active triage.
2. **#148341** (15 comments, 👍2): Mobile app no i18n. iOS/Android beta English-only. Desktop/web có 17 ngôn ngữ.
3. **#140222** (14 comments): Cron agent jobs với monitor tạo empty session mỗi tick unchanged. Gate runs after canonical admission.
4. **#49422** (14 comments, 👍9): Enter sends, Shift+Enter newline. User request customize như WeChat/QQ/Feishu.

### User pain points
- **#171300**: Remote-gateway WebSocket dropped mỗi ~30s (client_disconnect 1000). CLI + MS Store builds.
- **#171166**: Mobile "Send Voice Message" (Android) đến như plain file, không STT.
- **#171390**: Desktop chat stops auto-following newest reply. Regression a04d75b4a2, partial fix 4596a3ebbf không đủ.

## 5. Ổn định & Bugs

### Critical (P1)
- **#171390**: Desktop chat viewport freeze. Layout rounding + composer growth trigger reader-hold.
- **#143124**: Elevated `hermes update` walks entire HERMES_HOME (562k files), no progress, no interrupt. Re-enters on every launch if killed.
- **#143502**: Config MCP servers report "not connected" (0.00s) in ACP sessions có editor-supplied MCP servers.
- **#164405**: Gateway restart mid-turn pauses conversations indefinitely (messaging platforms). Unknown_execution fence cost > protection.
- **#172490**: Kanban workers exit 1 on start after 1.0.6. "worker policy must bind before runtime imports" (macOS).

### Medium (P2)
- **#163357**: Prompt cache broken tại 30 min và 60 min, nhưng DeepSeek keep ~90 min. `guaranteed_until` = `estimated_until`, no warm zone.
- **#164041**: Context compression summarize `<untrusted_tool_result>`-wrapped results as raw text. Failure marker lost, wrapper text leaks.
- **#171839**: Open-but-silent provider streams. Hermes wait to 180s stale watchdog trước failover. Connect timeout chỉ guard accept, không guard first byte.
- **#172204**: Kanban workers exit 1 after prepared compaction. `_prepared_compaction_summary` not in `SIDECAR_KEYS`.

### Platform-specific
- **Windows**: #171300 (WebSocket drops), #143124 (ACL walk), #161495 (Store build PATH EPERM git)
- **macOS**: #143657 (launchctl print gui/<uid> returns 125), #172490 (worker policy bind)
- **Safari**: #151619 (long prompts hang, Web Lock names >1024 chars), #155008 (100vh viewport drift browser tab)

## 6. Yêu cầu tính năng

### High demand
- **#148341** (👍2): Mobile i18n. iOS/Android beta cần 17 ngôn ngữ như Desktop/web.
- **#49422** (👍9): Customize Enter/Ctrl+Enter send vs newline. WeChat/QQ pattern.
- **#152136** (👍3): Configurable send shortcut cho Desktop composer. Hiện Enter hardcoded send, Shift+Enter newline, không change được.

### Workflow enhancements
- **#81885** (👍4): Local cross-session messaging (intercom). Discovery + peer inbox cho interactive sessions.
- **#170370** (👍3): Live desktop copilot (voice + real-time screen), Skydive-style. Voice + computer use combined.
- **#168644** (👍1): Desktop unified scheduled-job Inbox across agents với agent filter.
- **#146434**: One user-visible name per agent. Display names everywhere, canonical IDs internal.

### Developer tools
- **#131453**: `hermes sandbox run`. Run untrusted repo/PR code trong throwaway, credential-less container.
- **#149772**: `/refresh` slash command cho prompt-refresh requests. Gateway-native, không cần CLI.
- **#40565**: Option disable auxiliary fallback to main/local model. Fail-closed auxiliary.

## 7. Phản hồi người dùng

### Positive
- Multimodal expansion (#166474): Video/audio/PDF support getting traction.
- Trash workflow (#172928): Linux users appreciate approval + restore receipt vs straight rm.

### Frustrations
- **Mobile gap**: No i18n (#148341), voice message không STT (#171166). Desktop/web đầy đủ, mobile feels incomplete.
- **Desktop UX regressions**: Scroll freeze (#171390), hover-reveal delay (#166647), group chat composer lag (#168079, INP 576ms).
- **Gateway stability**: WebSocket drops (#171300), mid-turn restart pauses (#164405), memory leaks (#83092, #46082).
- **Windows pain**: ACL walk (#143124), Startup folder restart (#172730), Store build PATH EPERM (#161495).

### Documentation requests
- **#170242**: Python library durable sessions that resume from new process. Needs approval idle deadline handling after gateway expires question.

## 8. Backlog & Roadmap

### Near-term (inferred từ PRs in-flight)
1. **Multimodal complete**: #166474 merge brings native video/YouTube/audio/PDF + Settings UI.
2. **Desktop stability**: Scroll freeze (#172933 merged), hover-reveal (#166647), composer lag (#168079).
3. **Windows polish**: Store update wait (#171487), Startup folder restart (#172730), ACL walk fix (#143124).
4. **Mobile parity**: i18n (#148341), voice message STT (#171603, #171166).

### Mid-term (open features)
- **Cross-session messaging** (#81885): Intercom/discovery cho local interactive sessions.
- **Sandbox execution** (#131453): Docker isolation cho untrusted code.
- **Live copilot** (#170370): Voice + screen watch, Skydive-style.
- **Spend controls** (#170945): CI estimated threshold stop (needs billing cap discussion).

### Long-term (tracking issues)
- **Gateway memory leak** (#83092): 16 SQLite FDs + 5 zombie sockets after 19h uptime. Needs repro.
- **Prompt cache optimization** (#163357): DeepSeek keeps 90 min, Hermes breaks tại 30 min. No warm zone.
- **Context compression security** (#164041): Untrusted tool result wrappers leak into summaries.

### Infrastructure
- **Rust rewrite** (#172721): 17-crate pure-Rust rewrite on upstream-tracking branch. Rust 1.100+, Edition 2024.

---

**Assessment**: Active patch cycle (148 PRs → v1.0.7). Focus on platform stability (Windows, macOS, Safari), mobile parity (i18n, STT), Desktop UX regressions. Multimodal pipeline maturing. Gateway stability issues (WebSocket drops, memory leaks, mid-turn restart) cần attention. Community vocal về mobile gap và Desktop scroll freeze.

---

## So sánh hệ sinh thái chéo

# Báo cáo so sánh hệ sinh thái AI Agent — 2026-12-19

## 1. Tổng quan hệ sinh thái

Hệ sinh thái AI agent đang phân hoá rõ. 3 tier:

**Enterprise-ready platforms** (Hermes, OpenClaw): Mature codebase, multiplatform, production focus. 148-500 PRs/release cycle. Bugs về stability (gateway leaks, context compression, Windows platform). Cộng đồng report chi tiết, triage có hệ thống.

**Active mid-tier** (NanoBot, Zeroclaw, NanoClaw): 20-50 PR/week, feature velocity cao. Focus polish WebUI, security hardening, channel expansion. Community nhỏ, maintainer-driven.

**Early/experimental** (PicoClaw, NullClaw, IronClaw, Qwen-Paw): <5 PR/tuần hoặc không active. Bugs về reasoning quality (hallucination, logic inconsistency). Vài dự án như Qwen-Paw có 32 PR nhưng nhiều critical bugs chưa fix → velocity không ảnh hưởng stability.

## 2. Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Activity | Community | Stability |
|-------|--------|-----|----------|----------|-----------|-----------|
| **Hermes Agent** | 172 | 500 | 2 (v1.0.7 + canary) | 🔥🔥🔥 High | 👥👥 Active | ⚠️ Regressions + leaks |
| **OpenClaw** | 134 | 500 | 2 (stable + beta) | 🔥🔥🔥 High | 👥👥 Active | ⚠️ Gateway + memory bugs |
| **NanoBot** | 10 | 23 | 0 | 🔥🔥 Sprint | 👤 Maintainer | ✅ Good |
| **Zeroclaw** | 5 | 50 (30 open) | 0 | 🔥 Medium | 👤 Small | ⚠️ Security gaps + debt |
| **NanoClaw** | 3 | 11 | 0 | 🔥 Medium | 👤 Small | ⚠️ Security critical |
| **NullClaw** | 2 | 1 | 0 | 🧊 Low | 👤 Silent | ⚠️ Reasoning bugs |
| **PicoClaw** | 0 | 1 | 0 | 🧊 Minimal | 👤 None | ❓ Unknown |
| **IronClaw** | 0 | 0 | 0 | 🧊 None | 👤 None | ❓ Unknown |
| **Qwen-Paw** | 22 | 32 | 0 | 🔥 Active | 👤 Small | ❌ Nhiều critical bugs |

## 3. Vị thế Hermes Agent

**Leader trong enterprise segment** với OpenClaw. 2 dự án này:
- Nhiều releases nhất (2 trong 24h)
- Scale lớn nhất (500 PRs consolidated)
- Support đầy đủ platforms (macOS/Windows/Linux/Cloud/Docker/MS Store)
- Gateway architecture mature
- Mobile apps (iOS/Android beta)

**Pain points tương tự OpenClaw:**
- Gateway stability issues (memory leaks, WebSocket drops, mid-turn restart pauses)
- Context compression quality
- Platform regressions (Windows ACL walk, macOS launchctl, Safari viewport)

**Khác biệt:**
- **Hermes**: Desktop redesign regressions (#163051), multimodal expansion (video/audio/PDF #166474)
- **OpenClaw**: Knowledge migration lớn, session creator permission model, cron automation suggestions

**Threat từ below**: NanoBot 23 PR/day sprint báo hiệu fast-mover có thể catch up nếu focus đúng niche.

## 4. Hướng kỹ thuật chung

### Shared patterns

**Security hardening:**
- Hermes: context compression untrusted wrapper leak (#164041), elevated update walk (#143124)
- OpenClaw: shared/private sandbox separation (#215616), ACP agent filter validation
- Zeroclaw: CRLF/ANSI/emoji injection fixes, git injection
- NanoClaw: sender ID spoofing fix (#4709)

→ **Trend**: Threat model evolving. All platforms discover trust boundary bugs sau initial launch.

**Context management:**
- Hermes: prompt cache broken tại 30/60 min (#163357)
- OpenClaw: large-session reads 19-25s delay (#185111)
- Qwen-Paw: auto_memory_search inject 14k chars cho 2-word query (#9361)

→ **Trend**: Context window limits force architecture changes. Timeliness > completeness trade-off.

**Gateway/runtime stability:**
- Hermes: WebSocket drops mỗi 30s (#171300), mid-turn restart pauses (#164405)
- OpenClaw: memory search break sau upgrade (#227602), newly bound ACP unresponsive (#227376)
- Zeroclaw: session state write drop (#12979)

→ **Trend**: Stateful agent coordination hard. Nhiều dự án hit same failure modes (state persistence, connection drops, upgrade migrations).

**Multimodal expansion:**
- Hermes: native video/YouTube/audio/PDF (#166474)
- OpenClaw: iOS Side Chat sheet (#227529)
- NanoBot: browser extension (#218594), plugin gateway (#7444)

→ **Trend**: Text-only agents không đủ. Multimodal + multi-device now standard.

### Tech stack convergence

- **Rust adoption**: Hermes upstream-tracking Rust rewrite (#172721), Zeroclaw nhiều PRs Rust-based
- **SQLite everywhere**: Gateway state, memory, cron schedule → SQL queries trong gateway code common
- **Streaming standardization**: Hermes/OpenClaw/NanoBot đều có streaming bugs → hard problem
- **MCP integration**: Hermes/OpenClaw/Zeroclaw/Qwen-Paw có MCP-related issues → protocol adoption confirmed

## 5. Điểm khác biệt

### Architecture

**Hermes/OpenClaw**: Gateway-first, multiplatform distribution, enterprise focus
**NanoBot**: WebUI-first, desktop app, local-first, nhiều polish UI details
**Zeroclaw/NanoClaw**: Channel-focused (DingTalk/WhatsApp/QQ/Zulip), platform adapter pattern
**Qwen-Paw**: Plugin/skill-heavy, mission mode, nhiều built-in tools

### Community strategy

**Hermes/OpenClaw**: Public issue triage, nhiều comments, maintainers respond trong vài giờ
**NanoBot**: Fast PR merge (23 PRs/day), ít discussion, action-first
**Mid-tier**: Maintainer-driven, ít community input
**Low-tier**: Không có community presence

### Feature priorities

| Dự án | Focus 1 | Focus 2 | Focus 3 |
|-------|---------|---------|---------|
| Hermes | Multimodal | Desktop UX | Windows support |
| OpenClaw | Knowledge migration | ACP permissions | iOS parity |
| NanoBot | WebUI polish | Agent refactor | Plugin system |
| Zeroclaw | Security hardening | Cron scheduler | Channel expansion |
| NanoClaw | Security (sender) | Task threading | Multi-platform ID |
| Qwen-Paw | Memory architecture | Model fallback | Hallucination fix |

## 6. Mức độ trưởng thành cộng đồng

### Hermes Agent: **Mature** ⭐⭐⭐⭐
- 20 comments/issue common (#163051)
- User reports chi tiết (logs, repro steps, platform info)
- Maintainers triage fast, label priorities
- Nhiều platform-specific reporters (Windows/macOS/Safari)

### OpenClaw: **Mature** ⭐⭐⭐⭐
- 32 comments/issue (#185111)
- Technical discussion depth (SQLite query plans, session hosting semantics)
- Users propose solutions, không chỉ report
- Nhiều stale issues → backlog management cần improve

### NanoBot: **Early-growing** ⭐⭐
- Ít comments nhưng high PR velocity
- Sprint mode → feature delivery fast nhưng feedback loop chưa thấy
- Maintainer-centric, chưa có community contributors visible

### Zeroclaw: **Small maintainer team** ⭐⭐
- Issues/PRs không có comments
- 30+ PR mở → review bandwidth issue
- Technical debt tích lũy (nhiều PRs `risk:high` pending)

### NanoClaw: **Early** ⭐
- 0 reactions/comments trên items mới
- Contributor team nhỏ, không có external users visible

### Low-tier (NullClaw/PicoClaw/IronClaw/Qwen-Paw): **Pre-community** ⭐
- Không có interaction
- User reports không có follow-up
- Maintainers không respond hoặc respond rất chậm

## 7. Tín hiệu xu hướng

### Short-term (Q1 2027)

**Desktop app wars**: NanoBot sprint suggests desktop-first approach gaining traction. Hermes/OpenClaw multiplatform → all platforms need native UX.

**Security baseline rising**: 4/9 dự án có security PRs trong 24h. Trust boundaries (sandbox, sender validation, context leaks) now standard concern.

**Context compression arms race**: Hermes prompt cache breaks, OpenClaw large-session slowness, Qwen-Paw auto-recall flood → ai nào solve context efficiency wins.

**Gateway stability crisis**: 3 major platforms (Hermes/OpenClaw/Zeroclaw) có gateway bugs → architectural pattern cần rethink hoặc tooling mature.

### Mid-term (2027)

**Consolidation coming**: 9 dự án nhưng chỉ 2-3 có real traction. Low-tier projects sẽ:
- Merge vào larger platforms
- Die quietly (IronClaw already looks dead)
- Find niche (vertical-specific agents)

**Multimodal standard**: Hermes video/audio, OpenClaw iOS features → text-only agents niche. Voice + screen watching next frontier.

**Local inference maturity**: llama.cpp GPU controls (#8649), Qwen-Paw local model UX → privacy-focused users demand on-device.

**Enterprise-ready bar raises**: Knowledge migration (OpenClaw), audit trails, compliance features become table stakes. Hobby projects không compete.

### Wildcard risks

**Provider concentration**: Many platforms depend OpenAI/Anthropic/Google. Provider outage = platform outage. Local model fallback critical.

**Token economics shift**: Prompt cache failures, context read latency → current architecture assume cheap/fast LLM calls. Economics change → redesign needed.

**Security incident**: Nhiều trust boundary bugs discovered daily. First major exploit (data leak, privilege escalation) sẽ force industry rethink.

---

## Kết luận

**Hermes Agent vị trí strong** trong enterprise segment. OpenClaw là competitor duy nhất cùng tier. NanoBot fast-mover threat nếu sustain velocity.

**Hệ sinh thái healthy** dù fragmented. Shared problems (gateway stability, context management, security) → knowledge sharing có lợi.

**Survival strategy cho mid/low-tier**: Specialize (vertical niche, regional market, specific platform) hoặc merge vào winners. General-purpose AI agent market consolidating.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw 2026-12-19

## 1. Tóm tắt hôm nay

Hai release beta/stable: v2026.12.15 chính thức + v2026.12.18-beta.1. Nhiều PR khắc phục lỗi sandbox workspace, ACP chat binding, context compaction, reasoning effort retry. iOS Side Chat sheet mới. Bugs: Memory search break sau upgrade 2026.12.15, Control UI hang trong Solid sorting loop, macOS updater từ chối user-owned symlink.

## 2. Releases

### v2026.12.15 (stable, 2026-12-18)
- 3,788 commits, 2,925 PR, 226 contributors
- Tính năng chính:
  - Switch to Knowledge: import saved memories cho tất cả agent hoặc chỉ agent được chọn (#223912, #215320)
  - Session creator approve tool call once/session-wide/save to role (#218353, #218386, #218396)
  - Automation script suggestions dựa trên previous run outcomes
- Impact: Knowledge migration lớn, permission model mới cho tool calls, automation UX improvement

### v2026.12.18-beta.1 (beta, 2026-12-18)
- Không có changelog chi tiết trong dữ liệu

## 3. Tiến độ dự án

### High-priority PRs merged/in-progress

**Sandbox & workspace:**
- #215616 (XL, P1, security): separate shared/private sandbox workspaces, migrate existing files/runtimes automatically
- #227656 (S): summarize repeated worktree recovery warnings, giảm log spam

**iOS:**
- #227529 (L, P2): iOS Side Chat in sheet, giữ draft khi dismiss, advertise support in Gateway handshake

**Memory:**
- #226161 (S, P1): `memory forget --session <id>` xóa nhầm content không liên quan, patch session ID parsing
- #227602 (bug, P1, regression): Memory search break sau upgrade 2026.12.14→2026.12.15 khi dùng ChatGPT Plus không có API embedding provider

**ACP & model handling:**
- #227376 (XS, P2): newly bound ACP chat responsive, không fail `could not be resumed: ResourceExhausted`
- #227655 (XL, P2): Mistral Vibe chạy chat runtime với OpenClaw tools thay vì restart `vibe-acp` mỗi reply (5.4–6.2s → faster)

**Update & recovery:**
- #227423 (L, P2): `openclaw update --channel dev --sha <older>` giờ hỏi trước khi downgrade
- #227608 (P1, crash-loop): update recover từ chối user-owned symlinked immutable install trên macOS, updater tự tạo layout đó

**UI & UX:**
- #226685 (P1): Control UI Chrome renderer hang trong Solid sorting loop từ sidebar live activity
- #227504 (P2): Chat fallback divider hiện "Reason: unknown" khi switch backup model

### Trends
- Security & sandbox isolation: shared workspace separation, ACP agent filter validation
- iOS native feature parity: Side Chat sheet
- Memory subsystem stability: query regression, forget command fix
- Update/recovery robustness: downgrade confirmation, symlink recovery
- Performance: Solid loop hang, retry package bundle size

## 4. Điểm nổi bật cộng đồng

**Top issues by comments:**
1. #185111 (32 bình luận, P1, bug): Large-session context reads scan full transcript trước khi apply model-context limits, 19–25s delay trên 231,865-event Telegram session
2. #225703 (24 bình luận, P3): Recover source dependency evidence for compiled CI workers
3. #195397 (14 bình luận, P2, stale): Gateway-started runs không thể declare reply optional, `NO_REPLY` thay bằng settled-turn fallback text

**User pain points:**
- Large session performance (#185111): 19–25s context reads
- Memory search regression (#227602): break sau upgrade minor version
- Control UI unresponsive (#226685): Chrome hang, "Page unresponsive" dialog
- Update recover failure (#227608): symlinked install không recover được

## 5. Ổn định & Bugs

### Critical/High-priority bugs

**Data loss/corruption:**
- #227602 (P1, regression): Memory search không hoạt động sau upgrade 2026.12.14→2026.12.15 với ChatGPT Plus không có OpenAI API key
- #226161 (P1): `memory forget --session` xóa nhầm unrelated content
- #227648 (P2): `apply_patch` mất leading blank context lines trong implicit hunks

**Crash/hang:**
- #226685 (P1): Control UI Chrome renderer hang trong Solid sorting loop
- #227608 (P1): update recover từ chối macOS user-owned symlinked install, Gateway không khởi động được

**Session state:**
- #195397 (P2): Gateway-started runs không thể `NO_REPLY`, fallback text replace
- #195680 (P2): Anthropic server-side tool-result clearing rewrites whole cached history mỗi clearing step, observer không attribute được
- #211162 (P2): session observer hardcoded 300-token answer budget counts reasoning tokens, self-disable với thinking-enabled models

**Auth & provider:**
- #226604 (P2): Expired Google AI Ultra sign-in silent failover ~24h, Gemini API key HTTP 402 reported as rate limit
- #162811 (P1): Native Codex model placeholder chọn Platform auth, reject valid OAuth

### In-progress fixes
- #227581: avoid missing-history warnings khi compaction recovers full conversation
- #227639: recognize local model hosts với trailing DNS dot (`localhost.`)
- #227640: keep retry runner out of initial Control UI bundle
- #227644: reject unrepresentable cron.runs agent filters

## 6. Yêu cầu tính năng

**Accepted/in-progress:**
- #218594 (P1, showcase): Browser extension ask user sign in on current tab, không send password qua chat
- #227655 (P2): Mistral Vibe chat runtime với OpenClaw tools, approval, steering

**Proposed:**
- #195187 (P2): Traverse eligible profiles sau subscription exhaustion trước model fallback
- #195188 (P3, closed): Opt-in proactive quota-aware rotation between authorized subscription profiles
- #195276 (P3): Addressable Control UI announcement inboxes for automation/agent run results (như Discord/Mattermost channel)
- #217241 (P2, closed): Native iOS push notifications khi agent finishes
- #195553 (P3): Signal support sending native polls (signal-cli có `sendPoll` từ [version])

**Off-meta/low-priority:**
- #195574 (P2, closed): Control UI 2026.11.1 finding older conversations high-friction, sidebar paginates history với Load More, không có date navigation/total count

## 7. Phản hồi người dùng

**Pain points:**
- Performance: 19–25s context reads (#185111), Chrome hang (#226685)
- Regressions: Memory search break (#227602), reasoning effort retry loop (#227641)
- Update UX: downgrade không hỏi (#227423), symlinked install recovery fail (#227608)
- Error messages: "Reason: unknown" fallback (#227504), `memory forget` misleading scope (#226161)

**Positive signals:**
- iOS Side Chat sheet (#227529): preserve draft
- Knowledge import (#223912, #215320): import all agents one pass
- Tool call approval UX (#218353): once/session/role

**Confusion/docs gaps:**
- #195710: session hosting docs sai about final reply timing (docs nói wait reconciliation, code deliver first)
- #195566: node exec runs `/bin/sh` or `cmd.exe`, not `SHELL`, docs không nói

## 8. Backlog & Roadmap

### Upcoming (theo PR labels)

**Security-sensitive:**
- #215616: shared sandbox workspace separation (merge-risk compatibility)
- #227653: check allowed agents before starting ACP helpers

**UX improvements:**
- iOS Side Chat sheet (#227529)
- Browser sign-in prompt on current tab (#218594)
- Automation script suggestions (shipped in v2026.12.15)

**Performance:**
- #185111: Large-session context read optimization (231k events, 19–25s)
- #227640: Control UI retry runner out of initial bundle
- #227628: less memory fetching from large shared Git clones (30GB pack mappings)

**Infrastructure:**
- #227654: measure installed workspace upgrades (Docker/Gateway workload)
- #227632: OpenTelemetry traces show why Gateway slow/restarting (SQLite queueing, lock contention, commit cost)

### Stale/needs-decision (nhiều issues stale label, cần maintainer review)
- #195397 (P2, stale): Gateway-started runs `NO_REPLY` behavior
- #195680 (P2): Anthropic cache-ttl rewrite cost attribution
- #195187 (P2, stale): Profile traversal after subscription exhaustion

---

**Trend:** Nhiều effort vào stability (memory, ACP binding, update recovery), iOS parity, performance (context reads, UI hang), security isolation (sandbox, ACP agent filters). Regression trong minor version upgrade (#227602) signal test coverage gap.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot ngày 2026-12-19

## 1. Tóm tắt hôm nay

Ngày làm việc cực kỳ sôi động với **23 PR được merge** (20 đóng + 3 đang mở mới), tập trung vào **polish WebUI**, **refactor core agent**, và **mở rộng khả năng tích hợp** (plugin gateway, QQ streaming, desktop import). Không có release chính thức nhưng codebase có nhiều cải tiến lớn về hiệu suất, UX và kiến trúc.

## 2. Releases

Không có release mới trong 24 giờ qua.

## 3. Tiến độ dự án

### 🎯 **Merged PRs quan trọng** (20 PRs đóng hôm nay)

#### **Refactor & Performance** 
- **#7437**: Refactor `AgentLoop` và `runner.py` - giảm độ phức tạp cyclomatic (CC từ 115 → thấp hơn), tách trách nhiệm rõ ràng hơn
- **#7441**: Xóa legacy model/provider shims - dọn dẹp technical debt sau khi migrate sang `ModelRuntimeResolver`
- **#7391**: Debounce text bursts - gộp message liên tiếp trong idle chat (5s debounce), giảm overhead

#### **WebUI Polish** (8 PRs UI)
- **#7453**: Thêm SWR caching client-side → fix loading flicker khi navigate Settings tabs
- **#7449**: Mở rộng theme backdrop (Paper/Sunset/Custom) sang tất cả Settings/Apps pages
- **#7442**: Thêm ambient motion cho Paper theme (floating paper) và Sunset (drifting clouds) - chỉ trên hero page, tôn trọng `prefers-reduced-motion`
- **#7435**: Polish dialog alignment - sửa header/footer chrome, inset surfaces
- **#7436**: Prevent pointer focus rings - chỉ hiện focus ring với keyboard navigation
- **#7438**: Fix inline images replay - giải quyết "Attachment unavailable" sau reload
- **#7450**: Ctrl+F search cải thiện - tìm được assistant replies và long prompts (trước đây chỉ tìm prompt labels)
- **#7451**: Thay thế text badges bằng icons cho automated/fallback replies

#### **Tools & Clock**
- **#7440**: Fix `list_dir` - hiện files có tên `build`/`dist` (trước đây bị filter nhầm như directories)
- **#7446**: Enrich clock tool presentation trong ReasoningShell/TUI - hiện local time, wait progress, interruption state

#### **Channels & Streaming**
- **#7439**: QQ streaming direct replies mặc định - dùng native C2C streaming API thay vì post nhiều messages (#7404)

#### **Provider & Codex**
- **#7428**: Codex apply Persistent guidance + time budgets across tool calls

#### **Desktop & Extensions**
- **#7387**: Desktop import chats/settings từ local nanobot installations
- **#6032**: WebUI extensions surface - trusted local extensions với manifest validation

#### **Agent & Documentation**
- **#7443**: Expand navigation maps cho contributors/agents + guard drift với CI checks

### 📊 **PRs đang mở** (3 PRs mới + 3 cũ)

**Mới hôm nay:**
- **#7367**: Isolate desktop inputs từ core packaging - chuẩn bị cho desktop release pipeline riêng
- **#7444**: Plugin gateway - cho phép extensions hook vào recall/save context points
- **#7452**: Integrate Hero composer với Liquid Glass overview panel

**Đang pending từ trước:**
- **#5152** (7/28): Subagent partial completion results - mark khi còn child notices pending
- **#5405** (8/16): Skills support manual-only invocation (`disable-model-invocation: true`)

## 4. Điểm nổi bật cộng đồng

### 🔥 **Issues hot nhất**

1. **#7404** (5 comments, opened 12/17): QQ users request native C2C streaming - **đã được giải quyết bằng #7439**
2. **#7388** (5 comments): Feature request `queueMode` configurable (steer vs followup) - chưa có PR
3. **#7448** (2 comments): AgentRunner repeated truncated tool calls exhaust length recovery - edge case phức tạp, chưa fix
4. **#7434** (2 comments): MCP tool calls hard-fail nếu server không implement ping - **đã closed**, có thể đã fix hoặc duplicate

### 👥 **Contributors active**

Top contributors hôm nay (theo PR count):
- **@chengyongru**: 15 PRs merged - chủ yếu WebUI polish + refactor agent
- **@Re-bin**: 2 PRs - desktop features
- **@yu-xin-c**: 2 PRs pending từ trước (subagent, skills)

## 5. Ổn định & Bugs

### ✅ **Bugs đã fix hôm nay**

1. **#7396 → #7440**: `list_dir` báo empty khi chỉ có file tên `build`/`dist`
2. **#7398**: Preserve all filenames khi user ask complete listing - **closed nhưng không thấy PR liên quan**
3. **#7402**: Add "No tools called" indicator - **closed**, có thể reject hoặc duplicate
4. **#7433**: Enabling enabled cron job moves deadline - **closed**
5. **#7434**: MCP tool ping hard-fail - **closed**
6. **#7438**: Inline images "Attachment unavailable" sau reload - **fixed**

### 🚨 **Bugs đang mở**

1. **#7448**: AgentRunner truncated tool calls exhaust recovery - reproduction confirmed, chưa có fix
2. **#7447**: Dream skill format conflict - `skill-creator` đặt trigger vào `description`, Dream template đặt vào `body` - chưa resolve

## 6. Yêu cầu tính năng

### 🎁 **Features đã implement**

- QQ streaming (#7439 từ #7404)
- Desktop import (#7387)
- Plugin gateway (#7444 đang review)
- SWR caching WebUI (#7453)
- Theme backdrop expansion (#7449)

### 💡 **Features đang pending**

1. **#7388**: Configurable queueMode (steer/followup) - chưa có PR, có 5 comments discussion
2. **#5405**: Manual-only skill invocation - PR mở từ 8/16, chưa merge
3. **#7445**: DeepSeek Search lift 128-char limit lên 10k (theo API spec) - issue mở, chưa PR

## 7. Phản hồi người dùng

### 😊 **Positive signals**

- QQ streaming được community request và respond nhanh (issue 12/17 → PR 12/18)
- WebUI polish nhiều - team focus vào UX details (focus rings, dialog alignment, search, theme motion)

### 😐 **Pain points**

- **Search limitations** (#7450): User không tìm được text trong assistant replies hoặc long prompts → đã fix
- **QueueMode confusion** (#7388): User muốn control behavior khi spam messages - chưa có solution
- **MCP compatibility** (#7434): Servers không implement ping bị fail → có thể đã fix
- **Dream skill format** (#7447): Inconsistency giữa template và tool creator

## 8. Backlog & Roadmap

### 📋 **Immediate priorities** (dựa trên PR activity)

1. **Desktop release pipeline** (#7367) - đang prepare isolation
2. **Plugin system** (#7444) - gateway hooks cho extensions
3. **WebUI final polish** - Hero composer integration (#7452)

### 🔮 **Medium-term** (PRs pending)

- Subagent partial completion (#5152) - mở từ 7/28
- Manual-only skills (#5405) - mở từ 8/16
- QueueMode config (#7388) - requested 12/16

### ⚠️ **Technical debt**

- AgentRunner length recovery (#7448) - edge case cần sửa
- Dream skill format alignment (#7447)
- DeepSeek Search query length (#7445)

---

## Nhận xét tổng quan

**Momentum cao**: 23 PRs trong một ngày cho thấy team đang sprint mạnh. Focus chủ yếo:
- **Polish phase**: WebUI refinements (8 PRs UI) → chuẩn bị cho release lớn?
- **Architecture cleanup**: Refactor agent loop, remove legacy shims
- **Desktop prep**: Isolation + import features → desktop app sắp ra?

**Community engagement OK**: Issues được respond trong 1-2 ngày, feature requests có follow-through (QQ streaming).

**Risk nhỏ**: Một số PRs (như #6032 extensions, #7444 plugins) touch security boundaries - cần review kỹ.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo Zeroclaw ngày 2026-12-19

## 1. Tóm tắt hôm nay

5 issue mới/cập nhật, 30 PR hoạt động (không có release). Trọng tâm: sửa lỗi memory audit UTC offset (#13495, #13497), đóng bug CPU 150% từ path-link probing (#13486), sửa lỗi session state không lưu (#12979). Nhiều PR cũ vẫn mở, tích lũy technical debt.

## 2. Releases

Không có release mới.

## 3. Tiến độ dự án

**PR quan trọng đang hoạt động:**

- **#12979** (gateway, risk:medium, L): Session state write bị drop (`let _ = ...`), lỗi không log, session mắc kẹt ở `running`. Fix: unwrap + log.
- **#13497** (memory, S): Prune memory audit dùng Julian day thay vì naive date string, tránh lỗi UTC offset xóa nhầm (#13495).
- **#13366** (bedrock, S): Provider bỏ qua `timeout_secs` config, hardcode 120s. Fix: forward config vào client.
- **#12511** (cron, L): Scheduler poll loop đợi hết batch job chậm rồi mới poll tiếp. Fix: poll song song với job execution.
- **#11868** (agent, XL): Ngăn model gọi tool trùng trước dispatch, giữ closeout. PR lớn, 50+ commit.

**Xu hướng:**

- Nhiều bug bảo mật/hardening: CRLF injection (#12385), ANSI escape sanitize (#12389), emoji validation (#12388), git injection (#12384).
- Cải thiện UX: DingTalk reaction (#13496), WhatsApp mention (#13185), caption folding (#13121), Zulip channel (#12230).
- Technical debt: 30+ PR mở, nhiều PR `risk:high`, `needs-author-action`. Backlog lớn.

## 4. Điểm nổi bật cộng đồng

**Issues nổi bật:**

- **#13486** (CLOSED): zerocode TUI ăn 150% CPU từ transcript path probe, thread `zc-path-exists` churn. 327 message context, tool output nặng → spin. Bug nghiêm trọng, ảnh hưởng UX.
- **#13395** (CLOSED): Memory RPC lưu `session_id` có dấu chấm (vd `project.1`), SQLite reopen không tìm thấy. Bug data corruption.
- **#13494**, **#13493**: Agent nói handoff/reminder thành công nhưng thực tế bị lỗi hoặc thiếu delivery destination. Trust issue.

**Tương tác:**

Các issue mới chưa có comment, nhưng tác giả active (nhiều issue/PR cùng ngày). Community nhỏ, maintainer-driven.

## 5. Ổn định & Bugs

**Bug đang xử lý:**

- **Memory audit UTC offset** (#13495 → #13497): Prune dùng string compare, chuyển múi giờ xóa nhầm. Fix: Julian day instant compare.
- **Session state persistence** (#12979): Write error bị nuốt, session zombie. High risk, chạm vào gateway core.
- **Bedrock timeout** (#13366): Ignore config, hardcode timeout. User không thể tune long-running model.
- **Cron blocking poll** (#12511): Job chậm block toàn bộ schedule. Cần song song hoá.

**Bug đã đóng:**

- #13486 (CPU spin), #13395 (session_id dot bug), #13366 (Bedrock timeout) → có PR fix.

**Rủi ro:**

Nhiều PR `risk:high` (#11868, #11441, #11317, #12230), code chạm core logic. Release gate trên #11317 (plugin webhook exception).

## 6. Yêu cầu tính năng

**Tính năng mới:**

- **DingTalk emotion reactions** (#13496): Thêm 🤔Thinking/✅Done reaction cho feedback realtime.
- **Zulip channel** (#12230): Native Zulip support, event queue long-poll, stream/DM/group DM.
- **Memory rerank endpoint** (#12036): Gọi external rerank API thay vì MMR internal. Flexible ranking.
- **Cron conversation binding** (#11441): Bind cron job vào conversation tạo nó, giữ context.
- **Trim context breadcrumb** (#13090): Client gửi `trim_context` text, gateway giữ trong breadcrumb.

**UX improvement:**

- WhatsApp mention ping (#13185), media caption folding (#13121), shell policy refusal explanation (#11983).

## 7. Phản hồi người dùng

**Pain points từ issues:**

- **#13494**: Agent nói script pass verification nhưng thực tế broken. Trust gap.
- **#13493**: Reminder scheduled nhưng không có delivery destination, agent không cảnh báo.
- **#13486**: CPU spin làm TUI unusable, 327 message context trigger bug.

**Chất lượng trải nghiệm:**

Agent đôi khi báo thành công sai, thiếu validation. User phải manual check.

## 8. Backlog & Roadmap

**Backlog:**

- 30+ PR mở, nhiều PR cũ (từ tháng 10-11), `needs-author-action`. Tích lũy nợ kỹ thuật.
- Nhiều PR bảo mật/hardening chưa merge: CRLF, ANSI, emoji, git injection.
- Release gate trên plugin webhook exception (#11317), block feature.

**Roadmap (suy từ PR):**

- v0.9.1: cron polling fix (#12511), CLI TLS (#12117) đều tag `release:v0.9.1`.
- Cron conversation binding (#11441): RFC #6954 2b/3, còn 1 phần.
- Native channel expansion: Zulip (#12230) đang review.

**Trend:**

Security hardening, UX polish, cron system rework. Ít feature lớn mới, nhiều bug fix + refinement.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 2026-12-19

## 1. Tóm tắt hôm nay

Hoạt động tối thiểu. Chỉ có 1 PR được đóng (#1546) - merge tập hợp 5 PR sửa lỗi từ tháng 3/2026. Không có issue mới, không có release, không có thảo luận.

## 2. Releases

Không có.

## 3. Tiến độ dự án

**PR #1546** (đã đóng):
- Merge tập hợp từ 5 PR cũ: #1480, #1479, #1478, #1473, #1467
- PR gốc tạo từ 2026-03-14, đóng 2026-12-18 (9 tháng pending)
- Không có thông tin chi tiết về nội dung sửa lỗi
- 0 reaction, không có bình luận

**Nhận xét**: 
- Backlog đang được dọn dẹp
- PR maintenance không có tương tác cộng đồng
- Chu kỳ merge dài (9 tháng) báo hiệu tốc độ phát triển chậm hoặc team nhỏ

## 4. Điểm nổi bật cộng đồng

Không có. Không có tương tác nào trong 24h qua.

## 5. Ổn định & Bugs

Không xác định được. PR #1546 merge nhiều fix nhưng không có changelog cụ thể.

## 6. Yêu cầu tính năng

Không có trong dữ liệu 24h.

## 7. Phản hồi người dùng

Im lặng hoàn toàn. Không có issue mới, không có comment, không có reaction.

## 8. Backlog & Roadmap

Không có thông tin công khai. Dựa vào việc merge PR cũ, có thể đang:
- Dọn dẹp technical debt
- Chuẩn bị cho release lớn (hoặc đơn giản là maintenance mode)

---

**Tín hiệu**: Dự án trong trạng thái hoạt động thấp. Cần dữ liệu nhiều ngày hơn để đánh giá xu hướng.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo phân tích NanoClaw - 2026-12-19

## 1. Tóm tắt hôm nay

Ngày tập trung vào **bảo mật permissions** và **threading cho scheduled tasks**. 2 PR mới về sender ID validation (#4709, #4710) fix lỗ hổng nghiêm trọng. 3 PR về task threading merged (#4703, #4704, #4711). Không có release.

## 2. Releases

Không có releases.

## 3. Tiến độ dự án

### PRs quan trọng (mới nhất):

**Bảo mật - Sender Resolution** (mới, chưa merge):
- **#4709 + #4710**: Fix cách resolve sender ID từ platform
  - **Vấn đề**: Resolver chấp nhận bất kỳ string có `:` làm prefixed ID → attacker giả mạo sender được
  - **Fix**: Chỉ tin platform ID, luôn prefix với channel riêng
  - **Migration**: 027 + 028 migrate existing IDs, không ai mất roles
  - #4709 = core branch, #4710 = channels branch (cùng commits + adapter changes)
  - **Liên quan**: Issue #4707 track lỗ hổng này

**Task Threading** (3 PR vừa merge):
- **#4703**: Task reply vào thread gốc thay vì channel top-level
- **#4704**: Detect deleted thread → fallback sang channel top
- **#4711**: Flag `--top-level` opt-out threading nếu muốn post ở top

**Cross-session Context** (đang chờ):
- **#4395**: `ncl sessions history` đánh dấu cross-session copies
  - Fix agent đọc reply của sibling session như unanswered message
- **#4392**: `send_message` stamp destination agent's message đúng
  - Fix A→B→C→B→A relay chain, C's reply bị stamp nhầm conversation ID

**Provider/Platform Extensions**:
- **#4442**: Skill `/add-antigravity` cho Google Gemini + Antigravity CLI
- **#4416**: WhatsApp approval card reply fix (`/approve` + note hoặc RTL mark)

**Infrastructure** (fork PRs, chưa merge):
- **#2667**: Rootless Podman + root container user support
- **#2666**: Provider failure recovery (rollback, replay, fallback)

### Xu hướng:

1. **Security hardening** đang ưu tiên cao (sender validation, permission isolation)
2. **Threading UX** được polish (tasks, deleted threads, fallback)
3. **Multi-platform support** mở rộng (Antigravity/Gemini, WhatsApp edge cases)
4. **Cross-session messaging** đang được fix (context leak, relay stamping)

## 4. Điểm nổi bật cộng đồng

**Không có interaction đáng kể** (các issues/PRs mới = 0 comments, 0 reactions).

Contributor chính:
- @glifocat: security PRs + issues
- @Koshkoshinsk: task threading PRs
- @dtreskunov: rootless Podman fork PRs
- @drsmk238, @ttbeast10, @kennethleungty: bugfix/feature PRs

## 5. Ổn định & Bugs

### Critical (security):

**#4707 / #4709 / #4710** - Sender ID spoofing:
- **Root cause**: Resolver tin colon-separated strings như platform IDs
- **Impact**: Attacker giả role/membership bằng craft sender name
- **Status**: PR đang review, migrations ready
- **Timeline**: Mở 2026-12-18, chưa merge

### Medium:

**#4395** - Cross-session context leak:
- Agent đọc sibling's reply như new message
- Fix: đánh dấu `session-echo` rows

**#4392** - `send_message` relay stamping:
- Multi-hop relay (A→B→C) stamp sai conversation ID
- Break reply routing về original requester

**#4416** - WhatsApp approval parsing:
- `/approve` + note hoặc RTL mark không match
- `answerPendingQuestion` cần flexible matching

### Low:

**#4706** - Docs lỗi thời:
- `self-customize` skill doc mô tả workflow không còn support
- Builder agent workflow + RSS example sai

## 6. Yêu cầu tính năng

**#4708** - User ID merging:
- **Problem**: Cùng người dùng nhiều channel → nhiều IDs → agent không nhận ra
- **Request**: Operator mark nhiều IDs như "cùng person"
- **Use case**: WhatsApp + Telegram, failover khi 1 channel down
- **Status**: Issue mới, chưa có PR

**#4442** - Antigravity provider:
- **Request**: Support Google Gemini qua Antigravity CLI
- **Deliverable**: `/add-antigravity` skill + `--provider antigravity` flag
- **Status**: PR mới, chưa merge

**#4711** - Task top-level posting:
- **Request**: Opt-out task threading với `--top-level` flag
- **Reason**: Một số workflow muốn reply ở channel top thay vì thread
- **Status**: PR merged

## 7. Phản hồi người dùng

**Không có feedback rõ ràng** trong 24h (0 comments trên issues/PRs mới).

Inferred pain points từ bug reports:
- **Multi-platform identity** phức tạp (issue #4708)
- **Thread management** cần UX tốt hơn (PRs #4703-4711)
- **Security model** có gaps (issue #4707)
- **Cross-agent messaging** có edge cases (#4392, #4395)

## 8. Backlog & Roadmap

### Immediate (PRs đang review):

1. **Merge #4709/#4710** (sender security) - highest priority
2. **Merge cross-session fixes** (#4395, #4392) - context correctness
3. **Review #4442** (Antigravity provider) - platform expansion
4. **Close #4706** (update docs)

### Short-term (issues mới):

1. **Implement #4708** (user ID merging) - UX improvement
2. **Review fork PRs #2667/#2666** (Podman + recovery) - infrastructure stability

### Gaps (inferred):

- **Multi-identity management** chưa có solution (#4708 mới đề xuất)
- **Provider diversity** đang expand (Antigravity PR, nhưng chỉ Google)
- **Testing coverage** không rõ (không thấy test-related PRs)
- **Documentation lag** (#4706 show docs không theo kịp code)

---

**Đánh giá tổng thể**: Dự án đang patch security holes (sender validation) và polish threading UX. Activity từ small contributor team, không có community engagement rõ. Focus ngắn hạn = security + stability, mid-term = multi-platform + identity management.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# Báo cáo NullClaw - 2026-12-19

## 📊 Tóm tắt hôm nay

Hoạt động tập trung vào sửa lỗi logic và cải thiện tích hợp bên thứ ba. 2 issues mới báo lỗi về công thức Excel và xác thực dữ liệu trong output. 1 PR thêm header attribution cho Perplexity API.

## 🚀 Releases

Không có.

## 📈 Tiến độ dự án

**Pull Requests:**

- **#1103** (qirh): Thêm header `X-Pplx-Integration: nullclaw` vào request Perplexity Search API
  - Mục đích: Attribution/tracking giống pattern với OpenRouter
  - Trạng thái: Mở, chưa merge
  - Xu hướng: Dự án quan tâm đến việc tracking usage với các provider bên thứ ba

**Issues mới:**

Cả 2 issue từ cùng user (YaoAnthony) về chất lượng output của AI agent.

## 🔥 Điểm nổi bật cộng đồng

Không có tương tác nào (0 comment, 0 reaction trên cả 3 items). Dự án có vẻ ít hoạt động community hoặc còn giai đoạn đầu.

## 🐛 Ổn định & Bugs

**#1105 - Excel formula reference sai:**
- Agent tạo công thức dùng `A2` thay vì `$A2` → cell reference không absolute
- Khi fill sang phải, reference shift sai → kết quả sai
- Root cause: Agent không hiểu yêu cầu về absolute reference trong Excel
- Impact: Output không dùng được cho use case thực tế

**#1104 - Logic verification mâu thuẫn:**
- Public caption announce target đạt
- Internal note nói target chưa verify
- 2 output từ cùng 1 request mâu thuẫn nhau
- Root cause: Agent không đồng bộ logic giữa 2 phần output
- Impact: Tin cậy vào output giảm

## 💡 Yêu cầu tính năng

Không có feature request mới. PR #1103 là enhancement nhỏ (thêm header).

## 💬 Phản hồi người dùng

**Pain points từ YaoAnthony:**
- Agent hiểu không đầy đủ domain knowledge (Excel formulas)
- Agent tạo output không consistent về logic verification
- Cả 2 case đều là lỗi về reasoning/validation, không phải code crash

Không có phản hồi tích cực được ghi nhận.

## 🗺️ Backlog & Roadmap

Không có thông tin roadmap từ dữ liệu.

**Inference từ issues:**
- Cần cải thiện domain knowledge cho Excel/spreadsheet operations
- Cần thêm validation layer cho output consistency
- Có thể cần prompt engineering hoặc verification steps trước khi return output

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>Qwen-Paw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# Báo cáo QwenPaw 2026-12-19

## 📊 Tóm tắt hôm nay

Không có release. Hoạt động tập trung sửa bugs và cải tiến scroll/memory. 32 PR, 22 issue. Nhiều bug về hallucination, language drift, memory leaks. Vài tính năng mới: checkpoint tools, dedicated title model, GPU passthrough.

## 🚀 Releases

Không có.

## 📈 Tiến độ dự án

### PRs quan trọng (mở)

**Scroll & memory:**
- #9338 (XL): checkpoint tool chains trong turn → tránh vượt context window khi nhiều `write_file`
- #9337 (M): recall tool arguments qua pages → fix tool call ID lookup
- #9286 (XXXL): unified session messaging → 1 nơi quản lý execution queue, steering cross channels

**Plugins & runtime:**
- #9356 (XXL): Creator 2.1.1 → cut-aware planning, async images
- #8649 (XL): llama.cpp GPU controls + auto-update
- #8787 (XXXL): expose semantic colour roles cho plugins

**Providers:**
- #9052 (XL): recover streamed tool calls split cross deltas
- #9133 (M): retry interrupted model streams

**Bugs fixes merged:**
- #9269: accept SiliconFlow `pk-` keys (đã đóng)
- #9349: hide scroll headlines từ ACP clients (đã đóng)

### Xu hướng

- **Memory architecture refactor** đang mở rộng: reference-counted archival (#8882), gated recall (#9361)
- **Multi-channel execution control** → PR #9286 đang rewrite session lifecycle
- **Model fallback transparency** → #8628 add metadata vào response
- **Local model UX** → GPU controls, auto-update runtime

## 🔥 Điểm nổi bật cộng đồng

### Issues nhiều comments

1. **#8882 (6 comments)**: Reference-counted archival cho long-term memory → distilled entries không có TTL/decay, stale entries chất đống
2. **#6286 (3 comments)**: Disable/customize tool descriptions → 22 built-in tools burn 8k-10k tokens mỗi request
3. **#9318 (3 comments)**: 2.3.0 reject `runtime.docker.gpu` trong hub.yaml → GPU passthrough mất

### User pain points

**Hallucination & data loss:**
- #9363: agent delete folder có README/source/test bên trong
- #9364: agent đọc saved chat messages khi check disk usage
- #9365: agent thêm volunteer slots không tồn tại vào 9 reminder letters
- #9352: training calendar drop rest day trước race

**Context/memory chaos:**
- #6505: Mission mode spawn unbounded sub-sessions → chỉ dừng khi hết tiền
- #9361: auto_memory_search trigger mọi message → 2 chữ xác nhận inject 14k ký tự vô nghĩa

**Security leak:**
- #9345: hidden scroll headline chứa full password reach ACP clients

## 🐛 Ổn định & Bugs

### Critical

- **Data loss**: #9363 folder deletion while files inside
- **Secret leak**: #9345 password in hidden headline → fixed by #9349
- **Context explosion**: #9361 auto recall inject 14k chars cho 2-word query
- **GPU regression**: #9318 strict validation reject `gpu: true` → fixed by #9355

### Medium

- **Language drift**: #9353 reply switch sang Chinese sau cả conversation English
- **Wrong numbers**: #9344 summary sai columns/phones sau validation
- **Quota handling**: #9346 subscription usage limit không trigger fallback
- **Model picker loop**: #9331 selector reload vô hạn → fixing in #9343

### Low

- **Tool arguments**: #9337 recall fail khi multiple calls trong 1 message
- **MCP retry**: stdio drivers không retry sau timeout → fixing in #9360
- **i18n gaps**: #7993 missing translation keys render literal string

## 💡 Yêu cầu tính năng

### Đã có PR

- **Dedicated title model** (#9354 + #9358): dùng model rẻ cho auto title thay vì chat model
- **Skill catalog budget** (#9323): 89 skills = 22.6k chars mỗi turn → cần gating + lazy load
- **Background task lifecycle** (#9207): persistent task objects, ownership, artifacts
- **GPU passthrough** (#9355): NVIDIA GPU vào Docker runtime

### Đang discuss

- **Tool description override** (#6286): disable/customize built-in tools → save 8k-10k tokens
- **Memory archival** (#8882): TTL + reference counting cho distilled entries
- **Cron thinking override** (#8626): pipeline jobs không cần full reasoning

## 👥 Phản hồi người dùng

### Negative

- **Mission mode out of control**: #6505 spawn vô hạn sub-sessions
- **Hallucination frequency cao**: #9363, #9364, #9365, #9352 → agent invent facts, delete files, miss critical details
- **Context management kém**: auto recall flood context, skill catalog burn tokens
- **Secret handling unsafe**: #9345 password leak

### Positive

- SiliconFlow key fix (#9269) → unblock users
- GPU passthrough (#9355) → enable local inference

### Pain points chưa giải quyết

- Mission mode throttling (đề xuất #6505)
- Tool hallucination prevention
- Context budget visibility

## 📋 Backlog & Roadmap

### In progress (có PR)

- Scroll checkpoint (#9338) → handle long tool chains
- Session execution control (#9286) → unified queue
- Creator 2.1.1 (#9356) → narrative planning
- llama.cpp GPU (#8649) → local model UX

### Planned (issue)

- Memory archival (#8882) → reference-counted decay
- Skill catalog lazy load (#9323) → budget control
- Tool description override (#6286) → token savings

### Gaps

- **Mission throttling**: issue mở từ 2026-07-27, chưa có PR
- **Hallucination mitigation**: nhiều reports, chưa có systematic approach
- **Context budget UI**: users blind đến token consumption

---

**Tình hình**: Cộng đồng report nhiều hallucination/data loss bugs. Memory/context architecture đang refactor nặng. GPU/local model support improving. Release cadence ổn định nhưng critical bugs (data loss, secret leak) cần urgent attention.

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*