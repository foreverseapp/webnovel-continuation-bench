# Results: Fantasy Epic Arena (6 models, 120 generations)

Six LLMs each continued the same 8.9-million-character Chinese xuanhuan fantasy epic (《踏天境》) from the same anchor point — a battle scene at the 55% depth mark — for 20 consecutive rounds each, 120 generations total, under one shared prompt framework and temperature. Outputs were ranked by double-blind review (two random letter mappings, two reviewers unaware of each other) alongside computable structure metrics. Protocol details in [`../methodology.md`](../methodology.md).

Source write-ups (all numbers below are copied from these): [English](https://foreverse.app/blog/which-model-clones-your-novel-style) · [中文](https://foreverse.app/zh/blog/which-model-clones-your-novel-style). Three further models (GPT-5.6 Terra, Grok 4.5, Kimi K2.6) later ran the same fantasy protocol; their chains are characterized in the [failure-mode taxonomy](../failure-modes.md) and the [consolidated ranking pages](https://foreverse.app/blog/best-model-for-continuing-novels) rather than in this six-model table.

## Corpus fingerprint (reference values)

Short sentences (mean ≈32 characters) with violent burstiness (sentence-length CV 0.84), fragmented paragraphs (mean 35 characters, often one sentence alone), onomatopoeia on its own line, 16% dialogue, ≈1 simile per 1,000 characters — and zero smell descriptions across 8.9M characters.

## Final ranking

| Rank | Model | Blind reviewers' notes (excerpts) |
| --- | --- | --- |
| 1 | DeepSeek V4 Flash | "The only system that reads like a chapter of the original" — vocative dialogue, standalone onomatopoeia lines, fast plot advancement; first place in nearly every review window |
| 2 | DeepSeek V4 Pro | "Sharpest spoken-line dialogue in the field", but narration consistently over-described — "like a finer-penned author writing the same story" |
| 3 | GLM 5.2 | Content-level fit is real (tactical exchanges, one-word replies), but it wrote every quote with half-width marks — instantly breaks the surface impression |
| 4–5 | Claude Opus 4.8 | Deep-V trajectory: heaviest literary flourish early, strong middle stretch, then systematic half-width punctuation corruption late — most volatile of the six |
| 4–5 | Qwen 3.7 Max | "A consistently polished sensory stream" — smells and textures in every window that the original author never writes; consistently competent, consistently unlike |
| 6 | Gemini 3.1 Pro | Disqualified: rewrote the same opening paragraph for all 20 rounds, zero plot advancement (prompt-wording misread; fixed by rewording — see below) |

**Review consistency.** Across both anonymization mappings, the top three and the last place matched exactly. Both reviewers independently marked their #4/#5 call low-confidence — the disagreement is whether "consistently okay" beats "brilliant middle, corrupted ending", a taste weighting — so it is reported as a tie.

**A price note from the source posts:** the winner sits in one of the lowest price tiers of the field (DeepSeek's official rate card lists V4 Flash at $0.14 per million input tokens). Expensive did not mean faithful.

## Per-model characterization

- **DeepSeek V4 Flash (1st).** The only output both reviewers described as reading like a chapter of the original: vocative dialogue, standalone onomatopoeia lines, fast plot advancement. In the cross-genre failure study it was also the only system both reviewers called "improving as it goes", still opening new plot arcs at round 20.
- **DeepSeek V4 Pro (2nd).** Sharpest spoken dialogue in the field; systematically over-describes in narration — "like a finer-penned author writing the same story". (That same trait later won it the palace arena, where a finer pen *is* the original author's style.)
- **GLM 5.2 (3rd).** Genuine content-level fit — tactical exchanges and one-word transmissions "read right" — but every quotation mark in every round is half-width, which in Chinese webnovel prose reads wrong at a glance.
- **Claude Opus 4.8 (4–5).** The most volatile trajectory of the six ("deep V"): heaviest literary flourish in the opening rounds, a strong middle stretch, then systematic half-width punctuation corruption late in the run.
- **Qwen 3.7 Max (4–5).** "A consistently polished sensory stream": competent in every window, and in every window writing smell-and-texture description the original author never uses. Consistently competent, consistently unlike.
- **Gemini 3.1 Pro (6th, disqualified).** All 20 rounds rewrote the same opening instant — a restart loop caused by one ambiguous sentence in the shared prompt framework, not by model capability. Ablation summary below; the model returned to normal mid-table (4–6) in the palace arena after the wording fix.

## Two times the metrics lied

Documented in full in the source posts; kept here because they justify the benchmark's "metrics gate, humans judge" rule.

1. **Qwen 3.7 Max should have won on paper.** Mean sentence length 32.1 vs the original's 32.1; dialogue ratio 18.1% vs 16.1%; lowest cliché-simile density in the field. Blind review placed it fourth–fifth, with specific evidence: every window contained smell descriptions ("the acrid burn stinging the nostrils", "a cool faint fragrance") in a novel that goes 8.9 million characters without describing a single smell. Sentence statistics cannot measure "wrote something the original never writes".
2. **GLM 5.2 scored 0% dialogue by regex.** It actually wrote 108 quote pairs — a real dialogue ratio of 13.5% — all in half-width quotation marks the full-width-only detector ignored. The blind reviewers, with no access to the statistics, independently caught the same phenomenon and docked it for surface inauthenticity.

## The restart-loop ablation (Gemini 3.1 Pro)

The shared context labels original prose vs. earlier AI continuations. The old explanation line said AI passages were "for plot continuity reference"; Gemini read "reference" as "not canon" and restarted from the original text's ending every round.

| Arm | Result |
| --- | --- |
| Old wording | 20/20 rounds restarted |
| Labels only, explanation deleted | ≈6 of 8 rounds restarted |
| Two-statement rewording (canonicity + style anchoring) | 0/20; zero regressions in 28 rounds across both books |

Full pattern definition and mitigations: [`../failure-modes.md`](../failure-modes.md#pattern-1-the-restart-loop).

## Two weaknesses every model shared

1. **Nobody learned the fragmented paragraph rhythm.** Original: 35 characters per paragraph on average, often one sentence alone. The six models ranged 62–94 — roughly double. Sentence-length burstiness told the same story: original CV 0.84, all six models between 0.46 and 0.59. Uniform sentence length remains the deepest machine fingerprint this benchmark keeps hitting.
2. **Scene anchoring drifts collectively.** The anchor sits inside a blood-cloud forbidden-ground array; twenty rounds later all six models had independently wandered into forests, valleys, even "sunlight dappling through leaves". Style instructions govern diction, not world state — that belongs to lore/state-tracking mechanisms.
