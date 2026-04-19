# RIA-TV++ methodology overview

This document explains the design of the SOP used by book2skill. It covers "why we do it this way." For the concrete execution steps, read `SKILL.md` and `methodology/01-*` through `07-*`.

## Naming

**RIA-TV++** =
- **RIA**: Zhao Zhou's (赵周) bookmark method from *That's Enough Reading* (《这样读书就够了》). Reading / Interpretation / Appropriation.
- **TV**: Triple Verification, borrowed from nuwa-skill.
- **++**: agent-execution extensions. E (Execution, actionable steps) and B (Boundary).

## Intellectual sources

| Source | What we took |
|---|---|
| Mortimer Adler, *How to Read a Book* | Stage 0: three levels of analytical reading (structural, interpretive, critical) |
| Zhao Zhou's RIA bookmark method | Stage 2: the R-I-A1-A2 skeleton, especially A2 as trigger |
| Niklas Luhmann's Zettelkasten | atomization, linking, rewriting in your own words |
| Tiago Forte's Progressive Summarization | Stage 4's "verifiable compression chain" idea |
| nuwa-skill | Stage 1 parallel extractors and Stage 1.5 triple verification |
| darwin-skill | Stage 4 test-prompts.json format and evolvability |

## Root insight

**Existing reading methodologies distill for human readers, not for agent executors.**

| Dimension | For humans | For agents (book2skill's target) |
|---|---|---|
| Key fields | stories, pithy quotes, emotional hooks | triggers, executable steps, stop criteria |
| Failure mode | read and forget | inaccurate triggers, so skill never fires or fires wrongly |
| Success criterion | reader "gets something out of it" | a real problem gets solved |

All the extensions in RIA-TV++ (TV, E, B, test-prompts) exist to handle the new problems that come from this target shift.

## Pipeline

```
          ┌───────────────────────┐
          │ Stage 0: whole-book   │  Adler's 4 steps
          └───────────┬───────────┘
                      │ BOOK_OVERVIEW.md
                      ▼
          ┌───────────────────────┐
          │ Stage 1: parallel     │  5 sub-agents run at once
          │         extraction    │
          └───────────┬───────────┘
                      │ candidates/
                      ▼
          ┌───────────────────────┐
          │ Stage 1.5: triple     │  V1 cross-evidence
          │         verification  │  V2 predictive power
          │                       │  V3 uniqueness
          └───────────┬───────────┘
                      │ passing units + rejected/
                      ▼
          ┌───────────────────────┐
          │ Stage 2: RIA++ build  │  R / I / A1 / A2 / E / B
          └───────────┬───────────┘
                      │ SKILL.md per skill
                      ▼
          ┌───────────────────────┐
          │ Stage 3: linking      │  Zettelkasten + INDEX.md
          └───────────┬───────────┘
                      │
                      ▼
          ┌───────────────────────┐
          │ Stage 4: pressure     │  test-prompts.json,
          │         test          │  run locally, re-do failures
          └───────────┬───────────┘
                      │
                      ▼
          ┌───────────────────────┐
          │ Stage 5: package for  │  dispatcher SKILL.md + zip
          │         Claude upload │  per-skill or whole-pack
          └───────────────────────┘
                      │
                      ▼
          feed into darwin-skill for automatic evolution
```

## Invariants (must hold across any iteration)

1. **Atomicity**: one skill does one methodology unit. No "big-and-all".
2. **Traceability**: every skill must have a source quote pointing to book chapter.
3. **Verifiability**: every skill must pass triple verification and pressure testing.
4. **Evolvability**: every skill must ship with a darwin-compatible `test-prompts.json`.
5. **User participation**: after Stage 0, the user must confirm the skeleton before continuing.
