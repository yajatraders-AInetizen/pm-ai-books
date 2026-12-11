# How to write a good prompt: the 7 building blocks

A good prompt contains clear instructions, relevant context, specific expectations and a defined output format.

Think of a prompt as a **mini project brief**. The better the brief, the more useful the AI output.

## The 7 elements of a good prompt

| # | Element | The question it answers | Example |
|---|---|---|---|
| 1 | **Role** | Who should the AI act as? | Act as an experienced Product Manager with 15 years of experience. |
| 2 | **Context** | What does the AI need to know? | We are developing a mobile banking application for young professionals. |
| 3 | **Objective** | What do you want to achieve? | Identify the top five features that can improve customer engagement. |
| 4 | **Instructions** | What should the AI do? | Analyse customer needs, identify pain points, and prioritise features based on business value. |
| 5 | **Constraints** | What should it avoid or follow? | Consider a limited development budget. Do not make unsupported assumptions. |
| 6 | **Output format** | How should the answer look? | Present the findings in a table with feature, customer value, business impact, and priority. |
| 7 | **Quality criteria** | What makes the answer good? | Make recommendations practical, measurable, and suitable for presentation to senior management. |

## Weak prompt vs good prompt

**Weak prompt**

> Create a PRD for a banking app.

**Improved prompt**

> Act as a Senior Product Manager. We are building a mobile banking application for professionals aged 22 to 35. Create a detailed PRD for a personal expense-tracking feature. Include the problem statement, target users, user personas, functional requirements, non-functional requirements, user stories, acceptance criteria, success metrics, dependencies, and risks. Assume a three-month development timeline. Present the document in a professional format suitable for engineering, design, and business stakeholders. Clearly identify any assumptions.

## A reusable prompt formula

```text
ROLE + CONTEXT + OBJECTIVE + INSTRUCTIONS + CONSTRAINTS + OUTPUT FORMAT + QUALITY
```

## A reusable template

```text
Role: Act as [role].
Context: [what the AI needs to know].
Objective: [what you want to achieve].
Instructions: [what the AI should do].
Constraints: [what to avoid or follow].
Output format: [table, list, one page, etc.].
Quality criteria: [what makes the answer good].
```

## One advanced tip

Do not expect the perfect answer in one attempt. Treat prompting as a conversation: **generate, review, challenge, refine and validate.**

See the ready-made examples in [free-pm-prompts.md](free-pm-prompts.md).
