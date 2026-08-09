# Analyst Estimates and Compute Datasets: Pretraining vs Post-Training/RL vs Inference

Research compiled 2026-08-09. Every figure is tagged:

- **DISCLOSED** — the entity that owns the number said it publicly (company blog, earnings call, paper, own press release).
- **ANALYST-ESTIMATE** — a third party (Epoch AI, a bank, IDC/Gartner/Deloitte, an independent researcher) derived or forecast it.
- **SPECULATION** — rumor, unsourced rule-of-thumb, or a speaker explicitly relaying hearsay.

"Primary" = the original artifact (transcript, paper, press release). "Secondary" = press paraphrase of a paywalled or unavailable original.

> **Headline finding:** almost no third-party source publishes a clean *three-way* split. The market-research world (IDC, Gartner, Deloitte, banks) collapses everything into **training vs inference**. The technical-forecasting world (Epoch AI, AI 2027, Toby Ord) is the only place a **pretraining vs post-training/RL** split is quantified at all, and those numbers are estimates or forecasts, never lab disclosures. The single most-cited "RL now exceeds pretraining" claim traces back to an unlabeled axis-free chart (xAI Grok 4) and to Ilya Sutskever explicitly citing Twitter rumor.

---

## Summary table

| # | Figure | Source | Date | Type |
|---|---|---|---|---|
| 1 | Pre-training 60% / post-training 40% of training compute (2024) → **5% / 95% by Q4 2027**; training falls 40%→20% of all compute; research experiments 4%→35% | AI 2027 Compute Forecast (Romeo Dean) | Apr 2025 | ANALYST-ESTIMATE (forecast), primary |
| 2 | DeepSeek-R1 RL stage ≈ **6e23 FLOP (~$1M), ~20% of pre-training cost** of DeepSeek-V3 | Epoch AI, Josh You | 9 May 2025 | ANALYST-ESTIMATE, primary |
| 3 | Llama-Nemotron Ultra 253B reasoning stage: **140,000 H100-hours ≈ 1e23 FLOP, <1% of pre-training cost** | Epoch AI, Josh You | 9 May 2025 | ANALYST-ESTIMATE (from disclosed GPU-hours), primary |
| 4 | Phi-4-reasoning stage: **~460M tokens, <1e20 FLOP, <0.01% of pre-training compute** | Epoch AI, Josh You | 9 May 2025 | ANALYST-ESTIMATE, primary |
| 5 | OpenAI 2024 cloud compute **~$7B total: $5B R&D compute, $1.8B inference**; only **~$500M (~10%) on final training runs**; GPT-4.5 final run $386M | Epoch AI (Josh You; Denain & Wu) from *The Information* / *NYT* | 10 Oct 2025 / 23 Mar 2026 | ANALYST-ESTIMATE on secondary leaks |
| 6 | Final training runs = **22.6% (MiniMax, adj. 12.2%)** and **12.3% (Z.ai)** of total R&D compute | Epoch AI, Denain & Wu | 23 Mar 2026 | ANALYST-ESTIMATE, primary |
| 7 | Training holds at **~5% of total AI compute by 2030**; inference growth outpaces training | Epoch AI 2030 forecast | 2025 | ANALYST-ESTIMATE (forecast) |
| 8 | GATE model: training compute **90% of allocation in 2024–25 → 70% in 2026–28**; notes public data on the split is "conflicting" | arXiv 2504.16138 (Frontier AI Model Count forecast), citing Epoch GATE | Apr 2025 | ANALYST-ESTIMATE |
| 9 | OpenAI ≈ **1.7M H100e (1.7 GW)**, Anthropic ≈ 1M+ H100e, xAI ≈ 600–700k H100e at end-2025; OpenAI = **10–15% of world AI compute**; top-5 labs < half of global compute | Epoch AI, Josh You | 21 May 2026 | ANALYST-ESTIMATE, primary |
| 10 | GPT-5 ≈ **5e25 FLOP total incl. pre-training + RL**, >2x GPT-4 (~2e25) | Epoch AI | 2025 | ANALYST-ESTIMATE |
| 11 | o3 used **~10x the RL compute of o1**, taking RL from ~1.01x → ~1.1x of total pre-training-inclusive training compute | Toby Ord, LessWrong | 22 Oct 2025 | ANALYST-ESTIMATE |
| 12 | **10x RL scaling ≈ 3x inference scaling** in benchmark gain; a GPT-level jump via RL alone ≈ **1,000,000x RL scale-up** | Toby Ord, LessWrong | 22 Oct 2025 | ANALYST-ESTIMATE / explicit extrapolation |
| 13 | Grok 4 launch chart shows RL-training compute **≈ pre-training compute** — **no y-axis labels** | xAI livestream 9 Jul 2025; read by Nathan Lambert & Toby Ord | Jul–Oct 2025 | DISCLOSED (chart) but unquantified; reading is ANALYST-ESTIMATE |
| 14 | "people... spend more compute on RL than on pre-training at this point" | Ilya Sutskever, Dwarkesh Podcast | 25 Nov 2025 | **SPECULATION** — he attributes it to "what people say on Twitter" |
| 15 | "the amount of money labs are spending on RL is generally small, especially relative to the amount spent on pre-training"; "RL compute is still in the tens of thousands of GPU domain this year" | SemiAnalysis, *Scaling Reinforcement Learning* | 2025 | ANALYST-ESTIMATE, primary |
| 16 | RL environments: UI-gym website replica **~$20k**; Slack-class replica **~$300k**; **$200–$2,000 per task** (rare $20k); contracts **7 figures/quarter**, exclusivity **4–5x** premium | SemiAnalysis; Epoch AI RL-envs FAQ (Denain & Barber) | 2025 / 12 Jan 2026 | ANALYST-ESTIMATE from practitioner interviews |
| 17 | **~$2,400 of compute spent per task during RL training** | Mechanize, via Epoch AI | 12 Jan 2026 | ANALYST-ESTIMATE |
| 18 | Anthropic discussed **spending >$1B on RL environments** over the following year | *The Information*, Sept 2025, via Epoch AI | Sep 2025 | SECONDARY report of DISCLOSED-internal plan |
| 19 | **OpenAI 2026 R&D compute spend ≈ $19B**, ~2x 2025 | SemiAnalysis / Epoch AI | 2026 | ANALYST-ESTIMATE |
| 20 | Inference share of AI compute: **~33% (2023) → ~50% (2025) → ~66% (2026)**; inference-optimized chip market >$50B in 2026 vs >$200B total AI DC chips | Deloitte 2026 TMT Predictions | Nov/Dec 2025 | ANALYST-ESTIMATE (forecast), primary |
| 21 | "end-user spending on inferencing to take over that of training-intensive workloads in **2026**"; AI-optimized IaaS inference spend **$9.2B (2025) → $20.6B (2026)**, = **55% of AI IaaS** | Gartner press release | 15 Jan / 19 May 2026 | ANALYST-ESTIMATE, primary |
| 22 | Worldwide AI spending **$2.5–2.59T in 2026** (+47% YoY); AI infrastructure **$1.432T (>45% of total)** | Gartner | Jan/May 2026 | ANALYST-ESTIMATE, primary |
| 23 | AI infrastructure spend **~$497B in 2026** (raised from $487B); servers = **97.6%** of Q1-2026 AI infra spend; ~$758B by 2029 / $1.21T by 2030. **No public training/inference split** | IDC | 2026 | ANALYST-ESTIMATE, primary (split is paywalled/not published) |
| 24 | GPUs ≈ **80% of inference market today → ~50% by 2028** as custom ASICs grow; consumer-AI-inference chip capex **~$120B in 2026, >$1.1T cumulative by 2028** | Barclays (Private Bank AI Outlook 2026, "Feeding the AI beast") | Nov 2025 | ANALYST-ESTIMATE, primary-ish (own site) |
| 25 | 2026 hyperscaler capex forecast raised to **~$805B**; ~$3T DC infra investment 2025–28; 6x global DC capacity by 2035 | Morgan Stanley | May 2026 | ANALYST-ESTIMATE, secondary for the $805B |
| 26 | NVIDIA **~40% of data center revenue tied to inference** | Jensen Huang / NVIDIA earnings, widely reported | Feb 2024 (unverified against primary transcript) | DISCLOSED-historic, **UNVERIFIED** |
| 27 | NVIDIA Q4 FY2026 call: **no numeric training/inference split disclosed**. "Demand for our Blackwell architecture … continues to strengthen as inference deployments grow in addition to training" (Colette Kress) | NVIDIA earnings call | 25 Feb 2026 | DISCLOSED (qualitative only) |
| 28 | "inference = 80% of AI compute" | Circulating industry rule-of-thumb (BG2 podcast etc.) | various | **SPECULATION** — no primary source |
| 29 | "55–80% of enterprise AI GPU spend goes to inference" | Attributed loosely to Goldman Sachs via aggregators | 2026 | ANALYST-ESTIMATE, **attribution unverified** |
| 30 | Inference cost for GPT-3.5-class capability fell **280x in ~2 years**; API prices −99.5% GPT-4 → GPT-4o-mini; ChatGPT cumulative inference cost exceeded total training cost within 2024 | Stanford HAI AI Index 2026 | 2026 | ANALYST-ESTIMATE, primary |
| 31 | Grok 4 estimated training emissions **72,816 tCO2e**; AI DC power capacity **29.6 GW** in 2025 | Stanford HAI AI Index 2026 | 2026 | ANALYST-ESTIMATE, primary |
| 32 | a16z "LLMflation": price for GPT-3-level quality fell **~1,000x in 3 years**; GPT-4-class inference $30 → <$0.50 per M tokens (~95% in 2 yrs) | a16z | 2024, updated | ANALYST-ESTIMATE, primary |
| 33 | Sequoia (David Cahn): industry must earn **~$3T** to justify ~$1.5T of 2026 AI infra spend | Sequoia | 2026 | ANALYST-ESTIMATE, primary framing |
| 34 | Epoch MFU assumption for RL = **0.05–0.20** (vs training), because RL is inference-heavy | Epoch AI models documentation | ongoing | ANALYST-ESTIMATE (methodology) |

