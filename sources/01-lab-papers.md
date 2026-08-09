# Frontier-lab evidence on RL / RLVR post-training compute

**Scope.** Every publicly available figure I could find that quantifies reinforcement-learning
(especially RLVR) post-training compute for LLMs, from lab papers, model cards, system cards
and blog posts.

**Provenance flags used throughout:**

| Flag | Meaning |
|---|---|
| `DISCLOSED` | The lab that trained the model states the number in a first-party artifact (paper, model card, blog). |
| `ESTIMATED-BY-SOURCE` | A named third party (Epoch AI, a different lab's paper) publishes the number as their own estimate. |
| `INFERRED-BY-ME` | I computed it from disclosed quantities. Arithmetic is shown. |
| `UNVERIFIED` | Number circulating in secondary reporting that I could not trace to a primary artifact. |
| `NOT DISCLOSED` | Confirmed negative: I checked the artifact and the number is absent. |

---

## Headline findings

1. **No closed frontier lab has ever disclosed an absolute RL post-training compute figure.**
   Not OpenAI, not Anthropic, not Google. Zero FLOP/GPU-hour mentions across the o1, o3/o4-mini
   and GPT-5 system cards, and across the Claude 3.7 / 4 / 4.5 system cards. The o1 blog's famous
   "train-time compute" x-axis is log-scaled with **no tick numbers and no units**. Everything
   public is a *relative* multiplier with a free multiplicative constant.

2. **Exactly one frontier-scale model has a first-party, line-item RL compute number divisible
   by a first-party pretraining number: DeepSeek-R1.** 0.147M H800 GPU-hours of post-training
   on top of 2.788M H800 GPU-hours for V3 = **5.3%**, and it took a peer-reviewed Nature
   supplementary to get it.

3. **RLVR moved post-training from a rounding error to a real line item, roughly 25x.**
   DeepSeek-V3's own (pre-reasoning) post-training was **0.19%** of its pretraining; Tülu 3
   405B's RLVR was **0.038%** of Llama 3.1 405B's pretraining. DeepSeek-R1's reasoning RL is
   **5.5%**; Olmo 3 32B Think's RLVR is **9.1%** of its own pretraining on final runs and
   **34.7%** once development compute is included.

4. **The cost is rollout generation, not gradient computation.** 87% of Olmo 3 32B Think's
   post-training energy is the RLVR *generator*; the trainer idles ~75% of wall-clock. Same
   pattern in Tülu 2.5 (>95% of PPO time is rollout), Olmo 3 (5–14x more inference than training
   compute), INTELLECT-2 (4.5:1 inference:training FLOPs). Any FLOP-based RL cost model that
   ignores rollout is wrong by nearly an order of magnitude.

5. **Final-run figures understate reality ~5x.** Olmo 3's accounting shows RL development
   compute is 91–93% of RL total; overall development is 82.2% of pipeline compute.

---

## Summary table

### Frontier-scale, first-party

| Model | Stage | Figure | Units | Flag | Source |
|---|---|---|---|---|---|
| DeepSeek-V3 | Pre-training | 2,664K | H800 GPU-hours ($5.328M) | DISCLOSED | [V3 report Table 1](https://arxiv.org/abs/2412.19437) |
| DeepSeek-V3 | Context extension | 119K | H800 GPU-hours ($0.238M) | DISCLOSED | V3 report Table 1 |
| DeepSeek-V3 | Post-training (pre-reasoning SFT+RLHF) | 5K | H800 GPU-hours ($0.01M) | DISCLOSED | V3 report Table 1 |
| DeepSeek-V3 | Total | 2,788K | H800 GPU-hours ($5.576M) | DISCLOSED | V3 report Table 1 |
| DeepSeek-V3 | Post-train : pretrain | 0.19% | ratio | INFERRED-BY-ME | 5K / 2,664K |
| DeepSeek-R1 | All post-training on V3 | 147K (0.147M) | H800 GPU-hours = $294K | DISCLOSED | [Nature Suppl. Table 4](https://www.nature.com/articles/s41586-025-09422-z) |
| DeepSeek-R1-Zero | RL | 101K (512 GPUs x 198 h) | H800 GPU-hours | DISCLOSED | Nature Suppl. §2.4.4 |
| DeepSeek-R1 | SFT-data generation | 5K | GPU-hours | DISCLOSED | Nature Suppl. §2.4.4 |
| DeepSeek-R1 | Final RL stage | 41K (512 GPUs x ~80 h) | H800 GPU-hours | DISCLOSED | Nature Suppl. §2.4.4 |
| DeepSeek-R1 | RL : pretrain | 5.5% (147K / 2,664K) | ratio | INFERRED-BY-ME | — |
| DeepSeek-R1-Zero | RL as % of pretrain | 3.75% | ratio | ESTIMATED-BY-SOURCE | [Meta, arXiv 2510.13786](https://arxiv.org/abs/2510.13786) |
| DeepSeek-R1 | RL reasoning training | ~6e23 FLOP (~$1M), ~20% of base pretrain **cost** | FLOP / USD | ESTIMATED-BY-SOURCE | [Epoch AI](https://epoch.ai/gradient-updates/what-went-into-training-deepseek-r1) |
| Meta Llama 3.1 | Pre-training | 39.3M (8B 1.46M / 70B 7.0M / 405B 30.84M) | H100 GPU-hours | DISCLOSED | [Llama 3.1 model card](https://github.com/meta-llama/llama-models/blob/main/models/llama3_1/MODEL_CARD.md) |
| Meta Llama 4 | Pre-training | 7.38M (Scout 5.0M, Maverick 2.38M) | H100 GPU-hours | DISCLOSED | [Llama 4 blog](https://ai.meta.com/blog/llama-4-multimodal-intelligence/) |
| Meta Llama 3 / 3.1 / 4 | Post-training | **not broken out** | — | NOT DISCLOSED | model cards say "during pre-training" |
| OpenAI o1 | RL train-time compute | **axes unlabeled — no units** | — | NOT DISCLOSED | [openai.com](https://openai.com/index/learning-to-reason-with-llms/) |
| OpenAI o3 vs o1 | RL training compute | "an additional order of magnitude" (10x) | relative only | DISCLOSED (ratio only) | [o3/o4-mini launch](https://openai.com/index/introducing-o3-and-o4-mini/) |
| OpenAI o1 / o3 / GPT-5 system cards | any | 0 FLOP, 0 GPU-hour mentions | — | NOT DISCLOSED | cdn.openai.com |
| Anthropic Claude 3.7 / 4 / 4.5 | any | 0 FLOP, 0 GPU-hour mentions | — | NOT DISCLOSED | Anthropic system cards |
| Anthropic (Amodei, industry-wide) | RL stage spend | $0.1M → $1M now; "hundreds of millions and billions" soon | USD | DISCLOSED (qualitative) | [darioamodei.com](https://darioamodei.com/post/on-deepseek-and-export-controls) |
| Google Gemini 2.5 | RL | "increased the training compute allocated to RL" | none | NOT DISCLOSED | [arXiv 2507.06261](https://arxiv.org/abs/2507.06261) |
| Google Gemini 2.5 | Pre-training hardware | multiple 8960-chip TPUv5p pods; 93.4% TPU-busy | no pod count / wall-clock | DISCLOSED (partial) | arXiv 2507.06261 |
| xAI Grok 4 vs Grok 3 | RL compute | "10x"; framed as "RL at pretraining scale" | relative, unlabeled axis | DISCLOSED (relative) | [Interconnects](https://www.interconnects.ai/p/grok-4-an-o3-look-alike-in-search) |

### Open models with real RL compute accounting

| Model | Stage | Figure | Units | Flag | Source |
|---|---|---|---|---|---|
| Olmo 3 32B (Think) | Pre-training (final run) | 1,050,287 | H100 GPU-hours | DISCLOSED | [arXiv 2605.01158](https://arxiv.org/abs/2605.01158) Table 4 |
| Olmo 3 32B Think | RLVR trainer | 27,400 | H100 GPU-hours | DISCLOSED | same, Table 4 |
| Olmo 3 32B Think | RLVR **generator** | 68,500 | H100 GPU-hours | DISCLOSED | same, Table 4 |
| Olmo 3 32B Think | All Think-specific post-training | 96,561 GPU-h / 98,464 kWh / 32,690 kg CO2 | — | DISCLOSED | same, Table 2 |
| Olmo 3 32B Instruct | All Instruct-specific post-training | 7,128 GPU-h | H100 GPU-hours | DISCLOSED | same, Table 2 |
| Olmo 3 (whole pipeline) | RL total incl. development | ~1.4M GPU-h = **17% of total compute** | ratio | DISCLOSED | same, §5.1 |
| Olmo 3 (whole pipeline) | Development share | 82.2% of total compute | ratio | DISCLOSED | same, Table 5 |
| Olmo 3 32B Think | RLVR : pretrain, final runs | 9.1% (95,900 / 1,050,287) | ratio | INFERRED-BY-ME | — |
| Olmo 3 | RL : pretrain, incl. development | 34.7% (1,412,630 / 4,074,452) | ratio | INFERRED-BY-ME | Table 5 |
| Olmo 3 32B (whole run) | Wall-clock | ~56 days on 1024 H100 = **$2.75M** at $2/GPU-h | USD | DISCLOSED | [arXiv 2512.13961](https://arxiv.org/abs/2512.13961) §2.4 |
| Olmo 3.1 Think 32B | Continued RL | 224 GPUs x 21 days = 112,896 GPU-h (~$226K) | H100 GPU-hours | DISCLOSED (durations) / INFERRED-BY-ME (product) | same |
| Tülu 3 405B | RLVR | 256 GPUs x 46 h = 11,776 | H100 GPU-hours | DISCLOSED (durations) / INFERRED-BY-ME (product) | [arXiv 2411.15124](https://arxiv.org/abs/2411.15124) |
| Tülu 3 70B | RLVR | 48 GPUs x 60 h = 2,880 | H100 GPU-hours | same | same |
| Tülu 3 8B | RLVR | 8 GPUs x 65 h = 520 | H100 GPU-hours | same | same |
| Tülu 3 405B | RLVR : Llama 3.1 405B pretrain | **0.038%** (11,776 / 30.84M) | ratio | INFERRED-BY-ME | — |
| Llama-Nemotron Ultra 253B | Reasoning RL (GRPO) | **140,000** on 72 nodes x 8 H100 | H100-hours | DISCLOSED | [arXiv 2505.00949](https://arxiv.org/abs/2505.00949) |
| Llama-Nemotron Ultra | RL as % of base pretrain | <1% | ratio | ESTIMATED-BY-SOURCE | [Epoch AI](https://epoch.ai/gradient-updates/how-far-can-reasoning-models-scale) |
| MiniMax-M1 | Full RL | 512 H800 x 3 weeks ≈ 258K GPU-h, **$534,700** | GPU-hours / USD | DISCLOSED | [arXiv 2506.13585](https://arxiv.org/abs/2506.13585) |
| Meta ScaleRL study | RL research programme | >400,000 total; 100K largest 8B run; 50K on 17Bx16 MoE | GB200 GPU-hours | DISCLOSED | [arXiv 2510.13786](https://arxiv.org/abs/2510.13786) |
| NVIDIA ProRL (Qwen-1.5B) | RL | ~16,000 | H100 GPU-hours | DISCLOSED | [HF model card](https://huggingface.co/nvidia/Nemotron-Research-Reasoning-Qwen-1.5B) |
| Phi-4-reasoning | Reasoning stage | <1e20 FLOP, <0.01% of pretrain | FLOP | ESTIMATED-BY-SOURCE | Epoch AI |
| Light-R1 | RL | 128 A100, 26 h/140 steps, 42 h/220 steps → ~3.3–5.4K A100-h | A100-hours | DISCLOSED (durations) / INFERRED-BY-ME | [arXiv 2503.10460](https://arxiv.org/abs/2503.10460) |
| Tülu 2.5 13B | PPO | 3 days on a 256-chip TPUv3 pod | TPU-days | DISCLOSED | [arXiv 2406.09279](https://arxiv.org/abs/2406.09279) |

---

## 1. DeepSeek — the only clean frontier-scale RL:pretrain ratio

### 1.1 DeepSeek-V3 technical report (arXiv 2412.19437)

Table 1, *"Training costs of DeepSeek-V3, assuming the rental price of H800 is $2 per GPU hour"*:

| Stage | H800 GPU-hours | USD |
|---|---|---|
| Pre-Training | 2664K | $5.328M |
| Context Extension | 119K | $0.238M |
| Post-Training | 5K | $0.01M |
| **Total** | **2788K** | **$5.576M** |

Abstract, verbatim: *"DeepSeek-V3 requires only 2.788M H800 GPU hours for its full training."*
Also: *"training DeepSeek-V3 on each trillion tokens requires only 180K H800 GPU hours."*
Cluster: 2,048 H800.

Flag: **DISCLOSED**, with DeepSeek's own caveat that these are the costs of the *final* run
only, excluding research, ablations and failed runs.

**Critical:** the V3 "Post-Training" line (5K GPU-hours, **0.19%** of pretraining) is V3's own
pre-reasoning SFT+RLHF. It is **not** R1's reasoning RL. This 0.19% is the best available
anchor for what post-training cost *before* RLVR, and it is the denominator that makes the R1
number interesting.

### 1.2 DeepSeek-R1, Nature (Sept 2025), doi 10.1038/s41586-025-09422-z

The single most important disclosure in this document: the only peer-reviewed, line-item RL
cost table from a frontier-scale lab.

Supplementary §2.4.4, verbatim:
> *"For the training of DeepSeek-R1-Zero, we employed 64*8 H800 GPUs, and the process required
> approximately 198 hours… during the training phase of DeepSeek-R1, we utilized the same 64*8
> H800 GPUs, completing the process in about 4 days, or roughly 80 hours. To create the SFT
> datasets, we use 5K GPU hours."*

Supplementary Table 4 (all **DISCLOSED**):

| Item | H800 GPU-hours | USD @ $2/GPU-h |
|---|---|---|
| DeepSeek-R1-Zero RL | 101K | ~$202K |
| SFT data creation | 5K | ~$10K |
| DeepSeek-R1 RL | 41K | ~$82K |
| **Total** | **147K (0.147M)** | **$294K** |

Note `64*8 = 512` GPUs, and `512 x 198 = 101,376 ≈ 101K` — which resolves the discrepancy in
secondary reporting. Several outlets (36kr, hyper.ai) print **648** GPUs; that is wrong. Both
The Register (*"64 eight-way H800 boxes totaling 512 GPUs running at full tilt for 198 hours"*)
and Meta's independent citation of "100,000 H800 GPU hours" corroborate 512.

**The ratios** (all `INFERRED-BY-ME`):
- R1 total post-training vs V3 pretraining: `147K / 2,664K` = **5.52%**
- vs V3 full training: `147K / 2,788K` = **5.27%**
- R1-Zero RL alone vs pretraining: `101K / 2,664K` = **3.8%** (matches Meta's 3.75%)
- R1 post-training vs V3's own post-training: `147K / 5K` = **29x**

The arXiv version of the R1 paper (2501.12948) **discloses nothing** — only "thousands of RL
steps." The compute table exists only in the Nature supplementary. `NOT DISCLOSED` → `DISCLOSED`
is a nine-month peer-review delta, which is itself a finding about the state of transparency.

**Framing hazard.** Secondary reporting is loose about what $294K covers. CNN/Reuters correctly
note it *"does not include the $6 million DeepSeek reported spending to build the general-purpose
LLM that R1 is based on."* The Register's headline — *"DeepSeek didn't really train its flagship
model for $294,000"* — is entirely about this framing problem. Never cite $294K as R1's training
cost without the V3 denominator attached.

- https://www.nature.com/articles/s41586-025-09422-z
- https://www.theregister.com/2025/09/19/deepseek_cost_train/
- https://muxup.com/2025q4/minipost-llm-inference-vs-training-cost-for-deepseek

### 1.3 Third-party corroboration

**Meta AI, arXiv 2510.13786**, verbatim: DeepSeek-R1-Zero used *"100,000 H800 GPU hours for RL
training – 3.75% of its pre-training compute."* Flag: **ESTIMATED-BY-SOURCE** (Meta restating
DeepSeek's numbers). The clearest verbatim "RL = X% of pretraining" sentence found anywhere,
and a rare case of one frontier lab publishing an RL:pretrain ratio for another's model.

**Epoch AI, "What went into training DeepSeek-R1?"** — RL reasoning training estimated at
**~6.1e23 FLOP**, ~**$1M** of GPU time, ~2 trillion generated tokens; concludes RL was
*"significantly less than the pretraining arithmetic cost of DeepSeek v3 itself"* and that
*"the extremely low MFU figures required to make RL cost comparable to pretraining cost are
unrealistic."* Elsewhere Epoch says *"about 20% of the cost of pre-training DeepSeek-R1's base
model."*

**Reconcile carefully.** Epoch's ~20% is a **dollar/FLOP** framing that charges token generation
at low MFU; the Nature table's 5.3% is a **GPU-hour** framing of the actual runs. Both are
legitimate measurements of different things, and the gap between them *is* the rollout-overhead
story (see §5.3). Do not present the 20% as a DeepSeek disclosure.

---

## 2. Closed frontier labs — OpenAI, Anthropic, Google

**Bottom line: no frontier lab has ever disclosed an absolute RL/RLVR post-training compute
figure (FLOPs, GPU-hours, TPU-hours, or dollars) for any production LLM.**

### 2.1 OpenAI — o1, "Learning to Reason with LLMs" (12 Sep 2024)

https://openai.com/index/learning-to-reason-with-llms/ (returns HTTP 403 to automated fetchers;
text verified via mirrors incl. https://github.com/srush/awesome-o1 and
https://www.lesswrong.com/posts/byNYzsfFmb2TpYFPW/o1-a-technical-primer)

Verbatim, **DISCLOSED but qualitative**:
- *"Our large-scale reinforcement learning algorithm teaches the model how to think productively
  using its chain of thought in a highly data-efficient training process."*
- *"We have found that the performance of o1 consistently improves with more reinforcement
  learning (train-time compute) and with more time spent thinking (test-time compute)."*
- *"The constraints on scaling this approach differ substantially from those of LLM pretraining,
  and we are continuing to investigate them."*
- Figure caption: *"o1 performance smoothly improves with both train-time and test-time compute"*

What the famous two-panel plot does and does not contain:

| Element | Status |
|---|---|
| y-axis "pass@1 accuracy" (%) | DISCLOSED, numeric ticks (~20–80%) |
| x-axis "train-time compute (log scale)" | **label only — no tick numbers, no units** |
| x-axis "test-time compute (log scale)" | **label only — no tick numbers, no units** |
| Absolute FLOPs / GPU-hours / $ | **NOT DISCLOSED** |
| Whether the two x-axes share a scale | **NOT DISCLOSED** (almost certainly not) |
| RL : pretraining ratio | **NOT DISCLOSED** |

Toby Ord (https://www.tobyord.com/writing/how-well-does-rl-scale) reads the chart as spanning
*"almost exactly two orders of magnitude of scaling (100x)"*, with *"the numbers being removed
from the x-axis."* **Any quantity read off this chart is INFERRED from pixel span, not
disclosed.**

### 2.2 OpenAI — o3 / o4-mini announcement (16 Apr 2025)

Verbatim, **DISCLOSED as a ratio only**:
> *"Throughout the development of OpenAI o3, we've observed that large-scale reinforcement
> learning exhibits the same 'more compute = better performance' trend observed in GPT-series
> pretraining. By retracing the scaling path—this time in RL—we've pushed an additional order of
> magnitude in both training compute and inference-time reasoning, yet still see clear
> performance gains, validating that the models' performance continues to improve the more
> they're allowed to think."*

→ 10x more RL training compute o1 → o3. **Base value NOT DISCLOSED.**

Epoch AI pins the primary source precisely: *"OpenAI has said that o3 is a 10× scale-up in
training compute from o1, almost certainly referring to reasoning training compute"*, citing the
o3 livestream at **18:45**, and notes *"The presenters did not verbally clarify any details
beyond what is shown in the graph"* and — critically — *"we don't actually know how OpenAI is
measuring training compute for reasoning models."*

Ord's pixel-reading of the o3 launch chart (INFERRED): o1's RL shown over ~3 OOM, o3 extending
~1 OOM further, i.e. ~4 OOM (10,000x) of RL scaling total, taking AIME-variant accuracy from
~26% to ~88%. He further reports secondhand that GPT-5 added roughly another 10x of RL compute
over o3 — again with no absolute anchor.

### 2.3 OpenAI system cards — all negative

Full-text searched; **zero** mentions of FLOP, GPU-hours, or any RL compute figure in:

| Document | FLOP | GPU-h | RL compute |
|---|---|---|---|
| [o1 System Card](https://cdn.openai.com/o1-system-card-20241205.pdf) | 0 | 0 | none |
| [o3 & o4-mini System Card](https://cdn.openai.com/pdf/2221c875-02dc-4789-800b-e7758f3722c1/o3-and-o4-mini-system-card.pdf) | 0 | 0 | none |
| [GPT-5 System Card](https://cdn.openai.com/gpt-5-system-card.pdf) | 0 | 0 | none |

The o1 card says only: *"The o1 model series is trained with large-scale reinforcement learning
to reason using chain of thought."* GPT-5's only compute-adjacent line is METR's qualitative
note about *"the scaleup of effective training compute"* — no number, no definition of
"effective."

### 2.4 Anthropic — comprehensively negative

Full-text searched; **zero** FLOP / GPU-hour / RL-compute figures in:

- [Claude 3.7 Sonnet System Card](https://assets.anthropic.com/m/785e231869ea8b3b/original/claude-3-7-sonnet-system-card.pdf)
- [Claude Opus 4 & Sonnet 4 System Card](https://www-cdn.anthropic.com/6be99a52cb68eb70eb9572b4cafad13df32ed995.pdf)
- [Claude Opus 4.5 System Card](https://assets.anthropic.com/m/64823ba7485345a7/Claude-Opus-4-5-System-Card.pdf)

Claude 3.7's RL statements are purely methodological (Constitutional AI; *"Claude was trained to
do this via reinforcement learning"*; reward-hacking discussion) with no magnitudes.

The one Anthropic page with a compute number is the extended-thinking blog
(https://www.anthropic.com/news/visible-extended-thinking): *"Using the equivalent compute of 256
independent samples, a learned scoring model, and a maximum 64k-token thinking budget, Claude 3.7
Sonnet achieved a GPQA score of 84.8%."* — **DISCLOSED, but this is parallel *test-time*
compute, not RL training compute.** Do not repurpose it.

**Correcting a common error.** Anthropic's RSP (https://www.anthropic.com/rsp) is
capability-threshold-based, **not FLOP-threshold-based**. It contains no 10^25 / 10^26 FLOP
trigger. Its only scaling number is a *"6x scaling buffer"* governing evaluation cadence in
effective-compute terms — not a disclosure of any model's compute. The 10^25 FLOP figure often
attributed to Anthropic is the **EU AI Act Art. 51 GPAI systemic-risk presumption**, a
regulatory threshold, not an Anthropic disclosure. Anthropic has never published a per-model
FLOP count.

### 2.5 Google DeepMind — Gemini

**Gemini 2.5 tech report (arXiv 2507.06261).** FLOP mentions: **0**. No TPU-hours. No RL compute
figure.

Hardware, DISCLOSED (§2.3): *"This model family is the first to be trained on TPUv5p
architecture. We employed synchronous data-parallel training to parallelise over multiple
8960-chip pods of Google's TPUv5p accelerators, distributed across multiple datacenters."*
Pod size and chip generation only — **no pod count, no wall-clock**, so no total is derivable.

Unusually detailed reliability stats (DISCLOSED, but about uptime not magnitude):
*"Overall during the run, 93.4% of the time was spent performing TPU computations"*; *"around
0.25% of steps were replayed due to suspected SDCs"*; *"Around 4.5% of the computed steps were
replays or rollbacks for model debugging interventions."*

The single RL-compute statement (§2.4 Post-training), verbatim:
> *"Furthermore, we have increased the training compute allocated to RL, allowing deeper
> exploration and refinement of model behaviors. This has been coupled with a focus on verifiable
> rewards and model-based generative rewards to provide more sophisticated and scalable feedback
> signals."*

This appears to be the **only explicit acknowledgement of verifiable rewards at scale in a
frontier lab technical report** — and it carries zero magnitude.

**Gemini 1.5 report (arXiv 2403.05530).** FLOP mentions: 0. Hardware only: *"Gemini 1.5 models
are trained on multiple 4096-chip pods of Google's TPUv4 accelerators."* Comparative claims only
("significantly less training compute"). **Gemini 2.0** shipped without a technical report
containing compute disclosure.

### 2.6 xAI Grok 4

xAI's launch livestream showed a plot captioned as increasing *RL compute from Grok 3 reasoning
by 10x*, and xAI framed Grok 4 as running RL "at pretraining scale" on the 200,000-GPU Colossus
cluster. Nate Lambert's writeup notes *"this plot is not something that should be taken as
precise"* and that it **lacks y-axis labels**.

- Flag: **DISCLOSED (relative multiplier only)**. No absolute GPU-hours, FLOPs, or dollars.
- The "RL compute ≈ pretraining compute" framing is the strongest public claim that any lab has
  pushed RL to parity with pretraining — but it is a marketing statement with no numeric backing
  and should never be cited as a measured ratio.

https://www.interconnects.ai/p/grok-4-an-o3-look-alike-in-search

---

## 3. Ai2 — the best RL compute accounting in existence

### 3.1 "The Hidden Cost of Thinking" (arXiv 2605.01158) — the single best source

Morrison, Smith & Strubell (Ai2 / UW / CMU). The only publication anywhere reporting **measured
per-stage GPU-hours for every post-training stage, with RLVR split into trainer vs generator**,
for both a reasoning and an instruct variant of the same base. Hardware: H100-80GB, Jupiter
cluster (Cirrascale, Texas), PUE 1.2, server/IT overhead 1.74x, CI 0.332 kg CO2/kWh.

**Table 4, final-run breakdown (all DISCLOSED), selected rows:**

| Stage | GPU-hours | DC kWh | CO2 (kg) |
|---|---|---|---|
| 7B pretraining (6T tok) | 234,475 | 303,950 | 100,911 |
| **32B pretraining (6T tok)** | **1,050,287** | 1,422,705 | 472,338 |
| 32B mid-training (2 x 100B) | 14,549 + 14,509 | | |
| 32B long context (50B) | 23,497 | | |
| 32B Thinking SFT (two LRs) | 9,015 + 9,055 | | |
| 32B DPO | 661 | 499 | 166 |
| **32B RLVR trainer** (~18.7B tok) | **27,400** | 12,148 | 4,033 |
| **32B RLVR generator** | **68,500** | 85,817 | 28,491 |
| 7B RLVR trainer / generator (Think) | 4,880 / 4,880 | | |
| 32B RLVR trainer / generator (Instruct) | 2,853 / 2,853 | | |
| **Total (final runs)** | **1,485,329** | 1,947,327 | 646,513 |

Table 2 rollups: 32B **Think** post-training **96,561 GPU-h / 98,464 kWh / 32,690 kg CO2**;
32B **Instruct** post-training **7,128 GPU-h / 5,659 kWh / 1,878 kg**. A 13.5x GPU-hour gap and
a 17x energy gap between reasoning and non-reasoning post-training of the same base model.

**Table 5, development vs final-run compute (DISCLOSED):**

| Stage | Total GPU-h | Final run | Dev | Dev % |
|---|---|---|---|---|
| Pretraining | 4,074,452 | 1,284,762 | 2,789,689 | 68.5% |
| Mid-train & data mix | 2,481,054 | 62,183 | 2,418,870 | 97.5% |
| SFT | 299,635 | 21,293 | 278,342 | 92.9% |
| DPO | 67,269 | 1,947 | 65,322 | 97.1% |
| **RL (trainer)** | **503,049** | 35,605 | 467,444 | 92.9% |
| **RL (generator)** | **909,581** | 79,537 | 830,044 | 91.3% |
| **Total** | **8,335,040** | 1,485,329 | 6,849,711 | **82.2%** |

**Explicit ratio statements, verbatim (DISCLOSED):**
- *"Across our full pipeline, RL compute alone accounts for ∼1.4M GPU hours, or 17% of total
  compute excluding offline data generation."*
- *"Olmo 3 32B Think's post-training consumes 17× more datacenter energy than 32B Instruct,
  driven by RL rollout generation, which accounts for 87% of Think-specific post-training
  energy."*
- *"Development costs have grown to 82.2% of total compute, up from ∼50%"*; *"Reporting only the
  cost of final training runs would understate the true environmental impact by roughly 5×."*
- *"trainer GPUs spend approximately 75% of wall-clock time idle, waiting for rollouts from the
  generator"*; generation *"taking approximately 8× longer than the corresponding training
  step."*
- Power draw by stage: pretraining 620–649 W; SFT 560–660 W; DPO 272–361 W; **RLVR generator
  ~600 W, RLVR trainer only 130–220 W** — the trainer is memory-bound and idle, so GPU-hours
  overstate its energy.
- Offline data generation reported separately: *"~4.9M MI250X GPU hours on the Frontier
  supercomputer"* (675 tCO2eq).
- Grand total (ESTIMATED-BY-SOURCE): 13.2M GPU-hours, ~12.3 GWh, **4,251 tCO2eq**, 15,887 kL
  water.

**Derived ratios (INFERRED-BY-ME):**
- 32B Think, final runs only: RLVR `95,900 / 1,050,287` = **9.1%** of pretraining.
- All-in incl. development: RL `1,412,630 / 4,074,452` = **34.7%** of pretraining.
- RLVR generator alone = `68,500 / 96,561` = **71%** of all Think-specific post-training
  GPU-hours.

### 3.2 Olmo 3 technical report (arXiv 2512.13961) §2.4 "Costs"

Ai2 deliberately reports wall-clock rather than a dollar headline, and says why, verbatim:
> *"The cost of training large models is often reported as a single dollar figure, typically by
> converting GPU-hours at market rates to dollars, such as $5.576M in H800-hours for DeepSeek V3.
> To provide a more representative view of the resources required to train Olmo 3 32B, we instead
> report the wall-clock time that elapses during training."*

- *"In total, approximately 56 days elapsed from the start of training to the evaluation of the
  Olmo 3 Think 32B checkpoint, on a cluster with 1024 H100 GPUs dedicated to Olmo 3… At a price
  of $2/H100 hour, this would cost $2.75M."*
- *"Pretraining: ∼47 days (including midtraining and long-context stages)"* — 5.5T tokens took
  ~9.5 days on 512 GPUs, then 35 days on 1024 GPUs; midtraining two parallel 512-GPU runs, ~1.5
  days; long-context ~1 day on 1024 GPUs.
- *"Post-training: ∼9 days (SFT, DPO, and RL)"* — SFT swept four LRs on 256 GPUs each in parallel
  for 36 h; DPO ~18 h per LR sweep on 64 GPUs; *"The final RL runs for the initial Olmo 3 Think
  32B spanned approximately 5 days with at least a day of training time lost due to stability
  issues. After the initial release of Olmo 3, we continued our best RL run for another 21 days
  on 224 GPUs to produce Olmo 3.1 Think 32B."*
- RL train:inference split, verbatim: *"using 8 H100 nodes for training and 20 nodes for
  inference for the 32B OlmoRL reasoner model… our learner spends 75% of the time waiting for
  data, so in terms of GPU utilization, we use approximately 5x as much for inference as for
  training."* For 7B: *"7 nodes for inference and only 2 for the learner… approximately 14x as
  much compute for inference as for training."*
- Ai2 states the framing point directly: *"While pretraining accounts for the majority of total
  GPU hours, a non-trivial share is consumed by post-training and by the repeated checkpoint
  evaluations required when transitioning between major training stages. These additional costs
  are not captured when reporting pretraining hours alone."*
- Table 49 (RL hyperparameters): 32B Think RL uses 64 learner + 160 actor GPUs = **224 GPUs**,
  750 steps, 32,768-token responses.
- Continued RL for Olmo 3.1: `224 x 21 x 24` = **112,896 H100-hours ≈ $226K**. INFERRED-BY-ME.

The tech report itself does **not** contain GPU-hour or energy totals; those arrived later in
arXiv 2605.01158. Ai2 flagged the gap on Discord (via
https://muxup.com/2025q4/minipost-olmo3-training-cost): *"~234k H100 hours to pretrain the 7B,
and ~1.05m H100 hours to pretrain the 32B… We'll include more detailed GPU hour information in a
future version of the paper, including for post-training!"*

### 3.3 Tülu 3 (arXiv 2411.15124)

The clearest pre-reasoning-era RLVR accounting. All **DISCLOSED** (these hour figures appear in
later arXiv versions; v1 from Nov 2024 lacks them).

- SFT: *"we used between 4 and 16 8xH100 nodes… The final 8B model is trained on 32 GPUs for 6
  hours and the 70B model was trained on 64 GPUs for 50 hours."* → 192 / 3,200 H100-h
  (INFERRED-BY-ME).
- DPO: *"The 8B DPO model is trained for 10 hours on 8 Nvidia H100 GPUs and the 70B DPO model is
  trained for 19 hours on 64 interconnected H100s."* → 80 / 1,216 H100-h.
- **RLVR, the key quote:** *"The final 8B reward model is trained in 9 hours on 8 H100 gpus,
  while the final 8B RL run takes 65 hours on 8 GPUs, the final 70B RL run takes 60 hours on 48
  GPUs, and the final 405B RL run takes 46 hours on 256 GPUs."*
  → 8B RM **72**, 8B RLVR **520**, 70B RLVR **2,880**, 405B RLVR **11,776** H100-hours
  (INFERRED-BY-ME).
- PPO vs DPO: *"The PPO runtime is roughly 28 hours using two nodes, whereas the DPO runtime is
  about 4 hours using a single node."*
- 405B: *"Training Tülu 3 405B demanded 32 nodes (256 GPUs) running in parallel… we deployed the
  model using vLLM with 16-way tensor parallelism, while utilizing the remaining 240 GPUs for
  training… Inference typically takes ∼550 seconds, weight transfer takes ∼25 seconds, and
  training takes ∼1,500 seconds. To reduce computational cost during the RLVR stage, we utilized
  an 8B value model."* Plus: *"We note that we ended RLVR training early due to compute
  constraints"* and *"Given the computational costs, hyperparameter tuning was limited."*
- **Ratio (INFERRED-BY-ME):** 405B RLVR `11,776 / 30.84M` (Llama 3.1 405B pretraining) =
  **0.038%**. Pre-reasoning RLVR was essentially free. This is the single best "before" number
  against DeepSeek-R1's 5.5% and Olmo 3's 9.1% "after".
- `NOT DISCLOSED`: no GPU-hour totals, no energy, no CO2 anywhere in Tülu 3.

**Tülu 2.5 (arXiv 2406.09279)**, Appendix K — TPU, not GPU, all DISCLOSED: *"We train all models
on 256 or 128-size TPUv3 pods. PPO training with a 13B reward model and 13B policy on the
UltraFeedback set takes 3 days on a 256-size pod, with the reward model training taking roughly
10 hours… DPO training on UltraFeedback… for a 13B model takes 9 hours."* And the load-bearing
observation: *"Rollout… is the most time-consuming step in PPO, taking up more than 95% of the
total training time."*

**OLMo 2 (arXiv 2501.00656)** — Table 19 is **pretraining only**: OLMo 2 7B 131 MWh / 52 tCO2eq /
202 kL; 13B 257 MWh / 101 tCO2eq / 892 kL. Clusters: Jupiter 128 nodes / 1,024 H100 @700W, PUE
1.2; Augusta 160 nodes / 1,280 H100, PUE 1.12. `NOT DISCLOSED`: zero GPU-hours and zero
post-training/RLVR compute — §5 describes multi-stage RLVR with no compute figures at all.

---

## 4. Other open models

### 4.1 NVIDIA Llama-Nemotron (arXiv 2505.00949)

The only NVIDIA RL GPU-hour disclosure, verbatim **DISCLOSED**: *"With our optimized training
infrastructure… the whole training takes approximately 140k H100 hours"* for LN-Ultra's reasoning
RL (GRPO). Infrastructure: *"The total GPU count used was 72 nodes of 8xH100"* with TP=8, CP=2,
PP=18, DP=2. Rollout: *"peak FP8 generation throughput of 32 tokens/s/GPU/prompt, a 1.8x
generation speedup against BF16."* → `140,000 / 576` ≈ 243 wall-clock hours ≈ **10 days**
(INFERRED-BY-ME).

Epoch AI independently frames this as *"140,000 H100-hours, or around 1e23 FLOP, <1% of the
pre-training cost"* — ESTIMATED-BY-SOURCE.

`NOT DISCLOSED`: GPU-hours for LN-Ultra SFT, LN-Super RL, or LN-Nano. Other Nemotron releases
(Nemotron-H 2504.03624: 6,144 H100; Nemotron-4 340B 2406.11704: 768 DGX H100 nodes, MFU
41.0–42.4%) disclose **pretraining hardware only** and nothing for post-training. Nemotron Nano
2 / 9B-v2 discloses no GPU type, count, hours, or wall-clock anywhere.

**NVIDIA ProRL / Nemotron-Research-Reasoning-Qwen-1.5B**: model card discloses **~16,000 H100
GPU-hours** (4 nodes x 8 x H100 80GB). DISCLOSED.

### 4.2 MiniMax-M1 (arXiv 2506.13585)

Verbatim: *"the complete training cycle requires 3 weeks on 512 H800 GPUs—equivalent to a rental
cost of approximately $0.53M USD"*, and *"Combining hybrid-attention and CISPO enables
MiniMax-M1's full RL training on 512 H800 GPUs to complete in only three weeks, with a rental
cost of just $534,700."*

- `512 x 21 x 24` = **258,048 H800 GPU-hours** (INFERRED-BY-ME).
- Implied rate `$534,700 / 258,048` ≈ **$2.07/GPU-hour** — consistent with DeepSeek's $2
  convention (INFERRED-BY-ME).
- **No pretraining GPU-hour figure is given**, so no ratio is computable. The paper describes
  7.5T tokens of continual pretraining on MiniMax-Text-01 with no hardware or duration metrics.

Notable: MiniMax-M1's RL is **larger in absolute GPU-hours than DeepSeek-R1's entire
post-training** (258K vs 147K), a year later.

### 4.3 Meta ScaleRL, "The Art of Scaling Reinforcement Learning Compute for LLMs" (arXiv 2510.13786)

First-party RL compute accounting for a research programme (not a shipped model), all
**DISCLOSED**:

- *"more than 400,000 GPU-hours (on Nvidia GB200 GPUs)"* total for the study.
- *"We run ScaleRL for 100k GPU hours on an 8B dense model, and 50k GPU hours on a 17Bx16 MoE
  (Scout)"* — 7,400 and 7,100 steps respectively.
- 8B-scale experiments up to **16,000 GPU-hours** each, *"6× cheaper than experimenting at our
  largest training run scale."*
- Their largest run is *"3.5× larger than ProRL."*

This is the best-documented RL compute budget published by any frontier lab, precisely because
it is framed as a science paper rather than a model release. Note the largest single RL run
(100K GPU-hours on an 8B model) is comparable to DeepSeek-R1-Zero's entire RL (101K on a 671B
MoE) — evidence that published RL runs vary wildly in efficiency.

### 4.4 Smaller open RLVR efforts with explicit accounting

| Model | Figure | Flag | Verbatim |
|---|---|---|---|
| Light-R1 (2503.10460) | 128 A100 (16x8); 26 h/140 steps, 42 h/220 steps → ~3.3–5.4K A100-h | DISCLOSED / INFERRED | *"The experiments are conducted on a cluster of 16 * 8 A100 GPUs"*; *"the online reinforcement learning takes 26 hours to complete 140 steps and 42 hours to complete 220 steps."* SFT+DPO: *"12 x H800 machines… no more than 6 hours — around $1000."* |
| AceReason-Nemotron (2505.16400) | 128 H100; ~1K–2K RL steps | DISCLOSED (GPUs) / NOT DISCLOSED (hours) | *"All experiments are conducted using 128 NVIDIA H100 GPUs."* |
| Phi-4-reasoning-plus (2504.21318) | RL on 32 H100, 90 steps, ~6K examples | DISCLOSED | *"a global batch size of 64 across 32 Nvidia H100 GPUs"*; *"the model trained for 90 steps, over only ∼6k examples."* No GPU-hours. The widely-repeated "32 H100 for ~2.5 days" SFT figure is UNVERIFIED. |
| INTELLECT-2 (2505.07291) | 2 weeks; train:inference FLOP ratio 4.5x | DISCLOSED (partial) | *"The ratio of training to inference FLOPs in both experiments averaged 4.5×"*; rollout step *"approximately 22 minutes."* No GPU count or total hours. The "1,536 GPU-hours" figure in secondary reporting is **UNVERIFIED** and implausibly small for a 32B RL run. |
| TinyZero | *"< $30"* | DISCLOSED | *"You can experience the Aha moment yourself for < $30."* Hardware/hours not stated; the "2xA100 / $6.40/hr" figures are third-party. |
| Skywork-OR1 (2505.22312) | relative only | NOT DISCLOSED | *"approximately 100 training hours are saved over 1000 training steps."* The widely-cited "2,700 steps on 32 H800" is **UNVERIFIED**. |
| Open-Reasoner-Zero (2503.24290) | relative only | NOT DISCLOSED | *"requiring only a tenth of the training steps, compared to DeepSeek-R1-Zero pipeline."* No hardware. |

---

## 5. Cross-cutting analysis

### 5.1 The RL:pretrain ratio over time

| Model | Era | RL (or post-train) : pretrain GPU-hours | Flag |
|---|---|---|---|
| Tülu 3 405B (RLVR on Llama 3.1 405B) | Nov 2024, pre-reasoning | **0.038%** | INFERRED-BY-ME |
| DeepSeek-V3 own post-training | Dec 2024, pre-reasoning | **0.19%** | INFERRED-BY-ME from disclosed Table 1 |
| Llama-Nemotron Ultra 253B | May 2025 | **<1%** | ESTIMATED-BY-SOURCE (Epoch) |
| DeepSeek-R1-Zero RL | Jan 2025 | **3.75–3.8%** | ESTIMATED-BY-SOURCE (Meta) / INFERRED-BY-ME |
| DeepSeek-R1 full post-training | Jan 2025 | **5.5%** | INFERRED-BY-ME |
| Olmo 3 32B Think, final runs | Nov 2025 | **9.1%** | INFERRED-BY-ME |
| Olmo 3, incl. development compute | Nov 2025 | **34.7%** | INFERRED-BY-ME |
| DeepSeek-R1 (dollar/FLOP framing) | Jan 2025 | **~20%** | ESTIMATED-BY-SOURCE (Epoch) |
| Grok 4 (claimed) | Jul 2025 | **~100%** ("pretraining scale") | DISCLOSED, unquantified marketing claim |

Two orders of magnitude of movement in about a year. But note the frontier end of this table is
built entirely from open models plus one Chinese lab plus marketing claims — **the frontier labs
contribute no data points at all.**

### 5.2 Epoch AI's growth-rate claim

From "How far can reasoning models scale?" (**ESTIMATED-BY-SOURCE** throughout):
reasoning-training compute has grown *~10x every few months* against ~4x/year for total training
compute, so it *"will reach the frontier of total training compute before long, perhaps within a
year."* The same article gives the RL compute of three contemporaneous models spanning **~4
orders of magnitude** (DeepSeek-R1 ~6e23 FLOP, Llama-Nemotron Ultra ~1e23, Phi-4-reasoning
<1e20) — which is exactly why the frontier labs' silence is load-bearing: there is no defensible
way to pick a number for o1/o3/GPT-5/Claude/Gemini by analogy.

https://epoch.ai/gradient-updates/how-far-can-reasoning-models-scale

### 5.3 Rollout generation dominates — the recurring structural finding

| Source | Evidence | Flag |
|---|---|---|
| Ai2 Olmo 3 accounting | RLVR generator = 68,500 of 96,561 GPU-h (71%); 87% of Think post-training *energy* | DISCLOSED |
| Ai2 Olmo 3 tech report | *"our learner spends 75% of the time waiting for data… approximately 5x as much for inference as for training"* (32B); 14x for 7B | DISCLOSED |
| Ai2 Tülu 2.5 | *"Rollout… taking up more than 95% of the total training time"* | DISCLOSED |
| Ai2 Tülu 3 405B | inference ~550 s vs training ~1,500 s per RLVR iteration, on 16 vs 240 GPUs | DISCLOSED |
| Prime Intellect INTELLECT-2 | *"ratio of training to inference FLOPs… averaged 4.5×"* | DISCLOSED |
| Epoch AI on DeepSeek-R1 | ~2 trillion generated tokens dominating the RL bill | ESTIMATED-BY-SOURCE |

Consequence for any cost model: **GPU-hours and FLOPs diverge sharply during RL.** Ai2 measured
RLVR *trainer* GPUs drawing only **130–220 W** against ~650 W in pretraining, because they sit
idle waiting for rollouts. A FLOP-denominated RL cost estimate will understate dollars and
energy; a GPU-hour-denominated one will overstate energy. This is also the most likely
explanation for the gap between Epoch's ~20% and the Nature table's 5.3% for DeepSeek-R1.

### 5.4 Development compute vs final-run compute

Every headline number in this document except Ai2's is a **final-run** number. Ai2's Table 5 is
the only measurement of the multiplier: development is **82.2%** of total pipeline compute, and
**91–93%** of RL compute specifically. Ai2 states it plainly: *"Reporting only the cost of final
training runs would understate the true environmental impact by roughly 5×."* DeepSeek's V3
report carries the matching caveat that its costs *"exclude research, ablations and failed
runs."* Any comparison of DeepSeek's $294K against a lab's rumoured all-in RL budget is
comparing a final run to a programme.

---

## 6. Confirmed negatives (the absence is itself the finding)

| Source | RL compute disclosed? |
|---|---|
| OpenAI o1 blog | Unlabeled axes; qualitative text only |
| OpenAI o1 / o3-o4-mini / GPT-5 system cards | **None** — 0 FLOP, 0 GPU-hour mentions |
| Anthropic Claude 3.7 / 4 / 4.5 system cards | **None** — 0 FLOP, 0 GPU-hour mentions |
| Google Gemini 1.5 / 2.5 tech reports | **None** — 0 FLOP; hardware topology only |
| DeepSeek-R1 arXiv version (2501.12948) | **None** — "thousands of RL steps"; numbers only appear in the Nature SI |
| QwQ-32B blog | **None** — no GPUs, hours, steps, or cost |
| Qwen2.5 tech report (2412.15115) | **None** — no hardware section at all |
| Qwen2.5-Math (2409.12122) | **None** — RL hyperparameters only |
| Qwen3 tech report (2505.09388) | **No absolutes.** Only *"requiring only 1/10 of the GPU hours compared to the four-stage training method"* and "170 RL training steps" |
| Kimi k1.5 (2501.12599) §2.6 RL Infrastructure | **None** — zero GPU/node/hour numbers; only *"less than one minute from training to inference phase and about ten seconds conversely"* |
| Kimi K2 (2507.20534) | **No totals.** Discloses H800 cluster, *"any number of nodes that is a multiple of 32"*, 256-GPU model-parallel group, *"over 10,000 concurrent sandbox instances"*, *"full parameter update… in less than 30 seconds"* |
| Kimi K2 Thinking | **None** |
| Llama 3 paper (2407.21783) | **No post-training compute.** Pretraining: 16K H100s, MFU 38–43%, *"During a 54-day snapshot period"*; no GPU-hours table in the paper. Post-training given structurally only (six rounds, 8.5K–9K SFT steps, K=10–30 rejection samples). Cost-driven design note: *"we found that DPO required less compute for large-scale models and performed better"* than PPO |
| Llama 3.1 / Llama 4 model cards | Pretraining GPU-hours only, explicitly captioned *"during pre-training"*; post-training not broken out |
| Mistral Magistral (2506.10910) | **None** — no GPU counts, nodes, hours, or cost; infra section architectural only |
| ByteDance DAPO (2503.14476) | **None** — no hardware; batch/step counts only |
| ByteDance VAPO (2504.05118) | **None** — only *"within a mere 5,000 steps"* |
| ByteDance Seed-Thinking-v1.5 (2504.13914) | **None** — only *"Seed-Thinking-Verifier does consume a significant amount of GPU resources"* |
| OLMo 2 (2501.00656) | Pretraining energy/CO2 only; **zero** GPU-hours and zero post-training compute |
| NVIDIA Nemotron-H, Nemotron-4 340B, Nano 2, Super/Nano cards | Pretraining hardware only; **no** post-training compute |

**Practical consequence.** Any claim about frontier RL compute as a fraction of pretraining
compute is an extrapolation from DeepSeek, Ai2, NVIDIA, MiniMax and one Meta science paper. It
must never be stated as if a frontier lab disclosed it.

---

## 7. Open items / things to verify before publication

1. **Nature Supplementary Table 4** — I sourced the exact row values through a research sweep and
   secondary confirmation; nature.com sits behind an IdP redirect that automated fetchers cannot
   follow. Pull the SI PDF manually and confirm the 101K / 5K / 41K / 147K split and the `64*8`
   GPU count before citing.
2. **arXiv 2605.01158** — verify version and that Tables 2/4/5 match the numbers transcribed
   here; it is the load-bearing source for §3.1 and for the 17% and 82.2% headline ratios.
3. **Tülu 3 hour figures** appear in later arXiv versions than v1. Cite a specific version.
4. **INTELLECT-2 and Skywork-OR1** figures marked UNVERIFIED should be resolved from the primary
   PDFs or dropped.
5. **Llama 3.1 405B pretraining = 30.84M H100-hours** is the denominator for the Tülu 3 0.038%
   ratio; confirm from the Llama 3.1 model card table directly.
