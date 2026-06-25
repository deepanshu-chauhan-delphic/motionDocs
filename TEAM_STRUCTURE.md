## Motion — Team Structure With Dedicated Hours

This is the team as it currently stands based on every correction made through this conversation. One structural gap is flagged at the end — it's been raised multiple times and still isn't resolved.

---

| Role | Type | Hours | Hour Breakdown | Codes? |
|---|---|---|---|---|
| **PM** | Full-time, 4 weeks | No fixed hour allocation against deliverables | Coordination, ticketing, dependency tracking, scope control, client comms, UAT/demo logistics, risk log | No |
| **React Native Developer** | Full-time, 4 weeks | 160 hours | 40h × 4 weeks | Yes — owns all screens, navigation, API integration |
| **Backend Developer** | Full-time, 4 weeks | 160 hours | 40h × 4 weeks | Yes — owns schema, auth, APIs, deployment, seeding pipeline |
| **Game Engine Architect** | Advisory, capped, entire project | 20 hours total | Week 1: **13h scheduled** (+ 7h cap remaining for W2–4 clarification); specs + schema validation only | **No** — specs and schema-table validation only |
| **AI Architect / AI Consultant** | Capped, entire project | 50 hours total | Week 1: 15h · Week 2: 15h · Week 3: 20h · Week 4: 0h | Yes, but only within the AI pipeline (prompts, persona framework, NPC Reaction Engine, moderation integration) |

---

### Total Hours Committed

- React Native Developer: **160 hours**
- Backend Developer: **160 hours**
- Game Engine Architect: **13h scheduled Week 1** (20h project cap)
- AI Architect / AI Consultant: **50 hours**
- PM: time-unbounded, coordination role only

---

### The Unresolved Structural Gap — Still Open

This table looks complete, but it isn't, and it's been flagged at least three times across this conversation without a final answer: **the Game Engine Architect does not code, and there is no one else in this table whose job is to implement his specs.**

His Relationship System, XP/Skill Engine, Scandal Lifecycle, Sentiment Calculator, and Drama DNA logic all need to be turned into actual working code across Weeks 2–4. In every version of the plan, that work was assigned to a dedicated, full-time, four-week **Game Engine Developer** — a coding role separate from this advisory architect. That coding role does not appear anywhere in the table above.

Right now, by default, that implementation work has nowhere to go except onto Backend Developer's plate — on top of the 160 hours already committed to schema, APIs, auth, deployment, and the seeding pipeline. That is a real capacity problem, not a hypothetical one: it roughly doubles what Backend Dev is expected to deliver in the same 160 hours, and it was never priced into that person's allocation.

This needs one of two resolutions before Week 2 starts:

1. **A dedicated Game Engine Developer is added to the team**, full-time for Weeks 2–4, to implement the Architect's specs as code — restoring the structure used in earlier versions of this plan.
2. **Backend Developer explicitly absorbs this work**, and the Week 2–4 task allocations (and possibly the 4-week scope itself) get revised to reflect one person doing what was previously two people's jobs.

Until one of these is decided, the team structure above is accurate for *who exists*, but the Week 2–4 plans built on top of it are not yet internally consistent.
