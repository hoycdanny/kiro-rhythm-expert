# Per-device offset profile

Implements [`steering/audio-input-offset.md`](../../steering/audio-input-offset.md) §5.

## Why offsets must be stored per device combination

The three latency terms come from three different pieces of hardware:

| Term | Depends on | Changes when the player… |
|---|---|---|
| `A` audio output latency | Audio output device | swaps headphones |
| `I` input path latency | Input device | swaps controller |
| `D` display latency | Display and compositing path | swaps monitor or TV |

These combine freely. **Bluetooth headphones + wired keyboard** (large `A`, small `I`) and **wired headphones + touch** (small `A`, large `I`) are opposite situations, and no single stored offset can serve both.

So the profile key is the device combination, not the player:

```
profileKey = (audioOutputDeviceId, inputDeviceId)
```

Display is usually stable per machine, so it is often folded into the audio key rather than made a third dimension. If your platform lets players move the game between displays, make it a third key component.

## What to store

```json
{
  "profileKey": {
    "audioOutputDeviceId": "string, platform-provided stable identifier",
    "audioOutputDeviceLabel": "string, human-readable, for the UI",
    "audioOutputType": "builtin | wired | usb | bluetooth | hdmi | unknown",
    "inputDeviceId": "string",
    "inputDeviceLabel": "string",
    "displayDeviceId": "string, optional"
  },

  "audioOffset": {
    "value": null,
    "unit": "ms",
    "meaning": "A - D. Applied to visuals: t_visual = songTime_now - audioOffset",
    "mayBeNegative": true
  },
  "judgeOffset": {
    "value": null,
    "unit": "ms",
    "meaning": "A + I. Applied to judgment: t_judge = songTime_at_input - judgeOffset"
  },

  "quality": {
    "sigmaHat": null,
    "sigmaHatUnit": "ms",
    "sigmaHatSource": "1.4826 * MAD of the raw residuals",
    "sampleCount": null,
    "standardError": null,
    "standardErrorFormula": "1.2533 * sigmaHat / sqrt(sampleCount)",
    "trustworthy": null
  },

  "provenance": {
    "calibratedAt": null,
    "method": "two-stage-tap | mode-A-only | platform-reported-estimate | manual",
    "manuallyAdjusted": false,
    "manualAdjustmentMs": 0,
    "appVersion": null
  }
}
```

### Why `quality` is stored, not just the offset

Keeping `sigmaHat` and `sampleCount` lets you tell the player later: *"your last calibration on this device combination was low quality — want to redo it?"* Without them, a bad calibration is indistinguishable from a good one and silently persists.

`trustworthy` is the stored verdict from the adaptive sample-size test, so you do not have to recompute the policy at read time.

### Why `provenance.method` matters

A profile derived from the platform's reported latency is an estimate, not a measurement, and reported values systematically underestimate in exactly the scenarios where latency is worst — Bluetooth, external audio devices, TV audio processing. See [`platform-latency.md`](../../steering/platform-latency.md) §6. Recording the method lets you prompt for a real calibration later, and lets you exclude estimate-based profiles from leaderboard eligibility if you choose.

## Route change handling

Required. See [`audio-input-offset.md`](../../steering/audio-input-offset.md) §5.2.

```
on audioOutputDeviceChanged:
    if a profile exists for the new combination:
        switch to it
        tell the player on screen that the profile changed
    else:
        prompt for calibration
        if mid-song:
            do NOT force an interruption
            substitute the platform-reported estimate
            prompt at the results screen
```

The scenario this exists for: a player wearing Bluetooth headphones runs out of battery mid-song and audio falls back to the device speaker. `A` changes by tens to hundreds of milliseconds. If the offset does not change with it, the player concludes the game is broken — and from their point of view, it is.

## Defaults

Do **not** ship one global default offset. See [`audio-input-offset.md`](../../steering/audio-input-offset.md) §5.3.

Instead:

- Provide defaults **per platform**, not one global number
- Mark them explicitly as **uncalibrated estimates** in the UI
- Guide the player into calibration on first run, rather than waiting for them to find the settings menu
- If the platform reports an output latency, use it as the initial estimate — it reduces how far the player has to adjust — but never as the final value

## Persistence

Save-file format, migration, and cloud sync are outside this Power's scope. Cross-reference `kiro-game-systems-expert`.

Two things worth deciding early:

- **Cloud sync**: profiles are device-specific, so syncing them across a player's devices is usually wrong. Sync the *set* of profiles keyed by device, and select by the device actually in use.
- **Loss of storage**: browsers can clear storage. A missing profile must degrade to a calibration prompt, not to a silent zero offset.

## Leaderboard interaction

If you run a shared leaderboard, decide explicitly how profiles affect eligibility:

| Profile situation | Consideration |
|---|---|
| Calibrated, good `sigmaHat` | Normal eligibility |
| Calibrated, poor `sigmaHat` | The player's own offset error adds to their score noise. Their problem, not a fairness issue — allow it |
| Estimate-based, never calibrated | Systematic offset error, which biases their score consistently. Consider prompting rather than excluding |
| Bluetooth audio | Jitter may be large enough to fail the `σ_j ≤ 0.15 × W` fairness rule ([`timing-windows.md`](../../steering/timing-windows.md) §4.5), and it can vary mid-song. This is the case worth genuinely considering excluding or flagging. See [`platform-latency.md`](../../steering/platform-latency.md) §4 |

Note the distinction: a poor calibration hurts only that player, so it is a matter of their own experience. Large hardware jitter is unfixable by the player and affects comparability, which makes it a fairness question.
