# Bản tin Hệ sinh thái Hermes Agent 2026-12-11

> Issues: 171 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-11 02:00 UTC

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

# Báo cáo Hermes Agent - 2026-12-11

## 1. Tóm tắt hôm nay

Phát hành patch v1.0.1 tổng hợp 311 PRs. Desktop UI polish tiếp tục (Thai font, link preview settings, sign-out UX). Nhiều bug fix quan trọng: MCP tool args dropped, cron delivery mirror tạo user message, session unpin fails silent.

## 2. Releases

**v1.0.1** (2026-12-11)
- Patch release: 311 PRs merged từ v1.0.0
- 1,481 commits, +143k/-42k lines
- Full notes chờ v1.1.0
- Build: CLI, installers, Microsoft Store, Docker, Hermes Cloud

**Canary builds** (2 builds ngày 10/12)
- Desktop: macOS ARM64 DMG, Windows MSIXBUNDLE
- Deployment: continuous testing cho Cloud/Store

## 3. Tiến độ dự án

### PRs merged/active hôm nay

**UI/UX polish** (Desktop redesign follow-up):
- #167830: paste Excel/Word → text, không phải ảnh (#42888 base)
- #167754: Thai text dùng Noto Sans Thai bundled, đọc được trên mọi OS
- #167752: macOS menu/popover tránh window controls (HADESK-636)
- #167730: Kanban comments ký tên người, không phải "desktop"
- #167826: Webapp signed-out → ẩn message box
- #167734: resumed goal xóa badge "Goal blocked"

**Core fixes**:
- #167834: strip leaked `<function_results>` markup từ final answer
- #167649 + #167471: local server `max_tokens` cap → retry dưới cap, không báo "chat too long"
- #167679 + #167703: Slack slash commands giữ ephemeral, không post channel; không resume/replay sau restart
- #167690: `--system` service không ghi home của user khác (follow-up #167190)
- #167701: 413 phân loại 3 kiểu (body size / token count / rate limit), fit turn uploads local
- #144701: bounded control reads off serial queue → fix 30s timeout Desktop→Webapp

**Features**:
- #167806: plugin tool gọi Desktop window, embed site với storage riêng (pen.dev canvas → official plugin)
- #167815: Desktop terminal mở trên URL/Cloud machine, không phải This device
- #167808: Kanban board dropdown list projects từ mọi agent
- #90998: `desktop.open_links_in_preview` setting (boolean, default true)

**Plugin catalog**:
- #167832: add `cocomem` (local knowledge graph)
- #167827: add `hermes-lang-ko-plus` (Korean language pack, 6017 strings)
- #167833: opendockit moved folder → catalog update

## 4. Điểm nổi bật cộng đồng

**Top issues theo bình luận**:

1. **#137924** (20💬, Gmail plugin credentials): Google Workspace token route chưa documented, chờ catalog rule 11 enforcement

2. **#152798** (11💬, 3👍, Desktop sessions): unpinned sessions re-pinned khi client khác start → stale local pin list push server

3. **#113578** (11💬, Teams attachment): documents fail `400 Unknown attachment type`, media dropped `400 BadSyntax`

4. **#108215** (10💬, macOS computer_use): daemon restart wedge forever, `MCPError(CONNECTION_CLOSED)` không reconnect

5. **#143222** (10💬, Kanban dispatch): `/dispatch` bypass `max_in_progress` caps

**Requests với nhiều 👍**:
- #105317 (5👍): standalone remote-only client cho Bot Mode
- #17215 (3👍): shutdown/reboot qua agent (unconditional blocklist hiện tại)
- #144616 (3👍): Nix build report version 0.0.0 → homeassistant plugin không load

## 5. Ổn định & Bugs

### Critical/P1
- #167160 (P1, 5💬, 1👍): macOS desktop app computer_use fails, bundled cua-driver ký Nous (763K57MW7Z) bị allowlist reject

### High priority (P2)
**Session/state**:
- #152798: Desktop session unpin revert (11💬)
- #147756: Desktop Bot relay strand settled replies (9💬)
- #144116: upstream clean EOF mislabeled token truncation → replay death loop (8💬)
- #124646: `/stop` leave queued follow-up running untracked (3💬)

**Cron/delivery**:
- #118863: cron delivery mirror store as user turn → agent answer job's operator (5💬)
- #141873: direct fire từ kanban worker inherit fence, fail downstream (7💬)
- #146973: iteration-budget write false `timed_out` on done card (6💬)

**Gateway/Desktop**:
- #145381: Desktop transport-error retry re-run turn, persistence block event loop (6💬)
- #167129: prompt.submit refused `permission_denied` sau gateway restart Windows (3💬)
- #159232: bundled app start local gateway + symlink bin dù primary SSH remote (3💬)

**MCP/tools**:
- #148459: MCP SSE client drop tool args silent (3💬)

**Auth/model**:
- #139795: `/model` picker drop live-only models sau `auth.json` write (credential fingerprint include mtime) (4💬)

**Update/install**:
- #144754: update-restart obligation undischargeable launchd, same PID mapped + stopped_unmapped (7💬, 1👍)
- #126470: `hermes update` multi-profile host, gateway relaunch inherit `HERMES_HOME`, stay down (6💬)

**Platform specific**:
- #166838: Windows MSIX desktop build ship browser-cdp as unextracted `.hpkg`, break browser_exec (5💬) [CLOSED]
- #151519: macOS remote primary vẫn start local gateway mỗi launch (8💬)

## 6. Yêu cầu tính năng

### New requests
- #167238 (P3, 4💬): Desktop redesign — group by Agents/Sessions/Projects, Status sort "Needs input" first
- #167711 (P3, 3💬): Windows Store installer alternative (freedom từ MS Store)
- #165036 (P3, 4💬): shared persistent browser profile per task + cloud default (`local=true` honor `browser.user_data_dir`)

### Active discussions
- #88549 (P3, 6💬): Settle/Snooze/Wake lifecycle cho human attention
- #147984 (P3, 7💬): webapp headless host print SSH tunnel command + `--publish <host>`
- #136230 (P3, 3💬): `is_trivial_prompt` only English acknowledgements

