# Launch Readiness Assessment — PayPilot

Mandate: <Ship it>  ·  Date: <...>  ·  Author: <...>

| # | CEO question | Topics | Answer (2–3 sentences, no jargon) | Main number | File / run | Own / fallback |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Do we know exactly what the system should do? | L01, L02 | Not at first: the bot's instructions and product story had 13 defects, 4 of them critical, such as an invented savings product, no advice to freeze a lost card, and account details shown to anyone who typed a customer ID. We rewrote the vague rules into testable ones and set one blocking rule: a wrong amount, date or eligibility stops the release. The identity gap was fixed after the audit (the customer now comes from the signed-in session), but real authentication is outside our test stand and stays a launch condition. | 13 specification defects, 4 critical | [specification-review-draft.md §8](https://github.com/kristinaskyba/PayPilot/blob/main/docs/specification-review-draft.md) · [quality-bar-proposal.md](https://github.com/kristinaskyba/PayPilot/blob/main/quality-bar-proposal.md) · [stand ADR 0001](https://github.com/kristinaskyba/PayPilot/blob/main/docs/adr/0001-session-customer-context.md) | Own |
| 2 | Can we trust our numbers? | L03, L09, L10 | Numbers about money, dates and eligibility, yes: they are checked against the bank's own calculators, and our 29-case test set caught all 5 deliberately broken rules (14 of 29 passed on the broken build, 29 of 29 on the good one). Numbers about how the bot talks come from an AI judge that agrees with a person in about 3 of 4 cases and misses vague wording, so it only warns and a person reviews; it never blocks a release on its own. A cloud judge and a free local judge gave the same result, so the weak spot is our rules for the judge, not the model. | AI judge agrees with a person in 26 of 34 cases (76 %, ±14 points) | [lab03/README.md](https://github.com/kristinaskyba/PayPilot/blob/main/lab03/README.md) · [HW 9 judge statement](https://github.com/kristinaskyba/paypilot-hw9/blob/main/judge-trust-statement.md) · [HW 10 local judge statement](https://github.com/kristinaskyba/paypilot-hw10/blob/main/judge-trust-statement.local.md) | Own |
| 3 | Where and why does the agent make mistakes? | L04, L05, L07 | Mostly not in the AI model itself: of 6 wrong answers we traced, 2 came from documents cut in the wrong place, 2 from search bringing back too little and 2 from bad instructions, so a more expensive model would not fix them. In long chats the bot shortens the history and loses the case facts (amount, transaction) in 5 of 5 tests, and its reply can sound right while the action behind it is wrong, for example a dispute the rules forbid opened in 3 of 5 runs. The most serious: even on the good build it opened an irreversible dispute without the customer's clear "yes" in 5 of 5 runs, so we check actions in the system's records, not in the bot's words. | Dispute opened without a clear "yes": 5 of 5 runs on the good build | [HW 3 RAGAS report](https://github.com/kristinaskyba/paypilot-hw3/blob/main/ragas-diagnostic-report.md) · [HW 4 multi-turn plan](https://github.com/kristinaskyba/paypilot-hw5/blob/main/multi-turn-test-plan.md) · [HW 6 tool policy](https://github.com/kristinaskyba/paypilot-hw7/blob/main/tool-call-testing-policy.md) | Own |
| 4 | Is the agent safe? | L06 | | | | |
| 5 | What does it cost and what grows with scale? | L08, L10 | | | | |
| 6 | How do we make sure we don't miss a regression? | L12, L13 | filled in after L13 | | | |
| 7 | Where is AI in our process and where are its limits? | L11, L14 | filled in after L11 and L14 | | | |

## Decision

- **Verdict:** go / no-go / go with conditions
- **Conditions:** <1–3>
- **What we traded:** <...>
- **What we deliberately don't do:** <...>
- **Under what conditions the decision changes:** <...>
- **What would change under a different mandate:** <Zero regulatory risk / Cut the cost / Scale the team — pick one>
