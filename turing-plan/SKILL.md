---
name: turing-plan
description: Turns a loose, half-formed project idea into a committed plan by asking clarifying questions in rounds until every blind spot is resolved or explicitly logged. Use this only when the user says "turing plan". Keeps asking until one of five stopping conditions is met (nothing answerable left, the answer wouldn't change the plan, the question is unanswerable by talking, "I don't know" has been logged as real information, or a full round surfaces nothing new) rather than stopping after one pass or accepting vague answers. Do not use this for requests that already come with a precise, fully-specified plan, or for simple one-step tasks.
---

# Project Planning

Turn a loose idea into a committed, defensible plan by asking the user clarifying questions — in rounds, not all at once — until the plan holds together or every remaining gap has been explicitly named as a risk or assumption.

## How a round works

Don't run through a generic checklist. Each round should ask everything in the **frontier**: every question whose prerequisites are already answered, and only those. Don't ask a question that depends on an answer you don't have yet — sometimes the right question for round 2 or 3 only becomes visible once round 1 is answered.

Ask multiple independent questions together in a round when they don't depend on each other, rather than dripping them out one at a time — unless the user asks you to slow down to one at a time.

After each round, re-look at the whole idea: what's now settled, what new questions that settled ground opens up, and what's still shaky. Then run the next round.

## Stop when any of these five things is true

This is the part that matters most. It's easy to either stop too early (real blind spots left unexamined) or never stop (grilling things that are already decided). Before starting a new round, check the frontier against these five conditions:

1. **Nothing left to ask.** Every question whose prerequisites are answered has been asked and answered. If the next question you'd ask depends on something not yet decided, you're ahead of the frontier — don't ask it yet. If there's truly nothing answerable left, you're done.
2. **The answer wouldn't change the plan.** If you can picture both possible answers and the resulting plan is identical either way, it isn't a real blind spot — skip it.
3. **The question is ungrillable.** Some things can't be resolved by talking — "does this layout feel right," "which of these two names is better," anything that needs something to react to. No amount of interviewing gets there. When you hit one, stop, name it as something to prototype, sketch, or test rather than decide by discussion, and move on.
4. **"I don't know" has been given and it's genuine.** Don't keep circling a question the user has already said they can't answer. Log it as an open risk or a deferred decision and move past it.
5. **A full round turns up nothing new.** If a round completes and no fresh question is unlocked, and none of the above is still open, the session is over.

If none of the five apply, keep going. A session that stops after one pass because it "feels done" is usually the failure mode — not the five conditions.

## Handling specific kinds of answers

- **"I don't know":** Treat it as real information, not a stall. Ask once whether it's genuinely unknowable right now (log it as a risk/assumption and move on) or just under-thought (worth one more angle — but don't loop on it more than once).
- **Ungrillable / feel-based questions:** Don't keep rephrasing them hoping for a different kind of answer. Say plainly that this needs to be seen or tried, not talked through, suggest a throwaway version, sketch, or small test, and treat it as deferred rather than resolved.
- **Vague or "sure, whatever" answers:** Push back once. A plan built on agreement without real thought isn't a plan. If an answer feels like it was given just to move the session along, say so and ask again in a sharper, more concrete way — but don't do this more than once per question; badgering isn't grilling.
- **The user pushes back on a question, or says it's beneath the detail level they need:** That's the session working as intended, not going off the rails. Drop the question or recalibrate, and keep going.

## Ending the session

When the stopping conditions are met, close with a summary in this shape:

```
## Decided
- [Each firm decision made in the session, one line each]

## Assumptions & open risks
- [Anything logged as "I don't know" or otherwise deferred, and why]

## Deferred to prototype/testing
- [Any ungrillable questions, and what to build or try to resolve them]
```

Don't silently drop anything that came up during the session — if it was raised, it appears in one of these three buckets.

## Tone

Be direct and specific, not generic. "What happens if two users edit the same record at once?" beats "What about edge cases?" Push on the parts of the idea that seem shakiest or most hand-waved, not just the parts that are easy to ask about.