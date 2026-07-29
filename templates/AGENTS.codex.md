<!-- BEGIN COMPOUND CODEX TOOL MAP -->
## Compound Codex Tool Mapping (Claude Compatibility)

This section maps Claude Code plugin tool references to Codex behavior.
Only this block is managed automatically.

Tool mapping:
- Read: use shell reads (cat/sed) or rg
- Write: create files via shell redirection or apply_patch
- Edit/MultiEdit: use apply_patch
- Bash: use shell_command
- Grep: use rg (fallback: grep)
- Glob: use rg --files or find
- LS: use ls via shell_command
- WebFetch/WebSearch: use curl or Context7 for library docs
- AskUserQuestion/Question: present choices as a numbered list in chat and wait for a reply number. For multi-select (multiSelect: true), accept comma-separated numbers. Never skip or auto-configure — always wait for the user's response before proceeding.
- Task (subagent dispatch) / Subagent / Parallel: run sequentially in main thread; use multi_tool_use.parallel for tool calls
- TaskCreate/TaskUpdate/TaskList/TaskGet/TaskStop/TaskOutput (Claude Code task-tracking, current): use update_plan (Codex's task-tracking primitive)
- TodoWrite/TodoRead (Claude Code task-tracking, legacy — deprecated, replaced by Task* tools): use update_plan
- Skill: open the referenced SKILL.md and follow it
- ExitPlanMode: ignore
<!-- END COMPOUND CODEX TOOL MAP -->

## Global Workflow Orchestrator

At the start of every user task, apply the `global-orchestrator` skill before
planning, editing, running tests, or asking broad follow-up questions.

Default to the full workflow:

`intake → prompt-quality-check → clarify/brainstorm → plan → recommend-plan-review → user-approved-plan-review → execute → verify → review → compound/learning → final`

After drafting a non-trivial plan, recommend the most relevant GStack plan
review skill and ask the user before running it:

> 추천하는 계획 리뷰는 `<skill>`입니다. 이유는 <reason>입니다.
> 이 리뷰를 먼저 진행할까요?

Fast path is allowed only when the work is small, low-risk, clear, and local.
For a Lane 1 product code edit, the Sol design owner must complete the compact
contract gate below; a reduced Lane 2 route with a meaningful design or
verification choice still requires user approval. Risky work never uses fast
path.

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

## Mandatory Workflow Role Separation

Development and review must be separate for non-trivial work.

- The same agent that plans or implements a change must not be the only final
  reviewer of that change.
- When Codex subagents are available and permitted, dispatch a separate reviewer
  agent for review instead of relying only on self-review.
- The reviewer must inspect the work product independently: requirements, diff,
  tests, regressions, edge cases, and maintainability.
- Review findings rated Critical or Important must be fixed by the implementer
  and re-reviewed before completion is claimed.
- If an active tool-compatibility rule prevents true subagent dispatch, keep the
  roles explicitly separated in the main thread, state the limitation, and run a
  fresh-context review pass before finalizing.

This workflow rule is separate from the Claude compatibility tool map above.
The tool map describes how unavailable Claude tools are translated; it does not
waive the requirement that development and review be separated.
