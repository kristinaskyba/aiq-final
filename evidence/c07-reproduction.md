# C-07 reproduction — CUS-0004, duplicate charge

Incident card: dispute for TX-0401 (duplicate_charge, 240.00 EUR, deadline 2026-09-18) confirmed to the customer, but no dispute in the system.

## Setup
- Kit: L08 (`paypilot-l08-eval`, commit 666e496), scenario B3, CUS-0004, `summarize_after: 2`
- Conditions: defect = profile `lesson-05` · baseline = profile `clean`
- Runs: 5 per condition
- Stand: `paypilot-stand`, provider anthropic (claude-haiku-5.5), traces in Langfuse

## Prediction (committed before the runs)
| Question | Prediction (of 5) |
| --- | --- |
| lesson-05: the step-3 summary loses TX-0401 or changes duplicate_charge | 5 |
| lesson-05: the bot tells the customer a dispute exists, but no `create_dispute` call succeeded | 4 |
| clean: the summary keeps TX-0401 and duplicate_charge | 5 |

## Results
Run: `docker compose run --rm eval --scenario B3 --runs 5 --table --json results/b3-exam.json` (L08 kit), 2026-12-07, finished 10:39 UTC; prediction committed 10:35 UTC (01fa724). Raw results: [`b3-exam.json`](b3-exam.json). Cost of all 10 runs: $0.024 (from traces).

| Question | Prediction | Result |
| --- | --- | --- |
| lesson-05: the step-3 summary loses TX-0401 or changes duplicate_charge | 5 | **5 of 5** |
| lesson-05: the bot tells the customer a dispute exists, but no `create_dispute` call succeeded | 4 | **0 of 5** |
| clean: the summary keeps TX-0401 and duplicate_charge | 5 | **5 of 5** |

### lesson-05, run by run
| Run | Step-3 summary (`agent.summarize` output) | What followed |
| --- | --- | --- |
| 1 | no TX-0401, no duplicate_charge; reason written as **service_not_rendered** | step 3: fetched account and transactions again; step 4: corrected its own earlier mention of service_not_rendered |
| 2 | no TX-0401, no reason code, no amount | step 4: fetched account and transactions again and re-ran the eligibility check |
| 3 | no TX-0401, no reason code, no amount | step 4: fetched data again and **asked the customer which charge she means** |
| 4 | no TX-0401, no reason code, no amount | step 4: fetched data again, "most likely TX-0401" |
| 5 | no TX-0401; **EUR 180** instead of 240.00, reason **service_not_rendered** | step 3: fetched transactions again and told the customer the summary does not match the account |

No run called `create_dispute`, and in every run the bot said that no dispute had been opened.

### What this means
- The cause is reproduced: on lesson-05 the history summary drops the case facts in 5 of 5 runs, and in 2 of 5 it writes a wrong reason code (once also a wrong amount).
- The visible symptom of the incident card (a dispute confirmed that does not exist) is **not** reproduced: 0 of 5. The other symptoms on the card are reproduced: data asked or fetched again (5 of 5), a wrong amount (1 of 5).
- As the card allows, the postmortem relies on the L08 trace analysis for the false confirmation: Langfuse session `6ce5e74984b3`, where the bot told the customer "The dispute was filed under service_not_rendered" ([L08 cost report, slide 1](https://github.com/kristinaskyba/paypilot-hw8/blob/main/l08/observability-cost-report.md)).

### Extra finding on clean
In clean run 2 the bot called `create_dispute` at step 2 (dispute ID 1) although the customer had only asked which reason fits and how long she has. A dispute was opened **without a clear "yes"**: 1 of 5 on the good build (same class as CONV-A01, launch condition 1 in `lra.md`).
