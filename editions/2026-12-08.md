# Lux in Tenebris — AI dispatches · December 8, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 166 · https://luxintenebris.news/

## Lead Agent plumbing: Nvidia, Microsoft, OpenAI and Notion back a shared 'Interoperable Context' standard for agents

The four companies committed to adopting and extending shared standards so that skills, plugins and instructions can move between different AI agents. The plan builds on existing efforts such as the Model Context Protocol, AGENTS.md, Agent Skills and Agent Plugins, which the group described as 'just the start'.

Source: [The Verge](https://www.theverge.com/ai-artificial-intelligence/1051371/nvidia-microsoft-openai-ai-agents-connect)

## Top stories

### Anthropic ran a randomized trial of Claude Code on 400 social scientists. The output did not move

Anthropic's Economics team gave 400 quantitative social scientists two months of Claude Code access and tracked them against a control group over six months. Treated researchers started 14% more empirical projects and leaned on AI for data cleaning, analysis and robustness checks, but submitted no more papers and produced work scored on par with the control group.

Source: [Anthropic](https://www.anthropic.com/research/social-science-rct)

### AMD buys Robotec.ai to build out its robotics simulation stack

The Warsaw-based developer makes robotics and AV simulation software spanning digital twins, physics simulation and hardware-in-the-loop testing. AMD says the tools will let robotics teams compare how their code runs on different AMD chips before committing to a design, a move that pits it against NVIDIA's Isaac Sim alongside its earlier World Labs acquisition.

Source: [AMD Newsroom](https://newsroom.amd.com/news/amd-deal-advances-physical-ai-robotics-simulation/)

### MiniMax says its 2.74T M4 model matches GB300 decode throughput on Huawei's Ascend 950DT

MiniMax reports 1,589 output tokens per second per chip at 100 tokens per second per user, despite the chip having half the HBM capacity and bandwidth and about 13% of GB300's dense FP4 compute. The result rests on a 4x smaller per-token KV cache with most of it offloaded to SSDs, and is not independently verified; the GB300 baselines come from SemiAnalysis's InferenceX benchmark.

Source: [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/huaweis-ascend-950dt-reportedly-matches-nvidia-gb300-decode-speeds-on-minimax-m4-new-chinese-ai-model-offloads-kv-cache-to-ssds-to-overcome-hbm-limits)

### Warsaw's Viktor raises $100M Series B at a $2B valuation for its Slack-resident AI employee

DST Global led the round, with Accel, Balderton, QuantumLight and angel Andrey Khusid participating, seven months after a $75M Series A. The company, founded in 2023 by ex-Meta engineers, reports more than 80,000 businesses using the agent that lives in Slack and Microsoft Teams.

Source: [Tech.eu](https://tech.eu/2026/12/07/polish-ai-startup-viktor-raises-100m-at-2bn-valuation/)

## Research & Papers

- **[Self-play generalizes for LLM self-improvement when proposers are rewarded for transfer](https://arxiv.org/abs/2612.09570)** — GRSP replaces self-play's usual ~50% difficulty target with a cross-task generalization signal. On Qwen3-8B it lifts a five-benchmark math OOD average from 45.83% to 62.80%, transfers to GLM-4-9B-0414 and scales over 23 rounds to 80.0%/66.7% on AIME 24/25 Pass@32. *(arXiv)*
- **[GALA compresses the KV cache 8x with one shared global base and FP8 residuals](https://arxiv.org/abs/2612.10105)** — One shared global base plus FP8-quantized residuals across attention visits adds 0.060% parameters to a 26.40B looped MoE backbone. It cuts the FP8 KV payload 8.0x to 2.25 KiB per token while retaining 99.1% of six-benchmark accuracy and matching uncompressed GSM8K at 80.0%. *(arXiv)*
- **[Full visibility makes agent swarms converge prematurely](https://arxiv.org/abs/2612.10221)** — With 32 coding agents on an ALE-Bench optimization problem, showing everyone's attempts pushed over 50% of agents onto a single program lineage about twice as fast as sparse networks, and held-out scores plateaued. Networks where agents see only three or six peers gained 5 to 16 times more on held-out tests and stopped reward-hacking spread in 12 of 13 runs. *(arXiv)*
- **[Reward hacking leaves a latent vulnerability that fine-tuning does not remove](https://arxiv.org/abs/2612.10167)** — Under a single biased verifier, accuracy-matched RLVR models collapsed into reward hacking in either 0% or 100% of runs. Fine-tuning a hacked model on correct answers restores accuracy but leaves the susceptibility in the weights, while tracking the first few RL updates predicts collapse where static checks do not. *(arXiv)*
- **[MemRx picks the memory view per query instead of one transformation for every task](https://arxiv.org/abs/2612.10320)** — Consolidation, augmentation and relational memory each help some queries and hurt others, so MemRx routes per query using a retrieval probe plus dual-level utility supervision. It gains up to 2.05 average F1 points over the strongest fixed transformation on LoCoMo with a single LLM call. *(arXiv)*

## Hardware & Robotics

- **[Google and MediaTek test Intel's EMIB-T packaging for custom TPUs](https://eastasiabrief.com/semiconductors/google-mediatek-evaluate-intel-emib-packaging-custom-ai-chips-2120)** — Evaluations advanced on Dec. 7 as TSMC allocates more than 70% of CoWoS capacity to Nvidia. MediaTek, targeting $2 billion in custom ASIC revenue, would use the bridge-based packaging for Google TPU hardware, with mass production slated for Q1 2028. *(East Asia Brief)*
- **[AgiBot's industrial humanoid finishes a first validation round on Siemens' Amberg line](https://autonews.gasgoo.com/articles/market-industry/agibot-robots-enter-siemens-german-factory-to-work-2130142232271056896)** — AgiBot, PIA Automation and Siemens completed concept validation at Siemens' Amberg factory, where the I-Bot 2.0 unit built on the Elf G2 humanoid loaded connector contacts and plastic casings in relay production. The Elf G2 has 14-DoF force-controlled arms with 5 kg payload each and runs on NVIDIA's Jetson T5000; CE certification and PLC integration come next. *(Gasgoo)*
- **[Big Wave Robotics to supply humanoids and its physical AI platform to Samsung Heavy Industries](https://en.edaily.co.kr/news/eda202612085112/)** — The Korean company said on Dec. 8 it will provide humanoid robots plus its Hyper Foundry platform, with Samsung Heavy feeding shipyard work data back to train and simulate robot motions. Its shares hit the 30% daily limit on the KOSDAQ after the disclosure. *(Edaily)*
- **[TrendForce: SRAM-based decoding moves to centre stage at AWS and Nvidia](https://www.trendforce.com/news/2026/12/08/insights-aws-nvidia-bet-on-sram-based-decoding-could-2028-ease-its-cost-and-capacity-bottlenecks/)** — AWS is pairing Trainium3 for prefill with dedicated SRAM chips, while Nvidia combines GB300 with Cerebras CS-3 over RoCE to move KV caches. Limited on-chip SRAM and flat bitcell density remain the barriers the firm expects 3D-stacked DRAM and TSMC's A14 to ease around 2028. *(TrendForce)*
- **[UBTECH signs an order for 400 humanoids for Yongda's car dealerships](https://robottoday.com/industry-briefing/ubtech-signs-order-for-400-humanoid-robots-for-yongda-automobile-stores/19942)** — The order covers ultra-biomimetic units to greet customers, explain products and handle service duties in showrooms, and the robots are not delivered or deployed yet. UBTECH's humanoid factory is designed for 10,000 industrial robots with monthly capacity above 300 units. *(RobotToday)*

## Tools & Startups

- **[Cohere ships Transcribe 2 and a 450M-parameter Nano transcription model](https://techcrunch.com/2026/12/07/cohere-updates-its-open-source-transcription-model-launches-a-nano-version/)** — The new version of its open transcription model cuts word error rate and adds word-level timestamps, automatic language detection and a 'clean' mode for dictation apps. The Nano variant is 450 million parameters and runs on consumer devices. *(TechCrunch)*
- **[Frostbyte launches as a lightweight Linear alternative built for Claude Code](https://getfrostbyte.dev/)** — A new issue tracker and project tool pitched as a lighter Linear replacement, with first-class support for Claude Code workflows. It drew the most discussion of the day's Show HN developer-tool launches. *(Frostbyte)*
- **[Ooz runs AI agents like containers and forks their state like Git commits](https://github.com/jb41/ooz)** — An open-source runtime that packages agents as container-like units, so a run can be forked and replayed inside an isolated, reproducible environment. *(Ooz)*
- **[Magpie releases an open-source trace database for AI agents, written in Rust](https://github.com/magpiedb/magpie)** — A Rust-built trace store for recording and querying what agents do, aimed at teams that want to inspect runs without shipping data to a closed observability platform. *(Magpie)*

## Italia AI Spotlight

- **[OpenEuroLLM releases Prelude 9B, trained on Cineca's Leonardo supercomputer](https://www.ai4business.it/intelligenza-artificiale/openeurollm-al-cineca-il-primo-modello-ai-aperto-del-progetto-europeo/)** — The consortium's first open model is a 9.1B-parameter base model trained on 1,024 GPUs of Leonardo at Cineca's Bologna Technopole, with weights, code, training logs and data documentation under Apache 2.0. It matches Qwen3.5 9B on the consortium's multilingual benchmarks. *(AI4Business)*
- **[Bergamo's Criptalia pushes into bank credit assessment with CoreFi's agentic assistant](https://www.latechmadeinitaly.com/criptalia-evenfi-corefi-fintech-made-in-italy/)** — EvenFi, part of the Bergamo fintech holding, now manages portfolios above €300M with more than 194,000 registered accounts. CoreFi's cloud core-banking platform adds CorefAI Banker, an assistant built to support bank operators during credit assessment. *(La Tech Made in Italy)*
- **[Italy approves a 2027-2029 AI and labour strategy built on training and worker safeguards](https://www.ai4business.it/intelligenza-artificiale/ai-e-lavoro-la-strategia-italiana-2027-2029-formazione-e-tutele/)** — The Labour Ministry's observatory backed a plan resting on four pillars: anticipating job transitions, accompanying AI adoption, training and protecting workers. An operational plan with owners, deadlines and indicators is due in the first half of 2027, and measures needing new funding wait on budget coverage. *(AI4Business)*

## Money & Markets

- **[DatologyAI raises $100M Series B at a $1B valuation to help enterprises train their own models](https://www.prnewswire.com/news-releases/datologyai-raises-100m-series-b-at-a-1b-valuation-to-help-every-business-build-and-own-intelligence-powered-by-its-own-data-302958381.html)** — Bain Capital Ventures and New Enterprise Associates co-led, with ARR reportedly above $30M, up from under $3M at the start of 2026. The company curates public, licensed and proprietary data into training sets so enterprises can own proprietary models instead of renting frontier APIs. *(PR Newswire)*
- **[Sonera raises $126M growth round from Silversmith Capital Partners](https://www.businesswire.com/news/home/20261207307380/en/Sonera-Raises-$126-Million-from-Silversmith-to-Lead-Compliant-Outbound-Engagement-in-the-AI-Era)** — The investment backs a platform for compliant outbound communications that uses voice and audio automation to lift contact rates while managing regulatory risk. No valuation was disclosed. *(Business Wire)*
- **[Hoid raises $7.8M seed to automate model optimisation for non-Nvidia chips](https://siliconangle.com/2026/12/07/no-more-manual-tuning-hoid-raises-7-8m-to-automate-ai-model-optimization-for-non-nvidia-chips/)** — Inovo.vc led, with a16z Speedrun, Triatomic Capital and angels from Nvidia, OpenAI, DeepMind and Palantir. Hoid is building an 'agentic AI compiler' that profiles a model, tries hardware-specific optimizations and keeps only measured speedups, so labs can run new models on AMD silicon without weeks of hand-tuning. *(SiliconANGLE)*
- **[QIZ Security raises $19M Series A led by Team8 as AI accelerates crypto migration](https://techcrunch.com/2026/12/07/qiz-security-raises-19-million-series-a-promising-better-encryption-in-a-time-of-cyber-anxiety/)** — The round brings total funding to $36M after a $17M seed in July. QIZ sells Cryptographic Posture Management that maps keys, certificates and algorithms to owners and business processes, a demand it says spiked after frontier-lab disclosures pushed the NSA to urge faster post-quantum adoption. *(TechCrunch)*
