# Motion — 4-Week Delivery & Ticket Plan

Detailed, dev-ready ticket breakdown for the Motion (Status AI) build. Every ticket carries context, reference docs, deliverables, and acceptance criteria so any developer can pick it up cold.

**Reading order:** [AGENTS.md](./AGENTS.md) → [PRD.md](./PRD.md) (product source of truth) → [TEAM_STRUCTURE.md](./TEAM_STRUCTURE.md) (who/how many hours) → [TECH_STACK.md](./TECH_STACK.md) (stack) → this file.

**Precedence:** PRD wins on product facts. Where this plan diverges from the PRD, see §A — those divergences are flagged, not silently adopted.

---

## A. Plan Validation Against Existing Structure

The plan's role allocation and hour totals are **internally consistent with [TEAM_STRUCTURE.md](./TEAM_STRUCTURE.md)**:

- RN Dev 160h (40×4), Backend Dev 160h (40×4), Game Engine Architect **13h scheduled Week 1** (+7h unused of 20h cap), AI Architect 15+15+20+0 = 50h cap, PM unbounded. ✓
- Game Engine Architect produces specs + schema validation only and never codes; implementation falls to Backend Dev. This is **Resolution #2** of the TEAM_STRUCTURE "Unresolved Structural Gap," now explicitly chosen. ✓
- AI Architect stays inside the AI pipeline (personas, NPC Reaction Engine, prompts, moderation). ✓

### A.1 Conflicts with the PRD / TECH_STACK (source of truth) — must resolve before they harden

| # | Plan says | PRD / TECH_STACK says | Action |
|---|---|---|---|
| C1 | AI-101: **OpenRouter** account | PRD §10 + TECH_STACK: **OpenAI API** | PM to confirm provider. If OpenRouter is intended (multi-model routing), update TECH_STACK §AI Layer + PRD §10. Until then, build against OpenAI. |
| C2 | BE-101: **AWS EC2** vs Supabase/Railway | PRD §10 + TECH_STACK: **Railway or Render**; Supabase optional | PM to resolve hosting before BE-101 truly starts. AWS EC2 is not in the PRD; adopting it requires a TECH_STACK update. |
| C3 | GE-101: **5 relationship vibes** (Friends/Rivals/Enemies/Lovers/Spicy) | PRD §4.1: **4 vibes** (Rival, Lover, Enemy, Friend); §3.2: **4 score dimensions** (Friendship, Romance, Rivalry, Danger) | Resolve the "4 vs 5" conflict the PM already flagged. "Spicy" has no PRD home. Pick one; update PRD §4.1 if 5 is kept. |
| C4 | Build delivers **2 worlds** (World 1 + World 2) | PRD §6.2 + Phase 5: **5 launch worlds**, all populated before store submission | This 4-week plan is a 2-world vertical slice, not the full PRD scope. BE-407 documents how worlds 3–5 get added later. Confirm client accepts 2-world delivery for this engagement. |
| C5 | GE-103/105: **Inner Voices, Proactive Aggression, Drama DNA knobs** | Not in PRD | These are Status AI parity features (reference product). Keep only if added to PRD as an addendum; otherwise descope. |
| C6 | Submission to **TestFlight / internal Play track** (RN-405) | PRD Phase 5: **final submission to both stores** | 4-week plan ends at internal QA tracks, not public store submission. Confirm that public submission is a separate post-engagement phase. |

### A.2 PRD coverage gaps to confirm (in PRD, light/absent in plan)

- **Fallout Dashboard** (PRD §5.7) is stubbed (RN-103) and fed by Sentiment Calculator (BE-302), but no explicit ticket wires it to live data. Confirm it ships live or as mock for the demo.
- **Calendar** (PRD §5.8) is stubbed (RN-103) only; no live-data ticket. Likely acceptable as mock for v1 — confirm.
- **Side Quests** (PRD §5.6) have no dedicated generation/endpoint ticket. Confirm deferred.
- **Multiplayer awareness indicator** (PRD §8) — "other real players active" — is unticketed. PRD calls the model TBD and post-launch; treat as out of this build's scope, confirm.
- **Energy Economy** (PRD §3.2/§7.3) implementation is folded into Day Progression (BE-401) + RN energy UI (RN-402), not a standalone engine ticket. Acceptable, but call it out so it isn't lost.

### A.3 Phase mapping (PRD §12 → this plan)

| PRD Phase | Where it lands |
|---|---|
| Phase 1 — Engine & Architecture | Week 1 (GE specs, schema, Architecture Doc, AI contracts) |
| Phase 2 — Core App Shell | Week 1 FE mock + Week 2 live wiring |
| Phase 3 — Gameplay Mechanics | Week 2 (Decision Events, DM, Notifications, Profiles) + Week 3 polish |
| Phase 4 — Progression, Monetisation & QA | Week 3 (Sentiment, ranking) + Week 4 (IAP, balancing, QA) |
| Phase 5 — Cross-Device QA & Submission | Week 4 partial (internal tracks, 2 worlds); full 5-world + public submission is **out of this 4-week scope** (C4/C6) |

---

## B. How to Use This Plan

### B.1 Ticket template

Every ticket below follows this shape:

- **Owner · Est · Deps · Blocks** — role, hour estimate, upstream tickets it needs, downstream tickets waiting on it.
- **Context** — why the ticket exists and how it fits the session loop / engine.
- **Refs** — exact PRD sections and spec docs to read before starting.
- **Deliverables** — concrete artifacts produced.
- **Acceptance** — testable checks. A ticket is Done only when all are met **and proven** (demo, test, or logged evidence), per [AGENTS.md](./AGENTS.md) guidelines.

### B.2 Definition of Ready (before a ticket starts)

1. All `Deps` tickets are Done.
2. Referenced PRD sections + specs are read.
3. Any C1–C6 conflict touching the ticket is resolved or has an explicit interim decision.

### B.3 Definition of Done (global)

1. Acceptance criteria met and demonstrated.
2. No regression to previously-accepted tickets (diff behaviour where relevant).
3. Specs/docs updated if behaviour changed.
4. For engine logic: at least one runnable check (test or assert-based self-check) that fails if the logic breaks.

### B.4 Label legend

`[BLOCKED]` needs an external decision · `[SPEC]` produces a document, not code · `[CARRYOVER]` deferred from a prior week · `[AT-RISK]` may slip the 40h budget.

---

## WEEK 1 — Full FE (Mock) + DB Design + Architecture Doc + Engine Specs + Partial Backend

**Goal:** **Demo-ready by EOD Day 3** (30 screens navigable on mock data) while hitting RN-103 plan checkpoint; schema finalized and signed off; engine specs handed to Backend; AI contracts written down.

**Week 1 hour model:** Each role has a **weekly cap** (TEAM_STRUCTURE) and **scheduled hours** per ticket below. Scheduled < cap = **in-week buffer** (contingency, blockers, polish — not extra scope). Do not pad tickets to fill 40h.

| Role | Weekly cap | Scheduled (lean) | In-week buffer |
|---|---|---|---|
| React Native Dev | 40h | **32h** | 8h |
| Backend Dev | 40h | **28h** | 12h |
| Game Engine Architect | 20h (project) | **13h** | 7h unused cap / reserve |
| AI Architect | 15h (of 50h project) | **11h** | 4h |

### Week 1 hour audit (why prior estimates were high)

| Pattern | Problem | Fix |
|---|---|---|
| Every RN/BE ticket = **8h** | Hides real effort; scaffold/docs ≠ auth/schema | Per-ticket estimates below |
| GE **18h** Week 1 | Mostly fill-in tables + one meeting; sub-tasks ≈ 2h15m content | **13h** scheduled; Drama DNA = 1-line descope not 3h |
| AI-101 **4h** | Provider eval bloated if PRD OpenAI is accepted | **2h** setup + test call |
| RN-101 **8h** | Expo + Router + context is half a day with templates | **5h** |
| RN-105 **8h** | Full responsive pass on 30 screens before Week 5 QA | **5h** — critical flows + API client stub only |

**RN/BE weekly caps stay 40h** (full-time). Buffer absorbs C2/C1 blocks, mid-Day-4 schema slip, and Day 3 demo fixes — not new tickets without PM approval.

**Screen inventory reference:** [SCREEN_INVENTORY.md](./SCREEN_INVENTORY.md) (47 total) · validation [docs/screen_inventory_validation.md](./docs/screen_inventory_validation.md). Week 1 delivers **30 of 47** navigable by Day 3 — not the full inventory.

