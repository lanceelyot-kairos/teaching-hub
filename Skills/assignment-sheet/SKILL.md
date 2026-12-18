---
name: assignment-sheet
description: "Write or restructure a student-facing assignment sheet organized by information types. Use this skill whenever Lance asks to create a new assignment, revise an existing one, or produce a structured assignment sheet Trigger phrases include: \"write an assignment sheet,\" \"create an assignment for,\" \"draft the instructions for,\" \"restructure this assignment,\" \"turn this into an assignment sheet,\" or when Lance describes a deliverable and asks for something students can follow. The information types are a writing discipline — they do not appear as visible labels in the student-facing output. Reusable sections are flagged as Loop components."
---

---
name: assignment-sheet
description: >
  
---

# Assignment Sheet Skill

## What an assignment sheet is

An assignment sheet is a student-facing document that does three things: explains
why the work matters, describes what the finished product looks like, and gives
students enough guidance to move forward without hand-holding every decision.

A good assignment sheet reads like a knowledgeable colleague explaining a project,
not a contract. It uses "you" language, names the intellectual work students are
doing, and trusts students to make choices within clear boundaries.

The information types below are a writing and organizing discipline for the author.
They do not appear as visible headers in the finished document. Their job is to
ensure each section is doing one thing well — not mixing explanation with instruction
or criteria with encouragement.

---

## The information types for assignment sheets

These six types map the content an assignment sheet needs. Not every assignment
requires all six. If a type genuinely has nothing to contribute, omit it.

| Type | Job it does | How to recognize it | Student-facing heading |
|---|---|---|---|
| **Concept** | Explains why the assignment exists and what understanding it builds | Answers "why does this matter?" — connects to course goals, professional contexts, or intellectual purpose | *Why this assignment matters* or *What you're building* |
| **Reference** | States facts students need to orient themselves | Tools, frameworks, key terms, document specs, group/individual designation | *What you need to know* or woven into other sections |
| **Principle** | Advises on what makes this work succeed or fail | Guidelines, design choices, warnings about common mistakes, "focus on X not Y" | *What makes this work* or *Keep in mind* |
| **Process** | Describes how the work develops over time | The developmental arc — how early work feeds later work, how stages build on each other | *How this unfolds* or *The arc of this project* |
| **Criteria** | Lists verifiable completion requirements | Discrete, checkable items; not sequential; used for self-assessment | *Completion checklist* |
| **Delivery** | Specifies where, how, and when to submit | Platform, file naming, folder location, deadline | *How to submit* — flag as `[COMPONENT]` when reusable |

**On Tasks:** Traditional assignment sheets often describe a process and mistake it
for instructions. Ask yourself: *can a student actually do this step, or are you
just describing what doing it looks like?* Sequenced how-to steps belong in
supplementary instruction documents, not the assignment sheet itself. If you find
yourself writing numbered steps, consider whether you're writing a task guide that
should live separately — linked from the assignment sheet rather than embedded in it.

---

## Writing constraints

Address students directly in second person throughout. Never use "students will"
in student-facing text.

Write the Concept section first, even if it appears second or third in the final
document. If you cannot articulate why the assignment exists in one clear paragraph,
the assignment isn't ready to be written.

Keep Principle content in second person imperative: "Choose a scenario that reveals
assumptions" not "Students should choose scenarios that reveal assumptions."

Keep Criteria as discrete, verifiable items. If an item requires interpretation to
assess, it belongs in Principle, not Criteria.

Flag any section that is likely identical or near-identical across assignments with
a `[!NOTE]` callout block and label it `(Component)`. Common candidates: Delivery
instructions, portfolio labeling conventions, source documentation requirements.
These are Loop component candidates.

Do not write a Criteria item that restates a Principle. Principles guide choices;
Criteria confirm completion.

Avoid hollow significance claims at the end of paragraphs ("...reflecting your
growth as a communicator," "...demonstrating your understanding of the material").
Let the assignment's purpose speak through its description.

---

## How assignment sheets fit the course arc

Each assignment sheet is a node in a sequenced course. ENG 412 assignments build
toward the study abroad portfolio: Friction Analysis → Document Analysis → Cultural
Persona. Each sheet should make the connection to that arc visible — not as a
disclaimer, but as genuine orientation for why this particular work comes now.

When writing a new sheet, identify where it sits in the arc first. What did students
just finish? What will they carry from this assignment into the next one? The
Portfolio Note section (if present) is where this connection lives.

---

## How to build the assignment sheet

1. Confirm the assignment's purpose, deliverable format, tools or platforms, group
   or individual designation, and where it sits in the course arc.

2. Write the Concept section first. One to two paragraphs answering: why does this
   assignment exist, what will students understand or be able to do that they
   couldn't before, and how does it connect to professional or course contexts?

3. Identify any Reference content students need to orient themselves — key terms,
   frameworks, tools, document specs. Decide whether this material warrants its own
   section or can be woven naturally into Concept or Principle.

4. Write the Principle section. These are the two to four guidelines that distinguish
   strong work from weak work on this particular assignment. Be specific. "Focus on
   depth over breadth" is more useful than "do your best work."

5. Write the Process section only if the assignment has a genuine developmental arc —
   stages that build on each other over time. If the work is essentially a single
   act of production, omit this section.

6. Write the Criteria section as a checklist of discrete, verifiable items. For any assignment with a written deliverable, include the item "Final pass done with the [[Final Draft Checklist|final draft checklist]] (or the [[Finalize Draft Skill|finalize draft skill]])" (both live in `Reference Library/Finalizing Copy Reference/`). Each
   item should be completable by the student and assessable by the instructor
   without interpretation.

7. Write the Delivery section. Check whether any part of it is identical to other
   assignments. If so, format it as a `[!NOTE]` component block.

8. Read the finished sheet as a student encountering the assignment for the first
   time. Ask: do I know what I'm making, why it matters, what good looks like, and
   how to submit it? If any of those answers is missing, locate the gap and fill it.

---

## Component block format

Use this format for any section that is a Loop component candidate:

```
> [!NOTE] Portfolio Delivery (Component)
> Save your completed work in your Portfolio folder, labeled [filename].
> Include your name and date in the top right corner of the document.
> Submit the link in the assignment form by [deadline].
```

The `(Component)` label in the title makes it findable when scanning the document
and signals to Lance that this block can be promoted to a Loop component.

---

## Output format

Produce a single student-facing markdown document. Use H2 headings for major
sections. Do not label sections with information type names. Use second person
throughout. End with the Delivery section or a Portfolio Note if the assignment
feeds into a larger portfolio arc.

Suggested section order (adapt as the assignment requires):

1. Opening — assignment title and one-sentence orientation
2. Why this matters (Concept)
3. What you need to know (Reference, if warranted as a standalone section)
4. What you're making (deliverable description, format, scope)
5. How this unfolds (Process, if warranted)
6. What makes this work (Principle)
7. Completion checklist (Criteria)
8. How to submit (Delivery — flag as component if reusable)
9. Portfolio note (optional — connects to course arc)