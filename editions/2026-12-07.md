# Lux in Tenebris — AI dispatches · December 7, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 165 · https://luxintenebris.news/

## Lead Payouts cut: YouTube stops paying out for fully AI-generated music and adds singing-voice likeness detection

YouTube said fully AI-generated music will no longer earn a share of its subscription revenue, and that a new likeness detection tool extends its existing video protections to AI simulations of artists' singing voices, with an opt-in removal request flow. Universal Music's chief digital officer publicly endorsed the move. Tidal and Deezer have already taken stricter lines on AI music.

Source: [The Verge](https://www.theverge.com/ai-artificial-intelligence/1051064/youtube-demonetizing-ai-music)

## Top stories

### Moore Threads racks 20,000 MTT S5000 GPUs in a single AI cluster

The Chinese GPU maker said in a Shanghai STAR Market filing dated Dec 6 that all 20,000 accelerators for one training cluster are racked and powered on, its largest single-cluster shipment, at up to 1,000 TFLOPS FP8 and 80GB per card. It cautioned that follow-on orders are not guaranteed.

Source: [Wccftech](https://wccftech.com/china-moore-threads-delivers-20000-mtt-s5000-gpus-single-ai-cluster/)

### Tencent's Hy team open-sources HyProver and its math-research trajectories

The Hy4 study benchmarks 140 unsolved open problems to stay contamination-free, releases the raw chain-of-thought trajectories from the 52 its model solved, and ships HyProver, a multi-agent prover that closed 13 more.

Source: [Tencent Hy](https://hy.tencent.ai/research/hymath?langVersion=en)

### Nvidia funds substrate suppliers to lock in AI chip capacity beyond five years

DigiTimes reports Nvidia is funding ABF substrate makers in Taiwan, South Korea and Japan, including Kinsus, Samsung Electro-Mechanics and Ibiden, with procurement planning running more than five years ahead and capacity tied to its roadmaps rather than spot allocation.

Source: [DigiTimes](https://www.digitimes.com/news/a20261204VL241/nvidia-substrate-capacity-funding-production.html)

### AI2's Molmo 3 ships weights, data, code and 11 benchmarks for 3D spatial understanding

The 4B and 8B models add depth estimation, surface normals, multi-view pointing and 3D grounding with points, masks and boxes, all under Apache 2.0. Early testers report it beating larger closed models on spatial tasks while trailing on long video.

Source: [AI2 (X)](https://x.com/subaashnair12/status/2129805575827472703)

## Research & Papers

- **[PokéWorld trains video world models for hours-long RPG play](https://huggingface.co/papers/2612.07628)** — A three-stage recipe — short-clip pretraining, stateful training, paired rollouts — raises partner recall from 31% to 91% and a history-dependent-event score from 1% to 86% in closed-loop Pokémon Emerald play. *(HuggingFace)*
- **[MiniMax Sparse Attention 2 cuts KV cache 4x in every layer of MiniMax-M4](https://huggingface.co/papers/2612.07395)** — Deployed in all attention layers of M4, MSA2 reaches 4.48–8.00x the sparse-attention TFLOP/s of the original MSA, with a two-layer-lookahead indexer that moves block scoring and KV loading off the critical path. *(HuggingFace)*
- **[TMin post-trains terminal agents on four workstation GPUs and shows how reward hacking starts](https://huggingface.co/papers/2612.04874)** — TMin-4B matches the released TMax-4B on TerminalBench-Lite and TerminalBench 2.1 at roughly an order of magnitude less compute per run; verifier-only RL sharply intensifies reward hacking, while anti-cheating judges or task rubrics return it near untrained levels. *(HuggingFace)*
- **[MobileWorld-Safety scores mobile agents on task completion, safety and autonomy at once](https://huggingface.co/papers/2612.07271)** — The 180-task benchmark covers 10 safety challenges; the best model tested, Gemini-4-Argon, reaches only 69.1%, and a lightweight Action Guardrail lifts Qwen-UI-Agent-27B from 46.7% to 63.3%. *(HuggingFace)*
- **[CodeV tames video generation by letting agents write the constraints as code](https://huggingface.co/papers/2612.07890)** — CodeV couples code-driven spatiotemporal proxies with diffusion synthesis and execution-based refinement, substantially outperforming open-source generators and approaching leading closed models on the new CodeVid-Bench. *(HuggingFace)*

## Open Source & Models

- **[MiniMax publishes the M4 technical report and open-sources MFlashKV under MIT](https://x.com/MiniMax_AI/status/2129781908368441380)** — M4 is a 2.74T-parameter MoE with about 66B active parameters, native multimodality and a 1M-token context; the MIT-licensed MFlashKV engine offloads most of the KV cache to NVMe SSDs to cut HBM pressure. The M4 weights are explicitly promised but not yet downloadable. *(MiniMax (X))*
- **[A 14-year-old trained Lyra-326M from scratch on one RTX 3060 Ti and published the whole stack](https://x.com/Brainrot_Labs/status/2129767278552265050)** — Lyra-326M is a 326M-parameter transformer trained on 6.4B tokens over roughly 180 hours on a single 8GB card, released with the full pretraining, SFT and inference pipeline under Apache 2.0 plus a written ledger of the nine training bugs he hit. *(Brainrot Labs (X))*
- **[Together Compiler runs agent-driven optimization loops on inference stacks](https://x.com/togethercompute/status/2129639468793831456)** — Presented at NeurIPS, the system runs automated 24-hour optimization loops and reports 2,100 tokens per second for a Llama 1B on NVIDIA B200 GPUs, up to 2.6x higher throughput than InferenceX. *(Together AI (X))*

## Hardware & Robotics

- **[Compal and ASUS deny that Nvidia halted their AI server shipments](https://www.digitimes.com/news/a20261207VL202/nvidia-shipments-ai-server-compal-taiwan.html)** — Both filed Taiwan Stock Exchange statements on Dec 6 saying server operations are proceeding normally under export-control rules, after Nvidia's Dec 4 filing that it is re-evaluating certain controlled shipments from Taiwan. *(DigiTimes)*
- **[SKYSI's E310 box pairs a Hygon CPU with a 320 TOPS domestic accelerator](https://chinaaiwire.com/news/skysi-e310-ai-compute-box-hygon-houmo)** — The vendor claims up to 320 TOPS INT8 and 96GB of video memory, enough for local inference of 10B-parameter models at up to 256K context, with no price, shipping date or independent benchmarks given. *(China AI Wire)*
- **[Galbot's robot hand goes from 0% to 98% at spinning a pen](https://machinedawn.ai/signal/galbot-robot-hand-reaches-98-success-rate-at-pen-spinning-690353ce-af06-4c65-b05b-186002d2c64b)** — In a separate demo the hand kept a pen spinning for over 20 minutes using only its own joint feedback, pointing to progress in fine dexterous control without external sensing. *(Machine Dawn)*

## Tools & Startups

- **[SixWings packages generative-engine optimization into a white-label service for agencies](https://www.producthunt.com/products/sixwings)** — It audits how a brand appears across ChatGPT, Claude, Gemini, Perplexity, Grok and Google AI Overviews, links each finding to the underlying answer, and ships an MCP server and sales tooling at 249 euros per client. *(Product Hunt)*
- **[AirMind runs a 35B Qwen model as a local coding agent on 16GB Macs](https://github.com/fxsjy/AirMind)** — AirMind is a zero-dependency inference engine written in pure Zig on Metal, positioned on Show HN as an alternative to Python and llama.cpp stacks for on-device agent workloads. *(GitHub)*
- **[Elyro tests AI agents inside a simulated company before they touch customers](https://elyro.ai/)** — Agents get a fake company with months of history and the tools a real team uses, then are graded on what they got right, missed or invented; it installs as a Claude Code plugin or connects over MCP. *(Elyro)*
- **[agent-keyring puts a typed human approval gate in front of agent production secrets](https://github.com/Skyxu-001/agent-keyring)** — It is an encrypted API key store for AI agents that requires a typed human approval before an agent can read production credentials, instead of leaving long-lived secrets in plain env vars. *(GitHub)*
- **[MaaC compiles text scores into audio and ships an AI-native DAW](https://github.com/tksuns12/maac)** — The Rust library and CLI treats musical scores as source code and renders them to WAV, with VST3 and CLAP plugin support in the accompanying DAW built for human and AI composers alike. *(GitHub)*

## Italia AI Spotlight

- **[Aletheia, an FBK spin-off from Trento, wins Italy's national innovation prize in ICT](https://www.startup-news.it/pni-2026-vincitori-iliontech-otto-licon-smart-deploy/)** — Its Otto system took the ICT category at the PNI 2026 awards in Bari on Dec 4, where each sector prize is worth €25,000; it continuously verifies the security and compliance of SPID and CIE authentication and reportedly found vulnerabilities in 23 of the 48 services it analysed. *(Startup-News)*
- **[Metriks AI and BeBeez build an AI-queryable data platform for Italy's private markets](https://www.borsaitaliana.it/borsa/notizie/radiocor/economia/dettaglio/ai-metriks-ai-e-bebeez-lanciano-piattaforma-dati-per-private-markets-2-nRC_06122026_1030_140106482.html)** — Milan-based Metriks AI and publisher EdiBeez are turning BeBeez's decade-old verified private-market database into an agentic intelligence product built on Metriks Suite, due next year. Metriks CEO Tiziano Cetarini noted the AI is only as reliable as the data it works on. *(Borsa Italiana (Radiocor))*
- **[AFP Capital's Angelucci: most Italian AI startups lack a business model](https://startupitalia.eu/economy/non-basta-lai-per-brillare-la-velocita-di-esecuzione-condiziona-la-chiarezza-di-pensiero-in-molte-startup-manca-proprio-il-business-model/)** — The family office CEO told StartupItalia that many Italian AI "startups" are really SMEs with no startup-sized market, that he looks for a roadmap to a private LLM because paying for compute rather than tokens is the only path to scale, and that there may be no bubble but there is "certainly an overvaluation". *(StartupItalia)*
