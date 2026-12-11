# 10 free prompts for product managers

Every prompt follows the **7 elements of a good prompt**: Role, Context, Objective, Instructions, Constraints, Output format and Quality criteria. See [how-to-write-a-good-prompt.md](how-to-write-a-good-prompt.md) for the framework.

Copy a prompt, replace the [brackets], and check every output before you use it. Never paste confidential data into a public AI tool. Book 1 contains the full library of 60 prompts in 7 groups, plus 7 templates.

## Research

### 1. Customer interview guide

*Plan a discovery interview that uncovers real behaviour.*

| Element | Prompt |
|---|---|
| **Role** | Act as an experienced UX researcher. |
| **Context** | I am building [product] for [users]. I want to understand how they handle [problem] today. |
| **Objective** | Run a 45-minute discovery interview that surfaces real behaviour, not opinions. |
| **Instructions** | Write an interview guide with a warm-up, 10 open questions in a logical order, and follow-up probes for each. |
| **Constraints** | Avoid leading or hypothetical questions. List 3 questions to avoid and explain why. |
| **Output format** | Sections with timings, numbered questions, and probes as sub-bullets. |
| **Quality criteria** | A new researcher could run the session from this guide alone. |

<details><summary>Copy-ready text</summary>

```text
Role: Act as an experienced UX researcher.
Context: I am building [product] for [users]. I want to understand how they handle [problem] today.
Objective: Run a 45-minute discovery interview that surfaces real behaviour, not opinions.
Instructions: Write an interview guide with a warm-up, 10 open questions in a logical order, and follow-up probes for each.
Constraints: Avoid leading or hypothetical questions. List 3 questions to avoid and explain why.
Output format: Sections with timings, numbered questions, and probes as sub-bullets.
Quality criteria: A new researcher could run the session from this guide alone.
```

</details>

### 2. Feedback themes

*Turn raw customer comments into evidence-backed themes.*

| Element | Prompt |
|---|---|
| **Role** | Act as a customer insights analyst. |
| **Context** | Below are anonymised customer comments about [product]: [paste comments]. |
| **Objective** | Find the main themes and their likely root causes. |
| **Instructions** | Group the comments into themes. For each theme give a name, a count, one representative quote and a possible root cause. |
| **Constraints** | Use only the comments provided. Mark anything uncertain as [UNSURE]. Do not invent numbers. |
| **Output format** | A table with theme, count, quote, root cause and confidence. |
| **Quality criteria** | Themes are distinct, and each is backed by evidence a stakeholder can check. |

<details><summary>Copy-ready text</summary>

```text
Role: Act as a customer insights analyst.
Context: Below are anonymised customer comments about [product]: [paste comments].
Objective: Find the main themes and their likely root causes.
Instructions: Group the comments into themes. For each theme give a name, a count, one representative quote and a possible root cause.
Constraints: Use only the comments provided. Mark anything uncertain as [UNSURE]. Do not invent numbers.
Output format: A table with theme, count, quote, root cause and confidence.
Quality criteria: Themes are distinct, and each is backed by evidence a stakeholder can check.
```

</details>

### 3. Assumption stress test

*Find how a belief could be wrong before you invest.*

| Element | Prompt |
|---|---|
| **Role** | Act as a sceptical researcher who challenges product assumptions. |
| **Context** | We are working on [product or feature] and we believe: [assumption]. |
| **Objective** | Find out how this assumption could be wrong before we invest further. |
| **Instructions** | List 8 ways the assumption could be wrong, and a cheap, fast test for each. |
| **Constraints** | Each test must take under two weeks and need little budget. Do not make unsupported claims. |
| **Output format** | A table with risk, why it matters, cheapest test, and the signal that would change our mind. |
| **Quality criteria** | Each test is specific enough to start next week. |

<details><summary>Copy-ready text</summary>

```text
Role: Act as a sceptical researcher who challenges product assumptions.
Context: We are working on [product or feature] and we believe: [assumption].
Objective: Find out how this assumption could be wrong before we invest further.
Instructions: List 8 ways the assumption could be wrong, and a cheap, fast test for each.
Constraints: Each test must take under two weeks and need little budget. Do not make unsupported claims.
Output format: A table with risk, why it matters, cheapest test, and the signal that would change our mind.
Quality criteria: Each test is specific enough to start next week.
```

</details>

### 4. Summarise and verify

*Brief your team fast, with claims flagged for checking.*

