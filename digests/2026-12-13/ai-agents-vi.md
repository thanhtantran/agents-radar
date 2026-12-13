# Bản tin Hệ sinh thái Hermes Agent 2026-12-13

> Issues: 159 | PRs: 500 | Dự án: 9 | Thời gian tạo: 2026-12-13 02:00 UTC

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

# Báo cáo Hermes Agent - 2026-12-13

## 1. 🎯 Tóm tắt hôm nay

Phát hành patch v1.0.3 ổn định 372 PR. Hoạt động tập trung fix voice/GPT-Live bugs, tối ưu desktop performance, cải thiện MCP/plugin catalog. Nhiều PR chờ review về sessions, desktop UI, gateway scalability.

## 2. 📦 Releases

**v1.0.3** (2026-12-12):
- Patch release tổng hợp 372 PR từ v1.0.2
- Build đầy đủ: macOS (ARM/Intel), Windows (Store/standalone), Linux AppImage, Docker, Hermes Cloud
- Note: Windows Store users v1.0.0-v1.0.2 cần quy trình đặc biệt khi update

**Canary builds**: 
- `canary.20261212T203744Z-v1.0.3`: red (7 jobs failed, #163973 tracking)
- `canary.20261212T065149Z-v1.0.2`: build thành công trước đó

## 3. 🚀 Tiến độ dự án

### Voice & AI Model Support
**#168990** [OPEN] - GPT-Live chuyển `gpt-live-1` → `gpt-live-1.1` cho cả API key và ChatGPT subscription  
**#168914** [OPEN] - Voice-only call tạo chat transcript, persist spoken lines  
**#168875** [OPEN] - GPT-Live append bị reject, cần wire `session/delegation.context.append`  
**#168816** [OPEN] - Support GPT-6.3 Astra Persistent mode + `-900k` variant  

### Desktop Performance
**#167992** [OPEN] - Typing lag 90-360ms với CJK IME trong long sessions (synthetic insertText 0-11ms → bottleneck DOM/rendering)  
**#146852** [OPEN] - Session switch block renderer 0.4-1.7s (forced synchronous layout)  
**#162028** [OPEN] - Transcript duplicate/reorder rows khi streaming  
**#168991** [OPEN] - CSS stability: ratchets, Classic shell freeze, layout CI, gateway-switch reset  

### Gateway & Scalability  
**#168783** [OPEN] - Idle gateway burn 24-29% CPU: 0.5s watcher + 2 pollers scan 46k-row state_meta  
**#168807** [OPEN] - `gateway attach --start` chờ 67s deadline trên parked profile → Desktop retry → load ≈10  
**#168049** [OPEN] - 11 profiles, mỗi `gateway tickets`/`attach` trả full boot maintenance → 44s burst  
**#147087** [OPEN] - SQLite connection leak: soft eviction không release context engine  

### MCP & Plugins
**#168829** [OPEN] - Fix MCP `2026-07-28` ping deprecation  
**#168654** [OPEN] - Persist schema cache cho profiles adopt live MCP connections  
**#168982** [OPEN] - Add `hlm` (Harbor Ledger Memory) plugin  
**#168976** [OPEN] - Add `kanban-board-context` plugin  

### Session Management
**#168974** [OPEN] - "Settle" idle conversations (không archive, fold trong sidebar)  
**#167090** [CLOSED] - Message queued khi turn đang chạy persist `active=0`, không render  
**#150103** [OPEN] - Desktop freeze khi `session.create` chạy inline 3min47s  

## 4. ⭐ Điểm nổi bật cộng đồng

**47 comments**: #127647 - Desktop idle resource burn tracker (CPU/GPU/memory)  
**46 comments**: #163973 - Canary v1.0.3 red (7 jobs)  
**27 comments**: #158538 - Proactivity: Hermes tự tạo scheduled jobs từ user mentions  

**Upvotes cao**:
- 👍9: #45935 - WhatsApp message template support (re-engagement ngoài 24h window)
- 👍4: #81159 - Preview pane Office docs (xlsx/docx/pptx)
- 👍4: #152798 - Unpinned sessions bị re-pin khi client khác start

## 5. 🐛 Ổn định & Bugs

### Critical/High Priority
**P1 #168959** - Root-owned PM lease directory block gateway sau restart → **#168960** [OPEN] fix  
**P2 #150871** - Desktop spellcheck suggestions không reach context menu (Windows)  
**P2 #156504** [CLOSED] - Telegram pooled connection timeout (fix: HTTP/1.1 KeepAlive)  
**P2 #150851** - Teams proactive cards fail: `activity_sender` removed trong SDK 2.1.1  

### Performance Issues  
- Desktop typing lag CJK IME (#167992)  
- Gateway idle CPU burn (#168783)  
- Session switch blocking (#146852)  
- Gateway attach 67s delay (#168807)  

### Platform-Specific
- Windows desktop inline media playback silent (#76834 [CLOSED])  
- macOS `av==18.1.0` crash on Python 3.14 (#161494 [CLOSED])  
- WhatsApp poll votes attributed to poll author, not voter (#74366 [OPEN])  

## 6. 💡 Yêu cầu tính năng

**Bot Mode & Group Chat**:
- #91329 - Manage group members từ Group settings  
- #138228 - CLI surface cho Bot Mode (groups.create/list/send exist, Desktop-only)  
- #150161 [CLOSED] - Add/remove member sau khi room created  

**UI/UX**:
- #96937 - Polish (pl) language support (3450 lines ready)  
- #81159 - Office docs preview (xlsx/docx/pptx)  
- #152998 - Kanban dependency edges giữa cards  

**Voice & Proactivity**:
- #158538 - Hermes tự schedule jobs từ mentions (flights, appointments, deadlines)  
- #45935 - WhatsApp message templates (24h window bypass)  

**Cross-platform Sessions**:
- #62780 - Canonical session across CLI/Desktop/TUI/Mobile/Telegram/Discord/IDE  

## 7. 👥 Phản hồi người dùng

### Pain Points
1. **Desktop performance** trong long sessions: typing lag, session switch lag, transcript glitches
2. **Gateway resource usage**: idle burn 24-29% CPU, parked profile delays
3. **Missing features**: Office preview, group management CLI, voice call transcripts
4. **Platform gaps**: WhatsApp templates, Teams SDK compatibility, Telegram retries

### Positive Signals
- Polish translation đã sẵn sàng (#96937)
- Community plugins mở rộng: HLM memory, kanban context, quality router, PLUR1BUS
- Voice features cải thiện: GPT-Live 1.1, voice-only chat transcripts

## 8. 📋 Backlog & Roadmap

### Immediate (Đang review/merge)
- Voice: GPT-Live 1.1, voice chat persistence, Hermes delegate answers
- Desktop: CSS stability, typing performance, spellcheck fix
- Gateway: PM ownership fix, MCP ping deprecation, session queue fix

### Short-term (Open PRs với P2/P3)
- Gateway scalability: idle CPU burn, attach delays, connection leaks
- Desktop performance: session switch lag, transcript streaming
- Plugin ecosystem: HLM, kanban context, quality router catalog entries
- Session management: settle/archive UX, cross-platform canonical sessions

### Medium-term (Feature requests + open issues)
- Proactivity system (#158538)
- Office docs preview (#81159)
- WhatsApp templates (#45935)
- Group chat CLI (#138228)
- Skill usage intelligence (#77057)

### Maintenance Debt
- Profile isolation gaps (#75996)
- Config key validator false warnings (#96715)
- Kanban respawn guard bypass (#62418)

---

**Xu hướng**: Dự án tập trung **stabilization** post-v1.0 (performance, bugs) song song **voice/AI features** (GPT-Live, Astra) và **plugin ecosystem**. Desktop performance là pain point lớn. Gateway scalability cần attention cho multi-profile deployments.

---

## So sánh hệ sinh thái chéo

# Báo cáo So sánh Hệ Sinh thái AI Agent - 2026-12-13

## 1. 🌐 Tổng quan hệ sinh thái

Hệ sinh thái AI agent đang ở giai đoạn **consolidation sau growth spurt**. Hermes Agent và OpenClaw là 2 cực chính (160+ issues, 500 PRs active), còn lại nhỏ hơn nhiều. Focus chung: **stability**, **performance**, **voice/realtime AI**.

**Pattern chung**: 
- Desktop/CLI UX polish
- Gateway/session scalability issues
- Voice AI integration race (GPT-Live, Astra)
- MCP/plugin ecosystem expansion

**Activity spike**: Hermes, OpenClaw merge batch lớn (v1.0.3, v2026.12.12). Các dự án nhỏ quiet hoặc maintenance mode.

---

## 2. 📊 Bảng so sánh hoạt động

| Dự án | Issues | PRs | Releases | Hot PRs (>5 comments) | Active Community | Phase |
|-------|--------|-----|----------|----------------------|------------------|-------|
| **Hermes Agent** | 159 | 500 | 3 (v1.0.3 mới) | 3 (desktop perf, canary red, proactivity) | 🔥🔥🔥 High | Stabilization |
| **OpenClaw** | 172 | 500 | 3 (beta v2026.12.12-beta.2) | 2 (iOS finish, failed reply UX) | 🔥🔥 Medium-High | Polish + Beta |
| **ZeroClaw** | 1 | 50 | 1 (v0.9.1) | 0 | 🔥 Low | Goal V1 development |
| **NanoBot** | 10 | 50 | 0 | 0 | ❄️ Minimal | Batch cleanup |
| **QwenPaw** | 9 | 13 | 0 | 0 | ❄️ Minimal | Infrastructure fixes |
| **PicoClaw** | 2 | 9 | 0 | 0 | ❄️ Minimal | Bug fixes |
| **NanoClaw** | 1 | 1 | 0 | 0 | ❄️ Dead | Container maintenance |
| **NullClaw, IronClaw** | 0 | 0 | 0 | 0 | 💀 Dead | No activity |

**Insight**: 2-tier ecosystem. Hermes/OpenClaw có traction thực, Zero có ambition lớn, còn lại survival mode hoặc dead.

---

## 3. 🎯 Vị thế Hermes Agent

### Điểm mạnh
1. **Community engagement lớn nhất**: 47 comments trên desktop perf issue, 46 trên canary red build
2. **Multi-platform mature**: macOS/Windows/Linux + Docker + Cloud
3. **Voice AI leadership**: GPT-Live 1.1, Astra integration, voice transcript persistence
4. **Plugin ecosystem**: HLM, kanban-board-context, quality router catalog đang mở rộng

### Pain points
1. **Desktop performance crisis**: 90-360ms typing lag CJK IME, 0.4-1.7s session switch
2. **Gateway scalability**: 24-29% idle CPU, 67s attach delay, connection leak
3. **Stability regressions**: v1.0.3 canary red (7 jobs failed)
4. **Tech debt**: transcript glitches, CSS ratchets, session queue bugs

### Vị trí
**Market leader** về feature breadth và community size, nhưng đang **firefight stability** post-v1.0. OpenClaw cạnh tranh sát nút về polish và iOS UX.

---

## 4. 🔧 Hướng kỹ thuật chung

### Xu hướng được nhiều dự án áp dụng

1. **Voice/Realtime AI** (Hermes, OpenClaw)
   - GPT-Live 1.1, Astra Persistent mode
   - Voice-only → chat transcript persistence
   - Delegation/session context append

2. **Gateway/Session scalability** (Hermes, OpenClaw, ZeroClaw)
   - Idle resource burn (Hermes 24-29% CPU, OpenClaw EC2 metadata poll)
   - Session lifecycle (OpenClaw settle/archive, ZeroClaw Goal V1)
   - Multi-profile isolation pain

3. **Desktop performance** (Hermes, OpenClaw)
   - Typing lag với CJK IME
   - Session switch blocking render
   - Layout thrashing, CSS stability

4. **MCP/Plugin standardization** (Hermes, OpenClaw)
   - Schema cache persistence
   - Deprecation migration (`2026-07-28` ping)
   - Plugin catalog expansion

5. **Security hardening** (OpenClaw, ZeroClaw, QwenPaw)
   - Shell injection prevention (literal args)
   - SSRF policy docs
   - Credential scoping

### Công nghệ stack
- **Backend**: Python/Rust mix (gateway), Node (desktop app - Hermes)
- **Storage**: SQLite (session/transcript), Postgres (cloud)
- **Channels**: Matrix, Telegram, Discord, WhatsApp, Slack
- **AI**: OpenAI, Anthropic, Bedrock, Codex

---

## 5. 🔀 Điểm khác biệt

### Chiến lược

| Dự án | Focus | Niche |
|-------|-------|-------|
| **Hermes** | Full-stack platform (Desktop + Cloud + Mobile + Channels) | Broad enterprise + consumer |
| **OpenClaw** | Multi-surface polish (iOS, CLI, Web) | Developer-first UX |
| **ZeroClaw** | Advanced orchestration (Goal V1 lifecycle, cost tracking) | Complex agent workflows |
| **NanoBot** | Lightweight (WebUI/TUI minimal) | Self-hosted, efficiency |
| **QwenPaw** | Infrastructure-first (network, binding, routing) | Stability over features |
| **PicoClaw** | Telegram-centric (fork của Hermes nhưng nhỏ hơn) | Telegram power users |

### Tính năng độc quyền

**Hermes**:
- Hermes Cloud hosted offering
- Windows Store distribution
- Proactivity system (#158538 - tự schedule jobs từ user mentions)

**OpenClaw**:
- Codex backend native (web search, subscription usage)
- FaceTime realtime consult
- Native iOS experience polish

**ZeroClaw**:
- Goal V1 (agent lifecycle với epoch supervision, deferred controls, accounting)
- Wazuh SIEM integration proposal
- Windows SCM service

**NanoBot**:
- Glass filter optimization (80K pixel → vài chục lần)
- TUI/WebUI shared provider catalog

### Cộng đồng

**Hermes**: 
- Lớn nhất, nhiều tương tác
- Pain: desktop perf complaints vocal
- Positive: plugin contributors mở rộng (HLM, kanban context)

**OpenClaw**:
- Developer-heavy
- iOS users active feedback (drafts, reactions, notifications)
- Docs-code drift complaints (4 doc bugs filed hôm nay)

**ZeroClaw**:
- Core contributors dominated (@vrurg 12-PR Goal V1 stack)
- Quiet user feedback
- Feature requests thoughtful (Wazuh với bounded scope)

**NanoBot, QwenPaw, PicoClaw**:
- Minimal/no community discussion
- Maintainer-driven
- Issues close nhanh, không có debate

---

## 6. 📈 Mức độ trưởng thành cộng đồng

### Tier 1: Mature (Hermes, OpenClaw)
- **Hermes**: 
  - 47-comment issue về perf → community pressure hiệu quả
  - Plugin ecosystem contributors bên ngoài core team
  - Polish language translation sẵn sàng (#96937)
  - Pain: regressions gây frustration (canary red, typing lag)

- **OpenClaw**:
  - iOS beta testers active feedback loop
  - Docs-first culture (4 doc PRs hôm nay)
  - First-time contributors merge nhanh (#219674 XL PR về failed reply UX)
  - Pain: Gateway mysteries gây confusion

### Tier 2: Growing (ZeroClaw)
- Core team strong (12-PR stack merge-ready)
- Outside feature requests thoughtful (#12447 Wazuh)
- Quiet feedback period (không có hot discussion)
- Needs: broader contributor base

### Tier 3: Survival (NanoBot, QwenPaw, PicoClaw)
- Maintainer-only commits
- Issues close nhanh, không có community uptake
- Feature requests (NanoBot TTS, PicoClaw AI/ML API) stale
- No roadmap public

### Tier 4: Dead (NanoClaw, NullClaw, IronClaw)
- Không có activity hoặc 1 PR container update
- Không có user signals

---

## 7. 🔮 Tín hiệu xu hướng

### Ngắn hạn (Q1 2027)

1. **Voice AI battle intensifies**
   - Hermes GPT-Live 1.1, Astra `-900k` → OpenClaw follow
   - Voice transcript persistence standard
   - Delegation context append protocol mature

2. **Desktop performance wars**
   - Hermes typing lag, session switch blocking → critical fix
   - OpenClaw iOS polish momentum → Desktop next
   - Electron/Tauri optimization race

3. **Gateway scalability reckoning**
   - Hermes 24-29% idle CPU, attach delays → SQLite query optimization
   - OpenClaw EC2 metadata poll → cached credentials
   - Multi-profile isolation patterns emerge

4. **MCP standardization**
   - Deprecation waves (`2026-07-28` ping)
   - Schema cache persistence common
   - Plugin catalog interop (Hermes HLM, OpenClaw quality router)

### Trung hạn (2027)

1. **Goal/orchestration systems proliferate**
   - ZeroClaw Goal V1 → others follow (agent lifecycle, cost accounting)
   - Session settle/archive patterns standardize
   - Cross-platform canonical sessions (Hermes #62780)

2. **Proactivity becomes table stakes**
   - Hermes #158538 (auto-schedule từ mentions) → others copy
   - Scheduled jobs, reminders, follow-ups native

3. **Consolidation wave**
   - Tier 3/4 dự án die hoặc merge upstream
   - Hermes/OpenClaw absorb features từ smaller forks
   - 2-3 survivors remain (Hermes, OpenClaw, possibly ZeroClaw nếu Goal traction)

4. **Enterprise hardening**
   - Security audit gaps close (SSRF, shell injection, credential scoping)
   - Compliance features (audit logs, retention policies)
   - SaaS offerings mature (Hermes Cloud lead)

### Dài hạn (2028+)

1. **AI model convergence**
   - GPT/Claude/Gemini feature parity → differentiation elsewhere
   - Cost optimization focus (ZeroClaw accounting pioneer)
   - Local model support mature (privacy-first deployments)

2. **Platform battles**
   - Desktop vs Web vs Mobile primacy fights
   - Channel integration breadth vs depth
   - Developer tools (IDE plugins, CLI) differentiate

3. **Ecosystem lock-in**
   - Plugin/MCP ecosystems create moats
   - Community size = survival (Hermes advantage)
   - Open-source sustainability crisis (maintainer burnout)

---

## 🎓 Kết luận chiến lược

**Hermes Agent**: Market leader but **stability crisis** post-v1.0. Win nếu fix desktop perf + gateway scalability nhanh. Lose nếu regressions kéo dài → frustrated users churn sang OpenClaw.

**OpenClaw**: Strong **iOS polish** momentum, docs-first culture. Threat nếu maintain quality + expand Desktop UX. Need broader community beyond core contributors.

**ZeroClaw**: **Goal V1** là bet lớn về advanced orchestration. Win nếu Goal traction với enterprise users (cost tracking, compliance). Lose nếu complexity không justify vs simpler alternatives.

**Tier 3**: Survival unlikely trừ khi pivot niche rõ ràng (PicoClaw Telegram-only, NanoBot ultra-lightweight). Merge upstream hoặc die probable.

**Ecosystem health**: 2-tier. Top tier (Hermes/OpenClaw) stable, Tier 2 (Zero) has potential, Tier 3+ on life support. Consolidation wave coming 2027.

---

## Báo cáo các dự án cùng nhóm

<details>
<summary><strong>OpenClaw</strong> — <a href="https://github.com/openclaw/openclaw">openclaw/openclaw</a></summary>

# Báo cáo OpenClaw 2026-12-13

## 1. Tóm tắt hôm nay

28 issue mới hoặc cập nhật, 30 PR hoạt động, 1 beta release (v2026.12.12-beta.2). Tập trung sửa iOS UX, CLI error handling, docs drift. Nhiều P2 bugs về session state, message loss, auth.

---

## 2. Releases

### v2026.12.12-beta.2 (12-12)
- **GPT-6.3 Astra**: Codex runtime support, Persistent reasoning option
- **Context & speed settings**: Giữ cài đặt khi dùng Astra
- **Access compatibility**: Chat/agent tiếp tục với Access tương thích nếu saved choice không khả dụng

### v2026.12.10 (12-12)
- 12 commits, 9 PR, 6 contributors
- Chi tiết trong [release notes](https://docs.openclaw.ai/releases/2026.12.10)

---

## 3. Tiến độ dự án

### Merged/Closed hôm nay
- **CLI backend model reporting** (#207090 merged) → Fix run never report serving model
- **FaceTime realtime consult** (#202979 merged) → Fix "Gateway unavailable" error 
- **System agent config unset** (#218732 closed) → Fix single env.vars key rejection
- **Docs updates** (#218400 closed) → Add LiteLLM credentials troubleshooting

### Hot PRs (needs review)
- **#219536** iOS notification khi agent finish (P2, size L, 🦪 silver)
- **#219674** Explain failed replies + recovery actions (P2, XL, 🦐 gold)
- **#219366** Keep Bedrock working after EC2 metadata failure (P1, L, 🦪 silver)
- **#219699** Exclude Chromium caches from backup (P2, M)

### Xu hướng
- **iOS polish**: 7 PR về chat UX, notifications, drafts, reactions
- **CLI reliability**: Session recovery, error handling, fork failures
- **Docs-code alignment**: 3 PR fix docs drift vs runtime behavior
- **Security tightening**: A2A local-only ingress, SSRF audit gaps

---

## 4. Điểm nổi bật cộng đồng

### Issues nhiều comments (>10)
- **#205007** (20 comments, closed): Device takeover report - BSD license GO code, escalated to security
- **#194664** (14 comments, closed): Codex continuation block - OAuth device-login wait
- **#101793** (14 comments, open): Assistant text before tool call dropped - Signal channel, Anthropic/Sonnet

### PRs nhiều activity
- **#219674** (10+ reviews): Failed reply explanation - major UX improvement
- **#219536** (8+ reviews): iOS finish notifications - frequent user request

---

## 5. Ổn định & Bugs

### P0/P1 Critical
- **#213334** (P0, open): Update ownership detection fails - npm global → managed migration on Windows
- **#194664** (P0, closed): Codex continuation blocks follow-ups - session stop reports no active run
- **#219850** (P1, new): Codex app-server channel replies never dispatched - WhatsApp group silent loss

### P2 High-impact
- **#219879** (new): Feishu DM deep_research fails "no authenticated profile" - explicit command owner
- **#219827** (new): `openclaw path set` destroys file on write failure - volume out of space
- **#219423** (closed): `channels remove` deletes wrong account - Chinese display name matching bug
- **#218749** (closed): Code Mode MCP `default: null` input_contract error - 2026.12.x regression

### Patterns
- **Message loss**: 6 issues về replies không reach channel
- **iOS UX**: 8 bugs về drafts, reactions, failed retries
- **CLI errors**: 4 issues về session fork, recovery, model reporting

---

## 6. Yêu cầu tính năng

### New feature requests
- **#218695** (P3): Allow non-admin users install theme plugins - không cần broader permissions
- **#218655** (P3): Show pending visitor invitations in People tab - admin visibility
- **#218559** (P2): Prevent false "PR run failed" emails from unapproved fork runs
- **#202123** (P2, open): Use GPT-Live-1.1 with OpenAI API key - 1.1 released 2026-11-19

### Enhancement PRs
- **#192326** (open): A2A restrict to direct loopback traffic - `localIngressOnly` setting
- **#219685** (open): Show Home activity pills above dock composer - subagents, goals, PRs visibility

---

## 7. Phản hồi người dùng

### Positive
- Beta testers appreciate GPT-6.3 Astra integration
- iOS notification improvements well-received (#217241 → #219536)

### Pain points
- **Docs-code drift**: 4 doc bugs filed hôm nay về CLI, MCP, QA flow mismatches
- **iOS chat frustrations**: 
  - Text shows through session title while scrolling (#215102)
  - Failed reactions leave technical errors (#219847)
  - Draft loss on version switch (#219299 → #219854)
- **Gateway mysteries**: 
  - Feishu/Codex auth confusion
  - "Gateway draining" false positives (#142610, #202915)

### Common asks
- Better error messages (covered by #219674)
- Native iOS notification coverage
- Docs accuracy vs runtime

---

## 8. Backlog & Roadmap

### In-flight priorities
1. **iOS UX refinement** - 8 PR open, most P2-P3
2. **CLI reliability** - Session recovery, fork handling
3. **Docs-runtime alignment** - 3 doc bug fixes queued
4. **Message delivery guarantees** - Multiple P1-P2 loss scenarios

### Near-term milestones
- **2026.12.x stable**: Beta 2 released, likely stable next week
- **Knowledge Notion integration**: #214877 merged, needs stable rollout
- **Security audit gaps**: SSRF policy docs (#219858), A2A ingress (#192326)

### Technical debt
- **Context compaction**: Persistent across 200k token budget
- **Subagent cleanup**: Stop leftover commands after follow-up (#219333)
- **Memory sync**: Avoid reading transcript payloads (#210702)
- **Docker sandbox reuse**: #219474 open, session-scoped sandboxes

---

## Metrics snapshot

- **Active issues**: 172 total, 50 in report
- **Active PRs**: 500 total, 30 in report  
- **New today**: ~15 issues, ~8 PRs
- **P0/P1 open**: 6 issues
- **Docs issues**: 4 filed today

**Health**: Project moving fast. iOS polish wave. Docs drift catching up. No showstopper bugs open.

</details>

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# Báo cáo NanoBot ngày 2026-12-13

## 🎯 Tóm tắt hôm nay

Ngày cân bằng kỹ thuật: merge batch cleanup sau 2 tuần tích lũy (50 PR, chủ yếu từ @chengyongru), tập trung khắc phục regression và tối ưu performance WebUI. Issue activity thấp (10 mục, 8 đóng trong vài giờ), không có release.

## 📦 Releases

Không có.

## 🔧 Tiến độ dự án

### Merge lớn đã hoàn thành
- **#6261** (95 ngày): instance storage unification → `--config` và workspace resolve theo hierarchy rõ ràng
- **#7191, #7240**: memory compaction degradation thay vì crash khi budget overflow
- **#7237**: WebUI/TUI dùng chung provider catalog contract (bỏ code trùng)

### Performance sweep (9 PR liên tiếp)
- **#7222-#7229**: cache ResizeObserver, lazy overflow check, batch layout read → tránh reflow đồng bộ
- **#7226**: tách elapsed clock khỏi activity tree (1s tick không re-render toàn bộ cluster)
- **#7238**: memo ThreadComposer → streaming delta không đánh paint path
- **#7227**: glass filter exploit quadrant symmetry → 80K pixel xuống còn vài chục lần

### Regression fixes
- **#7250**: progress update không nuốt final reply
- **#7243**: xóa session trigger refresh qua change notification
- **#7241**: merge consecutive message giữ whitespace
- **#7244**: Telegram chỉ offer group policy mà channel load được (#7213)

### Housekeeping
- **#7230**: xóa `chardet` (unused, readability-lxml đã khai báo)
- **#7231, #7242**: isolate test workspace paths

### Open cleanup đang review
- **#7252** (p2): 14 commit atomic fix regressions từ recent merges → SVG attachments, search filters, usage bar gaps, shell escape...

## 🌟 Điểm nổi bật cộng đồng

Không có. Issue activity vắng (7 ngày trước #6822 vẫn open với 1 comment), tương tác tập trung trong nội bộ maintainer.

## 🐛 Ổn định & Bugs

### Đã fix
- Over-budget compaction (#7177 → #7191, #7240): long chat không còn chết vì summary instruction vượt budget
- Telegram allowlist reject (#7213 → #7244): saved value không match schema
- WebUI polish: draft localStorage debounce, link preview fit, model picker fade

### Đang xử lý (#7252)
- SVG attachments treat as text refs thay vì image input
- Search filters race condition
- Shell arg escaping, usage bar gap tính toán

## 💡 Yêu cầu tính năng

5 issues từ @Mr-Coquin (filed ngày 12, đóng liền hoặc open với 0 comment):
- **#7216**: real browser cho agent + live WebUI view
- **#7217**: TTS replies (Telegram + WebUI)
- **#7218**: full-size doc preview trong WebUI
- **#7214, #7215**: optional Docker build flags (ffmpeg/yt-dlp/Node, LibreOffice/fonts)
- **#7219**: SandBase provider built-in
- **#6822** (27 ngày trước): file manager cho Docker deployment

Pattern: đều enhancement/UX, chưa có community uptake (0-1 👍), maintainer chưa phản hồi.

## 👥 Phản hồi người dùng

Không có signal rõ. Issues mới close nhanh, không có discussion thread hoặc upvote wave. TUI/WebUI performance PRs không có user-facing description → cải thiện nội bộ.

## 🗓️ Backlog & Roadmap

Không có roadmap công khai. Dựa vào PR pattern:
- Tiếp tục polish regression từ batch merge (1-2 tuần)
- Feature requests chờ triage (browser, TTS, file manager)
- Performance baseline đã stable → có thể shift sang new capability

**Xu hướng**: consolidation phase sau growth spurt, chuẩn bị nền cho feature tiếp theo.

</details>

<details>
<summary><strong>Zeroclaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# Báo cáo ZeroClaw - 2026-12-13

## 🎯 Tóm tắt hôm nay

Release v0.9.1 vừa ra. 50 PR đang mở, focus vào Goal system (AI agent lifecycle quản lý phức tạp), cải thiện bảo mật, channel integration. Không có issue mới, một feature request về Wazuh SIEM integration.

## 📦 Releases

**v0.9.1** (#13302 - merged hôm nay):
- Version bump cho workspace, installers, packages
- Pin docs pointer về v0.9.1
- Giữ nguyên Rust floor, container digests, external dependencies
- Maintenance release, không có breaking changes visible

## 🚀 Tiến độ dự án

### Goal System (chuỗi PR lớn nhất - 12 PRs stack)
Series PR từ @vrurg implement Goal V1 - hệ thống lifecycle cho AI agent execution:

**Core foundation** (#11880, #11881):
- Transport-neutral policy contracts
- Accounted execution lifecycle với cost tracking
- Epoch supervision và deferred controls

**Integration layers** (#11882-11889):
- Matrix channel hosting Goal controls
- RPC exposure cho Goal commands
- Tool pairing enforcement, child task fencing
- Cross-surface conformance tests
- Status projection và accounting totals
- Full documentation

**Post-publication fixes** (#12995, #13092):
- Edit objectives, start paused capability
- Preserve successful fallback khi Anthropic reject
- Small improvements sau khi Goal V1 public

Đây là effort lớn nhất hiện tại - 12 stacked PRs, XL size, touch gần hết codebase.

### Provider improvements
- #9447: Fix Anthropic truncated responses và invalid stream terminals (open từ Jul, risk:high)
- #12832: Raise Anthropic default max_tokens lên 32K (adaptive thinking cần hơn 4K baseline)

### Memory & Storage
- #12784: Preview native local Turso backend cho fresh stores
- Dependency policy issue: stock engine pin không pass, chờ design feedback

### Security & Access Control
- #9746 (Aug): Per-agent ownership scoping cho session tools và discord_search
- #12744: Pass literal arguments to executables without shell (injection prevention)
- #13238: Windows SCM service implementation (svc-install/start/stop/uninstall)
- #11847: Native Rust XMPP với optional legacy OMEMO

### Web UI
- #13303, #13304: Jump-to-latest button, fix scroll khi reveal hidden chat
- #12691: Show Codex subscription usage trong web chat
- #12459: Browser voice cho OIDC sessions (blocked)

### Channels & Integration
- #12913: Shared live voice session
- #13282: Docs cho live agent model changes placement

### Tools
- #12844: Opt-in Codex backend cho web search (depends on logging fix #13002)

## 💬 Điểm nổi bật cộng đồng

Issue #12447 (Nov 15, 5 comments):
- @CastelloBrancoTecnologia đề xuất Wazuh SIEM integration
- Native Rust tool với scoped credentials
- Bounded read-only operations
- WebUI operator-managed connection
- Alert-trigger path optional
- Reuse ZeroClaw authorization
- Keep remediation separate

Không có hot discussion trong 24h qua. Activity focus vào development, không có user complaints visible.

## 🐛 Ổn định & Bugs

**Critical fixes in progress:**
- #9447 (Jul, risk:high): Anthropic provider reject truncated responses - open 5 months, still needs merge
- #9746 (Aug, P1, release-gate): Session tools ownership scoping - security issue, needs author action

**Testing & Validation:**
- #13280 (merged): Pin cron timestamp behavior before migration - proactive stability

## 🎁 Yêu cầu tính năng

#12447 - Wazuh investigation tool:
- Duy nhất feature request trong dataset
- SIEM integration use case rõ ràng
- Bounded scope, security-conscious design
- Chưa có response từ maintainers

## 📢 Phản hồi người dùng

Quiet period cho user feedback. Không có complaints, questions, hoặc praise trong visible activity.

PR activity dominated bởi core contributors (@vrurg, @vadelma-agent, @CastelloBrancoTecnologia, @JordanTheJet).

## 🗺️ Backlog & Roadmap

**Immediate priorities** (inferred từ PR labels):
1. Merge Goal V1 stack - 12 PRs ready, foundation cho agent orchestration
2. Close #9447 (5-month-old Anthropic bug, risk:high)
3. Resolve #9746 (security ownership scoping, P1, release-gate)

**Platform expansion:**
- Windows service support (#13238)
- XMPP channel (#11847)
- Turso local backend (#12784)

**UX improvements:**
- Web chat scroll/follow (#13303, #13304)
- Voice session (#12913, #12459)
- Codex usage visibility (#12691)

Không có public roadmap document trong data. Direction inferred từ PR momentum: Goal system = top architectural bet, security hardening continues, channel expansion ongoing.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# Báo cáo PicoClaw - 13/12/2026

## 🎯 Tóm tắt hôm nay

Ngày bình thường. Không có release. Hoạt động chính là đóng các PR cũ (từ tháng 2-5/2026) và xử lý 3 bug fix mới về encoding UTF-8, concurrent writes và Telegram proxy.

## 📦 Releases

Không có.

## 🚀 Tiến độ dự án

### PRs mới (12/12):

**#3490** - Fix UTF-8 character count trong skill descriptions
- Skill mô tả 342 ký tự tiếng Trung biến mất khỏi `picoclaw skills list`
- Web import cắt ở byte 1024 → phá vỡ UTF-8 multi-byte chars
- Fix: đếm runes thay vì bytes

**#3491** - Fix concurrent write collision
- Hai goroutines cùng timestamp → `file exists` error
- Xảy ra khi chạy concurrent write test trên macOS
- Fix: tránh temp file name collision

**#3489** - Telegram attachment qua proxy
- Bot API dùng `settings.proxy`, nhưng download file connect trực tiếp
- Fix: truyền proxy config vào `DownloadOptions`
- Liên quan issue #3477 (đã đóng ngày 12/12)

### PRs đóng:

Dọn dẹp backlog. 5 PRs cũ từ tháng 2-5/2026:
- #1551, #1560 - merge fixes từ các PR khác
- #2810 - sync 1095 commits từ upstream (tháng 5)
- #2379 - Telegram codex orchestrator
- #423 - multi-agent collaboration framework (WIP từ tháng 2)

## 💬 Điểm nổi bật cộng đồng

**Issue #3484** - Yêu cầu tích hợp AI/ML API provider
- Từ team aimlapi.com (400k users, 10k+ models)
- 3 comments, đánh dấu `[stale]`
- Chưa có phản hồi tích cực từ maintainers

## 🐛 Ổn định & Bugs

Ba bug được fix hôm nay:

1. **UTF-8 encoding** - skills description bị cắt sai
2. **Race condition** - concurrent writes fail trên macOS
3. **Network routing** - Telegram bypass proxy khi download

Bugs nhỏ, chất lượng. Không có crash hay security issues.

## ✨ Yêu cầu tính năng

#3484 - OpenAI-compatible AI/ML API aggregator. Đang stale, chưa rõ sẽ được merge hay reject.

## 👥 Phản hồi người dùng

Issue #3477 - User @vervolk báo Telegram proxy issue. Response time tốt: báo 27/11, có PR fix 12/12.

## 📋 Backlog & Roadmap

Không rõ roadmap. Dự án đang:
- Dọn dẹp PRs cũ tích lũy từ Q1-Q2/2026
- Fix bugs nhỏ theo feedback users
- Chưa thấy tín hiệu về features lớn tiếp theo

Multi-agent framework (#423) bị đóng → có thể không còn trong kế hoạch hoặc đang refactor ở nơi khác.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# Báo cáo NanoClaw - 2026-12-13

## 1. Tóm tắt hôm nay

Hoạt động tập trung vào maintenance và bugfix. Một PR bảo mật container được merge, một bug Matrix adapter về xử lý room được report.

## 2. Releases

Không có release mới.

## 3. Tiến độ dự án

**Pull Request:**
- **#4673** [MERGED] - Cập nhật Chromium trong container từ 156.0.8078.129 → 156.0.8078.149
  - Áp dụng bản vá bảo mật DLA-4982-1 từ Debian bookworm-security
  - Chỉ bump `APT_REFRESH`, không thay đổi logic
  - Build test pass trên arm64

**Issue:**
- **#4672** [OPEN] - Bug trong Matrix adapter
  - Logic hiện tại: mọi room ≤2 members → DM
  - Vấn đề: room riêng (owner + bot) không config được wiring riêng
  - Chưa có interaction (0 comment, 0 reaction)
  - Branch `channels` chứa code lỗi

**Xu hướng:** Maintenance cycle, focus bảo mật infrastructure.

## 4. Điểm nổi bật cộng đồng

Không có. Issues/PRs mới chưa có tương tác.

## 5. Ổn định & Bugs 🐛

**#4672 - Matrix room classification bug:**
- **Root cause:** Logic `members.length <= 2` quá đơn giản
- **Impact:** Room 2 người (owner + bot) bị nhầm thành DM, không dùng được wiring riêng
- **Status:** Chưa được triage, không có assignee
- **Priority:** Medium (ảnh hưởng Matrix users, nhưng workaround: thêm dummy member)

**#4673 - Container security:**
- Chromium vulnerability patch applied
- Closed → không còn issue

## 6. Yêu cầu tính năng

Không có feature request mới. Bug #4672 cần fix logic, không phải feature.

## 7. Phản hồi người dùng

**@jfexyz (#4672):**
- Dùng Matrix adapter trên `channels` branch
- Gặp blocker: không config được private room với bot
- Chưa có dev phản hồi

Không có feedback khác trong 24h.

## 8. Backlog & Roadmap

Không có thông tin roadmap public trong data.

**Inferred priorities từ hoạt động:**
1. Fix Matrix adapter room detection logic (#4672)
2. Tiếp tục maintain container security (đã complete cho Chromium 156)
3. `channels` branch có thể đang pre-release, cần stabilize adapter logic

---

**Tín hiệu:** Low activity day. 1 bugfix PR merged, 1 bug reported chưa được xử lý. Không có major development hoặc community engagement spike.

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

# Báo cáo QwenPaw - 2026-12-13

## 📊 Tóm tắt hôm nay

Không có release. Hoạt động tập trung sửa bug infrastructure và network: 10 PR mới (9 fix, 1 feature), tất cả từ người duy trì. 7 bug report mới về network binding, database persistence, và outbound routing. Một feature request về parallel agent delegation.

---

## 🚀 Releases

Không có.

---

## 📈 Tiến độ dự án

### PRs quan trọng (10 mới, 3 đang review)

**Infrastructure fixes (ưu tiên cao)**
- **#9230** (size/S): `--port 0` giờ bind trước khi publish → Relay và channel ingress nhận đúng port
- **#9228** (size/XS): Bỏ duplicate `Date` header trong WebSocket upgrade → tránh HTTP 500
- **#9224** (size/XS): Bracket IPv6 host (`[::1]`) trong API base URL → HTTPX chấp nhận
- **#9223** (size/XS): CLI `chats create` không gửi `id: ""` nữa → tránh 422 validation error
- **#9225** (size/S): Isolate mock CLI state trong test → không leak vào pytest process

**Routing & error handling**
- **#9217** (size/S): Giữ `OUTBOUND_TARGET_UNKNOWN` qua RPC layer → phân biệt permanent vs transient failure
- **#9210** (size/S): Nhận diện STRATA 400 "context window exceeded" là context overflow
- **#9214** (size/S): Memory-guard rejection đánh dấu `transient`, không phải `context_overflow`

**Closed/abandoned**
- **#9227** (size/M): Tolerate missing transcript DB → closed, cần review lại approach
- **#9226** (size/S): Stop replaying Date/Server → superseded by #9228

**Feature đang review**
- **#9213** (size/S): Guide parallel foreground delegation → prompt model gọi nhiều `chat_with_agent` cùng lúc
- **#8719** (size/XXXL): Runtime base-path deployment → 2 tuần chưa merge, Console serve dưới subpath

### Issues mới (7 bug, 1 feature, 1 closed)

**Network & binding**
- **#9220**: `--port 0` để Relay target và channel ingress port 0 sau startup
- **#9219**: SDK WebSocket upgrade lỗi 500 khi worker và Uvicorn đều gửi `Date` header
- **#9218**: IPv6 host `::1` tạo invalid URL `http://::1:18765`

**CLI & API**
- **#9222**: Inline `chats create` gửi `id: ""` → 422 từ server
- **#9221**: Mock Hub CLI để lại fake endpoint trong pytest và workspace

**Data persistence**
- **#9215**: Workspace không khởi động nếu `transcript_catalog.db` trỏ file `.db` đã mất

**Routing**
- **#9216**: `OUTBOUND_TARGET_UNKNOWN` downgrade thành `INTERNAL_ERROR` → permanent failure retry mãi, parked message không replay được

**Feature request**
- **#9134**: Multiple parallel chat agents → agent gọi `chat_agents` nhiều lần song song, không chờ

**Closed**
- **#8875**: MCP streamable_http mask server 4xx thành "not connected" → closed, có thể đã fix

---

## 🌟 Điểm nổi bật cộng đồng

**Không có interaction cao**. Issues và PRs đều 0-3 comment, chủ yếu từ maintainers.

**#9134** (3 comment): Duy nhất có discussion, user request parallel agent execution, maintainer đang xem xét.

**First-time contributors**: 2 PR từ người mới (#9213, #9223) → onboarding tốt.

---

## 🐛 Ổn định & Bugs

### Critical (ảnh hưởng startup/runtime)

1. **Port binding cascade (#9220, #9230)**: `--port 0` không propagate → 2 subsystem dùng port sai. Fix đã có.
2. **WebSocket upgrade failure (#9219, #9228)**: Duplicate header → HTTP 500. Fix đã có.
3. **IPv6 URL malformed (#9218, #9224)**: Authority không bracket → HTTPX reject. Fix đã có.
4. **Workspace startup abort (#9215, #9227)**: 1 missing transcript DB → toàn bộ workspace down. PR #9227 closed, cần rethink.
5. **Outbound routing misclassification (#9216, #9217)**: Unknown target retry forever, parked message không replay. Fix đã có.

### Medium

6. **CLI chat creation (#9222, #9223)**: Inline form gửi empty ID. Fix đã có.
7. **Test isolation (#9221, #9225)**: Mock CLI leak state. Fix đã có.
8. **Context overflow detection (#9210, #9214)**: STRATA/memory-guard errors phân loại sai. Fix đã có.

**Pattern**: Tất cả bug có PR fix trong 24h. Team response nhanh, nhưng nhiều edge case infrastructure chưa catch được trước production.

---

## 💡 Yêu cầu tính năng

**#9134 - Parallel agent delegation**: User muốn agent gọi nhiều agent con song song, không chờ sequential.

**Status**: Maintainer acknowledge, đang xem xét. PR #9213 đã thêm prompt guidance để model emit parallel calls, nhưng chưa thay đổi execution layer.

**Feasibility**: Hiện tại tool execution có thể đã parallel ở model side (many tool calls in one response), nhưng cần verify backend có truly concurrent dispatch không.

---

## 💬 Phản hồi người dùng

**Minimal engagement**. Không có issue nào report trải nghiệm end-user. Tất cả bug report từ người dùng có kinh nghiệm (maintainers hoặc contributors).

**MCP experience (#8875 closed)**: User phàn nàn error message misleading ("not connected" thay vì "4xx from server"). Issue closed, có thể đã fix hoặc deprioritize.

---

## 🗓️ Backlog & Roadmap

**Không có public roadmap statement**.

**Inferred priorities từ PR activity**:
1. Infrastructure hardening (network, binding, error handling) → 8/10 PR
2. Console deployment flexibility (#8719) → still in review 2 weeks
3. Agent collaboration UX (#9213, #9134) → early stage

**Technical debt signals**:
- Test isolation issues (#9221) → mock strategy cần review
- Transcript persistence (#9215) → catalog recovery logic cần refactor
- Error classification (#9210, #9214, #9216, #9217) → nhiều edge case trong error taxonomy

**Next probable focus**: Merge batch infrastructure fixes, revisit transcript recovery strategy (#9227 approach), decide on parallel agent execution (#9134).

</details>

---
*Bản tin này được tạo tự động bởi [agents-radar](https://github.com/thanhtantran/agents-radar).*