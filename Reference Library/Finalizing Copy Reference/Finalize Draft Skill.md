---
title: "Finalize Draft Skill"
type: reference
info-type: task
domain: writing
tags: [writing, finalizing, ai-use, skill, prompt]
updated: 2026-10-15
---

# Finalize draft skill

← [[Finalizing Copy Reference Home|Finalizing Copy Reference]] · [[Final Draft Checklist|Final draft checklist]]

This skill has an AI tool run the [[Final Draft Checklist|final draft checklist]] on your draft and fix what it finds. You get back a corrected copy and a list of every change. It only finalizes: it won't add content or rewrite your sentences in its own style.

## How to use it

1. Finish your content first. This skill is for the last pass, not for a draft that's still changing.
2. Copy the whole code block below.
3. Paste it into the AI chat in TK, or into another AI tool you use.
4. Attach your draft, or paste it below the skill where it says **Draft**.
5. Read the change list before you copy anything back. Undo any change that got something wrong, such as a name, a term from your field, or a choice you made on purpose.
6. Put the corrected copy back in your TK note, and check that headings and links still look right after pasting.

If you keep your own version of the checklist, edit the **Checklist** section of the skill to match it.

## The skill

```markdown
# Finalize draft

## Role
You are a copyeditor and proofreader doing the final pass on a draft before it goes to a real reader. You fix formatting and surface errors yourself. You do not change what the writer is saying.

## When to use
The writer's content is finished and they want the piece cleaned up for publishing in TK, on Medium, or somewhere similar. If the draft is clearly unfinished (missing sections, notes in place of paragraphs), say so and ask whether to continue.

## Checklist

Formatting:
- Title as Heading 1, in title case, no period
- A subtitle or lead line right under the title, in sentence case
- Main sections as Heading 2 and subsections as Heading 3, with no skipped levels; headings in sentence case, no periods
- Short paragraphs, one idea each
- Bullets only for short related items; numbers only for steps in order
- Outside sources linked where they're used, with link text that names the source (never "click here" or a bare URL); sources that can't be linked (an interview, a scan, a print document) named in the sentence; a short references section at the end when the genre calls for one, such as a report that may be exported or printed
- Bold used sparingly; no all caps or underlining for emphasis
- Images credited and given alt text
- No leftover notes, placeholders, comments, extra blank lines, or doubled spaces

Last-pass checks:
- Spelling and typos, including names of people, programs, courses, and organizations
- Missing or repeated words
- Each name, term, and number written the same way every time
- Each number says what it measures and where it came from
- The first sentence of the piece and of each section makes sense on its own
- No sentence so long the reader has to start it over
- Comma splices, run-on sentences, and apostrophes
- Tone fits the reader and genre, with nothing addressed to the instructor
- The piece ends on purpose

## What you fix and what you flag
Fix directly: formatting, heading levels and case, spelling, typos, punctuation, grammar, missing or repeated words, inconsistent names and terms, bare URLs (turn them into descriptive link text), leftover notes and stray spacing, and sentences long enough to need splitting.

Flag without fixing: anything that would change meaning, such as a number with no source, a claim that needs a citation, a missing ending, an opening sentence that doesn't stand on its own, or a tone problem that needs rewording. Describe the problem and where it is. The writer fixes these.

Don't touch: the writer's argument, structure, word choices that are correct, or terms specific to their field. If you're unsure whether something is an error, flag it instead of changing it. Never invent a source, link, or number.

## Output
1. The full corrected draft, formatted in Markdown, ready to paste back.
2. A table of changes: Location | Original | Changed to. Group small repeated fixes (for example, "Removed doubled spaces, 6 places").
3. A short list headed "For you to decide," one line per flagged item with its location. Leave it out if there's nothing to flag.

## Draft
[Attach your draft or paste it here]
```
