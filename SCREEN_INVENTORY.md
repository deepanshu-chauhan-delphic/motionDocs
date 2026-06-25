# Motion App — Complete Screen Inventory (Phase 1)

Master screen list for UI/UX and React Native development. **Validation against PRD and Week 1 plan:** [docs/screen_inventory_validation.md](./docs/screen_inventory_validation.md).

**Total primary screens: 47**

| Module | Screens |
|---|---|
| Authentication | 6 |
| Onboarding | 7 |
| Home / World Selection | 5 |
| Character Setup | 4 |
| Gameplay | 12 |
| Progression | 5 |
| Economy | 2 |
| Settings | 6 |

---

## Phase 1 — AI-First Demo Scope (3–4 Days)

Focus: fully navigable **Gameplay** vertical slice with mock data (no backend). **Week 1 Day-3 target:** 30 screens navigable (21 demo-grade + 9 stubs) — see [DELIVERY_PLAN.md](./DELIVERY_PLAN.md) Week 1 screen plan.

**In demo:** Auth UI · Home Dashboard · World Preview · Character + Relationship · Feed · Compose + AI suggestions · Decision Event + Outcome · DM + Chat · Notifications · Player Profile · Bottom nav + core animations.

**Deferred after client review:** Progression detail polish, Economy, Calendar, Settings, Fallout (stubs still required for RN-103 Day-3 — see validation doc).

---

## 1. Authentication

| ID | Screen | Elements |
|---|---|---|
| AUTH-01 | Splash | Logo, brand animation, initial loading |
| AUTH-02 | Welcome / Get Started | Introduction, Get Started CTA |
| AUTH-03 | Google Sign In | Google OAuth flow |
| AUTH-04 | Apple Sign In (iOS) | Apple authentication |
| AUTH-05 | Continue as Guest | Anonymous session |
| AUTH-06 | Authentication Processing | Loading, account init, session creation |

## 2. Onboarding

| ID | Screen |
|---|---|
| ONB-01 | Introduction 1 — product intro |
| ONB-02 | Introduction 2 — core gameplay |
| ONB-03 | Introduction 3 — CTA |
| ONB-04 | Age & content preferences, drama intensity |
| ONB-05 | World discovery — featured, top, continue playing |
| ONB-06 | World preview — live feed, community, Play CTA |
| ONB-07 | Skill preview / loading |

## 3. Home (World Launcher)

| ID | Screen |
|---|---|
| HOME-01 | Home dashboard — continue, featured, top |
| HOME-02 | Continue playing — active worlds, resume |
| HOME-03 | Featured worlds |
| HOME-04 | Top worlds |
| HOME-05 | World details — description, community, preview feed, Play |

## 4. Character Setup

| ID | Screen |
|---|---|
| CHAR-01 | Character selection — existing character vs yourself |
| CHAR-02 | Create yourself — name, handle, avatar |
| CHAR-03 | Avatar selection — defaults, upload |
| CHAR-04 | Relationship setup — Friend, Rival, Enemy, Lover |

## 5. Gameplay (bottom nav inside active world only)

**Tabs:** Feed · Messages · Progress · Notifications · Profile

| ID | Screen |
|---|---|
| GAME-01 | Social feed — timeline, breaking news, energy/day header |
| GAME-02 | Post details — thread, comments |
| GAME-03 | Compose post — free text, AI suggestions |
| GAME-04 | Reply thread |
| GAME-05 | Decision event — cinematic BG, choices, custom response |
| GAME-06 | Decision result — XP, followers, NPC reaction, summary |
| GAME-07 | DM inbox |
| GAME-08 | Chat conversation |
| GAME-09 | Notifications — All/Verified/Mentions; Standard/Scandal/Crisis |
| GAME-10 | NPC profile |
| GAME-11 | Player profile |
| GAME-12 | Edit profile |

## 6. Progression

| ID | Screen |
|---|---|
| PROG-01 | Targets / milestones |
| PROG-02 | Skills |
| PROG-03 | Side quests |
| PROG-04 | Fallout dashboard |
| PROG-05 | Calendar |

## 7. Economy (mock UI Phase 1)

| ID | Screen |
|---|---|
| ECO-01 | Coin store |
| ECO-02 | Premium membership |

## 8. Settings

| ID | Screen |
|---|---|
| SET-01 | Settings |
| SET-02 | Linked accounts (Google, Apple, guest conversion) |
| SET-03 | Notification preferences |
| SET-04 | Privacy |
| SET-05 | About |
| SET-06 | Logout |

## Shared Overlays

AI suggestion bottom sheet · XP toast · Relationship update toast · Follower delta toast · Energy warning · Level up · Skill upgrade · Milestone completion · Quest completion · Scandal alert · Crisis alert · Confirmation dialog · Loading overlay · Bottom sheet

## Navigation Architecture

```
Root → Splash → Authentication → Onboarding → Home Dashboard
  → World Details → Character Setup → Gameplay
      ├── Feed
      ├── Messages
      ├── Progress
      ├── Notifications
      └── Profile
```

## User Journey (summary)

Launch → Splash → Auth → Onboarding → Home → World → Character → Relationship → Skill Preview → Gameplay → Decision Events → Progression → Return Home → Continue or new world

## Notes

- Auth: Google, Apple, Guest; guest can link accounts in Settings.
- Home = world launcher; Continue Playing = all active worlds.
- Bottom nav only inside an active world.
- Economy mock in Phase 1; real IAP per DELIVERY_PLAN Week 4.
- PRD conflicts (auth methods, return landing, email auth) — see validation doc §3–4.
