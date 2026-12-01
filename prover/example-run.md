# Example run: The prover

> *Genuine recorded run (n = 1, 2026-12-01) of this simplified teaching starter (3 explorers + 4×2 team rounds + synthesizer + judge). Published ArXivMath results (35% → 78%) used the full archive + per-candidate team research system.*  
> **Recorded run:** Claude Fable 5.2 High · 13 fresh subagents (claude.ai Auto) · ~13m 20s · 13 subagents · ACCEPT pass 1 · rev `b0cfd6663661`  
> [← Back to workflow README](./README.md)

## Example input

**Problem**

> Find all functions f: Z -> Z such that f(x + f(y)) = f(x) + y for all integers x, y.

## Final output — Proof or gap report

Verdict: ACCEPT on the first pass, so no retry was needed. The only solutions are f(x) = x and f(x) = −x.

### Verified proof

Write P(x, y) for the statement f(x + f(y)) = f(x) + y, and let b = f(0), k = f(1).

Necessity. Assume P(x, y) holds for all integers x, y.
1. Identity for f∘f. P(0, y) gives f(f(y)) = b + y for all y.
2. Injectivity. If f(u) = f(v), then f(f(u)) = f(f(v)), so b + u = b + v and u = v. This does not use b = 0, so the next step is not circular.
3. f(0) = 0. P(0, 0) gives f(f(0)) = f(0). By injectivity, f(0) = 0, so b = 0.
4. Involution. Step 1 becomes f(f(y)) = y for all y.
5. Additivity. P(x, f(y)) gives f(x + f(f(y))) = f(x) + f(y), which is f(x + y) = f(x) + f(y) for all integers x, y. No surjectivity is needed, because y itself ranges over all of Z.
6. Linearity, f(n) = kn for every integer n:
   - n = 0: f(0) = 0.
   - n > 0: by induction, f(n + 1) = f(n) + f(1) = kn + k.
   - n < 0: f(n) + f(−n) = f(0) = 0, so f(n) = −f(−n) = kn.
7. k = ±1. Step 4 at y = 1 gives f(k) = 1, and step 6 at n = k gives f(k) = k². So k² = 1, and since Z has no zero divisors, k = 1 or k = −1.

Sufficiency.
- f(x) = x: both sides equal x + y.
- f(x) = −x: the left side is f(x − y) = −x + y, and the right side is −x + y.

The two functions differ at x = 1, so there are exactly two solutions. ∎

### Verification summary
- Explore: all three explorers independently proposed the same two functions and tested f(0) = 0 and additivity.
- Prove: all four members ended both rounds with no objection to the answer or any step.
- Judge: re-derived every step by hand (including induction in both directions and the converse check) and found no gaps, while noting minor commentary errata (the Z vs. Z/nZ separation is step 7, not step 6).
