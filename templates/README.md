# Templates

Fill-in artifacts. Each one carries a `_meta` block naming the steering file and section it implements, so you can always trace a value back to its derivation.

> ⚠️ **Every latency field ships as `null` on purpose.** Filling one in would be fabricating a specification, and someone would ship it. Within a single platform, the spread across device models routinely exceeds any average you could state — so an average is not merely imprecise, it is actively misleading. When a latency value is needed, measure it.

| Directory | Contents | Implements |
|---|---|---|
| [`latency-budgets/`](latency-budgets/) | One budget per platform class: desktop, Android, iOS, console, browser, arcade. Separates fields you must **measure**, fields **derived** by formula, and **decisions** that follow | [`platform-latency.md`](../steering/platform-latency.md) §7 |
| [`timing-windows/`](timing-windows/) | Four presets with derivations attached: 2-tier casual, 3-tier standard, 4-tier competitive, touch-mobile. Each includes a hit-rate matrix and two constraint checks | [`timing-windows.md`](../steering/timing-windows.md) §2, §4.5, §5 |
| [`beatmap-schema/`](beatmap-schema/) | `FORMAT.md` with the JSON Schema, plus constant-tempo and variable-tempo worked examples | [`beatmap-authoring.md`](../steering/beatmap-authoring.md) §1, §3 |
| [`calibration/`](calibration/) | Two-stage calibration flow config and the per-device offset profile spec | [`audio-input-offset.md`](../steering/audio-input-offset.md) §3, §4, §5 |
| [`difficulty-tiers/`](difficulty-tiers/) | Five-tier ladder with NPS bands, supplementary metrics, monotonicity checks, and clear-rate sample sizes | [`difficulty-tiers.md`](../steering/difficulty-tiers.md) §3, §5, §6 |
| [`verification/`](verification/) | Latency measurement checklist, end-of-song sync check spec, ten UGC gates, regression test suite | [`verification-policy.md`](../steering/verification-policy.md) §1, §3, §5, §7 |

## How these are meant to be used

Not as filled-in answers. Their value is that they **separate three different kinds of field**:

- **What you must measure** — no formula produces these
- **What is derived** — computed from measurements, with the formula stated
- **What you decide** — design choices that follow from the numbers above

Copy the relevant file into your project, fill it in, and keep it under version control next to the code it governs. When a measured value changes, everything derived from it needs re-checking.

## Suggested order

The dependencies run one way, so working out of order produces values with no basis:

```
1. verification/latency-measurement-checklist.md   → measure your platform
2. latency-budgets/<platform>.json                 → record it, derive W_min
3. timing-windows/<preset>.json                    → pick a preset, re-derive with your σ_p, check both constraints
4. calibration/calibration-flow.json               → build the flow (it also collects your σ_p)
5. beatmap-schema/FORMAT.md                        → decide chart representation
6. difficulty-tiers/tier-ladder.json               → define the ladder (needs W_miss from step 3)
7. verification/ugc-validation-gates.json          → gate UGC (needs W_miss and release window)
8. verification/regression-test-suite.md           → lock the decisions in as assertions
```

Step 1 and step 3 are the pair people most often skip and most regret skipping: **without a measured `σ_j`, a judgment window has no basis at all.**
