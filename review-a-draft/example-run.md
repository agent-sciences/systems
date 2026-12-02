# Example run: Review a draft

> *Recorded on December 1, 2026. The first check sent the draft back with six objections. The second check accepted the revised review.*\
> **Recorded run:** Claude Fable 5.2 High · Subagents + counterfactual retry (claude.ai Auto) · ~14m · REJECT pass 1 → ACCEPT pass 2 · rev `bddb7579452c`\
> [← Back to workflow README](./README.md)

## Example input

**Draft text**

> RFC: To cut p99 checkout latency below 150ms without adding servers, our payment gateway will switch from synchronous fraud checks (currently 90ms p50, 220ms p99) to optimistic authorization: approve orders immediately, run fraud scoring asynchronously within 30 seconds, and auto-refund flagged orders before fulfillment. Because physical goods ship next-day, 30 seconds gives us ample margin, and we can reuse the same flow for instant digital gift cards by holding email delivery for 5 seconds while fraud runs. We will keep our existing 3x automatic retry loop (with 60ms timeout per attempt) on the synchronous payment processor call to maintain 99.99% availability.

## Final output — Verified review

Verdict: ACCEPT on the second pass. The first verification rejected the review with six objections; the review below is the revised version, which the second verifier accepted.

### Verified review

R1 = clarity and structure, R2 = evidence and edge cases, R3 = counterarguments and alternatives. All quoted text is verbatim from the draft.

#### Blocking issues

1. The gift-card hold is shorter than the draft’s own scoring bound, and the draft does not say whether a delivered code can be revoked. (R1, R2, R3)
- The draft promises to “run fraud scoring asynchronously within 30 seconds” but proposes “holding email delivery for 5 seconds while fraud runs”.
- It does not say whether the hold releases on a timer or on a verdict, so two implementers would build two different systems.
- If the hold is a fixed timer, any verdict that lands between 5 and 30 seconds is within spec yet arrives after the code is sent. “auto-refund flagged orders before fulfillment” then cannot apply, because delivery has already happened.
- All three reviewers treat a delivered code as irrecoverable. On that assumption the refund goes back to a possibly stolen card and the fraudster keeps the full face value.
- The draft says nothing about whether codes can be deactivated. If they can, the loss is limited to what is redeemed before deactivation. The RFC must state which case applies.
- It also does not say whether the code is shown on a confirmation page or in the account, which would bypass the email hold.
- Slow scoring is not random. It clusters in backlogs and outages, which attackers can time or cause (R2).
- “we can reuse the same flow for instant digital gift cards” carries a safety argument from a case with hours of slack to one that, on the timer reading, has negative slack (R1, R2).

2. The draft does not show the 150ms target is reachable, and a component it keeps can exceed the target on its own. (R1, R2, R3)
- The goal is “To cut p99 checkout latency below 150ms without adding servers”, but no current checkout p99 or per-component breakdown is given.
- The only figures are “(currently 90ms p50, 220ms p99)”. R1 notes it is unclear whether these describe the fraud check or checkout as a whole.
- Percentiles do not subtract: removing a component with a 220ms p99 does not lower checkout p99 by 220ms unless the same requests are slow in both (R2).
- The retained “3x automatic retry loop (with 60ms timeout per attempt)” has a worst case of 3 x 60ms = 180ms, or 240ms if “3x” means three retries after the first attempt. Both are over 150ms before backoff or any other work.
- One timeout already uses 60ms of the budget. If more than 1% of requests hit one, p99 is at least 60ms plus a successful attempt plus the rest of checkout. The draft gives no per-attempt timeout rate.
- “approve orders immediately” overstates the saving, because “the synchronous payment processor call” stays in the path and its latency distribution is not given (R1).
- Net effect: the project could take on the fraud exposure and still miss its latency goal.

