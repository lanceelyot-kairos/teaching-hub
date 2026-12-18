---
title: "Lance Cummings (IDEAS Conference) — talk notes"
type: chunk
info-type: reference
scope: course-specific
course: "ENG 204 Introduction to Technical Writing and Design"
domain: teaching
tags: [teaching, eng-204, fall-2026, guest-speaker]
guest: "Lance Cummings"
recording-date: 2026-09-24
updated: 2026-09-28
---

# Lance Cummings (IDEAS Conference) — talk notes

← [[ENG 204 Guest Speakers|Guest speakers]]

**Guest:** Lance Cummings (your instructor)
**Talk:** "Building a Markdown Knowledge Base AI for Solo Writers"
**Event:** 2026 IDEAS Conference (Comtech/CIDM), closing session
**Date:** September 24, 2026 — the session you attended live over Zoom
**Note:** No video recording exists for this one. These notes and the linked transcript are the full record.

Full transcript: [[Lance Cummings - IDEAS Conference - Sept 24, 2026 Transcript|Lance Cummings — full transcript]]

## Talk overview

The talk argued for building a personal knowledge base out of plain Markdown files and an AI assistant, rather than a bundled note app like Notion or Evernote. Bundling the editor, the storage, and the AI assistant into one product means you can't swap out any single layer without losing the others. Splitting them apart — Markdown files for storage, Obsidian (or similar) as the editor, and an AI assistant such as Claude or ChatGPT that can read and write to local folders — keeps each layer replaceable and keeps the writer in control of where information actually lives.

## Three questions for provenance

To keep AI-generated content grounded in something checkable, the talk proposed running every note through three questions:

| Question | What it checks |
|---|---|
| Single source of truth | Is this fact or instruction stored in one place, or copied across several folders where it can drift out of sync? |
| Audience-centered placement | Is it filed where the reader who needs it — human or AI — will actually look for it? |
| Process verification | Can you show the AI followed the reasoning you expected, rather than just landing on a plausible-sounding answer? |

## Agent documentation, not prompts

The talk treated instructions to an AI assistant as a small documentation set rather than a single chat prompt:

| Type | Role |
|---|---|
| Agent docs (`AGENTS.md`) | Standing context the AI reads every time it opens a given folder |
| Skill docs | Instructions for one recurring task, called up only when that task comes up |
| Reference docs | Static material — profiles, style guides, domain maps |
| The log | A dated file where the AI records what it did, so a probabilistic process still leaves an audit trail |

## Structured content and metadata

Borrowing from technical communication practice (the same AEO ground Sandi Markle's talk covered), notes get the same structural treatment as any other content meant for both human and machine readers:

- Information typing — labeling a note as concept, task, reference, principle, or process
- YAML front matter marking a note original, derivative, or a synthesis, so the AI doesn't credit outside research as the writer's own thinking
- A tag thesaurus that limits which tags the AI is allowed to apply, so tags don't drift into duplicates over time

## Tokens and model choice

Splitting a knowledge base into folders lets an AI assistant pull only the relevant chunk instead of reading through everything, which cuts token use. The talk made a case for model tiering: cheaper models for routine tasks, reserving the more expensive ones for synthesis work, and turning off extended thinking for simple requests where it just adds cost without adding accuracy. Longer term, the talk pointed to small, open-source models running locally as the likely next step, for both cost and privacy reasons.

## Terms

**PKM (personal knowledge management):** a system, digital or otherwise, for capturing and organizing what you know so you can find and reuse it later.

**Agent docs:** files an AI assistant is instructed to read automatically, as opposed to instructions typed fresh into a chat each time.
