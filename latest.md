# Lux in Tenebris — AI dispatches · December 21, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 179 · https://luxintenebris.news/

## Lead Millennium math: Sam Altman posts a paper advancing the Birch and Swinnerton-Dyer rank conjecture

Altman shared a new paper on alphaXiv advancing the rank conjecture for elliptic curves over Q — one of the Clay Millennium Prize Problems. The post drew heavy discussion as a marker of AI progress in advanced mathematical reasoning.

Source: [sama on X](https://x.com/sama/status/2134459705598894566)

## Top stories

### Exa raises $500 million Series D, tripling its valuation to $7 billion

Led by Menlo Ventures with TCV, Tiger Global, Evantic Capital and Sapphire Ventures, seven months after a $2.2B round. The AI search infrastructure company recently passed $100M ARR with 1M+ developers on the platform.

Source: [GCN](https://gcn.com/exa-raises-500-million-valuation/24122/)

### antirez ships ds4, a native-C local inference engine for DeepSeek 4 Flash and PRO

Salvatore Sanfilippo released ds4 targeting DeepSeek V4 Flash/V4.1/PRO, Mistral 5, GLM 5.2/5.3 and Qwen4 MoE models, with native Metal, CUDA and ROCm backends, SSD streaming for models larger than RAM and a built-in OpenAI-compatible server. Already trending on GitHub at ~25k stars.

Source: [@antirez on X](https://x.com/i/status/2134239478076035433)

### Seedance 2.6 studio goes live in CapCut and Dreamina

ByteDance's video model now offers 4-30 second clips at up to 4K, up to 50 multimodal references and generated speech/sound. A lighter Flash variant runs at 720p or 1080p from $0.018/sec.

Source: [Dreamina (CapCut)](https://dreamina.capcut.com/seedance/seedance-2-6)

### Intel: one customer has committed nearly $2.2 billion to the Crescent Island AI GPU

CEO Lip-Bu Tan said a single customer has ordered almost $2.2B of the inference-focused GPU, with a second hyperscaler expected, and the first tape-out has passed. Crescent Island uses LPDDR5X instead of HBM, targeting 480 GB and 1.5 TB/s within 350 W, ramping in 2027.

Source: [Calcalist Tech (CTech)](https://www.calcalistech.com/ctechnews/article/5ktcs698b)

## Research & Papers

- **[SOLO: self-supervised on-policy RL from offline agent interactions](https://arxiv.org/abs/2612.31328)** — Building and running RL environments that simulate real-world workflows has become a bottleneck for LLM agents. SOLO trains on-policy from recorded interaction trajectories instead. *(arXiv)*
- **[Decentralized agent swarms: how do agents communicate and coordinate?](https://arxiv.org/abs/2612.31265)** — A systematic study of when agent swarms beat individual agents, disentangling the communication and coordination design choices that make parallel exploration and mutual verification pay off. *(arXiv)*
- **[Learning to resist poisoned memories: an empirical analysis](https://arxiv.org/abs/2612.30670)** — Agent memory creates an attack surface for memory poisoning; this work examines how existing retrieval-time safeguards hold up and where they fail. *(arXiv)*
- **[Thinking fast when you have no time: training reasoning LLMs under time constraints](https://arxiv.org/abs/2612.29871)** — Long chain-of-thought traces dominate inference cost. The paper trains reasoning models to produce strong answers under explicit time budgets rather than post-hoc trace shortening. *(arXiv)*
- **[DynaCAST: intervention-grounded state for long-horizon language agents](https://arxiv.org/abs/2612.30799)** — Proposes compact persistent agent memory that preserves exactly the distinctions in past experience that matter for future decisions as goals and world conditions change. *(arXiv)*

## Tools & Startups

- **[Allowance: track Claude Code and Codex limits without touching credentials](https://github.com/simoneamico-ux-dev/allowance)** — An open-source CLI that reads agent usage limits locally and shows remaining quota, aimed at developers juggling multiple agent sessions. *(GitHub)*
- **[Billet: a task board for coding agents](https://mktwsk.com/billet/)** — A lightweight board for delegating, queuing and monitoring work across coding agents in one place. *(Billet)*
- **[Bonsai-Mac: a local coding agent for 16+GB Macs built for long-running tasks](https://github.com/tchekov/bonsai-mac)** — An open-source agent that runs fully locally and is designed for unattended, long-running coding work rather than interactive chat. *(GitHub)*
- **[Friday Code: orchestrate any coding tool across machines](https://github.com/splashxmoon/friday-code)** — An open-source orchestrator for running and coordinating agents, linters and builds across multiple machines from a single control point. *(GitHub)*

## Italia AI Spotlight

- **[University of Brescia inaugurates €10M national hub for AI in biopharma and digital health](https://www.ilgiorno.it/brescia/cronaca/scienze-della-vita-hub-nazionale-4f1e8d2a)** — The Light consortium, built with Dompé and Antares Vision and co-funded by the research ministry under PNRR, opens a new headquarters including a data center for life-sciences AI. *(Il Giorno)*
- **[Parthenope students build AI-predictive drones to clean tourist ports](https://www.ilmattino.it/napoli/area_metropolitana/thaliqora_la_pulizia_porti_droni_robot_intelligenti-9963098.html)** — Four under-25 engineers developed Thaliqora, a blue-tech project pairing predictive AI with marine robots, drones and IoT sensors to detect and collect harbor waste; finalists at StartCup Campania and now seeking investors. *(Il Mattino)*

## Money & Markets

- **[AI Clearing raises $32M Series B for AI construction tracking](https://crosswalk.to/crosswalk/deals/2026-12-20)** — Led by Future Energy Ventures; the Austin startup tracks construction progress on large energy and infrastructure projects. *(Crosswalk Deals)*
- **[Aktoria Robotics raises $6M seed led by Accel](https://crosswalk.to/crosswalk/deals/2026-12-20)** — Trains robot AI models by teleoperating arms, humanoids and mobile manipulators during live shifts in working facilities, recording every session as post-training data. *(Crosswalk Deals)*
- **[Aniai raises $15M from DI Dongil to mass-produce burger robots](https://theailandscape.com/news/aniai-raises-15-million-di-dongil-burger-robot/)** — Brings the Korean company's total to ~$34M plus a joint venture to scale the Alpha Grill cooking robot, already in 50+ kitchens including Lotteria. *(The AI Landscape)*
- **[Matters.AI raises India's largest cybersecurity pre-Series A at US$12M](https://hkcrunch.com/top-story/matters-ai-raises-indias-largest-cybersecurity-pre-series-a-bringing-its-funding-to-%e2%82%b9175-crore-us18-25-mn/)** — Led by Tanglin Venture Partners; the Bengaluru startup builds an AI Security Engineer platform tracking AI-agent access to enterprise data, bringing total funding to ~$18.25M. *(CRUNCH Hong Kong)*
- **[DALPHA raises KRW 47B Series A for human-behavior prediction models](https://www.unite.ai/dalpha-raises-krw-47b-series-a-bringing-total-funding-to-krw-60-3b/)** — Bringing total funding to ~US$42M for SIMO, a foundation model simulating how people and societies respond to actions over time. *(Unite.AI)*
