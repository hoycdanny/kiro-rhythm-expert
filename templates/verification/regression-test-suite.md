# Regression test suite

Implements [`steering/verification-policy.md`](../../steering/verification-policy.md) §7.

Everything below is a **pure function**, so all of it can be automated and run in CI without hardware, audio, or a human. This is the cheapest verification available in a rhythm game project.

The tests are listed in the order given in the steering file. Test 7 deserves particular attention: it converts a design decision into an automated assertion.

---

## 1. Beat → seconds conversion

Golden test data with known tempo maps and expected outputs.

Cover at minimum:

- [ ] Constant tempo
- [ ] **Non-integer BPM** (e.g. 128.64) — integer-rounded BPM is the most common cause of end-of-song drift
- [ ] Variable tempo across multiple segments
- [ ] A note exactly on a segment boundary
- [ ] A note in the final, open-ended segment
- [ ] Negative `songOffset`
- [ ] A stepped gradual tempo change, asserting that error does **not** accumulate across segments

The boundary cases are where bugs live. A note exactly on a segment boundary must belong to exactly one segment, consistently.

Reference: [`beatmap-authoring.md`](../../steering/beatmap-authoring.md) §1, §3.

---

## 2. Judgment function monotonicity

- [ ] As `|error|` increases, the judgment tier must never improve

This is a property test rather than a case test — generate random errors, sort by `|error|`, assert the tier sequence is non-improving. It catches sign errors and misordered boundary comparisons that individual cases miss.

---

## 3. Judgment window boundaries

- [ ] An input exactly inside a window boundary gets the expected tier
- [ ] An input exactly outside gets the next tier out
- [ ] Floating-point boundaries behave consistently (no value falls through all tiers)

Decide explicitly whether boundaries are inclusive or exclusive, then assert it. An undecided boundary produces a bug that appears once in thousands of notes and is nearly impossible to reproduce by hand.

---

## 4. UGC gates

- [ ] One chart fixture per gate that **should be rejected**

See [`ugc-validation-gates.json`](ugc-validation-gates.json). Ten gates means ten negative fixtures, plus fixtures for the cross-difficulty monotonicity checks.

Without negative fixtures a refactor can silently disable a gate, and nobody notices until bad charts are already published.

---

## 5. Calibration statistics

- [ ] Fixed sample sets, asserting the median and MAD outputs
- [ ] **A sample set containing a deliberate outlier**, asserting the result barely moves

The outlier test is the important one. It is what stops a future contributor from changing the median back to a mean.

Concretely: with a 1000 ms beat interval, `n = 16`, and one sample off by 500 ms, a mean shifts by `500 / 16 = 31.3 ms` while the median shifts by 0. Assert the tolerance accordingly — a mean-based implementation will fail this test immediately.

Reference: [`audio-input-offset.md`](../../steering/audio-input-offset.md) §4.1.

---

## 6. Beatmap sync check

- [ ] A chart with a **known** BPM error, asserting the check detects it
- [ ] Asserting the reported regression slope matches the injected relative error
- [ ] A chart with a known `songOffset` error, asserting the median deviation catches it and the slope does not
- [ ] A chart with a missing tempo segment, asserting the maximum deviation spikes in the right place

The second item is the strongest form of this test: inject `ε = 0.005`, assert the recovered slope is `0.005` within tolerance, and confirm the suggested BPM correction reproduces the original value.

Reference: [`verification-policy.md`](../../steering/verification-policy.md) §5.2 and [`beatmap-sync-check.json`](beatmap-sync-check.json).

---

## 7. Score formula — the architectural guardrail

- [ ] Assert that the score difference between **identical judgment counts with the miss in different positions** stays within tolerance

This is the highest-value test in the list, because it turns a design decision into an enforced invariant.

An uncapped combo multiplier makes score a quadratic function of combo length, so a single miss in the middle of a 1,000-note chart roughly halves the score, while the same miss near the end costs almost nothing. The player's score then mainly reflects *where* they broke rather than *how accurately* they played.

This test fails immediately if someone removes the multiplier cap. Without it, that change looks harmless in review.

Reference: [`scoring-and-combo.md`](../../steering/scoring-and-combo.md) §2.

---

## Additional tests worth adding

Not in the steering file's list, but cheap and aligned with the same failure modes:

- [ ] **Timeline monotonicity** — assert `songTime` never goes backward across a simulated sequence of audio position updates, including a stalled update and a backward-jumping one
- [ ] **Re-anchor coverage** — assert re-anchoring occurs on each trigger in [`rhythm-general.md`](../../steering/rhythm-general.md) §3.3 (pause, resume, seek, rate change, device change, focus change)
- [ ] **Offset sign assertions** — the two sanity checks from [`audio-input-offset.md`](../../steering/audio-input-offset.md) §2.6, as executable assertions: increasing `audioOffset` makes notes arrive later; increasing `judgeOffset` shifts judgment earlier
- [ ] **Negative offset support** — assert a negative `audioOffset` can be stored, loaded, and applied correctly. This is the check that catches a range clamp locking out `D > A` devices
- [ ] **Difficulty metric definitions** — assert NPS uses active duration rather than total song length, and that peak NPS is always reported with its window length

---

## What cannot be tested this way

Automated tests cover the pure functions. They do not cover:

- Actual device latency or jitter (needs hardware — see [`latency-measurement-checklist.md`](latency-measurement-checklist.md))
- Whether the audio position query behaves as the engine's documentation claims
- Player timing precision
- Whether a chart is enjoyable

Do not let a green test suite create the impression that the timing is verified. **The suite verifies your arithmetic; only measurement verifies your timing.**

---

CI setup and execution cross-reference `kiro-game-devops-expert`.