3. The safety of the physical-goods flow rests on an undefined deadline, an undefined cutoff and no failure path. (R1, R2, R3)
- “within 30 seconds” has no stated status (hard deadline, percentile or average) and no supporting measurement of async completion times, queue lag or backlog behaviour.
- The draft never says what happens to an order whose scoring is late or whose scorer is down: hold, release or cancel. Fraud exposure during an outage is left to whoever writes the code.
- “Because physical goods ship next-day, 30 seconds gives us ample margin” compares the wrong intervals. The relevant deadline is the first irreversible fulfilment step (warehouse release, pick/pack, label purchase, third-party handoff), not carrier pickup.
- The sentence assumes every physical order ships next-day. Same-day, pickup or drop-ship orders would have far less margin.
- The comparison uses the nominal 30 seconds, not the failure case. A multi-hour scoring outage consumes the margin, and “before fulfillment” has no defined cutoff event to verify against.

4. Retry safety and the availability claim are both unsupported. (R1, R2, R3)
- The draft does not mention idempotency. A 60ms timeout does not prove the charge failed, so a retry after an attempt that actually succeeded risks a duplicate authorization or charge. The loop is described as “existing”, so this may already be handled, but the draft does not say.
- “to maintain 99.99% availability” is asserted with no per-attempt failure rate. Under independence, three attempts need a per-attempt failure rate of about 4.64% or lower (10% with four attempts); neither can be checked.
- Independence fails where it matters. If the processor is slow rather than down, all attempts time out together and load on it roughly triples (R2, R3).
- “maintain” implies a figure measured under the current flow, and the traffic mix may change under the new one. R2 assumes fraud is screened before the payment call today; if so, traffic that is currently rejected up front would start reaching the processor.
- The draft neither supports nor refutes that assumption. It says only “synchronous fraud checks” and never gives the order of the fraud check and the processor call. If the check already runs after the processor call, this part of the objection falls away.
- Refund calls for flagged orders are added to processor traffic in the new flow (R2).
- The sentence is disconnected from the rest of the argument: it is unclear whether it is a design decision, a constraint or a reassurance (R1).

5. The cost side of the trade is missing, so approvers cannot weigh it. (R2, R3, with R1 on terms)
- No fraud rate, flag rate or false-positive rate is given.
- Every false positive changes from a decline the customer can retry into an approved order that is later cancelled, with processor fees, support contacts and a visible charge on the statement.
- R3 argues that “approve orders immediately” gives card testers an instant signal that a stolen card is live.
- R3 also argues that stolen cards would reach the processor instead of being stopped beforehand. That holds only if the fraud check runs before the processor call today, which the draft does not say.
- Fraud rates measured under the current synchronous checks may understate exposure once approval is optimistic, because attacker behaviour changes (R2).
- Refund failures and chargebacks that arrive despite a refund are not covered.
- The cost per flagged order depends on whether funds are only authorized or also captured, which “optimistic authorization” and “auto-refund” leave ambiguous. “flagged” has no threshold and may mean an automatic verdict or a manual-review queue; a manual review cannot fit in 30 seconds.

#### Concrete recommendations

