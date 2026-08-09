# RL Environment & RLVR Data/Infrastructure Vendor Market

*Compiled 2026-08-09. Evidence sweep on the vendor side of RLVR — i.e. revealed-preference spend by frontier labs on environments, verifiers, and expert human data.*

## CRITICAL CATEGORY WARNING

**Vendor revenue in this document is DATA / ENVIRONMENT spend. It is NOT compute spend.**
The two must never be summed or compared without saying which is which:

- **Data & environment spend** = money paid to Mercor, Surge, Scale, Handshake, Mechanize, Prime Intellect, Turing, etc. for human expert labor, task authoring, verifiers, and executable environments. This is the subject of this file.
- **Compute spend** = GPU/accelerator cost of actually running RL rollouts and gradient updates. OpenAI's reported ~$19B 2026 R&D compute is compute, not data. Mechanize's ~$2,400-of-compute-per-task figure is compute-per-environment-task, and is the *bridge* between the two categories — it is the only figure here that crosses the line, and it is explicitly a compute figure.

Also note a second accounting trap: **Mercor and Handshake report GROSS revenue** (total customer spend before contractor payouts). Net revenue is roughly 30–40% of gross. Comparing Mercor's $2B gross to Scale's ~$1B (net-style) revenue overstates Mercor by ~2.5–3x.

Confidence tags used below: **[D] DISCLOSED** (company/primary statement) · **[P] REPORTED-BY-PRESS** (journalism, sourced) · **[E] ESTIMATED** (analyst/third-party modeling).

---

## Summary Table

### Buyer-side: disclosed/reported lab spend on RL environments & expert data

