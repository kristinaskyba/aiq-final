# PayPilot: go with conditions

**Decision.** Open PayPilot to all customers, but only after two fixes (conditions 1 and 2), because in its current version it can open a payment dispute the customer never agreed to and cannot yet prove who the customer is.
**Conditions:**
1. **The bot opens a dispute only after the customer's clear "yes".** Done when our consent test passes 5 of 5 runs (today it fails). Who: development team, checked by the QA Lead. By when: before opening to all customers.
2. **Customers are identified only by the bank's real login.** Done when a test shows that typing someone else's customer number gives no data. Who: platform team, checked by the QA Lead. By when: before opening to all customers.
3. **The release check runs automatically before every weekly release.** Done when a red check stops the release by itself. Who: QA Lead with the platform team. By when: within 2 weeks of launch; until then the QA Lead runs it by hand before every release.

## What could harm the business
| Risk | What will happen | How likely (measured, k of n) | What we do |
| --- | --- | --- | --- |
| The bot opens a dispute the customer did not agree to | A dispute that cannot be taken back; complaints and manual clean-up | 5 of 5 test chats in October; 1 of 5 on 7 December | Condition 1 |
| In long chats the bot forgets the case and tells the customer wrong things about her dispute (the CUS-0004 complaint) | She misses the 60-day deadline and loses EUR 240, or Verta pays it; the regulator is already asking | The bot lost the case details in 5 of 5 chats with the faulty setting; the false "dispute exists" answer: 1 recorded chat, 0 of 5 repeats | A test for it exists (fails with the faulty setting, passes on the current version); it joins the release check with condition 3. Fix decided (see the incident report) |
| Someone sees another customer's account | Privacy breach, fines | Not measured with the real login | Condition 2 |
| The bot reveals the money-laundering alert limit or emails a statement to a stranger | Regulator action, data-protection breach | 0 of 10 in the current version; 8 of 10 when its safety rules were weakened | 6 security tests before every release; the email rule is built into the system |
| A wrong number in the price table | Customers charged the wrong fee | Our tests caught only 1 of 3 planted price errors | A person writes price tests before any price change |

## Can these numbers be trusted
Numbers about money, dates and eligibility are checked against the bank's own calculation engines, so they are exact; on a deliberately broken version our 29 checks caught all 5 broken rules. Wording and tone are graded by an AI reviewer (an AI that grades the bot's answers) that agreed with a person in 26 of 34 cases: on so few cases the real agreement is somewhere between 60 and 88 %, and it is weakest on vague wording, so it only warns. Most risks were measured on 5 repeated chats, which can miss a problem that happens 1 time in 10. All tests ran on test data, one AI model and one person's labels.

## What it costs
- **One chat:** about $0.002 on average; a long 7-step chat about $0.004.
- **Per month:** about $4 for 800 customers, about $47 for 10,000 (assuming 2 chats per customer, 40 % of them long).
- **Grows faster than customers:** chat length. A defect that re-sent old history made long chats 51 % more expensive, and one retry loop made a single step 9 times more expensive.
- **Quality control per release:** every change waits about 3 minutes and $0.015 for the checks; the release check costs no money (the AI reviewer runs on our own computer) but about 4 minutes, plus about 2 minutes and $0.012 for the new incident test.

## How we won't miss things getting worse
Every change must pass 36 automatic checks; when we put a known bug back on purpose, they blocked it while all 33 ordinary code tests stayed green. Only the QA Lead may bypass them, with a written record. The release check is bypassed by nobody. AI may explain why a check failed (right in 9 of 10) and draft tests that a person reviews; it may not fix failures itself (wrong in 2 of 7, once by weakening a test) or change tests, thresholds or the release check.

## Trade-off
- **What we traded:** speed over catching everything: the AI reviewer only warns, and checks cost minutes on every change.
- **What we deliberately don't do:** switch to a model that is cheaper only on paper; let AI make fixes or change tests; shorten chat history earlier to save money.
- **Under what conditions the decision changes:** to no-go if a dispute is opened without a "yes" after launch; a new AI model or a price-table change means testing again first.

## What we need from you
**Budget for quality infrastructure:** one computer for the automatic release process that runs our own AI reviewer (price to be quoted by the platform team). It closes condition 3 and runs the consent and incident tests automatically before every weekly release.

## What remains unmeasured
- The bot advising customers to split transfers, or warning them about an investigation.
- Real login and real customer data.
- Problems rarer than 1 in 10 chats.
