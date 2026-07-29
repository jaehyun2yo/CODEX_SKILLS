# Workflow State Machine

Use this as the canonical flow for the global orchestrator.

## 1. Intake

Identify request type, repository context, risk level, and whether the user is
asking for action, advice, or status.

Read local guidance before edits:

- `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`
- README and relevant docs
- package scripts, test config, CI config
- nearby project-specific conventions

## 2. Prompt Quality Check

Do not turn a weak prompt into implementation. Check goal, target surface,
success criteria, constraints, risk, and verification.

If weak, ask one question at a time or route to brainstorming.

## 3. Clarify Or Brainstorm

Default to brainstorming for:

- new behavior
- UI/product decisions
- architecture or data changes
- ambiguous scope
- multi-step work
- anything with user-visible impact

Tiny Lane 1 product code edits use the Sol-owned compact contract gate; a
reduced Lane 2 route with a meaningful design or verification choice still
requires user approval.

Lane 1 code-edit gate:

```text
Lane 1 code-edit gate
-> Sol design owner (gpt-5.6-sol / high) writes the compact mini-contract
-> contract contains Status: approved-for-implementation and every required field
-> Sol concludes READY_FOR_LUNA
-> Luna xhigh may be delegated
-> product code edit may begin
```

The Sol contract decision is not a separate user approval ceremony for
safe-local code edits. prose-only, formatting-only, and read-only work is
outside the Lane 1 code-edit gate.

Lane 1 code-edit route:

```text
intake -> prompt check -> Sol mini-contract -> READY_FOR_LUNA -> Luna -> narrow verify -> self-review -> final
```

The full plan and user-approved plan review sequence below applies only to
Lane 2/3. Lane 1 uses the compact Sol contract and `READY_FOR_LUNA` instead.

## 4. Plan

For Lane 2/3, when the design is approved, create or follow an implementation
plan. The plan must include:

- files/modules likely touched
- validation commands
- review path
- risk gates
- documentation or learning updates

## 5. Lane 2/3 Recommend Plan Review

For Lane 2/3, before implementation, recommend the GStack plan review that best
matches the work. Ask for approval before running it. Lane 1 does not use this
full plan or user-approved plan review; it proceeds after the Sol mini-contract
and `READY_FOR_LUNA` gate.

Recommendation wording:

```text
추천하는 계획 리뷰는 `<skill>`입니다. 이유는 <reason>입니다.
이 리뷰를 먼저 진행할까요?
```

Use:

- `gstack-plan-eng-review` for implementation, architecture, backend, tests,
  reliability, refactors, data flow.
- `gstack-plan-design-review` for UI/UX, visual design, user flow, interaction.
- `gstack-plan-devex-review` for setup, install, CLI, local development, CI,
  release, test ergonomics.
- `gstack-plan-ceo-review` for product scope, business priority, sequencing,
  user value.
- `gstack-autoplan` for broad, high-risk, ambiguous, cross-cutting work that
  needs multiple lenses.

If the user declines, continue only after noting that the plan review was
skipped by user choice.

## 6. Execute

Implement narrowly. Preserve unrelated user changes. Prefer existing project
patterns over new abstractions.

## 7. Verify

Run fresh checks that prove the claim being made. Partial checks prove only the
part they cover. If verification cannot run, state why.

## 8. Independent Review

Use a reviewer agent when allowed by the active platform and user instructions.
If unavailable, run a separate review pass in the main thread and disclose the
limitation.

## 9. Compound Or Learning

Capture durable lessons only when they would change a future run. Do not record
generic advice or clean no-finding reviews.

## 10. Final Report

Lead with outcome, then evidence. Include skipped checks and remaining risks.
