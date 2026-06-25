# Motion — Questions for Client (Alex)

Only items **not already answered by [PRD.md](./PRD.md)** (source of truth). Things the PRD settles are listed at the end so you can object if we've misread them.

**Most time-sensitive (block Day-1 work):** Q1.1, Q2.1, Q2.6, Q2.9, Q2.10. The rest can land mid-Week 1.

---

## 1. Worlds to Be Built

PRD §6.2 confirms only **World 1 (NBA Draft Pick)**; Worlds 2–5 are "TBD in Phase 1."

- **Q1.1** Final names + one-line themes for Worlds 2–5?
- **Q1.2** Per world (2–5): is content (NPCs/personas, story arc, milestones, seed posts, side quests) written, partial, or not started?
- **Q1.3** Who authors unwritten content — your team or DreamLaunch — and by when?
- **Q1.4** Any Status AI character names/handles/arcs we must reuse for continuity? (PRD §11 flags this.)

---

## 2. Infrastructure Credentials & Access

Needed by/within Week 1. Items below are what the **PRD §10–11** specifies.

**Hosting & backend**
- **Q2.1** Backend host: PRD §10 says **Railway or Render** (+ Supabase only if you already have it). Confirm which — and note the PRD does **not** mention AWS/EC2, so flag if that's actually intended.
- **Q2.2** Access to the chosen host (and Supabase, if existing), or confirmation we create new accounts and who owns billing.
- **Q2.3** Any existing domain (+ DNS access) and any existing backend repo, or confirm clean start.

**AI / LLM**
- **Q2.4** PRD §10 specifies **OpenAI** — existing API key/org, or DreamLaunch provisions? (Flag if a different provider is intended.)
- **Q2.5** Monthly LLM budget cap to design caching/generation frequency around?

**Auth & stores**
- **Q2.6** PRD §10 auth = email + Google OAuth. Preferred provider (e.g., Supabase Auth) or existing setup?
- **Q2.7** Apple Developer account ($99/yr) — existing or create? Grant DreamLaunch admin/developer access.
- **Q2.8** Google Play Console ($25 one-time) — existing or create? Grant access.

**Payments**
- **Q2.9** RevenueCat account (PRD §10) — existing or create? Share access.
- **Q2.10** Which billing is connected to RevenueCat (Apple/Google native, Stripe) — needed for Week-4 sandbox testing.

**General**
- **Q2.11** Any other live service we should integrate that isn't in the PRD (paywall/monitoring/attribution, etc.)?
- **Q2.12** For all "existing" items, please grant **admin/developer access** (not shared passwords) so it's auditable/revocable post-engagement.

---

## 3. Design Inspiration, Branding & References

- **Q3.1** Any Figma / design system / visual assets from the Status AI prototype? (Biggest open item for our RN dev — PRD §1.3 names Status AI as the UX reference but no assets are attached.)
- **Q3.2** Is there a Motion brand kit (logo, palette, typography) separate from per-world themes? If not, should DreamLaunch propose one (separate budget/timeline)?
- **Q3.3** Any apps/sites beyond Status AI whose UI feel you want referenced — or specifically avoided?
- **Q3.4** Can the TikTok/reel tone samples (PRD §11) be shared **now**, so Week-1 persona drafting matches intended tone from the start?

---

## 4. Remaining Mechanics Clarifications

- **Q4.1** Moderation: PRD §3.5 covers **AI-generated** content — does it also gate **player-written** text?
- **Q4.2** Multiplayer interaction model — competitive, cooperative, or cosmetic awareness only? (PRD §8 includes a light layer; §14 leaves the model open.)
- **Q4.3** Decision Event grading of free-text replies (PRD §5.2): continuous quality score that scales outcome severity, or a few discrete outcome buckets? (Changes how the engine is built.)
- **Q4.4** Should world-template content be **versioned**, so editing a world after players have active runs doesn't change those in-progress runs? (PRD §3.3/§3.4 imply isolation but don't address this.)

---

## Settled by PRD (no action needed unless you disagree)

- **Relationship types = 4** — Rival, Lover, Enemy, Friend (PRD §4.1); scores across 4 dimensions: Friendship, Romance, Rivalry, Danger (§3.2). We will disregard any 5-type/"Spicy" variant from other materials unless told otherwise.
- **No "custom NPC" feature** — only the player's own custom character (name/handle/avatar) at onboarding (PRD §4.1).
- **Each world has its own visual aesthetic** — RN theming will be per-world, driven by world config (PRD §3.4, §6.1).
- **5 launch worlds is the PRD target** (PRD §6.2, Phase 5). If this engagement delivers fewer (e.g., 2), confirm that's accepted scope.