1. Add a latency budget. State current end-to-end checkout latency (p50, p99, p99.9) by component, where it is measured, and over what window. Include the processor call’s latency distribution and per-attempt timeout rate, including during incidents. Give the same provenance for “(currently 90ms p50, 220ms p99)” and say what it measures.
2. State the current order of the fraud check and the processor call, and the order in the proposed flow. Several fraud-exposure and traffic-mix arguments depend on it.
3. Add one table reconciling the four numbers: 150ms, 60ms times the number of attempts, 5 seconds and 30 seconds.
4. Specify the retry loop. Say whether “3x” is three attempts or three retries, whether there is backoff, how retries are made idempotent, and what happens when a timed-out attempt actually succeeded.
5. Back the availability figure or drop it. Say what “99.99% availability” is measured on and how, and show the per-attempt failure rate that produces it under the new traffic mix.
6. Gate gift-card release on the fraud verdict, not on a timer, and cover every delivery channel (email, confirmation page, account balance). R3 notes email is already outside the checkout latency path, so this costs no p99.
7. State whether an issued gift-card code can be deactivated after a flag. If it can, add revocation on flag and bound the loss as what can be redeemed before deactivation. If it cannot, say so, because the verdict gate is then the only control.
8. Add an explicit order state for physical goods: pending fraud verdict, then released, which fulfilment must check before its first irreversible step. Define that step and the minimum time to reach it for each fulfilment type.
9. Define “within 30 seconds” as a hard deadline or a named percentile, support it with measured or load-tested async completion times including under backlog, and write down the late-scoring and scorer-down behaviour.
10. Define the overloaded terms: “optimistic authorization”, “flagged”, “approve” (what the customer sees and whether it can be reversed), and “checkout latency”.
11. State authorize versus capture. Evaluate authorizing synchronously and capturing only after the verdict, so a flagged order is voided rather than refunded. R3 notes a void usually avoids unreturned fees, a visible charge and a multi-day wait for the customer.
12. Quantify the fraud trade. Give flag and false-positive rates with gift cards broken out, expected approve-then-cancel volume, refund-failure and chargeback handling, and the expected change in card-testing and acquirer fraud ratios.
13. Substantiate or restate “without adding servers”. Say whether it means no new hardware, no new cost or no new services, and list what the design adds: a queue, workers, a refund pipeline, reconciliation and an order state machine. Scoring compute still runs for every order.
14. Add an alternatives-considered section with a cost comparison against:
   - a hard deadline on the fraud check, with only low-risk orders falling through to the async path (R3 pairs this with running the check in parallel with the processor call; see tensions 1 and 6 for the limits of the parallel part);
   - starting scoring before the customer submits, or a fast synchronous rules check with the heavy model async;
   - one overall deadline on the processor call with a hedged second request, included only if the RFC shows how the hedge avoids double authorization and what it does to availability (see tension 3);
   - fixing or scaling the fraud service itself, starting from its full latency histogram. Two percentiles cannot show whether the problem is an anomalous tail or the bulk of the distribution.
15. Restructure the document (R1): problem statement with baseline; goal and measurement; physical-goods design with defined terms and failure paths; gift cards separately; the reconciliation table; explicit assumptions and non-goals.

#### Open tensions

1. Is removing the fraud check from the synchronous path necessary at all?
- R1 holds that removal is shown to be necessary, because 220ms alone exceeds 150ms, and only sufficiency is unproven.
- R3 holds that the draft shows neither. The median fits the budget, so the problem is the tail, and a deadline or parallel execution would bound it without removal.
- R2 holds that the post-change p99 cannot be computed from the numbers given either way.
- R1’s point that the 90ms/220ms figures may not even be fraud-check latency sits underneath all three positions. The component breakdown in recommendation 1 would settle this.
- Synthesis note on R3’s position: parallel execution alone does not bound anything. If 220ms is the fraud check’s p99, checkout p99 stays at or above 220ms. Only the hard deadline bounds it.
- Synthesis note on the tail: R3 reads a p99 at 2.4 times the median as pointing to a specific tail cause. The two figures cannot establish that. As an illustration only, a lognormal fitted to 90ms and 220ms would put roughly 9% of checks above 150ms and roughly 39% above 100ms. If the real distribution looks like that, a deadline would send a substantial share of orders to the async path.

2. Repair this design or reconsider the approach?
- R1 and R2 largely accept optimistic approval and ask for definitions, data and failure paths.
- R3 argues simpler designs would capture most of the latency win while leaving far fewer orders approved unscored, and that the draft’s design exposes 100% of orders to post-approval reversal.
- The same split applies to “without adding servers”: R1 wants the constraint clarified, while R3 wants it challenged by costing the async build and expected losses against fixing or scaling the fraud service.

3. Keep the retry loop or replace it?
- The draft keeps it for availability. R1 and R2 treat it as unreconciled and want data; R2 notes its effect on p99 depends on a timeout rate nobody has stated.
- R3 would replace it with an overall deadline (it suggests 120ms) plus a hedged request, which it says bounds the tail by construction.
- Latency and availability pull against each other. R2 points out that at the 4.64% per-attempt failure limit, far more than 1% of requests would carry a 60ms timeout. That holds only if failures show up as timeouts rather than fast errors, which the draft does not say.
- Synthesis note on availability: under the same independence assumption, two attempts reach 99.99% only if the per-attempt failure rate is 1% or lower, against about 4.64% for three.
- Synthesis note on duplicates: a hedge deliberately sends a concurrent second payment call, which is the duplicate-authorization risk in blocking issue 4. With the same idempotency key the processor may reject or collapse the second call, removing the hedge’s benefit; with different keys, double authorization returns.
- Synthesis note on load: R3 criticises retries for multiplying load on a slow processor, but hedging also adds load in that condition. No reviewer weighed the two.

