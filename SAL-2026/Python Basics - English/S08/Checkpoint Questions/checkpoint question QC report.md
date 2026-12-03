# Checkpoint Questions QC Report — S08

## Summary

| Metric | Result |
|--------|--------|
| Total questions | 16 (Scene 1.1: 5, Scene 1.2: 3, Scene 2.1: 5, Scene 2.2: 3) |
| Correct option verified | **16 / 16 Pass** |
| Relevancy to lecture topic | **16 / 16 Yes** |
| Code outputs executed & matched | **13 / 13 Pass** |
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
| 1.1 | `*args` and `**kwargs` | LO1 `*args` tuple, LO2 `total_marks` / `report`, LO3 `**kwargs` dict |
| 1.2 | Both together | LO4 `describe` / `pack_summary`; signature order |
| 2.1 | Built-ins | LO1 what a built-in is; LO2 list `insert`/`sort`/`reverse`, string `split`/`join`; LO3 tuple `count`/`index` |
| 2.2 | Mixed tools | LO3 set intersection; dict `get`; LO4 list + string + dict program |

---

## Question-wise QC

| Question | Type | Correct Option | Option Correct? | Relevancy | Remarks |
|----------|------|----------------|-----------------|-----------|---------|
| Scene 1.1 Q1 | MCQ – concept | b | Yes | Yes | `*args` → tuple of positional extras. |
| Scene 1.1 Q2 | MCQ – code output | a | Yes | Yes | Executed: 150 then 300. |
| Scene 1.1 Q3 | MCQ – code output | c | Yes | Yes | Executed: title plus `len(scores)` 3. |
| Scene 1.1 Q4 | MCQ – concept | d | Yes | Yes | `**kwargs` → dictionary of named extras. |
| Scene 1.1 Q5 | MCQ – code output | b | Yes | Yes | Executed: Mumbai, length 3. |
| Scene 1.2 Q1 | MCQ – code output | a | Yes | Yes | Executed: order, `(2, 3)`, tea. |
| Scene 1.2 Q2 | MCQ – code output | d | Yes | Yes | Executed: 35 then Pune. |
| Scene 1.2 Q3 | MCQ – syntax | c | Yes | Yes | Required, then `*args`, then `**kwargs`. |
| Scene 2.1 Q1 | MCQ – concept | b | Yes | Yes | Built-in = ready-made Python tool. |
| Scene 2.1 Q2 | MCQ – code output | c | Yes | Yes | Executed: coffee at index 1. |
| Scene 2.1 Q3 | MCQ – code output | a | Yes | Yes | Executed: sort then reverse. |
| Scene 2.1 Q4 | MCQ – code output | d | Yes | Yes | Executed: split list then dashed join. |
| Scene 2.1 Q5 | MCQ – code output | b | Yes | Yes | Executed: count 2, index 2. |
| Scene 2.2 Q1 | MCQ – set result | a | Yes | Yes | Executed: intersection values 3 and 4. |
| Scene 2.2 Q2 | MCQ – code output | c | Yes | Yes | Executed: Mumbai / not shared. |
| Scene 2.2 Q3 | MCQ – code output | d | Yes | Yes | Executed: dosa, PAID, 3. |

---

## Code Verification Log

| Question | Expected (marked answer) | Actual runtime output | Match |
|----------|--------------------------|----------------------|-------|
| 1.1 Q2 | `150` then `300` | same | Yes |
| 1.1 Q3 | `Unit Test` then `3` | same | Yes |
| 1.1 Q5 | `Mumbai` then `3` | same | Yes |
| 1.2 Q1 | `order` / `(2, 3)` / `tea` | same | Yes |
| 1.2 Q2 | `35` then `Pune` | same | Yes |
| 2.1 Q2 | `['tea', 'coffee', 'samosa']` | same | Yes |
| 2.1 Q3 | `[1, 2, 3, 4]` then `[4, 3, 2, 1]` | same | Yes |
| 2.1 Q4 | split list then `good-morning-mumbai` | same | Yes |
| 2.1 Q5 | `2` then `2` | same | Yes |
| 2.2 Q1 | `3` and `4` only | `sorted(inter)==[3,4]` | Yes |
| 2.2 Q2 | `Mumbai` then `not shared` | same | Yes |
| 2.2 Q3 | `dosa` / `PAID` / `3` | same | Yes |

---

## Option Fairness

| Check | Result |
|-------|--------|
| Answer letter mix (a/b/c/d) | 4 / 4 / 4 / 4 — no dominant letter |
| Always-same-letter pattern | No |
| Longest option always right | No |
| Shortest option always right | No |
| Lecture-note examples reused | Yes — `total_marks`, `report`, Meera/Mumbai student, `describe`, `pack_summary`, snack `insert`, sort/reverse, mumbai split/join, days tuple, set union lesson numbers, desk `bag` mix |
| Set print order | Scene 2.2 Q1 asks for values, not `print` of a set (avoids unordered repr) |

---

## Distractor QC

| Question | Distractors sound? | Notes |
|----------|-------------------|-------|
| All 16 | Yes | Wrong options mix `*args` with dicts, swap title/scores, treat `sort()` as `None` output, confuse `split`/`join`. No second correct option found. |

---

## Final Verdict

**PASS** — All marked answers are correct and relevant to S08 (`*args`, `**kwargs`, built-ins). Code items were executed. No fixes required.
