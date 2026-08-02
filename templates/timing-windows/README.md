# Timing window presets

Four starting points, each with its derivation attached.

> ⚠️ **These are starting points, not answers.** Every window here was derived from an *assumed* player timing precision (`σ_p`), and every one of those assumptions is `UNVERIFIED`. The whole derivation rests on a number you have not measured yet.
>
> Each preset also ships with two `null` constraint fields that you cannot fill in from this repo: your platform's measured jitter, and your hardest chart's minimum same-lane interval. **Until those are filled, the preset is unvalidated.**

## How to use one

1. Pick the preset closest to your audience and input method
2. Replace the assumed `σ_p` values with your own measured distribution ([`timing-windows.md`](../../steering/timing-windows.md) §2.2). You already have to collect this data for your calibration flow, so it is nearly free
3. Re-run the derivation with your numbers
4. Fill in `constraints.platformJitterSigma_ms` from your latency budget
5. Fill in `constraints.minSameLaneInterval_ms` from your hardest chart
6. Check both constraint tests. If either fails, follow the stated remedy — do not ship past a failed test

## The two constraints that reject a window

**Fairness** — `σ_j ≤ 0.15 × W` for the narrowest tier ([`timing-windows.md`](../../steering/timing-windows.md) §4.5).

Below this ratio, score variance is driven mainly by hardware jitter rather than player skill. A leaderboard built on such a window ranks devices, not players.

**Adjacent-note overlap** — `W_miss ≤ Δ_min / 2` ([`timing-windows.md`](../../steering/timing-windows.md) §5).

If the outermost windows of two consecutive same-lane notes overlap, an input landing in the overlap has no unambiguous owner. This is not a matter of taste: the judgment behavior is undefined.

These two constraints can conflict. If the derivation wants a window narrow enough that jitter exceeds the fairness ratio, but widening it would break the overlap limit, then **your chart density exceeds what that platform's hardware can judge fairly**. The resolution is to reduce peak density on the hardest difficulty. That conclusion is unpopular but it follows directly from the two constraints.

## Order of decisions

Deciding window width first and density second leads to unresolvable conflicts. The order that works:

```
1. Max difficulty sets Δ_min   (difficulty-tiers.md §4, min IOI)
2. W_miss ≤ Δ_min / 2          (timing-windows.md §5)
3. Inner tiers from measured σ_p, all ≤ W_miss   (§2)
4. Narrowest tier satisfies σ_j ≤ 0.15 × W       (§4.5)
```

## Files

| File | Audience and input | Narrowest tier | Required `σ_j` |
|---|---|---|---|
| `2-tier-casual.json` | Casual, any input, rhythm as a secondary mechanic | ±70 ms | ≤ 10.5 ms |
| `3-tier-standard.json` | General audience, keyboard or controller | ±20 ms | ≤ 3.0 ms |
| `4-tier-competitive.json` | Skilled, controlled hardware only | ±13 ms | ≤ 1.95 ms |
| `touch-mobile.json` | Touch input, widened for touch jitter | ±35 ms | ≤ 5.25 ms |

Note how the required `σ_j` tightens as tiers are added. That is the whole argument of [`timing-windows.md`](../../steering/timing-windows.md) §3 and §4 in one column: **tier count is limited by measured jitter, not by design ambition.** The 4-tier preset demands jitter below 2 ms, which in practice means owned hardware.

## A note on the hit-rate matrices

Each preset includes a matrix of `2Φ(W/σ_p) − 1` across audience segments. Read it as a design checklist rather than a result:

- If a segment's Perfect rate is low, you have decided that segment rarely sees positive feedback
- If a segment's rate at the second tier is ~100%, that tier has no discriminating power for them, and all discrimination sits at the tier below
- If the top grade requires all-Perfect, check whether it is achievable at all on your worst platform ([§4.4](../../steering/timing-windows.md)) — a zero-error player still loses Perfects to jitter
