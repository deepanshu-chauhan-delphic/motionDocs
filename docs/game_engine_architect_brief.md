# Game Engine Architect — Orientation Brief, Week 1 Allocation & Day 1 Task Spec

Onboarding + Week 1 work for the **Game Engine Architect** (advisory, 20h project cap, **no code** — see [TEAM_STRUCTURE.md](../TEAM_STRUCTURE.md)). Tickets map to GE-101…106 in [DELIVERY_PLAN.md](../DELIVERY_PLAN.md). PRD is the source of truth — see [PRD.md](../PRD.md).

---

## 0. Validation Against the Plan (read first)

The revised Week 1 allocation and Day 1 task list were checked against `DELIVERY_PLAN.md`, `TEAM_STRUCTURE.md`, and the PRD. Findings:

**V1 — Hour math.** Week 1 GE **13h scheduled** (+ 7h of 20h cap remaining for W2–4 clarification). Prior plan used 18h — trimmed after audit (fill-in tables + one meeting do not need 18h).

**V3 — Relationship vibes: 4 (PRD) vs 5 (these docs) — Conflict C3.** The Day 1 tables and the brief use **5 vibes incl. "Spicy."** PRD §4.1 defines **4** (Rival, Lover, Enemy, Friend). Per our settled-by-PRD position ([questions.md](../questions.md)), we build **4 unless the client confirms a 5th type**. The Day 1 "Spicy" row is therefore **gated on C3** — fill it only if C3 resolves to 5; otherwise drop it (the task's own "can't tell Spicy from Lovers ⇒ wrong starting point" test points the same way).

**V4 — Non-PRD mechanics flagged (Conflict C5).** "Drama DNA (Chill/Standard/Unhinged)," gift items ("Bag's The Gift"), and "DM quota refills" are **not in the PRD**. PRD §2 describes player-driven intensity but names no presets; PRD §7.4 spends coins on **energy refills, skill boosts, world unlocks** (no gifts/DM-quota). Spec these only as **proposals pending a PRD addendum** — do not let Backend build against them until confirmed.

**V5 — World 2 identity unconfirmed.** The brief names a "Wizard-school" World 2. PRD §6.2 leaves Worlds 2–5 TBD ([questions.md](../questions.md) Q1.1). Treat World 2 specifics as provisional.

**V6 — Cross-role conflicts already tracked.** Backend Day 1 "AWS EC2 vs Supabase/Railway" (C2) and AI Day 1 "OpenRouter" (C1) contradict PRD §10 (Railway/Render; OpenAI). See `DELIVERY_PLAN.md` §A/§D. Not the Architect's to resolve, but they gate the people he hands specs to.

**Validated as correct:** the sequencing dependency (Backend Day 4 schema-finalize depends on the Architect's Day 4 validation output) is real and already encoded as BE-104 → GE-105. The mid-Day-4 check-in recommendation is sound — adopt it. Badge list in Task 3 matches PRD §5.5 exactly. RN (40h), Backend (40h), and AI (15h) Week 1 day-by-day match `DELIVERY_PLAN.md` and are validated as-is.

---

## 1. Project Orientation

**What Motion is.** A social-simulation mobile game: the player inhabits a character inside a fictional social-media world, makes public decisions, and watches NPCs and the world react in real time — interactive social drama, not a passive feed (PRD §1). Multiple **worlds** (World 1 = NBA Draft Pick is confirmed; others TBD) run on one shared engine with their own cast, tone, and content (PRD §3.4, §6).

**Your role.** You are the architect of the game's mechanics and economy: define the formulas, thresholds, and scaling in numeric/structural terms. **Developers implement; you do not write the code** (TEAM_STRUCTURE — advisory, no code). Second responsibility: **review the DB design** and flag whether it can support the mechanics you define, *before* code is built against it (this is GE-105).

**Working with the AI Architect.** They own the LLM/generation side (personas, prompts, moderation, how NPC reactions are produced). Your domains overlap: they can't design a reaction without knowing the relationship/sentiment delta it should produce; you can't finalize deltas without knowing what their pipeline can output. The Day-2 joint meeting (GE-103 / AI-102) exists to resolve exactly this seam.

### Areas you own
| Area | PRD anchor | Notes |
|---|---|---|
| Relationship System | §3.2, §4.1, §5.5 | Vibe→starting score; action→delta; badge thresholds. **4 vibes per PRD (C3).** |
| Progression (XP/Skills) | §3.2, §7.1–7.2 | XP per action, level curve, skill-point costs/tiers; all per-world configurable. |
| Scandal Lifecycle | §5.2, §5.4, §3.1 | Escalation state machine, fizzle conditions, resolution outcomes. |
| Decision Events | §5.2 | How a choice (preset or free-text) maps to XP / followers / relationship / sentiment shifts. |
| Sentiment / Virality / Feed ranking | §3.2, §5.1, §5.7 | Lighter touch: Love/Chaotic/Hate, what makes a post viral, feed order. |
| Economy | §7.3–7.4 | Coins earn/spend. **PRD scope = energy refills, skill boosts, world unlocks.** Gifts/DM-quota = C5, propose-only. |
| Drama DNA (intensity) | §2 (concept only) | **Not named in PRD (C5).** Propose presets; don't let Backend build until confirmed. |

### Before the joint meeting — walk in with
- A rough vibe→starting-score intuition and the *kind* of rule (not exact numbers) that moves scores on actions.
- Where Scandal escalation points sit and what makes one fizzle.
- A position on **the single most important question**: are Decision Event outcomes picked from a small preset set, or scaled continuously by response-quality grading? This depends entirely on what the AI grading mechanism can produce — align with the AI Architect (this is [questions.md](../questions.md) Q4.3 / GE-103).
- An early read on whether the schema (BE-102/103 draft) can hold what you need — e.g., can the scandal table represent "minor drama vs. full arc"?

### What the meeting must produce
A written shared understanding of where the two domains connect and a list of decisions that need numbers attached (this *is* GE-103, the Engine-AI Integration Contract — it must be written down, not just discussed).

---

## 2. Week 1 Allocation (13h scheduled + 7h cap remaining)

| Day | Deliverable (ticket) | Hours |
|---|---|---|
| Day 1 | Relationship System spec (GE-101) — **see §3** | 2h |
| Day 2 | XP & Skill spec (GE-102) **2h** + joint meeting (GE-103) **2h** | 4h |
| Day 3 | Scandal Lifecycle + Decision outcomes (GE-104) | 3h |
| Day 4 | Schema validation only (GE-105); Drama DNA = descope note | 2h |
| Day 5 | Sign-off + consolidated handoff (GE-106) | 2h |
| — | Cap remaining for Weeks 2–4 clarification | 7h |
| **Total scheduled** | | **13h** |

**Sequencing dependency (validated).** Day 4 GE-105 schema validation gates Backend's Day 4 schema finalization (BE-104). If your review surfaces a real gap (e.g., scandals needing a `lane` column — already flagged as likely), Backend needs it **mid-Day-4, not end of day**, or finalization slips into Day 5 and compresses Auth/API scaffolding (BE-105). **Hold a short mid-Day-4 check-in.**

---

## 3. Day 1 — Exact Task List (2h)

**Deliverable:** one document containing the three tables below — **no blank cells** — plus written answers to the flagged questions, handed to Backend Dev by end of day. Sub-tasks ≈ 2h; **GE-101 estimate = 2h** (not 3h). Corresponds to GE-101; unblocks BE-202.

### Task 1 — Relationship Vibe → Starting Score (45 min)
Every vibe needs a value across **all four** PRD dimensions (a "Lover" still has a Danger value, even if low). Dimensions are fixed by PRD §3.2: Friendship, Romance, Rivalry, Danger (0–100).

| Vibe | Friendship | Romance | Rivalry | Danger |
|---|---|---|---|---|
| Friend | ? | ? | ? | ? |
| Rival | ? | ? | ? | ? |
| Enemy | ? | ? | ? | ? |
| Lover | ? | ? | ? | ? |
| Spicy `[C3 — fill only if client confirms a 5th vibe; else drop]` | ? | ? | ? | ? |

> **PRD note (C3):** PRD §4.1 defines **four** vibes (Rival, Lover, Enemy, Friend). Build these four. "Spicy" is not in the PRD — include it only if the client confirms it. **Flagged question to answer in writing:** if "Spicy" is kept, what numerically distinguishes it from "Lover"? If you can't tell the two rows apart, that confirms it shouldn't be a separate type — recommend dropping it back to the PRD's four.

### Task 2 — Action → Delta Rule Table (1h)
Qualitative action categories applied generically by the engine (not one rule per NPC).

| Action Type | Friendship Δ | Romance Δ | Rivalry Δ | Danger Δ | Notes |
|---|---|---|---|---|---|
| Supportive post/reply | ? | ? | ? | ? | |
| Confrontational post/reply | ? | ? | ? | ? | |
| Flirtatious post/reply | ? | ? | ? | ? | |
| DM reply (general) | ? | ? | ? | ? | |
| Decision Event — preset choice (Confirm/Deny/Deflect…) | ? | ? | ? | ? | likely a range, severity varies |
| Decision Event — free-text custom response | ? | ? | ? | ? | tie to Day-2 grading output; placeholder range OK now |
| ~~Gift item used (Bag's "The Gift")~~ `[C5 — not in PRD; propose-only]` | ? | ? | ? | ? | gifts are not in PRD §7.4 — do not let Backend build until confirmed |

> **Flagged question to answer in writing (flat vs scaling):** do deltas scale with current relationship state (e.g., harder to gain Friendship when Danger is high), or are they flat, context-independent numbers? **Recommendation: flat** — faster to implement and sufficient for this build (simplicity-first; matches the plan's Week-3 balancing pass for tuning). State your choice in one sentence.

### Task 3 — Relationship Badge Thresholds (30 min)
Score-driven badges only. PRD §5.5 badge list: Secret Lover, Forbidden Romance, Rival, Enemy, Manager, Scandal Source.

| Badge | Friendship | Romance | Rivalry | Danger |
|---|---|---|---|---|
| Secret Lover | ? | ? | ? | ? |
| Forbidden Romance | ? | ? | ? | ? |
| Rival | ? | ? | ? | ? |
| Enemy | ? | ? | ? | ? |
| ~~Manager~~ `[flag: static role tag?]` | n/a | n/a | n/a | n/a |
| ~~Scandal Source~~ `[flag: event-assigned?]` | n/a | n/a | n/a | n/a |

> **Flagged question to answer in writing (static vs dynamic):** "Manager" reads as a **static narrative role** assigned at world-authoring time (PRD §5.3 describes the manager as a fixed voice), and "Scandal Source" reads as **event-assigned** (the NPC who triggered/leaked the current scandal), not a score threshold. **Recommendation:** remove both from the numeric table — define Manager as a static authored tag and Scandal Source as set by the Scandal Lifecycle (GE-104), not by relationship scores. Confirm in one sentence.

### Day 1 "Done"
One document, three filled tables (no blank cells, Spicy row per C3 decision), and explicit written answers to all three flagged questions: (1) Spicy-vs-Lover distinction or drop, (2) flat-vs-scaling deltas with one-line rationale, (3) Manager/Scandal-Source static-vs-dynamic. Placeholders allowed but must be labelled.

---

## 4. Day 2 — Exact Task List (GE-102 2h + GE-103 2h)

Two deliverables: **XP & Skill Progression spec** (GE-102, 2h) and **joint meeting with AI Architect** (GE-103, 2h). All XP/skill values = per-world config keys (PRD §3.2). GE-102 unblocks BE-204; GE-103 unblocks BE-205, AI-201, AI-202.

### Part A — XP & Skill Progression spec (GE-102, 2h)

**Deliverable:** one document with the four tables below filled in (no blank cells), plus written answers to flagged questions. Handed to Backend Dev.

#### A1 — XP per action (45 min)
PRD §7.1 sources of XP: posting, replying, event decisions, side-quest completion, day advancement. Values are per-world configurable (PRD §3.2).

| Action | XP awarded | Notes |
|---|---|---|
| Post | ? | |
| Reply | ? | |
| DM reply | ? | |
| Decision Event — preset choice | ? | |
| Decision Event — free-text response | ? | tie magnitude to the grading output decided in Part B |
| Side-quest completion | ? | bonus XP (PRD §5.6) |
| Day advancement | ? | day-completion XP (PRD §5.9) |

#### A2 — Level curve (45 min)
PRD §7.1: XP accumulates into levels; each level-up awards skill points; **no level cap**.

| Field | Value |
|---|---|
| XP-to-next-level formula or table (must extend with no cap) | ? |
| Skill points awarded per level-up | ? |
| Any content unlocks tied to specific levels | ? |

> **Flagged question (curve shape):** linear or escalating cost per level? **Recommendation: gentle escalation, expressed as a config formula** so per-world tuning is a config change, not code. State choice in one sentence.

#### A3 — Skill system (45 min)
PRD §7.2: **3 core skills per world**, scored **0–100**, upgraded by spending skill points; higher levels unlock better NPC reactions, more follower gains, milestone eligibility. World 1 skills (PRD §6.2): **Clutch Posting, Subtweet Defense, Trash Talk**.

| Skill (World 1) | Tier descriptors (per band) | Skill-point cost per tier | Gameplay effect at higher tiers |
|---|---|---|---|
| Clutch Posting | ? | ? | ? |
| Subtweet Defense | ? | ? | ? |
| Trash Talk | ? | ? | ? |

> **Flagged question (scale reconciliation):** PRD scores skills **0–100** (§3.2, §7.2) but the milestone example uses **"4/5"** tiers (§5.6). Define the tier→score mapping explicitly. **Recommendation: 5 tiers × 20 points** (tier 4 = 80/100), so both PRD phrasings hold. Confirm in one sentence.

#### A4 — Milestone completion criteria format (45 min)
PRD §5.6: milestones require specific skill thresholds (worked example: **"Get Verified" requires Clutch Posting 4/5 and Trash Talk 4/5**). Define a **machine-checkable** format Backend can evaluate generically.

| Field | Value |
|---|---|
| Criteria format (e.g., list of `{skill, min_score}` ANDed) | ? |
| Worked example: "Get Verified" expressed in your format | ? |
| What completing a milestone triggers (story advance / unlock, PRD §5.6) | ? |

### Part B — Joint Architecture Meeting with AI Architect (GE-103, 2h)

This **is** the Engine-AI Integration Contract. It must be **written down**, signed by both architects, and circulated to Backend — not just discussed (PM owns ensuring this). Paired with AI-102.

**Agenda — must produce a written decision on each:**
1. **Decision Event grading mechanism** *(the single most important item — gates A1's free-text XP row and GE-104)*: continuous quality score that scales outcome severity, **or** classification into a few discrete outcome buckets? Decide based on what the AI grading pipeline can actually output (PRD §5.2; [questions.md](../questions.md) Q4.3).
2. **Delta ownership:** which system computes relationship deltas vs sentiment deltas — engine or AI? No field may be owned by both.
3. **NPC context field list:** exact fields the engine passes to the LLM per generation (relationship scores, recent actions, persona ref, world context).
4. **Moderation scope:** confirm gate covers AI output (PRD §3.5); decide whether it also covers player-written text ([questions.md](../questions.md) Q4.1).
5. **C5 features:** ownership and frequency of any non-PRD features (Inner Voices / Proactive Aggression / Drama DNA), **or** mark them descoped pending a PRD addendum.

### Day 2 "Done"
GE-102 document with A1–A4 filled (no blank cells) and written answers to the two flagged questions (curve shape; skill scale mapping). GE-103 Integration Contract written, co-signed with the AI Architect, and circulated to Backend — with an unambiguous decision recorded for all five agenda items (especially #1, the grading mechanism).
