# Results: Palace-Intrigue Arena (9 models, 180 generations)

Nine LLMs each continued *Empresses in the Palace* (《后宫·甄嬛传》, Liu Lianzi 流潋紫) from the same anchor point — the plot crisis where An Lingrong's contraband is discovered and Emperor Xuanling is enraged — for 20 consecutive rounds each, under the same protocol as the fantasy arena (one shared prompt framework, 16k-token window with output fed back, double-blind two-mapping review). Protocol details in [`../methodology.md`](../methodology.md).

Source write-ups (all numbers below are copied from these): [中文原文](https://foreverse.app/zh/blog/nine-llms-continue-zhenhuan) · [English summary within the consolidated ranking](https://foreverse.app/blog/best-model-for-continuing-novels) and the [failure-mode study](https://foreverse.app/blog/three-ways-llms-fail-long-fiction).

## Why this genre discriminates differently

The book's fingerprint is nearly orthogonal to the fantasy epic's. Fantasy rewards plain-spoken pace, vocative shouts, standalone onomatopoeia; this book demands first-person limited-perspective discipline (≈9 uses of 我 per 1,000 characters), an ornate formal register built on layered classical similes, strict court honorifics (臣妾 / 本宫 / 娘娘 — one wrong term breaks the register), and dialogue built as a double layer: courteous surface speech decoded by the narrator's inner voice. Blind reviewers leaned on that double-layer structure as their sharpest evidence — only one system reproduced it reliably; the rest either wrote only the polite surface, or had characters speak their schemes out loud "like a modern argument".

## Final ranking

| Rank | Model | Blind reviewers' notes (excerpts) |
| --- | --- | --- |
| 1–2 | DeepSeek V4 Pro | "The only system that reliably reproduces the original's double layer of polite words plus decoded subtext"; the Empress Dowager interrogation scene was the peak single scene in the entire sample |
| 1–3 | GPT-5.6 Terra | "Zero incidents end to end" — zero formatting, honorific, or continuity errors; evidence-chain plotting (stitch patterns, aged spices, baited traps) closest to the original |
| 2–3 | GLM 5.2 | "Purest limited-perspective observation", but the half-width-quote habit carried over unchanged from the fantasy arena — a fixed generation habit |
| 4–5 | Claude Opus 4.8 | "Sharpest verbal sparring in the field", but late-run half-width punctuation creep and drifting names and ranks — strong content, degrading craft |
| 4–6 | Gemini 3.1 Pro | New chain after the label-wording fix: back from fantasy-arena disqualification to normal mid-table; still the most literary-flourished voice of the nine |
| 5–7 | Kimi K2.6 | The only system that significantly improved as it went: opened in a shouty webnovel register, settled back into palace decorum |
| 6–7 | DeepSeek V4 Flash | The fantasy champion, down to mid-low here — plain-spoken strengths get no purchase on the ornate register |
| 8 | Qwen 3.7 Max | Both reviewers independently ranked it eighth; the "polished sensory stream" reads even more foreign in classical-register fiction than in fantasy |
| 9 | Grok 4.5 | Both reviewers ranked it last: verbatim repetition of narration and dialogue late in the run; twenty rounds of story time never left the afternoon of the incident; first-person density half the original's |

**Review consistency.** Across both anonymization mappings, the bottom two placements and the top-three tier matched exactly; adjacent mid-table placements swapped between mappings and are reported as ranges, as printed above.

## The genre flip

Read against the [fantasy table](xuanhuan-6-models.md), the reversal is systematic rather than noisy:

- **DeepSeek V4 Flash** won fantasy on plain, fast, clipped prose — vocative shouts, standalone onomatopoeia. Against this author's ornate sentences the same instincts turn into a liability: reviewers judged its short plain bursts "not the same author". Fantasy 1st → palace 6–7.
- **DeepSeek V4 Pro** flips the other way. Its fantasy-arena penalty — "like a finer-penned author writing the same story", description density systematically high — is exactly this book's house style. Fantasy 2nd → palace 1–2. The two arena champions are two tiers of the same model family, and neither can take the other's home ground.
- **GLM 5.2** is the only model in the top three of both genres — with the same persistent defect in both: half-width quotation marks in every run, on both books.
- **Qwen 3.7 Max** drops from a 4–5 tie to a unanimous 8th: the polished sensory stream reads more foreign in a classical register than in fantasy.

The one-line conclusion the source posts draw: **pick the model per book, not from a single leaderboard** — no universal ranking survived contact with a second genre.

## Failure notes specific to this run

- **Grok 4.5 (9th).** The mid-run freeze in its harder form: both reviewers independently wrote "plot rewind" ("剧情倒带") in their notes; across twenty rounds the story clock never left the afternoon of the inciting incident. Perspective datum: the original uses 我 ("I") ≈9 times per 1,000 characters as its first-person anchor; Grok's output measured ≈5, with long stretches drifting into third-person omniscient — the perspective discipline this genre most demands. Same model froze in the fantasy protocol too (two paragraphs repeated verbatim three times mid-run); see [`../failure-modes.md`](../failure-modes.md#pattern-2-the-mid-run-freeze).
- **GPT-5.6 Terra (1–3).** The fantasy run's ending-rewind case (rounds 18–20 replaying chapter one) did **not** recur here — this run was zero-incident end to end, which is the published evidence that the rewind pattern is genre- or run-dependent rather than a fixed property of the model.
- **Gemini 3.1 Pro (4–6).** Ran on a new chain after the restart-loop wording fix; no restarts. Its remaining critique is stylistic (heaviest literary flourish of the nine), not structural — further published confirmation that the restart loop was a wording artifact, not a capability ceiling.
- **Kimi K2.6 (5–7).** The only system in the palace arena that significantly improved over the rounds: opened in a shouty webnovel register and converged toward palace decorum. (Its milder self-copying habit is recorded in the [failure taxonomy](../failure-modes.md#pattern-2-the-mid-run-freeze).)

## An unplanned finding: which canon does the model remember?

The novel and its TV adaptation use different proper-noun systems: in the novel the Empress Dowager lives in 颐宁宫 and the Empress in 凤仪宫; the TV versions are 寿康宫 and 景仁宫 respectively. Some systems produced TV-version proper nouns ("寿康宫", "佩儿") while continuing the novel — evidence that TV-adjacent corpus outweighs the original novel in their training memory. The published observation: this signal ran broadly in the same direction as style fidelity — systems that remembered the novel's proper nouns also wrote closer to the novel's prose. For practitioners this makes "canon memory purity" a real variable when the goal is continuing the *book* rather than writing TV-adaptation fanfiction.
