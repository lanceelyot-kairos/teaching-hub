---
title: "Reference Library conventions"
type: reference
info-type: principle
domain: teaching
tags: [teaching, agents, reference-library]
updated: 2026-11-24
---

# Reference Library conventions

[[Home|← Teaching Hub]]

How `Reference Library/` is organized and what keeps it portable. Read this before adding, moving, or restructuring anything in that folder. (Split out of `AGENTS.md` 2026-11-24; this file lives in `references/` rather than inside the library itself because Publish serves `Reference Library/` and would publish an agent doc placed there.)

## What the folder is

`Reference Library/` is a top-level folder, sibling to the course folders, holding all portable reference material — material built to be usable in a course now, handed to someone in the field, or migrated into another project (the public Structured Skills Library, the Vault-LD graph experiment) later. It's the whole portable unit; individual domains inside it are not independently self-contained.

## Domains and bridges

**Domains** are sibling top-level subject areas, each its own folder with its own home page (e.g. `AEO Reference/AEO Reference Home.md`, `Microessay Reference/Microessay Reference Home.md`). A domain is not part of, or subordinate to, any other domain — AEO and Microessay are peers, not parent and child, even though pages in one can apply to the other.

**Bridges** (`Reference Library/Bridges/`) hold cross-domain pages: material applying one domain's technique to another domain's deliverable, like `Hooks for AEO.md`, which applies Microessay's hook-writing technique to AEO's answer-block requirement. A bridge lives in `Bridges/` rather than inside either domain, and links into both.

## The portability rule

**Portability scopes to the whole `Reference Library/` folder, not to each domain.** Nothing inside it links outside it — no links into a course folder, kb2, or anything else — so the library could be copied elsewhere and every link would still resolve. Domains and bridges can link to each other, since both are still inside. A course links *into* the library; the library never links back out to course-specific material.

## Page conventions

- **Each domain home page** has its own "start here" / "go deeper" structure: a core piece to read straight through, plus concept notes to branch into and return from. It links up to `[[Reference Library Home|Reference Library]]` at the top, since it's nested one level inside the umbrella.
- **`Reference Library Home.md`** is the umbrella index. It lists every domain and every bridge, and links up to the Teaching Hub root [[Home]].
- **No assumed background.** Written so someone with no prior exposure to a domain's subject (rhetoric, for AEO) can use the core piece without stalling on an unfamiliar term. A term needing real unpacking gets its own linked note rather than a parenthetical gloss.
- **A seed bank or case-bank note** — real, unlabeled examples pulled from the open web, not curated "best of" lists from someone else's roundup — can live in a domain folder when that domain has a practice component. Keep it separate from the conceptual notes so the two update independently.
- **Lightweight relation frontmatter** is allowed: `type: reference` / `type: deliverable` with `appliesTo:` / `techniques:` fields, as plain YAML and wikilinks rather than the full Vault-LD ontology. Enough to make the graph between technique pages and what they build explicit without needing Bases or Dataview.

## Where it gets linked from

Two places, and prominently in both:

- The Teaching Hub root [[Home]] page's "Reference / textbooks" section — one bullet pointing at `Reference Library Home`, not one bullet per domain.
- The home page of any course that uses it, not buried in an FAQ answer. A plain FAQ-style link undersells it; use a callout the way [[ENG 204 - Introduction to Technical Writing and Design/ENG 204 Home|ENG 204's home page]] does.
