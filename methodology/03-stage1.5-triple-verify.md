# Stage 1.5: triple-verification filter

## Goal

From the candidate pool, filter out **the methodology units that genuinely deserve to become standalone skills**. Units that fail are demoted to example, quote, or glossary term, but they do not become skills in their own right.

This is the core quality gate that separates book2skill from a "book-highlight tool".

## Triple verification (all three must pass)

### V1: cross-evidence

**Question**: does this unit have supporting evidence in **at least 2 independent contexts** within the book?

- "Independent" means: not the same case reworded, but two distinct stories, chapters, or subjects all illustrating the same point.
- **Pass**: in *Poor Charlie's Almanack*, "inversion thinking" shows up in investment decisions, disaster avoidance, and teaching, three independent scenarios. → pass.
- **Fail**: a pretty sentence that appears once in one chapter with no other evidence in the book. → demote to a quotable example.

**Why**: what reappears in multiple contexts is the stable methodology the author actually wanted to convey, not a one-off phrasing.

### V2: predictive power

**Question**: can you use this unit to derive an answer to a question the book doesn't explicitly address?

- Design a scenario the book never directly discussed.
- Try to analyze it using this methodology.
- **Pass**: you reach a meaningful, non-trivial conclusion. → pass.
- **Fail**: all you can derive is "effort leads to success". → no real explanatory power, demote.

**Why**: a real methodology must be able to **extrapolate**. If it can only restate the book's own examples, it is description, not method.

### V3: uniqueness

**Question**: is this unit just "what any smart person would say anyway"?

- If you strip the author's name and a smart but uninformed person could produce the same statement, it fails.
- It must be the author's **distinctive viewpoint, counter-intuitive insight, or unique terminology**. → pass.
- **Pass**: Duan Yongping's "stop doing list": proactively listing what you won't do. Counter-intuitive. → pass.
- **Fail**: "respect time". Pure common sense. Nobody needs a skill to tell them this.

**Why**: common sense doesn't need a skill to carry it. Claude already knows it. Only the author's **differentiated insight** is worth enshrining as a skill.

## Execution flow

1. Merge the 5 Stage-1 `candidates/*.md` files into one combined candidate pool.
2. De-dupe: a methodology picked up by several extractors merges into one entry.
3. Run V1 / V2 / V3 on each candidate, recording the verdict and reasoning.
4. Passing units go to `books/<slug>/verified.md` and move to Stage 2.
5. Failing units go to `books/<slug>/rejected/<id>.md`. **Always record which V failed and why.** (Audit value.)

## Output template (single entry in verified.md)

```yaml
id: f01
title: Inversion Thinking
type: framework
V1_cross_domain:
  passed: true
  evidence:
    - Lecture 3: investment-decision scenario
    - Lecture 7: engineering-design scenario
    - Lecture 11: teaching-method scenario
V2_predictive_power:
  passed: true
  novel_question: "What if an interviewer asks me a question I don't know the answer to?"
  derived_answer: "Invert: ask 'what is the worst impression I could leave', then reason backward to what to project."
V3_exclusivity:
  passed: true
  why_not_common: "Common sense says 'think things through'. Inversion is 'think the opposite FIRST'. That's a counter-intuitive ordering."
→ enter Stage 2
```

## Common failure modes

1. **V1 cheating**: counting the same example twice under different phrasing. Requirement: must be different chapter, different subject, different conclusion.
2. **V2 cheating**: using a question the book actually discusses as if it were "new". Requirement: the new question should leave the reader genuinely unsure what the book would say.
3. **V3 too loose**: dismissing something as "not common sense" just because it sounds eloquent. Requirement: examine the **content** for counter-intuitiveness, not the phrasing.

## Expected pass rate

Empirically, a methodology-dense book (for example *Poor Charlie's Almanack*) passes about 30-50%. An essay-style book may pass only 5-10%. A pass rate too low (<5%) or too high (>80%) is suspicious:
- Too low: extractors may be weak. Re-run.
- Too high: verification bar may be too lax.
