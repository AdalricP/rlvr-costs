# 02 — SEC Filings, Earnings Calls, and $/GPU-hour Anchors

Purpose: establish the **denominator** — total dollars flowing into LLM compute — and document what is (and is not)
disclosed about the **training vs. inference** split and **RL post-training** specifically.

Every figure below is tagged:

- **[D] DISCLOSED** — appears verbatim in an SEC filing, company press release, or company earnings call.
- **[R] REPORTED** — a specific number reported by a credible secondary source (news outlet, analyst) attributing it to a
  filing/call, but not verified by us against the primary document.
- **[E] ESTIMATED** — derived by arithmetic or inference here, not stated by any filer.

> **Headline methodological finding (the most important line in this file):**
> **No public filer — not NVIDIA, Microsoft, Alphabet, Amazon, Meta, Oracle, CoreWeave, Nebius, IREN, or Applied Digital
> — breaks out RL post-training, or even training vs. inference, as a reported line item, segment, or disaggregated
> revenue category.** NVIDIA reports two segments only (Compute & Networking; Graphics). Hyperscalers report capex as a
> single line with no workload attribution. Neoclouds report contracted GPU-hours and revenue backlog with no workload
> tagging whatsoever — their contracts are priced in $/GPU-hour and are workload-agnostic by construction. Any
> RL-post-training share of spend in this project is therefore necessarily **[E] ESTIMATED**, built bottom-up from
> GPU-hours × $/GPU-hour, and cannot be reconciled to any disclosed line. See §8.

---

## 1. Summary table

### 1a. The denominator — total AI/LLM compute spend (2026 unless noted)

