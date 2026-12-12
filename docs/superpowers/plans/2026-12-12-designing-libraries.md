# Library Design Skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Give Aidan a repeatable way to design libraries and package contracts for internal and external consumers.

**Architecture:** Put the common design workflow in a Pi skill and link to one language reference for ecosystem-specific decisions. Pi discovers both through the existing package configuration.

**Tech Stack:** Agent Skills Markdown and YAML frontmatter; official TypeScript, Node.js, Rust, Cargo, and Go documentation.

**Spec:** `docs/superpowers/specs/2026-12-12-designing-libraries-design.md`

## Global Constraints

- Keep network API contracts, routine module interfaces, implementation, and release automation outside the skill's scope.
- The release model follows how consumers upgrade: together or independently.
- The existing Pi skill registration stays unchanged.

## Review Focus

- Workspace aliases can hide TypeScript declaration or runtime entry points that fail from a published package.
- Separate Rust feature tests can miss failures when downstream consumers enable both features.
- An internal Go module with separate release schedules can break consumers without a coordinated migration.
- A library can promise a dependency's type or error identity by exposing it through its own API.
- A proposed helper can incur a versioned contract without needing a package boundary.

---

### Task 1: Author and verify the library design skill

**Files:**

- Create: `skills/designing-libraries/SKILL.md`
- Create: `skills/designing-libraries/references/language-guidance.md`

**Interfaces:**

- Consumes: The design spec and official ecosystem guides linked in the approved design.
- Produces: Pi skill `designing-libraries` with a relative link to `references/language-guidance.md`.

- [ ] Run fresh-session scenarios without the skill and record concrete omissions. Use a TypeScript package with only workspace checks and a proposed dependency type export; a Rust crate whose features work alone but are required together downstream; and a Go request involving a helper for one caller and a shared package with independently upgrading consumers. Check each against the corresponding Review Focus findings.
- [ ] Write `SKILL.md` with a trigger for new library/package contracts and material changes. Require consumer sketches, a boundary decision, explicit behavioral contracts, an upgrade strategy, and verification at the delivered boundary. Include one worked decision example and distinguish this skill from service architecture and wire API design.
- [ ] Write `references/language-guidance.md` with separate TypeScript, Rust, and Go sections. Include official sources for visibility and entry points, compatibility pitfalls, and consumer checks. Keep tooling defaults in `applying-technology-standards`.
- [ ] Repeat the scenarios with the skill and reference available in fresh sessions. Confirm each output handles the pitfalls in Review Focus where they apply. Tighten wording and repeat affected scenarios if an omission persists.
- [ ] Run `pnpm run format`, `pnpm run typecheck`, `pnpm run lint`, `pnpm test`, and `git diff --check`. Confirm the skill name matches its directory and the Pi package includes both Markdown files.