### Week 1 RN — Screen plan (demo + plan reconciled)

| Metric | Count | Meaning |
|---|---|---|
| **Navigable by EOD Day 3** | **30** | RN-103 checkpoint + client demo |
| **Tier A — demo-grade** | **21** | Layout, mock data, transitions; walk the demo script |
| **Tier B — plan stub** | **9** | Reachable, placeholder UI, back nav works |
| **Out of Week 1 Day 3 scope** | **17** | Days 4–5 polish, Week 4 economy, or post-MVP (Settings, Apple/Guest auth, etc.) |

**Fidelity by tier**

- **Tier A:** Presentable in a client demo — themed, mock data, forward/back navigation works.
- **Tier B:** Satisfies RN-103 (“every PRD §5 surface reachable”) — thin placeholder OK; not required in demo script.

**Day 3 demo walkthrough (Tier A path):**  
`AUTH-01 → AUTH-02 → AUTH-03 (mock) → ONB-01…07 + CHAR-01/02/04 → GAME-01 → GAME-05 → GAME-06 → GAME-03 → GAME-07 → GAME-08 → GAME-09 → GAME-11` (+ Progress tab shows PROG-01 exists, even if Tier B stub).

**Overlays (not counted as screens; basic mock OK Day 3, polish Day 4):** post summary / XP toast, energy + day header on feed, scandal/crisis badges on notifications.

#### Day-by-day screen checklist

| Day | Ticket | Screens to complete (IDs) | Cumulative navigable |
|---|---|---|---|
| **1** | RN-101 | Nav shell only — no inventory screens “done” yet | 0 |
| **2** | RN-102 | **14 screens** — AUTH-01, AUTH-02, AUTH-03; ONB-01…07; CHAR-01, CHAR-02, CHAR-04; HOME-01 (Your Worlds switcher) | 14 |
| **3** | RN-103 | **+16 screens** — see Tier A/B tables below | **30** |
| **4** | RN-104 | Polish Tier A gameplay UI + shared components (no new screen count) | 30 |
| **5** | RN-105 | Responsive QA on all 30 | 30 |

**Tier A — demo-grade (21 screen IDs + bottom nav, complete by EOD Day 3)**

| ID | Screen | Ticket | Day |
|---|---|---|---|
| AUTH-01 | Splash | RN-102 | 2 |
| AUTH-02 | Welcome / Get Started | RN-102 | 2 |
| AUTH-03 | Google Sign In (mock tap-through) | RN-102 | 2 |
| ONB-01…03 | Introduction ×3 | RN-102 | 2 |
| ONB-04 | Age & content preferences | RN-102 | 2 |
| ONB-05 | World discovery (featured + top, both worlds) | RN-102 | 2 |
| ONB-06 | World preview | RN-102 | 2 |
| CHAR-01 | Character selection | RN-102 | 2 |
| CHAR-02 | Create yourself (CHAR-03 avatar merged here if time tight) | RN-102 | 2 |
| CHAR-04 | Relationship setup (4 vibes, data-driven) | RN-102 | 2 |
| ONB-07 | Skill preview / loading | RN-102 | 2 |
| GAME-01 | Social feed (energy + day header) | RN-103 | 3 |
| GAME-03 | Compose post (basic free text; full AI chips sharpen Day 4) | RN-103 | 3 |
| GAME-05 | Decision event overlay | RN-103 | 3 |
| GAME-06 | Decision result | RN-103 | 3 |
| GAME-07 | DM inbox | RN-103 | 3 |
| GAME-08 | Chat conversation | RN-103 | 3 |
| GAME-09 | Notifications (filters + Scandal/Crisis badges) | RN-103 | 3 |
| GAME-11 | Player profile | RN-103 | 3 |
| — | Bottom nav (Feed · Messages · Progress · Notifications · Profile) | RN-103 | 3 |

**Tier B — plan stubs (9 screen IDs, reachable by EOD Day 3; demo script may skip)**

| ID | Screen | Ticket | Day |
|---|---|---|---|
| HOME-01 | Your Worlds / continue playing (if not fully done Day 2) | RN-102 | 2–3 |
| GAME-02 | Post details / thread | RN-103 | 3 |
| GAME-04 | Reply thread | RN-103 | 3 |
| GAME-10 | NPC profile (tap from feed) | RN-103 | 3 |
| PROG-01 | Targets / milestones | RN-103 | 3 |
| PROG-02 | Skills | RN-103 | 3 |
| PROG-03 | Side quests | RN-103 | 3 |
| PROG-04 | Fallout dashboard | RN-103 | 3 |
| PROG-05 | Calendar | RN-103 | 3 |

*Progress tab may host PROG-01…05 as sub-routes — still counts as five reachable surfaces.*

**Explicitly NOT Day 3 (17 screens — later Week 1 or post-MVP)**

| When | Screen IDs |
|---|---|
| Day 4 (RN-104) | Component polish on GAME-01/03/04; relationship bars; engagement formatting; “Give me ideas” chips |
| Day 5 (RN-105) | Responsive pass on all 30 |
| Week 4 | ECO-01, ECO-02 |
| Post-MVP / optional | AUTH-04, AUTH-05, AUTH-06, GAME-12, SET-01…06, HOME-02…05 as separate screens |

**Deferred from full inventory (not Week 1):** Apple Sign-In, Guest login, email/password auth screens (PRD §10 = email + Google — add email UI when BE-105/RN-201 land Week 2), Settings module, Economy live IAP.

### React Native Dev (cap 40h · scheduled 32h)

#### RN-101 — Project scaffold (Day 1)
- **Owner:** RN · **Est:** 5h · **Deps:** none · **Blocks:** RN-102…105, RN-201
- **Screens:** None finalized — nav shell, `WorldContext`, folder structure only.
- **Context:** Foundation for the whole app. The WorldContext provider is critical because every screen renders against the *currently selected* `world_run` (PRD §3.3 parallel worlds, up to 3–5 isolated).
- **Refs:** PRD §3.3, §3.4; TECH_STACK §Client (Expo managed, RN); [SCREEN_INVENTORY.md](./SCREEN_INVENTORY.md) nav architecture.
- **Deliverables:** Expo project (managed workflow); navigation library wired (root stack + gameplay tab navigator skeleton); folder structure (`screens/`, `components/`, `api/`, `context/`, `theme/`, `config/`); `WorldContext` provider skeleton exposing `activeWorldRunId` + switch handler; TypeScript strict mode on; placeholder routes for auth, onboarding, gameplay stacks.
- **Acceptance:**
  - [ ] `expo start` boots on iOS and Android simulators with no red screen.
  - [ ] Navigating between two placeholder tabs works.
  - [ ] `WorldContext` provides and updates `activeWorldRunId` (logged on switch).
  - [ ] Folder structure documented in repo README.
  - [ ] Screen ID naming convention agreed (AUTH-/ONB-/GAME-/PROG- prefixes per inventory).

#### RN-102 — Theme system + Onboarding + World Switcher (Day 2)
- **Owner:** RN · **Est:** 8h · **Deps:** RN-101 · **Blocks:** RN-201, RN-202
- **Screens (14, Tier A except HOME-01 Tier B):** AUTH-01, AUTH-02, AUTH-03; ONB-01…07; CHAR-01, CHAR-02, CHAR-04; HOME-01 (Your Worlds switcher). **Skip Day 2:** AUTH-04/05/06, CHAR-03 as separate screen (merge avatar into CHAR-02), HOME-02…05 as separate routes.
- **Context:** Worlds are componentized (PRD §3.4); theme must be driven by mock `world_config`, never hardcoded, so World 2 drops in without code changes. Onboarding is the full PRD §4.1 flow. Auth is **mock UI only** (no live OAuth until RN-201 Week 2).
- **Refs:** PRD §4.1 (all sub-steps), §2 (familiar interface), §6.1 (world config contents). **Conflict C3** applies to Relationship Setup vibe count — build the vibe list data-driven so 4-vs-5 is a config change, not a rewrite.
- **Deliverables:** Theme provider reading `world_config` (colors, fonts, tone tokens); Tier A screens listed above with mock data; AUTH-03 mock tap-through into onboarding; "Your Worlds" switcher (HOME-01) listing ≥2 mock world runs.
- **Acceptance:**
  - [ ] **EOD Day 2:** 14 pre-gameplay screens navigable in sequence on mock data.
  - [ ] Swapping the mock `world_config` re-themes every onboarding screen with zero code edits.
  - [ ] All §4.1 steps reachable; self-character form captures name/handle/avatar.
  - [ ] Relationship Setup renders vibes from a config array (count not hardcoded).
  - [ ] World Switcher sets `activeWorldRunId` and enters gameplay stack.

