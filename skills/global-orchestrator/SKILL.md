---
name: global-orchestrator
description: Shared AI workflow orchestrator for every user task. Lane 1 follows intake -> prompt check -> Sol mini-contract -> READY_FOR_LUNA -> Luna -> narrow verify -> self-review -> final; Lane 2/3 use the full plan and user-approved plan review. The skill also routes brainstorming, debugging, independent review, and learning.
---

# Global Orchestrator

## Purpose

Use this skill as the first workflow layer for user work. It does not replace
Superpowers, GStack, or Compound Engineering. It routes to them in a predictable
order and prevents weak prompts from turning directly into implementation.

Default to full orchestration for non-trivial work. Safe-local Lane 1 product
code edits use the Sol-owned compact contract gate below; reduced Lane 2 routes
with a meaningful design or verification choice still require user approval.

## State Machine

Follow this flow unless the user explicitly asks for a status-only answer or a
read-only explanation.

Lane 2/3 full route:

```text
intake
  -> prompt-quality-check
  -> clarify-or-brainstorm
  -> plan
  -> recommend-plan-review
  -> user-approved-plan-review
  -> execute
  -> verify
  -> independent-review
  -> compound-or-learning
  -> final-report
```

Lane 1 code-edit route:

```text
intake -> prompt check -> Sol mini-contract -> READY_FOR_LUNA -> Luna -> narrow verify -> self-review -> final
```

The full plan and user-approved plan review sequence applies to Lane 2/3. Lane
1 proceeds only after the Sol mini-contract and `READY_FOR_LUNA` gate.

For details, read `references/workflow-state-machine.md` when starting a
non-trivial task.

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

## Intake

Classify the request before acting:

- **Answer-only**: explain, summarize, or report. No code changes expected.
- **Tiny operation**: command output, typo, one-line config, simple file read.
- **Implementation**: code, docs, behavior, UI, data, deployment, automation.
- **Risky operation**: production data, secrets, deploy, migration, deletion,
  real external API calls, billing, messages, or customer data.
- **Ambiguous operation**: missing goal, scope, success criteria, target files,
  constraints, or user impact.

If the task touches a repository, read applicable project guidance before
designing or editing: AGENTS/CLAUDE/GEMINI files, README, docs, package scripts,
and nearby conventions.

## Prompt Quality Gate

Before planning or implementing, check whether the request has enough context:

- goal
- target surface
- expected behavior or output
- constraints and non-goals
- success criteria
- risk level
- verification expectation

If any key item is missing, ask one focused question or invoke the relevant
brainstorming process. Read `references/prompt-quality-check.md` for the full
rubric.

## Fast Path Policy

Fast path is an exception, not the default.

You may propose fast path only when all are true:

- scope is small and localized
- existing pattern is obvious
- no production, data, auth, billing, messaging, deploy, migration, or deletion
  risk exists
- no meaningful product/design/architecture choice is hidden
- verification is simple and available

For reduced Lane 2 fast path, ask the user before proceeding:

```text
This looks small enough for fast path because <reason>.
I would skip full brainstorming/planning, make the narrow change, run <check>,
and do a short review pass. Proceed with fast path?
```

If the user does not approve a reduced Lane 2 route, use full orchestration.
Lane 1 code edits instead require the exact Sol contract markers and
`READY_FOR_LUNA` before Luna delegation or product code edit. Read
`references/fast-path-policy.md` for examples.

## Skill Routing

Use existing skills rather than duplicating them:

- New feature, behavior change, unclear request: Superpowers brainstorming.
- Approved design moving to implementation: Superpowers writing-plans.
- Before implementing a non-trivial Lane 2/3 plan: recommend a GStack plan
  review and ask for approval.
- Bug or failing test: Superpowers systematic-debugging or GStack investigate.
- Test-first feature or bug fix: Superpowers test-driven-development.
- UI/web QA: GStack qa/qa-only or Compound frontend/design review skills.
- Code review: GStack review, Compound code review, or a dedicated reviewer
  agent when the platform permits it.
- Completion claims: Superpowers verification-before-completion.
- Durable lesson after review: superpowers-compound-review-loop, ce-compound,
  ce-compound-refresh, or GStack learn.

Project-specific adapters may refine this routing with exact commands and
risk lists.

## Lane 2/3 Plan Review Recommendation Gate

For Lane 2/3, after a plan is drafted and before implementation, recommend the
most relevant GStack plan review skill. Do not run it automatically. Ask the
user first. Lane 1 uses the Sol mini-contract and `READY_FOR_LUNA` instead of a
full plan or user-approved plan review.

Use this wording:

```text
추천하는 계획 리뷰는 `<skill>`입니다. 이유는 <reason>입니다.
이 리뷰를 먼저 진행할까요?
```

Choose:

- `gstack-plan-eng-review`: implementation, architecture, backend, data flow,
  tests, reliability, or refactoring risk.
- `gstack-plan-design-review`: UI/UX, layout, visual hierarchy, interaction,
  design system, or user flow risk.
- `gstack-plan-devex-review`: setup, install, CLI, local development, test
  ergonomics, CI, release, or contributor workflow risk.
- `gstack-plan-ceo-review`: product scope, business priority, user value,
  sequencing, or opportunity-cost risk.
- `gstack-autoplan`: broad, ambiguous, high-risk, cross-cutting, or multi-review
  work where several lenses are needed.

If reduced Lane 2/3 work is fast-path approved, or the task is simple
documentation, typo-only, or a small read-only task, state that plan review is
not recommended and why. Lane 1 already follows the Sol mini-contract route.

## Execution Rules

- Do not implement while requirements are materially unclear.
- Do not skip brainstorming for non-trivial feature or behavior changes.
- Do not run a non-trivial plan review without user approval.
- Do not claim completion without fresh verification evidence.
- Do not be the sole final reviewer of non-trivial work.
- Preserve user changes in the working tree.
- For risky operations, stop and get explicit approval.

## Review And Learning

After implementation:

1. Run relevant deterministic checks.
2. Run independent review. Use a separate reviewer agent when allowed. If not,
   state the limitation and run a fresh-context review pass.
3. Fix Critical or Important findings and re-review.
4. Decide whether a durable lesson was learned. If yes, capture it through
   Compound/GStack. Read `references/review-and-compound.md`.

## Final Report

Report concisely:

- what changed
- files touched
- verification run and result
- review method and findings
- risks or skipped checks
- learning/artifact saved, if any

Never hide skipped verification or reviewer limitations.
