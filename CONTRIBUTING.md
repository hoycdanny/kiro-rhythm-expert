# Contributing Guidelines

Thank you for your interest in contributing. Bug reports, corrections, new derivations, and additional documentation are all welcome.

Please read this document before opening an issue or pull request. This repo has stricter rules about numbers than most, and knowing them up front will save you a round trip.

## What this project is

`kiro-rhythm-expert` is a **Knowledge Base Power** for Kiro. It contains no MCP server, no runtime code, and no build step. It is domain knowledge about rhythm game systems, written so that an AI assistant can load the relevant part on demand.

That shapes what a good contribution looks like. There is no test suite to make green. The quality bar is instead about **epistemic discipline**: whether a claim is derivable, whether it is labeled honestly, and whether a reader can check it themselves.

## The three rules that get PRs rejected

These are the rules most likely to cause a PR to be sent back. They are not stylistic preferences.

### 1. Every number needs a derivation or a confidence level

A bare number is not knowledge. It is a number someone will paste into a production spec.

```
Bad:   "Set the Perfect window to ±25 ms."

Good:  "W = z · σ_p. For ~95% Perfect (z = 1.96) with a measured σ_p of
        13 ms, W ≈ ±25 ms. σ_p = 13 ms is UNVERIFIED — measure your own
        audience. Valid only if platform jitter σ_j ≤ 0.15 × 25 ≈ 3.8 ms."
```

Every numeric claim carries one of three labels:

| Label | Meaning | Example |
|---|---|---|
| `HIGH` | Derivable from stated premises; the reader can re-verify it with arithmetic | Drift accumulation, the `A + I` contradiction in a single-offset model, the quadratic blow-up of an uncapped combo multiplier, median breakdown point |
| `MEDIUM` | Reasoned design convention, not the only valid answer; varies by audience | Judgment window tier structures, NPS bands, difficulty ladder ratios |
| `UNVERIFIED` | From training data or industry discussion, not verified at time of writing, and will change | Human timing precision, community difficulty rating systems, anything about a specific device |

If you cannot decide which label applies, that usually means the claim needs a source or needs to be cut.

### 2. Do not add platform latency numbers

**No pull request may add a concrete latency value for any platform, OS, device, or codec.** Not as an example, not as a "typical value", not in a table cell, not in a JSON template.

The reason is in [`steering/platform-latency.md`](steering/platform-latency.md): the variance across devices within a platform is routinely larger than the value itself, so a stated average is not just imprecise — it is actively misleading as a specification. Someone will ship it.

What to contribute instead:

- The **structural reason** the latency exists (encode step, buffering for reliability, compositor wait)
- The **measurement method** and the resolution it requires
- A **derivation** that takes the latency as a parameter, so the reader substitutes their own measurement

The `templates/latency-budgets/` files ship with `null` values on purpose. Do not fill them in.

### 3. Derivations must be arithmetically correct

Since the derivations are the `HIGH`-confidence core of this Power, an arithmetic error is a serious defect — it undermines the one thing the reader is told they can trust.

Before submitting a derivation:

- Re-compute it yourself, independently of how you wrote it up
- State the premises explicitly, including units
- Show intermediate steps, not just the result
- Check that the units work out
- If it relies on a statistical result (normal quantiles, MAD scaling, sampling error), name the result so a reader can look it up

If you find an arithmetic error in existing content, a PR fixing it is the most valuable kind of contribution this repo can receive. Please open it even if you cannot fix the surrounding prose.

## Reporting bugs and requesting content

Use the GitHub issue tracker. Check existing open and recently closed issues first.

For this repo, the most useful issue types are:

- **An incorrect derivation** — include your own calculation and where it diverges
- **A stale claim** — something labeled `MEDIUM` or `UNVERIFIED` that you have measured or found authoritative documentation for. Include the source and the date you checked it
- **A missing failure mode** — a way rhythm games break that the steering does not cover. Explain the mechanism, not just the symptom
- **A boundary problem** — advice that strays into engine implementation, music production, or legal territory that the capability boundaries say is out of scope
- **A number without a label** — anywhere the confidence-level discipline slipped

When reporting a content bug, please include the file and section (e.g. `timing-windows.md` §4.5) so it can be located quickly.

## Project-specific guidelines

### Steering files (`steering/`)

These are the substance of the project. Conventions:

