# Beatmap format: beat index + tempo map

Implements [`steering/beatmap-authoring.md`](../../steering/beatmap-authoring.md) §1 and §3.

The single most important property of this format is what it **does not** have: **no absolute time field on notes.** That absence is the whole point. Adding a millisecond field back would reintroduce every problem this format exists to prevent.

## Why not milliseconds

With absolute millisecond note times, each of these edits requires recomputing the entire file:

| Edit | Storing beat | Storing absolute ms |
|---|---|---|
| Adjust `songOffset` (found leading silence in the audio) | Change one number | Shift every note; original intent is unrecoverable |
| Correct a mis-transcribed BPM | Change one number | Recompute everything, **destroying already-aligned notes** |
| Switch to a different master of the same song | Change the offset | Effectively re-chart from scratch |
| Express a tempo change | Add a tempo segment | **Cannot be represented correctly** |
| Draw bar lines in an editor | Derive directly from beat | Back-compute, and the result is wrong if BPM is wrong |

The second row is the one that hurts in practice. Correcting the BPM is nearly certain to happen — see §2 of the steering file — and with absolute times it destroys work already done.

## Structure

```
beatmap
├── formatVersion            integer, for migration
├── metadata                 descriptive only, never affects timing
│   └── audioDurationSeconds needed for UGC gate 4 and the end-of-song check
├── songOffset               seconds into the audio at which beat 0 falls
├── tempoMap[]               segments in strictly increasing beat order
│   ├── beat                 where this segment starts
│   ├── bpm                  MUST be > 0
│   └── bpmDerivation        how the BPM was obtained (recommended)
└── difficulties[]
    ├── name, tier
    ├── laneCount            needed to compare NPS per lane
    ├── notes[]
    │   ├── beat             NOT milliseconds
    │   ├── lane
    │   ├── type             tap | hold | slide
    │   ├── durationBeats    required for hold
    │   └── anchorEvent      the audible event this note lands on
    ├── computedMetrics      derived; notes[] remains the source of truth
    ├── sectionPlan[]        design-time density plan, verified afterwards
    └── validation           UGC gate results
```

## Field requirements

### `songOffset` is not `audioOffset`

These get confused constantly, so state it explicitly:

| | What it is | Who sets it | Stored where |
|---|---|---|---|
| `songOffset` | Where beat 0 falls in the audio file | The charter, once per song | The beatmap file |
| `audioOffset` | The player's device audio/visual latency | The player, via calibration | Player settings |

Folding a player's `audioOffset` into `songOffset` makes the chart file device-dependent and therefore unshareable. In a UGC context that breaks outright. See [`beatmap-authoring.md`](../../steering/beatmap-authoring.md) §2.3.

`songOffset` may be negative, if beat 0 precedes the audio start.

### `bpm` must be positive, and precise

`bpm <= 0` makes the time conversion diverge, producing `NaN` or infinite note times whose symptoms surface far from the cause. Reject it at load.

Precision matters more than people expect. A 0.5% BPM error drifts roughly 900 ms over three minutes — indistinguishable in symptom from accumulated-`deltaTime` drift. Derive BPM from two onsets spanning as much of the song as possible and keep three decimal places. See [`beatmap-authoring.md`](../../steering/beatmap-authoring.md) §2.2.

`bpmDerivation.method` is worth recording because it tells a later maintainer whether to trust the value:

| Method | Reaches required precision? |
|---|---|
| `two-onset-span` | Yes — the only method that does |
| `tap-estimate` | No — typically rounded |
| `external-source` | No — website BPMs are usually rounded integers |
| `unknown` | Treat as suspect; re-derive before debugging any sync issue |

### `tempoMap` legality

Enforce all of these at load and in UGC validation ([`beatmap-authoring.md`](../../steering/beatmap-authoring.md) §3.2):

- Segments strictly increasing by `beat`, no overlaps, no gaps
- First segment's `beat` ≤ the first note's `beat`
- All `bpm > 0`
- Last segment extends to the end of the chart

Conversion accumulates segment by segment. Precompute each segment's cumulative start time at load, so per-note conversion is a single interpolation within its segment — otherwise a tempo-dense chart has a noticeable load stall.

### `notes[].anchorEvent`

Optional, but the most useful optional field in the format. A note with no audible musical anchor cannot be predicted from the music, only memorized — which converts a rhythm game into a memory test, and guarantees first-play failure for reasons the player cannot hear. Recording the intended anchor makes that checkable. See [`beatmap-authoring.md`](../../steering/beatmap-authoring.md) §4.1.

### `computedMetrics`

Cache these, but keep `notes[]` authoritative. Definitions are in [`difficulty-tiers.md`](../../steering/difficulty-tiers.md) §1 and §3.

Two fields deserve emphasis:

- **`activeDurationSeconds`** is first note to last note, *not* the full audio length. Using total song length as the denominator understates NPS (§1.2).
- **`peakNPS`** is meaningless without `peakNPSWindowSeconds`. Always store them together (§3.1).
- **`minSameLaneIntervalMs`** drives the judgment window constraint `W_miss ≤ minSameLaneInterval / 2` ([`timing-windows.md`](../../steering/timing-windows.md) §5). It is also checked against the physiological floor (§4).

## JSON Schema

Draft-07 body. Add your own `$schema` and `$id` when you deploy it as a validating schema.

