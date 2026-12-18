---
title: "Content Rules — check-in interview notes"
type: chunk
info-type: reference
scope: course-specific
course: "ENG 498 Internship Incubator"
domain: teaching
tags: [teaching, eng-498, teamship, fall-2026, business-partner]
client: "Content Rules"
recording-date: 2026-09-15
updated: 2026-09-16
---

# Content Rules — check-in interview notes

← [[Content Rules|Content Rules]]

**Representative:** Leslie Farinella, President
**Interview type:** Check-in interview
**Date:** September 15, 2026
**Cycle:** Cycle 1

Full transcript: [[Content Rules Check-in Interview - Sept 15, 2026 Transcript|Content Rules check-in interview — full transcript]]

## Session summary

Farinella named the semiconductor client for the first time as a multi-billion-dollar company that has grown through acquisition, leaving each product line with its own siloed documentation. The conversation centered on why the client's content is invisible to AI: user manuals, application notes, and data sheets sit in poorly formed PDFs, while competitors already publish in HTML. Engineers, especially in China and Japan, increasingly search for parts through AI rather than a vendor's own site, so content that AI can't index risks losing sales outright. The team also pushed Farinella on measurement, on AI risk, and on how a firm the size of Content Rules gets read into the client's existing AI tooling.

## Ideas that came up

Farinella distinguished machine readability from ordinary content quality — the client's tech docs are roughly on par with competitors, but code snippets pasted in as screenshots and tables with merged or mid-table header rows make the content unreadable to an indexer even when the writing itself is fine. She reframed the client's SEO problem as AEO or GEO: answer-engine optimization built around question-and-answer pairs an AI can lift into a summary, rather than keyword placement for a search crawler. On risk, she rated the stakes as reputational rather than physical — a chip is a commodity part, so a customer who hits bad or missing documentation is more likely to walk to a competitor than to be harmed. On measurement, she flagged that the client's current JIRA-ticket cycle-time metric penalizes writers for delays caused by the product team, and that a real metric needs to separate writing time from waiting time, and to weigh cycle time against quality rather than optimizing cycle time alone.

## Interesting moments

Farinella described the client's existing AI infrastructure in some detail — an agentic platform (Vercel), a multi-model access tool, and Cursor for coding — and the story of a project that got shut down company-wide the same day someone used a personal Claude account instead of the sanctioned one. She was blunt about budget: cost is not the constraint for a company this size, and a two-million-dollar estimate barely registers next to the sales at stake. She also sized the conversion problem concretely: forty million pages of legacy PDF content, with a planned pilot of roughly two hundred documents from one source system to build what she called "Conversion Factory 1.0" before scaling.

## Student questions

Students asked whether the client is behind competitors or simply catching up now, which Farinella confirmed as behind — competitors already publish in HTML, some with JavaScript. They asked what she saw as the hardest content problem to solve, and returned more than once to the PDF-to-HTML conversion process itself, asking her to walk through the technical steps. One student asked about cost versus time as the client's real priority; Farinella redirected to cycle time and, separately, visibility to AI as the two metrics that actually matter, since content that doesn't get indexed produces no return regardless of what it cost to produce. Another asked whether client employees are trained in prompt engineering or AI workflow integration, which led Farinella to describe uneven internal AI fluency despite the enterprise tooling in place.

## Points of friction

The client's product lines came from a long acquisition history, so tools differ by system (FrameMaker, Flare, DITA-based Pixie, Word), and each produces HTML with a different underlying structure — a problem for whoever has to standardize styling across the site. Farinella said the client has deliberately decided not to force everyone onto one authoring tool right now, since that migration alone would take about a year; the near-term plan is a conversion pipeline that normalizes outputs from each source system instead. She also raised a tension the team hasn't yet had to resolve: PDF isn't going away, since engineers still need it for formal spec files, so the deliverable is parallel HTML and PDF rather than a full replacement.

## Follow-ups for the team

Lance's debrief after the interview pushed the team to keep sharpening their "core insight" — the reframed version of the client's problem, distinct from the client's own framing — before moving into possible solutions, and to identify additional experts worth interviewing. He also said he'd send the team links to the agentic infrastructure and AI coding platforms Farinella mentioned (Vercel, Cursor), and reminded the group to log GivePulse hours, including make-up hours from the previous week.
