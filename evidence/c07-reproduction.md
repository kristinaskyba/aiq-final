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
(filled in after the runs)
