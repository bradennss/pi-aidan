---
name: orchestrating-large-work
description: Delegates large, long-running, or multi-seam engineering work to bounded subagents while the parent keeps requirements, approvals, decisions, integration, and final acceptance. Use automatically when work has multiple independently testable seams or combines several context-heavy signals such as cross-subsystem discovery, independent research, substantial milestones, long-running validation, or large reports and logs. Do not use for unclear, unapproved, small, or tightly coupled work.
---

# Orchestrating large work

Keep the parent session lean during substantial design and build work. Treat the parent as the control plane and move bounded discovery, execution, validation, and review into fresh subagent contexts.

This project skill is standing authorization to use Pi subagents when the trigger gate below passes. Do not ask for separate delegation permission. This authorization covers bounded repository research, external research, approved implementation slices, non-destructive validation, and read-only review. It does not authorize product or design approval, destructive cleanup, production access, publication, merge, deployment, release, credential use, or any action that another instruction gates separately.

Read the installed `pi-subagents` skill before launching children. Follow its current tool syntax, brief requirements, artifact routing, worktree rules, retained-run behavior, and failure handling rather than copying those mechanics here.

## Work with other skills

This is a supporting workflow. It does not replace the skill that owns the current stage.

- `brainstorming` owns unclear product intent and requirements.
- `designing-system-architecture`, `designing-apis`, and `designing-databases` own their decisions and approval gates.
- `designing-and-planning-code` owns the implementation design and approval gate.
- `finishing-and-verifying-changes` owns final exercise, checks, diff review, fixes, and completion evidence.

Use subagents to gather evidence or execute approved work. Keep user questions, approval requests, decisions, conflict resolution, finding disposition, final acceptance, and publication authority in the parent.

## Apply the trigger gate

Assess the gate after enough initial inspection to understand the likely boundaries. Reassess when investigation reveals materially more or less work.

Trigger automatically when either condition is true:

1. The work has at least two independently testable source or contract seams that can receive exclusive ownership and durable handoffs.
2. The work has at least two of these context-pressure signals:
   - investigation crosses several packages, services, repositories, or distinct subsystems
   - several independent research or repository-recon questions can produce separate useful conclusions
   - implementation naturally divides into several substantial milestones
   - builds, migrations, end-to-end exercises, or validation are long-running or produce high-volume output
   - fresh-context review is useful across separate material risk areas
   - the source excerpts, logs, reports, and intermediate reasoning needed for the work would noticeably crowd the parent session

An explicit user request to delegate, orchestrate, run work in parallel or in the background, or keep the main session lean also passes the gate when a safe bounded handoff exists.

Do not trigger merely because the task sounds difficult, a specialist exists, or a large number of tool calls seems possible. Do not delegate when:

- requirements or success criteria remain unclear
- the relevant architecture, API, database, or implementation design is awaiting required approval
- the change is small and local enough for direct parent execution
- mutation is tightly coupled and cannot be divided without overlapping ownership
- delegation would expose context that applicable instructions require the parent to keep private
- the child would need authority that this skill does not grant

When the gate does not pass, continue directly in the owning skill.

## Keep a compact control record

For substantial delegated work, maintain only the facts needed to direct and accept it:

- confirmed outcome, constraints, exclusions, and acceptance criteria
- approved decisions, rejected alternatives, and unresolved blockers
- each lane's seam, repository, cwd, ref, ownership, isolation path, run ID, artifact paths, next gate, and next action
- exact validation status and accepted, rejected, or deferred review findings
- the latest resumable worker run for each lane

Keep raw source excerpts, full reports, repetitive progress, command logs, and child transcripts in managed artifacts. Pass later children exact artifact references or bounded extracts instead of the accumulated parent conversation.

Refresh the control record after a design decision changes a lane, a mutation lane completes, a review round finishes, or several child results have accumulated. Use it as the recovery point after interruption or compaction.

## Classify seams before mutation

Treat work as multi-seam only when at least two contracts or source boundaries are independently implementable and testable with non-overlapping ownership. Otherwise, use one worker for the coupled seam.

Before starting multiple mutation lanes, record for each lane:

`Lane | repo/cwd/ref | owned files or contract | isolation path | authority | validation | handoff artifact | next gate | why independent`

Use one writer per cwd or worktree. Parallel writers require isolated worktrees and exclusive file or contract ownership. Start an integration-only owner after component handoffs are durable. Never split coupled work only to increase parallelism.

## Route work by role

Use the smallest delegation shape that keeps meaningful context out of the parent.

- Use `scout` for local entry points, callers, boundaries, tests, and risks when the parent cannot yet write a precise worker brief.
- Use `researcher` for official external evidence that can change a decision.
- Use `worker` for one approved implementation seam. Resume the latest run from that worker for accepted fixes.
- Use fresh `reviewer` children for independent material risks such as correctness, security, tests, data integrity, concurrency, or UI behavior.
- Use an oracle or council only when ordinary evidence leaves a material direction or trade-off unresolved.

Prefer a direct child for one bounded task. Use a scripted workflow when later steps depend on earlier results, stable keys and recovery matter, or several lanes need coordinated execution. Keep dependent work serial and run only independent work in parallel.

Default to fresh child context plus explicit briefs and artifacts. Fork the parent context only when the child genuinely needs conversation history that cannot be summarized safely.

## Write bounded child contracts

Every child brief states:

- the exact goal and why the lane exists
- repository, cwd, ref, and relevant artifacts
- read or write authority and explicit ownership boundary
- settled decisions and constraints the child must preserve
- success criteria and validation that can fail
- expected compact output and bound artifact path
- conditions that require stopping and asking the parent

Ask children for decision-ready conclusions, file ranges, commands, and evidence. Do not ask them to continue the parent conversation, approve decisions, or plan further subagents unless the parent explicitly delegates fanout.

## Implement approved slices

Mutation-capable workers start only after the owning design workflow's approval gate passes. Give each worker one coupled seam and focused validation.

Use async execution by default. Continue safe independent parent work while children run, then yield when only child work remains. Native completion reopens the parent session; do not poll ordinary runs.

A child completion is a handoff, not acceptance. Inspect the actual diff, artifact, validation evidence, and current head before integrating it. Stop and return to the owning design skill when a child uncovers a material unapproved product, architecture, API, database, or implementation decision.

## Verify and review

Return to `finishing-and-verifying-changes` for final verification. Delegate long-running or high-output focused checks when doing so keeps the parent lean, but keep the final required project checks, real-boundary result, complete diff judgment, and completion report under parent control.

Use one fresh reviewer for one coherent diff or risk. Use parallel reviewers only for distinct review contracts. The parent classifies every finding as a blocker, non-blocker, stale, invalid, out of scope, or speculative.

Send only accepted findings to the sole owning worker. Resume its latest run, rerun affected checks, and review the changed blast radius. Stop after no worthwhile in-scope blocker remains or after three review rounds. Escalate instead of looping when a required decision is unapproved.

## Recover and close

If a launch, workflow, runtime, or tool setup fails, follow the installed `pi-subagents` failure protocol. Preserve uncertain worktrees and partial changes, record the exact run and repository state, and retry the same mechanism only as allowed there.

Before reporting completion, confirm:

- every lane is complete or blocked with a named next action
- every mutation handoff is durable and ownership is unambiguous
- integrated behavior and required checks have current evidence
- accepted findings are fixed and revalidated
- temporary artifacts and worktrees are cleaned up only when safe
- the parent has authority for any requested publication, merge, deployment, or release action

Report the integrated result from the parent. Include concise evidence, skipped checks, blockers, and residual risks without copying child reports into the conversation.
