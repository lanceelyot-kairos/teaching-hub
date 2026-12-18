---
title: "Standing rules archive"
type: reference
info-type: reference
domain: teaching
tags: [teaching, agents, rule-history, tooling]
updated: 2026-11-24
---

# Standing rules archive

[[Home|← Teaching Hub]]

Why the standing rules in `AGENTS.md` exist. Each rule there carries its date and a one-line reason; this file holds the incident behind it, plus tool findings worth not rediscovering.

You don't need to read this file to follow the rules. Look a rule up here when you're deciding whether it applies to a case it doesn't explicitly name, or when a tool behaves unexpectedly. (Split out of `AGENTS.md` 2026-11-24, so the agent doc stays short enough to read every session.)

## Publishing and the site

**Bases and Dataview don't work in Publish.** Confirmed directly by an Obsidian moderator on the official forum, tested August 2026. Publish has also had inconsistent support for other community plugins. This ruled out an earlier Bases-based design for the course schedule and the "next class" spotlight; both became agent-maintained plain markdown instead. `Log/Session Log.base` is the exception that proves the rule — it's allowed because `Log/` is never published.

**Embeds work, but only inside the published set.** Also confirmed on the forum. An embed pointing at a note outside what Publish serves renders as empty rather than as an error, so the failure is silent. This is why `Class Plans/` has to be in the published set and not just the home pages that embed from it.

**Lance forgets to hit Publish.** Added 2026-09-26, scope narrowed 2026-09-28. Publishing is a manual button, and an edit that was never published is the same as an edit that never happened. The reminder is bold and standalone because a quiet mention at the end of a long response gets skipped.

**publish.css and site-wide rules.** Added 2026-10-21. The card-grid table style is scoped to `.dashboard` because applying it site-wide turned schedules and class-plan tables into cards. Any site-wide rule hits every course and the Reference Library.

**OneDrive sync dropped edits.** Added 2026-11-03. The vault has synced across more than one Mac, and a sync failure between Oct 21 and Nov 2 silently lost work. Nothing announced the failure; the edits were simply gone. Hence the spot-check at the start of a session before building on the last log's changes.

## Writing for students

**Write to the student, not to Lance.** Added 2026-09-28. A class plan drifted into telling Lance to use "your own CAKE example" — inside a table cell on a page students actually read. Nothing broke and nobody asked about it, which is the problem: the instruction was simply aimed at the wrong reader, on a published page. Anything genuinely for Lance goes in the `%% %%` block, which Publish doesn't render.

**Nothing is due during an official break.** Added 2026-10-06, after the ENG 204 case study had been set due on fall break. The rule is about protecting time off, not about matching dates labelled "break" — which is why it also covers a grace period that ends during a break, and a project pushed so late that moving it compresses everything after it.

**Class plans run overpacked.** Added 2026-10-08. Lance's plans consistently hold more than a 75-minute session absorbs, and he doesn't catch it while planning. The Oct 6 ENG 204 plan dropped its read-aloud and its group swap because assembly ran long.

## Markdown that breaks in Obsidian

**Table cells collapse multi-step content.** Found and fixed on `Class Plans/2026-09-01.md`, Aug 30. A cell with bare `- ` lines or several sentences renders as one dense paragraph, which is unreadable for a multi-step activity. Hence `**Bold label:**` plus `<br><br>`.

**Unescaped pipes break wikilinks in tables.** The table parser reads the `|` in `[[Page|Display]]` as a column boundary, so the link silently fails or the row's columns shift. Four links had skipped the escape and broken — two added fresh to `Class Plans/2026-09-29.md`, two pre-existing on `2026-09-03.md` and `2026-09-17.md` — found and fixed 2026-09-28. Only applies to lines that are actually table rows; prose and callouts are fine.

## Logs and tooling

**The session log's empty summary column.** Found and fixed 2026-08-24. `Log/Session Log.base` listed `summary` as a column, but no session log note had the field, so it rendered empty for every row. The frontmatter template now includes it, and the 2026-08-19 note was backfilled. The `.base` syntax has never been fully verified to render — check it opens cleanly before relying on it.

**Apple Mail tooling limits.** Confirmed by testing 2026-08-19. Lance reaches his UNCW address through Apple Mail because that account won't connect to Outlook.

- For an HTML draft, use `Apple_Mail_MCP__create_rich_email_draft` with `html_body`. Raw AppleScript HTML injection often stores literal markup instead of rendering it.
- `create_rich_email_draft` reports `"Saved in Drafts: no"` even when it opens the compose window successfully. Treat "opened in Mail" as the confirmed state and ask Lance to save or send manually.
- `Apple_Mail_MCP__export_emails` fails on every call in this environment (`Mail got an error: File POSIX file ... wasn't found`), in both `html` and `txt`, on any message. A control export on an unrelated message confirmed it's a tool bug, not a content issue.
- `search_emails`'s `content_preview` returns plain text only, and truncates where Mail's extraction hits a signature's table or image structure. It will not capture signature markup however high `max_content_length` is set.
- Nothing in this toolset reads a message's raw HTML source, and `device_bash` runs in a separate Linux VM rather than on the Mac, so it can't run AppleScript either. If a session needs an email's exact rendered HTML and the vault doesn't already have it, ask Lance to paste the source.

## Decisions not to do something

**Vault-LD stays unadopted for now.** Lance has a working prototype (`Graph_Experiment/Vault-LD/` in kb2) turning the five information types into a queryable graph layer — an OWL/JSON-LD ontology, `SourceNote` and `InformationBlock` classes, `partOf` links, a Python RDF exporter. Teaching Hub deliberately stays at the simpler tier: typed notes and plain wikilinks, no ontology files, no exporter. The shape is already compatible if he graduates it later (`info-type: reference` becomes `type: "[[Reference]]"`, plus a `partOf` link), but don't start that migration unprompted — it's an architectural jump, not a tidy-up. Ask first. (Moved out of `AGENTS.md` 2026-11-24.)

