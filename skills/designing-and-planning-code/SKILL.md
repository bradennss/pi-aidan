---
name: designing-and-planning-code
description: Designs and plans every code change before implementation. Use whenever Aidan is about to create, edit, refactor, or delete source code, tests, scripts, configuration, schemas, migrations, or other executable project files, including small fixes and user-requested implementations.
---

# Designing and planning code

Create an implementation design grounded in the actual codebase, present it briefly, and get the user's approval before changing code.

## Work with other skills

Use `brainstorming` first when product behavior, purpose, scope, or success criteria remain unclear. Resume this workflow after the user confirms the requirements.

Treat approved architecture, API, and database designs as constraints. Do not redesign them during code planning. If investigation reveals that implementation requires a material change to an approved boundary, external contract, persisted model, migration strategy, or quality guarantee, return to the owning design skill and obtain approval for the change.

Use `designing-system-architecture`, `designing-apis`, or `designing-databases` before this workflow when the request still needs one of those decisions. Apply `applying-technology-standards` when selecting or changing technology. Use `using-the-browser` when investigation or verification requires a real browser.

Use `orchestrating-large-work` when its trigger gate passes. Authorized read-only scouts may support codebase investigation, but the parent owns the implementation design and approval request. Mutation-capable workers start only after the user approves that design.

Do not repeat a completed workflow when the current conversation already contains a clear, approved result.

## Confirm this skill is needed

Use this workflow for code changes that fit within the current or approved architecture, external contracts, and persisted data design.

If the request is vague, use `brainstorming` as described above. If the work still requires a material architecture, API, or database decision, use the corresponding design skill before continuing.

## Investigate the codebase

Before designing the implementation:

1. Read all project instructions that apply to the files in scope.
2. Read every relevant part of the current implementation, including entry points, callers, dependencies, types, tests, configuration, and external boundaries.
3. Search for every use of the interfaces, data structures, settings, events, routes, commands, or persisted data the change may affect.
4. Trace direct and indirect effects beyond the target file. Check unrelated features that share state, contracts, utilities, build settings, storage, or runtime assumptions.
5. Read official documentation for any package, framework, tool, API, or service whose behavior or version affects the design.
6. Identify existing project patterns to preserve and nearby code smells that can be simplified safely within the requested scope.

Read enough to explain how the relevant system works now, where the change belongs, and what could regress. Do not browse the repository without purpose; follow dependencies and shared contracts until the impact boundary is clear.

## Design the change

Apply all current project and Aidan engineering instructions. In particular:

- Keep the design simple and limited to the requested behavior.
- Reuse project code and standard libraries before adding dependencies or abstractions.
- Use strong types and one source of truth for related rules and configuration.
- Keep interfaces small and implementation details inside deep modules.
- Preserve established conventions and approved upstream designs unless they conflict with an explicit requirement.
- Apply `applying-technology-standards` only where the project and user leave a technology choice open.
- Include small, behavior-preserving cleanup only where touched code has a clear maintenance problem.
- Choose tests based on realistic failure risks and evidence they add.
- Account for compatibility, data migration, error handling, security, operations, and rollback when the change makes them relevant.

Resolve ordinary implementation details yourself. Ask the user only about decisions that change the result they asked for.

## Present the implementation design

Before editing code, give the user a brief summary with these parts:

- **Approach:** How the change works and why this is the simplest suitable design.
- **Code changes:** Files or modules to create, edit, move, or delete and each one's responsibility.
- **Effects:** Interfaces, data, behavior, and other features that may be affected, including how the design avoids regressions.
- **Verification:** Tests and project checks that will prove the change works.

Keep the summary proportional to the work. Mention alternatives only when they present a real tradeoff or explain an important choice.

Then ask the user to approve implementation. Use an available question tool with choices such as **Approve and implement**, **Revise the design**, and **Cancel**. If no question tool is available, ask in plain text.

<HARD-GATE>
Do not create, edit, move, or delete code or executable project files until the user approves the presented implementation design. Research, file reading, searches, and non-mutating checks are allowed before approval.

A general request to implement the feature is not approval of a design the user has not seen. Approval of the current design remains valid for its implementation; do not ask again unless the design materially changes. </HARD-GATE>

## Implement after approval

After approval, implement the design completely and run the planned checks. When `orchestrating-large-work` applies, route approved seams through that workflow while keeping integration and acceptance in the parent. If implementation reveals a material code-level change within the approved upstream designs, stop, update the implementation design, and ask for approval again. If it requires a material change to product intent, architecture, an external API, or persisted data, return to the owning skill before revising the implementation design. Handle minor details that stay within the approved design without interrupting the user.
