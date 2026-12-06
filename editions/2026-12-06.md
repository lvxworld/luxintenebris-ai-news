# Lux in Tenebris — AI dispatches · December 6, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 164 · https://luxintenebris.news/

## Lead Crypto Disclosure: OpenAI and Anthropic say their unreleased models found weaknesses in internet cryptography

In a coordinated statement, both labs said researchers testing unreleased models independently found flaws in widely deployed cryptography — weaknesses in the underlying mathematics that have always existed rather than an immediate threat to the public. They reported the findings to the US government, backed the NSA and CISA call for a faster move to post-quantum cryptography, and pulled their own migrations forward to the first half of 2027.

Source: [OpenAI / Anthropic](https://openai.com/index/joint-statement-recent-advances-cryptography)

## Top stories

### Mistral relaunches Le Chat as Vibe, a long-horizon coding agent

Vibe combines a chat assistant with a coding agent for large codebases: desktop apps for macOS and Windows, ACP support in VS Code, JetBrains and Zed, remote agents and 100+ tool and MCP connectors. Existing Le Chat conversations and plans carry over.

Source: [Mistral AI](https://mistral.ai/products/vibe/)

### Microsoft Research's Freehand strips the agent harness down to a prompt and a bash shell

Freehand replaces orchestration with a roughly 200-word prompt, a single bash interface and model-managed context, letting the model set its own timeouts and tools. Across five domains and three frontier model families it claims 11 wins out of 11 against Codex, Claude Code and Gemini CLI, at 49% lower cost.

Source: [Microsoft Research](https://microsoft.github.io/FreeHand/)

### OpenAI open-sources mcpfs, which mounts MCP servers as a filesystem

The Rust tool exposes one or more MCP servers as a read-only filesystem via Linux FUSE or virtio-fs, so an agent can list resources and invoke each mounted tool as a shell command. Apache-2.0, and labelled a developer demo rather than production ready.

Source: [GitHub — OpenAI](https://github.com/openai/mcpfs)

### Microsoft AI ships MAI Transcribe 2.5 with a 23% lower word error rate

The speech model covers 65 languages, supports 10,000-term keyword biasing and claims a 66% lower diarization error rate on complex meetings, at $0.10 per audio hour. Microsoft says it ranks first on FLEURS across 64 languages.

Source: [Microsoft AI](https://microsoft.ai/news/mai-transcribe-2-5/)

## Research & Papers

- **[Recurloop Transformer: superposition across depth and tokens](https://arxiv.org/abs/2612.03907)** — Gated feedback, asymmetric two-stream multiplexing and a periodic multi-pass schedule give up to 2.39x FLOP efficiency and 1.64x-1.85x H100 training speedups from 113M to 1.3B parameters; at 1.3B it beats Qwen3.5-2B-Base on the ten-task mean and all four math and coding benchmarks. *(arXiv)*
- **[Rewarding screen-grounded actions lifts computer-use agents on OSWorld](https://arxiv.org/abs/2612.04357)** — Scoring actions against what is actually on screen rather than what is merely plausible for the task takes Qwen3.5-9B from 37.6% to 48.0% on OSWorld-Verified and UI-Venus-2-9B from 63.6% to 68.3%, using only 1,000 demonstrations. *(arXiv)*
- **[Seoul World Model 2 simulates a real city from street level to sky](https://arxiv.org/abs/2612.05086)** — An agentic simulator derives scenario constraints from geospatial records and plans its own camera route, cutting street-level FVD by 27.3% and aerial camera error by 65.9% over SWM1 while adding aerial viewpoints synthesized from sparse panoramas. *(arXiv)*
- **[Dream-Folding-Bench asks whether coding agents can fold proteins on their own](https://arxiv.org/abs/2612.05675)** — Across 12 frontier coding agents on CASP16 targets, the best reaches mean GDT_TS 56.9 with template access but only 24.1 without it — approaching AlphaFold 3 where close structural templates exist and falling below half its score where template search fails. *(arXiv)*
- **[AnyFlow 2.0 distils video and image diffusion into a handful of steps](https://arxiv.org/abs/2612.05524)** — Supervising trajectory and distribution on the same on-policy student states yields state-of-the-art data-free few-step distillation across text-to-image, text-to-video and omnimodal models from 5.6B to 33B parameters. *(arXiv)*

## Tools & Startups

- **[D20 Bench grades LLMs as Dungeons & Dragons game masters](https://d20bench.com)** — Real 5E adventures are scored in code rather than by an LLM judge — every ruling, difficulty check and game-state change — split into storytelling, combat and rules, with time and cost per player action. Early results put Grok 4.7 and Gemini 4 Neon on top. *(D20 Bench)*
- **[Kapelle runs a team of coding agents side by side in one terminal](https://github.com/EdwardLiuyc/kapelle)** — Each agent (pi, Claude Code, Copilot, opencode) gets its own git worktree and branch, with a background daemon that keeps sessions and history alive after the terminal closes. MIT licensed, installable via npm on macOS and Linux. *(GitHub)*
- **[status-pane gives a Claude Code session a live, steerable plan](https://github.com/naorlov/status-pane)** — The pane redraws a short Markdown plan the agent maintains, lets you queue requests for the end of the turn, and blocks a turn from ending while the plan is stale or contradictory. *(GitHub)*
- **[Ibex brings a C++ query engine and its own DSL to Polars](https://ibexlang.org/polars.html)** — A C++ engine that plugs into Polars and exposes a standalone DSL, aimed at running dataframe workloads without the Python layer. *(Ibex)*

## Italia AI Spotlight

- **[Genoa's Ars Bionica opens a €13.5M round to industrialise AI-powered bionic limbs](https://www.ilsole24ore.com/art/ars-bionica-avviata-ricerca-fondi-135-milioni-euro-AJ2bpbcC)** — Spun out of the IIT-Inail Rehab Technologies lab, the company is raising at a €17.8M pre-money valuation and hunting a lead investor to take its Hannes bionic hand and lower-limb prosthetics from research into certified production. *(Il Sole 24 Ore)*
- **[Milan's SmartCityLab opens HUMAN+AI 2027 call for 12 startups](https://www.tomshw.it/business/milano-cerca-startup-che-usino-lai-per-i-problemi-della-citta-ecco-come-candidarsi)** — The City of Milan's innovation lab, run with PwC Italia, is taking applications to 16 February across four challenges — Climate & Energy, Human City, Mobility & Logistics, Future Living — with AI a transversal requirement in each. *(Tom's Hardware Italia)*
- **[PoliMi: three in four Italian firms use generative AI, but one in four has no AI role on staff](https://startupitalia.eu/tech/startup-pmi-e-aziende-usano-lai-ma-in-quante-hanno-previsto-figure-dedicate-nellorganico/)** — The AI4Innovation observatory found only 27% of firms use generative AI in a structured way and just 14% have a formalised AI roadmap in use. It also found 94% say they need new skills while half are not hiring, and that AI usually reports into IT rather than strategy. *(StartupItalia)*
- **[Verona's Build Trust closes €1M for computer-vision safety on construction sites](https://www.latechmadeinitaly.com/build-trust-ai-sicurezza-lavoratori-made-in-italy/)** — The Minerbe startup raised from HabiSmart (CDP Venture Capital's PropTech accelerator managed by Zest), ConTech Partners, OpenT, Spreentech Ventures and Blockchain Italia to scale The Safe Place, which detects hazards and triggers automatic machine interventions. *(La Tech Made in Italy)*

## Money & Markets

- **[AI health insurer Antidote Health raises $200M at a $1.2B valuation](https://techstartups.com/2026/12/03/ai-health-insurer-antidote-health-raises-200m-at-1-2b-valuation-to-tackle-rising-healthcare-costs/)** — Series B equity plus credit facilities led by Flint Capital, more than doubling the valuation since this year's Series A. The company pairs insurance plans with in-house virtual primary care. *(Tech Startups)*
- **[Mushiny closes a Series C worth several hundred million yuan for sorting robots](https://www.ai-market-watch.com/news/mushiny-raises-hundreds-of-millions-of-yuan-in-series-c-funding-for-warehouse-ro-bvkvkv)** — The Suzhou-based warehouse robotics company took funding led by Yuanfeng Capital, with Suzhou Venture Capital and Suzhou Industrial Investment participating, to build a new R&D centre and smart factory. *(AI Market Watch)*
- **[Resolvd raises $7M seed for an AI digital workforce in hospital supply chains](https://www.startuphub.ai/startups/resolvd)** — Flare Capital Partners led the round for the startup, which automates supply-chain workflows across ERPs, contracts and vendor communications in healthcare back offices. *(StartupHub.ai)*
