## Motion — Tech Stack & Infrastructure

Authoritative stack for the Motion (Status AI) build. Sourced from [PRD.md](./PRD.md) §10–11. When this file and the PRD disagree, the PRD wins — update this file to match.

---

### Client (Mobile)

| Layer | Choice | Notes |
|---|---|---|
| Framework | **React Native** (Expo managed workflow) | Single codebase for iOS and Android |
| Build / release | **Expo EAS** | App store builds; use client's existing stack if already set up |
| Push notifications | **Expo Notifications** | Day advancement, crisis alerts, DM pings |
| In-app purchases | **RevenueCat** | Cross-platform IAP for App Store and Google Play |

---

### Backend & API

| Layer | Choice | Notes |
|---|---|---|
| Runtime | **Node.js** | |
| HTTP layer | **Express** | REST API |
| Deployment | **Railway** or **Render** | Prefer client's existing deployment if available |

---

### Data & Auth

| Layer | Choice | Notes |
|---|---|---|
| Database | **PostgreSQL** | User data, game state, relationship graphs, world content |
| Hosted DB (optional) | **Supabase** | Use if client already has an account |
| Authentication | **Email + Google OAuth** | |

---

### AI Layer

| Layer | Choice | Notes |
|---|---|---|
| LLM provider | **OpenAI API** | Dynamic NPC content generation |
| Prompting | Per-character persona prompts + world context as system instructions | Owned by AI Architect (see [TEAM_STRUCTURE.md](./TEAM_STRUCTURE.md)) |
| Moderation | Content moderation layer before surfacing in-app | Blacklist: hate speech, racism, explicit sexual content, violence/self-harm promotion; App Store / Google Play policy alignment |

---

### Game Engine (Logical Components)

These are engine responsibilities defined in the PRD — not separate deployables. Implementation ownership is constrained by [TEAM_STRUCTURE.md](./TEAM_STRUCTURE.md) (see unresolved Game Engine Developer gap).

| Component | Purpose |
|---|---|
| Event Scheduler | Fires forced Decision Events by day, level, relationship state |
| NPC Reaction Engine | LLM-driven, persona-consistent reactions to player actions |
| Relationship Manager | Friendship, Romance, Rivalry, Danger scores (0–100) |
| Feed Compositor | Mixes authored + dynamic feed content |
| Sentiment Calculator | Love / Chaotic / Hate aggregate public opinion |
| XP & Skill Engine | XP, levels, skill points, milestone evaluation |
| Energy Economy | Daily action pool; coin refill mid-day |

---

### Third-Party Services (Client-Provided)

Required from client before or at kickoff — see PRD §11 for full detail.

| Service | Purpose |
|---|---|
| Apple Developer Account | iOS distribution ($99/yr) |
| Google Play Console | Android distribution ($25 one-time) |
| RevenueCat | IAP billing |
| OpenAI API key | NPC generation |
| Supabase / existing DB | If already provisioned |
| Railway / Render / Vercel | If deployment already exists |

---

### Reference Product

**Status AI** prototype is the primary UX and flow reference. Feature parity unless PRD specifies otherwise.

---

### Out of Scope (v1)

Web app, real-time synchronous multiplayer, voice/video, custom world builder, paid UA, advanced CRM. Full list: PRD §13.
