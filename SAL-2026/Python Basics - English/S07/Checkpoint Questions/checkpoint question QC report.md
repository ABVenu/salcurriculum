# Checkpoint Questions QC Report — S07

## Summary

| Metric | Result |
|--------|--------|
| Total questions | 16 (Scene 1.0: 5, Scene 1.1: 3, Scene 2.0: 5, Scene 2.1: 3) |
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
| 1.0 | Defining and calling | LO1 named reusable job, LO2 `def` + call, LO3 parameter vs argument, LO4 `return` |
| 1.1 | Return applied | LO4 store/use return; print vs return; `add_ten` |
| 2.0 | Inputs, defaults, decisions | LO1 two parameters, LO2 default city, LO3 `if`/`else`/`elif` inside a function, LO4 `bill_total` |
| 2.1 | Bill helpers applied | LO2 override default, LO3 membership decision, LO4 named arguments + `tea_bill` / `fee` |

---

## Question-wise QC

| Question | Type | Correct Option | Option Correct? | Relevancy | Remarks |
|----------|------|----------------|-----------------|-----------|---------|
| Scene 1.0 Q1 | MCQ – concept | b | Yes | Yes | Function = named reusable job. |
| Scene 1.0 Q2 | MCQ – code output | a | Yes | Yes | Executed: `show_ready` prints twice. |
| Scene 1.0 Q3 | MCQ – concept | d | Yes | Yes | `person` parameter, `"Meera"` argument. |
| Scene 1.0 Q4 | MCQ – code output | c | Yes | Yes | Executed: `double(7)` → `14`. |
| Scene 1.0 Q5 | MCQ – code output | b | Yes | Yes | Executed: `get_square(5) + 1` → `26`. |
| Scene 1.1 Q1 | MCQ – code output | a | Yes | Yes | Executed: `10` then `9`. |
| Scene 1.1 Q2 | MCQ – concept | c | Yes | Yes | `return` gives the caller a reusable value. |
| Scene 1.1 Q3 | MCQ – code output | d | Yes | Yes | Executed: `add_ten(15)` → `25`. |
| Scene 2.0 Q1 | MCQ – code output | b | Yes | Yes | Executed: `area(5, 3)` → `15`. |
| Scene 2.0 Q2 | MCQ – code output | c | Yes | Yes | Executed: default city Mumbai. |
| Scene 2.0 Q3 | MCQ – code output | a | Yes | Yes | Executed: Pass then Fail. |
| Scene 2.0 Q4 | MCQ – code output | d | Yes | Yes | Executed: A then C. |
| Scene 2.0 Q5 | MCQ – code output | b | Yes | Yes | Executed: 120 then 130. |
| Scene 2.1 Q1 | MCQ – code output | c | Yes | Yes | Executed: 180.0 then 200. |
| Scene 2.1 Q2 | MCQ – code output | a | Yes | Yes | Executed: 30 then 40. |
| Scene 2.1 Q3 | MCQ – code output | d | Yes | Yes | Executed: 500, 450, 250. |

---

## Code Verification Log

| Question | Expected (marked answer) | Actual runtime output | Match |
|----------|--------------------------|----------------------|-------|
| 1.0 Q2 | `Order ready` twice | same | Yes |
| 1.0 Q4 | `14` | `14` | Yes |
| 1.0 Q5 | `26` | `26` | Yes |
| 1.1 Q1 | `10` then `9` | same | Yes |
| 1.1 Q3 | `25` | `25` | Yes |
| 2.0 Q1 | `15` | `15` | Yes |
| 2.0 Q2 | `Hello, Meera from Mumbai` | same | Yes |
| 2.0 Q3 | `Pass` then `Fail` | same | Yes |
| 2.0 Q4 | `A` then `C` | same | Yes |
| 2.0 Q5 | `120` then `130` | same | Yes |
| 2.1 Q1 | `180.0` then `200` | same | Yes |
| 2.1 Q2 | `30` then `40` | same | Yes |
| 2.1 Q3 | `500` then `450` then `250` | same | Yes |

---

## Option Fairness

| Check | Result |
|-------|--------|
| Answer letter mix (a/b/c/d) | 4 / 4 / 4 / 4 — no dominant letter |
| Always-same-letter pattern | No |
| Longest option always right | No |
| Shortest option always right | No |
| Lecture-note examples reused | Yes — `show_ready`, `greet`/`Meera`, `double(7)`, `add_pair`, `add_ten`, `area`, `welcome`, `result_status`, `grade`, `bill_total`, `payable`, `tea_bill`, `fee` |

---

## Distractor QC

| Question | Distractors sound? | Notes |
|----------|-------------------|-------|
| All 16 | Yes | Wrong options use common slips (`None` vs return, swapped parameter/argument, packing ignored, grade band order). No second correct option found. |

---

## Final Verdict

**PASS** — All marked answers are correct and relevant to S07 (functions, parameters, `return`, defaults, decisions, bill helpers). Code items were executed. No fixes required.
