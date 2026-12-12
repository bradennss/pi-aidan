# Library design skill

## Intent

Give Aidan a workflow for defining a new library or package contract for internal or external callers. Apply the same workflow when a material change affects an existing library contract. Keep network APIs, routine module interfaces, implementation, and release automation outside its scope.

## Approaches

A shared workflow with one language reference keeps common decisions in one place and puts ecosystem rules where they can be scanned separately. An all-in-one guide would bury details that apply to only one ecosystem. Three separate skills would repeat the common workflow and make it harder to apply to other languages. The shared workflow and companion reference are the approved approach.

## Design

`skills/designing-libraries/SKILL.md` starts with representative call sites and checks whether callers need a package boundary. It covers supported entry points, types, errors, ownership, cleanup, cancellation, dependencies, and compatibility. The release model follows how consumers upgrade: together or independently. The output includes a consumer-facing contract, the trade-offs behind it, and checks that exercise the delivered package outside its own workspace.

`skills/designing-libraries/references/language-guidance.md` links official TypeScript and Node.js, Rust and Cargo, and Go guidance. It focuses on the ways each ecosystem exposes package contracts, how compatible-looking changes break consumers, and how to verify what consumers actually receive.

The existing Pi skill registration stays unchanged. Use the sibling network API skill for wire contracts and the technology standards skill when selecting tooling. Confirm the writing with consumer scenarios and package-content checks.