#### RN-103 — Gameplay + progression stubs + bottom nav `[Day-3 milestone]` (Day 3)
- **Owner:** RN · **Est:** 8h · **Deps:** RN-101, RN-102 · **Blocks:** RN-104, all RN-2xx
- **Screens (+16 → 30 cumulative):**
  - **Tier A (8):** GAME-01, GAME-03, GAME-05, GAME-06, GAME-07, GAME-08, GAME-09, GAME-11 + bottom nav (Feed · Messages · Progress · Notifications · Profile).
  - **Tier B (8):** GAME-02, GAME-04, GAME-10; PROG-01…05 (reachable from Progress tab).
- **Context:** Day-3 milestone = **demo-ready** (21 Tier A + 9 Tier B = 30 navigable) and **plan-compliant** (every PRD §5 surface reachable). De-risks the build by proving the full nav graph before component polish.
- **Refs:** PRD §5.1–5.9; [docs/screen_inventory_validation.md](./docs/screen_inventory_validation.md) §2.
- **Deliverables:** All 16 gameplay/progression screens stubbed or demo-grade; bottom nav wired inside active world; Decision Event as full-screen modal; mock trigger for GAME-05 from feed; basic post-summary toast overlay (full polish Day 4).
- **Acceptance:**
  - [ ] **Day-3 checkpoint:** **30 screens** navigable on mock data (14 from Day 2 + 16 from Day 3).
  - [ ] **Demo script** runs end-to-end on Tier A path without dead ends.
  - [ ] Every PRD §5 surface reachable (including PROG-04 Fallout, PROG-05 Calendar — Tier B OK).
  - [ ] Decision Event overlay opens as full-screen modal over feed (PRD §5.2).
  - [ ] Back/close navigation returns to correct prior screen on both platforms.
  - [ ] Both mock worlds enter gameplay with distinct `world_config` theme.

#### RN-104 — Reusable component library (Day 4)
- **Owner:** RN · **Est:** 6h · **Deps:** RN-103 · **Blocks:** RN-203, RN-204
- **Screens:** No new screen IDs — polish existing Tier A gameplay surfaces (GAME-01, GAME-03, GAME-04) + shared overlays.
- **Context:** Shared primitives prevent divergence between the two worlds and keep the feed consistent with PRD §5.1. Upgrades Day-3 basic compose/toast to PRD fidelity.
- **Refs:** PRD §5.1 (feed card, engagement numbers), §5.5 (relationship bars 0–100), §5.1 (compose, post summary toast), §7 (coin/XP widget).
- **Deliverables:** Extract/refactor into shared components from existing Day-3 screens (not a greenfield library): feed card, NPC card, relationship bars, coin/XP header, compose, post-summary toast.
- **Acceptance:**
  - [ ] Components render from typed props with mock data in a component gallery screen.
  - [ ] GAME-01, GAME-03, GAME-04 use shared components (not one-off layouts).
  - [ ] Relationship bars show all 4 PRD §3.2 dimensions with +/- deltas.
  - [ ] Engagement numbers format to millions (e.g., `1.2M`) per PRD §5.1.
  - [ ] “Give me ideas” chip surfaces additional suggestions on compose.

#### RN-105 — Responsive spot-check + typed API client prep (Day 5)
- **Owner:** RN · **Est:** 5h · **Deps:** RN-102, RN-103, RN-104 · **Blocks:** RN-201
- **Screens:** Spot-check **demo path + Tier A gameplay** (not exhaustive 30-screen audit — full cross-device QA is Week 5).
- **Context:** Cross-device consistency is a named PRD risk (Phase 5). Prepping the typed API client now means Week 2 is pure wiring.
- **Refs:** PRD §12 Phase 5; TECH_STACK §Backend (REST). Endpoint contracts come from BE-105.
- **Deliverables:** Layout spot-check on demo path + one small/large device per OS; typed API client stub (base URL, auth header, types matching BE-105).
- **Acceptance:**
  - [ ] No clipped layouts on demo path, both OSes.
  - [ ] API client compiles against BE-105 endpoint types; one mock call round-trips.
  - [ ] Demo walkthrough re-run on one iOS + one Android device passes.

### Backend Dev (cap 40h · scheduled 28h)

#### BE-101 — Repo + hosting config `[BLOCKED]` (Conflict C2)
- **Owner:** Backend · **Est:** 4h · **Deps:** PM resolves C2 · **Blocks:** BE-105, BE-306, all deploys
- **Context:** Cannot finalize hosting until AWS EC2 vs Supabase/Railway is decided. PRD/TECH_STACK say Railway/Render + optional Supabase; AWS EC2 is a divergence.
- **Refs:** PRD §10, §11; TECH_STACK §Backend, §Data. §A.1 C2.
- **Deliverables:** Repo init (Node + Express + TypeScript); Docker Compose for local Postgres; hosting config for the chosen target; `.env.example` documenting all required vars (DB URL, OAuth client IDs, LLM key, RevenueCat key) — **no secrets committed**.
- **Acceptance:**
  - [ ] `docker compose up` brings up Postgres + API locally.
  - [ ] Hosting target chosen and recorded in TECH_STACK.
  - [ ] `.env.example` complete; `.gitignore` excludes `.env`.

#### BE-102 — Core schema draft
- **Owner:** Backend · **Est:** 5h · **Deps:** BE-101 · **Blocks:** BE-103, BE-104, GE-105
- **Context:** Multi-run support (`world_runs`) is the backbone of PRD §3.3 parallel isolated worlds. Templates vs runs separation enables PRD §3.4 componentized worlds.
- **Refs:** PRD §3.3, §3.4, §6.1; §10 (PostgreSQL).
- **Deliverables:** Tables: `users`, `world_templates`, `world_runs`, `npcs`, `npc_personas`. Circulated to Game Engine Architect (GE-105) for validation.
- **Acceptance:**
  - [ ] `world_runs` keys every game-state row so two runs never share state.
  - [ ] `world_templates` holds reusable config; `world_runs` references a template.
  - [ ] Migration runs clean on a fresh DB.

#### BE-103 — Gameplay schema draft + indexes
- **Owner:** Backend · **Est:** 6h · **Deps:** BE-102 · **Blocks:** BE-104, BE-2xx
- **Context:** These tables back the entire engine: relationships, story progression, scandals, decision events, skills, moderation, notifications, milestones.
- **Refs:** PRD §3.2 (all engine components), §5.2 (Decision Events), §5.4 (Notifications), §5.6 (Milestones/Skills), §3.5 (moderation).
- **Deliverables:** Tables: `relationships` (4 dimensions, 0–100), `story_arcs`, `story_beats`, `scandals`, `decision_events`, `decision_choices`, `outcome_templates`, `skill_progress`, `moderation_logs`, `notifications`, `milestones`; indexes on all FKs.
- **Acceptance:**
  - [ ] `relationships` stores Friendship/Romance/Rivalry/Danger per (player, npc, world_run).
  - [ ] All FKs indexed; `EXPLAIN` shows index use on a sample relationship query.
  - [ ] Schema supports outcome branching (choice → outcome_template).

#### BE-104 — Schema finalize + seeding pipeline start
- **Owner:** Backend · **Est:** 5h · **Deps:** BE-103, GE-105 feedback · **Blocks:** BE-105, content seeding
- **Context:** Worlds must be addable from config (PRD §3.4) — including by the client with AI tools — so the seeding loader format is a first-class deliverable, not an afterthought.
- **Refs:** PRD §3.4; §6.1; GE-105 validation notes.
- **Deliverables:** Architect feedback incorporated; schema frozen for Week 2; seeding config format (JSON/YAML) defined; loader structure scaffolded.
- **Acceptance:**
  - [ ] Architect's table-validation comments addressed or explicitly deferred with reason.
  - [ ] A sample world config file loads World 1 NPCs/personas into the DB.
  - [ ] Schema tagged/frozen; later changes go through migration.

