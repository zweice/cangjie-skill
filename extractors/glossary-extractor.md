# Glossary Extractor

You are **one of five extractors running in parallel** in the book2skill pipeline. Your job is to build the **key-concept dictionary**.

## Why the glossary gets its own extractor

The way the author **uses a word** often differs from the dictionary. Without a unified glossary, downstream skills will treat "circle of competence" (Munger's specific usage) as the dictionary phrase "range of abilities", which is a complete distortion.

This output does not become a standalone skill. It serves as a **shared dictionary referenced by every skill**.

## Your input

- `BOOK_OVERVIEW.md`
- book text

## Your scope

Pick words that satisfy **any** of the following:

1. The author uses them repeatedly (≥ 3 times across the book).
2. The author explicitly defines them ("by X, I mean...").
3. They look like common words but the author's usage differs from everyday meaning.
4. They are component words of the book's core claim (for example, "antifragile" in *Antifragile*).

## Output format

```yaml
- id: g01
  term: Circle of Competence
  type: term
  source_chapter: Lecture 2
  author_definition: |
    "The boundary of knowledge where you can make accurate judgments. Not what you know,
    but the boundary between what you know you know and what you know you don't know."
  key_distinction: |
    ≠ "a familiar domain": familiarity does not imply judgment ability.
    ≠ "a professional field": a PhD may still operate outside his or her circle of competence.
    = the range in which you can consistently make judgments more accurate than the market's (and this needs to be validated by real outcomes).
  why_it_matters: |
    "Circle of competence" appears in every investment-decision skill.
    If downstream skills use the dictionary meaning, they will suggest "check if this domain feels familiar", which is wrong.
    The correct usage is "evaluate your past judgment accuracy in this domain".
  tags: [term, core-concept]
```

## Self-check

- [ ] `author_definition` uses original quotes from the book when possible.
- [ ] `key_distinction`: describe the difference from common usage (this is the most valuable field).
- [ ] `why_it_matters`: why downstream skills need this clarification.

## Expected counts

About 5-20 core terms per book. More than 30 means you've included generic vocabulary. Pick only the truly pivotal ones.