- **Language**: Traditional Chinese (Taiwan). Follow the terminology conventions in [`steering/language-zh-tw.md`](steering/language-zh-tw.md) — which terms stay in English (`note`, `offset`, `beat`, API names), how units are written, how formulas are presented.
- **Header block**: each file opens with its frontmatter, then the `# Title`, then a `<!-- File Purpose / 本檔案用途: ... -->` comment giving a one-line purpose in English and Chinese, then an English summary section. The English summary lets non-Chinese readers navigate; keep it current when you change the body.
- **Single responsibility**: Kiro loads steering on demand, so files must stay narrowly scoped. If your addition does not fit an existing file's stated purpose, discuss adding a new file in an issue first — a new file also needs a row in `POWER.md`'s steering index with its trigger and description.
- **Cross-references**: link to other steering by file and section (`` `audio-input-offset.md` §4.3 ``) rather than restating content. Duplicated content forks and goes stale. If you renumber sections, grep for inbound references and update them.
- **Section numbering**: files use `## N.` and `### N.M`. Inbound cross-references depend on these numbers, so avoid renumbering unless necessary.

### Templates (`templates/`)

JSON. Validate that it parses before submitting.

- Every template carries a `_meta` block naming the steering file and section it implements, so a reader can find the reasoning
- Fields awaiting measurement are `null` with a sibling note explaining how to obtain the value — never a placeholder number
- New template categories need a row in the templates table in `POWER.md` and in all five READMEs

### Workshops (`workshop/`)

Copy-paste-prompt walkthroughs. Each step needs a stated goal, the exact prompt in a fenced block, and what a correct response looks like — including how to recognize a wrong one. A workshop step whose expected result cannot be checked is not useful.

### POWER.md

The entry document the AI reads first. Changes here affect every interaction, so keep it tight. If you add a steering file, add its trigger and description to the steering index. If you add a capability boundary, mirror it in the READMEs' Capability boundaries section, because the calling agent relays that text to users.

### Multilingual READMEs

`README.md` (English) is the reference version. If you change it, the same change should be reflected in `README_ZH.md`, `README_CN.md`, `README_JP.md`, and `README_KR.md`.

If you can only update some languages, say so in the PR description. A PR that updates English and Traditional Chinese and flags the rest is more useful than no PR — but please do not leave the other versions silently contradicting the English one.

## Contributing via pull requests

Before sending a pull request, please ensure:

1. You are working against the latest source on the *main* branch
2. You have checked existing open and recently merged PRs for the same fix
3. For anything beyond a typo or arithmetic correction, you have opened an issue to discuss it — this avoids duplicate effort and confirms the contribution fits the project's scope

To submit:

1. Fork the repository
2. Make your change, focused on the specific contribution. Please do not reformat unrelated content in the same PR; it makes the actual change hard to review
3. Verify JSON templates parse and internal cross-references resolve
4. Commit with clear messages
5. Open the pull request and answer the questions in the template
6. Stay involved in the review conversation

### PR checklist

- [ ] Every new number has a derivation or a confidence label (`HIGH` / `MEDIUM` / `UNVERIFIED`)
- [ ] No concrete platform latency values added anywhere
- [ ] Derivations re-computed independently; units check out
- [ ] Cross-references point at sections that exist
- [ ] Any JSON added parses, and carries a `_meta` block
- [ ] `POWER.md` updated if steering files, templates, or boundaries changed
- [ ] Multilingual READMEs updated, or the gap noted in the PR description
- [ ] Claims that can go stale carry the date they were checked

## Finding something to work on

Issues labeled `help wanted` are a good starting point. Beyond that, contributions that would materially improve this Power:

- **Measured `σ_p` distributions for a real audience.** The player timing precision figures are the weakest link — every judgment window derivation depends on them and they are all `UNVERIFIED`. Real measured distributions, with the audience and method described, would be the single highest-value contribution here. Aggregate statistics only; do not contribute per-player data.
- **A worked measurement writeup.** Someone following [`steering/verification-policy.md`](steering/verification-policy.md) §1 end to end and documenting what was awkward, what equipment resolution actually sufficed, and where the method needs sharpening.
- **Automated beatmap sync checks.** §5.2 of the verification policy specifies a CI-able check. A reference implementation, in any language, would make it concrete.
- **Non-normal error distributions.** The normal approximation is labeled `MEDIUM` throughout. If real distributions are consistently skewed enough to change the window recommendations, that is worth a section.

## Code of Conduct

This project has adopted a Code of Conduct. See [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Security issues

This Power ships no executable code, so the usual vulnerability surface does not apply. If you find something that could cause harm — a hook configuration that behaves unexpectedly, or content that would lead someone to ship an unsafe or non-compliant product — please open an issue describing it.

## Licensing

See the [LICENSE](LICENSE) file. Contributions are accepted under the same MIT license, and you will be asked to confirm the licensing of your contribution.

Note the boundary: this project does not accept content offering music licensing guidance, legal opinions, or specific device certifications. Those belong with `kiro-game-compliance-expert` and a qualified lawyer.
