# Lux in Tenebris — AI dispatches · December 10, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 168 · https://luxintenebris.news/

## Lead Silicon Earnings: Broadcom's AI chip revenue jumps 245% to $22.3B in Q4

Broadcom reported Q4 fiscal 2026 revenue of $35.4B, up 97% year over year, with AI semiconductor revenue of $22.3B up 245% and custom XPUs making up about 75% of it. Management guided AI chip revenue to $26.0B for Q1 FY2027 and said four XPUs are heading for high-volume production with four frontier-model customers in FY2027.

Source: [PR Newswire](https://www.prnewswire.com/news-releases/broadcom-inc-announces-fourth-quarter-and-fiscal-year-2026-financial-results-and-quarterly-dividend-302962491.html)

## Top stories

### TRACE Act would put KYC checks on open-weight model downloads

Reps. Josh Gottheimer and John Moolenaar introduced a bipartisan bill requiring hosts like Hugging Face and GitHub to verify who uploads or downloads covered AI models, with fines up to $50,000 for companies. Commerce would define which models are covered, and a broad definition would reach much of the open-model ecosystem.

Source: [Semafor](https://www.semafor.com/article/12/09/2026/bipartisan-duo-wants-to-trace-ai-model-use)

### Google rolls out a Gemini agent for Workspace and launches 'Minis' subagents

Google began a phased global rollout of its work-focused Gemini agent, which runs in the cloud, pulls from Workspace and apps like Slack, and lets users pick models per task — Claude Opus 5.5 and Sonnet 5.5 are supported now. It also introduced Minis, agents with their own email address and Drive account that take on scoped tasks in Chat, Docs and email.

Source: [The Verge](https://www.theverge.com/tech/1052532/google-gemini-ai-agent-work-minis)

### Exa raises $500M at a $7B valuation, tripling its price in seven months

Exa Labs raised a $500M Series D led by Menlo Ventures at a $7B valuation, seven months after a $250M Series C at $2.2B led by Andreessen Horowitz. The agent search company says it passed $100M ARR, with a million developers and 8,000 companies as users.

Source: [TechCrunch](https://techcrunch.com/2026/12/09/ai-search-startup-exa-raises-500m-at-7b-valuation-a-3x-bump-in-7-months/)

### OpenAI puts numbers on AI's water and electricity use

OpenAI published an estimate of inference resource use from real ChatGPT and Codex requests in July 2026, reporting a median 0.33 Wh of electricity, 0.15 g CO2e and 0.91 mL of water including power generation per query. It calls the study the first to report both data-center water and the water consumed generating the electricity.

Source: [OpenAI](https://openai.com/index/how-much-water-and-electricity-does-ai-use)

## Research & Papers

- **[HarnessWorld lets a world model predict the effect of agent-harness rewrites](https://arxiv.org/abs/2612.15249)** — The paper models harness edits as state transitions so a world model predicts the effect of a rewrite before running it, beating exhaustive evaluation on AppWorld and ScienceWorld while cutting scored task executions by over 60% and GPU hours by 44.2% and 42.9%. *(arXiv)*
- **[Replacing QKV with a comparison operator](https://arxiv.org/abs/2612.14672)** — Swaps the whole QKV attention block for one antisymmetric comparison operator evaluated by a shared network on both orderings of a pair, giving exact conservation and translation invariance by construction. It reports a conservation residual five million times smaller than attention baselines and QM9 MAE of 2.11 versus 15.62 for an identically configured Transformer. *(arXiv)*
- **[Audit finds unlearning verdicts flip with evaluation size](https://arxiv.org/abs/2612.14433)** — TOFU verdicts flip with evaluation size: the official NPO checkpoint fails when all twenty authors are read but passes on 189 of 190 author pairs, a pattern repeated across 398 public checkpoints. An equivalence-test replacement errs on 0% of 124 control models where TOFU's test errs on 13.3%, and at most 3 of 74 TOFU-passing checkpoints survive it. *(arXiv)*
- **[OpticsLab asks whether LLM agents can run laboratory experiments](https://huggingface.co/papers/2612.13082)** — The benchmark simulates 20 optics lab topics through a four-layer forward-physics engine with backlash, thermal drift, detector noise and irreversible damage, graded on ground truth rather than an LLM judge. Expert protocols solve 92-100% of instances; the best of 18 LLMs passes about half under strict calibration and scores zero assembling the hardest setup from scratch. *(Hugging Face Papers)*
- **[HiDraft makes speculative decoding lossless at long context](https://arxiv.org/abs/2612.14420)** — The target model's attention selects distant KV pages for the sliding-window drafter while unselected pages stay in host DRAM, with no training required. Across eleven drafter-target pairs it decodes up to 2.6x faster, lifts DFlash2's mean speedup from 2.82x to 4.04x and serves 2.2x more concurrent requests. *(arXiv)*

## Open Source & Models

- **[Ideogram opens 9.3B image-editing model Ideogram 4.6 Dev](https://ideogram.ai/models/4.6-dev)** — Ideogram released weights for a 9.3B flow-matching transformer that edits an image from a one-sentence instruction and leaves the rest untouched, at up to 4096x4096. Quantized builds fit a single 24 GB GPU; code is Apache-2.0, but the weights carry a non-commercial license capped at $1M annual revenue. *(Ideogram)*
- **[Theta is a 3B foundation model trained on neural network weights, not text](https://weightspacelabs.ai/theta/)** — Weight Space Labs and the University of St. Gallen released a 3B transformer pretrained on 50,000 curated open-weight models that encodes whole networks into a differentiable latent space and decodes them back into working weights. A reconstructed ResNet-50 reaches 60.4% top-1, 67.4% after ten refinement steps; weights are MIT. *(Weight Space Labs)*
- **[Nex N3 ships 266B MoE weights plus 514B tokens of training data](https://huggingface.co/nex-agi/Nex-N3-266B-Base)** — Shanghai Innovation Institute's Nex N3 is a 265.4B-total, 13.8B-active MoE on a DeepSeek-V4-Flash sparse-attention backbone, trained from scratch on 15.8T tokens with native 1M context in two months. It ships Apache-2.0 weights and an unusually large data bundle: 513.9B verified tokens with processing traces and a 46M-file repo list. *(Hugging Face)*
- **[VoxNexus ships open speech models that run on a $70 phone](https://www.voxnexus.ai/blog/on-device-open-weight-models)** — VoxNexus released 24M English and 28M Mandarin Zipformer ASR models plus a 0.6B translation model covering 33 languages, all running on device. On seven Open ASR Leaderboard sets the English model reports 8.03% WER against 8.39% for Whisper large-v3-turbo, transcribing ten seconds of audio in about one second on a 2 GB phone. *(VoxNexus)*
- **[Meituan LongCat open-sources a 2.5B diffusion TTS model](https://aiunderstanding.org/news/meituan-longcat-releases-audiodit2-ar-2-5b-diffusion-tts-model)** — LongCat-AudioDiT2-AR-2.5B combines few-step distillation with negative-aware fine-tuning and reports 7-20x faster inference than prior non-autoregressive diffusion baselines at equal or better quality. Weights, an inference API and post-training code are on Hugging Face under MIT. *(AI Understanding)*

## YouTube & Video

- **[Bloomberg: Nscale scraps its $1.65 billion Anyscale acquisition](https://www.youtube.com/watch?v=sSZ-s2du2aY)** — Bloomberg Technology reports Nscale abandoned the $1.65B deal, tying the collapse to a cash crunch at the AI infrastructure company. *(YouTube — Bloomberg Technology)*
- **[Bloomberg: a major Nvidia investor cuts its stake as AI spending growth slows](https://www.youtube.com/watch?v=2kb8pKEm998)** — Bloomberg Technology links the reduced position to decelerating growth in AI capital spending, another data point in how investors are reassessing the infrastructure trade. *(YouTube — Bloomberg Technology)*

## Hardware & Robotics

- **[Mythic runs Qwen 2.5 in analog on its compute-in-memory M1 processor](https://www.mythic.ai/newsroom/mythic-demonstrates-breakthrough)** — Mythic said its M1 analog processing unit executed the transformer matrix multiplications of Qwen 2.5-0.5B in analog, with 70% of multiply-accumulate operations done in analog at a 256-token context and accuracy comparable to GPUs at higher precision. Samples are available; its next-generation Vanguard APU aims to run the full workload on chip. *(Mythic)*
- **[China's Hygon to launch its DCU-4G accelerator this month](https://eastfrontier.com/2026/12/09/chinas-hygon-to-launch-dcu-4g-ai-chip-this-month-as-sugon-readies-supernodes/)** — Hygon confirmed a December release for its fourth-generation DCU-4G AI accelerator, with a launch event on December 15 joined by Inspur, Lenovo, H3C and ZTE, and no specs or benchmarks published yet. Majority shareholder Sugon separately says its flagship supernode partly matches Nvidia's GB300 NVL72 on peak compute and HBM bandwidth. *(EastFrontier)*
- **[Agility Robotics lists on Nasdaq, the first humanoid maker on a U.S. exchange](https://www.akm.ru/eng/news/american-manufacturer-of-humanoid-robots-agility-entered-the-us-stock-exchange/)** — Agility began trading through a merger with Churchill Capital Corp. XI at a $2.5B valuation, with access to $465M before expenses, including $201M in private investment from Foxconn. It reports over $300M in Digit 5 orders and a RoboFab plant designed for up to 10,000 robots a year. *(AK&M)*
- **[G42 and Cerebras show a wafer-scale part with four trillion transistors](https://gcn.com/4-trillion-transistors-silicon-wafer-size/23868/)** — G42's CEO presented a full uncut wafer carrying about four trillion transistors, roughly 40 times a flagship GPU, built with Cerebras. The part is Cerebras' existing 5nm WSE-3 and is destined for a planned 5-gigawatt AI campus in Abu Dhabi. *(GCN)*
- **[Samsung to buy cooling maker Modexus Solutions for $14.5B](https://www.datacenterdaily.eu/articles/samsung-to-buy-modexus-solutions-for-14-5-billion-in-ai-data-center-push/)** — Samsung Electronics said it would acquire the U.S. cooling systems maker for about $14.5 billion, reportedly its largest overseas acquisition, moving deeper into the thermal side of AI datacenter buildouts. *(Datacenter Daily)*

## Tools & Startups

- **[Google lets AI Ultra plans run inside third-party coding agents](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/)** — A pilot lets individual Google AI Ultra subscribers connect their plan to Amp, Vercel's fx, Hermes Agent, omp, OpenClaw, OpenCode and Pi to run Gemini 4 Neon, Carbon, Hydrogen and Gemini 3.5 Flash-Lite through January 9, 2027. The connection is inference-only, draws on a separate allowance, and leaves Antigravity as the plan's primary home. *(Google)*
- **[Google open-sources Anneal, a Lean 4 verifier for unsafe Rust](https://github.com/google/anneal)** — Anneal aims to prove unsafe Rust free of undefined behavior and compliant with explicit contracts, compiling proofs through Lean 4's kernel and replaying them in sandboxed CI. The alpha covers a pointer-free scalar subset on x86-64 Linux, and Google warns it has not been independently audited. *(GitHub)*
- **[Claude adds an Explore page for artifacts shared inside a company](https://techcrunch.com/2026/12/09/claudes-new-explore-page-will-let-you-find-artifacts-created-by-your-colleagues/)** — Anthropic shipped an Explore page for discovering colleagues' artifacts — dashboards, documents, small apps — and adapting them, plus a public gallery of examples. Company pages are limited to Team and Enterprise plans and the beta is unavailable in the EU and UK. *(TechCrunch)*
- **[Former X product chief launches Foil to separate good agents from bad bots](https://techcrunch.com/2026/12/09/former-product-chief-at-x-launches-trust-infrastructure-startup-called-foil/)** — Foil, co-founded by ex-X product head Nikita Bier and a former Plaid fraud lead, launched fraud-detection software and a browser that routes agent traffic through specialized network connections so agents can operate without tripping bot defenses. *(TechCrunch)*
- **[ChatGPT Health connects to Quest Diagnostics and Labcorp](https://www.theverge.com/tech/1053340/chatgpt-health-can-now-connect-to-your-quest-diagnostics-or-labcorp-results)** — The app can now find lab test openings, help book appointments with participating providers and fold in the results, extending its existing Function integration. The additions are available to free and paid ChatGPT users. *(The Verge)*

## Italia AI Spotlight

- **[LatentWorlds, founded by an Italian researcher, raises $31M for physical-AI data](https://www.repubblica.it/tecnologia/2026/12/09/news/cristian_meo_startup_latentworlds_robot_investimento_record-425782104/)** — LatentWorlds, co-founded by Sicilian researcher Cristian Meo, closed a $31M seed led by Northzone, among Europe's largest rounds in the category this year. The Catania-born founder, who did a PhD at TU Delft and researched with Yoshua Bengio at Mila, plans offices in Delft, Zurich and San Francisco and a hub between San Francisco and Sicily in 2027. *(la Repubblica)*
- **[Milan's Palm raises €1.25M for a pediatric AI built on validated medical sources](https://startupitalia.eu/startup/quanto-e-sicuro-mettere-lai-nella-culla-longhi-palm-sono-figlia-di-due-pediatri-con-questa-startup-eliminiamo-i-rischi-dellintelligenza-artificiale/)** — Palm answers parents' questions using only Italian Society of Pediatrics protocols and PubMed literature, paired with 20 partner hospitals to track vaccines, reports and a child's first 1,000 days. The round was led by TechShop Capital with Exceptional Ventures and Vento. *(StartupItalia)*
- **[Bolzano's Plantvoice wins up to €2.5M from the EIC Accelerator](https://www.innovami.news/2026/12/09/plantvoice-dalleuropa-fino-a-25-milioni-per-lagricoltura-del-futuro/)** — The South Tyrol agritech startup was one of 35 companies selected from 453 applicants, taking a grant of up to €2.5M inside a €6M round with La Gemma Venture. Its sap-sensing device feeds models that flag crop stress more than 48 hours before visible symptoms, with trials showing up to 40% water savings. *(Innovami.news)*

## Money & Markets

- **[AI drug discovery startup Valkai hits a $1.5B valuation](https://techcrunch.com/2026/12/09/ai-drug-discovery-startup-valkai-hits-1-5b-valuation-after-checks-from-sequoia-index-a16z/)** — Founded 20 months ago by 29-year-old Vignesh Rajendran, Valkai raised a Series B at a $1.5B valuation led by Index Ventures with Sequoia and Andreessen Horowitz, bringing total funding past $250M. Its agent systems handle clinical trial design, regulatory filings and evidence generation for AbbVie, Bausch + Lomb and Zimmer Biomet. *(TechCrunch)*
- **[Kaon emerges from stealth with $265M to model the brain's neural code](https://www.businesswire.com/news/home/20261209592296/en/Kaon-Emerges-From-Stealth-With-%24265-Million-to-Decipher-the-Brains-Neural-Code)** — The San Francisco company, backed by Andreessen Horowitz, UC Investments, Cerberus and Radical Ventures, builds AI models of brain activity and neural interfaces. Co-founded by a UCSF neurosurgeon and a former Verily engineering lead, it expects first speech-restoration studies in 2027. *(Business Wire)*
- **[Giga Energy raises $465M at a $1.93B valuation for modular AI data centers](https://blockspace.media/insight/giga-energy-series-b-financing/)** — The Houston company closed a $465M Series B — $155M equity led by CIV plus $310M in debt — to fund turnkey AI data center delivery and manufacturing expansion. It anchored the raise on a $1B ten-year lease for a 60MW project in Hunt County, Texas. *(Blockspace Media)*
- **[LiteLLM raises $24.7M to help companies control AI access and spending](https://siliconangle.com/2026/12/09/litellm-raises-24-7m-to-help-companies-control-ai-access-and-spending/)** — The open-source AI gateway raised seed and Series A funding led by Kleiner Perkins, having passed $25M ARR and 6x growth in twelve months. Okta, NASA, NVIDIA, AT&T and Pfizer are users. *(SiliconANGLE)*
- **[Hercules raises $41M to bring vibe coding to businesses](https://techcrunch.com/2026/12/09/founder-who-sold-fig-to-amazon-raises-41m-to-bring-vibe-coding-to-businesses/)** — The $41M Series A, led by General Catalyst with a16z, Square Peg and Skip Capital, plus an undisclosed $5M seed, targets manufacturing, construction and logistics firms building CRMs and ERPs with AI. Founder Brendan Falk previously sold Fig to Amazon. *(TechCrunch)*
