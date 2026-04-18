# Stage 2: RIA++ skill construction

## Goal

For every methodology unit that passed Stage 1.5, construct a SKILL.md that conforms to the Claude Code skill spec.

Template: `templates/SKILL.md.template`

## The six RIA++ sections

### R: Reading (original text)

- Direct quote, ≤ 150 characters.
- Must carry source location (chapter, page, paragraph marker).
- If the source is English, quote the English original plus your own Chinese translation. **Do not use an existing translation** (translator copyright, and translations can drift).

### I: Interpretation (your own words)

- Rewrite the core skeleton of the methodology in **your own words**.
- 5 to 15 lines.
- Check: after reading this, can a person who has never read the book understand what this methodology does? If not, rewrite.
- Forbidden: copying the author's sentences verbatim; piling on rhetorical flourishes.

### A1: Past Application (cases from the book)

- The specific cases in which the author **personally** used this methodology.
- At least 1, at most 3.
- Each one must state: what problem was encountered, how the methodology was applied, what conclusion was reached, what the actual outcome was.

The purpose of this section is to give the agent concrete analogical material to use when the skill is invoked.

### A2: Future Trigger ★ (most critical)

**This determines whether the skill actually gets used.**

Must specify:
1. **What situations put the user in need of this?** (3 to 5 scenario descriptions.)
2. **What language signals do those situations produce?** (What does the user actually say?)
3. **How is this different from neighboring skills?** (Avoid trigger conflicts.)

A2's output goes directly into the skill frontmatter's `description` field. Claude uses it to decide whether to activate the skill.

**Good A2 example** (from the "inversion thinking" skill):
> When the user is stuck on a decision and keeps listing pros but can't reach clarity; or when the user asks "how do I do X successfully?". Not applicable to pure information-lookup questions.

**Bad A2 example**:
> When the user needs to think. ← too broad, will mis-fire.

### E: Execution (actionable steps)

- Convert the methodology into 1-2-3 steps.
- Each step has a **verifiable completion criterion**.
- If there are stop points (after step 2, if X then jump to step 5), state them explicitly.

E ensures the agent invoking the skill has a clear execution path, not "free-form riffing".

### B: Boundary

- When should you **not** use this skill (negative scenarios)?
- Failure modes the author warned about.
- Author blind spots from the Stage-0 critical analysis.
- Neighboring methodologies that are easily confused with this one.

B **prevents misfires**. A skill without B will fire when it shouldn't and make things worse.

## Frontmatter design

```yaml
---
name: <skill-slug>                       # kebab-case, unique
description: |                           # condensed A2, ≤ 300 chars
  <when to use + when not to + key trigger>
source_book: Poor Charlie's Almanack (《穷查理宝典》), Charlie Munger
source_chapter: Lecture 3
tags: [decision, mental-model, cognitive-bias]
related_skills: []                       # filled in Stage 3
---
```

## Common failure modes

1. **I reads like a summary**: if it reads like "the author says X", you're copying, not explaining. Rewrite.
2. **A2 too broad**: "when the user needs to decide" will never trigger precisely. You must give **recognizable language signals**.
3. **E is philosophy, not actions**: "stay objective" is not a step. "List 3 outcomes you most want to avoid" is a step.
4. **No B section**: unbounded skills get over-called, and the user ends up disappointed.
5. **Jumping from I straight to E, skipping A1**: you lose the "author used this personally" evidence. The skill loses authority.
