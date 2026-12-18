# Lux in Tenebris — AI dispatches · December 18, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 176 · https://luxintenebris.news/

## Lead Open Conjectures: Anthropic opens Claude Conjectures and up to $100M in grants for experimental validation

Anthropic released Claude Conjectures, an open catalog of about 270 candidate biology discoveries surfaced by teams of Claude agents scanning public genomic and protein data, drawn from tens of thousands of candidate hypotheses. It ships with a technical paper, a public version of its mgdb protein and DNA database as a Claude connector, and an open-source protein structure alignment tool called VIA-align. Researchers can apply for grants of up to $120k plus $100k in Claude credits, with the fund reaching up to $100 million as projects progress.

Source: [Anthropic](https://www.anthropic.com/conjectures)

## Top stories

### Mistral previews Mistral 5 Nano and Flash, open-weight models built with NVIDIA's Nemotron Coalition

Mistral 5 Nano (95B parameters, 7B active) and Mistral 5 Flash (422B, 24B active) ship under a modified-MIT 'Mistral Ecosystem Open-Weight 5' license, with Flash scoring 40.4 on the Artificial Analysis Intelligence Index. Preview API pricing runs $0.21 input and $0.60 output per million tokens for Flash, and $0.105 / $0.30 for Nano.

Source: [Mistral AI](https://mistral.ai/news/mistral-5/)

### Thinking Machines opens a limited preview of Inkling Interaction, a real-time voice and video model

The roughly 410B-parameter model listens, watches and speaks at once, can be interrupted mid-sentence, and hands longer tasks to background agents. US users can try a free web demo while developer API access stays waitlisted.

Source: [TechCrunch](https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/)

### Micron to invest $25B in Marcy, New York for its first US HBM advanced packaging site

The facility will hold roughly 300,000 square feet of cleanroom, start HBM output in 2031 and create about 18,000 jobs including 3,000 direct. Micron also agreed to lease cleanroom space at Wolfspeed's adjacent Marcy site for a packaging pilot line by 2028, backed by $1.2 billion in New York Green CHIPS credits.

Source: [Tom's Hardware](https://www.tomshardware.com/tech-industry/semiconductors/micron-announces-usd25-billion-hbm-packaging-facility-in-new-york-state-site-expected-to-begin-production-in-2031-create-18-000-jobs)

### Google releases EmbeddingGemma for Biomedicine, an open embedding model built on Gemma 4

The model puts X-rays, clinical notes and medical guidelines into one shared embedding space for retrieval with verifiable sources, and is aimed at private multimodal search and classification across text, images and single-cell data. Weights are available on Hugging Face, Kaggle and the Gemini platform.

Source: [Google](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/)

## Research & Papers

- **[REINFORCE-K stabilizes asynchronous RL with a KL penalty on unclipped importance sampling](https://huggingface.co/papers/2612.27713)** — The method adds a forward-KL penalty so the learner stays close to the probabilities the rollout engine recorded, covering both weight lag and kernel mismatch, and proves the penalty bounds importance-weight variance while keeping per-token updates unbiased. It gives the best held-out result on a 35B MoE model in long-horizon tool-calling agents, while a 9B dense model keeps training where a sample mask collapses. *(HuggingFace)*
- **[ESPA runs a 1.6T-parameter model on a laptop and a 748B model on a phone](https://huggingface.co/papers/2612.29160)** — It chunks inputs and spreads weights across the full memory hierarchy with hierarchical expert caching, incremental context reuse and fused retrieval, fitting a 1.6T model on a 24GB GPU laptop and a 748B model on a 12GB phone. It reports up to 15x faster decoding than oMLX, follow-up time-to-first-token cut from 3s to under 0.1s, and 6.3x less retrieved text. *(HuggingFace)*
- **[Joint Discrete Diffusion samples missing tokens with exact normalization from a frozen backbone](https://arxiv.org/abs/2612.29437)** — JoDD adds a roughly 100k-parameter linear-chain CRF head to a frozen diffusion backbone so missing tokens are sampled jointly with exact full-vocabulary normalization. Across four backbones it beats native decoding in half the steps (1.9x throughput) at matched token entropy, and human text-arena raters prefer it over a 1.7x slower finetuned model. *(arXiv)*
- **[Microsoft Research's Agensh 1.5 beats one long-running agent with 16 short-lived ones](https://x.com/omarsar0/status/2133599358574809354)** — Agensh 1.5 is a decentralized multi-agent coding harness with no orchestrator: agents claim sub-tasks, coordinate over Mattermost, merge code in a shared Gitea repo and are replaced once they declare themselves done. At a fixed 96 agent-hour budget, 16 agents reached 75.7% test pass at $2,140 per task on the hardest ProgramBench tasks, against 75.0% at $2,542 for v1.0. *(omarsar0 (X))*
- **[PEAR-Go cuts robot-agent training cost by over 80% and inference tokens by 78%](https://huggingface.co/papers/2612.29072)** — The post-training method splits demonstrations into short verifiable atomic tasks, discounts success only for reasoning beyond a per-turn allowance, and drops context in an action-aware way at inference. On LIBERO it raises success from 73.4% to 76.5%, and zero-shot RoboLab success from 20.4% to 26.8% at 80% fewer tokens. *(HuggingFace)*

## Open Source & Models

- **[Perplexity open-sources Hydra 1 Flash, a 321B research model, plus a multi-agent harness](https://www.marktechpost.com/2026/12/17/perplexity-releases-hydra-1-flash-a-321b-open-weight-research-model/)** — Hydra 1 Flash is a 321B-parameter MoE post-trained from GLM-5.3-Flash with RL for single- and multi-agent web research, released under MIT on Hugging Face alongside an Apache-2.0 Rust harness and CLI in which peers split work over a shared message board. It ranks first among open-weight models on Vals AI's Legal Research Bench v2. *(MarkTechPost)*
- **[Cloudflare releases Clef 2, an Apache 2.0 decision model that returns probabilities](https://x.com/DeepLearningAI/status/2133691693446611327)** — Clef 2 is an open-weights mixture-of-experts decision model that answers up to 64 predefined questions per request in a single pass, returning calibrated probabilities instead of generating tokens. Cloudflare's own evaluation has it leading 9 of 12 tasks while trailing rivals such as Bison 1 on tool retrieval, and weights are on Hugging Face with Ollama and llama.cpp support. *(DeepLearning.AI (X))*
- **[Kling 4.5 video generation now runs inside Hermes Agent via the Nous Portal](https://x.com/NousResearch/status/2133667947591979184)** — Nous Research added Kling 4.5 to Hermes Agent through its portal, letting the open agent call a frontier video model from inside its toolchain. *(Nous Research (X))*
- **[IDEdit keeps a subject's identity intact while editing video](https://x.com/_akhaliq/status/2133459549306941766)** — A new paper posted to Hugging Face introduces IDEdit, a post-training method for identity-preserving video editing, shared with demo clips. *(_akhaliq (X))*
- **[Apriel Agent Preview post-trains an open enterprise agent on about 12,500 GPU-hours](https://huggingface.co/papers/2612.25636)** — Built from google/gemma4-26B-A4B-it with an agentic task-generation pipeline that targets verifiable capability gaps at controlled difficulty, it beats Gemma on single- and cross-application workflows and exceeds a peer-sized and a much larger Western open-weight model on workflow automation, enterprise operations and customer-service benchmarks. Released under MIT. *(HuggingFace)*

## Hardware & Robotics

- **[SK hynix links device physics to 16-Hi HBM serving performance at IEDM 2026](https://news.skhynix.com/en/hbm-stco-in-iedm-2026/)** — With Georgia Tech, SK hynix presented a system-technology co-optimization platform that connects device-level physics to HBM stacks and LLM serving, simulating Llama-3.1-70B on two H200 GPUs. AOS 3D DRAM-based HBM improved token throughput per joule by up to 22% for latency-sensitive services, while an FeRAM-based variant reached 6.28 tokens/J, 2.3x the baseline, for large free-tier workloads. *(SK hynix Newsroom)*
- **[AMD, HPE and Schneider Electric publish a Helios reference design up to 246 kW per rack](https://blog.se.com/datacenter/2026/12/17/from-rack-scale-ai-to-operational-capacity-why-ai-infrastructure-must-move-as-one-system/)** — Schneider detailed a validated infrastructure design for the AMD Helios rack-scale platform, covering AI rack densities up to 246 kW and greenfield AI factories up to 10.44 MW of IT capacity with CDU-based direct liquid cooling. HPE's Helios AI Rack integrates 72 AMD Instinct MI455X GPUs with EPYC 'Venice' CPUs and Pensando networking. *(Schneider Electric Blog)*
- **[Seres' AIROB unveils Brio, a consumer quadruped pitched as a physical AI assistant](https://cnevpost.com/2026/12/17/seres-robotics-brand-airob-unveils-brio/)** — The wheeled-leg quadruped has two small display 'eyes' and ByteDance Doubao models handling multimodal reasoning between on-device and cloud compute. Seres disclosed no detailed specs, pricing or launch timeline. *(CnEVPost)*
- **[Indian Army and General Autonomy unveil TAARA, a 23-DoF bipedal humanoid](https://freshweights.com/launch/taara-indian-army-and-general-autonomy-unveil-a-bipedal-humanoid/)** — The 1.43 m, 60 kg robot has 23 degrees of freedom, a 10 kg payload and 3-4 hours of runtime on swappable batteries, shown at Army House for Vijay Diwas. No induction or operational contract was announced. *(Fresh Weights)*
- **[CoolIT plans to more than double its workforce as AI datacenter cooling demand grows](https://datacentre.ca/2026/12/17/coolit-plans-to-more-than-double-its-workforce-as-ai-cooling-demand-grows/)** — Calgary-based CoolIT, owned by Ecolab since a $4.75 billion acquisition in July, grew headcount over 60% to more than 800 in 2026 and expects to more than double it in 2027. Its CHx500 coolant distribution units fit four per rack and can remove 2 MW of heat. *(DataCentre.ca)*

## Tools & Startups

- **[Claude voice mode can now run tasks, dictate in 60 languages and translate live](https://techcrunch.com/2026/12/17/claude-will-now-let-you-trigger-tasks-and-write-emails-by-voice/)** — The update lets users trigger tasks such as building a presentation or editing a spreadsheet and keep talking while it works, adds app-wide dictation in 60 languages with Quick Write for drafting and restyling messages, and brings live spoken translation in beta on iOS and Android. Voice mode now covers 50 languages, up from 15. *(TechCrunch)*
- **[Lovable now lets users vibe-code native iOS and Android apps](https://techcrunch.com/2026/12/17/lovable-now-lets-you-vibe-code-native-ios-and-android-apps/)** — The expansion covers prompt-based app and backend generation, device testing and app store submission via Expo and React Native on all subscription plans. The first mobile app is free up to 20 credits through year end. *(TechCrunch)*
- **[Suno launches Spin, prompt-free remixing of AI music](https://techcrunch.com/2026/12/17/sunos-new-spin-feature-lets-users-remix-ai-music-without-writing-prompts/)** — Spin lets users adjust instruments, tempo, style and lyrics with sliders and presets instead of writing prompts, backed by Suno's v6 models. It ships on iOS and Android to all users with a separate Spin allowance. *(TechCrunch)*
- **[Meta opens its Muse Realtime Voice speech-to-speech model to developers](https://techcrunch.com/2026/12/17/metas-muse-wants-to-be-the-voice-of-your-app/)** — Muse Realtime Voice, which already powers the Muse assistant, is now in Meta's API for low-latency voice agents with more than 200 preset voices adjustable for personality and style. *(TechCrunch)*
- **[DeepSeek Harness plugin pack adds Kanban, handoff, sidecar and YAML workflows](https://lukstei.com/dsh-plugins/)** — The plugin pack runs several coding agents in parallel, adding a Kanban board, a focused session workspace, git review, sidecar agents and deterministic YAML workflows and schedules. The Show HN post reached 55 points. *(Hacker News)*

## Money & Markets

- **[Crux raises $100M Series C to help finance energy for the AI buildout](https://techcrunch.com/2026/12/17/crux-raises-100m-series-c-to-help-finance-energy-for-the-ai-buildout/)** — G2 Venture Partners and CalSTRS led the round, with Acrew Capital, Andreessen Horowitz and Lowercarbon Capital among the participants. The platform uses AI-native agents for tax-credit and project finance deals that bank the power AI data centers need. *(TechCrunch)*
- **[Ellipsis Health raises $70M Series B to build an AI clinical operating system](https://pulse2.com/ellipsis-health-raises-70-million-series-b-to-build-ai-clinical-operating-system)** — CVS Health Ventures and Salesforce co-led the round, with Khosla Ventures participating. Its Sage care manager calls and texts patients to close care gaps for health plans and systems. *(Pulse 2.0)*
- **[Kira raises $35M to make schoolwork harder to cheat on with AI](https://fortune.com/2026/12/17/andrew-ng-kira-35-million-series-b-ai-schools-chatbot-pasinetti/)** — The Series B was led by NEA and Solari Capital, with Pearson Ventures, ECMC, AI Fund and Alumni Ventures participating. Kira says ARR grew fivefold in eight months. *(Fortune)*
- **[Formula 1 and DeepMind veterans launch Vertical with $15M to build an autonomous engineer](https://tech.eu/2026/12/17/formula-1-and-deepmind-veterans-launch-vertical-with-15m-to-build-an-autonomous-engineer/)** — Founders Fund and Creandum led the seed, with Gigascale Capital, Hedosophia, House Capital, Liquid 2 Ventures and Seven Stars joining. The London lab exits stealth with agents that run full engineering cycles - design, simulation, validation - for aerospace, defense, fusion and robotics. *(Tech.eu)*
- **[Solid raises $6M seed to run company workflows with autonomous agents](https://www.globenewswire.com/news-release/2026/12/17/3423370/0/en/solid-raises-6m-seed-to-deliver-autonomous-business-operations.html)** — Glasswing Ventures and Runa Capital co-led, with angels from OpenAI and Nvidia. Each agent gets its own machine, accounts and an approved budget to run end-to-end business operations. *(GlobeNewswire)*