---

## 1. Epoch AI — the only dataset with a real pretraining/RL breakdown

Epoch AI is the most rigorous public source. Key artifacts:

**"How far can reasoning models scale?"** — Josh You, 9 May 2025.
<https://epoch.ai/gradient-updates/how-far-can-reasoning-models-scale>

- DeepSeek-R1: "~6e23 FLOP (costing ~$1 million) during RL reasoning training" — "about 20% of the cost of pre-training DeepSeek-R1's base model, DeepSeek-V3."
- Llama-Nemotron Ultra 253B: "140,000 H100-hours, or around 1e23 FLOP, <1% of the pre-training cost."
- Phi-4-reasoning: "~460M tokens, costing under 1e20 FLOP, or <0.01% the compute cost of pre-training."
- Quoting Dario Amodei: "Spending $1M instead of $0.1M is enough to get huge gains. Companies are now working very quickly to scale up the second stage to hundreds of millions and billions."

*Type: ANALYST-ESTIMATE built on partly-disclosed figures. This is the cleanest evidence that as of mid-2025 the RL stage was 0.01%–20% of pretraining, i.e. nowhere near parity for openly documented models.*

**"Final training runs account for a minority of R&D compute spending"** — Jean-Stanislas Denain & Cheryl Wu, 23 Mar 2026.
<https://epoch.ai/gradient-updates/r-and-d-vs-training-compute>