| Buyer | Figure | Date | Tag | Source |
|---|---|---|---|---|
| Anthropic | ">$1 billion on RL environments over the next year" (internal discussion) | Sep 2025 | **[P]** The Information, via TechCrunch | [TechCrunch](https://techcrunch.com/2025/09/21/silicon-valley-bets-big-on-environments-to-train-ai-agents/) |
| Anthropic | Works with "more than a dozen" RL-environment companies; often first customer, buys exclusivity | Sep 2025 | **[P]** | [Epoch AI](https://epoch.ai/gradient-updates/state-of-rl-envs) |
| Google (Scale AI spend) | ~$150M of spend with Scale in 2024 (largest Scale customer), exited after Meta deal | 2024/2025 | **[P]** | [herohunt roundup](https://www.herohunt.ai/blog/the-ultimate-ai-data-labeling-industry-overview/) |
| Meta → Scale AI | $14.3B for 49% non-voting stake, $29B valuation | Jun 2025 | **[D]** deal announced | [Forbes](https://www.forbes.com/sites/janakirammsv/2025/06/23/meta-invests-14-billion-in-scale-ai-to-strengthen-model-training/) |
| Google → Mechanize | Talks for >$1.5B licensing + team deal | 2026 | **[P]** | [TFN](https://techfundingnews.com/google-mechanize-1-5b-ai-deal/) |
| OpenAI | ~91% of Mercor H1-2026 revenue came from foundation-model cos, "outsized portion" from OpenAI | H1 2026 | **[P]** | [Sacra](https://sacra.com/c/mercor/) |
| Typical lab↔vendor env contract | "six to seven figures per quarter"; specific $300k–$500k example | 2025 | **[E]/[P]** | [Epoch AI](https://epoch.ai/gradient-updates/state-of-rl-envs) |

### Vendor-side: revenue, valuation, funding (DATA/ENV spend proxy)

| Vendor | Revenue | Valuation / funding | Date | Tag | Source |
|---|---|---|---|---|---|
| **Mercor** | $2B annualized **gross** (up from $760M end-2025; $1B in Feb 2026) | Talks at $20B (raised $350M @ $10B Oct 2025) | Jun–Jul 2026 | **[P]** | [Forbes](https://www.forbes.com/sites/richardnieva/2026/07/09/mercor-fundraise/), [Sacra](https://sacra.com/c/mercor/) |
| **Surge AI** | ~$1.2B (2024) → ~$1.4B ARR (2025) | Talks: ~$1B raise at ≥$25B; bootstrapped to $1.2B with zero VC | 2025–2026 | **[P]/[E]** | [Bloomberg](https://www.bloomberg.com/news/articles/2025-07-30/scale-rival-surge-ai-in-talks-for-funding-at-25-billion-value), [Latka](https://getlatka.com/companies/surgehq.ai) |
| **Scale AI** | $870M (2024) → just under $1B (2025); >$1B guided 2026 | $29B (Meta deal) | 2024–2026 | **[D]** co. statements to Forbes | [Forbes](https://www.forbes.com/sites/richardnieva/2026/05/14/scale-meta-deal/) |
| **Handshake AI** | $1.1B annualized **gross** (~$450M net); ~$950M of it data labeling | $3.5B (2022 round) | Apr 2026 | **[E]** Sacra | [Sacra](https://sacra.com/research/handshake-indeed-for-data-labelers/) |
| **Prime Intellect** | >$100M annualized | $130M Series A/B at $1B | Jul 2026 | **[P]** | [TechCrunch](https://techcrunch.com/2026/07/08/prime-intellect-raises-130m-series-a-to-help-enterprises-build-their-own-ai-agents/) |
| **Turing** | $167M ARR (Q3-24 pricing basis) → ~$300M ARR, profitable | $2.2B, $111M Series E, $225M total | Mar 2025 → 2026 | **[D]** | [Turing](https://www.turing.com/blog/turing-raises-111m-to-accelerate-the-future-of-agi), [Sacra](https://sacra.com/c/turing/) |
| **Mechanize** | not disclosed | $9.1M raised; ~$500M post-money reported | Apr 2025 / Apr 2026 | **[D]** raise, **[P]** valuation | [Mechanize](https://www.mechanize.work/mechanize-raises-9-1m/) |
| **Snorkel AI** | $148M ARR (2025), up from $36.8M (2024) | $1.3B; $100M Series D; $235.3M total | May 2025 | **[P]/[E]** | [Forbes](https://www.forbes.com/sites/rashishrivastava/2025/05/29/snorkel-ai-raises-100-million-to-build-better-evaluators-for-ai-models/), [Latka](https://getlatka.com/companies/snorkel-ai) |
| **Invisible Technologies** | $134M revenue (2024) | n/d | 2024 | **[E]** Sacra | [Sacra](https://sacra.com/c/invisible/) |
| **Toloka** | not disclosed | $72M round led by Bezos Expeditions | May 2025 | **[D]** | [SiliconANGLE](https://siliconangle.com/2025/05/07/ai-data-provider-toloka-raises-72m-funding/) |
| **Labelbox** | no reliable public 2026 revenue found | n/d | — | — | — |

**Rough aggregate of the disclosed/reported vendor top line (2026 run-rates, gross where noted): Mercor $2B(g) + Surge ~$1.4B + Handshake $1.1B(g) + Scale ~$1B + Turing ~$0.3B + Snorkel ~$0.15B + Prime Intellect ~$0.1B ≈ $6.0B gross annualized.** On a net (post-contractor-payout) basis this is closer to **$3–3.5B**. **[E] — this aggregate is my own arithmetic over heterogeneous, differently-defined figures and should be treated as an order-of-magnitude only.** It is data/environment spend and excludes all compute.

### Environment/task unit pricing

| Item | Price | Tag | Source |
|---|---|---|---|
| "UI gym" website replica | ~$20,000 each | **[E]** | [Epoch AI](https://epoch.ai/gradient-updates/state-of-rl-envs), [SemiAnalysis](https://newsletter.semianalysis.com/p/rl-environments-and-rl-for-science) |
| Complex product replica (e.g. Slack clone) | up to $300,000 | **[E]** | Epoch AI |
| Individual RL task | $200–$2,000 typical; up to $20,000 rare (specialized SWE) | **[E]** | Epoch AI |
| Exclusivity premium | ~4–5x non-exclusive price | **[E]** | Epoch AI |
| Expert hour (frontier RLHF/reasoning/env work) | $85 to $200+ per expert hour | **[E]** | [herohunt](https://www.herohunt.ai/blog/top-10-data-annotators-for-ai-labs-2026-benchmark/) |
| RL-env engineer salary (Mechanize) | $500,000 | **[P]** TechCrunch | [TechCrunch](https://techcrunch.com/2025/09/21/silicon-valley-bets-big-on-environments-to-train-ai-agents/) |
| **Compute** spent per task during RL training | ~$2,400 | **[E]** Mechanize estimate — *this is compute, not data* | Epoch AI |

---

## Detail Sections

### 1. Anthropic — the anchor buyer-side number

The single most load-bearing figure in this whole market:

> "leaders at Anthropic have discussed spending more than $1 billion on RL environments over the next year"
> — The Information, relayed by TechCrunch, 2025-09-21. **[P] REPORTED-BY-PRESS.** Note the hedge: *discussed*, not committed or spent.
> https://techcrunch.com/2025/09/21/silicon-valley-bets-big-on-environments-to-train-ai-agents/

Epoch AI adds that Anthropic "has been an aggressive buyer... often the first customer of dozens of new companies, providing exclusive contracts," and works with "more than a dozen RL environment companies as contractors" **[P]**. Given the 4–5x exclusivity premium **[E]**, Anthropic's exclusivity strategy mechanically inflates its own per-environment cost relative to peers.

### 2. Mechanize — the high-end boutique

- Founded Apr 2025 by Tamay Besiroglu, Matthew Barnett, Ege Erdil (ex-Epoch AI). **[D]**
- Raised **$9.1M** seed; investors incl. Nat Friedman, Daniel Gross, Patrick Collison, Dwarkesh Patel, Adam D'Angelo. **[D]** https://www.mechanize.work/mechanize-raises-9-1m/
- Reported **~$500M post-money** valuation (Apr 2026). **[P]** https://techfundingnews.com/google-mechanize-1-5b-ai-deal/
- **Google in talks for a >$1.5B licensing-plus-team deal** rather than an acquisition. **[P]** Same source. If it closes, this is the largest single revealed price on RL-environment capability to date — ~165x the capital raised.
- Named customer: **Anthropic** (self-claimed; both parties declined to comment). **[P]** TechCrunch.
- Strategy quote: pays engineers **$500,000** to build environments, "far higher than an hourly contractor could earn working at Scale AI or Surge." **[P]** TechCrunch.
- Mechanize's own blog argues the economics: [Cheap RL tasks will waste compute](https://www.mechanize.work/blog/cheap-rl-tasks-will-waste-compute/) — the ~$2,400 compute-per-task estimate is the justification for expensive environments. **This is a compute figure being used to justify data spend; keep the ledger separate.**

### 3. Prime Intellect — open Environments Hub

- **$130M** round at **$1B** valuation, Jul 2026, led by NVentures (Nvidia) with Intel Capital and Dell Technologies Capital. **[P]** https://techcrunch.com/2026/07/08/prime-intellect-raises-130m-series-a-to-help-enterprises-build-their-own-ai-agents/
- **Annualized revenue topped $100M** ahead of the round. **[P]** SiliconANGLE / TechCrunch. Caveat: Prime Intellect also sells **compute** (GPU marketplace), so its revenue is a *mix* of compute and environment/platform spend and is not a clean data-spend proxy.
- Environments Hub launched Aug 2025; **100+ environments within one week** **[D]** ([@PrimeIntellect](https://x.com/PrimeIntellect/status/1964270515541201374)); **2,500+ open-source RL environments** as of 2026 **[D]** company marketing. https://www.primeintellect.ai/blog/environments
- Thesis quote, Will Brown (Prime Intellect): "RL environments are going to be too large for any one company to dominate." **[D]**
- Earlier round: $15M "to Build The Open Superintelligence Stack." **[D]**

### 4. Surge AI

- **~$1.2B revenue in 2024**, bootstrapped with no VC; ~**$1.4B ARR 2025** **[E]** Latka. Sacra/SemiAnalysis put it "closer to $1B ARR" — **figures conflict; treat $1.0–1.4B as the band.**
- Bloomberg 2025-07-30: "in talks to raise about $1 billion in its first round of funding at a valuation of at least $25 billion." **[P]** https://www.bloomberg.com/news/articles/2025-07-30/scale-rival-surge-ai-in-talks-for-funding-at-25-billion-value
- **No confirmation found that this round closed** as of Aug 2026. Secondary-market marks of ~$20B circulate **[E]**.
- Business: RLHF, RL environments, language annotation. Customers named in press: OpenAI, Microsoft, Meta, Anthropic **[P]**.

### 5. Scale AI — the disrupted incumbent

- **Meta paid $14.3B for a 49% non-voting stake at a $29B valuation, June 2025 [D]**; Alexandr Wang left to run Meta superintelligence, Jason Droege interim then CEO.
- Consequence: "multiple AI labs mostly stopped contracting Scale" to deny Meta access **[P]** SemiAnalysis. Google (~$150M 2024 spend), OpenAI, xAI wound down **[P]**.
- Revenue: **$870M (2024)** → **just under $1B (2025)** → **>$1B guided (2026)** **[D]** company to Forbes. *Note conflicting circulating claims that 2025 would hit ~$2B (pre-Meta projection) and that 2026 guidance "fell to $1B" — the pre-deal $2B projection was never realized; use the ~$1B actuals.*
- 2025 described by Scale as its strongest year: "well over $1B in new business signed," data business profitable, applications business $200M–$300M annualized **[D]**.
- $500M US DoD "Project Thunderforge" deal **[P]** — government, not RL-environment, revenue. Exclude from RLVR proxy.
- Positioning quote, Chetan Rane (Scale): "Scale has proven its ability to adapt quickly... And now, once again, we're adapting to new frontier spaces like agents and environments." **[D]**

### 6. Mercor — fastest-growing expert-data buyer proxy

- **$2B annualized GROSS revenue, June 2026** — from $760M at end-2025 and $1B in Feb 2026; $0 → $500M run-rate in 17 months. **[P]** https://www.forbes.com/sites/richardnieva/2026/07/09/mercor-fundraise/
- **In talks to raise ~$500M at $20B**, Jul 2026; prior round $350M at $10B (Oct 2025, led by Felicis; Benchmark, General Catalyst, Robinhood Ventures). **[P]** https://techcrunch.com/2026/07/09/mercor-is-in-talks-for-a-20b-valuation/
- **Take rate ~35%**; contractors receive 60–70% of top line. So **net revenue ≈ $700M** on $2B gross. **[E]** Sacra.
- **~91% of H1-2026 revenue from foundation-model companies**, outsized share from OpenAI; customers include OpenAI, Anthropic, Google DeepMind, Meta, Amazon. **[P]**
- 30,000+ vetted experts. **[D]**
- Risk event: Mar 2026 data breach → Meta paused its contract **[P]** Sacra/TFN.
- CEO Brendan Foody: "Few understand how large the opportunity around RL environments truly is." **[D]**

### 7. Handshake AI

Sacra research, Apr 2026 **[E]** unless noted:
- **$1.1B annualized gross revenue** (Apr 2026), +349% YoY from ~$245M (Apr 2025); $280M in Sep 2025.
- **~$450M net** after contractor payouts; gross margins 30–40%.
- Data labeling ≈ **$950M (86%)**, growing **1,800% YoY**; legacy recruiting ~$150M, −15%.
- Last priced round: **$3.5B (2022)** — stale.
- **Acquired Cleanlab, Jan 2026**, to expand into evaluations and RL environments **[P]**.
- Growth explicitly attributed to Meta/Scale fallout and the Mercor breach — i.e. this is **share shift, not purely new lab spend.** Important: do not read vendor-level growth as market growth without netting out reallocation.

### 8. Turing

- **$111M Series E at $2.2B**, Mar 2025, led by Khazanah Nasional; $225M total raised. **[D]** https://www.turing.com/blog/turing-raises-111m-to-accelerate-the-future-of-agi
- Priced at **$167M ARR**; now **~$300M ARR and profitable**. **[D]/[E]**
- Two lines: "Turing AGI Advancement" (frontier-lab data + post-training) and "Turing Intelligence" (enterprise). Only the former is RLVR-relevant; the split is not disclosed.
- Listed as an environment builder by SemiAnalysis. **[E]**

### 9. Invisible Technologies

- **$134M revenue (2024)** **[E]** Sacra. Growth attributed to RLHF contracts; OpenAI engaged Invisible in 2022, later Amazon, Microsoft, Cohere. **[E]/[P]**
- Jan 2025: appointed McKinsey AI leader as CEO. **[D]** BusinessWire.

### 10. Snorkel AI

- **$100M Series D, May 2025, $1.3B valuation**; $235.3M total raised. **[D]/[P]** https://www.forbes.com/sites/rashishrivastava/2025/05/29/snorkel-ai-raises-100-million-to-build-better-evaluators-for-ai-models/
- **$148M ARR (2025)** vs $36.8M (2024) **[E]** Latka — treat with caution, Latka figures are frequently self-reported.
- Pivoting to evaluators/eval data: hiring "tens of thousands of skilled contractors like STEM professors, lawyers, accountants and fiction writers" **[P]** Forbes. Frontier-lab customers unnamed.

### 11. Toloka / Labelbox

- **Toloka: $72M led by Bezos Expeditions, May 2025** (Series C; Toloka is a Nebius Group subsidiary). 200,000+ annotators. **[D]** https://siliconangle.com/2025/05/07/ai-data-provider-toloka-raises-72m-funding/
- **Labelbox: no credible public 2026 revenue or RL-environment contract figure located.** Appears only as a competitor mention. Treat as immaterial to the RLVR proxy on current evidence.

### 12. The long tail (RL-list directory, 2026) **[E]**

Disclosed cumulative funding, https://www.rl-list.com/ :
Scale AI $1.6B · Surge AI $1B · Mercor $492M · Modal $466M · Prime Intellect $180M · Bespoke Labs $40M · Gray Swan AI $40M · E2B $32M · AfterQuery $30.5M · Daytona $31M · Datacurve $17.7M · Fleet AI $15M · General Reasoning $10.9M · Chakra Labs $10.1M · Veris AI $8.5M · Runloop $7M · Huzzle Labs $6M · Matrices $5M · BenchFlow $1M · Andon Labs / Cua / Sepal AI ~$500K each · Halluminate $160K.

Verified frontier-lab customers: **Gray Swan AI** (Anthropic, OpenAI, Meta, Google DeepMind, xAI, Amazon, Snowflake, ByteDance), **Andon Labs** (Anthropic, xAI). Self-claimed: **Mechanize** (Anthropic), **HUD** (OpenAI, Anthropic).

The directory itself cautions: "pricing and customer counts only surface in direct vendor engagement" — i.e. the market is deliberately opaque and every price here is inferred.

SemiAnalysis taxonomy **[E]**: environment builders (Habitat, DeepTune, Fleet, Vmax, Turing, Mechanize, Bespoke Labs, Veris.ai, Prime Intellect, HUD), data foundries (Mercor, Handshake, Surge), RL-as-a-service (RunRL, Osmosis, Applied Compute, Adaptive ML, Thinking Machines Tinker, Baseten).

### 13. Open-source RLVR infrastructure adoption

GitHub stars/forks pulled directly from the GitHub API on **2026-08-09** — **[D]**, these are exact API values, not estimates:

| Repo | Stars | Forks | Created |
|---|---:|---:|---|
| `verl-project/verl` | 22,877 | 4,362 | 2024-10-31 |
| `huggingface/trl` | 19,029 | 2,897 | 2020-03-27 |
| `OpenRLHF/OpenRLHF` | 9,898 | 996 | 2023-07-30 |
| `PrimeIntellect-ai/verifiers` | 4,478 | 635 | 2025-01-22 |
| `NovaSky-AI/SkyRL` | 2,138 | 401 | 2025-04-22 |
| `NVIDIA-NeMo/RL` | 1,891 | 501 | 2025-03-16 |
| `PrimeIntellect-ai/prime-rl` | 1,867 | 388 | 2025-02-18 |

Reading: **verl is the de facto industrial standard** — highest stars *and* by far the highest fork ratio (19% forks/stars vs TRL's 15%), which for a training framework indicates real forked production deployments, not just bookmarking. Adopters listed by the project: ByteDance, Anyscale, LMSys.org, Shanghai AI Lab, Tsinghua, UC Berkeley, UCLA, UIUC, HKU. **[D]** repo README.
- NeMo-RL: Nemotron-3-Ultra trained with it; Day-0 support for Minimax-M3 (Jun 2026). **[D]**
- SkyRL v0.1 (Jun 2025) shipped with SkyRL-Gym, a library of LLM RL environments. **[D]**
- Caveat: star counts measure *developer mindshare*, not dollars. Frontier labs run private forks; open-source adoption is a floor-signal for the ecosystem, not a spend measure.

### 14. Public RL-run compute hours (COMPUTE — separate ledger)

| Run | Figure | Tag | Note |
|---|---|---|---|
| DeepSeek-R1 RL stage | ~**147K H800 GPU-hours** | **[E]** widely reproduced estimate, not in the paper | ~5% of the 2.788M GPU-hours for DeepSeek-V3 pretraining **[D]** (V3 paper) |
| Olmo 3.1 Think 32B RL stage | 4 weeks × 200 GPUs ≈ **134K GPU-hours** | **[D]** Ai2 | |
| Single RL ablation run (2026 norm) | **10K–100K GPU-hours** | **[E]** | |
| Kimi K2 Thinking total training cost | **$4.6M** | **[P]** CNBC, sourced | No technical report; RL split not disclosed |
| RL compute per environment task | **~$2,400** | **[E]** Mechanize | The data↔compute bridge figure |

The DeepSeek ratio — **RL ≈ 5% of pretraining compute** — is the best public anchor for how small the *compute* side of RLVR was as of early 2025, and it stands in sharp contrast to the *data* side, where a single lab (Anthropic) was reportedly contemplating $1B/yr. If that ratio still held in 2026 it would imply RLVR is a data-cost-dominated, not compute-cost-dominated, activity. It very likely no longer holds for frontier agentic RL — but no frontier lab has disclosed a 2026 RL-stage compute number, so this is **[E] and weakly supported.**

---

## Gaps & Cautions

1. **No frontier lab has ever DISCLOSED an RL-environment budget.** The $1B Anthropic figure is a press report of an internal *discussion*. Everything downstream of it inherits that uncertainty.
2. **OpenAI's environment/expert-data spend is not separately reported anywhere.** It is only inferable from vendor concentration (Mercor's OpenAI-heavy H1-2026 mix).
3. **Gross vs net revenue is the single biggest error source.** Mercor and Handshake report gross; Scale and Surge report something closer to net.
4. **Vendor growth ≠ market growth.** Handshake's +349% and Mercor's doubling were both materially driven by share capture from Scale (Meta deal) and from each other (Mercor breach).
5. **Prime Intellect's revenue mixes compute sales with environment/platform sales** and cannot be used as a pure data-spend proxy.
6. **Latka/Sacra/Tracxn figures are third-party estimates**, often self-reported or modeled; they are tagged [E] throughout and should not be quoted as company figures.
7. **Labelbox** produced no usable public figures.
