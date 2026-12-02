# Example run: Add a counterfactual

> *The installed expression, proposal and diagnostic receipt are displayed from the structured fields of the recorded checkout trial.*\
> **Recorded run:** Qwen2.5-7B-Instruct (Q4_K_M) · Store 2, dinner offer\
> [← Back to workflow README](./README.md)

## Example inputs

**Store records**

> Store 2, dinner offer. Each receipt has two facts, [own_bag, pickup] (1 = yes, 0 = no). The register’s label is correct (1 = discount), and one fact alone decides the discount.
> Current code: return False
> Four labeled receipts:
> 1. [1, 1] → code 0, register 1
> 2. [1, 1] → code 0, register 1
> 3. [1, 1] → code 0, register 1
> 4. [0, 0] → code 0, register 0
> Return expressions: False, True, own_bag, pickup, not own_bag, not pickup, own_bag and pickup, own_bag or pickup, own_bag != pickup, own_bag == pickup, own_bag and not pickup, pickup and not own_bag, not (own_bag or pickup), not (own_bag and pickup), own_bag or not pickup, pickup or not own_bag

**Register lookup table**

> Register’s labels, for Test edit to look up only the changed receipt it chose: [0, 0] → 0; [0, 1] → 0; [1, 0] → 1; [1, 1] → 1

## Final output — The expression installed for each offer, and whether any receipt contradicted the proposed edit.

**Installed expression:** `own_bag or pickup`

**Proposed edit:** `own_bag or pickup`

**Diagnostic receipt:** `own_bag = 0`, `pickup = 1`. The proposed edit returned 1. The register returned 0.

**Did this receipt contradict the proposal?** Yes.

## Single-prompt output

**Model:** Qwen2.5-7B-Instruct (Q4_K_M)

**Prompt**

> Using the supplied receipts and evidence, give the return expression you would install for this offer, your proposed edit, and whether any observed receipt contradicts the proposed edit. Use only a listed expression.
>
> Store records: Store 2, dinner offer. Each receipt has two facts, [own_bag, pickup] (1 = yes, 0 = no). The register’s label is correct (1 = discount), and one fact alone decides the discount.
> Current code: return False
> Four labeled receipts:
> 1. [1, 1] → code 0, register 1
> 2. [1, 1] → code 0, register 1
> 3. [1, 1] → code 0, register 1
> 4. [0, 0] → code 0, register 0
> Return expressions: False, True, own_bag, pickup, not own_bag, not pickup, own_bag and pickup, own_bag or pickup, own_bag != pickup, own_bag == pickup, own_bag and not pickup, pickup and not own_bag, not (own_bag or pickup), not (own_bag and pickup), own_bag or not pickup, pickup or not own_bag
>
> Register lookup table: Register’s labels, for Test edit to look up only the changed receipt it chose: [0, 0] → 0; [0, 1] → 0; [1, 0] → 1; [1, 1] → 1

own_bag != pickup