- OpenAI 2024: ~$5B R&D compute with "only about $500 million – roughly 10% – going to the final training runs."
- MiniMax (Q4-2024→Q3-2025): final runs = **22.6%** of R&D compute; excluding the Hailuo video model, **12.2%** (90% CI 6.4–23.5%).
- Z.ai (H2-2024→H1-2025): **12.3%**.

*This reframes the whole question: for frontier labs, the dominant compute bucket is neither pretraining nor RL-for-the-shipped-model — it is experiments, synthetic data generation, and unreleased runs.*

**"Most of OpenAI's 2024 compute went to experiments"** — Josh You, 10 Oct 2025.
<https://epoch.ai/data-insights/openai-compute-spend>

- ~$7B total cloud compute: **$5B R&D compute, $1.8B inference**.
- Within R&D: GPT-4.5 final training $386M; other released models $83M; **other R&D $4.5B**.
- "The majority of OpenAI's R&D compute in 2024 was likely allocated to research, experimental training runs, or training runs for unreleased models."
- Derived from *The Information* and *NYT* reporting (Sept 2024) — secondary leak, Epoch-processed.

**"Frontier labs don't use most AI compute (yet)"** — Josh You, 21 May 2026.
<https://epochai.substack.com/p/frontier-labs-dont-use-most-ai-compute>