## 7. Phản hồi người dùng

**UX pain points**:
- #42280 (4💬): paste Word/Excel → image attachment thay vì text [fixed #167830]
- #167593 (5💬, fresh): answer + background notice fold "Worked for" → answer disappear
- #135623 (5💬): read-aloud occasionally re-read previous reply sau send
- #166424 (3💬): sidebar "New chat" replace first tab thay vì stack (Advanced mode)

**Remote/Cloud deployment**:
- #148758 (4💬, 1👍): Docker ship 3 split Python envs, shell/skill/pip see different worlds
- #159232 (3💬): bundled app eager start local gateway dù SSH remote primary
- #153927 (3💬, 2👍): CLI attached messaging-platform session, slash command fail `permission_denied`

**Data/session integrity**:
- #161059 (3💬): Desktop chat pane drop turns mid-session, `state.db` rows intact
- #163521 (3💬): main process block 8-110s (sync SQLite + unreachable-source probes), admission results accumulate
- #162016 (3💬): read pool 8 exhaust, children die `pending_tool_result`
- #167717 (3💬): session lifecycle — archive no undo, `--resume + -z` return `invalid_params`, `message_count` stale

## 8. Backlog & Roadmap

### High-impact pending
- Catalog rule 11 enforcement (#137924): plugin credentials qua Hermes `secret_scope`, không direct `.env` read
- Standalone remote client (#105317): lightweight Bot Mode client không cần local Hermes install
- Session lifecycle cleanup (#167717, #157581): archive/resume/repair commands consistency
- Context/memory improvements: `messages.token_count` NULL mọi row (#136851), `is_trivial_prompt` i18n (#136230)

### Platform/packaging
- Nix version detection fix (#144616)
- Windows Store alternatives (#167711)
- Desktop bundled app remote-only mode polish (#159232, #151519)

### Test infrastructure
- #167774: test-level flake quarantine với 14-day SLA watchdog (Python + Desktop E2E)

---

**Activity level**: cao (30 PRs active/merged hôm nay, 171 open issues, 500 open PRs)  
**Focus**: Desktop redesign polish, core bug fixes (MCP, cron, session), plugin ecosystem expansion

---

## So sánh hệ sinh thái chéo

# Báo cáo so sánh hệ sinh thái AI Agent - 2026-12-11

## 1. 🌍 Tổng quan hệ sinh thái

Hệ sinh thái phân cực mạnh: **Hermes Agent** dẫn đầu với velocity cao (500 PRs, 171 issues), **OpenClaw/ZeroClaw/NanoClaw** theo sát đa dạng feature, còn lại mất tích hoặc niche.

**IronClaw** nguy kịch (91 ngày đóng băng, cộng đồng lo bỏ rơi). **PicoClaw** thu hẹp scope, drop multi-agent. **NullClaw** im ắng hoàn toàn.

Trend chung: **lifecycle reliability** (restart/update/auth), **credential management** phức tạp, **MCP ecosystem** phát triển nhanh.

---

## 2. 📊 Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Activity hôm nay | Health |
|-------|--------|-----|----------|------------------|--------|
| **Hermes Agent** | 171 | 500 | 3 (v1.0.1 patch) | 30 PRs merged, Desktop polish, MCP fixes | 🟢 Cao |
| **OpenClaw** | 154 | 500 | 2 (beta.3) | 30+ PRs pending, memory leak fixes | 🟡 Trung bình |
| **ZeroClaw** | 9 | 50 | 0 | 4 PRs merged, estop enforcement stack | 🟢 Ổn định |
| **NanoBot** | 5 | 16 | 0 | 16 PRs merged, UI polish | 🟢 Nhỏ nhưng khỏe |
| **NanoClaw** | 3 | 43 | 0 | 29 PRs merged (batch backlog), hook system | 🟢 Velocity tốt |
| **Qwen-Paw** | 19 | 34 | 0 | 30 bug fix PRs, schema validation | 🟡 Bug nhiều |
| **PicoClaw** | 0 | 4 | 0 | Đóng 3 PRs cũ, 1 WhatsApp bug | 🔴 Dọn backlog |
| **IronClaw** | 2 | 1 | 0 | 1 bot PR, 91 ngày freeze | 🔴 Nguy kịch |
| **NullClaw** | 0 | 0 | 0 | Không hoạt động | ⚫ Dead |

---

## 3. 🏆 Vị thế Hermes Agent

**Dominant leader:**
- **Scale lớn nhất**: 500 PRs open, 171 issues, 1,481 commits trong v1.0.1 patch
- **Phát triển toàn diện**: Desktop redesign (Thai font, link preview), plugin catalog (cocomem, Korean pack), core stability (MCP args drop, cron delivery, session unpin)
- **Multi-platform chín**: macOS/Windows/Linux, Cloud, Microsoft Store
- **Community mature**: 20 comments/issue max (#137924 Gmail credentials), detailed repro

**Pain points:**
- **Complexity tax**: 413 error phân 3 kiểu, context compaction logic phức tạp
- **Platform-specific bugs**: macOS computer_use allowlist reject, Windows MSIX browser-cdp
- **Lifecycle fragility**: update hang, restart wedge, auth fingerprint mtime

**So với OpenClaw**: Hermes ship faster (3 releases vs 2), focus UX polish. OpenClaw fix memory leak/stall nghiêm trọng hơn, A2A/subagent advanced hơn.

---

## 4. 🔧 Hướng kỹ thuật chung

**1. MCP ecosystem bùng nổ:**
- Hermes: tool args drop bug (#148459), plugin catalog expansion
- ZeroClaw: MCP bridge improvements
- NanoClaw: WebRouter MCP, turn traces không cần external backend
- Qwen-Paw: MCP schema validation crash (Gemini `deprecated` keyword)

**2. Lifecycle reliability top priority:**
- Hermes: update obligation, restart settle
- OpenClaw: Git credential loss, npm update downtime 19 min
- ZeroClaw: sops_dir silent failure, Slack socket death

**3. Credential/security hardening:**
- ZeroClaw: scoped HTTP/SSH/TOTP, write-only WebUI, emergency stop enforcement
- Qwen-Paw: credential redaction, shell approval
- OpenClaw: credential migration deletes .env refs

**4. Memory/performance optimization:**
- OpenClaw: streaming reply leak, agent run leak, Codex session leak
- NanoClaw: lean tasks (token saving), admission control
- Hermes: bounded control reads, 413 token cap retry

**5. Multi-modal expansion:**
- NanoClaw: voice replies offline
- Qwen-Paw: video fallback 403 handling
- Hermes: plugin tool Desktop window embed

---

## 5. 🎯 Điểm khác biệt

### **Hermes vs OpenClaw**

| | Hermes | OpenClaw |
|---|--------|----------|
| **Focus** | Desktop UX polish, plugin ecosystem | Multi-agent (A2A), memory leak fixes |
| **Velocity** | Rất cao (30 PRs/ngày) | Trung bình (batch releases) |
| **Platform** | Multi-platform chín | Docker macOS overlay corrupt |
| **Pain** | Complexity tax, context compaction | Update process unreliable, 19 min downtime |

### **ZeroClaw - Security-first**

- Emergency stop enforcement phase 1 (#12797): daemon own state, gate tool calls, OTP resume
- Credential stack phức tạp nhất: scoped grants, vault integration, write-only WebUI
- Community contribute nhiều (30+ open PRs substantial), RFC/decision map formal

### **NanoBot - Craft level cao**

- Liquid Glass aesthetic (#7119), collapsible bubbles
- UI polish micro-level: alignment 49.5rem, translucent orange, pin topics
- Test stability focus (races, wheel isolation)
- Community engagement thấp nhưng quality (desktop shell proposal)

### **NanoClaw - Extensibility first**

- Hook system dominant: turn-lifecycle registry, env contributor, delivery adapter
- Pluggable everything: scheduler admission, session storage, error sink
- Offline-first: voice offline, turn traces local
- Automation focused: lean scheduled tasks, delivery fallback

### **Qwen-Paw - Bug factory**

- 30 bug fix PRs cùng lúc: Gemini schema, backup timestamps, navigation
- Edge case nhiều: iteration skip summary, video 403 không retry, timezone mismatch
- Quality report tốt: @0204zll, @li8380 repro chi tiết
- Security conscious: credential redaction, shell approval

### **IronClaw - Dying**

- 91 ngày freeze, 72 ngày không release
- Chỉ bot hoạt động (MiniMax model discovery)
- Cộng đồng lo bỏ rơi, zero maintainer response
- NEAR.com kill opensource?

---

## 6. 🌱 Mức độ trưởng thành cộng đồng

**Tier 1 - Mature:**
- **Hermes**: 20 comments/issue, detailed pain points, active triage
- **ZeroClaw**: RFC/decision map, 30+ community PRs, formal process

**Tier 2 - Growing:**
- **OpenClaw**: production feedback (30 agents Gateway stall), 24/7 deployment pain
- **NanoClaw**: batch contributor (@barnuri, @glifocat), hook system adoption

**Tier 3 - Small but healthy:**
- **NanoBot**: 0-3 comments, quick fix, low noise
- **Qwen-Paw**: quality bug reports, repro chi tiết

**Tier 4 - Struggling:**
- **PicoClaw**: 0 reaction, dọn backlog, drop features
- **IronClaw**: 0 maintainer response, cộng đồng lo sợ
- **NullClaw**: không tồn tại

---

## 7. 📈 Tín hiệu xu hướng

### **1. MCP standardization sắp đến**

Mọi dự án đều gặp MCP bugs (schema, args drop, SSE). Cần spec chặt chẽ hơn hoặc reference implementation.

### **2. Credential management phức tạp hóa**

ZeroClaw dẫn đầu: scoped grants, vault, write-only UI. Trend này lan rộng (Qwen-Paw redaction, OpenClaw migration).

### **3. Lifecycle > Features**

Update/restart/auth reliability quan trọng hơn features mới. OpenClaw 19 min downtime không chấp nhận được production.

### **4. Offline-first comeback**

NanoClaw voice offline, turn traces local. Privacy concern và cost optimization.

### **5. Desktop shell demand tăng**

NanoBot #7125 desktop shell proposal. Browser tab/PWA không đủ: menu bar, notifications, global hotkey.

### **6. Multi-agent complexity wall**

PicoClaw drop multi-agent sau 10 tháng WIP. OpenClaw A2A task answer lost. Feature này khó làm đúng.

### **7. Consolidation sắp xảy ra**

IronClaw dying, NullClaw dead. Hệ sinh thái thu hẹp về 3-4 players mạnh (Hermes, OpenClaw, ZeroClaw, NanoClaw).

---

## 🎓 Kết luận chiến lược

**Hermes thắng thế velocity và ecosystem**, nhưng **OpenClaw/ZeroClaw theo sát với focus sâu** (multi-agent, security).

**NanoBot/NanoClaw** tập trung niche (craft UX, automation) thành công.

**IronClaw** cảnh báo: opensource không có maintenance model rõ ràng → chết.

Trend 2027: MCP mature, credential security tăng, lifecycle reliability critical, multi-agent chỉ dành cho player lớn.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw - 2026-12-11

## 1. Tóm tắt hôm nay

Release v2026.12.9-beta.3 ship 10/12. Main activity: fix lifecycle bugs (update, restart, auth). 30+ PRs merge attempt. High-priority crash/hang issues (#178359, #169844, #164315) still open từ tháng 10.

## 2. Releases

**v2026.12.9-beta.3** (10/12):
- Application preview tách Gateway (#217182)
- Device setup code admin-only (#215520)
- Memory leak fixes: streaming reply, agent run, Codex session (#216362, #216582, #217091, #217188)
- Session list performance cải thiện

**v2026.12.8** (10/12):
- 150 commits, 115 PRs, 37 contributors
- Changelog + release notes dual format

## 3. Tiến độ dự án

### PRs chờ merge (quan trọng):

**P1 (Critical):**
- #218081: Web Push owner notifications fail khi roles configured
- #217697: RPC stall Gateway thread (1,048s across 1,094 stalls)
- #216025: A2A task answer lost khi subagent pause
- #217580: Subagent result lost sau restart

**P2 (High):**
- #218078: Credential migration deletes .env refs
- #216674: Windows Gateway fails sau Git switch (19 min downtime)
- #215381: Remove Dreaming (refactor lớn, XL size)

### Xu hướng:
- Lifecycle reliability: restart, update, auth recovery
- Memory/performance: leak fixes, stall reduction
- Multi-agent: A2A, subagent handoff

## 4. Điểm nổi bật cộng đồng

**Top issues theo comment:**

1. **#178359** (46 cmt): `doctor --fix` hang 15+ min macOS
2. **#148707** (24 cmt): Reply lost khi session displaced (2026.9.4 regression)
3. **#150238** (21 cmt): Context budget cho Skill Workshop oversized sessions
4. **#181662** (19 cmt): npm update downtime grows mỗi release (19 min idle)

**User pain points:**
- Update process unreliable (Windows hang, Git credential loss)
- Context/memory management (oversized sessions, leak)
- Multi-channel stability (WhatsApp, Telegram message drop)

## 5. Ổn định & Bugs

### P0 (Blocker):
- #164315: macOS kernel page table leak wedge host
- #169844: Windows update hang, task disabled
- #139214: SQLite corrupt Docker macOS overlay

### P1 (Critical):
- #178359: doctor hang
- #153453: WhatsApp reply wait recovery
- #148707: Reply loss session displacement

### Patterns:
- **Platform-specific**: macOS kernel issue, Windows scheduled task
- **Lifecycle**: update, restart, auth refresh fail paths
- **Storage**: SQLite corruption, cold storage count loss

## 6. Yêu cầu tính năng

**P2 Features:**
- #202488: Browser takeover cho login/CAPTCHA (3 👍)
- #209246: Voice note audio native (Gemini)
- #97993: CarPlay support iOS (4 👍, closed stale)

**Plugin/Extension:**
- #217130→#217131: Plugin scribes Knowledge tab
- MCP bridge improvements (#201195 fixed)

## 7. Phản hồi người dùng

**Pain từ production:**
- Multi-agent Gateway (30 agents): main thread stall 1,048s (#217697)
- 24/7 deployment: worker churn leak (#164315)
- Telegram automation: message drop (#160762)
- Cron reliability: MCP server loss (#218034→#218057)

**Usability:**
- Update success reported, SMS plugin lost (#217883)
- Error notices offline broken (#216575→#216597)
- Automation edit requires admin chat (#217568)

## 8. Backlog & Roadmap

**High priority queue:**
- Lifecycle stability: update, restart, auth paths
- Memory management: leak fixes, compaction
- Multi-agent: A2A handoff, subagent lifecycle

**Long-term refactor:**
- Dreaming removal (#215381)
- Native ACP /compact (#218077)
- Plugin scribe extensibility (#217131)

**Deferred/closed stale:**
- CarPlay (#97993)
- Voice native audio (#209246 reopen)

---

**Trend:** Focus shift lifecycle reliability sau nhiều production incident. Memory leak + stall fixes dominant. Feature work slow, maintenance mode.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot ngày 2026-12-11

## 1. Tóm tắt hôm nay

Ngày làm việc tập trung vào **UI/UX polish** và **stability fixes**. 16 PRs merged, không có release. Core team dọn dẹp code và fix regression từ redesign Reasoning Shell (#7102). Cộng đồng đề xuất desktop shell cho WebUI.

---

## 2. Releases

Không có release.

---

## 3. Tiến độ dự án

### PRs merged chính (16 total)

**UI/UX improvements:**
- **#7119**: Redesign Token Usage với "Liquid Glass" aesthetic, hiển thị 400 ngày telemetry từ `llm_usage.sqlite3`
- **#7122**: Collapsible user message bubble - loại bỏ padding thừa, stacked edge thành interactive toggle
- **#7118**: Hiển thị project activity (running/unread) trực tiếp trong Chats panel khi group by Project
- **#7110**: Project folders dùng translucent orange fill khi session cần attention
- **#7112**: Pin topics trong Active topics panel, giữ qua 8h TTL và restart
- **#7114**: Align Reasoning Shell width với thread composer column (49.5rem)

**Bug fixes:**
- **#7117**: Ẩn disabled channel tabs chỉ có archived chats
- **#7116**: Isolate activity scrollport từ thread viewport (fix scroll conflict sau #7102)
- **#7126**: Giữ unread tool results ra khỏi retry summary (fix archive-budget hang)
- **#7106**: Preserve OAuth refresh resource qua restart cho MCP servers

**Infrastructure:**
- **#7115**: Xóa dead code, unused projections, retired UI assets (Python gateway, WebUI, TUI)
- **#7091**: Move turn address resolution ra khỏi agent delivery
- **#7123**: Fix activity wheel startup và tooltip focus races trong tests
- **#7102**: Redesign Reasoning Shell thành Git-History Trajectory (đã merge 2026-12-10)

**Docs:**
- **#6752**, **#6746**: Update README badges và latest release links

### Xu hướng

- **Polish phase**: Nhiều micro-improvements sau major redesign (#7102)
- **Stability focus**: Fix regressions và test races
- **Code health**: Cleanup dead code, refactor routing

---

## 4. Điểm nổi bật cộng đồng

### #7125 - Desktop shell proposal (2 comments)
**@linjiejim** đề xuất open-source desktop shell cho WebUI:
- Menu bar status
- Notifications
- Global hotkey
- Cross-platform (macOS, Windows, Linux)

Chờ team feedback về direction. User muốn build trước khi start.

### #7121 - Overlapping row highlights (3 comments)
**@d1ago** báo cáo UI bug: background highlights trong file browser overlap adjacent rows. Team đang điều tra.

---

## 5. Ổn định & Bugs

### Bugs đang mở
1. **#7121**: File browser row highlights overlap
2. **#7120**: Error sau ~410 commands, 110 queries với Game-Anything harness: `Task interrupted before response generated`
3. **#7124**: CLI `--version`, `--help`, `gateway status` load toàn bộ gateway runtime (~2s startup trên macOS arm64)

### Bugs đã fix
- **#7107** ✅: Per-conversation `x-session-affinity` cho OpenAI-compatible gateways (Magpie)
- **#7117** ✅: Disabled channel tabs với archived chats
- **#7116** ✅: Activity scrollport wheel/touch isolation
- **#7126** (open): Unread tool results trong retry summary

---

## 6. Yêu cầu tính năng

### #7125 - Desktop shell
Features đề xuất:
- Menu bar integration
- System notifications
- Global keyboard shortcuts
- Lightweight wrapper cho existing WebUI

Motivation: Browser tab/PWA không làm được những thứ này, cần native app.

---

## 7. Phản hồi người dùng

### Positive signals
- Liquid Glass redesign (#7119) - elevated craft level
- Pin topics feature (#7112) - giải quyết multi-day task workflow
- Activity indicators (#7118, #7110) - visual feedback tốt hơn

### Pain points
- **#7120**: Session crash sau heavy usage (410 commands)
- **#7124**: CLI tool slow startup (2s cho `--version`)
- **#7121**: Visual glitches trong file browser

### Engagement
- Low comment counts (0-3) - issues được triage/fix nhanh
- Community proposals (#7125) - user muốn contribute

---

## 8. Backlog & Roadmap

Không có roadmap công khai rõ ràng trong data, nhưng infer được priorities:

**Short-term (đang làm):**
1. Fix regressions từ Reasoning Shell redesign
2. UI polish - alignment, spacing, visual feedback
3. Stability - test races, crash scenarios
4. Performance - CLI startup time

**Potential next:**
- Desktop shell (#7125) nếu team approve direction
- MCP OAuth stability (#7106 merged, nhưng có thể còn edge cases)
- File browser UI fixes (#7121)

**Code health ongoing:**
- Dead code removal (#7115)
- Routing refactor (#7091)
- Test stability (#7123)

---

## Tổng kết

Ngày **polish và stabilize** sau major UI redesign. Team responsive - 13/16 PRs merged trong ngày. Focus: micro-improvements, regression fixes, code cleanup. Community engagement thấp nhưng quality cao (desktop shell proposal). Không có breaking changes hay major releases.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo ZeroClaw ngày 2026-12-11

## 1. Tóm tắt hôm nay

Ngày bận rộn với 4 PR merged, tập trung vào tính năng built-in skills và sửa lỗi critical. Activity chính: đóng các PR liên quan config schema, Slack socket mode, và session picker UI. Nhiều PR lớn vẫn pending review (credential management, security enforcement).

## 2. Releases

Không có release mới.

## 3. Tiến độ dự án

### Merged hôm nay:
- **#13203**: Built-in skills giờ opt-in qua `builtin_skills` flag trong runtime profile. Mặc định tắt, tránh mỗi agent tự động load `zeroclaw-docs` guide
- **#13192**: Fix `zeroclaw config schema --path` - trước đây in cả 2MB schema thay vì fragment được request
- **#13133**: Slack Socket Mode liveness detection - trước đây connection chết im lặng 28h không phát hiện
- **#12968**: Session picker hiện topic summary ngắn, dễ nhận diện conversation

### PR đáng chú ý đang pending:

**Security/Critical (risk:high):**
- **#12797**: Emergency stop enforcement trong daemon - phase 1 của #9390. Hiện tại `zeroclaw estop` ghi file nhưng runtime không đọc. PR này làm daemon own estop state, gate mọi tool call, thêm OTP cho resume
- **#9440**: Emergency stop gate cho từng tool call - related với #12797
- **#11868**: Fix agent gọi tool lặp lại trước dispatch, giữ closeout prompt
- **#13120**: `glob_search` bypass allowed-root check với pattern `~/` hoặc drive letter Windows

**Credential Management stack (tác giả @CastelloBrancoTecnologia):**
- #12408: WebUI manage scoped HTTP credentials
- #12490: Support Authorization Token credentials  
- #12481/#12482: Provision credentials trong OpenBao/cloud vaults
- #12659: SSH password/TOTP scoped authentication
- #12596: Browser credential scoping riêng username/password và TOTP

Cả stack này blocked chờ maintainer review, phụ thuộc lẫn nhau (dependency chain).

**Channels:**
- **#11911**: Preserve tool results completed, reuse bounded recovery
- **#11874**: Progress reporting cho agent turns dài
- **#11847**: Native Rust XMPP channel với optional OMEMO

**Tools:**
- **#11869**: Task-owned SSH transport reuse (opt-in)
- **#12438**: Native Rust SSH task broker
- **#12695**: WebDAV operations scoped
- **#12241**: Deferred tool list giữ stable khi activate

## 4. Điểm nổi bật cộng đồng

**Top interaction issues:**

- **#12373** (6 comments): Write-only WebUI credential management - feature request từ @CastelloBrancoTecnologia. Có development decision map chi tiết, đang chờ RFC vote

- **#9779** (9 comments, priority:p1): `sops_dir` documented default không honored bởi daemon → SOPs không load im lặng. Bug cũ từ 2026-08-06, nhiều thảo luận nhưng chưa fix

- **#10828** (priority:p1, risk:high): OpenAI device auth endpoint 404 - `zeroclaw auth login --device-code` dùng endpoint obsolete. Impact lớn vì chặn authentication flow

## 5. Ổn định & Bugs

**Critical bugs open:**

1. **#9779** (sops_dir): SOPs không load, không có error/warning. Silent failure nguy hiểm cho production
2. **#10828** (OpenAI auth): Device code flow broken hoàn toàn, 404 error
3. **#9661** (Gmail Push): Acknowledged webhooks nhưng dropped messages - race condition giữa listener channel

**Fixed hôm nay:**
- Slack Socket Mode silent connection death (28h observed outage)
- Config schema CLI output sai
- Session picker thiếu context

## 6. Yêu cầu tính năng

**Requested features:**

- **#12373**: Write-only credential management trong WebUI - operator không xem được secret sau khi lưu, chỉ scope/grant access
- **#13197** (closed/merged): Tắt built-in `zeroclaw-docs` skill theo default - done
- **#12899** (closed): `/agent/<alias>/new` route để start conversation mới - done

**Feature trends:**
- Credential management ecosystem đang xây phức tạp: scoped grants, vault integration, write-only WebUI
- Security hardening: emergency stop, approval flows, SSH/WebDAV scoping
- UX improvements: progress reporting, session summaries, voice support

## 7. Phản hồi người dùng

**Pain points từ issues:**

- Silent failures (sops_dir, Slack socket) → yêu cầu observability tốt hơn
- Auth flow broken (OpenAI device code) → critical cho onboarding
- Built-in skills pollute agent context → đã fix bằng opt-in

**Positive signals:**
- Community đóng góp nhiều PR (30+ open PRs với substantial features)
- Detailed design discussions (RFC, development decision maps)
- Quick response trên UI/UX issues (session picker, /new route merged trong vài ngày)

## 8. Backlog & Roadmap

**Từ PR labels và discussions:**

**Phase-based work:**
- Emergency stop enforcement: phase 1 (#12797) đang review, phase 2+ chưa define rõ
- Runtime split: #13243 là phase 2a - refactor announcement delivery ra khỏi cron scheduler

**Blocked/paused:**
- #12517: Extended credential catalog paused pending RFC #12422 decision
- #12459: Browser voice cho OIDC sessions - labeled `do-not-merge`, status:blocked

**Infrastructure focus:**
- Landlock tests pin Ubuntu 24.04 (CI stability)
- SQLite upgrade mà không waive advisory (#12322)
- Docker shell container cleanup on timeout (#12714)

**Testing emphasis:**
- Nhiều PR có test coverage expansion (glob_search symlink test #13114)
- Install script dry-run validation (#13257)

---

**Nhìn chung:** Dự án mature, nhiều contributor active. Focus đang shift sang security hardening và credential management system phức tạp. Có technical debt cũ (silent failures) chưa clear, nhưng velocity cao trên features mới.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 11/12/2026

## 1. Tóm tắt hôm nay

Ngày dọn dẹp backlog. Đóng 3 PR cũ (enhancement multi-agent, CI schedule, WhatsApp proxy) không merge. Mở 1 PR fix bug WhatsApp native (lỗi 405 Client Outdated).

## 2. Releases

Không có.

## 3. Tiến độ dự án

**Đóng PR:**
- **#423** - Multi-agent collaboration framework (WIP từ tháng 2) → Đóng không merge. Có vẻ bị bỏ hoặc approach không phù hợp
- **#2516** - Disable scheduled sync-rebase CI trigger → Đóng. Có thể workflow này gây phiền hoặc không cần thiết
- **#2284** - WhatsApp proxy support (mở từ tháng 4) → Đóng không merge sau 8 tháng. Feature không được ưu tiên

**Mở PR:**
- **#3488** - Fix WhatsApp native 405 error → Bug cấp bách, vừa mở

**Xu hướng:**
- Dọn backlog cũ, cắt tính năng không priority
- Focus vào ổn định WhatsApp channel (đóng proxy PR, mở bug fix PR cùng ngày)

## 4. Điểm nổi bật cộng đồng

Không có interaction đáng kể. Các PR đóng và mở đều 0 reaction. Activity thấp hoặc team nhỏ.

## 5. Ổn định & Bugs

**Bug đang fix:**
- **WhatsApp Native 405 Client Outdated** (#3488) - Lỗi client version cũ, WhatsApp API reject. Bug này chặn người dùng WhatsApp native mode

**Vấn đề khác:**
- Proxy support cho WhatsApp bị drop (#2284) - Người dùng ở môi trường firewall/restricted network không được support

## 6. Yêu cầu tính năng

Không có feature request mới. 

Feature bị drop:
- Multi-agent collaboration framework (#423)
- WhatsApp proxy (#2284)

## 7. Phản hồi người dùng

Không có comment hoặc discussion trong data. Community engagement rất thấp.

## 8. Backlog & Roadmap

Không có thông tin roadmap.

**Dự đoán:**
- Short-term: Fix WhatsApp 405 bug (#3488)
- Trend: Thu hẹn scope, drop feature phức tạp (multi-agent), focus ổn định core channels

**Red flag:** 
- Multi-agent PR WIP 10 tháng rồi drop → Có thể team size nhỏ hoặc thiếu resource cho feature lớn
- Community interaction 0 → Dự án nội bộ hoặc user base nhỏ

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw ngày 2026-12-11

## 1. Tóm tắt hôm nay

Có 1 issue mới (#4665) đề xuất tích hợp Supermemory cho semantic search. 29 PRs được merge (chủ yếu từ batch #3902-#3940 và #4034-#4235), thêm voice replies, turn traces, lean tasks, flows, và nhiều hooks mở rộng. 1 PR image refresh (#4664) đóng.

## 2. Releases

Không có release chính thức. PR #4664 cập nhật agent image từ `v2026.11.0` lên `v2026.11.0-20261210T1002` (hardened build mới).

## 3. Tiến độ dự án

**Merged PRs - Tính năng lớn:**
- **#3938**: Voice replies skill - agent trả lời bằng giọng nói, offline mặc định
- **#3939**: Turn traces - lưu chi tiết tool calls từng turn vào DB trung tâm, không cần external backend
- **#3932**: Lean tasks - scheduled task chạy với context tối thiểu, tiết kiệm token khi dùng local/small model
- **#3933**: Flows - pre-task script dạng graph thay vì Bash file lớn
- **#3940**: Slack collapsible sections - hiển thị `send_card` sections dạng Block Kit, collapse logs dài
- **#3936**: Telegram live progress - hiển thị "Working on it…" trong lúc agent xử lý turn dài

**Merged PRs - Hooks & Extensibility:**
- **#3904**: Turn-lifecycle hook registry - attach behavior mà không sửa `poll-loop.ts`
- **#3903**: Pluggable scheduler admission - giới hạn concurrent containers cho scheduled tasks
- **#3922**: Per-session container log sink - giữ stderr sau khi container exit
- **#3924**: Delivery fallback skill - retry send trên channel khác khi channel chính fail
- **#3902**: `registerEnvContributor` seam - inject env vào container không cần sửa core
- **#3934**: Operational error sink - observe host plumbing failures

**Merged PRs - Fixes:**
- **#4220**: Log prints error cause chain và fields thay vì `{}`
- **#4221**: Agent-runner crash prints stack + causes
- **#4660**: Recover Claude chat sau safeguard refusal (refusal không giữ session stuck)
- **#4235**: Scheduled task starts đúng due time, không đợi 60s sweep tick
- **#4219**: OpenCode prioritize current MiniMax models (M3.1-Flash, M3)
- **#4049**: Setup không fail khi corepack cũ trên PATH
- **#4034**: OneCLI payload tests không phụ thuộc caller's env

**Open PRs - Feature:**
- **#4600**: WebRouter tool skill (search + read web qua local MCP)
- **#4650**: Linear Agents API mode (opt-in `LINEAR_MODE=agent-sessions`, không answer mọi comment)

**Open PRs - Fixes:**
- **#4288**: Verify count webhook Slack là setup (không chỉ Socket Mode)
- **#4567**: Update backup tag với `tag.gpgSign` disabled (fix prepare fail)
- **#4484**: Update check snapshot space trước khi stop service

**Merged PRs - Docs/Infra:**
- **#4327**: Rewrite README - 49/183 claims cũ sai, giờ đúng với main
- **#3734**: CI reconcile PR labels không duplicate classifications
- **#3144**: Webhook bind address configurable qua `WEBHOOK_HOST` (default `0.0.0.0`)

## 4. Điểm nổi bật cộng đồng

**Issue #4665** (mới hôm nay): @muskanships đề xuất Supermemory integration - semantic search cho agent chats thay vì grep. Chưa có phản hồi.

Batch merge lớn (29 PRs từ @barnuri và @glifocat) cho thấy team đang ship backlog sau khi hoàn thiện hook system.

## 5. Ổn định & Bugs

**Open bugs quan trọng:**
- **#3951**: Linux rmSync fail trên Docker root-owned mounts - `collectTasks` log error 1 lần/phút
- **#4566**: Update fail khi git `tag.gpgsign` enabled - đã có fix PR #4567

**Fixed bugs (merged):**
- Safeguard refusal brick session (#4660)
- Scheduled task late start (#4235)
- Log lost error causes (#4220, #4221)
- Corepack version conflicts (#4049)

## 6. Yêu cầu tính năng

**#4665** (mới): Supermemory tool - semantic search past agent chats, search by meaning thay vì grep

**Open feature PRs:**
- WebRouter (#4600) - web search + page read
- Linear Agents API (#4650) - mention/assign thay vì auto-reply
- Voice replies (#3938 - merged)
- Turn traces (#3939 - merged)

## 7. Phản hồi người dùng

Không có discussion mới. Issue #4665 là community contribution từ Supermemory team, chưa có engagement.

Merged PRs show team đáp ứng nhu cầu:
- Offline voice (privacy concern)
- Local turn traces (không muốn external service)
- Lean scheduled tasks (cost/token optimization)
- Delivery fallback (reliability khi 1 channel down)

## 8. Backlog & Roadmap

Không có roadmap công khai trong data.

**Inferred priorities từ recent merges:**
1. **Extensibility first**: Hook system (turn-lifecycle, env contributor, log sink, delivery adapter) thay vì hardcode features
2. **Resource efficiency**: Lean tasks, container admission control
3. **Observability**: Turn traces, session logs, error cause chains
4. **Multi-modal**: Voice replies merged, voice inbound mentioned trong #3938
5. **Multi-channel reliability**: Delivery fallback

**Open work còn lại:**
- WebRouter MCP (#4600)
- Linear Agents API (#4650)
- 3 bug fixes (#3951, #4566->#4567, #4288)
- Supermemory integration (#4665)

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

Không có hoạt động trong 24 giờ qua.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# Báo cáo IronClaw - 2026-12-11

## 1. Tóm tắt hôm nay

Dự án im lặng nghiêm trọng. Issue #8177 đặt câu hỏi về tình trạng bỏ rơi: 91 ngày không commit, 72 ngày không release. Chỉ có 1 PR bot (#8178) fix model discovery cho MiniMax. Cộng đồng bắt đầu lo ngại về sự sống còn của dự án.

## 2. Releases

Không có release mới. Release cuối `v1.4.1` cách đây 72 ngày (2026-09-29).

## 3. Tiến độ dự án

**Trạng thái nguy hiểm:**
- Main branch đóng băng 91 ngày (commit cuối 2026-09-10)
- Chỉ 1 PR trong 24h: #8178 (bot tự động) - thêm nút "Fetch models" cho MiniMax provider
- Issue #365 đóng sau 9 tháng mở - đề xuất dùng install.cat cho installer đơn giản hơn

**Xu hướng:**
- Maintenance gần như dừng hẳn từ Q3/2026
- Không có hoạt động từ maintainer chính thức
- Chỉ có automation bot còn hoạt động

## 4. Điểm nổi bật cộng đồng

**Issue #8177 - câu hỏi về tình trạng dự án:**
- Không có phản hồi từ team sau 24h
- Người dùng @Westixy tổng hợp số liệu cho thấy dự án có dấu hiệu bị bỏ rơi
- 0 bình luận, 0 tương tác từ maintainers - tín hiệu xấu

Cộng đồng đang chờ câu trả lời về tương lai dự án.

## 5. Ổn định & Bugs

PR #8178 fix bug nhỏ:
- MiniMax provider có API tương thích OpenAI
- Settings UI ẩn nút "Fetch models" do registry báo không hỗ trợ
- Thực tế MiniMax có endpoint `/v1/models` hoạt động tốt
- Fix: cho phép model discovery cho MiniMax

Bug không nghiêm trọng, thuộc dạng quality-of-life improvement.

## 6. Yêu cầu tính năng

Không có feature request mới trong 24h.

Issue #365 (đóng) đề xuất cải thiện DX:
- Thay thế installer scripts phức tạp bằng install.cat
- Đơn giản hóa README
- Không rõ đã được merge hay từ chối

## 7. Phản hồi người dùng

**Mối lo ngại chính:**
- NEAR.com có đang kill opensource maintenance không?
- Dự án chuyển sang closed-source/commercial?
- Team chuyển focus sang việc khác?

**Không có:**
- Phản hồi từ maintainers
- Roadmap update
- Transparency về tình trạng dự án

## 8. Backlog & Roadmap

**Không có thông tin roadmap.**

**Tình hình hiện tại:**
- Backlog không được xử lý
- PRs không được review
- Issues không có phản hồi

**Dấu hiệu nguy hiểm:**
- 3 tháng không có hoạt động phát triển thực sự
- Chỉ còn automation hoạt động
- Zero communication từ team

**Khuyến nghị cho users:**
- Cân nhắc fork nếu muốn tiếp tục phát triển
- Tìm alternatives
- Chờ official statement từ NEAR/maintainers

---

**Kết luận:** IronClaw đang trong giai đoạn nguy kịch. Cần transparency từ team về tương lai dự án.

</details>

<details>
<summary><strong>Qwen-Paw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# Báo cáo QwenPaw 2026-12-11

## 🎯 Tóm tắt hôm nay

Ngày bùng nổ bug fix với 30 PR sửa lỗi đa dạng: từ Gemini schema validation, backup file timestamps, đến session navigation. Cộng đồng report loạt edge case về iteration limits, credential leakage, và video fallback. Không có release mới.

## 📦 Releases

Không có.

## 🚀 Tiến độ dự án

**PR chính (30 open, 3 closed):**

- **#9196** (M): Fix Gemini provider crash khi MCP tool schema có `deprecated: true` → strip unsupported keywords
- **#9187** (XL): Stabilize message navigation - fix duplicate/missing messages khi streaming + pagination
- **#9171** (XXXL): Fix channel reload stall (#9099) - relax SHA check, scope config reloads
- **#9154** (XXL): Pluggable session storage - cho phép thay SQLite bằng backend khác
- **#9132** (L): Redact credentials trong agent output/provider lists
- **#8935** (XXL): Llama-server lifecycle - adopt running server, bind to job, persist metadata
- **#8787** (XXXL): Plugin theme system - expose semantic color roles + harden lifecycle

**Xu hướng:**

- Security hardening: credential redaction, outbound shell approval (#9190, #9132)
- Stability fixes: backup timestamps, reload logic, tool schema validation
- UX polish: message navigation, MCP tool permissions (#9191), native OAuth presets

## 💬 Điểm nổi bật cộng đồng

**#9195** (1 comment): User @li8380 report iteration limit skip final summary - chỉ show "Max iterations (100) reached", không có tóm tắt task

**#9194** (1 comment): Gemini crash với MCP schema có `deprecated/patternProperties/exclusiveMinimum` → validation error. Fixed trong #9196

**#9191** (1 comment): UX pain - MCP Tools panel đóng mỗi lần flip switch, phải scroll lại liên tục

**#9119** (2 comments): Agent burn free quota - explore 25 bước (which/--help/read source) trước khi chạy CLI, dù AGENTS.md đã yêu cầu "execute directly"

## 🐛 Ổn định & Bugs

**Channel reload:** #9171 fix 2 root cause của #9099 - SHA check quá strict, reload scope không đúng

**Backup:** #9026, #9050 - file có mtime trước 1980 crash ZIP writer → clamp về 1980-01-01

**Tool parsing:** #9052 - streamed tool call bị split across deltas → không parse được → drop markup

**Video fallback:** #9186 - provider 403 "video_not_available" không trigger retry → task fail liên tục

**Session storage:** #9184 - backup success dù staging worker fail write workspace file

**Cron:** #9188 - repeat-until schedule reject UTC deadline + local start (timezone mismatch)

**Navigation:** #9187 - consecutive sends + streaming gây duplicate/missing messages

**Gemini:** #9194 - MCP schema keywords `deprecated/patternProperties/exclusiveMinimum` crash validation

**JSON parsing:** #8917, #8915, #8905 - trailing prose brackets, unbalanced spans, negative array indices

## ✨ Yêu cầu tính năng

**#9143** (1 comment): Proposal - remote tool execution cho QwenPaw Runtime (tách Agent Runtime khỏi tool execution env)

**#9130** (1 comment): Migrate shared workspace → Hub team Runtime (team member dùng account riêng, access team Runtime qua auth)

**#9070** (2 comments): Isolate harness files vào `.qwenpaw/` folder thay vì pollute project root

**#9191**: Auto-close MCP Tools panel sau mỗi switch → đề xuất keep open

**#8628**: Model fallback metadata - add `model_used/model_requested/fallback_reason/models_tried` vào response

## 💡 Phản hồi người dùng

**Pain point:** Agent burn quota bằng aggressive exploration (#9119) - user muốn "execute directly" mode

**Pain point:** MCP UX - panel đóng liên tục khi config tools (#9191)

**Pain point:** Iteration limit skip summary (#9195) - chỉ show lý do stop, không tóm tắt task

**Bug report quality cao:** @0204zll, @li8380, @xiaoyesoso report với repro step chi tiết, source revision, environment

## 📋 Backlog & Roadmap

**In progress:**

- Plugin theme system (#8787) - 60+ semantic color roles
- Pluggable session storage (#9154) - allow replace SQLite
- Remote tool execution (#9143) - separate agent/tool envs
- Team Runtime migration (#9130) - shared workspace → Hub

**Merged/closed today:**

- #9193: CI fix console locale
- #9094: Drain pathless history stores
- #9050: Clamp ZIP timestamps
- #9088: Browser timeout=0 preservation
- #9110: Website Next.js migration
- #9144: Docs issue (invalid)
- #9126: Iteration bypass (invalid/duplicate of #9195)
- #8979: chats.json registration (closed)

**Security focus:** Credential redaction (#9132), shell approval (#9190), video fallback (#9186)

**Desktop bugs:** Windows path truncate (#8967/#9189), Chinese date format, markdown table clip

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*