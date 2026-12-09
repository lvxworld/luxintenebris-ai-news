# Lux in Tenebris — AI dispatches · December 9, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 167 · https://luxintenebris.news/

## Lead IMAGE EDITING, REBUILT: Google ships Nano Banana 3 with a rebuilt image editor in Gemini

DeepMind's new image model works step by step: isolating objects, splitting a scene into layers, transparent backgrounds, consistent characters across turns, HEX colour and font control, and exports up to 8K. It is live in the Gemini app, Search, AI Studio and the paid API at $0.034 per image — unchanged from Nano Banana 2.1 — with SynthID and C2PA on every output.

Source: [Google](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/)

## Top stories

### OpenAI's models found a .NET vulnerability that Microsoft has now patched

Codex, Daybreak and Searchlight worked with security researchers to locate a serious flaw in the .NET Framework and trace its impact on Exchange and SharePoint, verifying the exploit in the lab before disclosure. Microsoft has issued the patch.

Source: [@OpenAI](https://x.com/OpenAI/status/2130429982266843333)

### Meta ships Muse Ember 1.1 at roughly half the cost per task

The small model is billed as smarter on agents, coding and multimodal work while costing $0.077 per task on Artificial Analysis against $0.116 for Ember 1.0. Cached input reads drop 50%, output tokens 30%, the long-context premium is removed, and the model is free through December 15 on Muse Code and the Meta Model API.

Source: [Meta AI](https://research.meta.ai/blog/muse-ember-1-1)

### Canva launches Cora, one agent across its whole visual suite

Cora takes on whole projects rather than single tasks — presentations, docs, sheets, whiteboards, websites, video and social posts — replacing a dozen task-specific assistants with one agent. It rolls out to Free and Pro users in stages, and Canva says the rebuild cut its AI delivery costs by up to 95%.

Source: [TechCrunch](https://techcrunch.com/2026/12/08/canva-launches-cora-a-new-ai-assistant-after-layoffs-and-slowing-growth/)

### Overland AI raises $360M at a $1.5B valuation for driverless military vehicles

Benchmark led the round, taking total funding to about $500M including roughly $60M of venture debt. OverDrive drives off-road vehicles without GPS and is deployed with the US Army, Marine Corps and special operations on contracts worth more than $230M.

Source: [GeekWire](https://www.geekwire.com/2026/overland-ai-raises-360m-to-hit-1-5b-valuation-as-it-plans-new-factory-for-autonomous-military-vehicles/)

## Research & Papers

- **[EconSecBench finds every frontier model loses money on business requests](https://arxiv.org/abs/2612.12320)** — The 48-scenario benchmark runs 2,880 agent-environment episodes across ten models on benign and adversarial business tasks. All ten lost money under adversarial interaction, at loss rates from 5.6% to 74.3%, and nine of ten also lost money in the genuine settings. *(arXiv)*
- **[Dolos hides prompt injections inside images behind an attacker-chosen trigger](https://arxiv.org/abs/2612.11588)** — The adversarial image lies dormant until its trigger phrase appears, then hijacks the agent. A defender who holds the image, knows it is malicious and queries the target model directly recovered the payload in only 6% of cases, against 77-81% for plain-text attacks. *(arXiv)*
- **[BLADE cuts N:M compression search to a fraction of the GPU cost](https://arxiv.org/abs/2612.12170)** — The method recasts whole-model pruning as block-local Gumbel-softmax mask searches trained against dense-model outputs, so each block absorbs upstream error. It matches MaskLLM's 2:4 accuracy with about 26x less GPU memory and 49x fewer GPU-hours, and at 4:8 beats the strongest baseline by 2-3.5 points on every model. *(arXiv)*
- **[DejaVuBench: agent memory does not survive ultra-long horizons](https://huggingface.co/papers/2612.10884)** — Six task suites push single runs to 6-35M new tokens, far past a 1M-token context. Across nine frontier and open-weight models, external memory cut exploration cost without lifting task success, and memory-based self-improvement failed to beat independent sampling. *(Hugging Face papers)*
- **[AutoSim has coding agents write readable physics simulators from raw measurements](https://arxiv.org/abs/2612.11280)** — Programmatic regression replaces black-box fitting with programs an agent writes, runs and revises against data. AutoSim had the lowest median prediction error on 9 of 20 physical datasets, and an audit found the generated solvers readable, executable and editable. *(arXiv)*

## Open Source & Models

- **[BLIP-3D opens the recipe, data and weights for unified 3D generation](https://x.com/_akhaliq/status/2130220256451084794)** — One 3D diffusion transformer, conditioned on dense visual plus vision-language features, handles text-to-3D, image-to-3D and multi-view-to-3D. The release ships 1.92M training-ready assets, per-part material descriptions, code and weights under a non-commercial licence; annotators preferred it in 60% of image-to-3D and 67% of text-to-3D comparisons. *(@_akhaliq)*
- **[Nous Research takes Hermes Agent out of beta at 1.0.0](https://x.com/NousResearch/status/2130395444509323555)** — Version 1.0.0 unifies local machines, remote servers and Hermes Cloud with multi-machine group chats, permissioned desktop access for cloud agents and local-to-cloud migration. Prompt caching cuts API spend about 15%, and the installer update is roughly 50x faster. *(@NousResearch)*
- **[WorldBind paints world coordinates as colour to fix 4D scene composition](https://x.com/_akhaliq/status/2130428108163719498)** — The model takes paired RGB and XYZ inputs so shared world coordinates link the guidance video to each reference image, and trains only on monocular video through cross-time reprojection. One model covers six tasks, beats specialised methods on camera retargeting and motion editing, and an LLM agent helps author scenes in Blender. *(@_akhaliq)*

## YouTube & Video

- **[Bloomberg: AI breakthroughs are outpacing digital security defenses](https://www.youtube.com/watch?v=Z2oHGckkaks)** — A Bloomberg Technology segment on how fast capability gains are creating new threats to digital security infrastructure. *(YouTube — Bloomberg Technology)*
- **[Bloomberg: Amazon's warehouse robot revolution is just beginning](https://www.youtube.com/watch?v=WeHaVY7zSWE)** — Bloomberg Technology looks at Amazon's expanding warehouse robotics program and argues the automation push is still early. *(YouTube — Bloomberg Technology)*

## Hardware & Robotics

- **[SK hynix weighs putting inference math on the HBM base die](https://www.chosun.com/english/industry-en/2026/12/08/Z7J2XZLWAZCEJGCB5CIKRMKJSI/)** — Industry sources say the next-generation design would handle simple multiply-accumulate operations in memory while the GPU keeps the complex work, with commercialization targeted around 2030. Software compilers and a standard programming model are named as the prerequisites. *(Chosun Ilbo)*
- **[CXMT starts HBM3E mass production with yields estimated near 25-40%](https://xenospectrum.com/en/cxmt-hbm3e-yield-customer-shipments/)** — DIGITIMES, citing a Morgan Stanley note, puts the November start at roughly 40% initial yield; Nomura estimates final-inspection yield near 25%. Customer qualification and shipment volumes for Chinese HBM remain unconfirmed. *(XenoSpectrum)*
- **[NVIDIA claims up to 10x per-GPU throughput on Vera Rubin for coding agents](https://developer.nvidia.com/blog/scale-coding-agents-with-amazon-ergo-on-nvidia-vera-rubin-and-nvidia-blackwell/)** — Early SGLang benchmarks put Amazon's 1.1T-parameter Ergo at up to 89,500 tokens per second per GPU on Vera Rubin NVL72, against 58,500 on GB300 NVL72. NVIDIA's own figures hold only at the high-interactivity end of the workload. *(NVIDIA Technical Blog)*
- **[Tensor Robocar reaches series production in Vietnam with eight Thor chips aboard](https://robotics.world/news/tensor-robocar-production-vinfast)** — The first production-grade Level 4 Robocars came off VinFast's Hai Phong line after a November 28 start of production, with indoor and outdoor sensor calibration before shipping. The vehicle carries eight Blackwell-based DRIVE AGX Thor chips, five lidars, 17 cameras and six radars, with UAE deliveries planned for early 2027. *(Robotics.world)*
- **[Johns Hopkins humanoid works an eight-hour shift without overheating](https://robotics.world/news/jhu-beat-it-humanoid-eight-hour-test)** — A thermally aware controller plus a safety filter let the physical robot finish 17 tasks across eight hours without falling or cooking a motor, by combining learned body dynamics with a physics-based thermal model and a conformal-prediction deployment monitor. *(Robotics.world)*

## Tools & Startups

- **[Meta brings its personal agent Muse to the EU](https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/)** — Muse runs on the Muse Spark model and is available to users 18+ on iOS, Android and muse.ai, with local connector partners for shopping and booking. Every user gets an isolated cloud VM, and actions require approval before they run. *(Meta)*
- **[QuickBooks arrives inside Claude as an approved-action plugin](https://claude.com/resources/articles/intuit-quickbooks-in-claude)** — The MCP plugin sets up books, categorizes transactions, reconciles accounts and pulls profit-and-loss reports in conversation, proposing changes the user approves before they post. It and a companion Intuit Accountant Suite plugin are US-only for now. *(Anthropic)*
- **[Roblox starts rolling Build out to US players](https://about.roblox.com/newsroom/2026/12/scaling-build-for-the-us-and-beyond)** — Build turns a typed idea into a playable game, and on mobile players can point at objects, sketch layouts or talk to agents while walking through the world they are building. The US rollout is staged, with global availability planned for 2027. *(Roblox)*
- **[NOFire opens a control room for governing agents in production](https://www.nofire.ai/newsroom/control-room-brig-enterprise-launch)** — Announced at Black Hat Europe, Control Room centralizes permissions, human approvals, audit trails and outcome verification, while Brig Enterprise gives each agent an isolated sandbox whose restrictions are enforced outside the agent itself. Private beta, built on NOFire's Apache-2.0 Brig sandbox. *(NOFire)*
- **[Concept exits stealth with Operator, an agent you hire for a job](https://concept.dev/blog/introducing-operator)** — Operator onboards like a new hire — job description, first-month goals, Slack and email access — and works on what matters to the business instead of waiting for assignments. It runs on Concept's Opera-1 model, and the launch came with an $18M seed led by Andreessen Horowitz. *(Concept)*

## Italia AI Spotlight

- **[Cato reaches 175 clients and €1M ARR reading Italy's public tenders](https://startupitalia.eu/startup/ora-la-burocrazia-delle-gare-dappalto-puo-essere-affrontata-con-lai-cato-e-come-se-fosse-un-collega-quasi-200-le-aziende-che-ci-hanno-scelto/)** — Founded in September 2025, the Milan startup uses AI to read procurement notices and help companies prepare bids. After a €6M round in September it reports about 175 clients and €1M in ARR, and is studying expansion into markets such as Germany. *(StartupItalia)*
- **[DRIMZ AI signs a multi-year AI partnership with the Prato Nevoso ski resort](https://startupitalia.eu/tech/prato-nevoso-intelligenza-artificiale/)** — The Genoa startup will build digital infrastructure linking data, processes and business functions across the Piedmont resort, covering joint R&D, proprietary technology and staff training from the 2026-2027 season. *(StartupItalia)*
- **[Sardinia's Xference wins the ANGI innovation award for private inference](https://theintelligent.it/tecnologia/2026/la-startup-sarda-xference-vince-loscar-dellinnovazione-angi-linfrastruttura-di)** — Cagliari-based Xference took the Premio ANGI — Oscar dell'Innovazione in the space technologies and enterprise AI category for an inference stack that runs only in certified Italian data centres, with an on-premise option. It previously raised a €700K pre-seed. *(The Intelligent)*
- **[Now Vision lands in Cemex Ventures' Top 50 ConTech list](https://www.italiaoggi.it/economia-e-politica/now-vision-tra-le-top-startup-globali-innovazione-nei-cantieri-ckqcy765)** — The Pescara startup's agents compare 360-degree site images against plans, cost estimates and schedules, cutting reporting time by up to 80%. It follows a €2M pre-seed led by Techshop Capital with CDP Venture Capital. *(ItaliaOggi)*

## Money & Markets

- **[Mecka raises $126M at $1.4B, two months after its Series B](https://techcrunch.com/2026/12/08/robotics-startup-mecka-raises-126m-at-1-4b-valuation-just-2-months-after-last-round/)** — Lightspeed led the Series C for the New York company, which sells egocentric video and sensor data for training humanoid robots and industrial machinery models to major AI labs. It says it passed $100M in annualized run-rate revenue and expects $300M by year-end. *(TechCrunch)*
- **[White Circle raises $60M at a $500M valuation for real-time agent supervision](https://tech.eu/2026/12/08/white-circle-raises-60m-at-a-500m-valuation-to-build-a-control-layer-for-ai/)** — DST Global Partners led the Series A for the Paris company, less than seven months after its seed. Its model-agnostic layer red-teams models and checks every message and tool call against a customer's own rules while agents run; Lovable already uses it in production. *(Tech.eu)*
- **[Epana launches with $118M to hunt durable remissions in autoimmune disease](https://www.fiercebiotech.com/biotech/lilly-backed-autoimmune-biotech-epana-launches-118m)** — Dimension Capital, Perceptive Advisors and Hummingbird Ventures led the Series A for the San Francisco biotech, which uses AI and proprietary data to target autoimmune and chronic inflammatory conditions while leaving healthy immune cells alone. *(Fierce Biotech)*
- **[Reflexivity raises $52M Series C led by the London Stock Exchange Group](https://www.globenewswire.com/news-release/2026/12/08/3416937/0/en/reflexivity-raises-52-million-series-c-led-by-lseg.html)** — The round roughly doubles the New York startup's $30M Series B and grants LSEG exclusivity against direct financial-data competitors. Its AI research agents for trading desks sit on a proprietary knowledge graph mapping millions of company, supply chain and market relationships. *(GlobeNewswire)*
