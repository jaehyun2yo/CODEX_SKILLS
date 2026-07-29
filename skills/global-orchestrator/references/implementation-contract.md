# Implementation Contract

Use this contract to hand bounded implementation work from a Sol design owner
to a Luna implementation worker. It must be executable without access to the
planning conversation.

## Contract Rules

- State verified facts separately from assumptions.
- Resolve design alternatives before handoff.
- Name exact files and stable symbols; use line numbers only as secondary hints.
- Specify protected behavior and explicit non-goals.
- Make each step small enough to verify before the next step.
- Define tests as input and observable output, not merely "add tests."
- Include exact validation commands when the repository exposes them.
- Define when Luna must stop and escalate instead of improvising.
- Keep unrelated history, rejected options, and verbose exploration out of the
  worker context.

## Lane 1 Mini-Contract

```markdown
# <Task>

Status: approved-for-implementation
Owner: Sol design owner
Owner model: gpt-5.6-sol / high
Implementer: Luna xhigh

Goal:
- <one observable outcome>

Owned scope:
- `<file>:<symbol>` - <exact change>

Protected behavior:
- <what must remain unchanged>

Implementation:
1. <single bounded edit>
2. <test or fixture edit, when behavior changes>

Verify:
- `<exact command>` -> <binary expected result>

Stop and escalate if:
- the named symbol or pattern does not exist
- another module, public contract, schema, permission, or dependency must change
- the expected check fails twice after targeted repairs

READY_FOR_LUNA
```

For Lane 1, `Status: approved-for-implementation` and `READY_FOR_LUNA` mean
that the Sol design owner completed and approved this compact contract. No
separate user approval ceremony is required. The gate applies only to product
code edits; prose-only, formatting-only, and read-only work are exempt.

## Lane 2/3 Full Contract

```markdown
# <Plan Title>

Status: approved-for-implementation
Owner: Sol design owner
Implementer: Luna xhigh
Reviewer: fresh Sol high

## 1. Goal

<One user-visible or operational outcome.>

## 2. Acceptance Criteria

- [ ] <Concrete, observable success condition>
- [ ] <Concrete failure-path behavior>
- [ ] <Compatibility or performance condition, when relevant>

## 3. Non-Goals And Protected Behavior

- Do not <explicit exclusion>.
- Preserve <public API, schema, workflow, or behavior>.
- Do not add <dependency or abstraction> unless this contract names it.

## 4. Verified Current State

- Entry point: `<path>:<symbol>`
- Call/data flow: `<A> -> <B> -> <C>`
- Existing pattern to follow: `<path>:<symbol>`
- Current tests: `<path>` / `<command>`
- Reproduction or baseline result: <fact and evidence>
- Investigator role and inspected scope: `<role>` / `<paths, symbols, and tests>`
- Evidence-backed call and data flow: `<path or symbol evidence>`
- Blast radius and boundaries: `<affected scope>` / `<protected boundaries>`
- Unresolved unknowns: `none`
- Any unresolved matter blocks investigation/contract readiness and cannot be
  handed to Luna.
- Investigation readiness verdict: `<ready or blocked, with evidence>`

## 5. Confirmed Design

- Inputs: <exact type/schema/example>
- Outputs: <exact type/schema/example>
- State changes: <before -> after>
- Error behavior: <error type/code/message>
- Boundary validation: <where and how>
- Transaction/concurrency/idempotency rule: <decision or not applicable>
- Observability: <logs/metrics decision or not applicable>

No unresolved design alternatives remain.

## 6. Owned File And Symbol Scope

| File | Symbol | Required change | Must not change |
|---|---|---|---|
| `<path>` | `<symbol>` | <specific edit> | <protected behavior> |

Files outside this table are read-only unless the contract is escalated and
re-approved.

## 7. Ordered Implementation Steps

### Step 1 - <title>

- Preconditions: <what must already be true>
- Edit: `<path>:<symbol>` - <precise change>
- Follow pattern: `<path>:<symbol>`
- Expected result: <observable intermediate state>
- Check: `<exact command>` -> <expected result>

### Step 2 - <title>

- Preconditions: Step 1 passed
- Edit: `<path>:<symbol>` - <precise change>
- Expected result: <observable intermediate state>
- Check: `<exact command>` -> <expected result>

## 8. Test Contract

| Level | Scenario | Input/setup | Expected result |
|---|---|---|---|
| Unit | Happy path | <concrete input> | <exact output/state> |
| Unit | Boundary | <boundary input> | <exact output/error> |
| Integration | Failure path | <concrete setup> | <status/code/state> |

Test-first requirement: <yes/no and reason>.
If yes, the new test must fail for the intended reason before production code
is changed and pass afterward.

Tests must not be weakened, skipped, deleted, or rewritten to preserve an
incorrect implementation.

## 9. Deterministic Verification

Run in this order:

1. Baseline or focused regression: `<command>`
2. Changed-module tests: `<command>`
3. Lint/format check: `<command>`
4. Type/static check: `<command>`
5. Integration/build/E2E when required: `<command>`

Expected result: <zero exit status or exact observable>.
Skipped layers and reason: <none or explicit reason>.

## 10. Stop And Escalate

Return `ESCALATE: <reason>` without expanding scope when:

- the contract contradicts the repository
- a named file, symbol, command, or expected result is missing or materially
  different
- a public API, schema, permission boundary, dependency, or architecture must
  change but the contract does not authorize it
- security, data integrity, concurrency, migration, or production risk appears
- the same focused check fails after two targeted repair attempts
- unrelated user changes overlap the owned scope

Include the evidence, current diff, and smallest decision Sol must make.

## 11. Completion Packet

Luna returns:

- files and symbols changed
- tests added or changed
- every command run and result
- deviations from the contract
- skipped checks and residual risk
- whether escalation occurred

The orchestrator then prepares a fresh Sol review packet containing only the
goal, criteria, contract, final diff, tests, evidence, risks, and skipped checks.
```

## Contract Readiness Check

Do not hand off to Luna until all answers are yes:

- Is `Status: approved-for-implementation` present?
- Are `Owner: Sol design owner`, `Owner model: gpt-5.6-sol / high`, and
  `Implementer: Luna xhigh` present?
- Are `Goal:`, `Owned scope:`, `Protected behavior:`, `Verify:`, and
  `Stop and escalate if:` present?
- Does Sol conclude `READY_FOR_LUNA` only after the compact contract is complete?
- Is this a product code edit rather than prose-only, formatting-only, or
  read-only work?
- Is the goal observable?
- Are design alternatives resolved?
- Are owned files and symbols named?
- Are non-goals and protected behavior explicit?
- Are success, failure, and boundary tests concrete?
- Are validation commands executable?
- Are stop and escalation conditions present?
- Is the investigation scope explicit and evidence-backed?
- Were callers, shared state, failure paths, tests, and relevant risk boundaries inspected?
- Are all material unknowns resolved or explicitly escalated?
- Does the selected lane still match the observed blast radius?
- Can a fresh worker execute without reading the planning conversation?
