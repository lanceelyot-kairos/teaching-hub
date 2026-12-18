---
title: "Session log — 2026-08-30"
type: session-log
date: 2026-08-30
courses: [ENG 204]
topics: [aeo, rhetoric, reference-material, class-plans, session-log, agent-doc]
summary: "Built the self-contained AEO Reference folder (four Vs framework, Bitzer/Burke deep-dives, structure note, worksheet, six-item seed bank), wrote and linked the Sep 1 and Sep 3 class plans, and documented both as new vault conventions."
domain: teaching
tags: [teaching, session-log]
updated: 2026-08-30
---

# Session log — 2026-08-30

## What got done

- Started from Phillipa Hardman's newsletter on AI/instructional design and Hardman's separate piece on "engineered apprenticeships" replacing courses — reframed Lance's original "updatable reference" instinct for ENG 204's AEO material into a two-part design: static toolkit content (the concepts and heuristics) feeding a practice-and-feedback loop (real content, judged, compared against reasoning), rather than either a static course unit or a pure exercise with no grounding.
- Built `AEO Reference/` as a new top-level, self-contained folder in the Teaching Hub (sibling to course folders, not nested in one) — deliberately portable toward the public Structured Skills Library or the Vault-LD graph experiment later, per Lance's direction. Contains: `AEO Reference Home.md` (index), `The Four Vs, Rhetorically.md` (core piece — Hema Dey's four V's from *The AI Translator*, mapped onto classical rhetoric), `The Rhetorical Situation (Bitzer).md` and `Identification (Burke).md` (linked deep-dives, no assumed rhetoric background), `How Structure Shapes AEO.md` (structured-content/extractability lens Lance asked for), `AEO Analysis Worksheet.md` (the four-Vs heuristic in worksheet form), and `Seed Bank - Round 1.md` (six real, unlabeled specimens pulled from the open web — not a curated "best of" list — spanning a newsletter post, a personal expert blog, a content-strategy essay, a trade-publication post, a live product docs page, and a live help-center FAQ).
- Linked the AEO Reference set from three places: the Teaching Hub root `Home.md` (new "Reference / textbooks" section), ENG 204's home page (a prominent callout, not buried in the FAQ), and `ENG 204 Materials.md`.
- Ran `ai-slop-check` on every piece of new prose before committing (all three original notes, then the structure note/worksheet/seed bank, then both class plans) — all came back near the human-prose benchmark with no stacking clusters; only minor fixes applied (one flattened negative-parallelism sentence, one de-tangled dash construction).
- Wrote and committed `Class Plans/2026-09-01.md` (in-class timetable built around analyzing the seed bank's Content Wrangler piece — chosen deliberately because it runs on Scott Abel's platform and previews his Sep 3 visit) and `Class Plans/2026-09-03.md` (guest-visit prep, no timetable — a "how to be prepared" checklist and weak/strong question guide instead). Updated `ENG 204 Schedule.md` (both rows now Planned and linked; Sep 3's guest is named instead of TBD) and the home page's "Next class" callout.
- Fixed a real rendering bug on 2026-09-01: a multi-step table cell had been drafted with bullets in chat but wrote out as one run-on paragraph, since Obsidian tables don't render markdown bullets inside a cell. Fixed with bold-label-plus-`<br><br>` formatting; documented as a new AGENTS.md rule so it isn't rediscovered.
- Checked Pocket for relevant context on both new class days and added pre-class "For Lance" notes (inside the existing `%%` instructor-only block, ahead of the usual post-class "How it went" section) to both: Sep 1 got a pointer to Lance's Feb 5 reading notes on Anderson & Evia's *Technical Communication and the Discipline of Content* as a possible complementary framework for the lecture slot; Sep 3 got the fuller version of that same recording (Scott Abel's own four-part content definition, and the live thread about organizing the course redesign around "the discipline of content") plus a note that the actual Aug 24 webinar recording confirms Abel plugged LavaCon and other Content Wrangler shows, so that's already-seen material if students bring it up.
- Added three new sections to `AGENTS.md`: self-contained reference-set conventions (like `AEO Reference/`), running the revision skill on new prose before committing as the new default, and the table-cell `<br><br>` fix above.

## Open items for Lance

- Sep 1's slides are still TBD — next planned step once this is reviewed.
- `Seed Bank - Round 1.md` is explicitly round 1: it asks for a note on how the whole-class analysis actually went (where verdicts split, which V was hardest) before a round 2 that students pull themselves — worth revisiting after Sep 1 happens.
- The "discipline of content" framework (content strategy/design/engineering/operations) from the Feb 5 Pocket recording isn't built into any vault note yet — it's only referenced as a pre-class pointer for Lance. If it turns out to be a lasting part of how the course gets organized, it probably deserves its own note rather than staying a recording-only idea.