4. Gift cards: fix in place, split out, or exclude?
- R3 says verdict-gating is simple and removes the race, but also calls gift cards the product least suited to this flow.
- R1 wants gift cards in a separate section or a separate RFC so the design gets its own review.
- Verdict-gating conflicts with “instant”: a code may wait up to 30 seconds, or indefinitely during a scoring outage.
- Whether 5 seconds is adequate in practice is unresolved. R2 notes it is about 23 times the synchronous p99, which suggests safety, but the draft budgets about 136 times for the async path, which suggests either unexplained padding or an expected long tail.
- How much is at stake depends on whether codes can be revoked, which no reviewer considered.

5. Fail closed or fail open when scoring is late or down?
- R3 recommends failing closed, so a fraud-service outage delays shipments instead of shipping fraud.
- R1 asks only that the choice be made explicitly. R2 notes that attackers can time or cause backlogs, which favours failing closed.
- No reviewer quantified the cost of failing closed: delayed shipments and withheld gift cards for every customer during an outage. The RFC owner needs to make this call with outage-duration data.

6. Some proposed alternatives conflict with concerns raised elsewhere in the reviews. (synthesis note)
- Running fraud in parallel with the processor call (R3) means the processor is called before a verdict exists. If the fraud check runs before the processor call today, that reproduces the exposure R2 and R3 object to in the draft. If it already runs after, nothing changes on this point.
- Authorize-then-capture (R3) lowers the cost per flagged order but does not remove the instant live-card signal to card testers.
- Pre-submit scoring, a fast synchronous rules check, and fixing or scaling the fraud service can each keep some or all enforcement ahead of the processor call, if that is where it sits today. The rules check keeps only part of it.
- Pre-submit scoring has its own gap: R3 says most fraud inputs are known before submit, not all, and the reviews do not say what the remainder is.

#### Verification summary
- Quotes: all 33 quoted passages (25 distinct) match the draft by exact substring check, and the verifier found no claim attributed to the draft that it does not make.
- Arithmetic: every figure reproduced, including the 180/240ms retry worst cases, the 1% / 4.64% / 10% per-attempt failure caps, and the 23x, 136x and 2.4x ratios.
- Simulations (400k requests):
  - Removing a 220ms-p99 component cut total p99 by only 153ms when the components were independent.
  - Correlated timeouts at a 4.64% failure rate dropped availability to 95.3%.
  - Under a backlog still within the 30-second spec, 83% of verdicts landed after a 5-second timer.
- Counterfactuals: the recommendations held under flipped premises (fraud check already after the processor call, “3x” meaning three retries, revocable gift-card codes, scorer outage under verdict-gating).
- What the first pass rejected: unconditional claims about fraud-check ordering and gift-card irrecoverability, an unsupported “specific tail cause” inference, a false “only alternative” claim, and unflagged weaknesses in the parallel-execution and hedging alternatives. All six were fixed in the revision.
- Not checked: neither verifier saw the three angle reviews (not in their allowed inputs), so attributions to R1, R2 and R3 were not independently verified.

Execution note: Step 1 ran as three isolated parallel subagents, Step 2 as one fresh subagent, and Step 3 as a fresh independent subagent on each pass (the second saw neither the first review nor the first verdict). The one retry resumed the original Step 2 subagent rather than a fresh one, so it could revise its own draft given only the verdict and objections.

## Single-prompt output

**Model:** Claude Fable 5.2 High

**Prompt**

> Review this draft. Give actionable feedback on clarity, evidence and risks, support the findings with quotations, and identify uncertainties.
>
> Draft text: RFC: To cut p99 checkout latency below 150ms without adding servers, our payment gateway will switch from synchronous fraud checks (currently 90ms p50, 220ms p99) to optimistic authorization: approve orders immediately, run fraud scoring asynchronously within 30 seconds, and auto-refund flagged orders before fulfillment. Because physical goods ship next-day, 30 seconds gives us ample margin, and we can reuse the same flow for instant digital gift cards by holding email delivery for 5 seconds while fraud runs. We will keep our existing 3x automatic retry loop (with 60ms timeout per attempt) on the synchronous payment processor call to maintain 99.99% availability.

