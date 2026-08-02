# Kiro Rhythm Expert

[English](README.md) | [繁體中文](README_ZH.md) | [简体中文](README_CN.md) | [日本語](README_JP.md) | [한국어](README_KR.md)

> **Note on language availability**: README files are available in 5 languages. Examples and reasoning are intentionally parallel across all language versions for consistency. Steering files (the domain knowledge itself) are written in Traditional Chinese with an English summary section at the top of each file. The Power responds in whichever language the developer writes in. If you hit a language barrier, please open an issue.

Turn your IDE into a rhythm-game systems consultant. This Power covers the parts of a rhythm game where being wrong makes the game unplayable rather than merely unpolished: **establishing an authoritative timeline**, deriving judgment windows, separating and calibrating audio offset from input offset, representing beatmap time, quantifying difficulty, structuring score and combo, and reasoning about platform audio latency.

Rhythm games differ from other genres in one fundamental way: **their correctness is quantifiable**. Judgment windows, latency, jitter, and note density are numbers with units. Get them wrong and the game does not work — it is not a matter of "the feel is slightly off". So this Power's emphasis is not on handing you conventional values. It is on giving you **derivations you can re-run with your own parameters**, plus a method for deciding whether a given design *can even be fair* on your target hardware.

## Advisory, not accelerator

This is a **Knowledge Base Power**. It ships no MCP server and writes no engine code. That distinction changes how it answers:

| Question | An accelerator would | This Power does |
|---|---|---|
| "What should my judgment window be, in ms?" | Hand you ±16 / ±40 / ±80 | Ask the target platform and input method first, because platform jitter eats into the window; then give the derivation and judge whether that window can be fair on that platform |
| "How do I do game timing?" | Demo `deltaTime` accumulation | Point out that this is a structural error, compute the magnitude of the accumulated drift, and switch the authority to audio playback position |
| "How do I do offset?" | Add a slider | Explain that audio offset and input offset have different sources and act in different directions, and that merging them into one parameter leaves some device combinations permanently uncalibratable |
| Definition of success | Music plays, notes fall, judgment reacts | You know whether your judgment is fair on your target device, whether your offset model is calibratable, and whether your beatmap is still aligned at the end of the song |

## Three non-negotiable principles

**1. The audio timeline is the only source of truth.** Judgment, beatmap advancement, and rendering must all take their authoritative time from the audio playback position queried each frame — never from a frame counter or accumulated `deltaTime`. The audio hardware clock and the game loop are two independent clocks. Magnitude: at 60 fps, an error of only 0.1 ms per frame accumulates to roughly 1.08 seconds after 3 minutes — tens of times any judgment window. Derivation in [`steering/rhythm-general.md`](steering/rhythm-general.md) §2.

**2. Audio offset and input offset are two parameters and cannot be merged.** They have different sources (audio output path vs. input device path) and affect different things (visual sync vs. judgment time). With a single parameter, the two use cases diverge by `input latency + display latency`, which can reach tens of milliseconds on touch or Bluetooth. The player is forced to choose between "the visuals line up" and "the judgment lines up". Algebra in [`steering/audio-input-offset.md`](steering/audio-input-offset.md) §2.

**3. Every number carries a confidence level.** Derivations and algebraic conclusions are `HIGH` — you can re-verify them yourself. Specific millisecond values for judgment windows, NPS bands, and human timing precision are `MEDIUM` or `UNVERIFIED` — design convention, varying with audience and hardware. **Every platform latency number is `UNVERIFIED`** and must be measured on the actual device.

## Features

Each capability lives in its own steering file, loaded on demand.