```json
{
  "type": "object",
  "required": ["formatVersion", "songOffset", "tempoMap", "difficulties"],
  "additionalProperties": false,
  "properties": {
    "formatVersion": { "type": "integer", "minimum": 1 },

    "metadata": {
      "type": "object",
      "properties": {
        "title": { "type": "string" },
        "artist": { "type": "string" },
        "charter": { "type": "string" },
        "audioFile": { "type": "string" },
        "audioDurationSeconds": { "type": "number", "exclusiveMinimum": 0 },
        "previewStartSeconds": { "type": "number", "minimum": 0 },
        "licensing": { "type": "object", "additionalProperties": true }
      },
      "additionalProperties": true
    },

    "songOffset": { "type": "number" },

    "tempoMap": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["beat", "bpm"],
        "additionalProperties": false,
        "properties": {
          "beat": { "type": "number", "minimum": 0 },
          "bpm": { "type": "number", "exclusiveMinimum": 0 },
          "bpmDerivation": {
            "type": "object",
            "properties": {
              "method": {
                "type": "string",
                "enum": ["two-onset-span", "tap-estimate", "external-source", "unknown"]
              },
              "anchorStartSeconds": { "type": "number" },
              "anchorEndSeconds": { "type": "number" },
              "anchorBeatSpan": { "type": "number" },
              "estimatedRelativeError_ppm": { "type": "number" }
            },
            "additionalProperties": true
          },
          "timeSignature": {
            "type": "object",
            "properties": {
              "numerator": { "type": "integer", "minimum": 1 },
              "denominator": { "type": "integer", "minimum": 1 }
            },
            "additionalProperties": false
          }
        }
      }
    },

    "difficulties": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "required": ["name", "laneCount", "notes"],
        "additionalProperties": false,
        "properties": {
          "name": { "type": "string" },
          "tier": { "type": "string" },
          "laneCount": { "type": "integer", "minimum": 1 },

          "notes": {
            "type": "array",
            "items": {
              "type": "object",
              "required": ["beat", "lane", "type"],
              "additionalProperties": false,
              "properties": {
                "beat": { "type": "number" },
                "lane": { "type": "integer", "minimum": 0 },
                "type": { "type": "string", "enum": ["tap", "hold", "slide"] },
                "durationBeats": { "type": "number", "exclusiveMinimum": 0 },
                "anchorEvent": { "type": "string" }
              }
            }
          },

          "computedMetrics": {
            "type": "object",
            "properties": {
              "noteCount": { "type": "integer", "minimum": 0 },
              "activeDurationSeconds": { "type": "number" },
              "averageNPS": { "type": "number", "minimum": 0 },
              "peakNPS": { "type": "number", "minimum": 0 },
              "peakNPSWindowSeconds": { "type": "number" },
              "jackRatio": { "type": "number", "minimum": 0, "maximum": 1 },
              "laneEntropy": { "type": "number", "minimum": 0 },
              "chordDensity": { "type": "number", "minimum": 0 },
              "minSameLaneIntervalMs": { "type": "number", "exclusiveMinimum": 0 },
              "patternTransitionRate": { "type": "number", "minimum": 0 }
            },
            "additionalProperties": true
          },

          "sectionPlan": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "label": { "type": "string" },
                "startBeat": { "type": "number" },
                "endBeat": { "type": "number" },
                "targetNPSMin": { "type": "number", "minimum": 0 },
                "targetNPSMax": { "type": "number", "minimum": 0 },
                "actualNPS": { "type": "number", "minimum": 0 }
              },
              "additionalProperties": false
            }
          }
        }
      }
    },

    "validation": {
      "type": "object",
      "properties": {
        "gatesVersion": { "type": "string" },
        "validatedAt": { "type": "string", "format": "date-time" },
        "results": {
          "type": "array",
          "items": {
            "type": "object",
            "required": ["gate", "status"],
            "additionalProperties": false,
            "properties": {
              "gate": { "type": "integer", "minimum": 1, "maximum": 10 },
              "status": { "type": "string", "enum": ["pass", "warn", "fail"] },
              "detail": { "type": "string" }
            }
          }
        },
        "endOfSongSyncCheck": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "lastNoteConvertedSeconds": { "type": "number" },
            "nearestOnsetSeconds": { "type": "number" },
            "deviationMs": { "type": "number" },
            "toleranceMs": { "type": "number" },
            "status": { "type": "string", "enum": ["pass", "warn", "fail"] }
          }
        }
      },
      "additionalProperties": true
    }
  }
}
```

## Time conversion

Constant tempo:

```
sec_per_beat = 60 / BPM
t_note       = songOffset + beat * 60 / BPM
```

Variable tempo — must accumulate segment by segment ([`beatmap-authoring.md`](../../steering/beatmap-authoring.md) §3.1):

```
t(target_beat):
    t = songOffset
    for i in tempo_segments:
        seg_start = segment[i].beat
        seg_end   = segment[i+1].beat  if exists else target_beat
        span      = min(target_beat, seg_end) - seg_start
        if span <= 0: break
        t += span * 60 / segment[i].bpm
    return t
```

This is `O(segments)` per query, so precompute cumulative segment start times at load.

## Gradual tempo changes

Approximate with several small steps. The error is bounded and does **not** accumulate, provided each segment's start time comes from exact accumulation of the preceding segments — the same principle as anchor-plus-interpolation in [`rhythm-general.md`](../../steering/rhythm-general.md) §3.2. Bounded local error is safe; unbounded accumulated error is what kills you.

## Examples

| File | Demonstrates |
|---|---|
| [`example-constant-tempo.json`](example-constant-tempo.json) | Minimal single-tempo chart with a non-integer BPM, derivation recorded, metrics and validation filled in |
| [`example-variable-tempo.json`](example-variable-tempo.json) | Multi-segment tempo map including a stepped gradual accelerando, with the conversion worked out |

Both examples use **fabricated song metadata** and are for format illustration only. The timing values in them are internally consistent arithmetic, not measurements of any real recording.