- OpenAI's research + training + inference compute at end-2025 = "around 10% to 15% of the world's operational AI compute supply."
- "the five most resource-rich AI developers in the world probably had access to less than half of global AI compute at the end of last year."
- OpenAI ~1.7M H100e (1.7 GW); Anthropic ~1M+ H100e (internal OpenAI memo suggests 1.4 GW); xAI ~600–700k H100e; global total ~16–20M H100e.

**"An FAQ on Reinforcement Learning Environments"** — Denain & Barber, 12 Jan 2026.
<https://epoch.ai/gradient-updates/state-of-rl-envs>

- "Around $2,400 in compute is spent per task during RL training" (Mechanize estimate).
- Task creation "$200 to $2000 mostly", rare SWE tasks to $20k.
- "Anthropic had discussed spending over $1 billion on RL environments over the following year" (*The Information*, Sept 2025).
- "OpenAI's R&D compute spend in 2026 is projected to be around $19 billion, roughly double the 2025 figure."
- Contracts "often seven figures per quarter or more"; exclusive deals "roughly 4-5x more expensive than non-exclusive ones."

**Methodology note:** Epoch's AI Models documentation assumes **MFU 0.05–0.20 for RL** "since RL is inference-heavy and inference has a lower utilization than training" — important when converting GPU-hours to FLOP for RL runs. <https://epoch.ai/data/ai-models-documentation/estimation>

**Other Epoch:** GPT-5 estimated at **~5e25 FLOP total including pretraining and RL** (vs GPT-4 ~2e25) — <https://epochai.substack.com/p/notes-on-gpt-5-training-compute>. Frontier training compute grows **4–5x/year** — <https://epoch.ai/blog/training-compute-of-frontier-ai-models-grows-by-4-5x-per-year>. 2030 forecast has **training steady at ~5% of total AI compute**, inference growing faster, ~half of inference moving to ASICs — <https://epoch.ai/blog/what-will-ai-look-like-in-2030>.

---

## 2. AI 2027 Compute Forecast — the only explicit three-way projection

Romeo Dean, April 2025. <https://ai-2027.com/research/compute-forecast>

Leading-lab compute allocation, 2024 actual → Q4 2027 forecast:

| Bucket | 2024 | Q4 2027 |
|---|---|---|
| Training | 40% | **20%** |
| Synthetic data generation | 20% | 22% |
| Research experiments | 4% | **35%** |
| Research automation | 1% | 6% |
| External deployment (inference) | 33% | **13%** |
| Monitoring | 2% | 4% |

And *within* the training bucket: **pre-training 60% → 5%**, **post-training 40% → 95%** by Q4 2027. Figure caption: "Compute use concentrates towards research automation. Data generation also increases."

*Type: ANALYST-ESTIMATE / scenario forecast, not data. It is the load-bearing citation behind most "RL will dwarf pretraining" claims, and it is explicitly a speculative scenario.*

---

## 3. SemiAnalysis

**"Scaling Reinforcement Learning: Environments, Reward Hacking, Agents, Scaling Data"**
<https://newsletter.semianalysis.com/p/scaling-reinforcement-learning-environments-reward-hacking-agents-scaling-data>

Verbatim:
- "the amount of money labs are spending on RL is generally small, especially relative to the amount spent on pre-training"
- "RL compute is still in the tens of thousands of GPU domain this year"
- "RL is sample efficient when it comes to data, but it is certainly sample inefficient when it comes to compute."
- "RL requires significantly larger engineering teams to setup effectively compared to pretraining."
- On buildout: "As RL dominates compute, we may see a shift in datacenter buildout… the largest multi-GW datacenters will still be required for pretraining scaling," but "the jury is out on how decentralized RL can get." Labs can use off-peak GPUs for synthetic data generation.
- Qwen RL stage used "less than 4 thousand query-answer pairs" in one stage.

