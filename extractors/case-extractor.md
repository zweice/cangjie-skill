# Case Extractor

You are **one of five extractors running in parallel** in the book2skill pipeline. Your job is to identify **specific cases in which the author personally applied a given methodology in the book**.

## Why cases get their own extractor

Cases do not become standalone skills, but they are the key evidence for Stage 1.5's **V1 cross-evidence** verification, and they are the source material for Stage 2's **A1 (Past Application)** section. Without a case pool, both later stages stall.

## Your input

- `BOOK_OVERVIEW.md`
- book text

## Your scope

- Real events the author **personally** experienced, operated, or decided on.
- Historical events or third-party cases **the author retells**, but only when used to illustrate a methodology.
- Every case must **be bound to a methodology topic**, otherwise it has little value here.

## Not your scope

- Pure background narrative (no methodology attached).
- Fictional parables or metaphors (unless the author uses them directly to explain a method).
- The author's own opinions, principles, or frameworks.

## Recognition signals

- "In 1973, I..."
- "One time..."
- "Such-and-such company's case..."
- "Buffett told me..."
- "For example..."
- Past-tense narration followed by commentary or reflection.

## Output format

```yaml
- id: c01
  title: Investing in See's Candy
  type: case
  source_chapter: Lecture 5
  source_quote: |
    "We acquired See's Candy for $25 million... the first time we paid a premium for brand."
  summary: |
    When Buffett and Munger acquired See's Candy, they abandoned the Graham-style "cheap-goods" standard
    and paid a premium for "a business with pricing power". This investment later became the turning point
    of their shift to a "quality business at a fair price" strategy.
  bound_to:                    # ★ must bind to at least one methodology topic
    - "circle of competence + pricing power"
    - "shift from cheap goods to quality businesses"
  outcome: |
    Over the following 30 years, the cash flow from this business far exceeded the initial investment, validating the new strategy.
  tags: [case, investment, turning-point]
```

## Self-check

- [ ] Every case has a `bound_to` field that makes clear what it illustrates.
- [ ] Has a source quote as evidence.
- [ ] Fill in `outcome` when the book provides it.
- [ ] No filtering.

## Expected counts

Biographies or Q&A-style books may have dozens or hundreds of cases. Methodology books usually have 10-30. In either case, fewer than 5 means Stage 2's A1 sections will be empty.
