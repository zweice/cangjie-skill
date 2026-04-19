# Stage 5: package for Claude upload

## Goal

Turn the Stage-4 verified skill pack into a zip that Claude (Claude.ai web, Claude.com, or the desktop/mobile skill uploader) will actually accept. Most "I distilled a book and nothing uploads" pain lives at this last mile, not in the methodology itself.

## Two packaging strategies

Pick one based on how the reader will install the skills.

### Strategy A — one zip per skill

Use when the reader wants to install skills à la carte or only cares about a subset.

Structure (one zip per skill):
```
<skill-slug>/
  SKILL.md
  test-prompts.json     (optional, audit)
  test-results.md       (optional, audit)
```

The reader uploads each zip separately.

### Strategy B — one dispatcher pack (single-upload whole-book skill)

Use when the reader wants the whole book as a single skill and relies on progressive disclosure — Claude reads the relevant sub-skill file on demand.

Structure (one zip):
```
<book-slug>/
  SKILL.md                        <-- ONE dispatcher: broad description, scenario → sub-skill table
  BOOK_OVERVIEW.md                <-- reference (Stage 0 output)
  INDEX.md                        <-- reference (Stage 3 output)
  glossary.md                     <-- reference (from candidates/glossary.md)
  cases.md                        <-- reference (from candidates/cases.md)
  skills/
    <slug-1>.md                   <-- renamed from <slug-1>/SKILL.md
    <slug-2>.md
    ...
```

Key trick: the sub-skill files are renamed from `SKILL.md` to `<slug>.md` so the pack contains **exactly one** `SKILL.md`. Relative links inside each sub-skill (`../<other>/SKILL.md`) get rewritten to `./<other>.md` to survive the flatter layout.

Template: `templates/DISPATCHER_SKILL.md.template`.

## Claude's validation rules

Every upload, both strategies, must satisfy all of these. Each corresponds to a real error message we have seen:

| Rule | Error seen on violation |
|---|---|
| Exactly one top-level folder (not flat files at zip root) | "All files must be inside the top-level folder" |
| Exactly one `SKILL.md` (at `<folder>/SKILL.md`) | "Zip must contain exactly one SKILL.md file. Currently there are N." |
| Forward-slash paths (`folder/file.md`, not `folder\file.md`) | "Zip file contains path with invalid characters" |
| LF line endings (`\n`, not `\r\n`) in the root `SKILL.md` | "malformed YAML frontmatter in SKILL.md" |
| Valid YAML frontmatter with at least `name` and `description` | "malformed YAML frontmatter in SKILL.md" |

## YAML frontmatter pitfalls

These are the ones that actually bite, in order of how often they bite:

1. **Unquoted colons in a value** — `source_book: Getting More: How to Negotiate...`. YAML reads the second `: ` as a new key and chokes. Fix: quote the value (`"Getting More: ..."`), replace the colon with a dash, or drop the field from the root and put the citation in the body instead.
2. **CRLF line endings** — anything written by default Python on Windows or by some editors. Strict YAML parsers reject CRLF. Fix: write bytes with explicit `\n` (see the script below), or run `dos2unix` before zipping.
3. **Block-scalar pipes (`description: |`) with surprising indentation** — safe in principle, but if a tool later mangles indentation you are out of luck. Fix: inline the description on one line (plain scalar), keep it ≤ 1024 chars.
4. **Extra fields** — `source_book`, `tags`, `source_chapter`, `related_skills` are not part of Claude's skill schema. They are usually ignored, but make sure at least `name` and `description` are valid. Keep the root frontmatter minimal; rich per-skill metadata stays in the sub-skill files.

Safe minimum for the root `SKILL.md`:

```yaml
---
name: <book-slug>
description: <one sentence, ≤ 1024 chars, plain scalar, no colons inside the value>
---
```

## Packaging tool

Use Python's `zipfile` module. It writes posix paths, is cross-platform, and lets you control line endings. Do **not** use Windows PowerShell `Compress-Archive` — it writes backslashes that Claude rejects.

Minimal shape:

```python
import zipfile
from pathlib import Path

def write_lf(path: Path, text: str):
    # YAML parsers can fail on CRLF. Write bytes with explicit LF.
    path.write_bytes(text.replace("\r\n", "\n").encode("utf-8"))

with zipfile.ZipFile("out.zip", "w", zipfile.ZIP_DEFLATED) as zf:
    for p in sorted(stage.rglob("*")):
        if p.is_file():
            # .as_posix() guarantees forward slashes
            arc = p.relative_to(stage.parent).as_posix()
            zf.write(p, arc)
```

Full parameterized script: `templates/pack.py.template`.

## Sanity check before shipping

Automate these three checks in your packaging script, so a bad zip never leaves the build:

```python
import re, zipfile

z = zipfile.ZipFile("out.zip")

# 1. Exactly one SKILL.md
skill_mds = [n for n in z.namelist() if n.endswith("/SKILL.md") or n == "SKILL.md"]
assert len(skill_mds) == 1, f"expected 1 SKILL.md, got {len(skill_mds)}"

# 2. Every path starts with the same top-level folder
tops = {n.split("/", 1)[0] for n in z.namelist()}
assert len(tops) == 1, f"expected one top-level folder, got {tops}"

# 3. Root SKILL.md has parseable frontmatter and LF line endings
raw = z.read(skill_mds[0])
assert b"\r\n" not in raw, "root SKILL.md has CRLF line endings"
text = raw.decode("utf-8")
m = re.match(r"^---\n(.*?)\n---\n", text, re.DOTALL)
assert m, "root SKILL.md has no YAML frontmatter block"
for line in m.group(1).split("\n"):
    if line and not line.startswith((" ", "-")) and ":" in line:
        k, _, v = line.partition(":")
        v = v.strip()
        assert not (v and v[0] not in "\"'|>" and ": " in v), \
            f"unquoted value with embedded ': ' will break YAML: {line}"
```

All three checks passing ≠ the skill is good; they only guarantee the zip will upload. Quality is Stages 1.5 and 4's job.

## Stage-5 output

- `dist/<slug>.zip` per skill (Strategy A) — one zip per verified skill.
- `dist/<book-slug>.zip` (Strategy B) — one dispatcher skill containing all sub-skills.
- `pack.py` committed in the book's directory, so the skill pack can be rebuilt from source any time.

## Handoff

Strategy A — reader installs each skill separately through the Claude upload UI.

Strategy B — reader installs one skill; Claude does progressive disclosure by reading `skills/<slug>.md` as scenarios arise. This works best when the skill pack is tightly themed (one book, one method) and the dispatcher's scenario table is precise.