| Element | Prompt |
|---|---|
| **Role** | Act as a careful research analyst. |
| **Context** | I need to brief my team on the article or report below: [paste text]. |
| **Objective** | Give a fast, reliable summary and show what needs verifying. |
| **Instructions** | Summarise it in 150 words. Then list the 5 claims most worth verifying elsewhere, with a reason for each. |
| **Constraints** | Use only the text provided. Do not add outside facts. Keep any quotation to a short phrase. |
| **Output format** | One summary paragraph, then a numbered list of claims with reasons. |
| **Quality criteria** | Neutral, accurate, and clear to someone who has not read the source. |

<details><summary>Copy-ready text</summary>

```text
Role: Act as a careful research analyst.
Context: I need to brief my team on the article or report below: [paste text].
Objective: Give a fast, reliable summary and show what needs verifying.
Instructions: Summarise it in 150 words. Then list the 5 claims most worth verifying elsewhere, with a reason for each.
Constraints: Use only the text provided. Do not add outside facts. Keep any quotation to a short phrase.
Output format: One summary paragraph, then a numbered list of claims with reasons.
Quality criteria: Neutral, accurate, and clear to someone who has not read the source.
```

</details>

## Strategy

### 5. Competitor comparison

*Compare positioning with facts and guesses kept separate.*

| Element | Prompt |
|---|---|
| **Role** | Act as a product strategist. |
| **Context** | We are positioning [product] against [competitor A] and [competitor B] for [target users]. |
| **Objective** | Compare the three products to find gaps and opportunities. |
| **Instructions** | Compare them on target user, pricing model, strengths, weaknesses and positioning. |
| **Constraints** | Label every cell FACT (known and checkable) or GUESS (your inference). Do not invent prices or features. |
| **Output format** | A comparison table, followed by 3 key takeaways. |
| **Quality criteria** | Guesses are clearly marked so I can verify them before sharing. |

<details><summary>Copy-ready text</summary>

```text
Role: Act as a product strategist.
Context: We are positioning [product] against [competitor A] and [competitor B] for [target users].
Objective: Compare the three products to find gaps and opportunities.
Instructions: Compare them on target user, pricing model, strengths, weaknesses and positioning.
Constraints: Label every cell FACT (known and checkable) or GUESS (your inference). Do not invent prices or features.
Output format: A comparison table, followed by 3 key takeaways.
Quality criteria: Guesses are clearly marked so I can verify them before sharing.
```

</details>

### 6. Board stress test

*Rehearse the toughest questions before you present.*

| Element | Prompt |
|---|---|
| **Role** | Act as a demanding board member with experience in [industry]. |
| **Context** | I am presenting my strategy for [product]: [summary of strategy]. |
| **Objective** | Stress-test the strategy before I present it. |
| **Instructions** | Ask me the 10 toughest questions, one at a time. After each answer I give, critique it and point out weaknesses. |
| **Constraints** | Be direct and constructive. Focus on market, financials, risk and execution. |
| **Output format** | Ask question 1 only, then wait for my answer. |
| **Quality criteria** | Questions are ones a real board would ask. |

<details><summary>Copy-ready text</summary>

```text
Role: Act as a demanding board member with experience in [industry].
Context: I am presenting my strategy for [product]: [summary of strategy].
Objective: Stress-test the strategy before I present it.
Instructions: Ask me the 10 toughest questions, one at a time. After each answer I give, critique it and point out weaknesses.
Constraints: Be direct and constructive. Focus on market, financials, risk and execution.
Output format: Ask question 1 only, then wait for my answer.
Quality criteria: Questions are ones a real board would ask.
```

</details>

## Requirements

### 7. One-page PRD

*Turn discussion notes into a stakeholder-ready PRD.*

| Element | Prompt |
|---|---|
| **Role** | Act as a senior product manager. |
| **Context** | These are notes from our discussion about [feature]: [paste notes]. |
| **Objective** | Turn the notes into a one-page PRD for engineering, design and business stakeholders. |
| **Instructions** | Include the problem, goals, non-goals, users, requirements, success metrics, risks and open questions. |
| **Constraints** | Use only the notes. Mark missing information as [TBD] and list your assumptions. |
| **Output format** | One page with headings and a requirements table (ID, requirement, priority). |
| **Quality criteria** | Clear, testable, and free of invented detail. |

<details><summary>Copy-ready text</summary>