| Entity | Metric | Figure | Period | Tag | Source |
|---|---|---|---|---|---|
| NVIDIA | Total revenue | **$215.9B**, +65% YoY | FY2026 (ended Jan 25, 2026) | D | [NVIDIA Q4/FY26 PR](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-fourth-quarter-and-fiscal-2026) |
| NVIDIA | **Data Center revenue** | **$193.7B**, +68% YoY | FY2026 | D | same |
| NVIDIA | Data Center revenue | $62.3B, +75% YoY, +22% QoQ | Q4 FY2026 | D | same |
| NVIDIA | Total revenue | $68.1B, +73% YoY | Q4 FY2026 | D | same |
| NVIDIA | Data Center **networking** growth | +142% YoY | FY2026 | D | FY2026 10-K / PR |
| NVIDIA | Top-5 cloud providers as % of DC revenue | "slightly over 50%" | Q4 FY2026 call | D | [Q4 FY26 transcript](https://www.fool.com/earnings/call-transcripts/2026/02/25/nvidia-nvda-q4-2026-earnings-call-transcript/) |
| Microsoft | Capex (incl. finance leases) | **$115.95B** FY2026, vs $64.55B FY2025 (+~80%) | FY2026 (ended Jun 30, 2026) | R | [CNBC](https://www.cnbc.com/2026/07/29/microsoft-msft-q4-earnings-report-2026.html) |
| Microsoft | Capex, Q4 FY2026 | $41B; ~2/3 to "short-lived assets" (GPUs/CPUs) | Q4 FY2026 | R/D | [MSFT IR](https://www.microsoft.com/en-us/investor/events/fy-2026/earnings-fy-2026-q4) |
| Microsoft | Capex outlook | >$50B in Q1 FY2027; FY2027 to grow YoY | guidance | R | CNBC (above) |
| Microsoft | Azure annual revenue | surpassed **$100B**; Q4 growth +43% YoY | FY2026 | R | [Futurum](https://futurumgroup.com/insights/microsoft-q4-fy-2026-ai-demand-accelerates-azure-and-enterprise-growth/) |
| Alphabet | 2026 capex guidance | **$195–205B** (raised from $180–190B) | FY2026 | R | [CNBC](https://www.cnbc.com/2026/07/22/google-earnings-q2-goog-live-updates.html) |
| Amazon | 2026 capex guidance | **$220B** (raised from $200B; memory costs cited) | FY2026 | R | [CNBC](https://www.cnbc.com/2026/07/30/amazon-amzn-q2-earnings-report-2026.html) |
| Meta | 2026 capex guidance | **$130–145B** (floor raised from $125B) | FY2026 | R | [Fortune](https://fortune.com/2026/04/29/meta-zuckerberg-145-billion-ai-spending-roi/), [Blockspace](https://blockspace.media/insight/meta-lifts-2026-capex-ai-infrastructure-spending/) |
| Meta | 2025 capex | >$70B (~+70% vs 2024) | FY2025 | D | Meta FY2025 10-K / Q4'25 call |
| Oracle | **RPO (backlog)** | **$638B**, +363% YoY | end FY2026 (May 31, 2026) | R | [Oracle Q4 FY26 PR](https://s23.q4cdn.com/440135859/files/doc_earnings/2026/q4/earnings-result/4q26-pressrelease-final.pdf) |
| Oracle | RPO trajectory | $455B (Q1) → $553B (Q3) → $638B (Q4) | FY2026 | R | [DCD](https://www.datacenterdynamics.com/en/news/oracle-has-455bn-in-remaining-performance-obligations-at-end-of-q1-2026/) |
| Oracle | RPO → next-12-mo revenue | ~12% of RPO ≈ **$76.6B** | FY2027 guide | R | [Investing.com](https://www.investing.com/analysis/oracle-backlog-of-553b-raises-questions-around-future-revenue-scale-200679538) |
| Big-5 combined | 2026 capex commitments (MSFT+GOOGL+AMZN+META+ORCL) | **~$660–690B** | FY2026 | R | [Futurum](https://futurumgroup.com/insights/ai-capex-2026-the-690b-infrastructure-sprint/) |

### 1b. Neoclouds — the cleanest $/GPU-hour and GPU-hour-volume evidence

| Entity | Metric | Figure | Period | Tag | Source |
|---|---|---|---|---|---|
| CoreWeave | Revenue | **$2,078M**, +112% YoY (vs $982M) | Q1 2026 | D | [CRWV Q1'26 PR](https://investors.coreweave.com/news/news-details/2026/CoreWeave-Reports-Strong-First-Quarter-2026-Results/) |
| CoreWeave | **Revenue backlog** | **$99.4B** (from $66.8B at YE2025) | Mar 31, 2026 | D | same |
| CoreWeave | Adjusted EBITDA | $1,157M, 56% margin | Q1 2026 | D | same |
| CoreWeave | GAAP net loss | **$(740)M** (vs $(315)M) | Q1 2026 | D | same |
| CoreWeave | D&A | **$1,147M** (≈55% of revenue) | Q1 2026 | D | same |
| CoreWeave | Contracted power | **>3.5 GW**; +400MW in quarter | Mar 31, 2026 | D | same |
| CoreWeave | Active power | **>1 GW** | Mar 31, 2026 | D | same |
| CoreWeave | GPU/technology equipment useful life | **6 years**, straight-line | S-1 & subsequent | D | [S-1 breakdown](https://www.mostlymetrics.com/p/coreweave-ipo-s1-breakdown), [CNBC](https://www.cnbc.com/2025/11/14/ai-gpu-depreciation-coreweave-nvidia-michael-burry.html) |
| CoreWeave | 2026 capex guidance | $30–35B | FY2026 | R | [CNBC](https://www.cnbc.com/2026/05/07/coreweave-crwv-q1-earnings-report-2026.html) |
| CoreWeave | Backlog duration | 36% within 24 mo; 75% within 4 yr | Mar 31, 2026 | R | [BigGo](https://finance.biggo.com/news/US_CRWV_2026-05-07) |
| Nebius | ARR | **$1.25B** exiting 2025; target **$7–9B** by YE2026 | 2025 / guide | D | [Nebius FY2025 20-F](https://www.sec.gov/Archives/edgar/data/0001513845/000110465926052948/nbis-20251231x20f.htm) |
| Nebius | FY2026 revenue guidance | $3.0–3.4B | FY2026 | R | Nebius Q4'25 call |
| Nebius | GPU useful life | **4 yr → 5 yr** effective Q1 2026 | 2026 | D | Nebius Q4'25 call / 20-F |
| Nebius | Microsoft contract | **$17.4–19.4B** | multi-year | D | Nebius 6-K |
| Nebius | Meta contract | **~$2.9B**, 5-year, signed Nov 1, 2025 | 5-yr | D | Nebius 6-K |
| IREN | Microsoft AI cloud contract | **$9.7B**, 5-yr, GB300, 20% prepay, ~$1.9B ARR | signed Nov 2025 | D | [IREN PR](https://iren.gcs-web.com/news-releases/news-release-details/iren-secures-97bn-ai-cloud-contract-microsoft) |
| IREN | NVIDIA contract | $3.4B, 5-yr, Blackwell, 60MW at Childress TX | 2026 | R | [Yahoo/Zacks](https://finance.yahoo.com/news/irens-gpu-expansion-drive-3-134100439.html) |
| IREN | ARR under contract | **$3.1B**; target $3.4–3.7B by YE2026; 140–150k GPUs | Q3 FY26 | D/R | [IREN Q3 FY26](https://iren.gcs-web.com/static-files/924cf03a-afc5-439b-926e-6c22feb57935) |
| IREN | Revenue | $240.3M, +355% YoY | Q1 FY2026 | D | [IREN 8-K](https://www.sec.gov/Archives/edgar/data/1878848/000187884825000079/q1fy26resultspressreleas.htm) |
| Applied Digital | Contracted lease backlog | **$36.2B** take-or-pay, 1,410 MW critical IT load, 15-yr terms | May 31, 2026 (FY26 10-K) | D | [APLD FY26 10-K](https://www.stocktitan.net/sec-filings/APLD/10-k-applied-digital-corp-files-annual-report-d66fc29f9461.html) |
| Applied Digital | CoreWeave leases | 400 MW at Polaris Forge 1, ~$11B lease revenue | FY26 | D | same |

### 1c. Model-lab compute commitments (the LLM-specific denominator)

| Party | Commitment | Figure | Tag | Source |
|---|---|---|---|---|
| OpenAI | Aggregate announced infra commitments | **~$1.4T** (Altman, public) — CFO later framed target as **~$600B total compute spend by 2030** | R | [CNBC](https://www.cnbc.com/2026/02/20/openai-resets-spend-expectations-targets-around-600-billion-by-2030.html) |
| OpenAI | Revised planned compute spend through 2030 | **$750B** (WSJ, later revision) | R | [Yahoo/WSJ](https://finance.yahoo.com/technology/ai/articles/openai-lifts-planned-compute-spending-144917731.html) |
| OpenAI | Vendor breakdown 2025–2035 (~$1.15T) | Broadcom $350B; Oracle $300B; Microsoft $250B; NVIDIA $100B; AMD $90B; AWS $38B; CoreWeave $22B | R | [Tunguz](https://tomtunguz.com/openai-hardware-spending-2025-2035/) |
| Anthropic | Azure compute purchase commitment | **$30B** (Nov 2025, alongside MSFT/NVDA investment) | R | press reports of MSFT/NVDA/Anthropic announcement |
| Anthropic | Google Cloud commitment | **~$200B over 5 years** | R | [PPC Land](https://ppc.land/google-cloud-faces-48-revenue-reliance-on-openai-and-anthropic-in-2027/) |
| Microsoft ← OpenAI | Total funding commitment / funded | **$13B committed; $11.8B funded as of Mar 31, 2026**; ~27% as-converted stake, equity method | D | MSFT FY26 Q3 10-Q |
| Microsoft ← OpenAI | P&L impact | FY2025: **−$3,620M** net income (−$0.49 EPS). FY2026: **+$4,963M** net income (+$0.67 EPS), net *gains* post-recapitalization | D | MSFT FY2025 & FY2026 10-K |

### 1d. $/GPU-hour anchors (the GPU-hours → dollars converter)

| GPU | Venue | $/GPU-hour | Basis | Tag | Source |
|---|---|---|---|---|---|
| H100 SXM | **AWS** p5.48xlarge | **$6.88** | $55.04/hr ÷ 8, on-demand us-east-1 | D (list) | [Vantage](https://instances.vantage.sh/aws/ec2/p5.48xlarge), [AWS](https://aws.amazon.com/ec2/pricing/on-demand/) |
| H100 SXM | **Azure** ND96isr H100 v5 | **$12.29** | ~$98.32/hr ÷ 8, PAYG | D (list) | [Vantage](https://instances.vantage.sh/azure/vm/nd96isrh100-v5) |
| H100 SXM | **Google Cloud** A3 | ~$10–11 | $80–90/hr ÷ 8 | R | [CloudZero](https://www.cloudzero.com/blog/cloud-gpu-pricing-comparison/) |
| H100 SXM | **CoreWeave** HGX H100 | **$6.16** | $49.24/hr ÷ 8 node list | D (list) | [CoreWeave pricing](https://www.coreweave.com/pricing) |
| H100 SXM | Lambda on-demand | $3.99 | list | D (list) | [gpucloudcost.com](https://gpucloudcost.com/) |
| H100 SXM | RunPod Secure Cloud | $2.99 | list | D (list) | same |
| H100 SXM | Together AI reserved cluster | $3.09 | reserved | D (list) | same |
| H100 SXM | Hyperstack | $3.20 | list | D (list) | same |
| H100 | Broad market floor | **$1.49–2.35** | spot / 1-yr committed clearing rates late-2025→2026 | R | [gpucloudcost.com](https://gpucloudcost.com/), [Spheron](https://www.spheron.network/blog/gpu-cloud-pricing-comparison-2026/) |
| B200 | CoreWeave HGX B200 | **$8.60** | $68.80/hr ÷ 8 | D (list) | [CoreWeave pricing](https://www.coreweave.com/pricing) |
| B200 | Spot (Spheron) | $5.34 | spot | R | Spheron |
| GB200 | Market range | **$10.50–27.04**; median on-demand **$18.77** (up ~42% from $13.25 in Aug 2025) | multi-provider | R | [getdeploying](https://getdeploying.com/gpus/nvidia-gb200), [computeprices](https://computeprices.com/gpus/gb200) |
| GB200 | CoreWeave NVL72 (derived) | ~$10.50 | $42.00/hr node list ÷ 4 superchip GPUs — **indicative only**, CoreWeave lists "contact sales" | E | [Thunder Compute](https://www.thundercompute.com/blog/coreweave-gpu-pricing-review) |
| H800 | — | **No credible public rate.** Export-controlled China SKU; not offered by US clouds; Chinese-cloud rates are not published in USD list form and gray-market quotes are unverifiable. | — | — |

**Recommended conversion rates for this project [E]:**

| Scenario | H100 | B200 | GB200 |
|---|---|---|---|
| **Low** (frontier lab at-scale reserved / internal cost) | **$2.00**/GPU-hr | $3.50 | $6.00 |
| **Central** (neocloud committed-contract rate) | **$3.00**/GPU-hr | $5.50 | $10.00 |
| **High** (hyperscaler on-demand list) | **$6.88–12.29**/GPU-hr | $8.60 | $18.77 |

Rationale for the central case: CoreWeave states in its S-1 that committed contracts are "measured on a dollar per
contracted GPU per hour basis," and market reporting puts 1-year H100 committed contracts at **$1.70–$2.35/GPU-hr**
during late-2025→early-2026. Frontier labs buying at multi-GW scale sit at or below that floor; a $2–3/GPU-hr H100
band is the defensible central estimate, and hyperscaler list prices (3–6×) are an *upper bound* that materially
overstates lab economics.

---

## 2. NVIDIA — the compute supply denominator

**FY2026 (ended Jan 25, 2026), 10-K and Q4 press release** —
[Press release](https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-fourth-quarter-and-fiscal-2026) ·
[10-K](https://www.publicnow.com/view/2882BBE40A7C6C824C8A8D4C36B7AE84D3C63264) ·
[Q3 FY26 10-Q](https://www.sec.gov/Archives/edgar/data/1045810/000104581025000230/nvda-20251026.htm)

- **[D]** FY2026 revenue **$215.9B**, +65% YoY. Data Center **$193.7B**, +68% YoY.
- **[D]** Q4 FY2026 revenue **$68.1B** (+73% YoY, +20% QoQ); Data Center **$62.3B** (+75% YoY, +22% QoQ) —
  a record quarter. Confirmed independently by [DCD](https://www.datacenterdynamics.com/en/news/nvidia-reports-record-data-center-revenues-of-623bn-up-75-yoy/).
- **[D]** Data Center *networking* revenue grew **142%** — "driven by the introduction and continued ramp of NVLink
  compute fabric for GB200 and GB300 systems and the growth of Ethernet and InfiniBand platforms."
- **[D]** Segment structure: only **two** reportable segments — *Compute & Networking* and *Graphics*. Data Center is a
  revenue *category*, not a segment, and is **not** further disaggregated by workload.

**Jensen Huang, Q4 FY2026 press release [D]:**
> "Grace Blackwell with NVLink is the king of inference today — delivering an order-of-magnitude lower cost per token —
> and Vera Rubin will extend that leadership even further."

> "Computing demand is growing exponentially — the agentic AI inflection point has arrived."

**Q4 FY2026 earnings call [D]** ([transcript](https://www.fool.com/earnings/call-transcripts/2026/02/25/nvidia-nvda-q4-2026-earnings-call-transcript/)):

- Huang: **"Compute with the right architecture translates to maximizing revenues, and compute equals revenues."**
- Huang on RL/post-training silicon: Vera CPU was **"designed to be an excellent CPU for post-training."** — the
  single most direct filing-adjacent acknowledgement that post-training is now a first-class workload with its own
  hardware requirements.
- Huang: **"Every single company will produce tokens... that is the reason why I call them AI factories."**
- Huang: **"the amount of computation necessary is a thousand times higher than the way we used to do computing."**
- Kress: **"Growth on a sequential basis was also a record as we added $11,000,000,000 in Data Center revenue across a
  diverse and expanding set of customers."** Top-5 cloud providers = **"slightly over 50%"** of Data Center revenue;
  the remainder from AI model builders, enterprises, and sovereigns.
- Kress: demand for Blackwell **"continues to strengthen as inference deployments grow in addition to training."**

**Prior-cycle Huang statements on RL/post-training scaling [R]** (Q4 FY2025 call, Feb 2025 — quoted widely, not
verified against transcript here):
> "The amount of computation you use for post-training is actually higher than pre-training."

> "The amount of tokens generated [and] the amount of inference compute needed is already 100x more than the one-shot
> examples and the one-shot capabilities of large language models in the beginning."

Also the three-scaling-laws framing (pre-training / post-training / test-time), later extended by Huang to a fourth
"agentic scaling law." Sources:
[Computer Weekly](https://www.computerweekly.com/news/366616272/Nvidia-CEO-talks-up-AI-post-training-test-learning-and-gigawatts),
[App Economy Insights](https://www.appeconomyinsights.com/p/nvidia-ais-3-scaling-laws),
[Benzinga](https://www.benzinga.com/markets/equities/25/02/43995515/jensen-huang-says-deepseek-was-fantastic-next-gen-models-demand-100x-more-compute-as-nvidia-smashes-earnings-records).

**Training vs. inference split — what NVIDIA has ever said [R]:** the only concrete public split is the FY2024-era
statement that **~40% of Data Center revenue was for AI inference**. NVIDIA has **not** repeated a numeric split in
FY2025 or FY2026 filings or calls; commentary has moved to qualitative ("inference deployments grow in addition to
training"). Treat 40% as stale and directional only.

---

## 3. Microsoft

[FY26 Q4 IR](https://www.microsoft.com/en-us/investor/earnings/fy-2026-q4/press-release-webcast) ·
[FY26 Q1 10-Q](https://www.sec.gov/Archives/edgar/data/789019/000119312525256321/msft-20250930.htm)

- **[R]** FY2026 capex (incl. finance leases) **$115.95B** vs **$64.55B** FY2025 — ~+80%.
- **[R/D]** Q4 FY2026 capex **$41B**; management: about **two-thirds** went to **short-lived assets — "the CPUs and
  GPUs used to serve AI and non-AI workloads."** This is the closest any hyperscaler comes to isolating silicon spend,
  and it explicitly *refuses* to separate AI from non-AI, let alone training from inference.
- **[R]** Guidance: Q1 FY2027 capex **>$50B**; FY2027 capex to grow YoY.
- **[R]** Azure crossed **$100B** annual revenue; Q4 Azure growth **+43% YoY**. 88 new datacenters added in FY26.
- **[D]** OpenAI equity method: total funding commitment **$13B**, of which **$11.6B funded as of Sep 30, 2025** and
  **$11.8B funded as of Mar 31, 2026**; ~**27%** as-converted ownership.
- **[D]** P&L effect: FY2025 net **losses** from OpenAI reduced net income by **$3,620M** / EPS by **$0.49**.
  FY2026 net **gains** increased net income by **$4,963M** / EPS by **$0.67** — but note the accounting change:
  post-recapitalization Microsoft records its share of the **change in OpenAI's net assets (balance sheet)**, not its
  share of OpenAI's operating loss (income statement). **The FY2026 gain is therefore largely a dilution/remeasurement
  gain and is NOT usable as a proxy for OpenAI's operating losses or compute spend.** This breaks the previously
  popular "back out OpenAI's losses from MSFT's equity-method line" technique.
  Analysis: [Deep Quarry](https://deepquarry.substack.com/p/microsofts-2026-annual-report-whats), [om.co](https://om.co/2026/05/01/what-microsofts-10-q-says-about-openai/).
- **[R]** Historical: pre-recapitalization, MSFT's equity-method line implied an OpenAI quarterly loss of **~$11.5B**
  in the Sep-2025 quarter ([The Register](https://www.theregister.com/software/2025/10/29/microsoft-earnings-suggest-115b-openai-quarterly-loss/967425)).
  Useful as a one-time anchor on OpenAI's total cost base; not a compute-only figure.

---

## 4. Alphabet, Amazon, Meta

| | 2026 capex guidance | Tag | Note |
|---|---|---|---|
| Alphabet | **$195–205B** (raised from $180–190B, "acceleration in the delivery of capacity") | R | [CNBC](https://www.cnbc.com/2026/07/22/google-earnings-q2-goog-live-updates.html) |
| Amazon | **$220B** (from $200B; higher memory costs) | R | [CNBC](https://www.cnbc.com/2026/07/30/amazon-amzn-q2-earnings-report-2026.html) |
| Meta | **$130–145B** (floor raised from $125B) | R | [Fortune](https://fortune.com/2026/04/29/meta-zuckerberg-145-billion-ai-spending-roi/) |

Meta 10-K / call language **[D]**: compute needs "continued to expand meaningfully," and Meta expects to invest
aggressively "both by building its own infrastructure and contracting with third-party cloud providers" — the latter
clause is why Meta's capex *understates* its compute consumption (see the Nebius $2.9B and other third-party deals).
Meta FCF fell from $8.5B (Q2 2025) to **$784M** in the most recent quarter **[R]** ([CNBC](https://www.cnbc.com/2026/07/29/meta-q2-earnings-report-2026.html)).

**None of the three attribute any portion of capex to training vs. inference, or to any specific model program.**

---

## 5. Oracle — RPO as a forward compute-demand proxy

- **[R]** FY2026 RPO **$638B**, +363% YoY, +$85B sequentially from Q3's $553B; Q1 FY26 was $455B.
- **[R]** Management expects ~**12%** of RPO to convert to revenue in the next 12 months ≈ **$76.6B**, vs $67B total
  FY26 revenue.
- **[R]** OpenAI contract reported at **~$30B/year** (signed July 2025); BofA estimates **>50% of RPO** derives from
  OpenAI. Sources: [Cloud Wars](https://cloudwars.com/cloud/oracle-crushes-q2-financial-metric-that-matters-most-rpo/),
  [IntuitionLabs](https://intuitionlabs.ai/articles/oracle-openai-300b-deal-analysis).
- **Caveat [E]:** RPO is a *contractual* figure across multi-year terms and is not annualizable; it double-counts with
  OpenAI's announced $300B Oracle commitment. Do not add Oracle RPO to hyperscaler capex — that would double-count the
  same dollars from both the buy and sell side.

---

## 6. Neoclouds — the best public window into $/GPU-hour

### CoreWeave
[Q1 2026 PR](https://investors.coreweave.com/news/news-details/2026/CoreWeave-Reports-Strong-First-Quarter-2026-Results/) ·
[Q1 2026 10-Q](https://www.sec.gov/Archives/edgar/data/0001769628/000176962826000222/crwv-20260331.htm) ·
[Q1 2026 call](https://s205.q4cdn.com/133937190/files/doc_financials/2026/q1/CoreWeave-Inc-CRWV-US-Q1-2026-Earnings-Call-7-May-2026-5_00-PM-ET.pdf)

- **[D]** Q1 2026 revenue **$2,078M** (+112%); adj. EBITDA **$1,157M** (56% margin); GAAP net loss **$(740)M**;
  D&A **$1,147M**.
- **[D]** Revenue backlog **$99.4B** at Mar 31, 2026 (vs $66.8B at YE2025).
- **[D]** Contracted power **>3.5 GW**; active power **>1 GW**.
- **[D] S-1 language on pricing unit:** committed contracts "generally have a fixed price for their duration, which is
  measured on a **dollar per contracted GPU per hour** basis, and are billed monthly based on the customer's reserved
  usage commitments." ~**96%** of revenue is committed-contract, average duration **~4 years**.
- **[D]** Technology equipment (incl. NVIDIA GPUs) depreciated straight-line over **6 years** — vs Nebius at 4 (→5).
  This is the single most-contested accounting assumption in the sector.
- **[R]** 2026 capex guidance **$30–35B**; ~$7.5B of debt secured against GPU collateral.
- **[E] Implied blended realized rate:** with >1 GW active and $2.078B quarterly revenue, a GB200-class rack at ~130 kW
  per 72 GPUs implies order-of-magnitude ~500k–600k GPU-equivalents deployed; $2.078B / (550k × 2,160 hr) ≈
  **$1.75/GPU-hr blended** across a mixed fleet at partial-quarter utilization. This is a crude derivation — treat as a
  sanity floor, not a rate.

### Nebius
[FY2025 20-F](https://www.sec.gov/Archives/edgar/data/0001513845/000110465926052948/nbis-20251231x20f.htm)

- **[D]** ARR **$1.25B** exiting 2025; target **$7–9B ARR by end-2026**, >half already contracted.
- **[R]** FY2026 revenue guidance **$3.0–3.4B**; >3 GW contracted power.
- **[D]** Depreciation life changed **4 → 5 years** effective Q1 2026; management rationale: "if contracts are being
  signed with five-year durations, it doesn't make much sense to assume a four-year useful life."
- **[D]** Microsoft contract **$17.4–19.4B**; Meta contract **~$2.9B** / 5 years (signed Nov 1, 2025).
- **[E]** Nebius $2.9B Meta deal ÷ 5 years ≈ $580M/yr — a usable data point for hyperscaler *rented* compute pricing.

### IREN
- **[D]** Microsoft: **$9.7B / 5 years**, NVIDIA **GB300**, **20% prepayment**, ~**$1.9B ARR** at full ramp, ~85%
  project EBITDA margin ([PR](https://iren.gcs-web.com/news-releases/news-release-details/iren-secures-97bn-ai-cloud-contract-microsoft)).
- **[R]** NVIDIA contract $3.4B / 5 yr for Blackwell across 60 MW at Childress, TX.
- **[D/R]** $3.1B ARR under contract (Q3 FY26); target $3.4–3.7B by YE2026; fleet scaling to **140–150k GPUs**.
- **[E] Derived $/GPU-hour:** $1.9B ARR ÷ (say 100k GB300-class GPUs × 8,760 hr) ≈ **$2.17/GPU-hr** — but GPU count for
  the Microsoft tranche is not disclosed, so this is **highly uncertain**. If the tranche is 60k GPUs the rate is
  ~$3.6/GPU-hr. Flag as ESTIMATED with wide error bars.

### Applied Digital
- **[D]** FY2026 10-K (FYE May 31, 2026): **1,410 MW** contracted critical IT load across five Polaris Forge / Delta
  Forge campuses = **~$36.2B** take-or-pay, non-cancellable revenue over initial **15-year** terms (~$86B with all
  renewals).
- **[D]** CoreWeave: **400 MW** at Polaris Forge 1 ≈ **$11B** lease revenue. Separate 200 MW / 15-yr lease with an
  investment-grade hyperscaler ≈ **$5B**.
- **[E]** $36.2B ÷ 1,410 MW ÷ 15 yr ≈ **$1.71M per MW-year**, i.e. **~$195/MW-hour** for *shell + power only* (no GPUs).
  Useful for decomposing the non-GPU portion of $/GPU-hour: a GB200 NVL72 rack at ~130 kW ≈ $25/hr of facility cost
  for 72 GPUs ≈ **$0.35/GPU-hr** of datacenter lease — i.e. **facility cost is ~5–15% of the all-in $/GPU-hour; the
  GPU depreciation dominates.**

---

## 7. $/GPU-hour — construction and cross-check

**Top-down list prices (all [D] as list, but list ≠ what labs pay):**

- AWS p5.48xlarge $55.04/hr ÷ 8 = **$6.88/H100-hr**
- Azure ND96isr H100 v5 ~$98.32/hr ÷ 8 = **$12.29/H100-hr**
- GCP A3 ~$80–90/hr ÷ 8 = **~$10–11/H100-hr**
- CoreWeave HGX H100 $49.24/hr ÷ 8 = **$6.16/H100-hr**
- CoreWeave HGX B200 $68.80/hr ÷ 8 = **$8.60/B200-hr**
- Lambda $3.99 · RunPod $2.99 · Together reserved $3.09 · Hyperstack $3.20

**Bottom-up cost floor [E]:** an H100 at ~$25–30k acquisition, 6-year straight-line, ~85% utilization →
$30,000 / (6 × 8,760 × 0.85) ≈ **$0.67/GPU-hr of depreciation**; add ~$0.35 facility/power (from APLD math above),
networking, and financing → **~$1.30–1.80/GPU-hr cash cost**. This is consistent with the reported **$1.49–2.35**
market clearing floor and confirms the $2–3 central case is a real (not distressed) price.

**H800 [D-absent]:** there is **no credible public $/GPU-hour** for H800. It is an export-control-specific SKU, never
offered on US hyperscalers, and Chinese cloud list pricing is not published in a form comparable to Western list
rates. **Recommendation: price H800-hours at the H100 rate and flag the substitution explicitly**, or report H800
work in GPU-hours only.

---

## 8. The absence finding — RL post-training is invisible in every filing

This is a positive research result and should be reported as such.

1. **NVIDIA** reports two segments (Compute & Networking; Graphics). "Data Center" is a market-platform revenue
   category. There is **no** disaggregation by training/inference, and **no** mention of RL or post-training as a
   revenue driver in the financial statements. The only post-training reference in FY2026 materials is Huang's
   product remark that the Vera CPU was "designed to be an excellent CPU for post-training" — a hardware-design claim,
   not a financial disclosure.
2. **Microsoft, Alphabet, Amazon, Meta** report capex as a single consolidated line. Microsoft's "~two-thirds to
   short-lived assets" is the finest granularity offered by any hyperscaler, and it explicitly pools "AI and non-AI
   workloads." No filer discloses an AI capex sub-total, let alone a training/inference or pre-training/post-training
   split.
3. **Oracle** discloses RPO in aggregate. No customer-level, workload-level, or model-level breakdown; even the OpenAI
   concentration is analyst-estimated, not disclosed.
4. **CoreWeave, Nebius, IREN, Applied Digital** sell capacity, not workloads. Their contracts are denominated in
   $/GPU-hour or $/MW and are **workload-agnostic by construction** — the filer literally does not know whether a
   contracted GPU-hour is spent on pretraining, RLHF/RLVR, or serving. Backlog and RPO figures therefore cannot be
   attributed to RL even in principle.
5. **OpenAI and Anthropic file no financial statements.** The only structured window was Microsoft's equity-method
   line, and the post-recapitalization accounting change (share of *change in net assets* rather than share of
   *operating loss*) has closed even that. FY2026's +$4,963M is a gain, not a loss, and is not a cost proxy.

**Implication for this project's method:** the RL-post-training denominator cannot be sourced top-down from filings.
It must be built as `GPU-hours (from papers/model cards/scaling disclosures) × $/GPU-hour (§7)`, with the filings above
used only to (a) bound the total addressable compute pool, and (b) validate that the assumed $/GPU-hour is inside the
observed market range. Every RL-specific dollar figure in this project is **[E] ESTIMATED**.

---

## 9. Source index

Primary filings / company IR:
- NVIDIA FY2026 Q4 press release — https://nvidianews.nvidia.com/news/nvidia-announces-financial-results-for-fourth-quarter-and-fiscal-2026
- NVIDIA FY2026 10-K — https://www.publicnow.com/view/2882BBE40A7C6C824C8A8D4C36B7AE84D3C63264
- NVIDIA Q3 FY2026 10-Q — https://www.sec.gov/Archives/edgar/data/1045810/000104581025000230/nvda-20251026.htm
- NVIDIA Q4 FY2026 call transcript — https://www.fool.com/earnings/call-transcripts/2026/02/25/nvidia-nvda-q4-2026-earnings-call-transcript/
- Microsoft FY26 Q4 IR — https://www.microsoft.com/en-us/investor/earnings/fy-2026-q4/press-release-webcast
- Microsoft FY26 Q1 10-Q — https://www.sec.gov/Archives/edgar/data/789019/000119312525256321/msft-20250930.htm
- Oracle Q4 FY2026 press release — https://s23.q4cdn.com/440135859/files/doc_earnings/2026/q4/earnings-result/4q26-pressrelease-final.pdf
- CoreWeave Q1 2026 10-Q — https://www.sec.gov/Archives/edgar/data/0001769628/000176962826000222/crwv-20260331.htm
- CoreWeave Q1 2026 press release — https://www.sec.gov/Archives/edgar/data/1769628/000176962826000220/coreweave1q26earningspress.htm
- CoreWeave Q1 2026 call — https://s205.q4cdn.com/133937190/files/doc_financials/2026/q1/CoreWeave-Inc-CRWV-US-Q1-2026-Earnings-Call-7-May-2026-5_00-PM-ET.pdf
- Nebius FY2025 20-F — https://www.sec.gov/Archives/edgar/data/0001513845/000110465926052948/nbis-20251231x20f.htm
- IREN Q1 FY26 8-K — https://www.sec.gov/Archives/edgar/data/1878848/000187884825000079/q1fy26resultspressreleas.htm
- IREN Microsoft contract PR — https://iren.gcs-web.com/news-releases/news-release-details/iren-secures-97bn-ai-cloud-contract-microsoft
- IREN Q3 FY26 deck — https://iren.gcs-web.com/static-files/924cf03a-afc5-439b-926e-6c22feb57935
- Applied Digital FY2026 10-K summary — https://www.stocktitan.net/sec-filings/APLD/10-k-applied-digital-corp-files-annual-report-d66fc29f9461.html
- Applied Digital 250MW lease 8-K ex99.2 — https://www.sec.gov/Archives/edgar/data/1144879/000164117225013199/ex99-2.htm

Pricing:
- https://instances.vantage.sh/aws/ec2/p5.48xlarge
- https://instances.vantage.sh/azure/vm/nd96isrh100-v5
- https://aws.amazon.com/ec2/pricing/on-demand/
- https://www.coreweave.com/pricing
- https://gpucloudcost.com/
- https://getdeploying.com/gpus/nvidia-h100 · https://getdeploying.com/gpus/nvidia-gb200
- https://www.cloudzero.com/blog/cloud-gpu-pricing-comparison/
- https://www.spheron.network/blog/gpu-cloud-pricing-comparison-2026/
- https://www.thundercompute.com/blog/coreweave-gpu-pricing-review

Secondary / analysis:
- https://www.cnbc.com/2026/07/29/microsoft-msft-q4-earnings-report-2026.html
- https://www.cnbc.com/2026/07/22/google-earnings-q2-goog-live-updates.html
- https://www.cnbc.com/2026/07/30/amazon-amzn-q2-earnings-report-2026.html
- https://www.cnbc.com/2026/05/07/coreweave-crwv-q1-earnings-report-2026.html
- https://www.cnbc.com/2026/02/20/openai-resets-spend-expectations-targets-around-600-billion-by-2030.html
- https://www.cnbc.com/2025/11/14/ai-gpu-depreciation-coreweave-nvidia-michael-burry.html
- https://fortune.com/2026/04/29/meta-zuckerberg-145-billion-ai-spending-roi/
- https://www.datacenterdynamics.com/en/news/oracle-has-455bn-in-remaining-performance-obligations-at-end-of-q1-2026/
- https://futurumgroup.com/insights/ai-capex-2026-the-690b-infrastructure-sprint/
- https://deepquarry.substack.com/p/microsofts-2026-annual-report-whats
- https://om.co/2026/05/01/what-microsofts-10-q-says-about-openai/
- https://www.theregister.com/software/2025/10/29/microsoft-earnings-suggest-115b-openai-quarterly-loss/967425
- https://www.computerweekly.com/news/366616272/Nvidia-CEO-talks-up-AI-post-training-test-learning-and-gigawatts
- https://tomtunguz.com/openai-hardware-spending-2025-2035/
- https://ppc.land/google-cloud-faces-48-revenue-reliance-on-openai-and-anthropic-in-2027/
- https://www.mostlymetrics.com/p/coreweave-ipo-s1-breakdown

---

## 10. Open items / verification debt

1. Verify NVIDIA FY2026 10-K text directly (publicnow and sec.gov both 403 to our fetcher; EDGAR is reachable via
   `curl` with a declared User-Agent). Specifically: the direct-customer >10% concentration table and any risk-factor
   language on inference demand.
2. Pull CoreWeave's Q1 2026 10-Q Note on property & equipment to confirm the 6-year life is unchanged in 2026 and to
   capture any contract-asset / RPO disclosure that the press release omits.
3. Confirm Anthropic's $30B Azure and $200B Google Cloud commitments against Microsoft/Alphabet filings — currently
   press-reported only, and neither appears to be quantified in either company's 10-K.
4. Obtain a defensible H800 rate or formally adopt the H100-substitution convention.
5. Reconcile the OpenAI $1.4T / $750B / $600B figures — these are three different constructs (announced commitments,
   planned spend through 2030, and total compute spend by 2030) and must not be used interchangeably.
