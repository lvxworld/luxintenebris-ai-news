# Lux in Tenebris — AI dispatches · December 15, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 173 · https://luxintenebris.news/

## Lead Computer Use: OpenAI launches Skydive, a computer-use agent inside ChatGPT for macOS

Skydive turns spoken or typed instructions into clicks, typing and app switches on a Mac, streaming the screen to the model so users can watch, interrupt or guide it. OpenAI claims OSWorld 2.1 tasks finish in about two minutes against 11 before, powered by recent computer-use advances in the GPT-6 model family. It rolls out to Pro users outside the EEA, UK and Switzerland plus Business Premium users globally, with Windows coming next.

Source: [OpenAI](https://openai.com/index/meet-skydive/)

## Top stories

### DeepSeek ships V4.1-Flash-1214 open weights under MIT with big agentic gains

The checkpoint upgrades V4.1-Flash-1017 with a 1M-token context window and image-text-to-text input, and DeepSeek reports Terminal-Bench 4.1 rising to 61.1 from 39.2 and OSWorld V2.1 to 83.3 from 74.9. Parallel tool calling cuts round trips and wall-clock time; DeepSeek says it matches open models several times larger but still trails top proprietary models.

Source: [Hugging Face](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)

### Perplexity raises at a $35B valuation with Nvidia participating

Perplexity closed a new round at a $35 billion valuation with substantial backing from Nvidia, up from $20 billion at its $200M raise in September 2025. CEO Aravind Srinivas said enterprise is now 48% of revenue, including 52 of the Fortune 100.

Source: [TechCrunch](https://techcrunch.com/2026/12/14/perplexity-raises-at-35-billion-valuation-with-participation-from-nvidia/)

### TSMC targets an 830x memory-bandwidth jump by 2029 with 3D-stacked SRAM

At its European OIP workshop TSMC laid out a roadmap in which aggregate HBM bandwidth per system-in-package grows 34x from 2024 to 2029, while 3D-stacked DRAM and SRAM reach 115x and 830x. CoWoS interposers scale past 14 reticles and 12,000 mm2 with up to 24 HBM5E stacks and 24 SoIC compute units.

Source: [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/tsmc-targets-830x-ai-memory-bandwidth-leap-by-2029-with-3d-stacked-sram-cowos-roadmap-scales-to-24-hbm5e-stacks-on-massive-interposers-over-12-000-mm2)

### OpenAI argues for preserving human understanding as models surpass people

Head of Alignment Kai Chen and OpenAI published a policy essay making human understanding and agency an explicit goal, with commitments on research, accountability and keeping recursive self-improvement under human direction. It also asks when capability gaps in human understanding should trigger slowing or pausing development.

Source: [OpenAI](https://openai.com/index/preserving-human-understanding/)

## Research & Papers

- **[Qwen-Image-2.1 unifies generation, editing and transparent output in one open model](https://arxiv.org/abs/2612.18943)** — The framework pairs latent-aligned RGB/RGBA VAEs with decoupled post-training and hybrid-granularity causal attention, giving a 6.70x end-to-end speedup on 1024x1024 generation from eight reference images. It ranks first among open-source entries on LMArena for both text-to-image and single-image editing. *(arXiv)*
- **[Lento 1.0 reaches sub-second robot-use latency without RL or real-robot data](https://arxiv.org/abs/2612.18627)** — Trained on closed-loop simulation SFT from 6.6k trajectories, Lento approaches GPT-6 Astra across eight simulation benchmarks and three physical robots at 0.89s end-to-end latency with the network excluded, over 10x faster. The authors trace the gain to a minimal-complete agent-robot interface. *(arXiv)*
- **[QiMeng-KernelAgent closes the loop between profiling symptoms and CUDA optimizations](https://arxiv.org/abs/2612.18369)** — A dual-layer agent maps hardware profiling symptoms to targeted kernel changes through a PlanDSL intermediate layer. On FlashInferBench and KernelBench over A800 and H100 GPUs it reports geometric-mean speedups up to 5.24x over expert libraries, beats the strongest kernel agents by up to 2.64x and cuts token use 87.9% on a DSA task. *(arXiv)*
- **[RSI-Compass benchmarks autonomous research and recursive self-improvement](https://arxiv.org/abs/2612.18769)** — A plug-and-play benchmark with verifiable containers and a live leaderboard finds no frontier system dominates across AI systems and scientific discovery. Outer-loop self-improvement lets a mid-tier agent rival stronger static systems, but aggressive updates trigger negative transfer and harness gains fade across environments. *(arXiv)*
- **[ITDRBench: only 2 of 429 agent attempts contain a simulated breach](https://arxiv.org/abs/2612.18871)** — The benchmark puts identity-threat response agents against 11 simulated enterprise incidents in which they must stop an attacker and keep production services healthy. Agents often halted data exports only after records had already left, and some services failed under continued demand. *(arXiv)*

## YouTube & Video

- **[Matt Wolfe tests GPT-6.3 Astra and calls it far better than expected](https://www.youtube.com/watch?v=SNiOGPa752Q)** — A hands-on first look at OpenAI's GPT-6.3 Astra, adding an early practitioner verdict that the new model substantially exceeds expectations. *(YouTube — Matt Wolfe)*
- **[Anthropic's Model 7 story takes a turn as the company pushes back](https://www.youtube.com/watch?v=2W2P22d2h5I)** — Beyond AI News reports that the narrative around Anthropic's unreleased Model 7 has worsened and that the company is now responding to the criticism. *(YouTube — Beyond AI News)*
- **[Amodei calls for the US to hold its AI lead as the safety debate intensifies](https://www.youtube.com/watch?v=mHxzCg2gRKs)** — Bloomberg Technology reports that Anthropic CEO Dario Amodei is urging the US to keep its AI lead while the wider safety debate escalates. *(YouTube — Bloomberg Technology)*

## Hardware & Robotics

- **[US imposes worldwide export controls on backside-power EDA tools and process recipes](https://www.tomshardware.com/tech-industry/semiconductors/u-s-imposes-worldwide-export-curbs-on-backside-power-delivery-eda-tools-and-process-node-recipes-rules-hit-intels-overseas-fabs-and-tsmc-a16-customers)** — BIS created two new ECCNs covering EDA software (3D007) and technologies such as process recipes (3E005) for chips with backside power delivery, effective December 15. The rules apply outside the US and A:5 countries and reach Intel's overseas fabs in Israel and TSMC A16 customers relying on American EDA tools. *(Tom's Hardware)*
- **[Cloudflare signs an $8.6B seven-year CPU compute deal with an unnamed US AI lab](https://www.cloudflare.com/press/press-releases/2026/cloudflare-announces-86-billion-agreement-with-leading-ai-company/)** — The agreement covers $7.9B of dedicated single-tenant CPU compute plus a $750M+ pool of funds for cloud services, with roughly $2.3B of incremental capex expected. Some 45% of capacity arrives by the end of fiscal Q2 2027 and full deployment by year-end 2027. *(Cloudflare)*
- **[IIT unveils Kyon, a modular quadruped with two arms for emergency response](https://www.eurekalert.org/news-releases/1155760)** — The Italian Institute of Technology's human-centred mechatronics unit built a four-legged robot that can be fitted with wheels and two gripper arms, entirely in Italy. Field tests near Genoa showed gait adaptation on mud and rock with a 10 kg payload, and it can recover balance on three legs if one is damaged. *(EurekAlert (IIT))*
- **[Open-source VRAMShare lets Nvidia and AMD GPUs share memory in one PC](https://www.tomshardware.com/pc-components/gpus/devs-open-source-program-lets-nvidia-and-amd-gpus-share-vram-directly-in-one-pc-rtx-3080-and-radeon-rx-6800-xt-train-an-ai-model-20-percent-faster-by-skipping-system-ram-using-vramshare)** — The MIT-licensed Linux project uses dma-buf and small driver modifications so separate GPUs pool VRAM card-to-card instead of routing through system RAM. A paired RTX 3080 and Radeon RX 6800 XT trained a PyTorch model about 20% faster under DDP, and the tool also links Nvidia cards across five generations. *(Tom's Hardware)*
- **[WIRobotics to debut ALLEX-02 wheeled humanoid at CES 2027](https://www.prnewswire.com/news-releases/wirobotics-to-debut-allex-02-mobile-humanoid-at-ces-2027-302966177.html)** — The full-body mobile platform pairs the ALLEX upper body with a wheeled base, stands about 180 cm, weighs 120 kg and carries 52 degrees of freedom plus an enhanced-force-sensing hand. Research units are planned for South Korea and the US in 2027, with a production model in 2028. *(PR Newswire)*

## Tools & Startups

- **[Fish Audio releases Realtime1-Mini, an open-weight full-duplex voice model](https://fish.audio/realtime1-mini/)** — The 35B speech-to-speech model consumes live audio directly instead of chaining speech-to-text, a language model and text-to-speech, so it can handle full-duplex phone-call agents. Weights are on Hugging Face, existing OpenAI Realtime clients can connect by changing the base URL, and hosted pricing is $1.20 per conversation hour. *(Fish Audio)*
- **[Exa 3.1 upgrades its search API for agents with new embeddings and an objective field](https://exa.ai/blog/exa-3-1)** — Exa 3.1 adds an embedding model, an opt-in objective parameter describing the goal a search serves, and highlights that use 10-15% fewer tokens, over an index of 13.9 billion entities. Reported p50 latency falls 67% on Exa Lite and 39% on Exa Auto, at no extra cost and with no code changes. *(Exa)*
- **[Nico puts an AI desktop buddy in the corner of a macOS screen](https://nico.app/)** — The Mac app listens while you hold a key, looks at the screen only when a question needs it and marks answers directly on the display, remembering people and plans. It can turn a dropped PDF into a spreadsheet and asks before anything risky; free download with a 7-day trial, then $25/month or bring your own key. *(Nico)*
- **[ESTsoft opens a beta of ALagent, an installable Windows desktop agent](https://estsoft.ai/en/all/ai-agent-alagent-beta-launch)** — ALagent is a free-download Windows agent fronted by a pet character that handles PC research, documents and file organization, web tasks in a built-in browser and screen-based actions, with persistent task memory and scheduled automation. The beta masks passwords and API keys and restricts access to financial and banking sites. *(ESTsoft)*

## Italia AI Spotlight

- **[CDP and Exor's Vento back GraceX's enterprise AI memory in a €7M+ pre-seed](https://www.milanofinanza.it/news/cdp-ed-elkann-investono-nell-ai-di-gracex-2727514)** — Rome-based GraceX, founded by Keyless veterans Andrea Carmignani and Fabian Eberle, closed more than €7M co-led by United Ventures, Primo Capital and CDP Venture Capital, with Vento among the backers. It builds private enterprise memory that lets employees and agents query company knowledge without handing control to model vendors, and has run Llama 3 entirely on encrypted data. *(Milano Finanza)*
- **[Agent24 puts Italian-speaking voice agents into SMEs with Intesa Sanpaolo backing](https://italiaeconomy.it/agent24-a-bologna-lai-parla-italiano/)** — The Bologna startup founded by Emiliano Mari has 750+ companies on its platform and a €100k financing from Intesa Sanpaolo. It claims to be the first voice-agent platform with native SIP integration, targeting sub-400ms latency on Italian corporate telephony and data infrastructure. *(Italia Economy)*

## Money & Markets

- **[ClickHouse raises $500M Series E at a $25B valuation led by Goldman Sachs](https://techcrunch.com/2026/12/14/clickhouse-raises-500m-at-25b-valuation-from-goldman-sachs/)** — Growth Equity at Goldman Sachs Alternatives led the round for the database and observability vendor built for AI agent workloads, up from a $400M Series D at $15B in January. ClickHouse says it has more than 5,000 customers including Meta, Tesla, Cisco and Visa. *(TechCrunch)*
- **[Antares Nuclear raises $465M Series D at $4B as AI power demand climbs](https://techcrunch.com/2026/12/14/antares-nuclear-has-raised-935m-in-less-than-5-months-as-ai-power-demand-continues-to-rise/)** — The equity-plus-debt round led by Paradigm brings Antares to $935M raised in under five months. The fission startup builds small modular reactors of 100kW to 1MW for data center and military power, with a first commercial reactor planned for 2028. *(TechCrunch)*
- **[Kara raises $8.2M seed to cool AI chips with lab-grown diamonds](https://techcrunch.com/2026/12/14/kara-raises-8-2m-to-cool-ai-chips-with-lab-grown-diamonds/)** — Initialized Capital led the round, with angels Paul Graham, Matt Bellamy and Jason Miller. The Y Combinator startup grows synthetic diamond heat spreaders, which conduct heat roughly 5x better than copper, and is shipping samples with pilot agreements lined up. *(TechCrunch)*
- **[PulpoSemi raises $10.5M seed to cut AI processor power losses](https://techstartups.com/2026/12/14/startup-funding-news-today-december-14-2026-monzo-karman-industries-neion-bio-more/)** — ArcTern Ventures led the round for the Cork spin-out of Tyndall National Institute, with UMC Capital, Foothill Ventures, WakeUp Capital and Silicon Catalyst Ventures joining. Its power-regulation chiplets sit inside the processor package and claim 50%+ reductions in power-delivery losses. *(Tech Startups)*
