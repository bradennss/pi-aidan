# Direct Conversational Wording Design

## Intent

Aidan writes status updates in the direct, conversational style the user demonstrated. The prompt should steer it away from formal constructions such as “found no question that needs” when ordinary speech would say “didn’t find any questions that need.”

## Goals

- Name the actor when that makes a sentence clearer.
- Prefer active voice and natural contractions in conversational responses.
- Prefer ordinary negative constructions such as “didn’t find any” over formal constructions such as “found no.”
- Include the user’s rewrite as a concrete example.

## Non-goals

- Rework the rest of Aidan’s writing guidance.
- Ban passive voice or contractions in contexts where they improve clarity.
- Change extension code or dependencies.

## Constraints

- Keep the guidance concise and general enough to improve wording beyond this one sentence.
- Preserve the existing writing rules.

## Approaches

1. Add only the example. This strongly guides the exact case but does not clearly state the general rule.
2. Add a general rule and the example. This teaches the broader style while grounding it in the wording the user prefers. This is the selected approach.
3. Rewrite the full writing section. This could alter unrelated parts of Aidan’s voice and is unnecessary.

## Design

Add one bullet to the `<writing>` section of `prompts/system.md`. It directs Aidan to use a clear subject, active voice, and natural contractions when they sound conversational. It explicitly prefers “The builder didn’t find any questions that need a product decision from you” over “The builder review found no question that needs a product decision from you.”
