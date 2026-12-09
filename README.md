# An Unconditional Spread-Bounded Gap-Embedding Barrier for Disjointness (Lean 4)

Standalone Palomar-ready Lean 4 (`module`-system) formalization of the spread-bounded
gap-embedding barrier for Set Disjointness (`DISJ_{4m}`), addressing Open Problem 3
(`prob:spread`) of Xiaoyu Li's *Fast Attention after SETH* (`hexagon:2611.00132v1`).

- **Companion paper & verification receipts:** [NousResearch/math-and-science (`post_seth_attention_spread_barrier`)](https://github.com/NousResearch/math-and-science/tree/4b8b4f146622a6a6f1438a64589c05ccb72d5380/post_seth_attention_spread_barrier)
- **Target specification:** [`Challenge.lean`](Challenge.lean)
- **Verified proof entrypoint:** [`Solution.lean`](Solution.lean) (explicit constant `c = 1/160`)
- **Comparator config:** [`comparator.json`](comparator.json)
- **Formalization metadata:** [`formalization.yaml`](formalization.yaml)

## Main theorem

`PostSethAttentionSpreadBarrier.spread_bounded_gap_embedding_barrier` proves that there exists
an absolute constant `c > 0` (witnessed as `c = 1/160`) such that every `(4m, p, d, Δ, W)`
spread-bounded gap embedding of `DISJ_{4m}` with `m ≥ 1`, `d ≥ 1`, and `0 < Δ ≤ W` satisfies

$$c\sqrt{m} \le \sqrt{W/\Delta}\,(p+1)\,\ln\!\left(2 + \frac{d}{\sqrt{W/\Delta}\,(p+1)}\right)$$

with no Euclidean norm bounds on queries or keys and no bounds on thresholds, using only Lean's
standard axioms (`propext`, `Classical.choice`, `Quot.sound`).

## Reproducing locally

```bash
lake exe cache get
lake build
export PATH="$(lean --print-prefix)/bin:$PATH"
lake comparator --paranoid
```

## License

MIT — see [LICENSE](LICENSE).