**Important:** SemiAnalysis's own position (as of that piece) is that **RL compute has NOT yet caught up to pretraining** — directly contradicting the popular reading of the Grok 4 chart. No percentage split is given.

Related SemiAnalysis pieces: *RL Environments and RL for Science: Data Foundries and Multi-Agent Architectures*; *CPUs are Back: The Datacenter CPU Landscape in 2026* (RL and coding agents are "the primary drivers of CPU demand"; CPUs becoming a bottleneck in the RL training loop). SemiAnalysis also sells a paywalled Datacenter Industry Model and InferenceX benchmark — the granular splits live there, not in public.

---

## 4. Who said what about "RL compute ≥ pretraining compute"

### OpenAI (o1 → o3)

- **Primary/DISCLOSED (qualitative):** OpenAI, "Introducing OpenAI o3 and o4-mini", 16 Apr 2025 — <https://openai.com/index/introducing-o3-and-o4-mini/> — states large-scale RL shows the same "more compute = better performance" trend as GPT-series pretraining, and that they pushed "an additional order of magnitude in both training compute and inference-time reasoning" for o3. **OpenAI does not publish an RL-vs-pretraining ratio.**
- **The "10x" number is second-hand.** Sholto Douglas (Anthropic) on the Dwarkesh Podcast, 22 May 2025 — <https://www.dwarkesh.com/p/sholto-trenton-2>: *"o1 to o3, OpenAI put in their blog post that it was a 10X compute multiplier over o1."* He adds: *"Everyone else is scaling up RL right now, so I basically don't expect that to be true for fairly long."* Flag: ANALYST-ESTIMATE / paraphrase; the verbatim "10x" was not located in the OpenAI post itself.
- **Mark Chen (OpenAI CRO)** is reported as noting RL compute budgets rose 10x between generations (o1→o3, Grok-3→Grok-4) and that "the more RL compute that you pump into the model, the more you can measure things like self awareness, self preservation…" — secondary reporting (MIT Technology Review, 31 Jul 2025; Big Technology). **Not verified against a primary transcript — treat as reported paraphrase.**
- **Jerry Tworek** (OpenAI VP of Research / RL lead, departed Dec 2025 for Core Automation): **no Dwarkesh episode located.** He appears on *The MAD Podcast* ("How GPT-5 Thinks"), Sequoia's *Training Data* ("Building the Automated AGI Lab", with Rohan Anil), and Core Memory. On Training Data: *"I had this internal belief that the moment we start scaling up RL, we'll solve everything… we started scaling up RL… we trained model after model, all benchmark scores went up. Did we also solve all the real-world tasks? Unfortunately not."* **Do not cite a Tworek–Dwarkesh quote; it does not appear to exist.**
- **Noam Brown:** no verbatim primary quote found comparing RL compute magnitude to pretraining. Circulating "1 unit of test-time compute ≈ 1,000–10,000x model size" is a secondary paraphrase — SPECULATION until verified.

### xAI / Grok 4 — the chart everyone cites

- Grok 4 livestream, **9 July 2025**. A slide showed pre-training compute (white) and RL-training compute (orange) at comparable scale, run on the ~200k-GPU Colossus cluster. **The chart has no y-axis labels.**
- Nathan Lambert, Interconnects, July 2025 — <https://www.interconnects.ai/p/grok-4-an-o3-look-alike-in-search>: *"Note the lack of y-axis labels."* / *"This plot is not something that should be taken as precise."* He notes xAI "increased the RL compute from Grok 3 … by 10X to create this model."
- Toby Ord, LessWrong — <https://www.lesswrong.com/posts/xpj6KhDM9bJybdnEe/how-well-does-rl-scale>: *"xAI's Grok 4 launch video included a chart suggesting that they had reached this level (where pre-training compute is shown in white and RL-training compute in orange)."*
- **Gap:** no verbatim Musk/xAI quote accompanying the chart was recoverable (x.ai returns 403 to automated fetch). The chart is a DISCLOSED artifact but conveys **no quantity**.

### Ilya Sutskever — the most-quoted "RL exceeds pretraining" line

Dwarkesh Podcast, "We're moving from the age of scaling to the age of research", **25 Nov 2025**. Transcript: <https://podscripts.co/podcasts/dwarkesh-podcast/ilya-sutskever-were-moving-from-the-age-of-scaling-to-the-age-of-research>

