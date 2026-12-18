---
name: class-plan
description: "Write or revise a class plan note for one session, and sync everything a change to it touches — the course schedule, the home page, the slide link. Also files post-class reflections into a plan after a session has met. Use when Lance says \"write the plan for Thursday,\" \"draft Tuesday's class,\" \"revise the Oct 6 plan,\" \"add a slide deck to that class,\" \"here's how class went today,\" \"file my reflections,\" or hands over loose notes right after teaching. For an emailable weekly summary use weekly-plan; for the whole week's sequence including the student-facing weekly post, see references/Weekly Planning Workflow."
---

# Class plan

<!-- CONCEPT -->

A class plan is the note for one class session, and it's the source of truth every other page is generated from — the schedule row, the home page spotlight, the weekly post, the weekly email. That's why writing one is never just writing one file: a plan that's correct while the schedule and home page still show the old version is worse than no plan, because students read the pages rather than the plan.

This skill holds the procedure. The standing rules it has to obey (nothing due during a break, the home page is the student's front door, table-cell formatting) live in `AGENTS.md`, which is read every session; the reasoning behind them is in `references/Standing Rules Archive.md`. (Split out of `AGENTS.md` 2026-11-24.)

## Skill contract
<!-- REFERENCE -->

Job: Write or revise one class plan note, sync the pages it affects, and file post-class reflections.

Startup reads: the course's `[Course code] Schedule.md`, the course home page, and `Templates/Class Plan Template.md` for a new note.

Information types: Concept, Reference, Principle, Process, Task.

Version: 1.0

**One note per session.** One file per Tuesday/Thursday meeting in `[Course] - .../Class Plans/`, never one per week, even though `weekly-plan` is named for a week. Name it by date: `Class Plans/2026-08-20.md`.

**Class plan frontmatter**

```yaml
title: "[Course code] — [Date]"
type: class-plan
course: "..."
date: YYYY-MM-DD
day: Tuesday | Thursday
week: [number]
status: planned | confirmed
theme: "..."
domain: teaching
tags: [...]
updated: YYYY-MM-DD
```

**Schedule status values**, used in a `[Course] Schedule.md` row:

| Value | Means |
|---|---|
| `Projected` | General topic only, no class plan note yet. Most rows start here. |
| `Planned` | A real class plan note is written and linked in that row. |
| `Async` | No classroom meeting, but there's assigned work, described in the class plan. Don't name the reason for the instructor's absence on a public schedule — just that class won't meet. |
| `No class` | An official break. Nothing meets, nothing's due. |

This vocabulary is separate from a class plan note's own `status: planned | complete`, which tracks whether that one session is upcoming or finished.

## Rules for the pages a plan touches
<!-- PRINCIPLE -->

**The schedule and the home page spotlight are maintained by hand.** They're plain markdown rather than a live query, because Publish doesn't support Bases or Dataview. Nothing re-renders on its own, so syncing is part of writing the plan rather than separate maintenance to remember later.

**Draft a Gamma prompt in chat before generating.** Lance wants to see and adjust the actual slide content, not receive a finished deck.

**Never store a generated weekly view.** The per-class notes are the single source of truth; a weekly email or post is a view of them, composed on the spot.

**Reflections stay free of student-identifying detail**, even inside a `%%` comment block that Publish doesn't render.

## Writing or revising a plan
<!-- PROCESS -->

1. **Start the note.** Use `Templates/Class Plan Template.md` if it doesn't exist. Fill the frontmatter above.
2. **Draft the session.** Write every visible part in second person to the student, or plain third person describing the activity. Anything for Lance goes in the `%% %%` block. Multi-step table cells use `**Bold label:**` plus `<br><br>`; wikilinks in a table cell need an escaped pipe.
3. **Check the load.** Total the time blocks and leave real slack — at least 10 minutes unscheduled, or one block marked optional. Lance's plans run overpacked and he doesn't catch it while planning. Flag a tight plan in the `%%` block rather than quietly packing it.
4. **Run the slop check** on new prose before committing.
5. **Add the slides line**, if there's a deck: `**Slides:** [Day 1 deck](https://gamma.app/docs/...)` directly under `**Theme:**`.
6. **Update the schedule row** for that date: date, day, theme, status, a link to the note.
7. **Update the home page.** On a dashboard course (ENG 204), that's the "This week and next" table — bold the next class and cover through the next due date — plus the "Course link" table. On other courses, if this plan is now the next upcoming session, update the "Next class" callout:

   ```
   > [!tip] Next class
   > **[[Class Plans/2026-08-20|Thursday, August 20 — Welcome & orientation]]**
   ```

   Use the plan's date and theme as the link text and replace what was linked before. Leave the home page alone for a past session, or a future one that isn't next. A styled link, not an embed — a transcluded class plan didn't read well on the page.
8. **Check due dates match** across the home page, the assignment sheet, and the schedule.
9. **End with the Publish reminder**, since class plans are served.

## Filing post-class reflections
<!-- TASK -->

Lance hands these off casually right after class, as loose spoken or typed notes per course: what got added on the fly, what worked, what to change next time, what got cut and why.

1. **Find the right file by date first, day-of-week second.** Today's reflection may have no plan note of its own, since classes only meet on the course's actual days. File it against the most recent plan that already met, not a same-week note for a day that hasn't happened. Confirm the date and day in that note's frontmatter before writing.
2. **Append inside the existing `%%` block.** Most notes already have a `## How it went` heading from the template; add there rather than opening a second comment block. If there isn't one, add `%% ## How it went ... %%` at the end of the file.
3. **Tie each note to the specific activity or time slot it concerns.** "The mind map activity has room to grow: extend it with X" rather than "the mind map activity could be improved." Use "next time this class runs" language when it reads as a standing improvement rather than a one-off.
4. **Don't invent outcomes.** If he says something "went pretty well" with no detail, write that plainly rather than padding it.
5. **One file per course**, in the same pass. Don't bundle two courses' reflections into one note.
6. **If he reports something was cut**, revise the visible plan to match what actually ran.
