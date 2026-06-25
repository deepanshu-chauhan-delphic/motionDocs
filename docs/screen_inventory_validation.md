# Motion — Screen Inventory Validation

Validates **Phase 1 Screen Inventory** and **AI-first demo scope (3–4 days)** against [PRD.md](./PRD.md) (source of truth), [DELIVERY_PLAN.md](./DELIVERY_PLAN.md) Week 1, and [SCREEN_INVENTORY.md](./SCREEN_INVENTORY.md).

**Precedence:** PRD > DELIVERY_PLAN > Screen Inventory for product facts. Where the inventory adds screens or flows not in the PRD, treat them as **proposals** until the client confirms (add to client questions if needed).

---

## 1. Executive Summary

| Check | Result |
|---|---|
| **47-screen inventory vs PRD** | ~35 screens align or are reasonable UI decomposition; **12+ items conflict or are PRD-absent** (see §3). |
| **Demo scope (3–4 days) vs Week 1 RN plan (40h / 5 days)** | **Directionally aligned** with RN-101→103 mock vertical slice, but demo **omits** several Week-1 commitments and **adds** auth/home screens PRD does not require in the same shape. |
| **User journey vs PRD §4** | **Partial mismatch** on post-onboarding landing (Home Dashboard vs social feed) and return flow. |
| **Bottom nav vs plan** | **Compatible** with RN-103 stub milestone if Progress tab hosts Milestones/Skills/Side Quests (PRD §5.6) — inventory splits these into separate screens; stubs can still satisfy Day-3. |

**Recommendation:** Keep [SCREEN_INVENTORY.md](./SCREEN_INVENTORY.md) as the UI/UX master list, but tag each screen `PRD` / `Extension` / `Demo-only` and reconcile §3 conflicts before calling it "single source of truth."

---

## 2. AI-First Demo Scope (3–4 Days) vs Week 1 Plan

### 2.1 What the demo scope includes

Authentication (Google / Apple / Guest UI) · Home Dashboard · World Preview · Character + Relationship Setup · Social Feed · Compose + AI suggestions · Decision Event + Outcome · DM Inbox + Chat · Notifications · Player Profile · Bottom nav + core animations · **all mock, no backend**.

### 2.2 Mapping to DELIVERY_PLAN Week 1 RN tickets

| Demo item | Plan ticket | Fit |
|---|---|---|
| Project scaffold, nav, WorldContext | RN-101 (8h, Day 1) | ✓ Required first |
| Theme + onboarding + world flows | RN-102 (8h, Day 2) | ✓ Partial — demo merges Home into onboarding/world selection; plan uses "Your Worlds" switcher |
| Feed, Decision, DM, Notifications, Profile stubs | RN-103 (8h, Day 3 milestone) | ✓ Core of demo |
| Compose, AI suggestion UI, toasts | RN-104 (8h, Day 4) | ⚠ Demo wants these in days 3–4; plan schedules **components Day 4**, full polish Day 5 |
| Bottom nav + animations | RN-103 + RN-104 | ⚠ Animations called out in demo; plan puts **animation polish in Week 3** (RN-303) |
| Auth UI (Google/Apple/Guest) | **Not explicit in Week 1** | ✗ Plan Week 1 onboarding mock **skips live auth**; BE-105 builds **email + Google** Day 5; RN-201 wires auth **Week 2** |
| Home Dashboard as post-onboarding hub | RN-102 partial | ⚠ Plan: world selection in onboarding + "Your Worlds"; inventory adds **5 Home screens** — extra UI surface |
| NPC Profile | RN-103 (stub) | ✓ In plan Day 3 |
| Progress tab / Milestones / Fallout / Calendar | RN-103 says stub **all §5 screens** | ✓ Stubs required Day 3; demo scope **defers** these — **conflicts with RN-103 acceptance** |
| Economy, Settings | Deferred in demo notes | ✓ Matches plan (ECO mock later; Settings not in Week 1 RN tickets) |

### 2.3 Timeline tension

| View | Duration | Scope |
|---|---|---|
| Client demo strategy | **3–4 days** | ~15 primary flows, mock only |
| DELIVERY_PLAN Week 1 RN | **5 days × 8h = 40h** | All §5 surfaces stubbed **Day 3** + components Day 4 + responsive Day 5 |
| PRD Phase 2 (Week 1 equivalent) | Phase 2 | Auth, onboarding, world selection, feed, compose, toast, day/energy header |