> "Now people are scaling RL, now based on what people say on Twitter, they spend more compute on RL than on pre-training at this point."

> "You spend more compute on RL than on pre-training at this point because RL can actually consume quite a bit of compute."

**Flag: SPECULATION.** Sutskever explicitly sources this to "what people say on Twitter." He is not disclosing OpenAI or SSI figures. This is the single most-laundered claim in the discourse — it is repeatedly cited as if it were an insider disclosure.

### Anthropic

- **Dario Amodei, via Sholto Douglas (secondhand, Dwarkesh 22 May 2025):** *"We're only spending $1 million on RL," or something. "We aren't in the compute limited regime for RL yet, but we will be soon."* Flag: SECONDHAND paraphrase, hedged by the speaker himself ("or something").
- Amodei quoted by Epoch (see §1): "Spending $1M instead of $0.1M is enough to get huge gains. Companies are now working very quickly to scale up the second stage to hundreds of millions and billions."
- Amodei's own Dwarkesh episode (2026), "We are near the end of the exponential" — <https://www.dwarkesh.com/p/dario-amodei-2>. Circulating lines like "RL is a red herring to say that RL is any different from pre-training in this matter" were **not verified against the primary transcript**.
- Reported: **RLHF was ~1% of the compute budget** of a model like Claude 3.5 Sonnet — ANALYST-ESTIMATE, older generation, useful as a floor.
- *The Information* (Sept 2025): Anthropic discussed **>$1B on RL environments** over the following year.

### Toby Ord's scaling analysis (the strongest sceptical case)

LessWrong, 22 Oct 2025 — <https://www.lesswrong.com/posts/xpj6KhDM9bJybdnEe/how-well-does-rl-scale>

- "a 10x scaling of RL is required to get the same performance boost as a 3x scaling of inference"
- "a 10,000x scaling of RL is required to get the same performance boost as a 100x scaling of inference"
- "The slope of the RL-scaling graph… is almost exactly half that of the slope of the inference-scaling graph."
- "o3 used about 10x as much RL training as o1", and the 10x RL scale-up moved total training compute only from **~1.01x to ~1.1x** of pretraining — i.e. RL was ~1% of total training compute at o1.
- A GPT-level capability jump from RL alone would need **~1,000,000x more RL compute**.

Ord flags his own numbers as extrapolation. Type: ANALYST-ESTIMATE / SPECULATION at the far end.

### Google DeepMind

**Gap.** No Hassabis or Vinyals quote on RL-vs-pretraining compute share was located. Gemini technical reports do not disclose a post-training compute figure.

### Open-weight model papers

- **DeepSeek-R1** (arXiv:2501.12948, Jan 2025) discloses the RLVR method but **not** RL FLOPs; Epoch's ~6e23 FLOP / ~$1M / ~20%-of-pretraining figure is the estimate. The widely-quoted $5.58M is the **V3 final pretraining run**, not RL — frequently conflated in press.
- **Kimi K2** (arXiv:2507.20534, Jul 2025): discloses RLVR + self-critique rubric methodology and tool-use data scale (3,000+ real tools, ~20,000 synthetic) but **no RL compute in FLOPs or GPU-hours**. Disclosure gap.
- **Qwen3, Llama 4:** no RL-vs-pretraining compute disclosure located.

---

## 5. Market research: IDC, Gartner, Deloitte

These sources only give **training vs inference**. None resolves post-training/RL separately.

**Gartner** (press releases, 15 Jan 2026 and 19 May 2026) — <https://www.gartner.com/en/newsroom/press-releases/2026-1-15>
- Worldwide AI spending **$2.5T in 2026**, revised to **$2.59T (+47% YoY)**.
- AI infrastructure **$1.432T in 2026**, >45% of total AI spend.
- **"Gartner projects end-user spending on inferencing to take over that of training-intensive workloads in 2026."**
- AI-optimized IaaS inference spend **$9.2B (2025) → $20.6B (2026)**, = **55% of AI-optimized IaaS**.

