# Motion — Progress Tracking & Sign-Off Checklists

Operational guide for the PM (and leads) to check every dev's progress without relying on hours logged or vague standup updates.

**Sources:** [DELIVERY_PLAN.md](../DELIVERY_PLAN.md) · [TEAM_STRUCTURE.md](../TEAM_STRUCTURE.md) · [week1_linear_import.csv](../week1_linear_import.csv) · [SCREEN_INVENTORY.md](../SCREEN_INVENTORY.md)

**Rule:** A ticket is **Done** only when acceptance criteria are met **and proof is attached** in Linear (see §2). See DELIVERY_PLAN §B.2–B.3 for Definition of Ready / Done.

---

## 1. Ticket workflow (Linear or equivalent)

| Status | Meaning | Who moves it |
|---|---|---|
| **Blocked** | Waiting on PM/client (C1–C6) or upstream ticket | Dev or PM |
| **Ready** | Dependencies met; can start | PM (after grooming) |
| **In progress** | Active work | Dev |
| **Review** | Dev claims acceptance met; proof pending | Dev |
| **Done** | PM verified proof against checklist below | PM only |

**Labels to use:** `Week 1` … `Week 4`, `day-1` … `day-5`, `frontend`, `backend`, `game-engine`, `ai`, `blocked`, `milestone`, `spec`.

**Do not** mark Done without evidence in the ticket comment or attachment.

---

## 2. Proof of Done by role

| Role | Acceptable proof (paste in ticket) |
|---|---|
| **React Native Dev** | Screen recording or screenshots; list of screen IDs checked; simulator OS + build ref |
| **Backend Dev** | Migration/command output; sample curl/Postman; test/self-check log; link to schema tag or PR |
| **Game Engine Architect** | Link to spec doc (repo path or shared doc); Backend "ack" comment on handoff |
| **AI Architect** | Link to prompt/moderation doc; sample generation + moderation log; co-sign on GE-103 |
| **PM** | Blocker resolved (client answer logged); gate sign-off comment on milestone ticket |

---

## 3. Daily standup (15 min) — three questions only

Each dev:

1. Ticket ID(s) in progress today  
2. **Blocked?** (ticket ID or C1–C6 ref)  
3. What moves to **Review** by EOD (name acceptance bullets)

PM same-day:

- Count **Blocked** >24h → escalate  
- Update **RN screen count** (§4.1)  
- Week 2+: watch Backend engine ticket burn (DELIVERY_PLAN §E)

---

## 4. RN screen progress (primary FE signal)

| EOD | Target | Ticket | Pass? |
|---|---|---|---|
| Day 1 | **0** screens finalized (nav shell only) | RN-101 | ☐ |
| Day 2 | **14** screens navigable | RN-102 | ☐ |
| Day 3 | **30** screens navigable + demo | RN-103 | ☐ |
| Day 4 | Polish on 30 (no new IDs) | RN-104 | ☐ |
| Day 5 | Responsive QA on 30 | RN-105 | ☐ |

### Day 2 — 14 screen IDs (RN-102)

☐ AUTH-01 ☐ AUTH-02 ☐ AUTH-03  
☐ ONB-01 ☐ ONB-02 ☐ ONB-03 ☐ ONB-04 ☐ ONB-05 ☐ ONB-06 ☐ ONB-07  
☐ CHAR-01 ☐ CHAR-02 ☐ CHAR-04  
☐ HOME-01  

**Also:** mock `world_config` re-themes screens; §4.1 flow complete; vibes from config array.

### Day 3 — +16 screens → 30 total (RN-103)

**Tier A — demo-grade (21 IDs + bottom nav)**

☐ GAME-01 ☐ GAME-03 ☐ GAME-05 ☐ GAME-06 ☐ GAME-07 ☐ GAME-08 ☐ GAME-09 ☐ GAME-11  
☐ Bottom nav: Feed · Messages · Progress · Notifications · Profile  

**Tier B — stubs (9 IDs)**

☐ GAME-02 ☐ GAME-04 ☐ GAME-10  
☐ PROG-01 ☐ PROG-02 ☐ PROG-03 ☐ PROG-04 ☐ PROG-05  

**Demo walkthrough (record once, attach to RN-103):**  
AUTH → ONB/CHAR → GAME-01 → GAME-05/06 → GAME-03 → GAME-07/08 → GAME-09 → GAME-11 → Progress tab shows PROG-01  

**Also:** Decision Event = full-screen modal; back nav correct iOS + Android; both worlds themed via config.

---

## 5. Hard gates — sign-off tables

### Gate A — EOD Day 2 (RN pre-gameplay)

| Check | Owner | Pass | Proof link |
|---|---|---|---|
| RN-101 Done (scaffold) | RN | ☐ | |
| 14 screens navigable (§4) | RN | ☐ | |
| RN-102 in Review/Done | PM | ☐ | |

