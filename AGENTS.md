---
title: "Teaching Hub — Agent Documentation"
type: agent-doc
domain: teaching
tags: [teaching, agents, vault-conventions]
updated: 2026-11-24
---

# Teaching Hub — how AI agents should work in this vault

This file follows the five-part AGENTS template (`kb2/AI System/Templates/AGENTS Template.md`): what the vault is, what's in it, the standing rules, how it connects to everything else, and what to do every session.

## What this vault is
<!-- CONCEPT -->


Teaching Hub is Lance's home base for his UNC Wilmington courses. It holds two kinds of material side by side:

- **Public-facing pages** — the root [[Home]] page, each course's `[Course] Home.md` page, and the small chunk notes those FAQ pages link to. These are written for students, and Lance also shows them to colleagues and other visitors as an example of his structured-content work. Treat anything in this category as something a stranger might read.
- **Private working material** — syllabi, decision logs, planning notes, weekly calendars, full assignment sheets, paperwork workflows, and anything else that supports a course but isn't the student-facing front door. This can be as messy and detailed as it needs to be; it isn't meant for outside eyes.
- **Unpublished drafts** (`Unpublished/`) — content Lance is drafting for use somewhere other than this vault (e.g. the note pinned at the top of a TK library) that isn't ready to be treated as final. Never link to these from a public-facing page, and don't include this folder in what Obsidian Publish publishes.

Course-specific working folders (e.g. `ENG 204 - Introduction to Technical Writing and Design/`) may carry their own course-specific decision log or planning conventions. Once kb2/Teaching is merged in, check for a course folder's own working notes before making changes there, in addition to this file.

## What's here
<!-- REFERENCE -->

### Public links

The published site, freely viewable, no login: https://publish.obsidian.md/cummings/Home

Any vault page Publish serves is reachable at `https://publish.obsidian.md/cummings/<path>`. Build a link from the file's current path rather than reusing one from an earlier note — folder moves have already broken links this way. Use these full URLs anywhere `[[wikilinks]]` won't resolve (a TK post, an email, anything outside the vault).

### Folder structure