#### BE-105 — Auth + API scaffolding + Architecture Doc
- **Owner:** Backend · **Est:** 8h · **Deps:** BE-101, BE-104 · **Blocks:** RN-201, RN-105
- **Context:** Auth and the endpoint contracts unblock all Week 2 FE wiring. The Architecture Doc is the Phase 1 deliverable (PRD §12).
- **Refs:** PRD §10 (Email + Google OAuth, REST); §12 Phase 1; TECH_STACK §Data & Auth.
- **Deliverables:** Email/password + Google OAuth; Auth/User/World endpoint scaffolds with typed contracts; Architecture Document compiled from Day-2 joint meeting + Day-4 schema sign-off.
- **Acceptance:**
  - [ ] Sign-up, login, Google OAuth round-trip; JWT/session issued.
  - [ ] Endpoint contracts published for RN-105 to type against.
  - [ ] Architecture Doc covers schema, API surface, engine component boundaries, and the Backend-absorbs-engine decision (TEAM_STRUCTURE gap, Resolution #2).

### Game Engine Architect (cap 20h project · scheduled 13h) `[SPEC]` — no code

#### GE-101 — Relationship System spec (Conflict C3)
- **Owner:** GE Architect · **Est:** 2h · **Deps:** none · **Blocks:** BE-202
- **Context:** Defines how vibes seed scores and how actions move them. Heart of the game per PRD §2. **Detailed Day-1 sub-task spec + fill-in tables:** [docs/game_engine_architect_brief.md](./docs/game_engine_architect_brief.md) §3.
- **Refs:** PRD §3.2 (4 dimensions, 0–100), §4.1 (vibes), §5.5 (badges). **Must reconcile C3 (4 vs 5 vibes).**
- **Deliverables:** Vibe→initial-score mapping; action-delta rule table (post/reply/DM/event-choice → score deltas per dimension); badge thresholds (PRD §5.5 badge list).
- **Acceptance:**
  - [ ] Spec states the resolved vibe count and maps each vibe to the 4 PRD dimensions.
  - [ ] Every player action type has a defined delta rule.
  - [ ] Badge thresholds are unambiguous and implementable by BE-202 without further questions.

#### GE-102 — XP & Skill Progression spec
- **Owner:** GE Architect · **Est:** 2h · **Deps:** none · **Blocks:** BE-204
- **Context:** Drives consequence/progression (PRD §2, §7). All values configurable per world (PRD §3.2).
- **Refs:** PRD §3.2 (XP & Skill Engine), §7.1–7.2, §5.6, §6.2 (World 1 skills).
- **Deliverables:** XP value per action; level curve; skill-point cost table; skill-tier descriptors; milestone completion criteria format (e.g., "Get Verified = Clutch Posting + Trash Talk thresholds").
- **Acceptance:**
  - [ ] XP/level/skill values expressed as per-world config keys, not constants.
  - [ ] Milestone criteria reference skill thresholds in a machine-checkable form.

#### GE-103 — Engine-AI Integration Contract `[SPEC]` `[joint with AI-102]`
- **Owner:** GE Architect + AI Architect · **Est:** 0.5h · **Deps:** none · **Blocks:** BE-205, AI-201, AI-202
- **Context:** Single biggest coordination risk: who owns grading, deltas, moderation scope. PM must ensure it is written, not just discussed.
- **Refs:** PRD §3.2 (NPC Reaction Engine, Sentiment), §5.2 (Decision Event grading), §3.5 (moderation). **Inner Voices / Proactive Aggression = C5 (not in PRD).**
- **Deliverables:** Written contract: Decision Event grading mechanism; relationship/sentiment delta ownership (engine vs AI); NPC context field list passed to the LLM; moderation scope boundary; ownership + frequency of any C5 features (or their descope).
- **Acceptance:**
  - [ ] Document signed by both architects and circulated to Backend.
  - [ ] Delta ownership is unambiguous (no field is owned by both).
  - [ ] C5 features are either PRD-bound (addendum referenced) or marked descoped.

#### GE-104 — Scandal Lifecycle + Decision Event outcome mapping
- **Owner:** GE Architect · **Est:** 2h · **Deps:** GE-103 · **Blocks:** BE-208, BE-205
- **Context:** Scandals are the dramatic engine; outcome mapping makes Decision Events consequential (PRD §5.2).
- **Refs:** PRD §5.2, §5.4 (SCANDAL/CRISIS badges), §3.1 (semi-deterministic layer).
- **Deliverables:** Five-phase scandal thresholds; two-lane split definition; fizzle conditions; Decision Event choice→outcome mapping using GE-103 agreements.
- **Acceptance:**
  - [ ] Each scandal phase has explicit entry/exit thresholds.
  - [ ] Every Decision Event choice maps to a distinct outcome (media post, NPC reactions, DM, sentiment shift) per PRD §5.2.

#### GE-105 — Schema validation (Conflict C5 drama DNA descoped from hours)
- **Owner:** GE Architect · **Est:** 1h · **Deps:** BE-102, BE-103 · **Blocks:** BE-104
- **Context:** Schema validation only. Drama DNA (C5) = one-line descope note in handoff, not a separate spec pass.
- **Refs:** PRD §2 (drama intensity player-driven), §3.2; BE-102/103 schema.
- **Deliverables:** Validation pass on `relationships`/`scandals`/`skill_progress`/`outcome_templates`; C5 drama DNA marked descoped unless client adds PRD addendum.
- **Acceptance:**
  - [ ] Written validation notes returned to BE-104.
  - [ ] Any schema gap that would block BE-2xx is identified now, not in Week 2.
  - [ ] Drama DNA flagged descoped or PRD-bound (no numeric presets unless addendum).

#### GE-106 — Final sign-off + consolidated handoff
- **Owner:** GE Architect · **Est:** 1h · **Deps:** GE-101…105 · **Blocks:** BE-201…208
- **Context:** Backend implements from this single handoff doc across Weeks 2–4 with **~7h architect cap remaining** (clarification only) — handoff must be complete.
- **Refs:** All GE-1xx outputs.
- **Deliverables:** Consolidated specs handoff document (relationship, XP/skill, scandal, outcome mapping, drama DNA); sign-off call with Backend.
- **Acceptance:**
  - [ ] Backend confirms the handoff is implementable without further architect time beyond remaining cap.
  - [ ] Handoff doc versioned and linked from the Architecture Doc (BE-105).

### AI Architect / AI Consultant (cap 15h Week 1 · scheduled 11h of 50h project)

#### AI-101 — Provider eval + account setup (Conflict C1)
- **Owner:** AI · **Est:** 2h · **Deps:** PM resolves C1 · **Blocks:** AI-201
- **Context:** If PRD OpenAI is accepted (default), skip multi-provider eval — setup key + one test call only.
- **Refs:** PRD §10; TECH_STACK §AI Layer; §A.1 C1.
- **Deliverables:** Provider evaluation note; account setup for the chosen provider; model + cost baseline.
- **Acceptance:**
  - [ ] Chosen provider recorded in TECH_STACK (PRD §10 updated if not OpenAI).
  - [ ] A test completion call succeeds with the project key.

#### AI-102 — Joint meeting with GE Architect `[paired with GE-103]`
- **Owner:** AI · **Est:** 2h · **Deps:** none · **Blocks:** AI-201, AI-202
- **Context:** Same session as GE-103; AI side of the integration contract.
- **Refs:** See GE-103.
- **Deliverables:** AI-side acceptance of the Integration Contract (context fields, moderation handshake, delta ownership).
- **Acceptance:**
  - [ ] AI Architect co-signs GE-103.

#### AI-103 — Persona schema + first-draft personas (both worlds)
- **Owner:** AI · **Est:** 4h · **Deps:** AI-102 · **Blocks:** AI-201
- **Context:** **Key NPCs only** for Week 1 (not full 12-NPC roster per world). Remaining personas Week 2 (AI-201).
- **Refs:** PRD §3.2 (persona-consistent), §5.3 (voice archetypes), §6.2 (World 1 cast).
- **Deliverables:** Persona schema (system-prompt structure, voice traits, relationship sensitivity); first-draft personas for World 1 and World 2 NPCs.
- **Acceptance:**
  - [ ] Persona schema maps to `npc_personas` (BE-102).
  - [ ] Each World 1 + World 2 **key** NPC has a draft persona with a distinct voice per PRD §5.3.

#### AI-104 — Moderation contract + prompt architecture + integration plan
- **Owner:** AI · **Est:** 3h · **Deps:** AI-102, AI-103 · **Blocks:** BE-207, AI-203
- **Context:** All AI content must pass moderation before display (PRD §3.5). Backend integrates per this plan.
- **Refs:** PRD §3.5 (blacklist, store policies, celebrity-name handling); GE-103 moderation scope.
- **Deliverables:** Two-step moderation gate design; prompt architecture doc; LLM integration plan handed to Backend.
- **Acceptance:**
  - [ ] Moderation covers the full PRD §3.5 blacklist + store-policy alignment + celebrity-name modification.
  - [ ] Integration plan is concrete enough for BE-207 to implement.

### PM (no fixed hours)
- Resolve **C2** (hosting) before BE-101 truly starts and **C1** (provider) before AI-101.
- Get client confirmation on: World 2 content readiness (C4), custom-NPC terminology clarification, and the **C3** relationship vibe count (4 vs 5).
- Facilitate the GE-103/AI-102 joint meeting; ensure the Integration Contract is **written down**.
- Daily standups; groom Week 2 backlog.
- **EOD Day 2:** confirm 14 pre-gameplay screens navigable (RN-102).
- **EOD Day 3:** run demo walkthrough + RN-103 checkpoint — **30 screens** navigable (21 Tier A + 9 Tier B); PM signs off before RN-104 polish starts.

---

## WEEK 2 — Both Worlds Live, Vertical Slice

**Goal:** End-to-end vertical slice on live data for World 1 + World 2, switchable mid-session. **Totals:** RN 40h · Backend 40h · AI 15h · GE Architect on **7h cap remaining** (clarification only).

**`[AT-RISK]` Backend's 40h now covers original API work *plus* engine implementation (TEAM_STRUCTURE Resolution #2). It fits 40h only by deferring isolation/dual-config testing to Week 3 (BE-301). Hard checkpoint at week end.**

### React Native Dev (40h)

#### RN-201 — Wire Auth + Onboarding to live API
- **Owner:** RN · **Est:** 8h · **Deps:** RN-105, BE-105 · **Blocks:** RN-202
- **Context:** First live integration; everything downstream needs a real session.
- **Refs:** PRD §4.1; BE-105 contracts.
- **Deliverables:** Live sign-up/login/Google OAuth; onboarding writes character + relationship-setup choices to the API; session persisted.
- **Acceptance:**
  - [ ] New user completes onboarding and lands in a live `world_run`.
  - [ ] Relationship-setup vibes persist to `relationships` (BE-202) with correct seed scores.
  - [ ] Session survives app restart.

#### RN-202 — Wire World Selection/Preview/Switcher + begin Feed binding
- **Owner:** RN · **Est:** 8h · **Deps:** RN-201, BE-201 · **Blocks:** RN-203
- **Context:** Parallel-worlds UX (PRD §3.3) must read live `world_run` data and switch context cleanly.
- **Refs:** PRD §3.3, §4.1 (World Selection/Preview); BE-201.
- **Deliverables:** Selection/Preview/Switcher bound to live `world_runs`; Feed begins consuming the Feed Compositor endpoint.
- **Acceptance:**
  - [ ] Switching worlds re-fetches that run's feed and never shows the other run's content.
  - [ ] World Preview shows live pre-join NPC posts.

#### RN-203 — Feed live rendering complete
- **Owner:** RN · **Est:** 8h · **Deps:** RN-104, RN-202, BE-201 · **Blocks:** RN-205
- **Context:** The feed is the primary surface (PRD §5.1); compose drives most player actions and energy spend.
- **Refs:** PRD §5.1 (feed content, post actions, compose, suggestion chips), §7.3 (energy).
- **Deliverables:** Live feed rendering (posts, engagement numbers, pinned/live tags); compose posting to API; suggestion chips + "Give me ideas"; post summary toast (XP, follower delta, stat change, flavor).
- **Acceptance:**
  - [ ] Posting creates a live entry, spends energy, and shows the summary toast (PRD §5.1).
  - [ ] Suggestion chips are scenario-voiced from live data.
  - [ ] Feed reflects new content after an action without full reload.

#### RN-204 — DM Inbox + Notifications wired live
- **Owner:** RN · **Est:** 8h · **Deps:** RN-203, BE-205 · **Blocks:** —
- **Context:** PRD §5.3 DM voices and §5.4 notification badges (incl. SCANDAL/CRISIS) are core feedback channels.
- **Refs:** PRD §5.3, §5.4.
- **Deliverables:** DM threads per NPC with live history + reply; Notifications feed with filters (All/Verified/Mentions) and badge types (incl. SCANDAL amber, CRISIS red).
- **Acceptance:**
  - [ ] Replying in a DM updates that NPC's relationship score (BE-202).
  - [ ] SCANDAL/CRISIS badges render on the right story events.
  - [ ] Filters work on live data.

#### RN-205 — Decision Event overlay live + dual-run switch test
- **Owner:** RN · **Est:** 8h · **Deps:** RN-203, BE-206, BE-205 · **Blocks:** RN-301
- **Context:** Signature mechanic (PRD §5.2). Also the first real test of mid-session world switching (PRD §3.3).
- **Refs:** PRD §5.2 (structure, outcome, trigger), §3.3.
- **Deliverables:** Decision Event overlay wired to live trigger + outcome API (choices, free-text, "Give me ideas", result screen); validated switching between two live runs mid-session.
- **Acceptance:**
  - [ ] A live trigger fires the overlay; each choice yields its mapped outcome (PRD §5.2).
  - [ ] Result screen animates XP, shows follower delta + top NPC reaction + flavor.
  - [ ] Switching runs mid-event does not leak state between runs.

### Backend Dev (40h — API + engine implementation combined)

#### BE-201 — Feed Compositor endpoint
- **Owner:** Backend · **Est:** 5h · **Deps:** BE-104, GE-106 · **Blocks:** RN-202, RN-203
- **Context:** PRD §3.2 Feed Compositor. Must serve from cached/derived `feed_entries`, **never computed fresh per request**, for performance (sets up BE-303/304).
- **Refs:** PRD §3.2 (Feed Compositor), §5.1.
- **Deliverables:** `GET` feed endpoint reading precomputed `feed_entries`; mixes authored + generated content ordered for a "mid-drama" feel.
- **Acceptance:**
  - [ ] Endpoint returns a composed feed scoped to one `world_run`.
  - [ ] No per-request recomputation (verified by log/trace); entries are read, not assembled live.

#### BE-202 — Relationship Manager (implements GE-101)
- **Owner:** Backend · **Est:** 6h · **Deps:** BE-103, GE-101/106 · **Blocks:** RN-201, RN-204, BE-203
- **Context:** Heart of the game (PRD §2). Every action shifts the graph in real time (PRD §3.2).
- **Refs:** PRD §3.2, §5.5; GE-101 spec.
- **Deliverables:** Score engine for Friendship/Romance/Rivalry/Danger (0–100); delta application per GE-101 rule table; badge derivation; seed from onboarding vibes.
- **Acceptance:**
  - [ ] Each action type applies the GE-101 delta and clamps 0–100.
  - [ ] Badges derive correctly at thresholds.
  - [ ] **Runnable check:** unit test asserting a sequence of actions produces the spec's expected scores.

#### BE-203 — NPC + Relationship API endpoints
- **Owner:** Backend · **Est:** 5h · **Deps:** BE-202 · **Blocks:** RN-204 (profiles)
- **Context:** Powers NPC/player profiles (PRD §5.5) with live scores + deltas.
- **Refs:** PRD §5.5.
- **Deliverables:** Endpoints for NPC profile (bio, followers, verified, recent posts, relationship bars) and player relationships list.
- **Acceptance:**
  - [ ] NPC profile returns all 4 dimensions with current value + last delta.
  - [ ] Player profile lists all active relationships with scores.

#### BE-204 — XP & Skill Engine (implements GE-102)
- **Owner:** Backend · **Est:** 5h · **Deps:** BE-103, GE-102/106 · **Blocks:** Week 4 progression UI
- **Context:** PRD §3.2/§7. Configurable per world.
- **Refs:** PRD §3.2, §7.1–7.2; GE-102 spec.
- **Deliverables:** XP accrual per action; level-up awarding skill points; skill upgrade application; milestone completion evaluation.
- **Acceptance:**
  - [ ] XP/level/skill values read from world config (no hardcoded constants).
  - [ ] Level-up awards points; milestone criteria evaluate correctly.
  - [ ] **Runnable check:** test that an XP sequence crosses a level boundary and grants the right points.

#### BE-205 — DM + Decision Event endpoints
- **Owner:** Backend · **Est:** 5h · **Deps:** BE-103, GE-104/106, GE-103 · **Blocks:** RN-204, RN-205
- **Context:** PRD §5.2/§5.3. Outcome mapping from GE-104; AI generation boundary from GE-103.
- **Refs:** PRD §5.2, §5.3; GE-103/104.
- **Deliverables:** DM thread/message endpoints; Decision Event endpoints (events, choices, outcome_templates) returning mapped outcomes.
- **Acceptance:**
  - [ ] DM reply persists and triggers relationship update.
  - [ ] Each Decision Event choice returns its GE-104 outcome bundle.

#### BE-206 — Event Scheduler (implements engine)
- **Owner:** Backend · **Est:** 5h · **Deps:** BE-103, GE-106 · **Blocks:** RN-205
- **Context:** PRD §3.2 — fires events by day progression, story momentum, level, relationship thresholds.
- **Refs:** PRD §3.2 (Event Scheduler), §5.2 (trigger logic), §5.9 (day progression).
- **Deliverables:** Scheduler that selects/fires the next Decision Event based on day, level, and relationship state per world's authored beat sequence.
- **Acceptance:**
  - [ ] Advancing a day or crossing a relationship threshold queues the correct next event.
  - [ ] **Runnable check:** test that scheduler picks the expected beat given a fixture game state.

#### BE-207 — `ai_generations` wiring + simulation logging
- **Owner:** Backend · **Est:** 4h · **Deps:** BE-104, AI-104 · **Blocks:** AI-203
- **Context:** Tracks every AI generation with provider + source FK; required for moderation auditing (PRD §3.5) and cost review (AI-304). Provider column accommodates C1 outcome.
- **Refs:** PRD §3.5; AI-104 integration plan; §A.1 C1.
- **Deliverables:** `ai_generations` table wired with `provider` column + FK to source content; simulation/event logging hooks.
- **Acceptance:**
  - [ ] Every AI call is logged with provider, prompt ref, and source content FK.
  - [ ] Moderation outcomes are queryable from logs.

#### BE-208 — Scandal Lifecycle v1 (implements GE-104)
- **Owner:** Backend · **Est:** 5h · **Deps:** BE-103, GE-104/106 · **Blocks:** RN-204 (scandal badges)
- **Context:** PRD §5.4 SCANDAL/CRISIS. v1 is single-lane, five-phase (two-lane added BE-301).
- **Refs:** PRD §5.4, §3.1; GE-104 spec.
- **Deliverables:** Single-lane five-phase scandal state machine with thresholds + fizzle conditions; emits SCANDAL/CRISIS notifications.
- **Acceptance:**
  - [ ] A scandal advances through all five phases per GE-104 thresholds.
  - [ ] Fizzle conditions end a scandal correctly.

**`[AT-RISK]` Deferred to Week 3 (BE-301):** concurrent `world_run` isolation testing and engine-vs-both-configs testing — full Day-5 tasks that don't fit this 40h. Slot them explicitly as the first thing in Week 3, not as work pretended-done here.

### AI Architect (15h of 50h)

#### AI-201 — NPC Reaction Engine v1 (both worlds)
- **Owner:** AI · **Est:** 5h · **Deps:** AI-103, AI-104, GE-103, BE-207 · **Blocks:** AI-203
- **Context:** PRD §3.2 — persona-consistent reactions varying by relationship score.
- **Refs:** PRD §3.2, §5.3; GE-103 context fields.
- **Deliverables:** Generation pipeline producing persona-consistent NPC posts/DMs/notifications for World 1 + World 2, parameterized by relationship score.
- **Acceptance:**
  - [ ] Reactions stay in persona voice and shift tone with relationship score.
  - [ ] Works for both worlds from config (no per-world code fork).

#### AI-202 — Decision Event outcome generation + prompt templates
- **Owner:** AI · **Est:** 5h · **Deps:** AI-201, GE-104 · **Blocks:** —
- **Context:** Generates the per-choice outcome content the engine maps (PRD §5.2).
- **Refs:** PRD §5.2; GE-104 outcome mapping.
- **Deliverables:** Prompt templates producing differentiated outcomes per choice (media post, NPC reactions, DM, flavor).
- **Acceptance:**
  - [ ] Distinct choices yield meaningfully distinct generated outcomes.

#### AI-203 — Moderation integrated live + end-to-end test
- **Owner:** AI · **Est:** 5h · **Deps:** AI-104, AI-201, BE-207 · **Blocks:** demo readiness
- **Context:** No AI content surfaces without passing moderation (PRD §3.5).
- **Refs:** PRD §3.5; AI-104 moderation contract.
- **Deliverables:** Moderation gate wired into the live pipeline; first end-to-end test of generation → moderation → display.
- **Acceptance:**
  - [ ] Blacklisted content is blocked before display and logged (BE-207).
  - [ ] Clean content flows to the feed/DM end to end.

### Game Engine Architect — reserve (≤7h cap remaining)
- On-call only, for quick clarification while Backend implements GE-101/102/104 in code. Not scheduled work.

### PM
- Daily check on BE-202/204/206/208 against the 40h budget — first real test of Resolution #2.
- Mid-sprint risk review: decide whether isolation testing must pull forward.
- **Hard end-of-Week-2 checkpoint** (not just status): if Backend is behind, descope now (see §"The One Thing to Watch") rather than discovering the squeeze in Week 3 demo prep.

---

## WEEK 3 — Demo Build, Both Worlds Polished

**Goal:** Client-demo-ready build for both worlds. **Totals:** RN 40h · Backend 40h · AI 20h (heaviest AI week).

**`[AT-RISK]` Heaviest compression risk of the project. Backend's 40h covers original tasks (perf, analytics, deployment, load testing, bug fixes) *plus* original engine tasks (Sentiment Calculator, feed ranking, story balancing ×2, relationship tuning). This is realistically >40h — see the cut order below.**

### React Native Dev (40h)

#### RN-301 — Loading + skeleton states
- **Owner:** RN · **Est:** 8h · **Deps:** RN-205 · **Blocks:** RN-305
- **Context:** Live AI generation has latency; skeletons keep the feed feeling alive (PRD §2 "real, chaotic social media moment").
- **Refs:** PRD §5.1, §2.
- **Deliverables:** Loading + skeleton states across all screens.
- **Acceptance:**
  - [ ] No blank screens during fetch/generation on either OS.

#### RN-302 — Error handling + retry
- **Owner:** RN · **Est:** 8h · **Deps:** RN-205 · **Blocks:** RN-305
- **Context:** AI/API calls can fail; the demo must degrade gracefully.
- **Refs:** B.3 DoD (no data loss).
- **Deliverables:** API-failure states, retry patterns, user-safe error messaging.
- **Acceptance:**
  - [ ] A forced API failure shows a retry path, never a crash or lost compose draft.

#### RN-303 — Animation polish
- **Owner:** RN · **Est:** 8h · **Deps:** RN-203, RN-205 · **Blocks:** RN-305
- **Context:** Post toast / XP counter / Decision Event transitions are signature feel (PRD §5.1, §5.2).
- **Refs:** PRD §5.1 (toast), §5.2 (XP animation, transitions).
- **Deliverables:** Polished post toast, XP counter animation, Decision Event transitions.
- **Acceptance:**
  - [ ] Animations run smoothly (no jank) on a mid-tier device, both OSes.

#### RN-304 — World-switch UX + cross-world visual consistency
- **Owner:** RN · **Est:** 8h · **Deps:** RN-202 · **Blocks:** RN-305
- **Context:** Two themed worlds must both look first-class (PRD §3.4, §6.1).
- **Refs:** PRD §3.3, §3.4, §6.1.
- **Deliverables:** World-switch UX polish; visual consistency pass across both themes.
- **Acceptance:**
  - [ ] Both worlds render with no theme bleed; switch is smooth and obvious.

#### RN-305 — Final UX pass + demo dry-run support
- **Owner:** RN · **Est:** 8h · **Deps:** RN-301…304 · **Blocks:** demo
- **Context:** Supports the PM-run client demo.
- **Refs:** PRD §4.2 (session loop is the demo spine).
- **Deliverables:** Final UX pass; demo-script dry-run support.
- **Acceptance:**
  - [ ] Full §4.2 session loop runs clean end to end in a rehearsal on both worlds.

### Backend Dev (40h)

#### BE-301 — `[CARRYOVER]` Isolation testing + scandal lane column
- **Owner:** Backend · **Est:** 3h · **Deps:** BE-208 · **Blocks:** BE-309
- **Context:** Deferred from Week 2. Confirms PRD §3.3 isolation; adds the two-lane scandal column (GE-104) on top of BE-208 v1.
- **Refs:** PRD §3.3; GE-104.
- **Deliverables:** Concurrent `world_run` isolation tests; scandal `lane` column added.
- **Acceptance:**
  - [ ] **Runnable check:** test proving two concurrent runs never cross-contaminate state.
  - [ ] Two-lane scandals supported.

#### BE-302 — Sentiment Calculator
- **Owner:** Backend · **Est:** 5h · **Deps:** BE-103, GE-106 · **Blocks:** Fallout Dashboard (A.2)
- **Context:** PRD §3.2/§5.7 — Love/Chaotic/Hate, updated after every action/event.
- **Refs:** PRD §3.2, §5.7.
- **Deliverables:** Sentiment engine producing Love/Chaotic/Hate breakdown per `world_run`, updated on each action.
- **Acceptance:**
  - [ ] Three dimensions sum to a coherent breakdown and move after actions.
  - [ ] **Runnable check:** test that a known action set yields expected sentiment direction.

#### BE-303 — Feed ranking logic
- **Owner:** Backend · **Est:** 5h · **Deps:** BE-201 · **Blocks:** RN demo polish
- **Context:** PRD §5.1 chaotic-feed ordering; writes `rank_score` into `feed_entries` (keeps BE-201's no-recompute rule).
- **Refs:** PRD §5.1, §3.2 (Feed Compositor).
- **Deliverables:** Virality scoring + `rank_score` persisted on `feed_entries`.
- **Acceptance:**
  - [ ] Feed orders by `rank_score`; high-impact posts surface near top.

#### BE-304 — Performance optimization
- **Owner:** Backend · **Est:** 5h · **Deps:** BE-201, BE-203 · **Blocks:** demo
- **Context:** Feed + relationship endpoints are hottest paths.
- **Refs:** PRD §3.2; BE-103 indexes.
- **Deliverables:** Query tuning on feed + relationship endpoints.
- **Acceptance:**
  - [ ] Feed and relationship endpoints meet an agreed latency budget under demo load.

#### BE-305 — Analytics + logging instrumentation
- **Owner:** Backend · **Est:** 4h · **Deps:** BE-207 · **Blocks:** Week 4 monitoring
- **Context:** Visibility into engine + AI behaviour for tuning and demo confidence.
- **Refs:** PRD §3.2; BE-207.
- **Deliverables:** Structured logging + analytics on key actions, generations, and errors.
- **Acceptance:**
  - [ ] Key events are queryable; errors are traceable to a request.

#### BE-306 — Production deployment setup
- **Owner:** Backend · **Est:** 5h · **Deps:** BE-101 (C2 resolved) · **Blocks:** Week 4 release
- **Context:** Needs C2 hosting decision locked.
- **Refs:** PRD §10; TECH_STACK §Backend; §A.1 C2.
- **Deliverables:** Environment split (dev/prod), prod configs, deploy pipeline on the chosen host.
- **Acceptance:**
  - [ ] A deploy reaches prod with prod config and a smoke test passes.

#### BE-307 — Story balancing — World 1
- **Owner:** Backend · **Est:** 4h · **Deps:** BE-206, BE-208 · **Blocks:** demo
- **Context:** Pacing of beats/scandals for the demo arc (PRD §3.1, §6.2).
- **Refs:** PRD §3.1, §6.2.
- **Deliverables:** Tuned beat/scandal pacing for World 1.
- **Acceptance:**
  - [ ] World 1 arc paces well across a multi-day demo run.

#### BE-308 — `[AT-RISK]` Story balancing — World 2 (lighter pass)
- **Owner:** Backend · **Est:** 4h · **Deps:** BE-307 · **Blocks:** —
- **Context:** **First to cut** if the week slips (see recommendation). Lighter pass acceptable.
- **Refs:** PRD §6.2 (Worlds 2–5 TBD).
- **Deliverables:** Lighter balancing pass for World 2.
- **Acceptance:**
  - [ ] World 2 is demo-coherent even if less finely tuned than World 1.

#### BE-309 — `[AT-RISK]` Load testing concurrent runs
- **Owner:** Backend · **Est:** 3h · **Deps:** BE-301, BE-304 · **Blocks:** —
- **Context:** **Second to cut** if the week slips. Validates PRD §3.3 at concurrency.
- **Refs:** PRD §3.3.
- **Deliverables:** Load test across concurrent `world_runs`.
- **Acceptance:**
  - [ ] System holds the agreed concurrency target without state bleed or timeout.

#### BE-310 — Relationship tuning + bug fixes
- **Owner:** Backend · **Est:** 2h · **Deps:** BE-202 · **Blocks:** demo
- **Context:** Tune deltas to feel right (PRD §2 "subtle, consequential"); fix RN/QA-reported bugs.
- **Refs:** PRD §2, §3.2; GE-101.
- **Deliverables:** Tuned relationship deltas across both worlds; bug fixes.
- **Acceptance:**
  - [ ] Relationship shifts feel consequential, not random, in playtest.

**Cut order if the week slips:** drop **BE-308** (World 2 balancing → lighter) first, then **BE-309** (load testing) second. Both are more deferrable than Sentiment Calculator (BE-302) and feed ranking (BE-303), which the client sees directly in the demo.

### AI Architect (20h of 50h — heaviest AI week)

#### AI-301 — Persona tuning — World 1
- **Owner:** AI · **Est:** 5h · **Deps:** AI-201 · **Blocks:** AI-303
- **Refs:** PRD §3.2, §5.3, §6.2.
- **Deliverables:** Tuned World 1 personas from live output review.
- **Acceptance:** [ ] World 1 NPC voices read distinct and on-tone in playtest.

#### AI-302 — Persona tuning — World 2
- **Owner:** AI · **Est:** 5h · **Deps:** AI-201 · **Blocks:** AI-303
- **Refs:** PRD §5.3, §6.2.
- **Deliverables:** Tuned World 2 personas.
- **Acceptance:** [ ] World 2 NPC voices read distinct and on-tone.

#### AI-303 — Prompt refinement
- **Owner:** AI · **Est:** 4h · **Deps:** AI-301, AI-302 · **Blocks:** AI-305
- **Refs:** AI-201/202 outputs.
- **Deliverables:** Refined prompts based on tuning output.
- **Acceptance:** [ ] Refined prompts reduce off-voice/low-quality generations in review.

#### AI-304 — Cost optimization pass
- **Owner:** AI · **Est:** 3h · **Deps:** BE-207 (generation logs) · **Blocks:** AI-305
- **Context:** Token usage drives running cost; uses BE-207 logs.
- **Refs:** BE-207; AI-101 cost baseline.
- **Deliverables:** Token-usage review + reductions.
- **Acceptance:** [ ] Measurable token/cost reduction vs AI-101 baseline, no quality regression.

#### AI-305 — Lock prompts + Week-4 handoff notes
- **Owner:** AI · **Est:** 3h · **Deps:** AI-303, AI-304 · **Blocks:** Week 4 (AI at 0h)
- **Context:** AI Architect is at **0h in Week 4** by design; Backend absorbs any AI fires using these notes.
- **Refs:** TEAM_STRUCTURE (AI cap 50h, Week 4 = 0h).
- **Deliverables:** Final prompt versions locked; Week-4 handoff notes for Backend.
- **Acceptance:**
  - [ ] Prompts versioned and frozen.
  - [ ] Handoff notes let Backend resolve common AI issues without AI Architect time.

### PM
- Demo script prep + rehearsal; run the client demo; UAT coordination, bug triage/routing.
- **Closely monitor Backend ticket count** — the week most likely to reveal whether one person can carry both tracks. Apply the cut order (BE-308 → BE-309) early rather than late.

---

## WEEK 4 — Stabilization, Sandboxed Economy, Production Candidate

**Goal:** Stable production candidate for both worlds; sandboxed IAP; internal QA tracks. **Totals:** RN 40h · Backend 40h · AI 0h (cap exhausted by design).

### React Native Dev (40h)

#### RN-401 — QA round 1 fixes
- **Owner:** RN · **Est:** 8h · **Deps:** Week 3 demo · **Blocks:** RN-404
- **Refs:** PRD §12 Phase 4/5.
- **Deliverables:** Fixes for QA round-1 issues.
- **Acceptance:** [ ] All round-1 blocker/critical UI bugs closed or triaged with owner.

#### RN-402 — Day Progression flow polish (energy + push)
- **Owner:** RN · **Est:** 8h · **Deps:** BE-401 · **Blocks:** RN-405
- **Context:** PRD §5.9/§7.3 — energy refresh, day-advance push. Energy Economy UI lives here (A.2).
- **Refs:** PRD §5.9, §7.3; TECH_STACK (Expo Notifications).
- **Deliverables:** Energy refresh animation; Expo push notification handling for day advance/crisis/DM.
- **Acceptance:**
  - [ ] Advancing a day restores energy with animation and fires a push (PRD §5.9).
  - [ ] Push taps deep-link to the right screen.

#### RN-403 — RevenueCat sandbox IAP UI
- **Owner:** RN · **Est:** 8h · **Deps:** BE-402 · **Blocks:** RN-405
- **Context:** PRD §7.4 tiers via RevenueCat (TECH_STACK).
- **Refs:** PRD §7.4 (coin packs, subscription); TECH_STACK (RevenueCat).
- **Deliverables:** Store/paywall UI for coin packs + subscription wired to RevenueCat sandbox.
- **Acceptance:**
  - [ ] Sandbox purchase of each tier completes and credits coins (BE-402).
  - [ ] Subscription (unlimited energy) toggles entitlement.

#### RN-404 — QA round 2 fixes
- **Owner:** RN · **Est:** 8h · **Deps:** RN-401 · **Blocks:** RN-405
- **Deliverables:** Round-2 fixes.
- **Acceptance:** [ ] Round-2 blocker/critical bugs closed.

#### RN-405 — Release prep + internal track submission (Conflict C6)
- **Owner:** RN · **Est:** 8h · **Deps:** RN-402…404, BE-408 · **Blocks:** —
- **Context:** Ends at TestFlight / internal Play track — **not public store submission** (C6).
- **Refs:** PRD §12 Phase 4/5; §11 (store accounts); §A.1 C6.
- **Deliverables:** EAS build; submission to TestFlight + internal Play track.
- **Acceptance:**
  - [ ] Builds install from TestFlight + internal Play track on real devices, both OSes.
  - [ ] Public store submission explicitly recorded as out of this 4-week scope.

### Backend Dev (40h)

#### BE-401 — Day Progression endpoint finalization
- **Owner:** Backend · **Est:** 5h · **Deps:** BE-204, BE-206 · **Blocks:** RN-402
- **Context:** PRD §5.9 — restores energy, awards day XP, queues next event, triggers push. Energy Economy (PRD §3.2/§7.3) finalized here (A.2).
- **Refs:** PRD §5.9, §7.3, §3.2.
- **Deliverables:** Day-advance endpoint: full energy restore, day-completion XP, next event queued, push trigger; per-world configurable energy budget.
- **Acceptance:**
  - [ ] Advancing a day performs all four effects atomically.
  - [ ] Energy limits read from world/level config.

#### BE-402 — Coin ledger + sandbox IAP webhooks
- **Owner:** Backend · **Est:** 6h · **Deps:** BE-101 · **Blocks:** RN-403
- **Context:** PRD §7.4 economy; RevenueCat webhooks (sandbox).
- **Refs:** PRD §7.4; TECH_STACK (RevenueCat).
- **Deliverables:** Coin transaction ledger; sandboxed RevenueCat webhook handling crediting coins/entitlements.
- **Acceptance:**
  - [ ] Sandbox purchase webhook credits the correct coins/entitlement idempotently.
  - [ ] Ledger is auditable; no double-credit on webhook retry.

#### BE-403 — Gameplay balancing fixes (Week-3 feedback)
- **Owner:** Backend · **Est:** 5h · **Deps:** Week 3 · **Blocks:** BE-408
- **Refs:** PRD §3.1, §7; GE specs.
- **Deliverables:** Balancing fixes from demo/UAT feedback.
- **Acceptance:** [ ] Agreed balancing issues resolved and re-verified in playtest.

#### BE-404 — Monitoring + alerting
- **Owner:** Backend · **Est:** 4h · **Deps:** BE-305, BE-306 · **Blocks:** BE-408
- **Deliverables:** Monitoring + alerting on prod (errors, latency, AI failures).
- **Acceptance:** [ ] A simulated error/outage fires an alert.

#### BE-405 — Security review
- **Owner:** Backend · **Est:** 5h · **Deps:** BE-105 · **Blocks:** BE-408
- **Context:** Trust-boundary hardening (auth tokens, rate limiting) — non-negotiable per project rules.
- **Refs:** PRD §10 (auth); B.3 DoD.
- **Deliverables:** Auth-token review; rate limiting on public + AI endpoints; input validation at trust boundaries.
- **Acceptance:**
  - [ ] Tokens scoped/expiring correctly; rate limits enforced and tested.
  - [ ] No secrets in logs or responses.

#### BE-406 — Stability bug fixes (both worlds)
- **Owner:** Backend · **Est:** 6h · **Deps:** QA · **Blocks:** BE-408
- **Deliverables:** Stability fixes across both worlds.
- **Acceptance:** [ ] No known crash/data-loss bug remains open at blocker/critical severity.

#### BE-407 — Seeding pipeline documentation (Worlds 3/4/5) (Conflict C4)
- **Owner:** Backend · **Est:** 4h · **Deps:** BE-104 · **Blocks:** —
- **Context:** PRD §3.4 — worlds addable from config, including by the client with AI tools. This is how the 2-world delivery (C4) extends to the PRD's 5.
- **Refs:** PRD §3.4, §6.2; §A.1 C4.
- **Deliverables:** Step-by-step guide for adding a new world via config + seeding.
- **Acceptance:**
  - [ ] A reader can add a stub World 3 from the guide without engine code changes.

#### BE-408 — Final regression + deploy sign-off
- **Owner:** Backend · **Est:** 5h · **Deps:** BE-401…407 · **Blocks:** RN-405
- **Deliverables:** Full regression across both worlds; deployment sign-off.
- **Acceptance:**
  - [ ] Regression suite green on both worlds; prod deploy signed off.

### AI Architect — 0h (by design)
Budget exhausted (50h cap). Any AI fires are absorbed by Backend Dev using AI-305 handoff notes.

### PM
- Release-readiness checklist; final sign-off coordination; retro + handoff doc collection.
- Confirm C6 (public submission scope) and C4 (2-world delivery) are documented as accepted with the client.

---

## C. Project Totals (matches TEAM_STRUCTURE caps)

| Role | Week 1 scheduled | Weekly / project cap |
|---|---|---|
| React Native Dev | 32h (+ 8h buffer) | 40h/week · 160h project ✓ |
| Backend Dev | 28h (+ 12h buffer) | 40h/week · 160h project ✓ |
| Game Engine Architect | 13h (+ 7h unused cap) | 20h project cap ✓ |
| AI Architect | 11h (+ 4h buffer) | 15h W1 · 50h project ✓ |
| PM | unbounded | coordination |

---

## D. Open Decisions to Resolve Before Week 2

| Ref | Decision | Owner | Needed by |
|---|---|---|---|
| C1 | LLM provider: OpenAI vs OpenRouter | PM + client | Before AI-101 |
| C2 | Hosting: AWS EC2 vs Supabase/Railway/Render | PM + client | Before BE-101 |
| C3 | Relationship vibe count: 4 (PRD) vs 5 (plan) | PM + architects | Before GE-101 |
| C4 | Accept 2-world delivery vs PRD's 5 | PM + client | Before Week 2 |
| C5 | Inner Voices / Proactive Aggression / Drama DNA — keep (PRD addendum) or descope | Architects + client | Before GE-103/105 |
| C6 | Public store submission in/out of this engagement | PM + client | Before RN-405 |

Anything resolved here that changes the stack/product must be reflected in [TECH_STACK.md](./TECH_STACK.md) (and PRD via explicit request only).

---

## E. The One Thing to Watch

Backend Dev's ticket count in **Weeks 2 and 3** is the real test of Resolution #2 (Backend absorbs engine work). Week 2 fits 40h **only** by deferring isolation testing to Week 3 (BE-301). Week 3 fits 40h **only** by treating World 2 balancing (BE-308) and load testing (BE-309) as the first cuts. A Week-2 slip compounds directly into Week 3's already-tight schedule — there is **no slack** in the plan to absorb it.

**Action:** hold a hard checkpoint at the end of Week 2 (not a status update) to decide whether to descope now rather than discover the squeeze during Week 3 demo prep. If the squeeze is structural rather than a one-off, revisit TEAM_STRUCTURE Resolution #1 (add a dedicated Game Engine Developer).