**PM sign-off:** _________________ Date: _______

---

### Gate B — EOD Day 3 (demo-ready + RN-103)

| Check | Owner | Pass | Proof link |
|---|---|---|---|
| 30 screens navigable (§4) | RN | ☐ | |
| Tier A demo recording attached | RN | ☐ | |
| Every PRD §5 surface reachable (incl. PROG-04/05 stubs) | RN | ☐ | |
| RN-103 acceptance bullets all met | PM | ☐ | |

**Do not start RN-104 until Gate B passes.**

**PM sign-off:** _________________ Date: _______

---

### Gate C — Mid Day 4 (schema — Backend + GE)

| Check | Owner | Pass | Proof link |
|---|---|---|---|
| GE-105 validation notes delivered to Backend | GE | ☐ | |
| BE-104 can finalize schema same day | Backend | ☐ | |
| Mid-day check-in held (not EOD handoff) | PM | ☐ | |

**PM sign-off:** _________________ Date: _______

---

### Gate D — EOD Week 1 (full week)

#### React Native (40h)

| Ticket | Done | Proof |
|---|---|---|
| RN-101 | ☐ | |
| RN-102 | ☐ | |
| RN-103 | ☐ | |
| RN-104 | ☐ | |
| RN-105 | ☐ | |

#### Backend (40h)

| Ticket | Done | Proof |
|---|---|---|
| BE-101 (hosting chosen — C2) | ☐ | |
| BE-102 | ☐ | |
| BE-103 | ☐ | |
| BE-104 | ☐ | |
| BE-105 (API contracts for Week 2) | ☐ | |

#### Game Engine Architect (13h scheduled of 20h cap)

| Ticket | Est | Done |
|---|---|---|
| GE-101 | 2h | ☐ |
| GE-102 | 2h | ☐ |
| GE-103 | 2h | ☐ |
| GE-104 | 3h | ☐ |
| GE-105 | 2h | ☐ |
| GE-106 | 2h | ☐ |

#### AI Architect (11h scheduled of 15h Week 1 cap)

| Ticket | Est | Done | Proof |
|---|---|---|---|
| AI-101 | 2h | ☐ | |
| AI-102 | 2h | ☐ | |
| AI-103 | 4h | ☐ | |
| AI-104 | 3h | ☐ | |

#### PM / client blockers

| Ref | Resolved? | Decision logged |
|---|---|---|
| C1 LLM provider | ☐ | |
| C2 Hosting | ☐ | |
| C3 Relationship vibes (4 vs 5) | ☐ | |
| C4 Worlds scope (2 vs 5) | ☐ | |
| C5 Drama DNA / non-PRD mechanics | ☐ | |
| C6 Store submission scope | ☐ | |

**Week 1 overall pass:** All Gate B + Gate D coding/spec tickets Done **or** explicitly descoped with client written approval.

**PM sign-off:** _________________ Date: _______

---

### Gate E — EOD Week 2 (Backend capacity — mandatory)

Per DELIVERY_PLAN §E. If Backend is behind on engine tickets, descope **before** Week 3 demo prep.

| Ticket | Done | On track EOD W2? |
|---|---|---|
| BE-202 Relationship Manager | ☐ | ☐ |
| BE-204 XP & Skill Engine | ☐ | ☐ |
| BE-206 Event Scheduler | ☐ | ☐ |
| BE-208 Scandal Lifecycle | ☐ | ☐ |
| BE-301 isolation (carryover) scheduled W3 | ☐ | ☐ |

**Decision:** Continue as planned / Descope: _______________

**PM sign-off:** _________________ Date: _______

---

## 6. PM dashboard — five numbers (update daily)

| # | Metric | Mon | Tue | Wed | Thu | Fri |
|---|---|---|---|---|---|---|
| 1 | Blocked tickets (count) | | | | | |
| 2 | RN screens navigable | 0 | 14 | 30 | 30 | 30 |
| 3 | Week tickets Done / total (RN) | /5 | | | | |
| 4 | Week tickets Done / total (BE) | /5 | | | | |
| 5 | Open C1–C6 conflicts | | | | | |

---

## 7. Linear MCP (optional automation)

If **Linear MCP** is enabled in Cursor and authenticated:

- Issues can be created/updated from [week1_linear_import.csv](../week1_linear_import.csv) and DELIVERY_PLAN ticket bodies (title, description, estimate, labels).
- **Blocking relations** and **assignees** may require manual setup or MCP tools that support `issueRelationCreate` / assignee fields — depends on the connected Linear MCP's tool list.
- This checklist's gate tables can be pasted into Linear **project updates** or milestone descriptions.

See [AGENTS.md](../AGENTS.md) — agent can sync tickets when Linear MCP is available; until then use CSV import + manual verification using this doc.

---

*Motion · progress tracking v1 · aligned with DELIVERY_PLAN Week 1 screen plan*
