---
name: keeping-the-brain
description: Use in a devkit space (a folder with space.toml) whenever something should be remembered - the person decides something, a piece of work finishes, an idea or request arrives, or an area's notes change - and before writing or changing any note in decisions/, journal/, inbox/, product/ or areas/.
---

# Keeping the brain

## Overview

A space is a folder of Markdown notes, kept in git. **The files are the truth.** Basic Memory indexes them so you can search and follow links; it is never the only copy. Write notes as files, in the formats below, and commit them.

## Note types

| Type | Where | Name | When |
|---|---|---|---|
| decision | `decisions/` | `YYYY-MM-DD-slug.md` | the person decides something |
| journal | `journal/` | `YYYY-MM-DD.md`, one per day | a piece of work finishes, or an environment is created |
| inbox | `inbox/` | `YYYY-MM-DD-slug.md` | something arrives that is not sorted yet |
| area note | `areas/<area>/` | `slug.md` | lasting knowledge about one area |
| product note | `product/` | `slug.md` | how the product is today |

Slugs are lowercase words joined by dashes, describing the content (`public-api-first`).

## Frontmatter

Every note starts with:

```markdown
---
title: <a short title, also the name links use>
type: decision | journal | inbox | area | product
tags: [<areas this touches>]
---
```

## Observations and relations

Basic Memory reads two kinds of lines in the body:

- **Observations:** `- [category] text`. Categories used here: `decision`, `why`, `rules_out`, `status`, `outcome`, `idea`, `request`, `fact`.
- **Relations:** `- <relation> [[Title of another note]]`. Relations used here: `affects`, `supersedes`, `relates_to`, `part_of`, `came_from`.

Link to notes by their `title`, in double brackets. A link to a note that does not exist yet is fine.

## Decision

```markdown
---
title: Public API before the mobile app
type: decision
tags: [engineering]
---
- [decision] Ship the public API before starting the mobile app
- [why] Partners asked for it, and the app can be built on it
- [rules_out] Mobile work this quarter
- affects [[Public API]]
```

- One decision per note. Write the person's reasons, not yours.
- **Never edit a decision to change what it says.** Write a new note with `- supersedes [[Old title]]`, and add `- [status] superseded by [[New title]]` to the old one. Nothing else in the old note changes.

## Journal

`journal/YYYY-MM-DD.md`, one file per day, one line per piece of work, newest last:

```markdown
---
title: Journal 2026-03-14
type: journal
tags: []
---
- [outcome] app: fixed order totals in env fix-totals; PR #212 open; env kept for review
- [outcome] app: created env scrape-test (mine)
```

Say what ran where (repo and environment), the outcome, and the pull request.

## Inbox

One note per item, `- [idea]` or `- [request]` plus `- came_from [[…]]` when there is a source. When it is handled, move what matters into a decision, an area or product note, and delete the inbox note.

## Committing

- Commit after each decision, at the end of each piece of work, and after sorting the inbox. One commit per change, message `brain: <what changed>`.
- Run `git status` first; commit only the notes you wrote.
- Never rewrite history and never push without being asked.

## Rules

- Search before writing (`basic-memory` search tools, or `grep`), so a note is not written twice.
- Update an area or product note in place; only decisions are append-only.
- Nothing from the space goes to an environment except what a brief pastes in.