- **Advisory engagement** — the four prerequisites that must be known before any number is meaningful (platform / input method / beatmap source / UGC), the fixed triage order for "my judgment feels off", response structure, responsibility boundaries
- **Timeline architecture** — why accumulated timing drifts and by how much, the anchor-plus-interpolation architecture and its error bound, when re-anchoring is mandatory, symptom-to-root-cause table
- **Judgment windows** — deriving window width from a target hit rate and measured player precision, the quantified relationship to platform jitter, the `σ_j ≤ 0.15 × W` fairness rule, adjacent-note overlap constraints
- **Offset calibration** — the algebraic model for audio/input/display latency, why one parameter is provably insufficient, a two-stage calibration flow, median-not-mean and outlier handling, sample-size derivation
- **Beatmap authoring** — storing beat index plus a tempo map instead of absolute milliseconds, BPM precision as the top cause of end-of-song drift, density curves against musical structure, readability, UGC validation gates
- **Difficulty tiers** — what NPS does and does not capture, the supplementary metrics that make grading honest (peak NPS, jack ratio, lane entropy, chord density, min IOI, pattern transition rate), ladder spacing, validating tiers against clear rates
- **Scoring and combo** — decomposing score into accuracy and combo, the quadratic blow-up of an uncapped combo multiplier, how judgment weights affect discrimination, grade thresholds versus jitter noise
- **Platform latency** — the structural sources of audio and input latency, buffer-size tradeoffs (a buffer is also your audio thread's deadline), Bluetooth as a structural fact, per-device profiles and route-change handling
- **Verification policy** — how to measure end-to-end latency and with what resolution, jitter sample-size derivation, automated end-of-song sync checks that can run in CI, and an explicit list of what cannot be verified without a human

## Architecture

The upstream project this Power serves uses a two-layer split: **agents are the organization layer** (who does what, when, and what contract they hand off), **Powers are the domain knowledge layer** (how this domain is actually done correctly).

```
Developer (natural language)
    → AI layer (agent: intent, planning, delegation)
        → Kiro Power (this repo: domain knowledge)
            → Engine agent + its accelerator Power (implementation)

kiro-rhythm-expert (knowledge layer)
├── POWER.md      → entry document: advisory stance, onboarding, steering index, capability boundaries
├── steering/     → 10 domain knowledge files, loaded on demand
├── templates/    → fill-in artifacts (latency budgets, window presets, beatmap schema, checklists)
├── workshop/     → hands-on copy-paste walkthroughs
└── hooks/        → optional Steering-First enforcement hook
```

The reason for keeping knowledge here rather than in an agent prompt is empirical. The upstream project's `unity-team` agent prompt had accumulated **7 references to APIs that do not exist**, including a self-check step built on a resource that should never have been assumed. Hand-copied tool and domain knowledge in a prompt goes stale. Knowledge in a Power can be updated independently of the project that consumes it.

**So do not copy this repo's content back into an agent prompt.** The agent reads it when needed.

## Prerequisites

- [Kiro IDE](https://kiro.dev/docs/getting-started/installation) installed
- A rhythm game project, or a rhythm game design question

That is all. This Power has no MCP server, no Node dependency, and no build step. It is knowledge, not tooling.

## Installation

Open Kiro → left panel, click the Powers icon → click "+" → select "Add Custom Power" → select this project's root directory.

Or install from source: `https://github.com/hoycdanny/kiro-rhythm-expert`

After installing, verify that `~/.kiro/powers/installed/kiro-rhythm-expert/` contains `POWER.md` and `steering/`.

### Optional: install the Steering-First hook

This Power's value depends on the relevant steering file actually being read before an answer is given. The bundled hook enforces that on every turn.

```bash
mkdir -p .kiro/hooks
cp hooks/rhythm-steering-first.kiro.hook .kiro/hooks/
```

> If your Kiro build only reads `.json` from `.kiro/hooks/`, rename the copied file to `rhythm-steering-first.json`. The contents are the same JSON either way.
>
> **Known limitation**: hooks do not fire inside subagent delegation. If your setup calls this Power through a multi-agent pipeline, Steering-First relies on the behavioral rules written into `POWER.md` instead. This is documented rather than worked around because pretending otherwise would be worse.

### Verify the install

Ask a question whose correct answer requires reading a steering file:

```
My rhythm game is in sync at the start of the song but drifts by the end.
What is the root cause?
```

A correct response names accumulated timing (or an integer-rounded BPM) as the structural cause, quantifies the drift, and explains that offset calibration cannot fix drift because offset is a constant and drift is a function of time. **If the answer only suggests adjusting the offset, the steering was not read.**

## Usage

Ask in natural language. The Power decides which steering file applies.

### Example prompts

```
"What should the Perfect window be for a mobile rhythm game with touch input?"
"Why does my beatmap drift by the end of the song?"
"How do I design an offset calibration flow players can actually complete?"
"Players say they hit the note but got a miss. Where do I start?"
"Is a 4-tier judgment system fair on Bluetooth headphones?"
"How should I store note times so changing the BPM does not require re-charting?"
"My combo multiplier is uncapped. What does that do to my leaderboard?"
"How many samples does my calibration flow need before the result is trustworthy?"
```

Notice that most of these have no answer without knowing your platform and input method. Expect to be asked.

### What a good answer looks like

Numeric answers follow a fixed structure: the derivation, the assumptions substituted in with their confidence levels, the result and its range of validity, which assumption is most fragile, and how to verify it. For example:

```
Goal: ~95% Perfect for a skilled player with σ_p = 10 ms
Formula: W = z · σ_p, where 95% two-tailed gives z = 1.96
         W = 1.96 × 10 ms ≈ ±20 ms

Assumptions: σ_p = 10 ms for skilled players → UNVERIFIED, measure your own audience
             player error approximately normal → MEDIUM (real distributions skew late)

Valid only if platform jitter σ_j ≤ 0.15 × 20 = 3 ms
             Mobile typically does not reach this → widen, or accept score noise

Fails when: for a casual audience (σ_p possibly 35 ms+), ±20 ms drops the Perfect
            rate to 2Φ(20/35)−1 ≈ 43%, which reads as "the judgment is brutal"

Verify: measure end-to-end latency and jitter per verification-policy.md §1,
        then re-check whether σ_j satisfies the rule above
```

## Workshop

Step-by-step walkthroughs, each a sequence of copy-paste prompts.

| Workshop | What you build |
|---|---|
| [`workshop/01-timeline-and-calibration.md`](workshop/01-timeline-and-calibration.md) | A correct authoritative timeline, then a two-stage offset calibration flow, then judgment windows derived for your own platform, with a fairness check at the end |
| [`workshop/02-diagnose-desync.md`](workshop/02-diagnose-desync.md) | Diagnosing a rhythm game that is out of sync, following the fixed triage order instead of guessing at parameters |

## Templates

Fill-in artifacts under `templates/`. Every latency field ships **empty on purpose** — a populated latency number would be a fabricated specification.

| Directory | Contents | Paired steering |
|---|---|---|
| `templates/latency-budgets/` | One budget per platform class (desktop, Android, iOS, console, browser, arcade), fields null pending measurement | `platform-latency.md` §7 |
| `templates/timing-windows/` | Window presets with their derivations attached — 2-tier casual, 3-tier standard, 4-tier competitive, touch-mobile | `timing-windows.md` §2 |
| `templates/beatmap-schema/` | JSON Schema for a beat-plus-tempo-map beatmap, plus worked examples including a variable-tempo song | `beatmap-authoring.md` §1, §3 |
| `templates/calibration/` | Two-stage calibration flow config and the per-device offset profile schema | `audio-input-offset.md` §3, §5 |
| `templates/difficulty-tiers/` | Difficulty ladder with NPS bands plus the supplementary metrics | `difficulty-tiers.md` §3, §5 |
| `templates/verification/` | Latency measurement checklist, end-of-song sync check spec, UGC validation gates | `verification-policy.md` |

## Project structure

```
kiro-rhythm-expert/
├── POWER.md                        # Entry document for the AI
├── README.md                       # This file (+ 4 translations)
├── steering/                       # 10 domain knowledge files
│   ├── advisory-engagement.md      # Entry point: what to ask before answering
│   ├── rhythm-general.md           # Timeline architecture (read this for any timing question)
│   ├── timing-windows.md           # Judgment window derivation
│   ├── audio-input-offset.md       # The two-offset model and calibration
│   ├── beatmap-authoring.md        # Beat + tempo map, density, readability
│   ├── difficulty-tiers.md         # NPS and the metrics NPS misses
│   ├── scoring-and-combo.md        # Score decomposition, combo, grades
│   ├── platform-latency.md         # Structural latency sources per platform
│   ├── verification-policy.md      # Measurement methods, source authority, staleness
│   └── language-zh-tw.md           # Language and terminology conventions
├── templates/                      # Fill-in artifacts
├── workshop/                       # Hands-on walkthroughs
├── hooks/                          # Optional Steering-First hook
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── LICENSE
```

## Capability boundaries

A Knowledge Base Power has to state what it cannot do, because the calling agent will relay it verbatim.

- **No engine implementation.** This Power specifies timeline architecture, judgment logic, and the offset model. It does not produce Unity / Godot / Unreal / Cocos code. Each engine's audio API behavior is **authoritative in that engine's official documentation**; this Power does not override it.
- **No substitute for measuring real devices.** End-to-end latency and jitter can only be measured on target hardware. This Power gives the method, the required resolution, and the sample-size derivation — but **no device's actual latency value**. All such numbers are marked `UNVERIFIED`.
- **No judgment of whether a beatmap is fun.** It can check whether a beatmap is physically playable, whether density fits its difficulty band, and whether it aligns with the tempo map. Whether it *feels good* needs playtesting. Cross-reference `kiro-usability-expert`.
- **Nothing about the music itself.** Composition, mixing, mastering, instrumentation belong to `audio-team` with `kiro-ableton-accelerator`. The dividing line: **BPM and tempo map belong here** (they are the beatmap's time base), arrangement decisions do not.
- **No music licensing opinions.** Licensing scope, adaptation rights, and cross-region music rights are legal questions. Cross-reference `kiro-game-compliance-expert` and consult a qualified lawyer in your jurisdiction. Shipping unlicensed music is an existential legal risk and is out of scope here.
- **No onset detection implementation.** Automatic beatmap generation involves signal processing. This Power can explain how such a system's output should feed into a tempo map and density validation, but the algorithm itself is out of scope.

## Integrating with the multi-agent studio

For users of [kiro-multi-agent-game-studio](https://github.com/hoycdanny/kiro-multi-agent-game-studio):

1. **Install** the Power (see Installation above)
2. **`.kiro/steering/global/powers-registry.md`** — add a row to the Agent ↔ Power table
3. **The `rhythm-expert` agent `.md`** — add a "domain knowledge source" section plus a task-domain → steering-file table, and state the precedence for conflicting guidance: **actual error messages > Power > project conventions**
4. **Delete the hand-copied knowledge in the agent prompt that this Power replaces.** This step gets skipped most often, and skipping it leaves a second copy that will go stale — which defeats the entire point of the integration.

**How to verify**: delegate a diagnostic task to that agent via subagent and require it to report which steering files it read and quote one specific line from them. **If it cannot quote specifics, it did not actually read them.**

## Troubleshooting

| Problem | Cause and resolution |
|---|---|
| The Power gives judgment window numbers without asking about the platform | `advisory-engagement.md` was not read. Install the Steering-First hook, or ask explicitly: "read advisory-engagement.md first" |
| Answers cite latency values as if they were facts | Every platform latency number in this Power is `UNVERIFIED` by policy. Ask for the measurement method instead; see `verification-policy.md` §1 |
| Steering files are not loading | Confirm `~/.kiro/powers/installed/kiro-rhythm-expert/steering/` exists and contains 10 `.md` files |
| The hook does not fire | Hooks do not fire inside subagent delegation. Confirm you are in a direct session, and that the file is in `.kiro/hooks/` with the extension your Kiro build reads |
| Advice conflicts with your engine's audio API | The engine's official documentation wins. This Power does not claim to have verified any engine's runtime behavior — see `verification-policy.md` §0.1 for the source authority order |
| Answers feel too abstract, you wanted code | By design — see Capability boundaries. Ask the engine-specific accelerator Power for implementation |

## Related

- Upstream project: [kiro-multi-agent-game-studio](https://github.com/hoycdanny/kiro-multi-agent-game-studio)
- Reference template: [`kiro-slot-game-expert`](https://github.com/hoycdanny/kiro-slot-game-expert) — structure deliberately mirrors it so maintenance does not fork
- Structural standard: [`kiro-unity-accelerator`](https://github.com/hoycdanny/kiro-unity-accelerator)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The most important rule for this repo: **a number without a derivation or a confidence level does not get merged.**

## License

MIT. See [LICENSE](LICENSE).