**Verdict:** The 3–4 day demo is a **subset** of Week 1, not a replacement. Acceptable **if** Day 3 still hits RN-103 (all §5 stubs reachable). Unacceptable **if** demo scope explicitly drops Progression/Fallout/Calendar stubs — that fails the plan's Day-3 checkpoint.

**Suggested sequencing (reconciled):**

| Day | Demo priority | Plan obligation |
|---|---|---|
| 1 | RN-101 scaffold + splash/auth UI shells | RN-101 complete |
| 2 | Onboarding + Home/World + Character (mock) | RN-102 complete |
| 3 | **Day-3 milestone:** all gameplay + progression **stubs** navigable | RN-103 complete (non-negotiable) |
| 4–5 | Compose/components + responsive (RN-104, RN-105) | Do not skip for demo polish only |

---

## 3. Screen-by-Screen: PRD & Plan Validation

Legend: **✓** PRD-aligned · **~** Valid UI split of one PRD surface · **✗** PRD conflict or absent · **Ext** Extension (confirm with client)

### 3.1 Authentication (6 screens)

| ID | Screen | PRD | Plan | Notes |
|---|---|---|---|---|
| AUTH-01 | Splash | ~ | RN-101 | Not named in PRD; standard app shell — **Ext**, OK |
| AUTH-02 | Welcome / Get Started | ~ | RN-102 | Maps to onboarding Step 1 entry — **✓** |
| AUTH-03 | Google Sign In | ✓ | BE-105 / RN-201 | PRD §10 — **✓**; Week 1 = **UI mock only** |
| AUTH-04 | Apple Sign In | **✗** | Not in BE-105 | PRD §10 = **Email + Google only**. Apple *Developer* account is for distribution, not listed as Sign in with Apple — **Ext**; add client question |
| AUTH-05 | Continue as Guest | **✗** | Not in plan | **Not in PRD**. Guest + link later = **Ext**; backend/analytics implications |
| AUTH-06 | Auth Processing | ~ | RN-201 | Loading state — **✓** as sub-state, not necessarily standalone screen |

**Missing from inventory:** **Email/password** auth screens — PRD §10 explicitly includes email. Inventory lists Google/Apple/Guest only.

### 3.2 Onboarding (7 screens)

| ID | Screen | PRD | Plan | Notes |
|---|---|---|---|---|
| ONB-01…03 | Introduction 1–3 | ✓ | RN-102 | PRD §4.1 Step 1 — **✓** |
| ONB-04 | Age & Content Preferences | ✓ | RN-102 | PRD §4.1 Step 2 — **✓** |
| ONB-05 | World Discovery | ✓ | RN-102 | PRD §4.1 Step 3 — **✓** (Featured + Top worlds) |
| ONB-06 | World Preview | ✓ | RN-102 | PRD §4.1 World Preview — **✓** |
| ONB-07 | Skill Preview / Loading | ✓ | RN-102 | PRD §4.1 Loading Screen — **✓** |

**Overlap with Home module:** ONB-05/06 overlap HOME-01…05. PRD folds world pick into onboarding; inventory adds a **persistent Home Dashboard** after onboarding — **architectural choice**, not PRD verbatim (see §4).

### 3.3 Home / World Selection (5 screens)

| ID | Screen | PRD | Plan | Notes |
|---|---|---|---|---|
| HOME-01 | Home Dashboard | **~** | RN-102 "Your Worlds" | PRD §3.3 parallel worlds + switcher — **valid Ext** for world launcher |
| HOME-02 | Continue Playing | ✓ | RN-102 | Active worlds / resume — **✓** (PRD §3.3) |
| HOME-03 | Featured Worlds | ✓ | RN-102 | **✓** |
| HOME-04 | Top Worlds | ✓ | RN-102 | **✓** |
| HOME-05 | World Details | ~ | RN-102 | Combines Preview + metadata — **~** duplicate of ONB-06 unless post-onboarding only |

### 3.4 Character Setup (4 screens)

| ID | Screen | PRD | Plan | Notes |
|---|---|---|---|---|
| CHAR-01 | Character Selection | ✓ | RN-102 | Pre-built vs self — **✓** §4.1 |
| CHAR-02 | Create Yourself | ✓ | RN-102 | Name/handle/avatar — **✓** |
| CHAR-03 | Avatar Selection | ~ | RN-102 | PRD: optional avatar on one form — **~** optional sub-screen |
| CHAR-04 | Relationship Setup | ✓ | RN-102 | **4 types:** Friend, Rival, Enemy, Lover — **✓** matches PRD §4.1 |

