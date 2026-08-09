# Public First-Party Statements on the Share of Compute Going to RL / RLVR Post-Training

**Compiled:** 2026-08-09. **Scope:** public statements by AI lab leaders, researchers and engineers that quantify or characterize RL / RLVR post-training compute *relative to* pretraining or total training compute.

**Headline finding:** essentially **no frontier lab has ever published a hard number for RL compute as a share of pretraining compute for a frontier model.** The strongest first-party quantified statements are (a) Dario Amodei's Jan-2025 dollar figures for the RL stage, (b) Cursor's Feb-2026 Composer 1.5 statement that post-training compute exceeded base-model pretraining compute, and (c) xAI's Grok 4 "order of magnitude more compute" RL claim (relative to previous *RL* runs, not to pretraining). Everything else is directional, secondhand, or an outside estimate. Several widely-circulated "percentages" turn out to be misattributed — see §Debunked.

Claim types: **[Q]** = quantified (a number/ratio/percentage), **[D]** = directional (more/less, no number), **[F]** = forecast.

---

## Quote table

| # | Speaker | Role | Date | Venue | Claim (short) | Type | Verified? |
|---|---------|------|------|-------|---------------|------|-----------|
| 1 | Dario Amodei | CEO, Anthropic | 2025-01-29 | Essay, darioamodei.com | "the amount being spent on the second, RL stage is small for all players. Spending $1M instead of $0.1M is enough to get huge gains" | Q (absolute $, not a ratio) | ✅ primary |
| 2 | Ilya Sutskever | Co-founder, SSI (ex-OpenAI Chief Scientist) | 2025-11-25 | Dwarkesh Podcast | "based on what people say on Twitter, they spend more compute on RL than on pre-training at this point" | D (explicitly hearsay) | ✅ primary transcript |
| 3 | Dan Roberts | Research lead, OpenAI | 2025-05 (Sequoia AI Ascent) | Talk, via Sequoia "Inference" | "We have maybe the same size cake, and we just want to crush it with a giant reinforcement learning cherry" | D / F | ⚠️ verified via Sequoia's own writeup; no full primary video transcript located |
| 4 | Dan Roberts | Research lead, OpenAI | 2025 (same talk) | Talk | "What are the bottlenecks to getting RL compute to match and exceed that of pretraining?" | F | ⚠️ only found in secondary (SemiAnalysis-adjacent) reporting; **could not verify verbatim against primary** |
| 5 | Sholto Douglas | Member of technical staff, Anthropic | 2025-05-22 | Dwarkesh Podcast (ep. 2) | Accepts Dwarkesh's framing of ~$1M RL vs hundreds of millions pretraining; "everyone else is scaling up RL right now, so I basically don't expect that to be true for fairly long" | D / F | ✅ primary transcript (note: the $1M figure is **Dwarkesh's paraphrase of Dario**, not Sholto's own number) |
| 6 | xAI (Grok 4 launch) | xAI | 2025-07-09 | x.ai/news/grok-4 + livestream | "training on over an order of magnitude more compute than had been used previously" (RL vs prior RL); livestream slide: 10× RL compute vs Grok 3 Reasoning; chart with **no y-axis labels** | Q (RL-vs-RL) / D (RL-vs-pretrain) | ✅ blog primary; slide via Nathan Lambert's writeup |
| 7 | Cursor team | Cursor (Anysphere) | 2026-02-09 | cursor.com/blog/composer-1-5 | "The compute used in our post-training of Composer 1.5 even surpasses the amount used to pretrain the base model." | Q (ratio >1) | ✅ primary — the single clearest disclosure of RL > pretraining |
| 8 | Andrej Karpathy | ex-OpenAI / ex-Tesla | 2025-12 | "2025 LLM Year in Review", karpathy.bearblog.dev | "Running RLVR turned out to offer high capability/$, which gobbled up the compute that was originally intended for pretraining." | D | ✅ primary |
| 9 | Noam Brown | Research scientist, OpenAI | 2024-09-12 | X/Twitter (@polynoamial) | "We're no longer bottlenecked by pretraining. We can now scale inference compute too." | D (about *inference*, not RL share) | ✅ primary tweet |
| 10 | Google DeepMind (Gemini 2.5 report) | GDM | 2025-06/07 | Gemini 2.5 technical report | "the training compute allocated to RL has been increased, allowing deeper exploration and refinement of model behaviors" | D | ⚠️ verified via search snippet of the report; exact page not re-read (PDF too large to fetch) |
| 11 | Oriol Vinyals | VP Research / Gemini co-lead, GDM | 2025-11-18 | X/Twitter | "Post-training: Still a total greenfield. There's lots of room for algorithmic progress"; pretraining "delta between 2.5 and 3.0 is as big as we've ever seen. No walls in sight!" | D (no compute split) | ✅ primary tweet text via search index |
| 12 | DeepSeek | DeepSeek-AI | 2025-09 (Nature) / 2024-12 (V3 report) | Papers | V3: 2.66M H800-hrs pretraining, 119K context extension, ~5K SFT+RL. R1-Zero RL: ~100K H800-hrs | Q (paper disclosure, ≈4% of pretraining) | ✅ primary papers |
| 13 | Anthropic | Anthropic | 2025-12 | Stanford FMTI 2025 company report | Indicator 29 (internal compute allocation): score 0 — "This information is proprietary and not disclosed publicly" | — (explicit refusal) | ✅ primary |
| 14 | Sam Altman | CEO, OpenAI | — | — | **No statement found** quantifying RL share of compute | — | ❌ searched, nothing found |
| 15 | Jakub Pachocki / Mark Chen | OpenAI | 2025 podcasts | a16z, Unsupervised Learning, OpenAI Podcast | Discuss RL scaling qualitatively; **no compute-share number located** | D at most | ❌ no quantified claim found |
| 16 | Jared Kaplan | Co-founder, Anthropic | 2025-06-16 | YC AI Startup School | "3x to 10x gains algorithmically and in scaling up compute and in inference efficiency per year" — not an RL/pretraining split | Q (unrelated metric) | ⚠️ via transcript aggregators |

