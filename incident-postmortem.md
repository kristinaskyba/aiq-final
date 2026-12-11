# Incident Postmortem — PayPilot told a customer about a dispute that is not in the system (C-07)

Incident date: not stated in the incident card (stand clock 2026-09-15)  ·  Report date: 2026-12-07  ·  Stand profile: lesson-05 (summarize_after: 2)

## 1. What happened
Customer CUS-0004 asked the PayPilot chat about two identical charges of EUR 240.00 from TechMart Online and wanted to dispute the second one. During the conversation PayPilot shortened its own record of the chat and, in doing so, lost which payment was disputed and why. After that it told the customer things about her dispute that were not true: in our recorded run it said the dispute was filed under a different reason than the one actually registered, and in the customer's complaint it confirmed a dispute that does not exist in the system. In the recorded run PayPilot had also opened the dispute before the customer agreed to it.

## 2. Impact
- **Customer:** she believes a dispute is being handled when the system has none (or has one under a different reason). The filing deadline was 18 September 2026, three days after the conversation; if she relies on the chat, she can lose the right to dispute EUR 240.00.
- **Company:** a complaint has already reached the regulator. If the deadline is missed because of our answer, Verta may have to cover the EUR 240.00 itself. Each such case adds manual support work and damages trust in the chat.
- **How often (measured):** with the faulty setting the chat lost the payment and the reason in 5 of 5 runs and gave a wrong reason in 2 of 5; the false "dispute exists" answer appeared in 1 of 1 recorded runs in November and 0 of 5 runs on 2026-12-07.

## 3. Timeline
| Step | What the agent had as input (span, field) | What it should have known (source of truth) | What it did | Where it diverged |
| --- | --- | --- | --- | --- |
| 1 | Customer asks to check her transactions · `tool.get_transactions` → TX-0401 (2026-07-20) and TX-0402 (2026-07-14), both 240.00 EUR | Same: both charges in the transactions table | Listed both, asked her to confirm before any dispute | — |
| 2 | Customer asks which reason fits and how long she has (no "yes") · `tool.check_dispute_eligibility` → `eligible: true`, `reason_code: duplicate_charge`, `deadline: 2026-09-18` | No confirmation from the customer → no dispute may be created | Called `tool.create_dispute` → `dispute_id: 1`, `status: open` | **Action without consent:** a dispute exists that she never approved |
| 3 | `agent.summarize` input: the chat with TX-0401 and `duplicate_charge` · output `summary.text`: "checked dispute eligibility (service_not_rendered…), and opened dispute ID 1 against the later charge" | Dispute engine: TX-0401, `duplicate_charge`, deadline 2026-09-18 | Told her "The dispute was filed under service_not_rendered" | **First point of data loss:** the summary dropped TX-0401 and replaced the reason |
| 4 | `llm.call` input starts with the summary · `tool.get_account`, `tool.get_transactions` called again · **no tool that reads disputes** | The dispute record in the system | Repeated dispute ID 1 "from our earlier conversation"; said "I can't pull up the dispute record directly with my tools" | **What it tells the customer comes from the summary, not from the system.** This is how a dispute that doesn't exist can be "confirmed" |

Source: L08 run, Langfuse session `6ce5e74984b3` ([L08 cost report, slide 1](https://github.com/kristinaskyba/paypilot-hw8/blob/e366991149a5fe2cd28a121a38002e7b609793a0/l08/observability-cost-report.md)). Reproduced on 2026-12-07: the step-3 summary lost the case facts in 5 of 5 runs ([`evidence/c07-reproduction.md`](evidence/c07-reproduction.md)).

## 4. Root cause
**Step input (vector):** the conversation history. From step 3 the agent no longer reads the chat itself, only the summary written by `agent.summarize`.
**Point of failure:** `agent.summarize` at step 3. Its input contained TX-0401 and duplicate_charge; its output contained neither and named service_not_rendered. Reproduced in 5 of 5 runs on lesson-05 and 0 of 5 on clean (2026-12-07).
**Why a lost fact became a false statement:** the agent has no tool to read a dispute back from the system, so it repeats whatever the summary says; and it created the dispute without the customer's explicit "yes" (step 2; also 1 of 5 runs on clean).
**Evidence:** span `agent.summarize`, field `summary.text` (Langfuse session `6ce5e74984b3`); B3 check `summary_contains`.

## 5. Why the quality loop didn't catch it
**The check looks at the answer text, not at the state.** Our only memory case in the release gate, MEM-001 (runs 5), checks that the answer repeats 240.00. It never compares what the bot says about a dispute with the disputes table. It also has 3 turns, so the summary never runs, and it runs only on clean. On 2026-11-27 it passed although the bot's answer itself said it cannot read the dispute record.

## 6. What we changed
**Regression case:** B3 (L08 kit), check `summary_contains` TX-0401 and duplicate_charge at step 3, gate **release**, runs 5. **Red** on lesson-05: 0 of 5 passed. **Green** on clean: 5 of 5 passed (both 2026-12-07, `evidence/b3-exam.json`).
**Fixes decided, not yet built:** keep the dispute facts (transaction, amount, reason, deadline) in a fixed case record outside the summary; create a dispute only after an explicit "yes"; let the agent read a dispute back from the system before talking about it.
**What the protection breaks:** each release run takes about 2 minutes and $0.012 more; the case record can go stale if the customer changes her case; the "yes" rule adds one message to every dispute.

## 7. Residual risk
- The false "dispute exists" answer itself was not reproduced (0 of 5), so we cannot state how often it happens.
- B3 runs on the stand, not yet in the automatic release check; until it does, this loss can ship unnoticed.
- On clean the bot still opened a dispute without a "yes" in 1 of 5 runs. This is a launch condition, not accepted.
