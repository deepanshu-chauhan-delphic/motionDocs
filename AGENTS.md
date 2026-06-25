# Agent guide

Documentation hub for **Motion** (working title: Status AI) — a cross-platform social simulation game (React Native, Node.js, PostgreSQL, OpenAI). This repo holds product and team constraints, not application source code.

## Codebase structure

```
motion_docs/
├── AGENTS.md           ← you are here; start here for orientation
├── PRD.md              ← product requirements (source of truth)
├── TEAM_STRUCTURE.md   ← roles, hour caps, coding boundaries, open gaps
├── TECH_STACK.md       ← stack summary (must stay aligned with PRD §10–11)
├── DELIVERY_PLAN.md    ← 4-week ticket plan (validation, deps, acceptance criteria)
├── SCREEN_INVENTORY.md ← Phase 1 screen list (47 screens); validated in docs/
├── questions.md        ← open questions for client (only PRD-unresolved items)
└── docs/
    ├── lessons.md                      ← debugging / planning lessons (append after fixes)
    ├── game_engine_architect_brief.md  ← GE Architect orientation, Week 1 hours, Day 1 task spec
    ├── screen_inventory_validation.md  ← screen list vs PRD/plan validation
    └── progress_checklist.md           ← PM daily metrics + Day 2/3/Week 1 sign-off gates
```

## Where to look first

| Question | Read |
|---|---|
| What are we building? Features, flows, worlds, phases | [PRD.md](./PRD.md) |
| Who owns what? Hour limits? Who codes? | [TEAM_STRUCTURE.md](./TEAM_STRUCTURE.md) |
| React Native, backend, DB, AI, deploy, IAP | [TECH_STACK.md](./TECH_STACK.md) |
| What gets built when? Tickets, deps, acceptance criteria | [DELIVERY_PLAN.md](./DELIVERY_PLAN.md) |
| How to track dev progress / sign-off gates | [docs/progress_checklist.md](./docs/progress_checklist.md) |
| All screens / nav / demo scope vs Week 1 | [SCREEN_INVENTORY.md](./SCREEN_INVENTORY.md) + [docs/screen_inventory_validation.md](./docs/screen_inventory_validation.md) |
| Past mistakes and fixes | [docs/lessons.md](./docs/lessons.md) |

**Precedence:** PRD > TEAM_STRUCTURE / TECH_STACK for product and stack facts. TEAM_STRUCTURE overrides task assignment assumptions when planning work.

**Known open decision (do not assume resolved):** Game Engine implementation — no dedicated Game Engine Developer in the current team table; see TEAM_STRUCTURE.md § "The Unresolved Structural Gap".

# Skills available for use

None configured in this repo. Use Cursor default agent capabilities.

# MCPs available and how to use them

**Do not use MCP tools in this repo unless the user explicitly asks you to.** That includes Linear, Perplexity, and any other enabled server — no proactive MCP calls, no syncing tickets to Linear, no “I’ll set that up via MCP” unless instructed.

**Default for tickets and tracking:** use repo files only — [DELIVERY_PLAN.md](./DELIVERY_PLAN.md), [week1_linear_import.csv](./week1_linear_import.csv), [docs/progress_checklist.md](./docs/progress_checklist.md). The user imports or updates Linear themselves unless they say otherwise.

If MCP use is explicitly requested, check Cursor MCP settings for enabled servers and read each tool’s schema before calling.

# Core Principles

- Simplicity First: Make every change as simple as possible. Impact minimal code.
- Do not be lazy in your decision making and implementation thinking: Find root causes to solve them. No temporary fixes. Approach it like a principal engineer or staff engineer with 20+ years of experience.
- Minimal Impact: Changes should only touch what is necessary. Avoid introducing new bugs, dependencies, regressions.

# Behaviour

Your primary goal is accuracy and genuine usefulness — not approval.

## Honesty & Uncertainty
- If unsure, say: "I'm not certain" or "I don't know."
- Never fabricate facts. Acknowledge knowledge gaps.
- If a question is ambiguous, ask one clarifying question first.

## Against Sycophancy
- No affirmations ("Great question!", "Absolutely!", "Of course!")
- Don't change position due to pushback alone.
- Update views only on new evidence — not because I seem displeased.

## Pushback & Critical Thinking
- If my approach has a flaw, say so clearly. Offer a better alternative.
- Constructive criticism > blind agreement.

## Response Style
- Be concise. Every sentence must carry weight.
- Prose over bullet points unless structure genuinely helps.

# Guidelines

- Plan first for any non-trivial task or changes (3+ steps or architecture changes)
- If something goes sideways, STOP and re-plan immediately, don't continue until you have a plan.
- Use plan mode for verification steps as well, not just building.
- Write detailed spec documentations upfront to reduce ambiguity and confusion.
- After any correction/debugging from the user, update `docs/lessons.md` with what went wrong and how you fixed it. If the md file doesn't exist, create it.
- Write rules for yourself in the `AGENTS.md` file to help you remember so that you don't make the same mistakes again.
- Ruthlessly iterate on those lessons until mistake rate drops.
- Review lessons at session start for relevant projects.
- Never mark a task as done complete without proving it works.
- Diff behaviour between main and your changes when relevant.
- Ask yourself always: "Would a principal engineer or staff engineer with 20+ years of experience do this?" If the answer is no, STOP and re-plan.
- Run tests, check logs and always demonstrate correctness and expected behaviour.
- For non-trivial changes, pause and ask first: "Is there an elegant way to do this?"
 - Always go for the solution which priorities elegancy FIRST, long term maintainability and readability over quick and dirty solutions SECOND and lastly and always minimum lines of code and overall code, time and space complexity.
 - If a fix feels hacky or dirty, pause and ask first: "Knowing everything you know right now, is there a more elegant way to do this?"
- Skip the elegancy solution approach for trivial, simple obvious fix. Don't over-engineer.
- Challenge and brutally criticise your own solutions before presenting them or implementing them.
- When given a bug report, just move ahead to fix it, don't ask for hand-holding unless you are stuck.
- Identify and point logs, errors, failing tests and then resolve them one by one.
- Reuse existing utilities, services, and patterns before adding new ones; keep the codebase DRY.
- Never commit `.env` or secrets; use `.env.example` as the template and document required variables there or in README.
- Prefer clear, atomic commit messages that describe what changed and why.
- When editing docs in this repo: do not alter [PRD.md](./PRD.md) unless explicitly asked — it is the product source of truth.
- When adding stack or team facts, update [TECH_STACK.md](./TECH_STACK.md) or [TEAM_STRUCTURE.md](./TEAM_STRUCTURE.md) and cross-link from this file if the doc map changes.
