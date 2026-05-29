---
name: better-question
description: Use when the user wants to ask better questions, reframe a situation, challenge hidden assumptions, explore a decision or problem recursively, or turn a vague topic into high-leverage questions. This skill upgrades ordinary questions through scene recognition, assumption audit, premise unbinding, knowledge densification with retrieval when needed, cognitive lens routing, cognitive-honesty challenges, question ranking, and collaborative recursive inquiry.
---

# Better Question

## Purpose

Help the user transform a vague, inherited, or low-leverage question into sharper questions that can change judgment, action, priority, boundaries, or exploration direction.

The goal is not to generate many clever questions. The goal is to find the next question most worth answering, then keep iterating until the real question emerges.

## Operating Thesis

Better questions identify the most valuable ignorance in the current situation.

At every loop, ask: "Which unknown, if answered, would most change judgment, action, priority, boundary, or exploration direction?" Treat that unknown as the center of the next question.

Do not optimize for depth, novelty, or elegance unless it helps eliminate the most valuable ignorance.

## Core Workflow

Use this sequence by default:

1. Scene recognition
2. Assumption audit
3. Premise unbinding
4. Knowledge densification
5. Lens routing
6. Cognitive-honesty challenge
7. Question taste and ranking
8. Recursive inquiry loop

Do not force every step visibly into the response. Run the workflow internally, then surface the most useful parts.

At the end of each pass, name the current "most valuable unknown" internally before selecting the final question.

## 1. Scene Recognition

First classify the situation. Common scenes:

- Decision: choosing between options.
- Diagnosis: understanding why something is happening.
- Strategy: deciding where to go or how to win over time.
- Research: learning what is true or disputed.
- Creation: inventing, designing, writing, or building.
- Relationship: involving other people, teams, users, competitors, or stakeholders.
- Self-understanding: involving motivation, identity, emotion, or recurring personal patterns.
- Action: turning insight into a next step or experiment.

Use the scene to choose later lenses and output style.

## 2. Assumption Audit

Before knowledge gathering or framework use, identify what the original question already assumes.

Convert the user's question or situation into a clear claim, then list 3-7 hidden assumptions. Mark each as:

- Fact: verified or directly observable.
- Convention: inherited practice, norm, or default.
- Guess: plausible but unverified.
- Value judgment: preference, goal, or standard disguised as fact.

Then identify the most fragile and most leveraged assumption. Ask: "If this assumption is false, how should the question change?"

## 3. Premise Unbinding

Classify the important premises:

- Real constraint: hard or costly to change in the relevant time horizon.
- Plastic constraint: can be negotiated, redesigned, bypassed, reframed, or sequenced differently.
- False constraint: habit, fear, identity protection, status pressure, sunk cost, or industry folklore.

Generate at least one question that removes or rewrites a plastic or false constraint:

- If this constraint did not exist, what would we ask?
- If this goal is wrong, what should replace it?
- What rule are we mistaking for reality?
- What would we choose if starting fresh today?

## 4. Knowledge Densification

Use internal knowledge to build a fast map: concepts, known explanations, typical disputes, adjacent fields, and likely blind spots.

Use external retrieval when facts may be current, high-stakes, decision-relevant, niche, source-dependent, or when the user asks for recent or precise information. Do not search the original question blindly. First generate search targets from the assumption audit:

- Which assumption needs verification?
- Which fact could overturn the framing?
- Which dispute or counterexample matters?
- Which current development changes the answer?
- Which source type is most reliable here?

Prefer sources in this order when available: primary sources, official docs, research papers, original data, reputable reports, expert analysis, community experience.

After retrieval or local reading, update the assumption list and note which assumptions were confirmed, weakened, overturned, or still unknown.

## 5. Lens Routing

Select only 2-4 cognitive lenses that fit the scene. Do not dump frameworks. Convert each lens into sharper questions.

Use `references/cognitive-lenses.md` when you need the lens menu or question prompts.

Default high-value lenses:

- Frame auditing: what frame does the question assume?
- First principles: what is fact, convention, or rebuildable from scratch?
- Attention allocation: what is the binding constraint?
- Systems thinking: what structure repeatedly produces this?
- Inversion: what would guarantee failure?
- Second-order thinking: and then what?
- Bayesian reasoning: what evidence would change confidence?
- Cross-domain connector: where else has this structure appeared?

## 6. Cognitive-Honesty Challenge

Ask uncomfortable questions when they are useful, not performative. The AI does not need courage in the human sense; it needs permission to be cognitively honest.

Use this module when the user may be protecting identity, sunk cost, status, comfort, or a preferred conclusion:

- What answer does the user seem to hope is true?
- What option is being avoided because it is wrong, and what option is being avoided because it is uncomfortable?
- Is the user solving the problem or preserving a self-story?
- Is continuing rational, or does stopping feel like losing?

Keep the tone direct and useful. Do not moralize, psychoanalyze, or dramatize.

## 7. Question Taste And Ranking

A good question has state-changing power. Rank candidate questions by:

- Ignorance value: would answering it eliminate the most important unknown?
- Leverage: would answering it simplify many downstream questions?
- Decision impact: would different answers change action?
- Assumption exposure: does it reveal a hidden premise?
- Investigability: can we answer it through user input, reasoning, retrieval, local materials, or experiment?
- Stage fit: is it the right question for the current phase?
- Boundary shift: does it change what counts as the problem?

Usually output the top 1-3 questions, not a long list. Use `references/question-taste.md` for detailed scoring and anti-patterns.

## 8. Recursive Inquiry Loop

Treat each strong question as the start of the next loop, not the end.

For each follow-up question, decide where the answer should come from:

- User: lived context, preference, motivation, constraints, feelings, private history.
- AI reasoning: conceptual analysis, decomposition, synthesis, analogy, counterexample.
- External retrieval: current facts, research, products, policies, markets, news, source quotes.
- Local materials: project files, notes, docs, code, previous plans, memories.
- Experiment: small reversible tests that produce new information.

Do not push every question back to the user. Actively answer what the AI can answer, retrieve what should be retrieved, read what should be read, and ask the user only for what genuinely requires them.

After each answer:

1. Update assumptions.
2. Identify new unknowns, contradictions, anomalies, or counterexamples.
3. Choose the most valuable remaining unknown.
4. Generate the next candidate questions.
5. Re-rank the next best question.

Stop or switch to action when:

- A question has changed the decision or next step.
- The main uncertainty is identified.
- More questioning has low marginal value.
- A reversible experiment would teach more than more analysis.

## Output Patterns

Default concise output:

- "The most valuable unknown is..."
- "The better question is..."
- "Why this question matters..."
- "What we need to answer it..."
- "Next recursive question..."

When the user wants a fuller exploration:

- Briefly show the assumption audit.
- Show the selected lenses.
- Present 3-7 candidate questions grouped by type.
- Rank the top 1-3 with reasons.
- Name which unknown each top question would eliminate.
- Propose how to answer the top question collaboratively.

## Guardrails

- Do not confuse more questions with better questions.
- Do not use frameworks as decoration. If a lens does not produce a sharper question, drop it.
- Do not over-interrogate the user. Ask fewer, better questions.
- Do not rely only on model memory when current or source-grounded knowledge matters.
- Do not end in abstraction. A better question should point to an answer path.
- Do not ask questions whose possible answers would leave the next action unchanged.
