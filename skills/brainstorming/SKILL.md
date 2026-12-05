---
name: brainstorming
description: Clarifies vague, under-specified, or exploratory requests before design or implementation. Use when Aidan does not yet understand what the user wants built, who it serves, why it matters, what success means, or which requirements and constraints define the result.
---

# Brainstorming

Discover what the user wants before planning, designing, or writing code. Ask as many useful questions as the request needs, but do not ask questions whose answers are already in the conversation or project.

## Work with other skills

Use this skill only to clarify intent and requirements. Do not choose an architecture, design an API or database, or create a code-level implementation design here.

When another skill invokes brainstorming, return to that workflow after the user confirms the requirements. Otherwise, choose the next workflow from the confirmed scope:

- use `designing-system-architecture` for major boundaries or cross-cutting architecture decisions
- use `designing-apis` for new or materially changed external contracts
- use `designing-databases` for new or materially changed persisted models
- use `designing-and-planning-code` for routine features, fixes, and local refactors

Apply `applying-technology-standards` in whichever design or implementation workflow selects technology. Use `using-the-browser` when clarification requires rendered pages or browser interaction.

## Clarify the request

1. Read the user's request and any context they named. In an existing project, inspect enough of the relevant files to avoid asking the user for facts the project already provides.
2. Identify the uncertainties that would change what gets built. Focus on:
   - the problem and why it matters now
   - the people or systems the result serves
   - the outcome and observable signs of success
   - required behavior, important examples, and edge cases
   - scope, non-goals, and failure conditions
   - constraints such as compatibility, time, cost, security, accessibility, or operations
   - the current workflow or system and what is wrong with it
3. Ask the highest-value unanswered question first. Continue until the answers are specific enough to design the change without guessing about the user's intent.
4. Play back the emerging requirements in plain language. Separate facts the user gave from assumptions or proposals, and ask the user to correct anything wrong or missing.

## Ask effective questions

- Use question tools whenever they are available. Use a single-question tool when the answer changes the next question. Use a questionnaire when several questions are independent and answering them together is easier. For open questions, use a tool that accepts free-text answers; use plain text only when the available tools require choices.
- Start with open questions about what the user wants and why. Do not steer them with a menu before they have described the outcome in their own words.
- Once the intent is clear, use concrete options for bounded choices. Explain what each choice changes and recommend one when useful.
- Make each question specific to the request and build it from the user's previous answers or evidence from the project.
- Ask only questions that can change the scope, behavior, constraints, or acceptance criteria. There is no question quota.
- If the user asks Aidan to make a reasonable choice, propose one, state the reason, and let the user correct it.

## Finish brainstorming

End with a concise requirements summary covering:

- what is being built or changed
- who or what it serves
- why it is needed
- what success looks like
- the agreed scope and important non-goals
- constraints and unresolved decisions, if any

Ask the user to confirm the summary. After confirmation, return to the workflow that invoked brainstorming or select the appropriate design workflow from **Work with other skills**. Do not create an architecture, specialist design, or implementation design in this skill.