- `Home.md` — vault root, public-facing
- `Shared/` — chunk notes reused across more than one course (contact info, grading philosophy, the general AI-use stance)
- `references/` — reference material that supports how the vault itself is organized, not course content. Currently: `Information Type Guide.md` (how to classify a chunk), `Weekly Planning Workflow.md` (the full weekly procedure, both outputs), `Standing Rules Archive.md` (why the standing rules below exist, plus tool findings), `Reference Library Conventions.md` (how `Reference Library/` is organized), `Concourse Syllabus Guide.md`
- `[Course code] - [Course title]/` — one folder per course
  - `[Course code] Home.md` — public-facing dashboard (ENG 204, since 2026-10-21: a "This week and next" table, a course-links table, and folded secondary links); the FAQ lives in `[Course code] Syllabus FAQ.md`, links only, no answers written inline
  - `[Course code] [Topic].md` — course-specific chunk notes the home page's FAQ links to (Course Description, Learning Outcomes, Assignments, Grading Scale, Materials, AI Use)
  - `[Course code] Schedule.md` — plain markdown table of what's actually been taught; see "Class plans and the schedule" below
  - `Class Plans/` — one note per class session (Tuesday/Thursday), not per week
  - `Examples/` — Riley's (AI test student) example work, indexed by `Riley's Examples.md` and linked from each assignment sheet; every piece carries the standard Riley disclosure and labels anything simulated
  - `Assignments/` — one full assignment sheet per project, linked from `[Course code] Assignments.md`'s summary table (mirrors how `Class Plans/` works off `[Course code] Schedule.md`)
  - everything else in the folder — private working material for that course (full syllabus, calendar, decision log, and so on)
- `Templates/` — reusable starting points: a course home template, and `Email Signature.md` (Lance's HTML email signature markup, for use when drafting HTML emails via Apple Mail)
- `Unpublished/` — draft copy bound for somewhere else (a TK weekly post, an external post), not for this vault's published site; name files by what they're a draft of (e.g. `Unpublished/TK Weekly Posts/ENG 204 Week 3 TK Post.md`)
- `Skills/` — the teaching skills (see "Skills in this vault" below). Private working material, never published.
- `Log/` — one note per AI working session, plus `Session Log.base` for querying them; see "Session log" below. Private, never published.

### Skills in this vault

These skills live only in `Skills/` (removed from the Claude app 2026-09-28). When a request matches the "Use when" column, read `Skills/<name>/SKILL.md` and follow it. If a request might match but you aren't sure, ask. When a skill is added to `Skills/`, add its row here in the same session.

| Skill | What it does | Use when |
|---|---|---|
| class-plan | Writes or revises one class session's plan and syncs the schedule, home page, and slide link; also files post-class reflections | "Write Thursday's plan," "revise the Oct 6 class," "here's how class went today" |
| assignment-sheet | Writes or restructures a student-facing assignment sheet organized by information type | "Write an assignment sheet," "restructure this assignment," describes a deliverable for students |
| weekly-plan | Builds an emailable weekly summary from that week's class plans | "Weekly plan for week N," "draft the weekly email" |
| student-feedback-email | Writes a feedback email to a student or group about a submission | "Respond to [student]'s draft," "write feedback on this report" |
| prompt-critique | Gives structural and rhetorical feedback on a student-written AI prompt | "Critique this prompt," "grade this prompt," shares a student prompt |

Skills installed in the Claude app also work here and trigger on their own: `ai-slop-check`, `figure-swap`, `gamma-deck-builder` (class decks draw on class plans and assignment sheets in this vault), `structured-note`, `sectioned-draft`, `create-sprint`. The rest of Lance's skills live in kb2 and only run in sessions with kb2 connected.

`Skills/` is not part of what Obsidian Publish serves; editing it doesn't need a Publish reminder.

### Reference Library

`Reference Library/` is a top-level folder, sibling to the course folders, holding portable reference material organized into peer domains plus cross-domain bridges. Courses link into it; it never links back out, so the whole folder stays copyable.

Read [[references/Reference Library Conventions|Reference Library Conventions]] before adding, moving, or restructuring anything in there.

## Standing rules
<!-- PRINCIPLE -->

### Publishing constraint

This vault is meant to be viewed as a published page (Obsidian Publish), not just opened locally. Publish doesn't support Bases, Dataview, or similar query plugins for anything public-facing — stick to core markdown, wikilinks, note embeds (`![[Note]]`), and callouts. The schedule and the "next class" spotlight are agent-maintained plain markdown for this reason.

Embeds work, but only when *both* notes are in the published set; an embed pointing outside it renders empty rather than erroring, so the failure is silent. Everything public-facing has to be in that set, `Class Plans/` included, since home pages embed from it. Testing details in [[references/Standing Rules Archive|Standing Rules Archive]].

**Lance forgets to hit Publish.** (Added 2026-09-26; scope narrowed 2026-09-28.) Any time you change a file Publish actually serves — a course folder (including `Class Plans/`, `Assignments/`, and the rest of that course's material), `Reference Library/`, `Shared/`, or the root `Home.md` — end that response with a bold, standalone reminder, e.g. **Don't forget to hit Publish in Obsidian for Teaching Hub.** Not for `Unpublished/`, `Log/`, `references/`, `Templates/`, `Tasks.md`, or this file. Always bold, no exceptions for "minor" edits.

This is scoped to Teaching Hub's Publish site only. kb2 has its own separate site and Cyborgs Writing publishes to Substack; neither inherits this reminder.

### GitHub site: commit and push before finishing

(Added 2026-12-18.) The vault is also the public repo `lanceelyot-kairos/teaching-hub`, and every push rebuilds https://lanceelyot-kairos.github.io/teaching-hub/ through Quartz (`~/teaching-hub-quartz`). At the end of any session that changed files in this vault, commit and push (`git add -A && git commit -m "<what changed>" && git push`), then tell Lance it's published. The Obsidian Git plugin also auto-publishes 5 minutes after Lance stops editing, so a push may find nothing left to commit.

The whole repo is public, even folders the site leaves out (`Log/`, `Unpublished/`, and the rest). A local pre-commit hook blocks any commit from a Mac other than Lance's iMac, and any file containing a name from `.git/hooks/student-names.txt`. If it blocks a commit, tell Lance which files and why; never bypass it (`--no-verify`, `ALLOW_OTHER_MAC`) without his say-so. A file that has to keep a student's name goes in `.gitignore`, which keeps it in the vault and off GitHub. Which files the site shows is set in `ignorePatterns` in `~/teaching-hub-quartz/quartz.config.ts`, not here.

### publish.css

(Added 2026-10-21.) `publish.css` at the vault root styles the Publish site. Page titles, tip callouts (navy panel), and table header tint apply site-wide. The card-grid links table is scoped to `.dashboard` (pages with `cssclasses: [dashboard]`, currently ENG 204 Home); never apply it site-wide, because it would turn schedules and class-plan tables into cards. Remember any site-wide rule hits every course and the Reference Library. The file only changes appearance, never content or links. To roll back, delete or unpublish it.

### OneDrive sync

(Added 2026-11-03.) A sync failure silently dropped edits between Oct 21 and Nov 2. At the start of a session, spot-check that the most recent session log's changes actually exist on disk before building on them; if they don't, stop and tell Lance before writing anything. See [[references/Standing Rules Archive|Standing Rules Archive]].

### Where Claude's own output goes

(Added 2026-11-24, after a `Claude outputs/` folder accumulated at the vault root and had to be deleted.) Don't create a `Claude outputs/` folder, here or anywhere in the vault. It's a dumping ground rather than a location, and nothing in it is findable later by subject.

File what you produce next to the note or course it belongs to — a banner beside the assignment it illustrates, a class deck's prompt in that course's folder. Draft copy bound for somewhere else goes in `Unpublished/`.

**When the right home isn't obvious, ask Lance before writing the file.** Don't fall back to the root or to an existing folder that only approximately fits. He'd usually rather name a new folder for the category — AI test runs, for instance, belong in a folder of their own rather than mixed in with course material. One short question beats a file he has to find and move later.

### Writing rules for anything public-facing

- **Write to the student, not to Lance.** (Added 2026-09-28, after a class plan told Lance to use "your own CAKE example" inside a table cell students read.) Every visible part of a class plan — the intro paragraph, callouts, the in-class table, "Before/Between classes" — is written in second person to the student ("you," "your") or plain third person describing the activity, never framed as a note to Lance ("your example," "worth checking," "flag if wrong"). If something is genuinely for Lance — a scheduling rationale, an open question, a flag to double-check later — it belongs in that class plan's invisible `%% ... %%` comment block, never the visible body. Publish doesn't render comments, so that block is the one place in a class plan written for Lance's eyes only; nothing addressed to him should appear outside it.
- Plain, accessible prose. Minimal bullets — use them for genuinely list-like content, and reach for a table instead of a long bulleted list.
- Sentence case headings.
- Don't say AI "thinks" — it isn't the right word for what a model does. Content and prior work don't "train" a model, they shape it.
- Don't invent policy, dates, sections, or numbers that aren't confirmed. If something is still open, flag it with an Obsidian callout (`> [!note] For Lance`) the way the existing syllabi already do, rather than guessing.
- No student names, grades, or other student-identifying material anywhere in this vault.
- For ENG 498, confirm with Lance before naming a business partner on a public-facing page.
- **Never describe a guest speaker's job, employer, or seniority unless Lance has stated it or it's written in this vault.** (Added 2026-12-01, after Małgorzata Lis was called a "hiring manager" across five pages and an email draft; she is a content designer at IBM, recently out of university, writing a master's thesis on how technical writers use AI.) A guest's role shapes what students are told to ask, so a guess propagates into class plans, assignment sheets, and emails. Record each guest in that course's guest speakers page when the visit is scheduled, and read it before writing about them.

### Microcontent: FAQ questions link to notes, they don't answer inline

Every course home page's FAQ section is links only. The question is a heading; the answer lives in its own chunk note, one topic per file. That's what makes reuse possible — a chunk that's the same across courses (grading philosophy, contact info, the general AI-use stance) is written once in `Shared/` and linked from every course, instead of copy-pasted and drifting out of sync. A chunk that differs per course still gets its own file, so the FAQ page stays a stable index while the answers underneath it change.

Before writing a new chunk, check `Shared/` for one that already covers it. Don't duplicate a shared chunk into a course-specific note — link the shared note and add only what's specific in a separate, smaller one (see how `ENG 204 AI Use.md` and `ENG 498 AI Use.md` both link to `Shared/AI Use — General Stance.md`).

Frontmatter, the `info-type` vocabulary, and how to classify a chunk are in `Templates/Chunk Note.md`.

### Nothing is due during an official break

(Added 2026-10-06, after a case study had been set due on fall break.) This protects time off, not just dates labelled "break": no deadline on Fall Break, Thanksgiving, spring break, or any other university break, no grace period ending during one, and when a project has to move, check the downstream schedule for compression rather than using the break as work time.

### Students use the course home page as their front door

(Added 2026-10-21.) Any session that changes a class plan, the schedule, an assignment sheet, or a due date checks the course home page before finishing — the "This week and next" table and the "Course link" table — and updates whatever no longer matches, even when the change seems unrelated. Due dates on the home page must match the assignment sheet and the schedule.

### Running the revision skill before committing new prose

Before writing any newly drafted prose (a reference note, a class plan, anything beyond a frontmatter tweak or a link fix) into this vault, run it through `ai-slop-check` first (and `figure-swap` on its flags if Lance wants swaps; the full `revise-draft` pipeline lives in kb2 and needs kb2 connected), even when Lance hasn't asked for it that specific time — he's asked for it consistently enough on new material that it's now the default step between drafting in chat and committing to a file, not something to wait to be asked for again.

### Class plans run overpacked

(Added 2026-10-08.) Lance's class plans consistently hold more than a 75-minute session can absorb, and he tends not to catch it while planning. When drafting or revising a class plan: total the time blocks, leave real slack (at least 10 minutes of unscheduled buffer or one block marked optional), prefer fewer activities with more time over many short ones, and flag in the `%%` prep block when a plan looks tight rather than quietly packing it. Don't plan an activity that only works if everything before it finishes on time. After class, if Lance reports something was cut, revise the visible plan to match what actually ran.

### Final draft checklist on every assignment sheet

(Added 2026-10-15.) Every assignment sheet with a written deliverable links the [[Final Draft Checklist|final draft checklist]] and [[Finalize Draft Skill|finalize draft skill]] (in `Reference Library/Finalizing Copy Reference/`) as an item in its completion checklist. The `assignment-sheet` skill carries the same rule.

### Table cells that need more than one sentence

A markdown table cell in Obsidian does not render a bulleted list from bare `- ` lines or from several sentences run together — it collapses to one dense paragraph, which is unreadable for a multi-step activity (found and fixed on `Class Plans/2026-09-01.md`, Aug 30). When a cell needs to show more than one discrete step or beat, use a bold label per step and separate them with `<br><br>`, e.g. `**On your own (5 min):** ...<br><br>**In groups (10 min):** ...` — not a markdown bullet list, which won't render inside the cell.

Wikilinks inside a table cell need their pipe escaped, too: write `[[Page\|Display text]]`, because the table parser reads an unescaped `|` as a column boundary and the link silently fails or the row's columns shift. A link in prose or inside a callout doesn't need this — only a line that's actually a table row. Cases found and fixed are in [[references/Standing Rules Archive|Standing Rules Archive]].

### Drafting emails

Lance reaches his UNCW address through Apple Mail, because that account won't connect to Outlook. Draft there and leave the message unsent for him to send — same review-before-sending rule as anything else student-facing.

In any email draft, hyperlink the link text (`[public journal](https://...)`) rather than pasting a raw URL inline, and keep sentences grammatically complete even when short. This applies across Teaching Hub and kb2. (2026-09-25.)

If the draft needs his signature, append the markup in `Templates/Email Signature.md` to the end of the HTML body rather than asking him to re-paste it. The Apple Mail tool calls that work, and the several that don't, are in [[references/Standing Rules Archive|Standing Rules Archive]].

## How this vault fits the system
<!-- PROCESS -->

### Class plans and the schedule

One class plan note per session in `[Course] - .../Class Plans/`, named by date — one file per meeting, never one per week. The schedule and the home page spotlight are plain markdown kept in sync by hand, since Publish supports no query plugins.

The whole procedure — frontmatter, schedule status values, which pages to sync, the Gamma step, and how to file post-class reflections — is in the `class-plan` skill. Read it before writing or revising a plan; don't reconstruct it from here.

### Weekly plans and the weekly email

A week produces a structured weekly plan for students (posted on TK for now) and a weekly email from Lance's UNCW address. The whole procedure for both — order of operations, what the plan contains, the platform-specific rules, the email's sections — lives in [[references/Weekly Planning Workflow|Weekly Planning Workflow]]. Read it before drafting either one; don't reconstruct it from here.

The `weekly-plan` skill produces the emailable summary. Compose either output from that week's class-plan notes rather than storing a duplicate — the per-class notes stay the single source of truth.

### Assignment sequence and assignment sheets

`[Course code] Assignments.md` is a summary table, not a set of full instructions: one row per project, with a brief description and the specific professional skill it teaches (tied to technical writing and design, not generic learning-outcome language). Each row links to a full assignment sheet in `Assignments/` once one exists; a project without a sheet yet just shows as plain text in the table, not a link.

Write full assignment sheets with the `assignment-sheet` skill, which organizes them by information type (Concept, Reference, Principle, Process, Criteria, Delivery) without labeling those types visibly to students. Base them on Lance's real working drafts from kb2 where those exist — this is a formatting and structuring pass, not new content invention.

### Session log

`Log/` holds one note per AI working session, not one running file, so a future session can filter to "what happened with ENG 204 scheduling" rather than reading one long note top to bottom.

**Write one before finishing**, covering decisions made and files touched. Add it without asking — Lance doesn't want to be involved in logging; this log is agent-owned. **Read the recent ones first**: at the start of a session, open `Log/Session Log.base` and read the last three to five entries, filtered to the course you're working in. If the Base won't open, sort `Log/` by filename and read the last few directly.

Naming and frontmatter are in `Templates/Session Log.md`. Bases are fine for `Log/` specifically, because it's never published; the `.base` syntax hasn't been fully verified, so check it opens before relying on it.

This is separate from a course's own decision log, which is a single running file per course tracking why-we-did-X across a semester.

### Task list

`Tasks.md` at the vault root holds a running, cross-course to-do list — separate from a course's own schedule or decision log, since those track what's *planned*, not what still needs doing. At the start of any session working in this vault, read it before starting the day's work and tell Lance what's still open, the same way `Log/` gets checked for recent context. Check items off (`- [x]`) rather than deleting them, so the list keeps a record of what got done; move long-done items into a dated note during an occasional cleanup pass rather than letting the open list grow without bound.

## Every session
<!-- TASK -->

1. Read this file, then `Tasks.md` and the most recent three to five notes in `Log/`. Tell Lance what's still open.
2. Match the request against "Skills in this vault." Skills installed in the Claude app trigger on their own.
3. When a class plan, assignment sheet, or due date changes, update that course's schedule and check the course home page's "This week and next" and "Course link" tables in the same pass.
4. Before committing new prose, run `ai-slop-check`.
5. If you changed anything Obsidian Publish serves, end with the bold Publish reminder.
6. Write a session log note in `Log/` before finishing.
7. Commit and push the vault so the GitHub site updates (see "GitHub site: commit and push before finishing").

### Adding a new course

Copy `Templates/Course Home Template.md` into a new `[Course code] - [Course title]/` folder. For each FAQ question, either link to an existing `Shared/` chunk or write a new course-specific chunk note next to the home page, then link it in. Add a link to the new course from [[Home]].
