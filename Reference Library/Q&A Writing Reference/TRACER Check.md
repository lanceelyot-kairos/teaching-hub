---
title: "TRACER Check"
type: reference
info-type: task
domain: writing
tags: [faq, knowledge-base, revision, inference-gap, tracer]
updated: 2026-10-28
---

# The TRACER check: closing inference gaps

← [[Q&A Writing Reference Home|Q&A Writing Reference]] · [[Writing Tips by Information Type|Writing tips by type]]

An answer can be accurate and still lead an AI tool to the wrong answer. That happens when the answer leaves out how its facts connect, so the tool has to guess. The guess is called an inference, and the place where it happens is an **inference gap**. TRACER is an editing heuristic for finding those gaps. Scott Abel, content strategy evangelist at Heretto and CEO of The Content Wrangler, introduced it at LavaCon 2026 in his talk "A Knowing Glance, a Ring, and the Algorithm: Why AI Answer Engines Guess" ([watch the recording](https://lavacon.adobeconnect.com/pjdyh2m2axm5/)).

Abel describes **inference load** as a scale. When the actor, action, condition, and outcome are all stated, the load is low and the answer is explicit. Each one left out pushes the reader, or the AI tool, toward guesswork.

## What TRACER stands for

| Letter | Element | Ask of your answer |
|---|---|---|
| T | Tasks | What is the reader's actual goal? Often it's more specific than your heading (not just "add the certificate," but "add it without delaying graduation") |
| R | Roles | Who is allowed to do it? (any student, only declared students, non-degree students) |
| A | Actors | Who or what actually does each part: the student, an advisor, the department, mySeaport? |
| C | Conditions | When does this apply, when doesn't it, and when is it safe to take the next step? |
| E | Events | What happens when the reader acts, and what does that trigger? |
| R | Relationships | Does the answer say how all of these connect, such as which step depends on which condition? |

## Why it matters

Abel's example was a three-step procedure for rotating a security key: select Rotate, update the application with the new key, revoke the old key. The steps were fine. But a reader asking "What happens when I rotate the key?" gets no answer, and neither does an AI tool. It has to guess, and it guesses from whatever else it has seen, not from the documentation.

His TRACER rewrite was only a few sentences longer:

| Before | After |
|---|---|
| Rotate an API key | Rotate an API key **without interrupting service** (task) |
| — | An **organization administrator** can rotate an API key (role) |
| — | Selecting Rotate **creates a second active key**. The current key remains active until an administrator revokes it (event) |
| 1. Select Rotate. 2. Update the application with the new key. 3. Revoke the old key. | 1. Select Rotate. 2. Update the application to use the new key. 3. **Confirm the application is authenticating with the new key** (actor). 4. **After confirming,** revoke the old key (condition and relationship) |
| — | Revoking the old key immediately stops requests that use it (event) |

FAQ answers have the same problem. "Add the certificate in mySeaport" tells you what to click. It doesn't say who can do it, when it's too late, or what happens after you click Add Degree.

## Run the check

1. Pick one answer that failed or wobbled in the AI test.
2. Go down the TRACER table and mark each element as stated, missing, or unclear in your answer.
3. For each missing element, decide whether the reader needs it. If they do, add one sentence that states it plainly.
4. Ask a question your heading doesn't cover, such as "What happens after I submit?" or "Does this apply to me if I already graduated?" Check whether your answer now handles it.
5. Note which TRACER element was missing. You'll use that in the reflection at the bottom of your note.

> [!tip] Where to look first
> "Can I…?" answers usually skip the **condition**. "How do I…?" answers usually skip the **event**: what happens after the last step.
