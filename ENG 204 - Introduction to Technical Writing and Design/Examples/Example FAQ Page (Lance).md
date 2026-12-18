---
title: "Example research-based FAQ page"
type: reference
course: "ENG 204 Introduction to Technical Writing and Design"
term: "Fall 2026"
domain: teaching
tags: [teaching, eng-204, fall-2026, example, assignment-4, faq, research]
updated: 2026-11-10
---

# Example research-based FAQ page

← [[ENG 204 Home|Course home]] · [[Assignments/Assignment 4 - Research-Based FAQ Page|Assignment 4 sheet]]

> [!tip] How to use this example
> This page shows the shape of an Assignment 4 page on a topic from Dr. Cummings's own research, written for a different reader than yours. Your reader is a prospective student; this page's reader is a documentation team leader. Each sub-question below is one person's block, and each block has the same four parts: an answer, evidence, where the evidence stops, and what the reader can do with it.

## Parts of a good research Q&A

| Part | Job it does | In this example |
|---|---|---|
| Title | The big question, in the reader's words | "Is structured content worth the investment for AI?" |
| Reader and decision | Who it's for and what they're deciding | Team leaders deciding whether to restructure |
| Short answer | Answers the big question for someone who stops reading | "Probably, if you start small" |
| Sub-question (H2) | One piece of the reader's thinking, in reader order | Accuracy, then cost, then how to test |
| Answer block | 40–60 words that answer the sub-question on their own | The first paragraph under each H2 |
| Evidence | Two or more sources doing the work, linked in the sentence | The study table, the Shipman and Gloaguen paragraph, the pilot and Otterly paragraph |
| Where the evidence stops | What the sources don't prove | Preprints, one document type, no cost data |
| Application | What the reader can do next | The last paragraph or list in each block |
| Source list | Every source in one place | Bottom of the page |

---

# Is structured content worth the investment for AI?

*Written for documentation team leaders deciding whether to restructure their content for AI tools. Disclosure: Cyborgs Writing ran the pilot cited here with sponsorship from Precision Content.*

**Short answer:** Probably, if you start small. Structured documentation gives AI tools a modest accuracy gain, but building and maintaining the structure takes writer time, and AI can't do that part for you. Test on the content your AI tools use most before you commit to a full restructure.

## Will structuring our documentation make AI answers more accurate?

Probably, but expect a modest gain. Structuring documentation mostly helps an AI tool retrieve the right passage before it answers. In one 2024 study, splitting reports along their headings, sections, and tables raised correct answers from 50% to 53% and halved the number of chunks the system searched ([Yepes et al., 2024](https://arxiv.org/abs/2402.05131)).

| Study | What was tested | Result |
|---|---|---|
| [Yepes et al., 2024](https://arxiv.org/abs/2402.05131) | Financial reports split by structure vs. by word count | 53% vs. 50% correct, with about half the chunks |
| [Bhat et al., 2025](https://arxiv.org/abs/2505.21700) | Chunk sizes across several question datasets | The best size depended on the kind of question |
| Cummings, 2026 (Cyborgs Writing pilot, sponsored by Precision Content) | Six questions about Precision Content, with and without web search | Correct only when search found the company's structured page |

Taken together, structure helps most when chunks match the questions users ask, not when content is cut to a standard size. The evidence is still thin: two of these studies are preprints, the Yepes study tested one kind of document, and no study yet shows a return on restructuring a full documentation set.

For a documentation team, that points to a small start: restructure the content your AI tools draw on most, and shape its chunks around your users' real questions.

## What does structuring documentation cost a team?

The main cost is writer time: some up front, and more for maintenance afterward. People have resisted making structure explicit for decades because they pay the cost immediately and see the payoff later ([Shipman & Marshall, 1999](https://doi.org/10.1023/A:1008716330212)). Handing the work to AI doesn't remove that cost; it moves it somewhere else.

Shipman and Marshall found that users asked to declare what something was, or how it related to other things, often avoided the task or worked around it. The cost continues after launch. In a study of 2,303 context files written for AI coding agents, [Chatlatanagulchai et al. (2025)](https://arxiv.org/abs/2511.12884) found the files were maintained through constant small edits and grew harder to read over time. Shortcuts carry their own cost: AI-generated context files made agents perform slightly worse and raised computing costs by more than 20%, while files written by people improved results ([Gloaguen et al., 2026](https://arxiv.org/abs/2602.11988)).

None of these studies measured a documentation team's hours, and the two recent ones looked at files for coding agents, not user documentation.

For a documentation team, plan for maintenance as well as the initial build. Assign an owner, and have writers review any structure an AI tool proposes.

## How can a team tell whether structuring is working?

Ask an AI tool a fixed set of real user questions before and after you restructure, and compare the answers. A 2026 pilot used this test to show that AI answers about Precision Content were correct only when the tools found the company's own structured page, which pinpointed what to fix next (Cummings, 2026).

In the pilot, the same six questions asked without web search produced invented answers, such as made-up lists of information types. With search turned on, the answers were accurate, but every outside source the tools found was old, so the gap was independent sources, not accuracy. What you measure matters too. A 2026 study of LinkedIn content found almost no link between length and how often AI tools cited a piece (r = 0.03); the long-form, reference-style format predicted citation instead ([Otterly.ai, 2026](https://otterly.ai/blog/linkedin-ai-search-citations-study/)).

A small question set shows change for those questions only, and one pilot about one company doesn't establish a general method.

For a documentation team, the test takes four steps:

1. Pick 10 to 20 questions your users actually ask.
2. Ask each one with and without web search, and log the answers and the sources cited.
3. Restructure the content behind the weakest answers.
4. Ask the same questions again and compare.

## Sources

- Bhat, S. R., Rudat, M., Spiekermann, J., & Flores-Herr, N. (2025). [Rethinking chunk size for long-document retrieval: A multi-dataset analysis](https://arxiv.org/abs/2505.21700). arXiv preprint.
- Chatlatanagulchai, W., et al. (2025). [Agent READMEs: An empirical study of context files for agentic coding](https://arxiv.org/abs/2511.12884). arXiv preprint.
- Cummings, L. (2026). AEO accuracy tests for the Precision Content pilot [Unpublished]. Cyborgs Writing.
- Gloaguen, T., Mündler, N., Müller, M., Raychev, V., & Vechev, M. (2026). [Evaluating AGENTS.md](https://arxiv.org/abs/2602.11988). arXiv preprint.
- Otterly.ai. (2026, June 3). [1 in 8 social media AI citations point to LinkedIn](https://otterly.ai/blog/linkedin-ai-search-citations-study/).
- Shipman, F. M., & Marshall, C. C. (1999). [Formality considered harmful](https://doi.org/10.1023/A:1008716330212). *Computer Supported Cooperative Work*, 8(4), 333–352.
- Yepes, A. J., You, Y., Milczek, J., Laverde, S., & Li, L. (2024). [Financial report chunking for effective retrieval augmented generation](https://arxiv.org/abs/2402.05131). arXiv preprint.

%% ## For Lance (prep)
- Built 2026-11-10 for the Nov 10 class. Sources checked against kb2 notes; Shipman DOI and Otterly URL verified live.
- Cummings 2026 is unpublished, so it has no link. Students may ask; the honest answer is the assignment's rule: flag what you can't link.
%%