### 3.5 Gameplay (12 screens)

| ID | Screen | PRD | Plan | Notes |
|---|---|---|---|---|
| GAME-01 | Social Feed | ✓ | RN-103, RN-104 | **✓** §5.1 — energy + day header |
| GAME-02 | Post Details | ✓ | RN-103 | Thread view — **✓** §5.1 |
| GAME-03 | Compose Post | ✓ | RN-104 | **✓** §5.1 |
| GAME-04 | Reply Thread | ✓ | RN-103/104 | Inline/full-screen reply — **✓** |
| GAME-05 | Decision Event | ✓ | RN-103 | **✓** §5.2 overlay |
| GAME-06 | Decision Result | ✓ | RN-103 | **✓** §5.2 outcome |
| GAME-07 | DM Inbox | ✓ | RN-103 | **✓** §5.3 |
| GAME-08 | Chat Conversation | ✓ | RN-103 | **✓** §5.3 |
| GAME-09 | Notifications | ✓ | RN-103 | Filters + SCANDAL/CRISIS — **✓** §5.4 |
| GAME-10 | NPC Profile | ✓ | RN-103 | **✓** §5.5 |
| GAME-11 | Player Profile | ✓ | RN-103 | Clout/Aura/Mystique/Chaos — **✓** §5.5 |
| GAME-12 | Edit Profile | **~** | Not Week 1 | PRD lists player profile fields but not explicit edit flow — **Ext**; low risk mock |

**Bottom nav (Feed / Messages / Progress / Notifications / Profile):** Not spelled out in PRD but covers §4.2 session loop surfaces — **✓** compatible. **Progress** tab must reach PROG-01…05 (stubs per RN-103).

**Missing from inventory vs PRD §5.1:** explicit **Like/Repost** actions (cosmetic, sentiment) — can live on GAME-02; flag for UX.

**Missing vs PRD §4.2 step 6:** **Day advancement** UI — not a listed screen; PRD §5.9. Plan: RN-402 Week 4. Add **GAME-13 Day Advance** or header action — gap in inventory.

### 3.6 Progression (5 screens)

| ID | Screen | PRD | Plan | Notes |
|---|---|---|---|---|
| PROG-01 | Targets / Milestones | ✓ | RN-103 stub | **✓** §5.6 |
| PROG-02 | Skills | ✓ | RN-103 stub | **✓** §5.6 |
| PROG-03 | Side Quests | ✓ | RN-103 stub | **✓** §5.6 |
| PROG-04 | Fallout Dashboard | ✓ | RN-103 stub | **✓** §5.7 — demo defers but **RN-103 requires stub** |
| PROG-05 | Calendar | ✓ | RN-103 stub | **✓** §5.8 — same defer/stub tension |

### 3.7 Economy (2 screens) — mock Phase 1

| ID | Screen | PRD | Plan | Notes |
|---|---|---|---|---|
| ECO-01 | Coin Store | ✓ | RN-403 Week 4 | **✓** §7.4 — inventory says mock Phase 1; plan = Week 4 RevenueCat |
| ECO-02 | Premium Membership | ✓ | RN-403 Week 4 | **✓** §7.4 subscription |

**Aligned** with "mock in Phase 1 inventory, real IAP Week 4."

### 3.8 Settings (6 screens)

| ID | Screen | PRD | Plan | Notes |
|---|---|---|---|---|
| SET-01…06 | Settings module | **✗** | Not in Week 1–4 RN | **Not in PRD** as a module. Guest conversion (SET-02) ties to AUTH-05 **Ext**. Defer post-demo — **✓** per demo notes |

### 3.9 Shared overlays

| Overlay | PRD | Plan | Notes |
|---|---|---|---|
| XP Earned Toast | ✓ | RN-104 / §5.1 Post Summary Toast | **✓** |
| Follower delta / relationship toasts | ~ | RN-104 | **✓** spirit of post summary |
| Energy warning | ✓ | RN-102 header / §7.3 | **✓** |
| Level up / skill / milestone / quest popups | ✓ | Week 3–4 | Stubs OK Week 1 |
| Scandal / Crisis alerts | ✓ | GAME-09 badges | **✓** §5.4 |
| AI Suggestion bottom sheet | ✓ | RN-104 compose | **✓** §5.1 |

