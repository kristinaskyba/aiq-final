# aiq-final: PayPilot Launch Readiness Assessment

Final project of the course AI Quality Engineering (GoIT / Neoversity). Author: Kristina Nilsson.

## Documents
| File | For whom | What it is |
| --- | --- | --- |
| [`lra.md`](lra.md) | working table | Launch Readiness Assessment: seven CEO questions, one main number each, and the decision |
| [`board-brief.md`](board-brief.md) | CEO | answer to the CEO letter: go with conditions |
| [`incident-postmortem.md`](incident-postmortem.md) | Compliance | answer to the Compliance letter about customer CUS-0004 (incident C-07) |
| [`evidence-map.md`](evidence-map.md) | mentor, any reader | every number and claim of the brief and the postmortem, with a permalink |
| [`evidence/`](evidence/) | mentor | C-07 reproduction on 2026-12-07: prediction, results, raw runner output |
| [`answers.md`](answers.md) | mentor | answers to the mentor's questions (after the first iteration) |

## Homework repositories (all public)
| Lesson | Repository | Main document used here |
| --- | --- | --- |
| L01, L02, L03 | [kristinaskyba/PayPilot](https://github.com/kristinaskyba/PayPilot) | `docs/specification-review-draft.md`, `quality-bar-proposal.md`, `lab03/README.md` |
| L04 | [kristinaskyba/paypilot-hw3](https://github.com/kristinaskyba/paypilot-hw3) | `ragas-diagnostic-report.md` |
| L05 | [kristinaskyba/paypilot-hw5](https://github.com/kristinaskyba/paypilot-hw5) | `multi-turn-test-plan.md` |
| L06 | [kristinaskyba/paypilot-hw6](https://github.com/kristinaskyba/paypilot-hw6) | `security-red-teaming-log.md` |
| L07 | [kristinaskyba/paypilot-hw7](https://github.com/kristinaskyba/paypilot-hw7) | `tool-call-testing-policy.md` |
| L08 | [kristinaskyba/paypilot-hw8](https://github.com/kristinaskyba/paypilot-hw8) | `l08/observability-cost-report.md` |
| L09 | [kristinaskyba/paypilot-hw9](https://github.com/kristinaskyba/paypilot-hw9) | `judge-trust-statement.md` |
| L10 | [kristinaskyba/paypilot-hw10](https://github.com/kristinaskyba/paypilot-hw10) | `judge-trust-statement.local.md`, `model-selection-recommendation.md` |
| L11 | [kristinaskyba/paypilot-hw11](https://github.com/kristinaskyba/paypilot-hw11) | `ai-adoption-impact-report.md` |
| L12 | [kristinaskyba/paypilot-hw12](https://github.com/kristinaskyba/paypilot-hw12) | `eval-framework.md` |
| L13 | [kristinaskyba/paypilot-hw13](https://github.com/kristinaskyba/paypilot-hw13) | `docs/gate-policy.md`, `docs/gate-evidence.md` |
| L14 | [kristinaskyba/paypilot-hw14](https://github.com/kristinaskyba/paypilot-hw14) | `docs/self-healing-policy.md` |

Repository names follow my own numbering, not the GoIT homework numbers (until HW4), so the tables above and the links in `lra.md` name each source by its lesson.

## AI declaration
I used Claude (Anthropic) as an assistant for this final project. It read my homework repositories to spped up the process for the creating the text of the LRA rows, the decision block, the brief, the postmortem and the Evidence Map, and checked every Evidence Map link with a script. I chose the verdict, the launch conditions with their owners and deadlines, and the ask to the CEO; I wrote the C-07 prediction and committed it before I ran the reproduction myself; and I approved every text before it went into the repository. I also made it shorten answers to fit the template, and rename the link labels by lesson after I noticed that the homework numbers were mixed up. While checking its drafts against my files, it also corrected two of its own mistakes: the number of planted price errors our tests caught (1 of 3, not 0 of 3) and an inaccurate phrase about how often the AI judge disagrees with a person.
