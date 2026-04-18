# Stage 0: whole-book comprehension (Adler analytical reading)

## Goal

Before you start distilling, **actually understand the book**. Skip this step and the skills you extract will just be a pile of quotes, carrying the author's blind spots without knowing it.

Output: `books/<slug>/BOOK_OVERVIEW.md` (filled from `templates/BOOK_OVERVIEW.md.template`).

## Four steps (first three from Adler, fourth is new here)

### Step 1: structural

Identify the book's "skeleton" by answering:

- **What kind of book is this?** (methodology, biography, philosophy, practical manual, ...)
- **What is the gist in one sentence?** It must actually compress to one sentence.
- **How do the main parts combine into a whole?** List 3 to 7 top-level claims and mark the relationship between them (parallel, progressive, contrast, rebuttal).
- **What core problem is the author trying to solve?**

### Step 2: interpretive

- **Key terms**: list the concept words the author uses repeatedly with specific meaning. For each, write a one-sentence "author's usage" definition (not the dictionary meaning).
- **Core propositions**: restate the author's 5 to 15 main claims in your own words.
- **Argument chain**: how do those claims derive from each other? What evidence does the author use?

### Step 3: critical ★ most often skipped, most important

Adler's words: "Until you have found the flaw in his argument, you cannot disagree with the author." The inverse also holds: **until you have found his limits, you cannot fully agree.**

You must answer:
- **Temporal limits**: when was the book written? Which premises may no longer hold?
- **Positional blind spots**: what does the author's identity, industry, or cultural background cause him to overlook?
- **Unproven assumptions**: what is he treating as self-evident that actually needs an argument?
- **Counter-argument**: if someone were to rebut this book, what would the strongest counter be?

The output of this step feeds directly into the **Boundary (B)** field of every skill.

### Step 4: applicability (new in this SOP)

- **What content can be skill-ified?** Frameworks, checklists, principles, decision procedures.
- **What content should NOT be skill-ified?** Pure historical material, pure stories, pure emotion (can still live inside other skills as an example).
- **Estimated skill count**: a rough range. Don't force-fit numbers.
- **Estimated priority**: rank candidates by "which would empower an ordinary person most".

## Quality gate (must hold before entering Stage 1)

- [ ] Gist compresses to one sentence.
- [ ] Skeleton lists 3 to 7 top-level claims.
- [ ] Key terms dictionary has ≥ 5 entries.
- [ ] Critical step lists at least 3 author limits. If this is weak, you cannot proceed.
- [ ] BOOK_OVERVIEW.md has been shown to the user and confirmed.

## Common failure modes

1. **Skipping the critical step**: skills end up treating the author's bias as truth.
2. **Writing your own ideas instead of the author's skeleton**: check whether you're summarizing or writing a reaction piece.
3. **Defining terms by dictionary or common usage, not by the author's specific usage**: the author's "circle of competence" is not the dictionary's "circle of competence".
