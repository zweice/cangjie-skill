---
name: book2skill
description: Distill a book into a coherent set of executable skills. Use when the user asks to turn a book into skills, distill a book's methodology into reusable patterns, or extract frameworks, principles, and decision models from source text for agent reuse. NOT for simple summarization, book reviews, or role-playing as the author (that is nuwa-skill's job).
---

# book2skill: the meta-skill that distills a book into a set of executable skills

## Mission

Take the methodology embedded in a book and break it down into a set of **atomic, agent-callable** skills that readers can actually use in practice.

**Scope**:
- ✅ In scope: methodology, decision frameworks, checklists, principles, concept systems
- ❌ Out of scope: book summaries, book reviews, author role-play (use nuwa-skill for those)

## Core methodology: RIA-TV++

A six-stage pipeline with parallel extraction, triple verification, darwin-compatible testing, and a Claude-upload packaging step. See `methodology/00-overview.md` for details.

```
Stage 0:   Adler whole-book comprehension  -> BOOK_OVERVIEW.md
Stage 1:   5 parallel extraction agents    -> candidate methodology pool
Stage 1.5: triple-verification filter      -> units that pass
Stage 2:   RIA++ skill construction        -> SKILL.md per skill
Stage 3:   Zettelkasten linking            -> INDEX.md
Stage 4:   Pressure testing (darwin-compat)-> test-prompts.json + re-do failures
Stage 5:   Package for Claude upload       -> dispatcher SKILL.md + dist/*.zip
```

## When to invoke this skill

When the user says things like:
- "Help me distill Poor Charlie's Almanack"
- "Turn the Selected Works of Mao Zedong (毛选) into skills"
- "distill this book into skills: <path>"
- "I want to turn this book's methodology into usable skills"

## Input requirements

Before starting, you **must** confirm with the user:
1. **Source text**: PDF, EPUB, or TXT file path, or accessible plain text. **Do not** distill a book "from memory" without the actual text. Stop and ask the user for it.
2. **Title + author + publication year**: used for directory naming and the audit trail.
3. **Pilot run?**: if this is the user's first time with book2skill, recommend distilling one book to validate the pipeline before going batch.

## Output structure

```
books/<book-slug>/
├── BOOK_OVERVIEW.md           # Stage 0 output: gist, skeleton, terms, critique
├── INDEX.md                   # Stage 3 output: skill overview + reference graph
├── candidates/                # Stage 1 output: raw candidate pool (audit)
├── rejected/                  # Stage 1.5 rejected units + reasons (audit)
├── <skill-slug-1>/
│   ├── SKILL.md
│   └── test-prompts.json      # darwin-skill compatible format
├── <skill-slug-2>/
│   └── ...
```

## Execution flow (strict order)

### Stage 0: whole-book comprehension

1. Read the book text provided by the user. Chunk large files.
2. Execute the four Adler steps (structural, interpretive, critical, applicative) from `methodology/01-stage0-adler.md`.
3. Fill in `templates/BOOK_OVERVIEW.md.template` and write it to `books/<slug>/BOOK_OVERVIEW.md`.
4. Show the output to the user for confirmation: "Did I get the skeleton right? Anything you want me to emphasize?" Wait for confirmation before moving to stage 1.

### Stage 1: 5 parallel sub-agents extract

**Parallel** spawn of 5 Task sub-agents (via the Agent tool, dispatched in a single call):

| sub-agent | prompt read | output |
|---|---|---|
| Framework extractor | `extractors/framework-extractor.md` | decision frameworks, thinking models |
| Principle extractor | `extractors/principle-extractor.md` | principles, checklists, rules |
| Case extractor | `extractors/case-extractor.md` | cases the author personally used in the book |
| Counter-example extractor | `extractors/counter-example-extractor.md` | failure patterns the book warns against |
| Glossary extractor | `extractors/glossary-extractor.md` | key concept dictionary |

Each sub-agent reads the book independently, extracts independently, and writes to `books/<slug>/candidates/<type>.md`.

