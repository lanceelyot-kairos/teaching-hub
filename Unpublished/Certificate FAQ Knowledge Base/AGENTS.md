---
title: "Certificate FAQ KB — agent instructions"
type: agent-doc
kb: certificate-faq
updated: 2026-11-18
---

# Agent instructions: certificate FAQ knowledge base

This folder is a small knowledge base built from ENG 204 student work. It doubles as a class demonstration of how a structured knowledge base works, so keep it clean and consistent.

## What lives where

| Path | What it holds |
|---|---|
| `Certificate FAQ KB Home.md` | Index of every question, its info type and status |
| `Questions/` | One note per question: short answer, every student answer verbatim with attribution, fact-check notes, change log |
| `Sources/Certificate fact sheet.md` | Program facts (Lance's fact sheet). Overrides any student claim |
| `Contributors.md` | Every student writer, their group, the questions they contributed to, and name consent |

## Metadata

Every question note carries: `title` (the question as a reader would ask it), `type: kb-question`, `info-type` (concept, principle, process, reference, or task), `status` (gathered → drafted → student-reviewed → fact-checked → approved → published), `groups`, `contributors`, `short-answer` (pending/drafted/approved), `fact-check` (flags-open/cleared), `kb: certificate-faq`, `updated`.

## Rules

- **Keep students' words.** Build each short answer from the student answers, keeping their wording wherever it's accurate. Edit only for accuracy, consistency, and chunking, and log every change in the note's change log with whose words it came from.
- **Attribute everything.** Each student answer names its writer and links its TK source. Where a group didn't say who wrote what, attribute to the group and mark it.
- **Facts come from the fact sheet.** If a student claim conflicts with `Sources/Certificate fact sheet.md`, the fact sheet wins; flag the conflict. Items the fact sheet lists as "still open" must be verified against an official UNCW page before publishing.
- **Follow the FAQ style guide.** Question as a heading in the reader's words; an opening sentence that answers on its own; "Technical Writing and Design Certificate" in full in every answer; 75–200 words; inline links on descriptive text, no bare URLs or "click here."
- **Each chunk stands alone.** AI tools lift a question and the paragraph under it, so the program name and source link must sit inside each answer.
- **Privacy.** This folder holds student names and stays in `Unpublished/`. Names appear in the published article only for students who consent (see `Contributors.md`); the default credit line is "Written with students in ENG 204, Fall 2026."
- **Student review.** After a short answer is drafted, the students whose answers it draws on review it and request changes. Record each requested change in the change log with the student's name before moving the status to `student-reviewed`.
