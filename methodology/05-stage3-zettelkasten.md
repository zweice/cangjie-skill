# Stage 3: Zettelkasten linking + INDEX

## Goal

Make the relationships between atomic skills explicit, forming a navigable network rather than a pile of isolated files.

## Three kinds of relationship

1. **depends-on**: using A requires understanding B first.
   - Example: "checklist decision" depends on "multi-mental-models" (because the checklist items come from the mental models).

2. **contrasts-with**: A and B are two options; choose based on context.
   - Example: "forward reasoning" contrasts with "inversion thinking".

3. **composes-with**: A and B are frequently used together.
   - Example: "circle-of-competence assessment" composes with "margin of safety".

## Execution steps

1. List every skill produced in Stage 2.
2. Scan them pairwise and identify whether any of the three relationships applies.
3. Fill in each skill's frontmatter `related_skills` field:
   ```yaml
   related_skills:
     - slug: multi-mental-models
       relation: depends-on
     - slug: forward-reasoning
       relation: contrasts-with
   ```
4. Append a "related skills" section at the end of each SKILL.md, using natural language to describe the relationship.
5. Generate `books/<slug>/INDEX.md` from `templates/INDEX.md.template`.

## INDEX.md must include

- Book basics (author, year, one-sentence gist)
- The full skill list, grouped by theme
- A reference graph (mermaid flowchart or graph)
- A suggested learning order (derived from the dependency relationships)

## Restraint principle

**Do not fabricate relationships.** If two skills have no genuine depends-on, contrasts-with, or composes-with relationship, don't write one. Sparse is better than fake.

Rule of thumb: a book that yielded 10 skills should have roughly 8-15 relationship edges. Fewer than 5 means the skills are too independent (probably the wrong units were selected). More than 25 means you're forcing links.