---

## Detail sections

### 1. Anthropic — Dario Amodei (the single most-cited primary number)

**Speaker:** Dario Amodei, CEO, Anthropic. **Date:** January 2025 (published 2025-01-29). **Venue:** Essay, *On DeepSeek and Export Controls*. **URL:** https://darioamodei.com/post/on-deepseek-and-export-controls

> "Importantly, because this type of RL is new, we are still very early on the scaling curve: the amount being spent on the second, RL stage is small for all players. Spending $1M instead of $0.1M is enough to get huge gains."

**Type: QUANTIFIED** — but note carefully what it quantifies. It gives *absolute dollar amounts for the RL stage* ($0.1M → $1M) and asserts the stage is "small for all players." It does **not** state a ratio to pretraining. The ratio people infer (RL ≈ 0.1–1% of a $100M–$1B pretraining run) is a reader's arithmetic, not Amodei's claim. Also note the essay is about the state of play in **late 2024 / early 2025**, i.e. the o1 / R1 generation, and is now badly out of date; it is nonetheless the source of most downstream "RL is only ~1% of compute" claims.

Same essay, adjacent context: "Producing R1 given V3 was probably very cheap." and the "crossover point" framing where several companies can temporarily produce good reasoning models.

**No later Amodei statement giving an RL/pretraining compute split was found.**

### 2. Anthropic — Sholto Douglas & Dwarkesh Patel

**Date:** 2025-05-22. **Venue:** Dwarkesh Podcast, "How Does Claude 4 Think?" **URL:** https://www.dwarkesh.com/p/sholto-trenton-2