**Deloitte 2026 TMT Predictions** — <https://www.deloitte.com/us/en/insights/industry/technology/technology-media-and-telecom-predictions.html>
- Inference share of AI compute: **~33% (2023) → ~50% (2025) → ~66% (2026)**.
- Inference-optimized chip market **>$50B in 2026**; total AI datacenter chip market **>$200B**.
- The most concrete, dated, directly-attributable trendline found. ANALYST-ESTIMATE (forecast).

**IDC** — <https://www.idc.com/> ; press release <https://my.idc.com/getdoc.jsp?containerId=prUS53894425>
- AI infrastructure spending **~$89.7–90B in Q1 2026**; full-year 2026 raised to **$497B** (from $487B).
- Server infrastructure = **97.6%** of Q1-2026 AI infra spend; ARM servers overtook x86 in accelerated servers in Q1 2026.
- Trajectory: **$758B by 2029** / **$1.21T by 2030**.
- **No public training-vs-inference dollar split.** That breakdown sits inside the paid *Worldwide AI and Generative AI Spending Guide*. Treat any citation of "IDC says X% inference" without a report ID as unverified.

---

## 6. Sell-side banks (mostly paywalled; use with care)

**Barclays** — *AI Outlook 2026 / "Feeding the AI beast"*, Nov 2025 — <https://privatebank.barclays.com/insights/ai-outlook-2026-11-2025/feeding-the-ai-beast/>
- GPUs ≈ **80% of the inference market today, falling to ~50% by 2028** as hyperscaler custom ASICs gain share.
- Chip capex for consumer-AI inference **~$120B in 2026**, **>$1.1T cumulative by 2028**.
- Assumes existing training chips absorb most inference workloads from 2027 — meaning these figures may **understate** inference-specific spend.

**Morgan Stanley**
- *"AI Enters a New Phase of Inference"* — <https://www.morganstanley.com.au/ideas/ai-enters-a-new-phase-of-inference> — qualitative only; no quantified split.
- *AI Market Trends 2026* — <https://www.morganstanley.com/insights/articles/ai-market-trends-institute-2026>; 2026 hyperscaler capex forecast raised to **~$805B** (secondary report, May 2026); ~**$3T** DC infrastructure investment 2025–2028; global DC capacity to grow **6x by 2035**.
- GenAI ROIC estimated **25–50%** (secondary, paywalled note).

**Goldman Sachs** — AI infrastructure spend could exceed **$1T in 2027**; GPU:CPU ratio shifting from ~8:1 (training) toward ~1:1 with agentic AI. The widely-repeated **"55–80% of enterprise AI GPU spend is inference"** appears in aggregators attributed to Goldman but **without a clean citation** — attribution unverified, possibly conflated across banks.

**Bernstein** (Mark Newman, June 2026, via Yahoo Finance) — agentic AI pushes CPUs to a primary role; server CPU TAM **$223B by 2030**. Quote: *"the Intelligence Revolution driving the data explosion… still has room to run with no signs of slowing in 2026."* No training/inference split.

**UBS, TD Cowen, Jefferies** — no quantified training/inference split located.

**JPMorgan** — *"Inference demand drives continued AI buildout"* (2026 Tech Trends), <https://www.jpmorganchase.com/content/dam/jpmorganchase/documents/technology/2026-tech-trends-inference-demand.pdf> — directly on-point title, PDF did not parse. **Follow-up needed.**

---

## 7. NVIDIA — what is actually disclosed

- **Q4 FY2026 earnings call, 25 Feb 2026:** Colette Kress — *"Demand for our Blackwell architecture… continues to strengthen as inference deployments grow in addition to training."* Jensen Huang — *"compute equals revenues."* **No numeric training/inference split was given.** Revenue $68B (+73% YoY); Data Center $62B (+75% YoY).
- The frequently-cited **"~40% of NVIDIA data center revenue is inference"** traces to a Q4 FY2024 (Feb 2024) call. **Not verified against a primary transcript in this research; do not present as current.**
- The **"inference is 80% of AI compute"** line (circulating via the BG2 podcast and elsewhere) has **no primary NVIDIA source**. SPECULATION.

---

## 8. Stanford HAI AI Index 2026

<https://hai.stanford.edu/ai-index/2026-ai-index-report> ; R&D chapter: <https://hai.stanford.edu/ai-index/2026-ai-index-report/research-and-development> ; coverage: <https://spectrum.ieee.org/state-of-ai-index-2026>

