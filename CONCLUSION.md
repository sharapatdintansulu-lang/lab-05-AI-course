# Lab 05 — Conclusion

<!--
Read this before you write.

This file is graded by your instructor, by hand, and it is worth 6 of the 15 points.

- Type it yourself. Do not use a chatbot, an AI assistant, an AI autocomplete or a "rewrite my
  text" tool for any part of it, not even for grammar. English that is plain and a little
  clumsy but yours is better than polished text that is not.
- Use your own numbers. Every number you quote must be one your own notebook printed. Copy
  the number exactly as it appeared. A number your notebook did not print is marked as wrong.
- Answer in your own words, about 80-200 words per question. A short answer that uses your
  numbers beats a long answer that could have been written by anyone.
- Delete these comment lines if you like. Keep the three headings and the last line.
-->

## 1. Which layer changed your results the most?

Give the numbers before -> after for that layer (correct / wrong / no answer, out of 20) and say
whether it changed what the agent *can do* or only what it *admits*. If no layer changed the
number of correct answers, say so and explain what the layers did change instead.

Layer 1 changed my results the most. Out of 24 questions, the bare agent had 16 correct, 4 wrong, 4 no answer and with layer 1 it had 18 correct , 6 wrong , 0 no answer. It is the only layer that raised the number of correct answers, so it changed what the agent can do, not only what it admits: after an "Unknown region" error the model could read the message and try again, and q23 and q24 went from no answer to correct. It did not fix everything, because q21 and q22 went from no answer to wrong, so wrong rose from 4 to 6. Layer 2 changed nothing: its row is identical to layer 1. Layer 3 only changed what the agent admits: correct stayed 18 and wrong fell from 6 to 4 because q18 and q22 became no answer.

## 2. One failure the full harness did not fix

Pick one question that the full harness (layer 3) still gets wrong or refuses. Give its id
(q01 ... q20). Open its trace in the notebook: at which step did it go wrong, and what did
the model do instead? Name one thing you would add to the harness, and what it would cost
(extra model calls, tokens, time, or a new way to fail).

I picked q18 - the fall in Jambyl's CPI between 2022 and 2025. With layer 3 it ends as UNVERIFIED, which counts as no answer. In the trace the first step was fine: get_series returned the yearly CPI values. It went wrong at the second step: the model called calculate with (16.1 - 10.6)/100 and got 0.055. A change in percentage points is just the difference, 5.5, so dividing by 100 was the wrong formula. Then it wrote ANSWER: 0.55, which is not even the number calculate returned. Layer 3 correctly rejected it because 0.55 is in no tool output, but the model repeated the same call, layer 2 stopped it and it gave the same answer again, so the harness refused instead of fixing it. I would add a sixth tool that computes percentage-point change and percent change in code, so the model does not write the formula. It would cost tokens on every model call, because the schema is in every prompt, and it adds a new way to fail: the model may pick the wrong tool or the wrong mode.

## 3. Workflow or agent for the monthly ranking?

Dala Insight wants to publish, every month, "which region is highest and which is lowest on one
indicator in one year". Would you ship the fixed workflow or the agent? Use the accuracy, the
number of model calls, the tokens and the time you measured in Part 1. Then say in one sentence
what kind of question would make you choose the other one.

I would use a fixed workflow. The monthly rating has a known structure, such as: one indicator, one year, the highest or the lowest indicator and it is precisely with such questions that the workflow works. In the first part, out of 15 questions with a fixed structure, the workflow provided 13 correct answers, 0 incorrect answers, and 2 answers without indicating the reason, while the agent without the workflow provided 9 correct answers, 2 incorrect answers, and 4 answers without indicating the reason. Both erroneous workflow responses were related to alias questions (q21, q22), which would not have been included in the monthly report, since Dala Insight can use its own region names from the dataset. Out of five ranking questions, the workflow provided correct answers to all of them, because to determine the “lowest” indicator, the code takes the last element from the ranked list, while the agent provided incorrect answers to both questions about the “lowest” indicator. In addition, the workflow requires fewer resources: 15 model calls versus 26, 3,852 tokens versus 19,835 - that’s 5 times fewer - and 19.1 s versus 89.0 s. I would choose an agent to handle open‑ended questions that require several stages and arithmetic calculations, such as determining the percentage change in an indicator in one region over two years - which cannot be done using a workflow.

---

I wrote this file myself, without any AI tool.
