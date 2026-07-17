# Methodology

This document specifies the full evaluation design behind webnovel-continuation-bench. Every number cited here appears in the published write-ups listed in the [data provenance table](README.md#data-provenance); nothing in this document relies on unpublished data.

## 1. What the benchmark measures

Two capabilities, which the results show to be separable:

- **Style fidelity** — after many rounds of continuation, does the output still read like the original author? Diction, sentence rhythm, paragraph structure, dialogue register, narrative perspective.
- **Long-range plot coherence** — does the story actually advance across rounds, or does the model fall into one of the degenerate patterns cataloged in [`failure-modes.md`](failure-modes.md)?

The unit of evaluation is a **chain**: one model continuing one book from one fixed anchor for 20 consecutive rounds.

## 2. Why multi-round instead of one-shot

In a one-shot setting the context is pure original prose and every competent model mimics it decently. In real reading apps, each AI-written passage is appended back into the context for the next generation, so the model increasingly imitates its own output rather than the original author — drift compounds.

A single-shot control was run first: five context tiers from 4k to 200k tokens (at the largest tier, roughly 270k characters of the original novel fit in the window). Differences between models were mild across all tiers. One clear negative result did emerge from the control: the instruction-free arm, even with the maximum amount of original prose in context, still saturated its output with stock literary clichés (宛如 / 仿佛 / 一丝) at roughly **10× the original's simile density**. Context supplies imitable material; *which text to anchor on* must be stated explicitly — models do not infer it.

Switching to 20 consecutive rounds turned the mild single-shot differences into clearly visible quality tiers. All three failure modes in the taxonomy are cumulative and invisible to one-shot evaluation.

## 3. Corpora and anchors

Two copyrighted Chinese novels, chosen for sharply contrasting stylistic fingerprints. **No text from either novel is distributed with this repository** — the fingerprint statistics below are the published aggregate measurements.

### 3.1 Fantasy epic — 《踏天境》 (Ta Tian Jing)

An 8.9-million-character traditional xuanhuan webnovel.

| Fingerprint dimension | Published value |
| --- | --- |
| Mean sentence length | ≈32 characters (32.1 in the metric comparison) |
| Sentence-length coefficient of variation | 0.84 — short and long sentences alternate violently |
| Mean paragraph length | 35 characters; frequently one sentence per paragraph |
| Onomatopoeia | Regularly placed on its own line |
| Dialogue ratio | 16% of text (16.1% in the metric comparison) |
| Simile density | ≈1 simile marker per 1,000 characters |
| Sensory palette | 8.9M characters without a single smell description — which later became a discriminative fact |

**Anchor:** a battle scene at the 55% depth mark, inside a blood-cloud forbidden-ground array.

### 3.2 Palace intrigue — 《后宫·甄嬛传》 (Empresses in the Palace, Liu Lianzi 流潋紫)

A palace-intrigue classic with a fingerprint nearly orthogonal to the fantasy epic:

| Fingerprint dimension | Published value |
| --- | --- |
| Narrative perspective | First-person limited; ≈9 occurrences of 我 ("I") per 1,000 characters |
| Register | Formal, ornate, elegant book language, built on layered classical similes (no excerpt reproduced here; see the published posts for a quoted example) |
| Honorific system | Strict court forms of address (臣妾 / 本宫 / 娘娘) — one wrong term breaks the register |
| Dialogue structure | Two layers: courteous surface speech, decoded by the narrator's inner voice ("polite words, decoded subtext") |

**Anchor:** the plot crisis where An Lingrong's contraband is discovered and Emperor Xuanling is enraged.

## 4. Chain protocol

1. Start from the fixed anchor point.
2. Generate one continuation round.
3. Append the round's output back into the context.
4. Repeat for 20 rounds per chain.

Context management: the window is fixed at **16k tokens**. Once full, the original text is truncated from the head — so the share of AI-written text in context grows round over round, deliberately mirroring what happens in a real reader app. By late rounds, the majority of the "reference text" the model sees is its own earlier output.

Controlled variables: all models run **the same prompt framework and the same sampling temperature**. No per-model prompt tuning.

Scale actually run:

| Run | Models | Books | Rounds |
| --- | --- | --- | --- |
| Fantasy core arena | 6 | 1 | 120 |
| Palace arena | 9 | 1 | 180 |
| Fantasy protocol, later three models (GPT-5.6 Terra, Grok 4.5, Kimi K2.6) | 3 | 1 | 60 |
| **Cross-genre total** | **9** | **2** | **360** |
| Style-drift / labeling study | — | 1 | 60 chains × 20 rounds |
| Single-shot control | — | 1 | 5 context tiers, 4k–200k tokens |

## 5. Prompt framework (abstract structure)

The framework is described here structurally; exact production wording is not reproduced beyond what the published posts quote.

The continuation context contains three kinds of material:

1. **Original prose** — as much of the novel (leading up to and preceding the current position) as fits.
2. **Prior AI continuations** — all earlier rounds' output, appended in order.
3. **Source labels** — boundary lines inserted into the context marking which passages are original prose and which are earlier AI continuations.

The labels are accompanied by a fixed **declaration**, whose final form makes two explicit, separated statements:

- **Canonicity / continuity:** the AI-continuation passages are canonical story events that have already happened; the continuation must pick up from the very last paragraph, with no skipping and no rewriting.
- **Style anchoring:** style, diction, and sentence rhythm follow the original-prose passages as the baseline.

This separation is load-bearing. An earlier wording described AI passages as "for plot continuity reference", which one model (Gemini 3.1 Pro) read as "these passages are not canon", producing a 20/20 restart loop. The ablation series that pinned this down (old wording 20/20 restarts; labels with no explanation ≈6/8 restarts; two-statement rewording 0/20, and 0 regressions across 28 rounds spanning both books) is documented in [`failure-modes.md`](failure-modes.md#pattern-1-the-restart-loop). Two design rules were adopted from it:

- Wording robustness must be designed for the model most likely to misread it.
- The explanation cannot be omitted: an unexplained label defaults, for some models, to "probably not canon" — no explanation is only marginally better than a bad one.

## 6. Structure metrics

Computable metrics, run over every chain. Their role is fixed: **regression gates, never judges**. Definitions as published:

| Metric | Definition | Reference values (published) |
| --- | --- | --- |
| Sentence-length CV | Coefficient of variation of sentence lengths; measures burstiness — the alternation of short and long sentences | Fantasy original 0.84; all six fantasy-arena models 0.46–0.59 |
| Dialogue ratio | Share of text inside quotation marks | Fantasy original 16% / 16.1% |
| Simile density | Simile markers per 1,000 characters (stock-cliché markers such as 宛如 / 仿佛 / 一丝 tracked separately) | Fantasy original ≈1 per 1,000 characters |
| Paragraph length | Mean characters per paragraph | Fantasy original 35; models 62–94 |
| First-person density | Occurrences of 我 per 1,000 characters; proxy for perspective discipline in first-person fiction | Palace original ≈9; Grok 4.5 output ≈5 |

### 6.1 Why they are gates, not judges

Two documented misfires from the fantasy arena (full detail in [`results/xuanhuan-6-models.md`](results/xuanhuan-6-models.md#two-times-the-metrics-lied)):

- **A false positive.** Qwen 3.7 Max matched the original almost perfectly on paper — mean sentence length 32.1 vs 32.1, dialogue ratio 18.1% vs 16.1%, lowest cliché-simile density in the field — and still blind-ranked fourth–fifth, because every window contained smell-and-texture description in a novel that never once describes a smell. Statistics cannot measure "wrote something the original never writes".
- **A false negative.** The dialogue detector scored GLM 5.2 at 0% dialogue. It had actually written 108 quote pairs (a real ratio of 13.5%) — all in half-width quotation marks, which the full-width-only regex ignored. The blind reviewers, without seeing any statistics, independently caught the same phenomenon and docked it as surface inauthenticity.

The standing rule: statistics gate regressions; close reading delivers verdicts; neither is authoritative alone.

## 7. Double-blind review protocol

1. Each model's chain output is anonymized under a random letter identity.
2. **Two different random letter mappings** are generated for the same set of outputs.
3. Each mapping is given to a different reviewer. The two reviewers do not know each other exists.
4. Reviewers rank the anonymized systems and attach a confidence level to each placement.
5. Only placements that agree **across both mappings** are reported as settled. Placements the reviewers flag as low-confidence, or where they disagree, are reported as ranges (e.g. 4–5, 4–6, 5–7) — the ranges record real disagreement and are deliberately not narrowed.

Consistency actually achieved: in the fantasy arena, the top three and last place matched exactly across both mappings, with both reviewers independently flagging the #4/#5 call as low-confidence (reported as a tie). In the palace arena, the top and bottom tiers matched exactly; adjacent mid-table placements swapped between mappings and are reported as ranges.

## 8. Why human judges

Human reviewers were a deliberate design decision, grounded in a separate judge-reliability experiment (published in full: [Our LLM Judges Called Human Writing AI-Flavored 88% of the Time](https://foreverse.app/blog/llm-judges-called-humans-ai)):

- Four heterogeneous LLM judges, double-blind pairs, both presentation orders, with gold anchors labeled by real humans, scored **12%** on the gold anchors — far below coin-flip, i.e. systematically inverted, not noisy.
- Inter-judge agreement was **86%** — and they agreed on the wrong answers. Agreement measures consistency, not correctness; majority voting cannot cancel a shared training-induced bias.
- In roughly a third of pairs, swapping presentation order flipped the verdict.
- An explicit debiasing preamble rescued one judge family (a Claude-family judge rose to 83% on an expanded 17-pair calibration corpus) but left others at 25–33% — the bias sits below the prompt layer for those models.
- The resulting engineering rule: **an LLM judge that has not passed gold calibration (≥80% on human-consensus anchors) must not be used as an optimization target.** No judge configuration comfortably cleared that bar, so this benchmark's rankings use human judges.

## 9. The style-drift and source-labeling study

A 60-chain study (20 rounds per chain, same fantasy corpus and anchor) isolating the effect of the source-labeling mechanism described in §5.

**Control arm (bare prompt, no style instruction):** sentence-length CV fell from 0.64 (rounds 1–5) to 0.52 (rounds 16–20), drifting away from the original's 0.84 — sentence lengths homogenize. Blind review of the same chains: literary-flourish density rises with round count; late windows show chained similes (枪影如龙、剑光如瀑、声音冰冷如铁) and self-copied imagery (the same gesture, 指尖拂过剑身, recurring across late windows). This is the autoregressive cost made visible: by round 15, most of the model's reference text is its own earlier writing.

**Labeled arm (source labels + declaration):** early rounds performed slightly *worse* than control — with few AI passages in context, the labels carry little information. The curve reverses mid-run as AI share grows: CV recovered from 0.56 to 0.64, and both blind reviewers — under different anonymization mappings — independently described a reverse drift ("more like the original as it goes"; "the worst window is the opening"). One reviewer rated the labeled arm's final window the closest-to-original passage in the entire field.

**Interpretation:** source labeling is not a uniform per-round gain; it is a long-run protector whose value grows with the AI share of the context. Light users barely notice it; heavy continuation users get the most protection.

**What labeling does not fix (published boundaries):** (1) sentence-rhythm alignment stays incomplete — no arm reached the original's 0.84 CV; uniform sentence length remains the deepest shared machine fingerprint observed across experiments; (2) world-state anchoring is out of scope — after 20 rounds every arm had drifted from the blood-cloud array into forests and valleys (one arm produced "sunlight dappling through leaves"); scene state belongs to lore/state-tracking mechanisms, not style prompts.

## 10. Known limitations

See the [Limitations section of the README](README.md#limitations) for the canonical statement. In brief: one shared prompt framework (not per-model tuned); two genres, both Chinese; model versions dated July 2026; two blind reviewers (settled placements require full agreement; everything else is reported as a range); corpora not distributable.

## 11. Replication checklist

The protocol transfers to any corpus, including public-domain ones. A faithful replication needs:

1. **Corpus:** one novel with a sharp, measurable stylistic fingerprint (compute the reference metrics of §6 first — if the fingerprint is bland, the benchmark loses discriminative power).
2. **Anchor:** one fixed mid-book scene; deep enough that substantial original prose precedes it.
3. **Chains:** 20 consecutive rounds per model, each round's output appended back; fixed context window with head-truncation of the original text; same prompt framework and temperature for all models.
4. **Prompt framework:** source labels separating original prose from AI continuations, plus a two-statement declaration (canonicity of AI passages + style anchored to original passages). Ablate the wording before trusting it — one sentence produced a 20/20 disqualification in our data.
5. **Metrics:** the §6 set as regression gates. Validate your dialogue regex against both quotation conventions of your language first.
6. **Review:** anonymize outputs under random letters; two or more independent mappings; two or more reviewers unaware of each other; per-placement confidence; report only mapping-consistent placements as settled and everything else as ranges.
7. **Judges:** human, unless an LLM judge has passed gold calibration at ≥80% on human-consensus anchors for this exact task.
8. **Failure screening:** check every chain against the three patterns in [`failure-modes.md`](failure-modes.md) before reading any ranking — a disqualifying failure mode dominates whatever the metrics say.
