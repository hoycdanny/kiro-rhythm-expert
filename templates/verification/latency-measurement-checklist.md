# Latency and jitter measurement checklist

Implements [`steering/verification-policy.md`](../../steering/verification-policy.md) §1, §2, §3.

Work through this once per platform, and once per representative device combination within a platform. Record results in the matching [`../latency-budgets/`](../latency-budgets/) file.

---

## Step 0 — Read the code first (free, catches the worst problem)

**Do this before touching any equipment.** If it fails, every measurement below is wasted effort.

- [ ] The authoritative game time comes from **querying the audio playback position each frame**
- [ ] There is no `elapsed += deltaTime` anywhere in the timing path
- [ ] Interpolation between audio position updates is anchored, and re-anchors when the audio position changes
- [ ] Re-anchoring also happens on: pause/resume, seek, playback rate change, audio device change, focus loss/regain
- [ ] Input timestamps come from the platform's input event, not from the frame that noticed the event
- [ ] There are **two** offset parameters, and the offset range allows negative values

Reference: [`rhythm-general.md`](../../steering/rhythm-general.md) §2, §3.3, §5 and [`audio-input-offset.md`](../../steering/audio-input-offset.md) §2.4.

> If accumulated `deltaTime` is the time source, stop here. That is the root cause of any desync you are chasing, and no offset calibration can fix it — offset is a constant, drift is a function of time. At 60 fps, an error of 0.1 ms per frame reaches about 1.08 seconds after 3 minutes.

---

## Step 1 — Software measurement (no equipment)

Run the two-stage tap calibration from [`audio-input-offset.md`](../../steering/audio-input-offset.md) §3.1.

- [ ] Mode A (audio only) → residual median gives `judgeOffset` = `A + I`
- [ ] Mode V (visual only) → residual median gives `D + I`
- [ ] Subtract → `audioOffset` = `A − D`
- [ ] Beat interval ≥ 2 × expected worst-case latency (guards against aliasing)
- [ ] First 4 beats discarded
- [ ] Median used, not mean
- [ ] `σ̂` computed via MAD: `σ̂ = 1.4826 × MAD`
- [ ] Raw residuals collected, with no judgment window applied

**Aliasing sanity check:** calibrate on a deliberately high-latency device (Bluetooth headphones). The result must be a **large positive value**. If you get a small negative number, your beat interval is too short and taps are being assigned to the following beat. See [`audio-input-offset.md`](../../steering/audio-input-offset.md) §3.2.

---

## Step 2 — End-to-end measurement (microphone, recommended)

Lowest equipment barrier. Record two sounds and measure the gap between them.

| Signal | What it is |
|---|---|
| A | The physical contact sound of the finger or key |
| B | The game's judgment feedback sound |

The interval between the two onsets in the recording is the end-to-end latency ≈ `I + processing + A`.

**Resolution is not the limiting factor:**

```
48 kHz recording → 1/48000 s = 0.0208 ms per sample
```

**The limiting factor is reliably identifying the physical contact onset.** Touchscreens are quiet. Options:

- [ ] Tap with a knuckle or fingernail for a sharper transient
- [ ] Or attach a contact microphone to the device
- [ ] Or place a mechanical switch alongside that sounds at the same time — but note this measures the switch, not your finger, so it is only valid for relative comparison

**Cross-check:** this measured end-to-end value should agree with the `judgeOffset` from Step 1. A large discrepancy means the calibration flow has a problem — aliasing, outlier contamination, or an inverted sign. See [`verification-policy.md`](../../steering/verification-policy.md) §1.1.

### Alternative: high-speed video

Only if you need to see the screen as well (it lets you measure display latency directly).

| Frame rate | Resolution |
|---|---|
| 240 fps | 4.17 ms |
| 120 fps | 8.33 ms |
| 60 fps | 16.7 ms |

**Required resolution is ≤ W/4.** To verify a ±16 ms window you need ≤ 4 ms, so 240 fps. At 120 fps the error is already half the window. **60 fps is unusable** — its resolution equals the window you are trying to verify.

---

## Step 3 — Measure `A` directly (one hardware measurement)

- [ ] Have the game emit a short pulse at a known audio position (say every 2 seconds exactly)
- [ ] Capture the actual output with a loopback cable or capture device
- [ ] `A` = actual pulse time in the recording − scheduled time

If you have no loopback cable, record the speaker with a microphone. This adds air propagation:

```
sound travels ~343 m/s
30 cm → 0.30 / 343 = 0.87 ms
```

Usually negligible at close range, but **not** negligible if the microphone is far away — or on an arcade cabinet where the speakers sit well away from the player's head.

---

## Step 4 — Solve for all three terms

No further measurement needed. From Steps 1 and 3:

```
judgeOffset = A + I     (Step 1)
audioOffset = A − D     (Step 1)
A                       (Step 3)

→ I = judgeOffset − A
→ D = A − audioOffset
```

- [ ] `I` computed
- [ ] `D` computed
- [ ] **Consistency check:** `D` should be at least one frame interval. If `D` comes out negative, a measurement or a sign is wrong

---

## Step 5 — Measure jitter (`n ≥ 30`)

Jitter is the **spread of repeated measurements**, not a single measurement.

