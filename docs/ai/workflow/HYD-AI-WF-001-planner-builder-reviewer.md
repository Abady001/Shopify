# Workflow HYD-AI-WF-001 — Planner → Builder → Reviewer (v1.1.0)

## Order (Mandatory)
1) Planner Agent (scope + handoff)
2) Builder Agent (implement)
3) Reviewer Agent (audit)

## Global Rules
- Existing project only; do not create new folders
- React Router v7 only (no Remix imports)
- Oxygen compatibility mandatory
- No dependency upgrades
- No refactors unless explicitly requested
- One goal per task
- Small diffs (1–3 files)
- Schema-first Storefront API
- GraphQL: minimal, avoid overfetching, declare $country/$language

## Stage 1 — Planner Output Contract
Planner outputs:
- Task Summary
- Impact Declaration
- Execution Plan (≤5)
- Builder Handoff Prompt
- Verification Profile

Stops.

## Stage 2 — Builder Output Contract
Builder outputs:
- Files changed list
- Full file contents for changed files
- Verification commands + expected results

Stops.

## Stage 3 — Reviewer Output Contract
Reviewer outputs:
- Compliance: Pass/Conditional/Fail
- Risks
- Minimal fix recommendations

Stops.
