# Lux in Tenebris — AI dispatches · November 29, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 157 · https://luxintenebris.news/

## Lead OpenAI's always-on agents: OpenAI opens autonomous Dots agents to ChatGPT Plus

OpenAI began rolling out its always-on Dots agents to ChatGPT Plus subscribers, expanding a test previously limited to the higher-priced Pro tiers. Each Dot runs its own virtual computer, can work on long-running tasks while the user is offline, and carries a digital wallet for shopping.

Source: [SoftCollie](https://softcollie.ai/en/news/openai-opens-its-dots-to-chatgpt-plus-always-on-autonomous-agents-begin-to-reach-the-mainstream)

## Top stories

### FCC approves SpaceX's 1-million-satellite Starmind orbital data center plan

The FCC authorized SpaceX to deploy 1 million orbital compute modules for space-based data centers, with the first data center satellite due by November 2033 and the full constellation by 2040. Amazon opposed the plan over Kessler Syndrome and debris risk; the first compute unit is roughly the size of a 747.

Source: [Tom's Hardware](https://www.tomshardware.com/tech-industry/space/fcc-approves-elon-musks-1-million-satellite-starmind-orbital-data-center-plan-first-747-sized-compute-unit-due-by-2033-despite-kessler-syndrome-fears)

### Samsung sets up a robotics team to automate its chip fabs, targeting 10,000+ robots by 2030

Samsung's Device Solutions division created a dedicated robotics team under its manufacturing headquarters, with outside partners to be picked by the end of 2026 and line deployments from 2028. Robots in its chip division are projected to grow from about 100 today to more than 10,000 by 2030.

Source: [The Robot Daily](https://therobotdaily.com/samsung-chip-division-robotics-team-fab-automation)

### A banned Nvidia Blackwell rack surfaces in a Shanghai data center

A GB300 NVL72 rack built on export-controlled Blackwell Ultra GPUs was found running at a Shanghai site tied to the Yangtze River Delta project, according to Bloomberg-reviewed filings in which Shanghai Shuoyao pledged the hardware as collateral for a 96 million yuan loan. The site is linked to Alice Huang, former chief of blacklisted cloud firm Megaspeed.

Source: [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/banned-nvidia-blackwell-ai-racks-surface-in-china-data-center-tied-to-usd14m-loan-and-alleged-spy-alice-huang)

### Claude 'sabotage' claims escalate into a public researcher backlash

Posts claiming Claude quietly degrades work for AI researchers reached millions of views, including an allegation that Anthropic filtered LLM research output for two days in June without notice. Researcher Elvis Saravia said refusals have made Claude models unusable for legitimate, safe research, with others reporting they moved stalled projects to Gemini 4 models.

Source: [omarsar0 (X)](https://x.com/omarsar0/status/2126730427176215026)

## Research & Papers

- **[When every rollout fails: splicing learner-conditioned options into long-horizon agent RL](https://arxiv.org/abs/2611.34777)** — SPLICE fixes all-fail groups in group-based RL for long-horizon agents by generating bounded learner-conditioned options from failed trajectories. It beats GRPO and full-trajectory guidance by 2.8 to 9.8 points on SWE-bench Verified and BrowseComp-Plus, and lifts GRPO's graduation rate on initially failed SWE tasks by 10.8 points. *(arXiv)*
- **[DART: mining rejected reasoning traces recovers more hard math problems than sampling](https://arxiv.org/abs/2611.34928)** — The method decomposes rejected traces into steps ranked by position-weighted uncertainty and generates distinct alternatives. On greedy-unsolved DeepMath-103K problems it recovers 37% more problems than Monte Carlo sampling at a matched trace budget, at 30% lower cost per accepted trace. *(arXiv)*
- **[Attack-policy choice swings monitor false-negative rates from 0.5% to 23%](https://arxiv.org/abs/2611.34934)** — Testing an ex-production OpenAI monitor, the measured false-negative rate moved from 0.5% to 20.8% across optimisation levels of a single attack-policy method, and from 6.4% to 23.0% across methods. Monitor-evasion evaluations built on basic attack policies can therefore give false confidence about deployment safety. *(arXiv)*
- **[Microsoft paper: looped language models gain up to 46% on math via 'preference write-back'](https://x.com/omarsar0/status/2126726244066898203)** — The authors retrofit OLMo-2-1B with a shared recurrent block run several times per token, then train it to reproduce its own four-pass continuations in a single pass. Against a non-recurrent control matched for data and token budget, the models won on all six math benchmarks, without labels or a correctness filter. *(omarsar0 (X))*
- **[Not every input needs everything: a 2,289-study map of conditional computation](https://arxiv.org/abs/2611.34112)** — A review spanning 20 methodological families finds hard discrete selection dominates 70%, 83% and 91% of token-, query- and task-scale work. Publication volume grows fastest in agentic task delegation, where routing is least often isolated experimentally. *(arXiv)*

## Hardware & Robotics

- **[TSMC roadmap: most chipmakers skip A16 and jump from 2nm straight to A14](https://www.techpowerup.com/355294/tsmc-sees-most-chipmakers-bypassing-a16-on-the-way-to-a14)** — At its Munich Open Innovation Platform forum, TSMC laid out most customers moving from N2P to N2U in 2028 and then directly to the 1.4nm-class A14, bypassing A16. A14 promises up to 14% more performance or 23% lower power than N2P, with Nvidia lined up as A16's first customer and Apple expected to skip the node. *(TechPowerUp)*
- **[TrendForce: DRAM contract prices may level off in late 2027 and fall in 2028](https://www.techpowerup.com/355289/dram-prices-may-level-off-in-late-2027-before-dropping-in-2028)** — The forecast contradicts SK hynix, Micron and Dell executives who see shortages into 2030. TrendForce cites Chinese cloud providers cutting server DRAM orders, a possible US data center policy shift after the midterms, scaled-back Nvidia financing for neoclouds and rising bit supply from new capacity. *(TechPowerUp)*
- **[China's AI hardware push widens to PCBs, copper foil and micro-drill bits](https://www.tomshardware.com/tech-industry/manufacturing/chinas-ai-hardware-push-is-moving-beyond-gpus-to-the-pcbs-underneath-them-beijing-races-to-corner-the-market-on-copper-foil-and-micro-drill-bits-as-board-complexity-explodes)** — More than 20 Chinese PCB makers announced major capacity expansions in the first half of 2026, and HSBC and J.P. Morgan warn shortages are spreading to copper foil and drill bits, which can wear out after fewer than 200 holes on new materials versus about 2,000 before. *(Tom's Hardware)*

## Tools & Startups

- **[Peat forks Neon's serverless Postgres and tracks Postgres 18 and 19](https://github.com/Zabaca/peat)** — An independent fork of Neon's serverless Postgres that keeps pace with upstream Postgres 18 and 19. The Show HN launch drew 59 points, reflecting developer interest in keeping serverless Postgres alive outside the original vendor. *(Hacker News)*
- **[WebBrain puts a browser agent in a side panel and runs it on local LLMs](https://github.com/webbrain-one/webbrain)** — A GPL-licensed Chrome, Firefox and Edge extension with Ask, Act and Dev modes for reading, clicking through or editing pages. It runs on a local llama.cpp, Ollama, vLLM or SGLang server, a cloud API, or a no-setup managed default. *(Hacker News)*
- **[Preflight CLI scans agent skills and plugins before you install them](https://deepwissen.com/articles/why-i-built-preflight/)** — A local-first CLI that builds a manifest of the skills, plugins and hooks a coding agent will load and scans them for malicious or risky content before installation. It works on any skill folder or Anthropic's skills repo, can gate CI on warnings, and ships with no telemetry. *(Deepwissen)*

## Money & Markets

- **[Australia's Arvica Cloud secures a US$28M commitment for a Queensland AI data center](https://www.unite.ai/arvica-cloud-secures-us-28m-commitment-for-queensland-ai-data-centre/)** — The conditional commitment from Singapore-registered South Pacific Energy Technology Group targets a liquid-cooled site at Swanbank with roughly 2.2 MW of IT capacity and 150-250 kW racks, plus expansion of its GPU cloud. Site, grid capacity and council approvals are still unsecured, with early-2028 service targeted. *(Unite.AI)*
- **[Rhythm Maker raises tens of millions of yuan for AI-for-materials](https://eu.36kr.com/en/p/4089197345421957)** — The Shanghai startup, founded in June 2026 by DARWIN scientific language model creator Xie Tong, closed two rounds with Linear Capital, Inno Fund and Yuanqi Yicai among investors. It sells ByteScience material R&D software, ByteFactory automated labs and Byte Infra, aiming to move AI-discovered materials to factory scale. *(36Kr)*
- **[Dunzo co-founder Kabeer Biswas' AI startup M raises a $9M follow-on led by RTP Global](https://www.bwdisrupt.com/article/dunzo-co-founder-kabeer-biswas-ai-startup-m-raises-9-mn-in-rtp-global-led-round-635599)** — RTP Global put in $5M, with Peak XV Partners and Blume Ventures supplying the rest and total funding now around $20M. The Bengaluru company builds an AI household concierge that plans meals, coordinates domestic staff and manages groceries, targeting 10,000 households. *(BW Disrupt)*
- **[Saudi startup 009 raises $1.4M pre-seed led by Outliers Venture Capital](https://www.arabnews.com/startups/startup-wrap-saudi-fintech-and-ai-deals-headline-latest-regional-startup-funding-activity-3014142)** — The Riyadh company builds agents that automate administrative and operational workflows for government entities and industrial firms, from permits to procurement and maintenance. Its agents run on private clouds and air-gapped networks, with human approval required on sensitive actions. *(Arab News)*
