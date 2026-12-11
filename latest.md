# Lux in Tenebris — AI dispatches · December 11, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 169 · https://luxintenebris.news/

## Lead Frontier Pause: Anthropic delays its next frontier model's pretraining over weight-theft risk

In an update to its August Risk Report, Anthropic upgraded automated AI R&D risk from low to uncertain, saying no frontier developer — itself included — can currently stop well-resourced actors from stealing model weights. It confirmed it has pushed pretraining of its next frontier model to January while it hardens weight security; catastrophic misalignment risk stays low but has risen since August.

Source: [Anthropic](https://www.anthropic.com/news/risk-report-updates)

## Top stories

### DeepSeek targets a roughly $250B valuation in a Shanghai IPO

DeepSeek aims to file listing documents for a Shanghai debut by early February 2027, per Reuters — close to 3x its last private mark and roughly 250x its reported $1B annualised revenue. It comes two months after a reported $15B round.

Source: [Tech Startups (Reuters)](https://techstartups.com/2026/12/10/deepseek-eyes-250-billion-ipo-valuation-just-two-months-after-raising-15-billion/)

### SpaceX wins Arizona zoning for a $50B, 6-gigawatt Colossus 3 campus

The Cochise County planning commission voted 7-2 for a nine-building, 4.4-million-square-foot campus that would draw up to 6 GW plus 24 GWh of on-site batteries, after a nearly ten-hour hearing where residents booed the approval. SpaceX pledged $3.6B for substations and transmission but still needs a binding development agreement with the county.

Source: [Tom's Hardware](https://www.tomshardware.com/tech-industry/data-centers/spacex-wins-vote-for-controversial-usd50-billion-6-gigawatt-colossus-3-ai-data-center-in-arizona-despite-huge-public-opposition-residents-boo-approval-after-nearly-10-hour-hearing-which-saw-concerns-raised-over-water-power-and-wildlife)

### Nvidia warns that export-control fines could be material

In its delayed 10-Q, Nvidia said it is reviewing certain Taiwan deliveries of controlled products involving one customer and will self-report any violations, adding that penalties are reasonably possible and could be material. The disclosure follows indictments tied to alleged chip smuggling to China, including 130 B300 systems at issue in a Taiwanese prosecution.

Source: [Tom's Hardware](https://www.tomshardware.com/tech-industry/policy/nvidia-warns-it-may-face-export-control-fines-over-shipments-to-taiwan-customer-company-vows-to-self-report-any-violations-says-penalties-reasonably-possible-and-could-be-material)

### Google DeepMind unveils AlphaFold Kinome, a model of the cell's signalling switches

AlphaFold Kinome predicts how kinases flip molecular switches inside cells, covering the more than 95% of phosphorylation sites whose responsible kinase is still unknown. DeepMind frames it as a step toward a virtual cell.

Source: [GoogleDeepMind](https://x.com/GoogleDeepMind/status/2131026645905551768)

## Research & Papers

- **[OpenAI and Ligo test whether AI can reconstruct proteins from raw cryo-EM data](https://openai.com/index/reconstructing-molecular-structures-with-ai)** — CryoAnalysisBench packs 100 cryo-electron microscopy tasks to check whether a model can get from raw images to a molecular map. GPT-6.2 Astra matched experts on some of the simpler structures but did not clear the full benchmark, even after writing its own conversion software. *(OpenAI)*
- **[LoopBit: sub-2-bit looped models whose loops learn to refine](https://arxiv.org/abs/2612.15928)** — Distills a dense checkpoint into a shared ternary core plus a 16-bit low-rank correction reinitialised from the previous pass's quantization error, with no looped pretraining. The 1.42 GB Qwen3.5-4B build is 5.9x smaller than bf16 and beats a 1.30 GB unlooped ternary model by 1.9 points on the thinking-mode average and 3.8 on AIME. *(arXiv)*
- **[GUIDE rewrites speculative drafts from the first wrong line, not the whole span](https://arxiv.org/abs/2612.16051)** — An LLM judge decides whether a draft contains a usable wrong line and regeneration starts there instead of masking the draft wholesale. On all 1,319 GSM8K test problems it reaches 62.3% versus 55.0% for SpecRef at equal token counts, and breaks 26 correct drafts instead of 112. *(arXiv)*
- **[Video-CER learns grounded video understanding from answers alone](https://arxiv.org/abs/2612.16076)** — During GRPO training the policy cites video segments and a frozen scorer rewards sufficiency and necessity, so temporal grounding emerges without any temporal annotations. It improves grounded VideoQA, temporal grounding and general VideoQA. *(arXiv)*

## Open Source & Models

- **[Tether's QVAC opens TranscribePsy2 speech models under Apache 2.0](https://huggingface.co/blog/qvac/transcribepsy2)** — A 0.6B model covering 25 European languages plus a 254M eight-language variant, reporting 19% fewer English errors and 17% fewer multilingual errors than NVIDIA Parakeet-TDT-0.6B-v3 on Open ASR Leaderboard sets. Ships as NeMo and TensorRT checkpoints plus 4-bit to 16-bit GGUF for on-device use. *(Hugging Face Blog)*
- **[ColdWeight fits a 35B reasoning model into a single 37.9 GB CPU file](https://huggingface.co/blog/FINAL-Bench/a-35b-reasoning-model-that-answers-on-a-plain-cpu)** — POCKET-Darwin-35B-ZTC-ColdWeight is 66% smaller than the 112.8 GB full-precision build, scores 88.89 on GPQA Diamond and runs with no GPU at all. A public CPU-only Space serves it without sign-up and the weights are Apache 2.0. *(Hugging Face Blog)*
- **[Nanbeige4.3-3B pairs a 524K context with a 3B dense backbone](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)** — A looped transformer built from Nanbeige4.2-3B with on-policy distillation from a 33B teacher then reinforcement learning, released under Apache 2.0 with a non-thinking mode for low-latency local use. The 41-benchmark table, including Terminal-Bench 2.1 at 68.57, is vendor self-reported and not yet independently reproduced. *(Hugging Face)*

## YouTube & Video

- **[Nvidia's Jensen Huang returns to Capitol Hill for a closed-door hearing](https://www.youtube.com/watch?v=PyVOMp0oKJ0)** — Lawmakers pressed the Nvidia CEO on the company's business and export posture in a session Bloomberg Technology framed as a return engagement in Washington. *(YouTube — Bloomberg Technology)*
- **[AI data center boom hits growing roadblocks](https://www.youtube.com/watch?v=Bl3CLIRTQXs)** — Bloomberg Technology reports mounting financing and siting obstacles, treating the paused Anthropic-linked buildout as part of a pattern rather than an isolated setback. *(YouTube — Bloomberg Technology)*

## Hardware & Robotics

- **[Nscale pauses its 8-gigawatt West Virginia campus for Anthropic over financing](https://techcrunch.com/2026/12/10/nscales-anthropic-data-center-on-hold-as-nvidias-austerity-bites/)** — Nscale began a managed ramp-down at the Monarch Compute Campus as project financing slipped, with the pause likely to run into 2027. Nvidia, a frequent backstop for such deals, is rethinking its financing strategy and warning that neocloud partners face capital-raising and power-delivery delays. *(TechCrunch)*
- **[UBTECH and China Telecom's terminal arm target 100,000 humanoids in carrier stores](https://www.humanoidmegahub.com/news/china-telecom-ubtech-humanoid-robots)** — A three-year agreement would put the Xiao You humanoid, built on the U1 Pro platform, into more than 10,000 China Telecom stores, with stated goals of 100,000 humanoids and 1 million home companion robots through the channel. The figures are targets rather than contracted orders. *(HumanoidMegaHub)*
- **[Black Forest Labs acquires Zurich's mimic robotics to build a hardware division](https://whyhumanoid.com/news/daily/2026-12-10/)** — More than 60 staff join a new Black Forest Labs Robotics unit combining world-action models with robot hardware, control and industrial deployment. The company says it will offer complete systems to manufacturers alongside open weights, APIs and enterprise products; no purchase price was disclosed. *(Why Humanoid?)*
- **[Horizon Robotics trains HWM-0 mostly on 98,000 hours of human video](https://technode.com/2026/12/10/horizon-robotics-unveils-hwm-0-world-model-trained-largely-on-human-video/)** — The robot foundation world model combines task understanding, physical-change prediction and action generation, trained on roughly 107,000 hours across 15 embodiments. It reports a 75.75% average task-progress score on eight real-robot DROID tasks, with demonstrations including hanging clothes. *(TechNode)*
- **[CoreWeave proposes a 192.5 MW campus on a former Florida steel mill](https://www.coreweave.com/news/coreweave-joins-fontainebleau-digital-and-warfield-18-on-planned-development-in-indiantown-florida)** — The Indiantown project would sit on a 146-acre EPA-designated Superfund site, working with Fontainebleau Digital and Warfield 18 under the name Project Growler. It uses closed-loop air cooling and remains subject to local approvals and a Florida Power & Light agreement. *(CoreWeave)*

## Tools & Startups

- **[Kilo Desktop runs several coding agents side by side in one window](https://www.producthunt.com/products/kilocode)** — The desktop workspace offers 500+ models at provider rates or a local model, plus native access to Anaconda's 19,000 vetted packages. It topped Product Hunt on December 10 with 351 upvotes. *(Product Hunt)*
- **[Meta wires Muse into Adobe, HubSpot, Xero and Zendesk](https://techcrunch.com/2026/12/10/muse-now-integrates-with-adobe-hubspot-and-more-business-platforms/)** — New integrations let the agent pull and act on data across sales, operations and marketing platforms. Meta also began testing Muse inside Meta One professional plans starting at $14.99 a month, with higher limits and team access. *(TechCrunch)*
- **[Instinct puts its agent inside Google Messages with RCS](https://techcrunch.com/2026/12/10/instinct-brings-its-ai-agent-to-google-messages-with-rcs-support/)** — The deal gives Instinct a default presence on both iPhone and Android messaging apps, starting in the U.S. with global support planned, and keeps the same connected accounts, tasks and memory across apps. *(TechCrunch)*
- **[Bond collapses email, Slack and meeting notes into one to-do list](https://www.producthunt.com/products/bond-12)** — The AI work manager consolidates messages and meetings into a prioritised task list, preps users for meetings and hands follow-ups to agents or teammates. It placed second on Product Hunt for December 10 with 317 upvotes. *(Product Hunt)*
- **[Encore lets coding agents ship infrastructure into your own cloud](https://www.producthunt.com/products/encore-3)** — The agent adds infrastructure as code, tests it against real infrastructure locally, then deploys to AWS or GCP inside the customer's own account without writing Terraform. *(Product Hunt)*

## Italia AI Spotlight

- **[Rendera launches an AI production platform built around a director-led assistant](https://forbes.it/2026/12/10/rendera-piattaforma-ai-produzione-audiovisiva/)** — The Milan startup's Repilot carries a project from storyboard and 3D pre-visualisation through video generation and final editing, with creative direction left to the director. Its in-house studio has already produced a full-AI AutoScout24 spot that aired on Sky, Prime Video and YouTube, plus work for Missoni and Infasil. *(Forbes Italia)*
- **[Sintropy.AI lets any factory build an AI digital twin from its own sensors](https://comunicati.iki.it/startup-e-innovazione/dopo-il-software-lai-programma-la-fabbrica-sintropy-ai-lancia-sintropy-industry-per-permettere-a-tutte-le-aziende-di-digitalizzare-i-propri-stabilimenti/)** — Plants buy the company's Italian-made sensors, fit them to existing machines and get an AI-generated twin plus TARS, a natural-language assistant for energy and production questions. It is targeting food manufacturing first, positioning itself as the Lovable of industrial IoT. *(Iki.it)*
- **[ComoNExT picks five startups from 44 applications for a 12-month incubation](https://www.ciaocomo.it/2026/12/10/dallintelligenza-artificiale-al-riciclo-tessile-cinque-nuove-startup-entrano-in-comonext/350039/)** — Each venture gets a voucher of up to €20,000 from the Como-Lecco Chamber of Commerce and the Lomazzo hub. Winners include SCANOPY, which applies computer vision to fruit growing, and NEOVERSE's AURA, which turns a single photo into a multilingual interactive avatar already used in museums and schools. *(CiaoComo)*

## Money & Markets

- **[Rogo raises $400M Series E at a $3.75B valuation](https://techcrunch.com/2026/12/10/ai-fintech-rogo-hits-3-75b-valuation-8-months-after-its-last-mega-raise/)** — Bessemer and General Catalyst co-led, with Sequoia, Khosla, Thrive, Kleiner Perkins, Sapphire and Pershing Square participating. The AI financial-analysis vendor for investment banks says it passed $100M ARR, up roughly 6x since January, across 500+ firms — eight months after a $160M Series C at a reported $2B. *(TechCrunch)*
- **[Conduct raises $100M at a $1.35B valuation led by Iconiq](https://techcrunch.com/2026/12/10/palantir-alums-hit-1-35b-valuation-betting-on-what-ai-coding-tools-miss/)** — The Palantir-alumni startup jumped 4.5x from a $300M valuation less than six months ago, with Index Ventures and Creandum participating. Its AI reads legacy code, configurations and documentation so enterprises such as Rio Tinto, DHL and Daimler Truck can plan ERP modernisation before coding starts. *(TechCrunch)*
- **[Runlayer raises $90M Series B from Iconiq, Satya Nadella and Mustafa Suleyman](https://techcrunch.com/2026/12/10/runlayer-nabs-90m-from-iconiq-satya-nadella-and-mustafa-suleyman/)** — The round values the enterprise agent-security startup at $850M and drew angels including Microsoft's CEO and AI chief plus Jeff Weiner, alongside Headline, Khosla and Felicis. It governs agent identities, permissions and audit logs on top of MCP servers with a catalog of 18,000+ connectors; $132M raised in a year. *(TechCrunch)*
- **[Ascertain raises $24M strategic round for agentic healthcare administration](https://techstartups.com/2026/12/10/health-tech-startup-ascertain-raises-24m-to-automate-healthcares-administrative-workflows-with-agentic-ai/)** — Deerfield Management and Alive VC co-led the financing for a startup that pairs agentic AI with human operators on prior authorisations, referrals, eligibility checks and document intake. It claims a 95% cut in prior-auth submission time across 100+ clinics and has processed more than 350,000 cases; valuation was not disclosed. *(Tech Startups)*
