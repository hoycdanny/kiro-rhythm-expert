# Latency budget templates

One budget per platform class. Fill one out for **every platform you ship on**.

> ⚠️ **Every measured field ships as `null` on purpose.** A populated latency number here would be a fabricated specification, and someone would ship it. The variance across devices within a single platform is routinely larger than any average you could state, so an average is not merely imprecise — it is actively misleading. See [`../../steering/platform-latency.md`](../../steering/platform-latency.md) for why.

## What these files are for

`platform-latency.md` §7 makes a blunt claim: **an empty budget table means that platform's judgment window has no basis.** Any millisecond value you pick before filling this in is a guess.

These templates exist so that the guess becomes visible. Each file separates three kinds of field:

| Field group | Meaning |
|---|---|
| `measurement` | You must obtain these on real hardware. No formula will produce them. |
| `derived` | Computed from `measurement` via the stated formula. Do not measure these separately. |
| `decisions` | Design choices that follow from the numbers above, including whether the platform can share a leaderboard. |

## Order of work

1. **Measure `A`** — hardware loopback, [`verification-policy.md`](../../steering/verification-policy.md) §2.2
2. **Measure `judgeOffset` and `audioOffset`** — the two-stage calibration flow, [`audio-input-offset.md`](../../steering/audio-input-offset.md) §3.1
3. **Derive `I` and `D`** — algebra, no extra measurement needed (§2.3 of the verification policy)
4. **Measure jitter** — repeated trials, `n ≥ 30`, [`verification-policy.md`](../../steering/verification-policy.md) §3
5. **Derive `W_min`** — `σ_j / 0.15`, [`timing-windows.md`](../../steering/timing-windows.md) §4.5
6. **Decide** — compare your intended window against `W_min`; decide leaderboard eligibility

## The single highest-leverage field

`usesInputEventTimestamps`. If it is `false`, per-frame input polling quantizes every input to a frame boundary and contributes jitter of `(1000/fps)/√12` all by itself — about 4.81 ms at 60 fps, which forces `W ≥ 32 ms` before any hardware jitter is counted ([`platform-latency.md`](../../steering/platform-latency.md) §3.1).

That is usually the largest jitter source in the whole chain, and it is the one entirely under your control. Fix it before optimizing anything else.

## Files

| File | Platform class |
|---|---|
| `desktop.json` | PC / Mac, wired audio typical, high device variance |
| `android.json` | Android, extreme device variance, low-latency path conditional |
| `ios.json` | iOS, more controlled than Android but still longer than desktop |
| `console.json` | Console, controlled hardware but the TV is in the chain |
| `browser-webgl.json` | Browser / Web Audio, extra implementation layer, tab throttling |
| `arcade.json` | Arcade / custom hardware, whole chain owned |

Copy the relevant file into your project, fill it in, and keep it under version control next to your judgment window config. When a value changes, the windows derived from it need re-checking.
