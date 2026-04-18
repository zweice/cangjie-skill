# Stage 1: 5 sub-agents extract in parallel

## Goal

Rather than reading once from a single angle, **scan the whole book from 5 different angles simultaneously** to maximize candidate-unit coverage.

## Why parallel

- **Coverage**: a single angle misses things. What the framework extractor can't find, the counter-example extractor will.
- **Speed**: Claude Code's Agent tool supports parallelism. Not using it would be a waste.
- **Independence**: each extractor judges independently, avoiding cross-contamination. Triple verification only works this way, since V1 (cross-evidence) requires "independent appearances".

## 5 sub-agents

Each sub-agent receives:
- `BOOK_OVERVIEW.md` (Stage 0 output, for global context)
- the book text (or text path)
- its extractor prompt (`extractors/<type>-extractor.md`)

Dispatch **all 5 in a single Agent-tool call**, not serially.

| # | extractor | looks for | output file |
|---|---|---|---|
| 1 | framework-extractor | thinking models, decision frameworks, reasoning methods | `candidates/frameworks.md` |
| 2 | principle-extractor | principles, checklists, rules, assertions | `candidates/principles.md` |
| 3 | case-extractor | cases the author personally uses in the book | `candidates/cases.md` |
| 4 | counter-example-extractor | failures, counter-examples, pitfalls the author warns against | `candidates/counter-examples.md` |
| 5 | glossary-extractor | key concept dictionary | `candidates/glossary.md` |

## Minimum fields per candidate unit

No matter which extractor produced it, every candidate must contain:

```yaml
id: f01                           # type prefix + serial number
title: Inversion Thinking         # short title
type: framework                   # framework / principle / case / counter-example / term
source_chapter: Lecture 3         # location in the book
source_quote: |                   # original quote, ≤150 chars
  "Invert, always invert..."
summary: |                        # in your own words, 5-10 lines
  ...
tags: [decision, mental-model]    # for later linking
```

## Self-check before submitting

Each extractor, before handing in a candidate, asks:
1. Does this unit have **clear grounding in the book**? (Not something I imagined.)
2. Does it belong to **my extractor's scope**? (Don't cross lanes.)
3. Has another extractor already picked it up? (Duplicates are fine. Stage 1.5 merges them.)

## Not in scope for this stage

- **No filtering**: err on the side of keeping. Stage 1.5's triple verification will cut.
- **No SKILL.md writing**: candidates only.
- **No cross-unit linking**: that's Stage 3.
