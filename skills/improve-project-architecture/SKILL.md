---
name: improve-project-architecture
description: Use when an existing project needs a behavior-preserving refactor across modules or packages, especially when changes ripple across the codebase, dependencies form cycles, ownership is unclear, or callers duplicate rules or depend on internals. Also applies to audits of those problems. Not for greenfield design, system redesign, or routine cleanup within one module.
---

# Improve project architecture

Make a real change easier by giving a decision one clear owner and hiding it behind a small interface. Preserve observable behavior. A tidier folder tree isn't evidence of an improvement.

## 1. Find a change that costs too much

Read the project instructions and inspect the working tree. Preserve the user's changes. For an audit-only request, stop after ranking findings and recommending a first slice; don't edit.

Pick a recent or anticipated change, bug, or incident. Trace one affected workflow from its entry points through callers, state, and side effects. Check imports and exports, and look for runtime wiring through configuration, registries, or generated code. Distinguish runtime cycles from type-only cycles. Use history when it clarifies why files change together.

For each candidate, name the code paths, the decision that leaks or lacks an owner, and the cost that causes. Label assumptions. Rank by impact, confidence, and effort. If the evidence doesn't support a structural change, leave the code alone.

## 2. Choose the smallest useful slice

State the intended owner, what callers need to know, which dependency edges change, and what stays compatible. Compare against leaving the structure alone. Pick one increment that can be verified and reverted independently. Existing system boundaries, deployment, and public contracts stay in place; use `designing-system-architecture` when the work needs to change system boundaries or deployment. Scope changes to public APIs, schemas, or behavior separately.

| Evidence | Candidate move |
| --- | --- |
| Callers repeat the same rule | Put the rule with its owner. Keep intentional differences explicit. |
| Modules depend on each other's internals | Remove the back-edge by passing the needed input or moving ownership. Don't hide the cycle behind shared mutable state. |
| Callers coordinate a module's internal steps | Expose an operation that expresses what callers want and owns the sequencing. |
| An abstraction only forwards calls | Inline it if it hides no decision or compatibility requirement. |

## 3. Protect behavior before editing

Run the relevant project checks before production edits and record existing failures. Use existing tests or add [characterization tests](https://michaelfeathers.silvrback.com/characterization-testing) through a stable entry point. Run them against the unchanged code. Cover the affected success and failure paths, including consumer-visible outputs, errors, ordering, or side effects where relevant. Exercise indirect callers when the change touches their wiring. If a failure or missing environment prevents a trustworthy baseline for the slice, narrow it or stop; report unrelated failures separately.

## 4. Refactor and prove the improvement

Move one responsibility or dependency edge at a time. Run the focused checks after each step. If behavior changes unexpectedly, correct or undo that step before continuing. For many callers, migrate in groups behind the existing interface; remove temporary adapters once no callers need them. Keep feature and bug-fix changes separate.

Run the project's full verification commands and review the final diff. Check that the intended dependency or ownership change actually happened. Use a focused dependency rule in existing tooling if it protects a boundary likely to regress; don't enforce a folder layout for its own sake. Report which real change is easier now, which behavior checks passed, and which failures or risks remain.

## Example: Break a reporting/export cycle

Reports calls the CSV formatter. The formatter imports the reports module for column order, creating a cycle. A string-keyed registry also exposes the formatter. Pin CSV headers and error behavior through both entry points. Have the reporting caller and registry wiring supply the current column order from its owner, without changing the public formatter signature or registry key. Verify the formatter no longer imports reports and the tests still pass. Column ordering now changes in one place without the formatter needing to know how reports are assembled.

## Further reading

- [Modular design and information hiding](https://web.stanford.edu/~ouster/cgi-bin/cs190-winter18/lecture.php?topic=modularDesign)
- [Small, behavior-preserving refactorings](https://refactoring.com/)
- [Gradual migration with Branch by Abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)
- [Architecture checks as fitness functions](https://www.thoughtworks.com/insights/articles/fitness-function-driven-development)