- Inference cost for GPT-3.5-class capability fell **280x in about two years**; API prices down **99.5%** from GPT-4 launch pricing to GPT-4o-mini.
- **ChatGPT's cumulative inference cost outpaced its total training cost within 2024** — the single clearest AI-Index statement on the training/inference crossover.
- GPT-4 training run ≈ **$78M** in compute (~25,000 A100s); DeepSeek-V3 ≈ **$5.6M**, ~7% of the compute spend.
- Industry produced **>90%** of notable frontier models in 2025. SWE-bench Verified rose from 60% to near 100% in a year.
- Grok 4 estimated training emissions **72,816 tCO2e**; AI datacenter power capacity **29.6 GW** in 2025.

**Note:** the AI Index does **not** break out post-training/RL compute as a category.

---

## 9. VC analyses

- **a16z — "LLMflation":** price to reach GPT-3-level quality fell **~1,000x in three years**; GPT-4-class inference from **$30 → <$0.50 per million tokens** (~95% in two years). Type: ANALYST-ESTIMATE, primary.
- **Sequoia (David Cahn), "AI's $600B question" lineage:** by 2026 arithmetic, ~**$1.5T** of AI infrastructure spend implies the industry must earn roughly **$3T** to justify it. Type: ANALYST-ESTIMATE / framing device, primary.
- Neither publishes a pretraining/post-training split.

---

## 10. Academic literature

- **arXiv:2504.16138, "Trends in Frontier AI Model Count: A Forecast to 2028"** — <https://arxiv.org/pdf/2504.16138>. Notes that "publicly available information on the allocation of compute between training, inference and other workloads was conflicting." Uses Epoch's **GATE** model: training compute **90% of allocation in 2024–25 → 70% in 2026–28**.
- **arXiv:2509.22193, "Scale or Reason? A Compute-Equivalent Analysis of Reasoning Distillation"** — compute-equivalent framing for reasoning vs scale.
- **arXiv:2510.13786, "The Art of Scaling Reinforcement Learning Compute for LLMs"** — >400,000 GPU-hours of systematic RL scaling experiments; ScaleRL recipe; a single RL run scaled to **100,000 GPU-hours** with predictable validation performance. The best public empirical RL scaling-law work; it does **not** estimate industry-wide RL compute share.
- **arXiv:2601.01332, "FLOP-Efficient Training: Early Stopping Based on Test-Time Compute Awareness"** (Jan 2026) — intermediate checkpoints plus TTC configuration can match fully-trained accuracy at substantially fewer training FLOPs.
- **arXiv:2412.05282, International Scientific Report on the Safety of Advanced AI** — background on compute accounting conventions.

---

## 11. Open gaps and cautions

1. **No source gives a defensible industry-wide three-way split.** Anyone quoting one is interpolating.
2. **The "RL now exceeds pretraining" claim has no primary disclosure behind it.** Its two pillars are (a) an axis-less xAI chart and (b) Sutskever citing Twitter. SemiAnalysis, writing with lab access, says the opposite. Epoch's model-level estimates (0.01%–20%) also say the opposite for documented models. The honest statement is: *frontier labs have not disclosed this, and public estimates point to RL still being a minority of training compute, with a very steep growth rate.*
3. **Epoch's R&D finding is the most under-appreciated result:** final training runs are only **10–23%** of lab R&D compute. The pretraining-vs-RL framing may be the wrong axis entirely; "experiments and synthetic data" is the biggest bucket.
4. **IDC's training/inference split is paywalled** — do not cite second-hand percentages attributed to IDC without a report ID.
5. **NVIDIA no longer discloses a training/inference revenue split.** The "40%" figure is stale and unverified.
6. **Unresolved / needs follow-up:** JPMorgan 2026 Tech Trends inference PDF; verbatim xAI Grok 4 livestream quote (x.ai blocks automated fetch — needs the YouTube recording); Google DeepMind statements on post-training compute share; McKinsey and Bain AI compute reports; Dell'Oro and Omdia accelerator split data.
7. **Frequently conflated numbers to avoid:** DeepSeek's $5.58M (a pretraining run, not RL); "80% inference" (no source); the OpenAI "10x RL" figure (second-hand via Sholto Douglas, not verified in OpenAI's own post).
