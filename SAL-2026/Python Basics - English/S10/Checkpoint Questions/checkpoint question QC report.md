# Checkpoint Questions QC Report — S10

## Summary

| Metric | Result |
|--------|--------|
| Total questions | 24 (Scene 1.1: 5, Scene 1.2: 3, Scene 2.1: 5, Scene 2.2: 3, Scene 3.1: 5, Scene 3.2: 3) |
| Correct option verified | **24 / 24 Pass** |
| Relevancy to lecture topic | **24 / 24 Yes** |
| Code outputs executed & matched | **N/A** (theory session; no Python programs) |
| Out of syllabus | **None** |
| Notes-example reuse | **Yes (from lecture notes, as requested)** |
| Logical mistakes | **False** |
| Presentation mistakes | **False** |

| Rating | Score |
|--------|-------|
| Content Coverage | 5 |
| Creativity | 5 |
| Structural Adherence | 5 |
| No Logical Mistakes | True |
| No Presentation Mistakes | True |

---

## LO / Scene Coverage

| Scene | Topic | LOs covered |
|-------|-------|-------------|
| 1.1 | AI | LO1 AI meaning + spam example, LO2 traditional vs generative, LO3 label vs new text, LO4 classify calculator |
| 1.2 | Classify tools | LO4 face unlock, railway fare table; label vs paragraph |
| 2.1 | LLMs and prompting | LO1 what an LLM is + next-word, LO2 prompt, LO3 clearer prompt names, LO4 Kabir leave prompt |
| 2.2 | Prompt applied | LO4 databases rewrite; keep Reply B; next-word prediction |
| 3.1 | Token, temperature, hallucination | LO1 three terms, LO2 low vs high temperature + study-plan samples, LO3 bus-fare hallucination idea |
| 3.2 | Check a reply | LO3/LO4 Kabir demo: keep given facts, name hallucination, safe rewrite |

---

## Question-wise QC

| Question | Type | Correct Option | Option Correct? | Relevancy | Remarks |
|----------|------|----------------|-----------------|-----------|---------|
| Scene 1.1 Q1 | MCQ – concept | b | Yes | Yes | AI = judgement-like software; calculator is not. |
| Scene 1.1 Q2 | MCQ – knowledge | a | Yes | Yes | Spam filter labels. |
| Scene 1.1 Q3 | MCQ – concept | c | Yes | Yes | Rules vs new text; UPI vs chatbot. |
| Scene 1.1 Q4 | MCQ – application | d | Yes | Yes | Angry-review question → yes/no label. |
| Scene 1.1 Q5 | MCQ – classify | b | Yes | Yes | Calculator = traditional. |
| Scene 1.2 Q1 | MCQ – classify | a | Yes | Yes | Face unlock = labelling/recognising. |
| Scene 1.2 Q2 | MCQ – classify | c | Yes | Yes | Fixed fare table = traditional. |
| Scene 1.2 Q3 | MCQ – concept | d | Yes | Yes | Label vs generated paragraph. |
| Scene 2.1 Q1 | MCQ – concept | b | Yes | Yes | LLM continues text; not a live web copy. |
| Scene 2.1 Q2 | MCQ – knowledge | c | Yes | Yes | “The shop is” → likely `open`. |
| Scene 2.1 Q3 | MCQ – concept | a | Yes | Yes | Prompt is what you submit. |
| Scene 2.1 Q4 | MCQ – knowledge | d | Yes | Yes | Job, reader, length. |
| Scene 2.1 Q5 | MCQ – application | b | Yes | Yes | Kabir clearer leave prompt. |
| Scene 2.2 Q1 | MCQ – application | a | Yes | Yes | Databases rewrite from notes. |
| Scene 2.2 Q2 | MCQ – application | d | Yes | Yes | Keep Reply B; drop invented awards. |
| Scene 2.2 Q3 | MCQ – concept | c | Yes | Yes | Next-piece prediction. |
| Scene 3.1 Q1 | MCQ – concept | b | Yes | Yes | Token = small text piece, not a password. |
| Scene 3.1 Q2 | MCQ – concept | a | Yes | Yes | Temperature = how bold next-word picks are. |
| Scene 3.1 Q3 | MCQ – application | c | Yes | Yes | Formal leave → low temperature. |
| Scene 3.1 Q4 | MCQ – concept | d | Yes | Yes | Hallucination = confident unsupported claim. |
| Scene 3.1 Q5 | MCQ – knowledge | b | Yes | Yes | Low-temp study plan vs carnival sample. |
| Scene 3.2 Q1 | MCQ – application | a | Yes | Yes | Keep only given-fact sentence. |
| Scene 3.2 Q2 | MCQ – knowledge | c | Yes | Yes | ₹17 / 2019 fare → hallucination. |
| Scene 3.2 Q3 | MCQ – application | d | Yes | Yes | Safe rewrite from notes. |

---

## Option Fairness

| Check | Result |
|-------|--------|
| Answer letter mix (a/b/c/d) | 6 / 6 / 6 / 6 — no dominant letter |
| Always-same-letter pattern | No |
| Longest option always right | No (leave/database prompts padded so distractors are also long sentences) |
| Shortest option always right | No |
| Lecture-note examples reused | Yes — spam, face unlock, calculator, railway fare, “The shop is”, Kabir leave, databases rewrite, token example, study-plan temperatures, gold medal / ₹17 bus fare |

---

## Distractor QC

| Question | Distractors sound? | Notes |
|----------|-------------------|-------|
| All 24 | Yes | Wrong options mix traditional/labelling/generative, prompt vs reply, token vs password, temperature vs truth. No second correct option found. |

---

## Final Verdict

**PASS** — All marked answers are correct and relevant to S10 (AI, LLMs, prompting, token, temperature, hallucination). Theory-only; no Python to execute. No fixes required.
