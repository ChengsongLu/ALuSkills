---
name: clarify-development-request
description: Clarify development goals, scope, behavior, and acceptance through progressive discussion before coding. Use when the user asks to think through an idea, clarify requirements, confirm decisions step by step, or ask one question at a time; skip clear execution requests, routine implementation details, and code-review-only work.
---

# Clarify Development Request

Turn an ambiguous idea or development request into agreed goals, scope,
behavior, and testable acceptance through repository evidence and focused
conversation.

## Entry and boundaries

- **Requested discussion:** Enter when the user asks to explore an idea, align
  on requirements, or discuss behavior before coding. Present what is already
  clear briefly for correction instead of inventing filler questions.
- **Unresolved choices during work:** When a request has ambiguity that
  materially changes behavior, contracts, scope, or acceptance, check relevant
  repository facts first and ask directly about the remaining product decision.
- **Skip local mechanics:** Do not interrupt for private naming, file layout,
  internal refactoring, or other reversible implementation details that do not
  change observable behavior.
- **Never jump ahead to coding:** Respect "discuss first, implement after my
  confirmation" across turns—answering one question is not authorization to
  start coding.

## Ground in facts before asking

Read only the repository instructions, code, tests, or docs needed to separate
known facts from unresolved decisions (for greenfield ideas, start from the
intended outcome).

- Treat current code as evidence, not automatic authority for future behavior.
- Surface conflicts between code, docs, and user intent.
- Never ask the user for facts you can check in the repository; ask them to
  decide product and behavior tradeoffs those facts cannot settle.

## Run a progressive discussion

Default to **one main decision per turn** (group a few simple, independent
questions only when clearly easier to answer; honor explicit one-question-at-a-time
requests).

1. Pick the question that most affects downstream decisions—start with goals and
   scope when unclear, then behavior, boundaries, and acceptance.
2. Explain briefly what the answer changes. Offer a concrete recommendation and
   its basis when useful, without treating it as decided.
3. Incorporate the answer, revisit earlier conclusions only if affected, and
   move to the next material gap. Summarize progress at major transitions rather
   than repeating the full list every turn.

Use these lenses only where relevant (never as a rigid checklist): user/API
semantics, data and side effects, failure and recovery behavior, authorization
and privacy, compatibility, and concrete acceptance criteria. Discuss risks at
the behavioral level (e.g. whether retries may duplicate effects or what
survives failure); leave internal architecture for design unless needed to
verify feasibility.

## Close cleanly

Stop once decisions needed for the agreed scope are settled. Deliver a concise
summary in the conversation separating:

- **Agreed goals, scope, and non-goals**
- **Confirmed behavior, constraints, and testable acceptance criteria**
- **Unverified assumptions and open blockers** (never silently turn an
  unanswered question into a decision)

Only write a Markdown brief file if the user asks for one or agrees to save it;
use the path the user or repository specifies, and never modify `.gitignore` or
stage files unless asked. Return to coding only if implementation was explicitly
authorized; otherwise stop after delivering the summary.