- [ ] Repeat the Step 2 end-to-end measurement at least 30 times (record many taps in one pass and analyze offline)
- [ ] Report: median, `σ̂ = 1.4826 × MAD`, **maximum deviation**, and the 95th percentile of `|error|`

**Why `n ≥ 30`:** the relative standard error of a standard deviation estimate is `1/√(2(n−1))`.

| `n` | Relative SE |
|---|---|
| 14 | 19.6% |
| 30 | 13.1% |
| 51 | 10.0% |
| 101 | 7.1% |

`σ_j` gets multiplied by 6.67 to produce `W_min`, so its error propagates directly. 13% is tolerable; the 20% at `n = 14` leaves `W_min` too uncertain to design against.

### The tail matters more than `σ`

- [ ] Maximum deviation recorded

`σ_j` feeds the fairness rule, but the player's experience is set by the **worst case** — an occasional large deviation produces an inexplicable miss, which is far more frustrating than being slightly off overall.

If maximum deviation is much larger than `3σ̂` (under normality, beyond 3σ has probability ~0.27%, so with `n = 30` you expect 0.08 occurrences), the distribution has a heavy tail or there is an intermittent extra latency source. **Adjusting the judgment window will not help — find the intermittent source.** Usual suspects: garbage collection, background processes, wireless interference.

### Measure under real conditions

- [ ] Normal state (required)
- [ ] Low battery / power saving mode
- [ ] Other apps running in the background
- [ ] Wireless interference present
- [ ] After extended play (thermal throttling)

Measuring only in ideal conditions understates jitter, and players do not play in ideal conditions.

---

## Step 6 — Derive `W_min` and re-check your windows

```
W_min = σ_j / 0.15 = 6.67 × σ_j
```

- [ ] `W_min` computed
- [ ] Narrowest intended judgment tier compared against `W_min`
- [ ] If narrower: widen it, drop a tier, or exclude the platform from the shared leaderboard with a stated reason
- [ ] Shared-leaderboard windows derived from the **worst** platform's `σ_j`

Reference: [`timing-windows.md`](../../steering/timing-windows.md) §4.6.

**Before assuming hardware is at fault:** per-frame input polling contributes `(1000/fps)/√12` on its own — 4.81 ms at 60 fps, 9.62 ms at 30 fps. That is often the largest single term, and it is entirely under your control. See [`platform-latency.md`](../../steering/platform-latency.md) §3.1.

---

## Step 7 — Validate the normality assumption

The window derivation assumes errors are approximately normal. Check it with real playtest data.

- [ ] Record **raw** per-note errors during playtests, with no window applied and no truncation, including errors outside the outermost window

| Check | Passes when | Failure means |
|---|---|---|
| Median | Near 0 | Systematic offset bias — fix calibration first |
| Shape | Unimodal, roughly symmetric | See bimodality below |
| Actual Perfect rate | Close to `2Φ(W/σ̂) − 1` | An unmodeled jitter or bias source |
| Tail | Not much heavier than normal | The normal derivation **overestimates** hit rates; widen windows |

### Bimodality is a specific diagnostic signal

Two peaks means one of:

- **Two different input paths** — for example some inputs carry timestamps and others get frame-quantized. This is a bug, not player variation
- **Players split into watch-the-screen and listen-to-the-audio groups** while you have only one offset parameter. **The peak separation should be close to `I + D`** — that is the fingerprint of the single-offset problem, and a genuinely useful way to confirm the diagnosis
- Data from different devices pooled without grouping

### Right skew is normal

Taps tend to run slightly late. Mild right skew needs no fix, but note two consequences: under symmetric windows the late direction will drop tiers more often, and if you adopt asymmetric windows the asymmetry should follow the **measured** skew rather than intuition.

---

## What this Power cannot verify for you

Stated plainly, per [`verification-policy.md`](../../steering/verification-policy.md) §8. No amount of reasoning substitutes for these:

- **Any device's actual latency value.** An agent cannot operate hardware, record audio, or shoot high-speed video
- **The actual magnitude of jitter.** Every `σ_j` calculation needs your measurement as input
- **Players' actual timing precision `σ_p`.** Needs data from your target audience
- **Whether a chart is fun.** Playability, density banding, and tempo-map alignment are checkable; fun is not
- **Feel.** Whether judgment feels solid cannot be determined from a spec
- **An engine's actual audio API behavior.** This Power has not tested any engine; official documentation is authoritative
- **Whether a song suits a rhythm game.** That is an arrangement judgment, belonging to `audio-team`
- **Music licensing.** A legal question — cross-reference `kiro-game-compliance-expert` and a qualified lawyer

---

## Recommended order

Cheapest first, and each failure invalidates what follows.

```
1. Code review: is authoritative time from the audio position?   ← failure here voids everything below
2. Automated tests: the pure-function suite
3. Offline chart check: end-of-song sync verification
4. Software measurement: two-mode calibration → judgeOffset, audioOffset
5. Hardware measurement: end-to-end + A → solve for I and D
6. Jitter measurement: n ≥ 30, under realistic conditions
7. Derive W_min, re-check judgment windows
8. Human playtest: error distribution + difficulty clear rates
```

**Step 1 is the only check that needs no equipment at all and still finds the most serious problem. Do it first.**
