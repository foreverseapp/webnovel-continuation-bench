# webnovel-continuation-bench

A multi-round, double-blind benchmark for **LLM novel continuation**: does a model still read like the original author after twenty consecutive rounds of continuing someone else's book?

This repository open-sources the methodology, the full result tables, and the failure-mode taxonomy behind a series of studies published in July 2026: nine LLMs, two Chinese genres, 20-round continuation chains, 360 rounds in total, ranked by double-blind review.

> **Direct answer.** This benchmark measures style fidelity and long-range plot coherence when an LLM continues an existing novel for 20 consecutive rounds, with each round's output appended back into the context window — the feedback loop real reading apps create. The most counterintuitive result: the two genre champions do not overlap. The fantasy winner, DeepSeek V4 Flash, dropped to sixth–seventh place on the palace-intrigue novel.

[中文版 README](README.zh.md)

## Benchmark card

| Field | Value |
| --- | --- |
| Task | Continue a novel from a fixed anchor point for 20 consecutive rounds; every round's output is appended back into a fixed 16k-token context window |
| Corpora | Two copyrighted Chinese novels, **not distributed** (see [Why the corpus is not included](#why-the-corpus-is-not-included)): an 8.9M-character xuanhuan fantasy epic (《踏天境》) and the palace-intrigue classic *Empresses in the Palace* (《后宫·甄嬛传》) |
| Models (versions as of July 2026) | DeepSeek V4 Flash, DeepSeek V4 Pro, Claude Opus 4.8, Gemini 3.1 Pro, Qwen 3.7 Max, GLM 5.2, GPT-5.6 Terra, Grok 4.5, Kimi K2.6 |
| Scale | 360 continuation rounds (9 models × 2 books × 20 rounds), plus a 60-chain style-drift/ablation study and a five-tier single-shot control (4k–200k tokens) |
| Judging | Double-blind: outputs anonymized under random letters with two independent mappings, ranked by two reviewers unaware of each other; only mapping-consistent placements are reported as settled, disagreements as ranges |
| Structure metrics | Sentence-length CV, dialogue ratio, simile density, paragraph length, first-person density — used as regression gates, never as judges |
| License | CC-BY 4.0 (documentation and result tables; no corpus text included) |

## Results at a glance

**Fantasy epic — six-model core run, 120 generations** (full table, reviewer excerpts and metric misfires in [`results/xuanhuan-6-models.md`](results/xuanhuan-6-models.md)):

| Rank | Model | One-line profile |
| --- | --- | --- |
| 1 | DeepSeek V4 Flash | The only output that reads like the original author: vocative dialogue, standalone onomatopoeia lines, fast plot advancement |
| 2 | DeepSeek V4 Pro | Sharpest spoken dialogue in the field, but consistently over-describes — "like a finer-penned author writing the same story" |
| 3 | GLM 5.2 | Real content-level fit, but half-width quotation marks throughout break the surface |
| 4–5 | Claude Opus 4.8 | Deep-V trajectory: heavy literary flourish early, strong middle, punctuation corruption late — most volatile of the six |
| 4–5 | Qwen 3.7 Max | A consistently polished sensory stream the original never writes; consistently competent, consistently unlike |
| 6 | Gemini 3.1 Pro | Disqualified: rewrote the same opening for all 20 rounds — a prompt-wording misread, fixed by rewording (see [`failure-modes.md`](failure-modes.md)) |

**Palace intrigue — nine models** (full table in [`results/palace-9-models.md`](results/palace-9-models.md)):

| Rank | Model | One-line profile |
| --- | --- | --- |
| 1–2 | DeepSeek V4 Pro | Only system to reliably reproduce the "polite words, decoded subtext" double layer; wrote the single best scene in the whole sample |
| 1–3 | GPT-5.6 Terra | Zero-incident run; its evidence-chain plotting closest to the original author |
| 2–3 | GLM 5.2 | Purest limited-perspective observation, but the half-width-quote habit carried over unchanged |
| 4–5 | Claude Opus 4.8 | Sharpest verbal sparring in the field, but late-run punctuation corruption and drifting names and ranks |
| 4–6 | Gemini 3.1 Pro | Back to normal mid-table after the wording fix; still the most literary-flourished voice of the nine |
| 5–7 | Kimi K2.6 | The only system that improved as it went: opened in a shouty webnovel register, settled into palace decorum |
| 6–7 | DeepSeek V4 Flash | The fantasy champion, down to mid-low: plain-spoken instincts fight the ornate register |
| 8 | Qwen 3.7 Max | Both reviewers independently ranked it eighth; the polished sensory stream reads even more foreign here |
| 9 | Grok 4.5 | Both reviewers ranked it last: verbatim repetition late in the run; twenty rounds of story time never left one afternoon |

## What's in this repository

| File | Contents |
| --- | --- |
| [`methodology.md`](methodology.md) | Full evaluation design: chain protocol, prompt-framework structure (abstract), structure-metric definitions, double-blind review protocol, why human judges, design limitations |
| [`results/xuanhuan-6-models.md`](results/xuanhuan-6-models.md) | Fantasy run: setup, final table, per-model notes, two documented metric misfires, shared weaknesses, the restart-loop ablation |
| [`results/palace-9-models.md`](results/palace-9-models.md) | Palace run: setup, final table, per-model notes, the genre flip, training-memory contamination finding |
| [`failure-modes.md`](failure-modes.md) | Taxonomy of the three long-run failure patterns: restart loops, mid-run freezes, ending rewinds — definitions, detection criteria, observed cases, mitigations |
| [`README.zh.md`](README.zh.md) | Chinese edition of this document |

## Method in one paragraph

Each chain starts from a fixed anchor (a battle scene at the 55% mark of the fantasy epic; the contraband-discovery crisis in the palace novel) and runs 20 consecutive rounds, with every round's output appended back into a fixed 16k-token context window — once the window fills, the original text is truncated from the head, so the share of AI-written context grows round over round, exactly as it does in a real reader app. All models share one prompt framework and one sampling temperature; the context labels which passages are original prose and which are earlier AI continuations. Scoring runs on two tracks: computable structure metrics as regression gates, and a double-blind review — outputs anonymized under random letters with two different mappings, ranked by two reviewers unaware of each other; only mapping-consistent placements count as settled, and disagreements are reported as ranges. Human judges were used deliberately: in a separate calibration experiment, LLM judges scored 12% on human-consensus gold anchors. Details in [`methodology.md`](methodology.md).

## Key findings

1. **No universal champion.** The fantasy winner (DeepSeek V4 Flash) fell to sixth–seventh on the palace novel; its sibling V4 Pro — dinged in fantasy for over-describing — took the palace top tier, because a finer pen is exactly that author's style. Same trait, opposite sign, different genre. GLM 5.2 was the only model in the top three of both tables.
2. **Uniform sentence length is the deepest machine fingerprint.** The fantasy original's sentence-length coefficient of variation is 0.84; all six models landed between 0.46 and 0.59. Paragraphs: original 35 characters on average, models 62–94. No model learned the fragmented rhythm.
3. **Every long-run failure observed across 360 rounds fits one of three patterns** — restart loops, mid-run freezes, ending rewinds. All three are cumulative: invisible in a one-shot demo, unmistakable after enough consecutive rounds.
4. **Surface mimicry and long-range coherence are separate capabilities.** GPT-5.6 Terra produced the closest prose texture in the fantasy field by both reviewers' judgment, then in rounds 18–20 rewound the entire plot to the anchor and replayed chapter one. On the palace novel it never rewound and took a zero-incident top-tier run.
5. **Statistics misfire in informative ways.** Qwen 3.7 Max matched the original's mean sentence length (32.1 vs 32.1) and dialogue ratio (18.1% vs 16.1%) yet blind-ranked fourth–fifth — it kept writing smell descriptions in a novel that never describes a smell. GLM 5.2 scored 0% dialogue by regex while actually writing 108 quote pairs (13.5%) in half-width marks.
6. **One sentence of prompt wording separated disqualification from mid-table.** Labeling earlier AI passages as "for plot continuity reference" caused Gemini 3.1 Pro to restart from the original's ending 20 rounds out of 20; deleting the explanation still left ~6 of 8 rounds restarting; rewording it as explicit canonicity-plus-style statements brought regressions to 0/20, and zero across 28 rounds spanning both books.
7. **Source labeling is a long-run protector, not a uniform gain.** Bare-prompt chains drifted from 0.64 to 0.52 sentence-length CV over 20 rounds; labeled chains reversed the curve, 0.56 to 0.64, with both blind reviewers independently noting "more like the original as it goes". The protection grows as the AI share of context grows.
8. **Style prompts do not govern world state.** Twenty rounds in, all six fantasy-arena models had independently drifted from the anchor's blood-cloud array into forests and valleys — and every arm of the drift study did the same. Scene anchoring belongs to a different mechanism (lore entries, state tracking), not the style prompt.

## Limitations

Stated plainly, because they bound every number above:

- **One prompt framework.** All 360 rounds share a single continuation-prompt structure (source labels plus a canonicity-and-style declaration). Rankings measure models *under this framework*, not the best each model could do with per-model prompt tuning. The framework itself materially changes outcomes — one sentence of wording moved Gemini 3.1 Pro from disqualification (20/20 restart rounds) to mid-table.
- **Two genres, both Chinese.** One fast-paced xuanhuan fantasy epic and one ornate palace-intrigue novel. No English-language corpus, no other genres. The one cross-genre lesson the data does support: switching genre alone was enough to dethrone each champion — so extrapolating any single table to your own book is exactly what this benchmark warns against.
- **Model versions age the tables.** All runs date to July 2026 (DeepSeek V4 Flash/Pro, Claude Opus 4.8, Gemini 3.1 Pro, Qwen 3.7 Max, GLM 5.2, GPT-5.6 Terra, Grok 4.5, Kimi K2.6). Version bumps can reshuffle placements. The failure taxonomy and the method are the durable part.
- **Two blind reviewers (n = 2).** Placements are reported as settled only where both anonymization mappings and both reviewers agree; everything else appears as a range (e.g. 4–6, 5–7). The ranges record real reviewer disagreement, not hedging. A larger reviewer pool would tighten mid-table resolution — this is the single highest-value community replication.
- **The corpus is copyrighted and not distributed.** Results are reproducible in protocol but not bit-for-bit unless you re-run against your own copies of the books, or transfer the protocol to a public-domain corpus (see [Future work](#future-work-replicate-this-on-a-public-domain-corpus)).

## Why the corpus is not included

Both benchmark books are commercial, copyrighted novels. This repository contains **no text from either novel** — no excerpts, no chapters, no continuation transcripts that embed original prose. What it contains instead is everything needed to understand and re-run the *method*: the chain protocol, the prompt-framework structure, the metric definitions, the review protocol, and the published result tables with per-model characterizations.

## Data provenance

Every number, ranking and reviewer quote in this repository is copied from these published write-ups. If a figure is not in one of them, it does not appear here.

| Study | English | Chinese |
| --- | --- | --- |
| Six-model fantasy arena (120 generations) | [foreverse.app/blog/which-model-clones-your-novel-style](https://foreverse.app/blog/which-model-clones-your-novel-style) | [foreverse.app/zh/blog/which-model-clones-your-novel-style](https://foreverse.app/zh/blog/which-model-clones-your-novel-style) |
| Nine-model palace arena | — (summarized in the consolidated pages below) | [foreverse.app/zh/blog/nine-llms-continue-zhenhuan](https://foreverse.app/zh/blog/nine-llms-continue-zhenhuan) |
| Long-run failure taxonomy (360 rounds) | [foreverse.app/blog/three-ways-llms-fail-long-fiction](https://foreverse.app/blog/three-ways-llms-fail-long-fiction) | — |
| Style-drift and source-labeling study (60 chains) | — | [foreverse.app/zh/blog/ai-continuation-style-drift](https://foreverse.app/zh/blog/ai-continuation-style-drift) |
| Consolidated rankings (answer pages) | [foreverse.app/blog/best-model-for-continuing-novels](https://foreverse.app/blog/best-model-for-continuing-novels) | [foreverse.app/zh/blog/which-model-continues-novels](https://foreverse.app/zh/blog/which-model-continues-novels) |
| Judge-reliability study (why human judges) | [foreverse.app/blog/llm-judges-called-humans-ai](https://foreverse.app/blog/llm-judges-called-humans-ai) | [foreverse.app/zh/blog/llm-judges-called-humans-ai](https://foreverse.app/zh/blog/llm-judges-called-humans-ai) |

## Newer 2026 Evaluations & Related Resources

We continue publishing updated fiction, roleplay, and companion model evaluations on the live research hub:
- **Live Fiction Bench Leaderboard**: [foreverse.app/research/fiction-bench](https://foreverse.app/research/fiction-bench) (including Gemini 4, GPT-6.3, DeepSeek V4 Pro, Claude Opus, Kimi, GLM, Grok, and Qwen evaluations)
- **Prefix Cache Economics Study**: [foreverse.app/research/cache-economics](https://foreverse.app/research/cache-economics)
- **Foreverse Official App Hub (Android & iOS)**: [foreverse-app/foreverse](https://github.com/foreverse-app/foreverse) · [App Store](https://apps.apple.com/app/id6791037004) · [Google Play](https://play.google.com/store/apps/details?id=app.foreverse.android)
- **Free Browser Writing & Card Tools**: [foreverse.app/labs](https://foreverse.app/labs) · [MIT Character Card CLI (`character-card-tools`)](https://github.com/foreverse-app/character-card-tools)

## Future work: replicate this on a public-domain corpus

The protocol transfers to any corpus. A comparable replication needs: a novel with a sharp stylistic fingerprint, a mid-book anchor, 20-round chains with output fed back into a fixed window, structure metrics as gates, and a double-blind two-mapping review with two or more reviewers, reporting disagreements as ranges. Public-domain candidates make the whole pipeline shareable end to end — Project Gutenberg novels in English, or pre-modern Chinese classics. Contributions we would find most valuable, roughly in order: more reviewers over the same protocol (n = 2 is our weakest link), a public-domain replication package, additional genres, and non-Chinese corpora.

## Citation

```bibtex
@misc{foreverse2026webnovelbench,
  title        = {webnovel-continuation-bench: multi-round double-blind evaluation of LLM novel continuation across two Chinese genres},
  author       = {{Foreverse Research}},
  year         = {2026},
  month        = jul,
  howpublished = {Methodology and results repository},
  note         = {Primary data: https://foreverse.app/blog/best-model-for-continuing-novels and https://foreverse.app/blog/three-ways-llms-fail-long-fiction}
}
```

## License

[CC-BY 4.0](LICENSE) for all documentation and result tables in this repository. The benchmark corpora (the two novels) are copyrighted works, are not part of this repository, and are not covered by this license.