---

## 4. User Journey Validation

### 4.1 Inventory journey (abbreviated)

`Splash → Auth (Google/Apple/Guest) → Onboarding → Home Dashboard → World → Character → Relationship → Skill Preview → Gameplay → … → Return Home → Continue or New World`

### 4.2 PRD journey

**First run:** App entry (3 intro) → Age/filters → World selection → Preview → Character → Relationship → Skill preview loading → **Social feed mid-drama** (§4.1).

**Session loop (§4.2):** Open app → **land on social feed** → read feed/DMs/notifications/profiles → Decision Event → free actions → fallout → **advance day**.

### 4.3 Conflicts

| Topic | Inventory | PRD | Resolution |
|---|---|---|---|
| **After first world entry** | Gameplay with bottom nav | Land on feed mid-drama | **✓** compatible once in world |
| **Return visit landing** | Home Dashboard | **Social feed** (§4.2 step 1) | **✗** Pick one: PRD favors feed-first for drama; Home supports multi-world (§3.3). **Recommend:** returning user with **one** active run → feed; **multiple** runs → Home/Continue Playing |
| **Auth methods** | Google, Apple, Guest | Email + Google | **✗** Reconcile before BE-105 / AUTH screens |
| **Onboarding vs Home** | Separate Home module (5 screens) | World selection in onboarding | **~** OK if Home is post-auth hub; avoid duplicating ONB-05 vs HOME-03 |
| **Fallout in loop** | Under Progression tab | §4.2 step 5 "views fallout" | **✓** PROG-04 satisfies if reachable from Progress or feed |
| **Day advance** | Not in journey | §4.2 step 6 | **Gap** — add to inventory or header action |

---

## 5. Module Count Sanity Check

| Module | Inventory count | PRD-backed primary screens (approx) |
|---|---|---|
| Authentication | 6 | 2–3 (welcome, Google, email) + loading |
| Onboarding | 7 | 7 (matches §4.1 decomposition) |
| Home | 5 | 0 named in PRD; 3–5 as world launcher **Ext** |
| Character | 4 | 3–4 **✓** |
| Gameplay | 12 | 10–12 **✓** |
| Progression | 5 | 5 **✓** |
| Economy | 2 | 2 **✓** (Week 4 live) |
| Settings | 6 | 0 in PRD **Ext** |
| **Total** | **47** | **~28 PRD-core + ~8 reasonable splits + ~11 extensions** |

---

## 6. Actions Required

### 6.1 Before calling inventory "source of truth"

1. Tag every screen ID in `SCREEN_INVENTORY.md` with `PRD` | `Extension` | `Demo-deferred`.
2. Resolve **Auth**: add email flows; confirm Apple Sign-In and Guest with client (PRD currently Email + Google only).
3. Resolve **return landing**: feed-first vs Home Dashboard (§4.3).
4. Add **Day progression** entry to inventory (header or dedicated flow) — PRD §5.9.
5. Align **demo scope** with **RN-103**: progression stubs must exist by Day 3 even if demo script skips them.

### 6.2 Update DELIVERY_PLAN (optional PM pass)

- RN-102: explicitly list HOME-01…05 if Home Dashboard is confirmed.
- RN-103: reference screen IDs GAME-01…12, PROG-01…05 for traceability.
- Add note: AUTH-04/05 and SET-* are **Extension** — mock only Week 1 if client confirms.

### 6.3 Client questions (if not already answered)

Add to client questions doc:

- Apple Sign-In and Guest login in v1, or PRD auth only (email + Google)?
- Post-onboarding return: always Home Dashboard or feed-first per PRD §4.2?
- Is Settings module in v1 scope or post-MVP?

---

## 7. Cross-Reference: Screen ID → Week 1 Ticket

| Ticket | Screen IDs (primary) |
|---|---|
| RN-101 | AUTH-01 (shell), nav root |
| RN-102 | AUTH-02…06 (mock), ONB-01…07, HOME-01…05, CHAR-01…04 |
| RN-103 | GAME-01…12, PROG-01…05, bottom nav |
| RN-104 | GAME-03, GAME-04, shared overlays, compose components |
| RN-105 | All — responsive pass |

---

*Validated against PRD v2.0, DELIVERY_PLAN Week 1, TEAM_STRUCTURE RN 40h cap.*
