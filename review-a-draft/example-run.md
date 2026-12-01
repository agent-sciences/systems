# Example run: Review a draft

> *Genuine recorded run (n = 1, 2026-12-01, condensed for readability). Counterfactual check triggered a live retry (REJECT pass 1 → ACCEPT pass 2).*  
> **Recorded run:** Claude Fable 5.2 High · Subagents + counterfactual retry (claude.ai Auto) · ~14m · REJECT pass 1 → ACCEPT pass 2 · rev `bddb7579452c`  
> [← Back to workflow README](./README.md)

## Example input

**Draft text**

> RFC: To cut p99 checkout latency below 150ms without adding servers, our payment gateway will switch from synchronous fraud checks (currently 90ms p50, 220ms p99) to optimistic authorization: approve orders immediately, run fraud scoring asynchronously within 30 seconds, and auto-refund flagged orders before fulfillment. Because physical goods ship next-day, 30 seconds gives us ample margin, and we can reuse the same flow for instant digital gift cards by holding email delivery for 5 seconds while fraud runs. We will keep our existing 3x automatic retry loop (with 60ms timeout per attempt) on the synchronous payment processor call to maintain 99.99% availability.

## Final output — Verified review

Verdict: ACCEPT on the second pass. The first verification rejected the review with six objections; the review below is the revised version, which a fresh second verifier accepted.

### Blocking issues
1. **Gift-card hold is shorter than the draft’s own scoring bound, with no revocation path stated (R1, R2, R3):** Promises “run fraud scoring asynchronously within 30 seconds” while “holding email delivery for 5 seconds while fraud runs”. Does not specify whether the hold releases on a timer or verdict, whether codes can be deactivated after delivery, or whether codes appear on the confirmation page/account.
2. **150ms p99 target is unsupported, and the retained retry loop exceeds it alone (R1, R2, R3):** No baseline end-to-end p99 or component breakdown; percentiles do not subtract; “3x automatic retry loop (with 60ms timeout per attempt)” hits 180ms (or 240ms if 3 retries after first attempt) before backoff or processor latency.
3. **Physical-goods safety relies on an undefined deadline, cutoff, and failure path (R1, R2, R3):** “within 30 seconds” has no SLA/percentile definition; no scorer-down or backlog behavior (hold vs. release vs. cancel); “before fulfillment” omits the first irreversible step (warehouse release, label purchase, same-day/pickup orders).
4. **Retry safety and 99.99% availability claim are unsupported (R1, R2, R3):** No idempotency specification for timed-out charges; 99.99% under 3 independent attempts requires ≤4.64% per-attempt failure, which collapses under correlated slowdowns while ~3× multiplying processor load; draft omits whether fraud currently runs before or after the processor call.
5. **Cost side of the trade is missing (R2, R3, R1):** No fraud/flag/false-positive rates, refund-failure or chargeback handling, authorize-vs-capture distinction, or card-testing exposure.

### Concrete recommendations
1. Add an end-to-end p50/p99/p99.9 latency budget by component and state the exact order of fraud check vs. processor call.
2. Reconcile 150ms, 60ms × attempts, 5s, and 30s in one table; specify retry count, backoff, and idempotency keys.
3. Gate digital gift-card release on the fraud verdict (not a 5s timer) across all delivery channels, and document whether issued codes can be revoked.
4. Define an explicit pending-fraud order state checked before the first irreversible fulfillment step, plus late-scoring/outage behavior.
5. Evaluate authorize-now / capture-after-verdict (void vs. refund) and compare simpler alternatives (hard deadline fallback, parallel check, pre-submit scoring, fast sync rules + async heavy model, or fixing fraud tail latency).

### Open tensions
- **Is removing sync fraud necessary?** R1 argues 220ms > 150ms shows necessity; R3 argues 90ms median means a tail deadline suffices; R2 notes post-change p99 cannot be computed without the full latency distribution.
- **Repair this design or switch approach?** R1/R2 ask for definitions, data, and failure paths; R3 argues optimistic approval exposes 100% of orders to post-approval reversal.
- **Retry loop vs. hedged request:** R3 favors an overall deadline + hedged request, but synthesis flags that concurrent payment calls recreate the duplicate-authorization risk (or collapse under shared idempotency keys) and still amplify load during slowdowns.
- **Fail closed vs. fail open on scorer outage:** R2/R3 lean fail-closed against attacker-induced backlogs, but no reviewer quantified the customer delay cost.

### Verification summary
- Exact substring check matched all 33 quoted passages (25 distinct) against the draft; arithmetic and 400k-request Monte Carlo simulations reproduced every quantitative claim.
- Pass 1 (`REJECT`) caught 6 flaws in the first synthesis (unconditional assumptions about fraud-check ordering and gift-card irrecoverability, unsupported tail-cause inference, a false “only alternative” claim, and unflagged weaknesses in parallel execution and hedging); all 6 were fixed and verified by a fresh Pass 2 evaluator (`ACCEPT`).