**Verdict:** the approach is plausible for physical goods, but the draft is not ready to approve. Its latency math does not close, the gift-card flow contradicts the draft's own numbers, and the retry loop carries a double-charge risk it never addresses.

## Main findings

1. **The retry loop can break the latency target.** The draft promises "p99 checkout latency below 150ms" but keeps a "3x automatic retry loop (with 60ms timeout per attempt)". Three attempts at 60ms is 180ms worst case from the processor call alone, or 240ms if "3x" means three retries after the first try. The draft gives no timeout rate, so nothing shows this stays out of the p99.
   - *Fix:* add a latency budget per checkout step, plus the processor call's latency distribution and timeout rate.

2. **The gift-card hold is shorter than the fraud deadline.** Scoring runs "asynchronously within 30 seconds", yet gift cards are released after "holding email delivery for 5 seconds". Any score that lands between 5 and 30 seconds arrives after the code is delivered. A refund then returns the money while the fraudster keeps a spendable code.
   - *Fix:* release the email on the fraud verdict, not a timer. Hold or route to review if scoring times out, and add the ability to deactivate issued codes.

3. **Physical-goods safety rests on timing, not a gate.** "Because physical goods ship next-day, 30 seconds gives us ample margin" holds only when scoring is healthy. The draft does not say what happens if scoring is backlogged or down, or whether orders reach the warehouse before the verdict.
   - *Fix:* require a fraud-cleared status before release to fulfillment, and state whether a scoring outage fails open or closed.

4. **Retrying a payment call after a timeout risks duplicate charges.** A 60ms timeout does not mean the attempt failed; the processor may have completed it. The draft mentions no idempotency keys, backoff or circuit breaker, and retries triple the load when the processor is slow.
   - *Fix:* specify idempotency and backoff, and show the data behind "99.99% availability", which is asserted without support.

5. **"Auto-refund" may be the wrong remedy.** Refunding implies the charge was captured. If you authorize synchronously and capture only after the fraud verdict, a flagged order becomes a void, which is typically cheaper and clears faster for the customer.
   - *Fix:* state whether "approve" means authorized or captured, and compare void with refund.

## Clarity

- **Naming:** "optimistic authorization" suggests the card authorization is deferred, but the processor call stays "synchronous". "Deferred fraud screening" would be more accurate.
- **Undefined terms:** "approve orders immediately" (what does the customer see?), "flagged" (what threshold, and is there manual review?) and "before fulfillment" (which event?).
- **Structure:** the first sentence carries the goal, constraint, baseline and mechanism in about 50 words. Split it into goal, current state and proposal.

## Missing evidence

- Current end-to-end checkout p99 and its breakdown. The draft gives only the fraud-check figures ("90ms p50, 220ms p99"), which shows removing the check is necessary, not that it is sufficient.
- Flag rate and false-positive rate. These determine how many customers see a confirmed order cancelled.
- Expected change in fraud losses and refund costs, especially for gift cards.
- Alternatives considered, such as running fraud in parallel with the processor call under a bounded wait, or keeping gift cards and other high-risk orders synchronous.
- A rollout plan: shadow mode, success metrics and a kill switch.

## Uncertainties

- **Processor latency:** I can't tell whether 150ms is reachable at all. Card authorizations often take hundreds of milliseconds, so a 60ms timeout may fire on most healthy requests. Your processor's numbers settle this.
- **Async scoring time:** today's 220ms p99 suggests 5 seconds is usually enough. But the draft itself only commits to 30 seconds, and behavior under backlog is unknown.
- **Other uses of the fraud score:** if it drives step-up authentication such as 3-D Secure, or other pre-authorization decisions, it cannot move after approval.
- **Refund economics:** fee treatment, and whether card-network fraud monitoring counts refunded fraud, vary by processor. I'm not certain how yours handles either, so confirm with them.
- **"Without adding servers":** scoring still needs the same compute plus a queue and workers. The draft should say whether existing capacity covers that.
