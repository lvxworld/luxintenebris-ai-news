# Lux in Tenebris — AI dispatches · December 19, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 177 · https://luxintenebris.news/

## Lead Fewer tokens, same price: Google DeepMind releases Gemini Helium, succeeding Gemini Hydrogen at the same price

Gemini Helium matches its predecessor's intelligence while using roughly 40% fewer output tokens and running up to 2x faster on coding. It ships with five thinking levels, including a new minimal mode for simple requests, and is rolling out across the Gemini API, AI Studio and Antigravity.

Source: [@GoogleDeepMind](https://x.com/GoogleDeepMind/status/2133963958016999919)

## Top stories

### OpenAI models write and tune a Kimi-K3 kernel for Etched chips in 28 hours

Given documentation for Etched's architecture, OpenAI models produced a numerically accurate Kimi-K3 Gated MLA kernel and optimized it to 97% of roofline. The work also improved inference for Kimi-K3-2.8T and DeepSeek-V3.1 on Etched hardware, a chip family outside the models' training data.

Source: [OpenAI](https://openai.com/index/faster-inference-with-etched)

### OpenAI releases GPT-Live-1.2, a voice model that listens, speaks and sees at once

GPT-Live-1.2 adds native full-duplex video, live video and screen sharing on iOS and Android, plus 15 new voices for 41 voices across 11 languages. It is now the default voice model in ChatGPT for Plus, Pro, Business and Enterprise users and is available through the API.

Source: [OpenAI](https://openai.com/index/introducing-gpt-live-1-2)

### Anthropic tightens its safeguards on AI research models

Responsible Scaling Officer Sam McCandlish said the company will block pretraining research on its next Opus model and slow how quickly Claude improves at LLM research and development.

Source: [Anthropic](https://www.anthropic.com/news/expanding-safeguards-ai-research)

### OpenAI finds researchers spot their agent's most important decision only 51% of the time

OpenAI's investigators studied how its own staff oversee Codex agents doing AI research: design decisions attributed to agents rose 16x from April to November, while researchers correctly identified the single most important agent decision about half the time.

Source: [OpenAI](https://openai.com/index/human-oversight-of-ai-research)

## Research & Papers

- **[Cirrus-Search-35B writes its own harder training questions](https://huggingface.co/papers/2612.28290)** — Built on Qwen3.5-35B-A3B, the search agent synthesizes the next round of harder training questions from its own searches against a local 645-million-document environment approximating live web search. An outcome-gated reward credits only correct answers, and the authors report accuracy improving as the agent gets stronger. *(HuggingFace)*
- **[Depth-MOPD distills from intermediate layers, not just final outputs](https://arxiv.org/abs/2612.28238)** — The method fuses RL specialists' intermediate-layer predictions and selects high-loss layers online during student trajectories. Across two model families and three scales it closes roughly 90% of the base-to-specialist gap with 39.7% less training compute than full-depth supervision. *(arXiv)*
- **[Cambridge and Google paper: a tuned single agent matches multi-agent systems at up to 3x lower cost](https://x.com/omarsar0/status/2133944381535387959)** — With equal test-time compute on strong models, an optimized single agent matched or outperformed multi-agent setups across reasoning, document research and software engineering. Most multi-agent gains traced back to workflow structure and extra compute. *(@omarsar0)*
- **[ARC-AGI-3D pits agents against abstract goals in simulated 3D worlds](https://huggingface.co/papers/2612.28817)** — The physics-based benchmark covers 12 scenes, five domains and 48 tasks across two instruction-abstraction levels, for 96 task variants. The top agent solved 45.8% of independent variants against 88.1% for humans, and emergency tasks remained largely unsolved. *(HuggingFace)*
- **[Penro Loop lets a model reorganize its own context at 1M tokens](https://arxiv.org/abs/2612.27532)** — The training-free method keeps a multi-level summary directory so a model can decide when to reorganize context, what to retain and when to recall original text. It raised multi-stage software engineering scores from 0.773 to 0.893 at 272K with 41% lower cost and cut total cost 90% across four 1M-context runs. *(arXiv)*

## Hardware & Robotics

- **[Huawei asks AI chip customers to bring their own HBM](https://www.tomshardware.com/tech-industry/semiconductors/chinas-huawei-asks-customers-to-bring-their-own-hbm-memory-as-nvidia-pauses-shipments-targets-2-million-ai-chip-deliveries-but-chinas-homegrown-hbm3e-production-only-enough-for-800-000)** — Reuters reports Huawei is telling some customers to supply their own high-bandwidth memory for its accelerators while targeting 2 million AI chip deliveries in 2027. Morgan Stanley estimates domestic HBM3E output from CXMT and others covers only about 800,000 accelerators, and Huawei is floating HBM2E and LPDDR5 substitutions. *(Tom's Hardware)*
- **[Micron posts 86.7% gross margin and says memory is sold out through 2027](https://www.tomshardware.com/pc-components/dram/micron-hits-an-eye-watering-86-7-percent-gross-margin-after-a-621-percent-jump-driven-by-increased-memory-pricing-company-is-already-sold-out-for-2027-and-half-of-2028)** — Micron reported fiscal Q1 2027 revenue of about $63.6B at an 86.7% gross margin, driven by surging memory pricing, and said its high-bandwidth memory is sold out for 2027 with half of 2028 already committed. It guided the next quarter to roughly $68B in revenue. *(Tom's Hardware)*
- **[China sets a humanoid robot standards roadmap targeting 100+ standards by 2028](https://english.www.gov.cn/news/202612/18/content_WS6b252929c6d00ca5f9a0f0af.html)** — MIIT and eight other government departments published guidelines covering foundational standards, brain-inspired computing, limbs and components, complete robots, applications, and safety and ethics. MIIT said China developed more than 400 humanoid models and produced over 40,000 units in the first half of 2026. *(Xinhua / gov.cn)*
- **[TPU7x beats GB300 NVL72 per chip, while GB300 wins on tokens per dollar](https://inferencex.semianalysis.com/news/2026-12-18-tpu7x-sglang-deepseek-v41-flash)** — InferenceX results show Google TPU7x running DeepSeek V4.1 Flash on SGLang at 1.1x to 2.0x the throughput per chip of GB300 NVL72 from 100 to 300 tokens per second per user, and 2.2x to 3.8x the tokens per dollar. GB300 recovers the lead at higher interactivity. *(SemiAnalysis InferenceX)*
- **[Callosum reserves production capacity for Normal Computing's Kelvin inference racks](https://www.prnewswire.com/news-releases/callosum-reserves-normal-computings-kelvin-racks-to-advance-the-economics-of-ai-inference-302971442.html)** — First Kelvin deployments are scheduled for 2028, with early systems planned for Callosum's North London research cluster. Normal claims its compute-in-memory architecture delivers over 10x the output throughput per megawatt of a GB300 NVL72 rack in simulations of long-context DeepSeek-V4-Pro inference. *(Normal Computing (PR Newswire))*

## Tools & Startups

- **[OpenAI launches ChatGPT for Marketing with a 50-tool plugin](https://openai.com/index/market-beyond-your-means/)** — The Marketing plugin connects ChatGPT to roughly 50 martech tools including Adobe, Canva, Figma, HubSpot, Slack, Notion and Shopify, plus a brand-context hub for planning, creating and measuring campaigns. It is available on Plus, Pro, Business, Enterprise and Edu, not on Free or Go. *(OpenAI)*
- **[chonk.cpp runs a 95B-parameter Mistral 5 Nano at 107.9 tok/s on one RTX 3090](https://github.com/V3sr/chonk.cpp)** — A llama.cpp patch stack streams 44.6 GiB of expert weights from system RAM using a CUDA hot-expert cache, asynchronous PCIe prefetch and MTP-2 rollback. The repo reached the front page of Hacker News with 258 points. *(Hacker News)*
- **[Claude can now see images returned by remote MCP tools](https://claude.com/changelog/mcp-tool-images-on-the-messages-api)** — Anthropic opened a beta that delivers images from remote MCP tools through the Messages API instead of a text notice that an image came back. It is enabled with the mcp-client-2026-11-21 beta header and images arrive in the mcp_tool_result block. *(Anthropic)*
- **[Agentcall puts AI agents into Google Meet, Zoom and Teams as participants](https://www.producthunt.com/products/agentcall-3/awards)** — The launch of the day on Product Hunt lets an agent join a call, listen and respond in real time in 90+ languages while sharing its screen and presenting. It installs as a skill in Claude Code, Codex, Cursor or Gemini CLI, or through an API. *(Product Hunt)*
- **[Revolte 2.0 runs recurring engineering work as long-lived agents with approval gates](https://www.producthunt.com/products/revolte)** — The top-voted Product Hunt launch of the day runs framework upgrades, security fixes, flaky tests and story-to-PR work as agents grounded in a codebase and its standards, pausing wherever you want sign-off before shipping. *(Product Hunt)*

## Italia AI Spotlight

- **[Coderblock opens an all-Italian vibe-coding platform for SMEs](https://www.nordestnews.it/2026/12/18/coderblock-al-via-la-piattaforma-di-vibe-coding-made-in-italy/)** — The platform generates websites, web apps and e-commerce sites from a chat prompt and lets customers pick their preferred model provider. Coderblock reports 1,000 clients across the US, Italy and China, over €300,000 in 2025 revenue, and has opened a capital increase to fund expansion. *(NordestNews)*
- **[Metriks AI buys 100% of SEF Studio to add cybersecurity and compliance](https://finanza.lastampa.it/News/2026/12/18/metriks-ai-rileva-il-100percento-di-sef-studio-cybersecurity-e-compliance-entrano-in-metriks-suite/ODVfMjAyNi0xMi0xOF9UTEI)** — The Euronext Growth Milan-listed company signed for Arezzo-based SEF Studio, bringing training agency Seform with it, for consideration capped at €600,000 plus earn-out. SEF's services will be delivered through Metriks Suite, where AI agents take recurring tasks while professionals keep advisory work. *(La Stampa Finanza)*
- **[Revipilot targets statutory audit with a deterministic-first AI platform](https://www.corriere.it/economia/aziende/26_dicembre_18/arriva-revipilot-la-piattaforma-di-intelligenza-artificiale-per-la-revisione-dei-bilanci-aziendali-809c1a2f-782e-4a40-a723-74830adeexlk.shtml)** — Gruppo AQ, through AQ Tech Ai Digital Innovation, launched Revipilot to cross-check invoices and financial statements, cutting processing time on audit engagements by up to 70%. The group targets €20M in revenue within three years and commercial rollout from 2027. *(Corriere della Sera)*
- **[YouDoToo wins Luce! inclusive startup award for a generative AI app for intellectual disability](https://startupitalia.eu/education/premio-luce-youdotoo/)** — Co-founded by Padua professor Guido Marangoni, YouDoToo photographs daily activities and gives step-by-step audio guidance tailored to a person's comprehension level. The project grew out of Google's Gemini API Developer Competition and is being piloted with users living independently. *(StartupItalia)*

## Money & Markets

- **[LionsBot raises $84.4M Series B2 with Freudenberg Group backing](https://www.lionsbot.com/news/series-b2-freudenberg-2026)** — The Singapore-based cleaning robotics company took fresh equity from Germany's Freudenberg Group and will fund new robot lines plus humanoid and embodied AI through subsidiary Griffin Labs and its Griffin Alpha model. It reports 8,000+ robots deployed in 40+ countries. *(LionsBot press release)*
- **[Colovore secures up to $600M preferred equity from Morgan Stanley Infrastructure Partners](https://www.datacenterdynamics.com/en/news/morgan-stanley-to-invest-up-to-600m-in-ai-data-center-developer-colovore/)** — The commitment is drawn in stages, with additional capital from majority owner King Street Capital Management, and funds land, power and construction in Reno, Chicago, Austin and Dallas-Fort Worth. Colovore builds high-density liquid-cooled data centers with planned racks above 600 kW. *(DatacenterDynamics)*
- **[Savitar Enterprises raises $45M for an AI-native utility operating system](https://siliconangle.com/2026/12/18/savitar-enterprises-raises-45m-for-its-ai-operating-system-for-energy-and-utilities/)** — RMB Capitalworks made the growth investment in the Pleasant Hill, California company, which combines field engineering, workflow orchestration and analytics businesses into one platform for energy and utility operators. The money funds US expansion, a Middle East push and product teams in India. *(SiliconANGLE)*
- **[Kristin Company raises $10.4M Series B led by Rakuten Capital for physical AI in footwear](https://www.dealstreetasia.com/stories/rakuten-capital-kristin-company-504424)** — The Busan-based company's ShoeCatch and SINPLE tools cut footwear manufacturing time from 8 months to 2 and minimum order quantity from 3,000 pairs to 500. Proceeds fund Japan expansion and a physical AI factory pilot with robot-run cutting, forming, gluing and inspection. *(DealStreetAsia)*