```text
Role: Act as a senior product manager.
Context: These are notes from our discussion about [feature]: [paste notes].
Objective: Turn the notes into a one-page PRD for engineering, design and business stakeholders.
Instructions: Include the problem, goals, non-goals, users, requirements, success metrics, risks and open questions.
Constraints: Use only the notes. Mark missing information as [TBD] and list your assumptions.
Output format: One page with headings and a requirements table (ID, requirement, priority).
Quality criteria: Clear, testable, and free of invented detail.
```

</details>

### 8. User stories

*Write testable backlog items with acceptance criteria.*

| Element | Prompt |
|---|---|
| **Role** | Act as a product owner who writes clear backlog items. |
| **Context** | We are building [feature] for [users] in [product]. |
| **Objective** | Create user stories the team can estimate and build. |
| **Instructions** | Write 8 stories in the format "As a [user], I want [action], so that [outcome]". Give each acceptance criteria in Given / When / Then form. Include 2 error cases. |
| **Constraints** | One outcome per story. Avoid solution detail unless it is necessary. |
| **Output format** | A numbered list with the criteria as sub-bullets. |
| **Quality criteria** | Each story is independent, testable and small enough for one sprint. |

<details><summary>Copy-ready text</summary>

```text
Role: Act as a product owner who writes clear backlog items.
Context: We are building [feature] for [users] in [product].
Objective: Create user stories the team can estimate and build.
Instructions: Write 8 stories in the format "As a [user], I want [action], so that [outcome]". Give each acceptance criteria in Given / When / Then form. Include 2 error cases.
Constraints: One outcome per story. Avoid solution detail unless it is necessary.
Output format: A numbered list with the criteria as sub-bullets.
Quality criteria: Each story is independent, testable and small enough for one sprint.
```

</details>

### 9. Edge cases

*Find failure scenarios before development starts.*

| Element | Prompt |
|---|---|
| **Role** | Act as a QA lead with a product mindset. |
| **Context** | Feature: [feature]. Users: [users]. |
| **Objective** | Surface edge cases and failure scenarios before development starts. |
| **Instructions** | List them grouped by user input, system behaviour, permissions and data. |
| **Constraints** | Keep scenarios realistic and skip far-fetched ones. Flag the 3 highest-risk cases. |
| **Output format** | A table with group, scenario, expected behaviour and risk (High / Medium / Low). |
| **Quality criteria** | Covers failures the team might not think of on its own. |

<details><summary>Copy-ready text</summary>

```text
Role: Act as a QA lead with a product mindset.
Context: Feature: [feature]. Users: [users].
Objective: Surface edge cases and failure scenarios before development starts.
Instructions: List them grouped by user input, system behaviour, permissions and data.
Constraints: Keep scenarios realistic and skip far-fetched ones. Flag the 3 highest-risk cases.
Output format: A table with group, scenario, expected behaviour and risk (High / Medium / Low).
Quality criteria: Covers failures the team might not think of on its own.
```

</details>

### 10. Engineering review

*See your PRD the way a senior engineer will.*

| Element | Prompt |
|---|---|
| **Role** | Act as a senior engineer reviewing a PRD. |
| **Context** | The PRD is below: [paste PRD]. |
| **Objective** | Find anything that would block or slow down delivery. |
| **Instructions** | Identify unclear requirements, hidden complexity, and missing non-functional needs such as performance, security, privacy, scalability and monitoring. |
| **Constraints** | Reference the specific section for each point. Do not rewrite the PRD. |
| **Output format** | A table with section, issue, why it matters, and the question to ask the PM. |
| **Quality criteria** | Specific and actionable enough to discuss in a review meeting. |

<details><summary>Copy-ready text</summary>

```text
Role: Act as a senior engineer reviewing a PRD.
Context: The PRD is below: [paste PRD].
Objective: Find anything that would block or slow down delivery.
Instructions: Identify unclear requirements, hidden complexity, and missing non-functional needs such as performance, security, privacy, scalability and monitoring.
Constraints: Reference the specific section for each point. Do not rewrite the PRD.
Output format: A table with section, issue, why it matters, and the question to ask the PM.
Quality criteria: Specific and actionable enough to discuss in a review meeting.
```

</details>

---

## Tips for better results

- Fill every element. A missing element is where weak answers come from.
- Paste real context, but remove names, numbers and anything confidential first.
- Ask the model to mark guesses and gaps ([TBD], FACT or GUESS).
- Treat the first answer as a draft: generate, review, challenge, refine and validate.
- Keep prompts that work in your own library, with the date and the tool you used.