### Stage 1.5: triple-verification filter

Following `methodology/03-stage1.5-triple-verify.md`, run each candidate unit through:

- **V1 Cross-evidence**: at least 2 independent passages in the book support it?
- **V2 Predictive power**: can you use it to answer a new question the book doesn't explicitly address?
- **V3 Uniqueness**: is this beyond what any smart person would already say?

Passing units move to stage 2. Failing units go to `books/<slug>/rejected/` with a reason. Keep the audit trail, and let the user recover items later if needed.

### Stage 2: RIA++ skill construction

For each passing unit, fill in `templates/SKILL.md.template`:

- **R (Reading)**: original quote, ≤150 chars per passage
- **I (Interpretation)**: rewrite the methodology skeleton in your own words (avoid copying the translation verbatim)
- **A1 (Past Application)**: cases the author used in the book
- **A2 (Future Trigger)** ★: what situation will the user be in when they need this. Goes into the skill's `description` field.
- **E (Execution)**: 1-2-3 executable steps
- **B (Boundary)**: when it doesn't apply, and author blind spots from the stage-0 critique

Details in `methodology/04-stage2-ria-plus.md`.

### Stage 3: Zettelkasten linking

Per `methodology/05-stage3-zettelkasten.md`:
1. Find reference relationships between skills (A depends on B, A contrasts with B, A composes with B).
2. Append a "related skills" section to each SKILL.md.
3. Generate `INDEX.md` from `templates/INDEX.md.template` (includes a mermaid reference graph).

### Stage 4: pressure testing (darwin-compatible)

For each skill, per `methodology/06-stage4-pressure-test.md`:
1. Design 5 to 10 test prompts and write them to `test-prompts.json` using `templates/test-prompts.json.template`.
2. Include at least 3 categories: **should invoke**, **should not invoke (decoy)**, **ambiguous edge case**.
3. Run locally. **Failures go back to redo stage 2.** No "surface patches."
4. Once all pass, proceed to Stage 5.

### Stage 5: package for Claude upload

Per `methodology/07-stage5-package-for-claude.md`:
1. Pick a strategy: **per-skill zips** (reader installs skills individually) or **dispatcher pack** (one zip for the whole book, uses progressive disclosure).
2. For the dispatcher pack, write a single root `SKILL.md` from `templates/DISPATCHER_SKILL.md.template` and rename each Stage-2 sub-skill from `<slug>/SKILL.md` to `skills/<slug>.md`.
3. Build zips with `templates/pack.py.template` (forward-slash paths, LF line endings, validated YAML frontmatter — all three match Claude's known validation rules).
4. Run the built-in sanity checks before shipping: exactly one `SKILL.md`, exactly one top-level folder, parseable frontmatter with no unquoted `: ` traps.
5. Tell the user: "Upload `dist/<book-slug>.zip` to Claude, or feed `test-prompts.json` into darwin-skill for automatic evolution."

## Quality red lines (violation blocks output)

1. Every skill must pass **all** three verifications.
2. Every skill must have complete R, I, A1, A2, E, and B sections.
3. Original quotes capped at 150 chars per passage.
4. Every skill must ship with `test-prompts.json` including decoy tests (scenarios where it should NOT invoke).
5. The `description` field must specify trigger conditions clearly, not just "a skill about X".

## Ecosystem position vs. nuwa-skill and darwin-skill

- **nuwa-skill**: distills people (thinking styles, expression DNA)
- **book2skill** (this skill): distills books (methodology, frameworks, principles)
- **darwin-skill**: evolves any skill

The three interlock: `test-prompts.json` output by this skill strictly follows darwin-skill's format, so the produced skills can feed directly into darwin for automatic evolution.

## Conventions

- **Always pilot with 1 book first** unless the user explicitly says "batch".
- **Report progress between stages.** Do not run silently and dump the result at the end.
- **Never distill from memory.** Stop and ask if no text is available.
- **Preserve the audit trail.** Keep candidates/ and rejected/.
