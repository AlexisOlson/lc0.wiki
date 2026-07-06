# Disagreements registry

First-class cruxes in lc0 search. Contradiction is content — never resolved away in prose.
Status: `open` (live crux) · `held` (stable standing disagreement) · `resolved(evidence)` (cite the settling quote) · `superseded` (question dissolved).
Seeded from the concept-page dissent sections; expands as the wiki grows.

| D-ID | Parties | Crux (one line) | Status | Pages |
|---|---|---|---|---|
| D1 | naphthalin ↔ tilps | Does the multiplicative PUCT formula *cause* lc0's lack of opening diversity? (tilps: DeepMind's own runs show diversity, so the premise is shaky) | held | [[puct-formula]] |
| D2 | naphthalin ↔ dshawul | Does cpuct scaling still matter above ~10k nodes, or is the exploration term (∝ √N/N) then negligible vs Q? | held | [[puct-formula]] |
| D3 | naphthalin ↔ oscardssmith | Can UCT + a learned Q ("action") head replace PUCT/policy selection with n/cpuct-invariant stability? (naph: assumes search+training don't move evals — a strong assumption) | held | [[puct-formula]] |
| D4 | naphthalin ↔ mooskagh | Is the √N exponent a genuine mathematical property, or arbitrary/tuned once a correction exponent shifts under tuning? | held | [[puct-formula]] |
| D5 | naphthalin ↔ lightvector | Is "policy doesn't decay" partly a presentation artifact (relative PUCT sensitivity to policy →0 as N grows), or a real per-arm finite-N allocation problem (positive policy decay)? Never reconciled. | open | [[policy-decay]] |
| D6 | open question | Is `FpuRelative` (deriving unvisited-move Q from policy) the same move as the Gumbel AlphaZero "completed Q-values" for unvisited actions? | open | [[fpu]] |

*D5 and D6 remain open questions — `open` status marks a live, unreconciled thread.*

> **Note on numbering:** the D-IDs here are the wiki-wide registry. Some concept pages (e.g. [[root-selection-gumbel]]) carry their own page-local D1–D5 in a Disagreements section; those are scoped to the page and do not correspond to the registry IDs above.
