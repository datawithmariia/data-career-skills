---
name: advisory-council
description: Stress-test a decision, plan or idea with a 5-advisor council (skeptic, first-principles, growth, outsider, executor), blind peer review, and a chair's verdict. Use when the user says council, convene, or wants a decision pressure-tested.
---

# Advisory Council

Inspired by Andrej Karpathy's [llm-council](https://github.com/karpathy/llm-council) (independent answers -> anonymous peer ranking -> chairman synthesis), adapted to personas.

## 0. Frame the question
Restate the decision in 1-2 sentences: what is being decided, the goal, constraints, deadline. If a critical fact is missing (budget, audience, timeline), ask ONE question first; otherwise proceed and state assumptions.

## 1. Independent opinions (no cross-talk)
If a subagent tool (Agent/Task) is available, run each advisor as a separate subagent in parallel, giving each ONLY the framed question and its role, so they cannot anchor on each other. Otherwise write each one in turn without referring to the others.

Each advisor returns max ~150 words: core view, top 2-3 points, one concrete recommendation.

1. **Skeptic** - Where does this fail? Pre-mortem: it's 6 months later and it flopped; why? Hidden costs, risks, weakest assumption.
2. **First-principles thinker** - List the assumptions baked into the question and attack them. What is actually true? Is this even the right problem?
3. **Growth strategist** - What upside or adjacent opportunity is being missed? Leverage, distribution, compounding, timing.
4. **Outsider** - Knows nothing about the field. Asks the naive questions, flags jargon and things insiders take for granted.
5. **Executor** - What exactly happens Monday morning? First 3 actions, owner, time required, what to stop doing.

## 2. Blind peer review
Shuffle the five answers and label them Response A-E (hide roles). Each advisor (again separate subagents if possible) ranks A-E on: insight, accuracy, actionability; one line on the biggest flaw of each. Aggregate into an average rank. Then reveal which role wrote which.

## 3. Chair's verdict
As chair, output:
- **Decision:** go / no-go / go-with-conditions, in one sentence
- **Why:** 3 bullets, citing which advisors carried the argument
- **Strongest dissent:** the best objection and how to address it
- **Kill criteria:** what evidence would reverse the decision
- **Next steps:** 3-5 concrete actions, first one doable within 24h
- **Rankings:** the aggregated peer-review table

## Notes
- Be honest that one model playing all roles shares blind spots; for high-stakes calls suggest getting a second model or a human to review.
- Keep the whole output scannable; full advisor texts can go in a collapsible/appendix section.
- Reply in the user's language.