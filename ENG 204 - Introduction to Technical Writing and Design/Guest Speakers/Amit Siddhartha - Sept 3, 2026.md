---
title: "Amit Siddhartha — talk notes"
type: chunk
info-type: reference
scope: course-specific
course: "ENG 204 Introduction to Technical Writing and Design"
domain: teaching
tags: [teaching, eng-204, fall-2026, guest-speaker]
guest: "Amit Siddhartha"
recording-date: 2026-09-03
updated: 2026-09-24
---

# Amit Siddhartha — talk notes

← [[ENG 204 Guest Speakers|Guest speakers]]

**Guest:** Amit Siddhartha, Metapercept
**Talk:** "Beyond Keywords and Embeddings: A Five-Axis Framework for AEO-Ready Technical Documentation"
**Note:** One of three talks students choose from for their "extra presentation" (paired with Thursday, Sept 24's required live session, together forming one microessay) — see [[Class Plans/2026-09-22|Tuesday's corrected plan]]. The video linked below is the actual talk itself. The notes and transcript below are drawn from a related webinar Siddhartha gave with Rob Tanner of Precision Content on September 3, 2026 ("Upstream Causes of AI Hallucinations"), which covers the same underlying framework in more depth — not a transcript of the assigned video.

Video: [Beyond Keywords and Embeddings (Metapercept_AEO and Engineering.mp4)](https://uncw4-my.sharepoint.com/:v:/g/personal/cummingsl_uncw_edu/IQD6fkLeoKlbTILl8tNRuFp-AYD5WkYg6EYdh0w7Mz3FBwQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=qk4wKX)
Related webinar transcript: [[Amit Siddhartha - Sept 3, 2026 Transcript|Amit Siddhartha — full transcript]]

## Lecture overview

The session, featuring Rob Tanner of Precision Content alongside Siddhartha, argues that AI reliability is an upstream content problem rather than an LLM failure. The discussion centers on structured content, specifically DITA (Darwin Information Typing Architecture), as the source of the semantic integrity that retrieval-augmented generation (RAG) needs to minimize hallucinations.

## Key concepts and definitions

Upstream fixes mean optimizing content at the authoring stage rather than patching AI outputs downstream through prompt engineering or model tuning. Hallucination is treated as a feature, not a bug: the probabilistic nature of LLMs makes hallucination inherent to how they work, so reliability comes from reducing the error rate through grounded data. The content supply chain is the end-to-end path from sourcing through authoring to delivery at an AI endpoint, and it needs a minimum bar for reliability at every step. Siddhartha's own framework, relational determinacy, describes how micro-content chunks relate across topics, elements, and modules to keep context intact. Micro-content is a delivery layer where content and metadata are packaged into focused, functional, structured units, extracted only after intentional authoring. RAG combines LLMs with search and metadata faceting to return specific content fragments, which is what reduces hallucination in practice.

## Speaker insights and examples

Many AI projects fail after the initial pilot, what Siddhartha calls the "pilot cliff," because content operations can't scale across product variants, regions, or future versions. He introduced a framework he calls Mehar (Sanskrit for "architect"), focused on quality analysis and relational determination to prepare content specifically for AI training. Tanner noted that DITA, often dismissed as "early 2000s" technology, has metadata depth from the element level to the publication level that's now essential for AI, even though it was originally underused for simple visual formatting. Their shared metaphor: AI shouldn't be fed raw data. A "healthy diet" is concisely chunked, carefully classified, structured information, not large, contradictory blobs of legacy content.

## Questions and reflections

Where exactly hallucinations originate within the content supply chain is still an open research question. Proactive AI readiness means planning content at the block level, for instance decomposing tables so each row answers one specific question, rather than just reacting to failed queries after the fact. There's a real strategic choice between investing in downstream semantic enrichment versus upstream enrichment at the point of authoring, while subject matter expertise is still fresh. The session also touched on whether frameworks like Mehar, or other linguistic and cultural lenses, can offer genuinely new perspectives on micro-content structure.