Verbatim (host's question, which is where the viral number comes from):

> **Dwarkesh Patel:** "Why aren't you already spending more compute on this? I think Dario said in his blog post a couple months ago about the export controls thing, 'Ah, DeepSeek, whatever. We're only spending $1 million on RL,' or something. 'We aren't in the compute limited regime for RL yet, but we will be soon.' You're spending hundreds of millions on the base model. Why only order a million on the RL?"

**Skeptical note — important.** The quoted "We're only spending $1 million on RL" is **Dwarkesh paraphrasing Dario in scare quotes**, not a verbatim Amodei quote, and the phrase "hundreds of millions on the base model" is Dwarkesh's characterization. Circulating versions that attribute "we only spend $1M on RL vs hundreds of millions on pretraining" *to Anthropic* or *to Sholto Douglas* are **misattributed**. Sholto does not dispute the framing, and answers with a "when to launch the space mission" tech-tree analogy about timing large RL bets, adding (paraphrase from the same segment) that everyone is scaling RL now so the figure won't hold for long — a **FORECAST**, unquantified.

### 3. OpenAI — Dan Roberts (the "inverted cake")

**Speaker:** Dan Roberts, research lead, OpenAI. **Venue:** Sequoia AI Ascent 2025 talk (writeup dated 2025-05-09). **URL:** https://inferencebysequoia.substack.com/p/9-years-to-agi-openais-dan-roberts

> "We want to totally invert the meme here. We have maybe the same size cake, and we just want to crush it with a giant reinforcement learning cherry."

**Type: DIRECTIONAL / FORECAST.** This is the strongest OpenAI-side public signal that RL compute is intended to *exceed* pretraining compute, and it is deliberately metaphorical — "same size cake" (pretraining held roughly constant) with a "giant" RL cherry. No number.

The related line — *"What are the bottlenecks to getting RL compute to match and exceed that of pretraining?"* — is widely attributed to Roberts but I **could not verify it against a primary transcript or video**; it surfaces only in secondary commentary. Treat as unverified.

### 4. OpenAI — o1 / o3 "RL scaling" charts: are the axes labeled?

- **o1 announcement** (2024-09-12, https://openai.com/index/learning-to-reason-with-llms/) contains the twin scaling plots: "o1 AIME accuracy during **training**" vs *train-time compute (log scale)* and "during **test time**" vs *test-time compute (log scale)*. The axes are **titled but carry no numeric tick labels** — there are no FLOP or dollar values anywhere. (openai.com returns HTTP 403 to automated fetches; verified via Toby Ord's analysis, which states "note the lack of numbers on the *x*-axis," and via the LessWrong survey "How Well Does RL Scale?", which refers to "the removal of all numbers from the twin o1 scaling graphs.")
  - Toby Ord, *Inference Scaling and the Log-x Chart*: https://www.tobyord.com/writing/inference-scaling-and-the-log-x-chart
  - https://www.lesswrong.com/posts/xpj6KhDM9bJybdnEe/how-well-does-rl-scale
- **o3**: OpenAI publicly characterized o3 as roughly a **10× scale-up in training compute over o1**. This is a **[Q]** claim about RL-vs-RL between generations, **not** RL vs pretraining. Epoch AI's analysis of it: https://epoch.ai/gradient-updates/how-far-can-reasoning-models-scale (2025-05-09), which concludes: "these estimates and hints suggest that the reasoning compute scale of o1, and most likely o3 as well, are still below the scale of the largest training runs to date."
- **Noam Brown**, X, 2024-09-12: "o1 is trained with RL to 'think' before responding via a private chain of thought. The longer it thinks, the better it does on reasoning tasks. This opens up a new dimension for scaling. We're no longer bottlenecked by pretraining. We can now scale inference compute too." https://x.com/polynoamial/status/1834280425457426689 — **[D]**, and note this is about *inference* compute, not RL training share. It is frequently miscited as a claim about RL training compute.
- I found **no** statement from Sam Altman, Mark Chen, or Jakub Pachocki putting a number or ratio on RL vs pretraining compute, despite searching their 2025–2026 podcast appearances (a16z "From Vibe Coding to Vibe Researching", Unsupervised Learning ep. 84, Latent Space, Big Technology).

### 5. xAI — Grok 4

**Date:** 2025-07-09. **URL:** https://x.ai/news/grok-4 (403 to fetchers; retrieved via proxy)

> "The resulting training run saw smooth performance gains while training on over an order of magnitude more compute than had been used previously."

**Type: QUANTIFIED, but RL-vs-prior-RL.** The launch livestream slide showed RL compute for Grok 4 as ~10× Grok 3 Reasoning, with pretraining compute in white and RL compute in orange on the same bar — the visual that generated the popular claim "xAI spent as much on RL as on pretraining." Nathan Lambert's contemporaneous analysis (https://www.interconnects.ai/p/grok-4-an-o3-look-alike-in-search) notes the slide said they "increased the RL compute from Grok 3 reasoning by 10X to create this model" and warns: **"This plot is not something that should be taken as precise,"** flagging "the lack of y-axis labels." So: xAI *implied visually* RL ≈ pretraining scale; it never **stated** a ratio in text. Treat "xAI spent as much compute on RL as on pretraining" as **inferred from an unlabeled chart, not a first-party quantified claim.**

### 6. Google DeepMind

- **Gemini 2.5 technical report** (arXiv:2507.06261): "Furthermore, the training compute allocated to RL has been increased, allowing deeper exploration and refinement of model behaviors." **[D]** — no fraction given. (Verified via search index of the report; the 10 MB+ PDF exceeded fetch limits.)
- **Oriol Vinyals**, X, 2025-11-18 (https://x.com/OriolVinyalsML/status/1990854455802343680): "The secret behind Gemini 3? Simple: Improving pre-training & post-training 🤯 Pre-training: Contra the popular belief that scaling is over … the team delivered a drastic jump. The delta between 2.5 and 3.0 is as big as we've ever seen. No walls in sight! Post-training: Still a total greenfield." **[D]** — notable as a *counter*-signal: GDM's public line is that pretraining is still delivering, not that RL has eaten it.
- **Demis Hassabis:** no statement quantifying RL vs pretraining compute located.

### 7. DeepSeek (paper disclosures, not interviews)

- **DeepSeek-V3 technical report** (2024-12, arXiv:2412.19437): 2.664M H800 GPU-hours pretraining, 119K for context extension, **5K GPU-hours for post-training (SFT + RL)** — i.e. post-training ≈ **0.2%** of pretraining for V3.
- **DeepSeek-R1** (Nature, 2025-09): ~**100K H800 GPU-hours** for the R1-Zero RL stage — roughly **3.8%** of V3's pretraining compute. Epoch AI separately estimates R1's reasoning RL at ~20% of base-model pretraining cost on a FLOP basis (https://epoch.ai/gradient-updates/what-went-into-training-deepseek-r1) — the discrepancy is methodological (GPU-hours vs FLOP, and which RL runs are counted).

These are the **only clean, first-party, published RL-vs-pretraining compute numbers for any frontier-adjacent model**, and they are from an open-weights lab, for the o1-generation.

### 8. Cursor / Anysphere — the clearest "RL > pretraining" disclosure

**Date:** 2026-02-09. **URL:** https://cursor.com/blog/composer-1-5

> "The compute used in our post-training of Composer 1.5 even surpasses the amount used to pretrain the base model."

**Type: QUANTIFIED (ratio > 1).** Composer 1.5 is described as scaling RL ~20× further on the same pretrained model used for Composer 1. Cursor is not a frontier pretraining lab (it post-trains an external base model), so this is not directly comparable to OpenAI/Anthropic/GDM economics — but it is the only plain-language public statement by any lab that post-training compute exceeded pretraining compute for a shipped model.

### 9. Ilya Sutskever — the "everyone spends more on RL than pretraining" claim

**Date:** 2025-11-25. **Venue:** Dwarkesh Podcast, "We're moving from the age of scaling to the age of research." **URL:** https://www.dwarkesh.com/p/ilya-sutskever-2 (≈00:22:38)

> "We've already witnessed a transition from one type of scaling to a different type of scaling, from pre-training to RL. Now people are scaling RL. Now based on what people say on Twitter, they spend more compute on RL than on pre-training at this point, because RL can actually consume quite a bit of compute."

**Type: DIRECTIONAL, and explicitly secondhand.** This is the single most-quoted line for "RL compute now exceeds pretraining compute" — and Sutskever himself sources it to *"what people say on Twitter."* He is not at a frontier LLM lab (SSI) and is not speaking from inside knowledge of OpenAI/Anthropic/GDM budgets. Any citation of this as an insider disclosure is an overread. He also adds the countervailing point that RL yields "a relatively small amount of learning" per unit of compute because of long rollouts.

### 10. Meta, Mistral, Moonshot

- **Meta / Meta Superintelligence Labs:** no first-party statement quantifying RL vs pretraining compute found.
- **Mistral:** none found.
- **Moonshot AI (Kimi):** the $4.6M Kimi K2 Thinking training-cost figure circulated via CNBC was **disavowed as unofficial** by Moonshot researchers ("It is hard to quantify the training cost because a major part is research and experiments"). No RL/pretraining split disclosed. Kimi K2 tech report (arXiv:2507.20534) does not give an RL compute share.

---

## Debunked / unverified viral claims

1. **"Anthropic discloses 60% pre-training / 15% post-training / 15% safety / 5% infra."** ❌ **False.** These numbers appear in the Stanford CRFM Foundation Model Transparency Index 2025 as the *illustrative example* of what Indicator 29 disclosure would look like. Anthropic's actual entry scores **0**: "This information is proprietary and not disclosed publicly to protect competitive advantages and intellectual property." (https://crfm.stanford.edu/fmti/December-2025/company-reports/Anthropic_FinalReport_FMTI2025.html). Several LLM-written blog posts state the percentages as an Anthropic disclosure.
2. **"Cursor disclosed in September 2025 that Composer 1.5 post-training exceeded pretraining."** ❌ Date wrong. The Composer 1.5 post is **2026-02-09**. (Composer 1 shipped in late 2025.) The claim itself is correct; the date in circulating SEO posts is not.
3. **"Dario/Anthropic said they only spend $1M on RL vs hundreds of millions on pretraining."** ⚠️ Misattributed phrasing. Amodei wrote about "$1M instead of $0.1M" as an industry-wide statement about the RL stage being early on the curve; the "vs hundreds of millions on the base model" contrast is **Dwarkesh Patel's** framing in the Sholto Douglas interview.
4. **"Noam Brown said RL compute will exceed pretraining compute."** ❌ Not found. His September 2024 tweet says we are "no longer bottlenecked by pretraining" and can "scale inference compute" — a claim about test-time compute.
5. **"xAI said Grok 4 used as much RL compute as pretraining."** ⚠️ Not stated in text. Inferred from an **unlabeled-axis** launch slide. xAI's blog says only "over an order of magnitude more compute than had been used previously" (RL vs prior RL).
6. **"OpenAI's o1/o3 RL scaling charts show X FLOP."** ❌ The axes carry **no numbers at all**. Any FLOP figure attached to those charts is an outside estimate.

---

## What is genuinely missing (research gaps)

- No frontier lab (OpenAI, Anthropic, GDM, xAI, Meta) has published RL post-training compute as a fraction of pretraining or total compute for any frontier model, in any venue, ever, as far as this search can establish.
- The best available numbers are (a) DeepSeek's paper disclosures (~0.2%–4% of pretraining GPU-hours, o1-generation), (b) Cursor's ">100%" statement for a fine-tuned external base model, and (c) third-party estimates (Epoch AI: RL was "roughly 1–10% of pre-training" industry-wide in early 2025; GPT-5 modeled with final RL at "10 to 200% of pre-training" — an admission of near-total uncertainty).
- Every "RL now exceeds pretraining" statement traces back to either Ilya Sutskever's Twitter-sourced remark or Dan Roberts' cake metaphor. Neither is a disclosure.

## Sources

- https://darioamodei.com/post/on-deepseek-and-export-controls
- https://www.dwarkesh.com/p/sholto-trenton-2
- https://www.dwarkesh.com/p/ilya-sutskever-2
- https://inferencebysequoia.substack.com/p/9-years-to-agi-openais-dan-roberts
- https://x.ai/news/grok-4
- https://www.interconnects.ai/p/grok-4-an-o3-look-alike-in-search
- https://cursor.com/blog/composer-1-5
- https://karpathy.bearblog.dev/year-in-review-2025/
- https://x.com/polynoamial/status/1834280425457426689
- https://x.com/OriolVinyalsML/status/1990854455802343680
- https://arxiv.org/abs/2507.06261 (Gemini 2.5 technical report)
- https://arxiv.org/abs/2412.19437 (DeepSeek-V3 technical report)
- https://epoch.ai/gradient-updates/what-went-into-training-deepseek-r1
- https://epoch.ai/gradient-updates/how-far-can-reasoning-models-scale
- https://epochai.substack.com/p/notes-on-gpt-5-training-compute
- https://www.tobyord.com/writing/inference-scaling-and-the-log-x-chart
- https://www.lesswrong.com/posts/xpj6KhDM9bJybdnEe/how-well-does-rl-scale
- https://crfm.stanford.edu/fmti/December-2025/company-reports/Anthropic_FinalReport_FMTI2025.html
- https://newsletter.semianalysis.com/p/scaling-reinforcement-learning-environments-reward-hacking-agents-scaling-data
- https://openai.com/index/learning-to-reason-with-llms/ (403 to automated fetch; chart description verified via Ord and LessWrong)
