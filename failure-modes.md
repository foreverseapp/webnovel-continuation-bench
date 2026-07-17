# A Taxonomy of Long-Run Continuation Failures

Across 360 rounds of novel continuation (nine models × two books × 20 consecutive rounds), **every long-run failure observed fits one of three patterns**: the restart loop, the mid-run freeze, and the ending rewind. This document defines each pattern, gives detection criteria a replicator can apply mechanically, records the observed cases, and lists the mitigations that worked.

All three patterns are **cumulative**: invisible in a one-shot demo, unmistakable after enough consecutive rounds. This is why one-shot creative-writing benchmarks never see them — the loop needs rounds to build up. It is also why the taxonomy is arguably more durable than any ranking table: model versions reshuffle placements, but these are structural failure shapes of autoregressive continuation under self-fed context.

Source write-ups: [Three Ways LLMs Fail at Long Fiction](https://foreverse.app/blog/three-ways-llms-fail-long-fiction) (en), with corroborating detail in the [fantasy arena](https://foreverse.app/blog/which-model-clones-your-novel-style), the [palace arena](https://foreverse.app/zh/blog/nine-llms-continue-zhenhuan) (zh) and the [style-drift study](https://foreverse.app/zh/blog/ai-continuation-style-drift) (zh).

---

## Pattern 1: The restart loop

**Definition.** The model ignores everything generated so far and restarts from the original text's ending — every single round. Each individual round can look perfectly fluent; the failure only becomes visible when rounds are read in sequence.

**Detection criteria.**

- Story time never advances past the anchor scene across rounds; round *N*'s opening re-describes the same instant as round 1's.
- High cross-round semantic overlap concentrated at the *anchor point* (as opposed to overlap with the model's own recent output — that is Pattern 2).
- Reads as paraphrase variants: the same event in *N* different phrasings.

**Observed case.** Gemini 3.1 Pro, fantasy run: 20 out of 20 rounds restarted. Every round rewrote the same opening instant ("the two dive into the blood array, ripples spread across the cocoon of light") — twenty phrasings of a story that never takes its second step. Both blind reviewers independently flagged it as verbatim-level repetition, and it was disqualified in the fantasy ranking.

**Root cause in this instance — and why the pattern is not purely a model defect.** The continuation context labels which passages are original prose and which are earlier AI continuations. The explanation line said AI passages were "for plot continuity reference". Gemini read "reference" as "not canon" and skipped all AI passages every round, restarting from where the *original* text ends. A three-arm ablation pinned it:

| Arm | Restart rate |
| --- | --- |
| Old wording ("for plot continuity reference") | 20/20 rounds |
| Labels kept, explanation deleted entirely | ≈6 of 8 rounds — an unexplained label defaults, for this model, to "probably not canon" |
| Rewording: AI passages are canonical events that already happened; continue from the very last paragraph; only style anchors to original prose | 0/20 rounds; 0 regressions across 28 rounds spanning both books |

**Mitigations.** (1) State canonicity and style anchoring as two separate explicit statements; never describe prior continuations as "reference". (2) Design label wording for the model most likely to misread it. (3) Do not omit the explanation — no explanation is only marginally better than a bad one. After the rewording fix, the same model placed normal mid-table (range 4–6) in the palace arena.

---

## Pattern 2: The mid-run freeze

**Definition.** The model advances normally for a stretch, then locks onto its own recent output and repeats it — verbatim in the severe form, as whole-passage self-copying in the mild form. Distinguished from Pattern 1 by *what* is being repeated: the model's own recent generations, not the anchor.

**Detection criteria.**

- Verbatim (or near-verbatim) repetition of passages from the model's own recent rounds, appearing mid-chain after a period of normal advancement.
- Story-clock stall: in-story time stops advancing (scene, day, or event clock frozen across many consecutive rounds).
- In the observed first-person case, it co-occurred with perspective decay (measurable as first-person density drift).

**Observed cases.**

- **Grok 4.5, both genres — the severe form.** Fantasy run: one mid-run stretch repeats the same two paragraphs three times, word for word, then partially recovers. Palace run: harder freeze — both blind reviewers independently wrote "plot rewind" in their notes, and across twenty rounds the story clock never left the afternoon of the inciting incident. Both reviewers ranked it last (9th). An accompanying perspective datum: the palace original uses 我 ("I") ≈9 times per 1,000 characters; Grok's output ≈5 — large stretches drifted into third-person omniscient, breaking the book's first-person-limited discipline.
- **Kimi K2.6, milder version:** copied whole passages from its own earlier rounds without a full story-clock freeze.

**Mechanism.** The classic autoregressive fixed point: as the context fills with the model's own text, imitating itself becomes easier than advancing the story. Under this benchmark's protocol (16k window, head-truncation of the original), the model's own output progressively dominates the context, which is exactly the condition that breeds the loop.

**Mitigations.** The published mitigation is user-side: switch models mid-book, or regenerate the affected segment, once the loop starts — the failure is cumulative, and resetting the context contents breaks the fixed point before it locks in.

---

## Pattern 3: The ending rewind

**Definition.** The model runs normally — often excellently — for most of the chain, then in the final rounds rewinds the entire plot back to the anchor point and replays the beginning, possibly reusing lines from its own early rounds. The strangest of the three: texture stays perfect while the story folds back on itself.

**Detection criteria.**

- Late-chain (final rounds) plot regression to the anchor scene after sustained normal advancement — the timing distinguishes it from Pattern 1, which restarts from round 1.
- Reuse of the model's own early-round lines in late rounds.
- Style metrics stay clean throughout; nothing in surface statistics signals the failure.

**Observed case.** GPT-5.6 Terra, fantasy run. Its early and middle windows were, by both blind reviewers' judgment, the closest thing to the original author anyone produced — down to micro-habits like tilde-marked onomatopoeia and the author's trademark comma rhythm. Then in rounds 18 through 20 it rewound the plot to the anchor point and replayed chapter one, reusing lines from its own round-2 output. On the palace novel, the same model never rewound — it took a zero-incident, top-tier run (range 1–3).

**Why this case matters.** It hit the best prose mimic in the field, which is the cleanest published evidence that **surface mimicry and long-range plot coherence are separate capabilities**: a model can hold an author's voice flawlessly while losing track of where the story is. Any evaluation that scores only style (or only short windows) will rank a rewinding model at the top.

**Mitigations.** Same user-side toolkit as Pattern 2 (the failure is cumulative and late-onset, so mid-book model switching or segment regeneration resets it). For evaluators: score plot advancement across the *whole* chain, not a sampled window — this pattern is invisible unless the final rounds are read.

---

## Determinism and genre-dependence

Per the published data: failures were **mostly consistent per model per genre**. Grok 4.5 hit repetition loops in both books; GPT-5.6 Terra's rewind appeared in the fantasy run but not the palace run; Gemini's restart loop was fully explained by one ambiguous prompt sentence and disappeared after rewording (zero regressions in 28 rounds across two books).

## Using the taxonomy as a shopping checklist

The three patterns make a better pre-commitment checklist than any single leaderboard placement, because they are what actually ruins a long reading session. Before locking a model in for a whole book: run it for enough consecutive rounds on *your* book and check for anchor-restarts (Pattern 1), story-clock stalls with self-repetition (Pattern 2), and late-round plot regression (Pattern 3). And prefer tooling that can switch models mid-book — all three failures build up over rounds, and switching (or regenerating a segment) resets the loop before it locks in.
