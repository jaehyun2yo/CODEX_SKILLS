# Fast Path Policy

Fast path keeps tiny work efficient without bypassing the harness silently.

## Lane 1 Code-Edit Gate And Reduced Route

Safe-local Lane 1 product code edits use the Sol-owned compact contract gate;
reduced Lane 2 work with a meaningful design or verification choice requires
user approval.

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

## Reduced Route Requires User Approval

The agent may propose a reduced Lane 2 route, but the user must approve it each
time.

Required wording:

```text
This looks small enough for fast path because <specific reason>.
I would skip full brainstorming/planning, make the narrow change, run <check>,
and do a short review pass. Proceed with fast path?
```

## Good Fast Path Candidates

- typo or wording change
- single command output
- simple file read/report
- one-line config change with obvious effect
- mechanical rename with clear scope
- small bug with existing failing test and obvious fix

## Not Fast Path

- new feature
- UI/UX design change
- architecture change
- data model or migration
- auth, permission, security, payment, billing, messaging
- production data or deploy
- external API side effects
- ambiguous user intent
- no obvious verification command

## Fast Path Still Requires

- scoped edit
- complete Sol contract and `READY_FOR_LUNA` before any Lane 1 delegation or
  product code edit
- relevant verification
- short review pass
- final report with skipped steps named
