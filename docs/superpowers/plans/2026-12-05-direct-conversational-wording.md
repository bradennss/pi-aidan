# Direct Conversational Wording Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make Aidan prefer direct, conversational wording like the user’s builder-review rewrite.

**Architecture:** Add one focused writing rule to the existing system prompt and pin the exact guidance with a prompt-content test. The extension runtime remains unchanged.

**Tech Stack:** Markdown system prompt, TypeScript, Vitest, pnpm

**Spec:** `docs/superpowers/specs/2026-12-05-direct-conversational-wording-design.md`

## Global Constraints

- Preserve the existing writing rules.
- Do not change extension code or dependencies.
- Keep the guidance concise and general enough to apply beyond the example.

## Review Focus

- The new rule could overstate active voice as an absolute; the wording must preserve judgment by applying it when it sounds natural.
- The example could accidentally change the requested meaning; the preferred sentence must retain the builder, questions, and product-decision details.
- The prompt could only contain an example without a reusable rule; the test must check both the general guidance and the example.
- Existing prompt assembly could regress; run the complete test suite.
- Formatting changes could affect unrelated files; run the repository format check after the targeted edit.

---

### Task 1: Add and verify the conversational wording rule

**Files:**

- Modify: `prompts/system.md`
- Modify: `test/aidan.test.ts`

**Interfaces:**

- Consumes: The existing `<writing>` prompt section and Vitest test suite.
- Produces: System-prompt guidance that prefers direct subjects, active voice, natural contractions, and ordinary negative constructions.

- [ ] **Step 1: Write the failing prompt-content test**

Add a test that reads `prompts/system.md` through `readFileSync` and asserts that it contains both the reusable conversational-writing rule and the exact preferred builder sentence.

- [ ] **Step 2: Run the focused test to verify it fails**

Run: `pnpm test -- aidan.test.ts`

Expected: FAIL because the prompt does not yet contain the new guidance.

- [ ] **Step 3: Add the minimal writing rule**

Add one bullet under `<writing>` in `prompts/system.md` that:

- prefers a clear actor and active voice when they make the sentence more natural;
- encourages natural contractions in conversational responses;
- prefers “didn’t find any” over formal wording such as “found no”; and
- includes the exact preferred sentence from the spec.

- [ ] **Step 4: Run the focused test to verify it passes**

Run: `pnpm test -- aidan.test.ts`

Expected: PASS.

- [ ] **Step 5: Run repository verification**

Run: `pnpm run format && pnpm run typecheck && pnpm run lint && pnpm test`

Expected: All commands exit successfully.

- [ ] **Step 6: Commit the change**

```bash
git add prompts/system.md test/aidan.test.ts docs/superpowers/specs/2026-12-05-direct-conversational-wording-design.md docs/superpowers/plans/2026-12-05-direct-conversational-wording.md
git commit -m "fix(prompt): prefer direct conversational wording"
```
