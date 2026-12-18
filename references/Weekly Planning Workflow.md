---
title: "Weekly planning workflow"
type: reference
info-type: process
domain: teaching
tags: [teaching, agents, workflow, weekly-plan]
updated: 2026-11-24
---

# Weekly planning workflow

[[Home|← Teaching Hub]]

What to do, in order, whenever Lance plans an upcoming week for a course. This is the single home for weekly planning — `AGENTS.md` points here rather than restating any of it.

A week produces two things for students:

- **A structured weekly plan**, posted wherever the course's students read announcements. The platform is currently TK; platform-specific rules are gathered in step 5 so they can be swapped without touching the rest of this file.
- **A weekly email**, sent from Lance's UNCW address, used when the week needs a direct nudge rather than a page students have to visit.

Built from how Week 2 and Week 3 of ENG 204 actually got done — treat it as the checklist, not the ENG 204 specifics baked into it.

## 1. Confirm what the week actually covers

Identify the two class days (or one class day plus an async day) the week spans, and what's already decided for each — a theme, a reading, an activity — versus what still needs to be worked out. Don't start drafting posts before the class plans themselves exist; the class plan is the source of truth everything else gets built from.

## 2. Write or finish the class plan notes first

For each class session in `Class Plans/`:

- Use `Templates/Class Plan Template.md` if the note doesn't exist yet.
- Run new prose through `ai-slop-check` (or `revise-draft`) before committing.
- If the session has a Gamma slide deck, add a `**Slides:**` line under `**Theme:**` once the deck is generated — draft the Gamma prompt in chat and get Lance's review before calling Gamma.
- Multi-step table cells need `**Bold label:**` plus `<br><br>` between steps, not bare bullets, and wikilinks inside a table cell need an escaped pipe (`[[Page\|Display]]`). Both are in `AGENTS.md` under standing rules.

## 3. Sync the schedule and the home page

In the same pass as any class plan change:

- Update `[Course code] Schedule.md`'s row for that date (status, link).
- Check the course home page: the "This week and next" table on a dashboard course, or the `[!tip] Next class` callout on the others. Due dates on the home page must match the assignment sheet and the schedule.

## 4. Check whether any course-facing reference pages need a new link

If the week's material draws on a reference set (like `AEO Reference/`) or introduces a new slide deck, confirm it's linked from `[Course code] Materials.md`, or wherever that course indexes its resources. Don't let a page go live without being discoverable from the course home.

## 5. Draft the structured weekly plan

Draft it in `Unpublished/[Platform] Weekly Posts/[Course code] Week [N] Post.md` (currently `Unpublished/TK Weekly Posts/`).

What the plan is for: it orients students for the week. It does not replace the class plan as where the real detail lives. Lance has flagged this directly — students will treat the weekly plan as the class plan if it reproduces too much, so summarize and link out rather than restate.

Structure, in order:

1. **The pinned links block.** Carry it forward from the prior week and update any link that's gone from "coming soon" to live. The semester's list grows, so treat it as current rather than fixed.
2. **This week's goals.** One short paragraph on what the week builds toward — goals, not a restatement of what happens each day.
3. **The day-by-day table.** One row per class day, plus a row per notable task on an async day, using the `○` event and `•` task rapid-log symbols a class plan uses. Each row links to that day's class plan rather than describing its content. Emphasize what's due and when, especially on an async day.

Then run `ai-slop-check` before treating the draft as final.

**Platform rules (TK, current).** TK allows only one pinned note, which is why the pinned links block opens every week's post instead of living somewhere permanent. TK doesn't resolve `[[wikilinks]]`, so link with full Obsidian Publish URLs (`https://publish.obsidian.md/cummings/...`). Re-verify every pinned URL against the file's current location rather than reusing last week's unchecked — reference material moving into `Reference Library/` subfolders already broke a link between Week 3 and Week 5.

**Before carrying anything forward, check the source is real.** Confirm a vault draft exists for the week immediately before this one, and that nothing changed between drafting and posting. If it's missing, or Lance mentions editing before he posted, ask him to paste what actually went out and save that to the vault before drafting the new week. Week 5 got drafted from a stale Week 3 pinned-links block because Week 4 was posted directly with no draft saved.

## 6. Draft the weekly email

Draft it in Apple Mail, from Lance's UNCW account, and leave it unsent for him to send. Apple Mail is the only place that address is reachable; it won't connect to Outlook.

When the prior week included an async day, cover these in order:

1. A reminder of the async day's work, linking that class plan, for anyone who hasn't finished it.
2. A restated attendance mechanism, if attendance comes from something other than being in the room.
3. What to be ready to discuss next session, linking that day's class plan.
4. A note that the week's plan is up, with both days' class plans linked directly in the email rather than only "see the weekly post."
5. Sign off "May You Be Well, Lance."

Hyperlink the link text rather than pasting raw URLs, and keep sentences grammatically complete. Draft it in chat for review first, same as any other student-facing writing.

## 7. Confirm with Lance before posting

Draft in chat or in the file, let him review, then he posts himself. Don't post on his behalf.

## 8. Save the actual posted version back to the vault

Once Lance posts, or pastes back what he actually posted if it differs, save that final text over the draft. This is what makes the carry-forward in step 5 reliable next week.

## 9. Log the session

Add a `Log/` entry per the session-log convention — what class plans and pages changed, and any open items (a pinned link still pending, a slide deck not yet made, a follow-up flagged for later).
