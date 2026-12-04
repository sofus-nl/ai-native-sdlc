---
name: push-some-more
description: Challenge the most recent deliverable with one question, "Is this the best you can do? Why? Why not? What have you researched?", answer it with evidence, and close the gaps it finds. Use when the user types push-some-more or asks to push harder on the last answer, plan, or change.
disable-model-invocation: true
---

# Push some more

Ask of the most recent deliverable in this conversation (answer, plan, diff, or document):

**Is this the best you can do? Why? Why not? What have you researched?**

## Answer it

1. **What have you researched?** List each source actually consulted for this deliverable: files read, commands run, docs or web pages fetched, tests executed. Name what was assumed or answered from memory. A source not consulted this session is not research.
2. **Why not?** Name the concrete weaknesses: unchecked claims, skipped edge cases, unread code, options not compared, stale facts, requirements dropped. Each one says what would prove or fix it.
3. **Why?** For the parts that hold, give the evidence that they hold, not confidence.
4. **Is this the best?** Answer yes or no in one line.

## Then push

- If the answer is no, close the gaps now: do the missing research, run the missing checks, fix what they show, and deliver the improved version. Stay inside the original request; do not add scope.
- If a gap needs a decision or access only the user has, say so and ask.
- If the answer is yes, say why and stop. Do not invent work to look thorough.

End with what changed and what is still unverified.
