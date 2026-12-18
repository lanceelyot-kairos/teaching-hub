---
title: "Session log — 2026-11-24"
type: session-log
date: 2026-11-24
topics: [agents, documentation, weekly-plan, publishing]
summary: "First pass splitting rule reasoning and the weekly procedure out of AGENTS.md into references/"
domain: teaching
tags: [teaching, session-log]
updated: 2026-11-24
---

# Session log — 2026-11-24

## What got done

Started reorganizing `AGENTS.md` on the principle that the file should carry what every session needs and point to the rest. 301 lines / 6,493 words down to 286 lines / ~5,100 words in this pass.

- Created `references/Standing Rules Archive.md` — the incident behind each dated standing rule, plus the Publish testing findings and the Apple Mail tool limits. Every rule stays in `AGENTS.md` with its date and a one-line reason; the archive holds the story.
- Rewrote `references/Weekly Planning Workflow.md` as the single home for weekly planning. Now covers both outputs (a structured weekly plan and the weekly email) with the TK-specific rules gathered in one step so the platform can change without touching the rest.
- Replaced `AGENTS.md`'s TK weekly posts section with a pointer to that reference.
- Simplified the Drafting emails section: Apple Mail is the rule (UNCW won't connect to Outlook), tool quirks moved to the archive. The old section had Outlook as the default with Apple Mail as legacy, which was backwards.
- Trimmed the reasoning out of Publishing constraint, OneDrive sync, the break rule, overpacked class plans, table cells, and the session-log Base note.
- Listed the `references/` files by name in Folder structure.

## Open items for Lance

- Second pass not started: `Class plans and the schedule` (57 lines, the largest section) wants to become a `class-plan` skill; the three YAML frontmatter blocks belong in `Templates/`; `Reference Library/` rules want their own AGENTS doc; the kb2/Teaching migration section and the Vault-LD upgrade-path section are both candidates to move or retire.
- `Claude outputs/` exists at this vault's root, which kb2's AGENTS doc rules out. Needs a decision.
- `_to_delete/` is still sitting at the root from an earlier session.

## Added later same day

- New standing rule in `AGENTS.md`, "Where Claude's own output goes": no `Claude outputs/` folder, file output next to what it belongs to, and ask before writing when the home isn't obvious rather than defaulting to the root. Prompted by Lance deleting `Claude outputs/` and `_to_delete/` — what was in the former was AI test runs, which he'd have given their own folder. No test-runs folder created; not needed yet.
- Added a `### Public links` block under What's here: the public site URL plus the `publish.obsidian.md/cummings/<path>` pattern and the build-from-current-path warning. The vault had no record of its own public URL, so agents were guessing or asking.

## Second pass

301 lines / 6,493 words at the start of the day → 213 lines / 3,722 words. Nothing lost; every rule still in the file, procedures and specs now pointed to.

- New `Skills/class-plan/SKILL.md` — the whole class-plan procedure (frontmatter, schedule status values, page sync, Gamma step, post-class reflections). Added to the skills table. `AGENTS.md`'s 57-line section is now a 6-line pointer.
- New `references/Reference Library Conventions.md`. Put in `references/` rather than inside `Reference Library/` on purpose: Publish serves that folder and would publish an agent doc placed there.
- New `Templates/Chunk Note.md` and `Templates/Session Log.md` — the two YAML specs plus the classification and naming guidance, in the files that create those notes.
- Two principles moved from the Process section up into Standing rules, where they belong: the break rule and the home-page-front-door rule.
- Removed the Vault-LD upgrade-path and kb2/Teaching migration sections. 213 -> 203 lines, 3,453 words. The Vault-LD decision (don't migrate unprompted, ask first) is preserved in `references/Standing Rules Archive.md` under "Decisions not to do something"; the migration steps moved to `Tasks.md` as an open item.
