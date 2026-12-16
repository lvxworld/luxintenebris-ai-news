# Lux in Tenebris — AI dispatches · December 16, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 174 · https://luxintenebris.news/

## Lead China shipments paused: Nvidia pauses China shipments of AI chips that comply with US export rules

Nvidia told Chinese customers it is halting shipments of four AI products that fall inside US export controls, including the L20, RTX Pro 5000 and RTX Pro 6000D, and cancelled planned December deliveries of the RTX Pro 5500 and a 256-card rack system, Reuters reports. The move reverses Nvidia's strategy of selling export-compliant hardware to China, where revenue from China- and Hong Kong-based customers reached $11.05 billion last quarter.

Source: [CNBC](https://www.cnbc.com/2026/12/15/nvidia-halts-china-shipments-of-ai-chips-that-comply-with-us-export-rules-sources-say.html)

## Top stories

### Google DeepMind launches Lyria 4, a music model built for section-level editing

Lyria 4 builds a structural map of a song so creators can swap sections, change genre, edit stems or translate languages without regenerating the whole track. Outputs carry SynthID watermarks and it rolls out in Google Flow Music, the Gemini API, Google AI Studio and the Gemini app.

Source: [Google DeepMind](https://deepmind.google/blog/lyria-4-evolving-music-generation-into-co-production/)

### OpenAI shows GPT-6 Cyber rewriting exploits live against an NGINX server

OpenAI published results of GPT-6 Cyber achieving code execution against a live NGINX HTTP/2 server under heavy load, rewriting its exploit after the first script failed, in a technique it calls 'dynamic weird machine programming'. It frames risk as exploit reliability times systems exposed times system importance, and says the demonstrated vulnerability was remediated.

Source: [OpenAI](https://openai.com/index/dynamic-weird-machine-programming)

### Google ships a proactive Gemini agent with a persistent Agent tab

The new Gemini agent runs one continuous conversation across chat and background errands over Gmail, Calendar, Drive, Docs, Sheets and the web, with proactive morning briefs and live Activity progress. It starts free in the US, Canada, Australia and South Korea on mobile, web, macOS and Windows.

Source: [Google](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/)

### Anthropic, OpenAI and Meta jointly disrupt a Russian recruitment operation

Anthropic published a report on how Claude was used in an operation that deceptively recruited foreign nationals for Russia's war in Ukraine, and said the three labs jointly disrupted it across their platforms. Details of the coordinated takedown were published across their channels.

Source: [Anthropic](https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia)

## Research & Papers

- **[Unlimited SVG Works trains a 3B model to turn images into layered SVG](https://huggingface.co/papers/2612.24780)** — A 3B-parameter mixture-of-experts model with 0.5B active parameters converts images into structured SVG with explicit graphical primitives and layers, trained with render-verified recursive improvement and RL. On the new Unlimited SVG Bench it scores 68.6, ahead of Claude Opus 5.5 (46.6) and behind only GPT-6.2 Astra (77.7) and Gemini 4 Carbon (76.4). *(HuggingFace)*
- **[Anthropic says agent teams now carry most of its internal research](https://x.com/AnthropicAI/status/2132907661876142081)** — Anthropic says AI agent work hours at the company rose roughly 500-fold since late 2025, the median researcher now runs up to 10 agents at once and 38% of agents work in teams of 100 or more. It reports 99% of public internal messages are now to or from agents and discusses the safety implications of the shift. *(@AnthropicAI)*
- **[More agents, more echo: why multi-agent systems overlook what one agent knows](https://huggingface.co/papers/2612.24280)** — Multi-agent LLM systems reproduce the human hidden-profile trap: when decision-relevant facts are split across agents while shared facts point elsewhere, accuracy falls as agents are added. The authors trace it to dependence created by the system itself and propose an 8-byte fingerprint back-channel so each fact reaches the decision once. *(HuggingFace)*
- **[CertMem makes agent memory answer only when every repair agrees](https://huggingface.co/papers/2612.24625)** — CertMem stores session-extracted facts as versions under key constraints, dependency rules and deletions, and returns a value only if it holds in every preferred repair, otherwise reporting the answer as undetermined and why. Across three benchmarks it cuts wrong answers under dependency changes and matches the strongest baselines while reading several times fewer tokens than full context. *(HuggingFace)*
- **[Anthropic Economic Index finds ~20% productivity growth in AI-exposed industries](https://www.anthropic.com/research/economic-index-december-2026-report)** — The December Economic Index report, 'Undercurrents', finds AI-exposed sectors such as software development and banking grew productivity about 20% since 2022 versus roughly 3% in less-exposed sectors, and notes computing major enrollment at four-year US colleges down nearly 20% from its 2024 peak. The index moves to monthly data releases covering Chat, Cowork, the first-party API and Claude Code. *(Anthropic)*

## YouTube & Video

- **[G20 warns on AI risk as Nvidia shares slide](https://www.youtube.com/watch?v=tAdxaAf3Pds)** — Bloomberg Technology reports the G20 sounding an alarm over AI-related economic and systemic risks on the same day Nvidia's stock fell, adding political and market pressure to the AI buildout narrative. *(YouTube - Bloomberg Technology)*
- **[Mizuho: Anthropic's compute efficiency is its differentiator](https://www.youtube.com/watch?v=R1NIo-6d7uM)** — Mizuho analysts argue Anthropic's superior compute efficiency sets it apart from rivals, framing efficiency per unit of compute as the key competitive metric in the frontier model race. *(YouTube - Bloomberg Technology)*
- **[Matt Wolfe tests a new on-device model that runs on phones without Wi-Fi](https://www.youtube.com/watch?v=arDChGn9LJI)** — Matt Wolfe highlights a newly released model built for phones that runs fully on-device with no internet connection required. *(YouTube - Matt Wolfe)*

## Hardware & Robotics

- **[Hygon unveils a 3,000W DCU-4G accelerator with 288GB of HBM3E](https://www.tweaktown.com/news/115302/hygon-unveils-3000w-dcu-4g-ai-chip-with-288gb-hbm3e-claims-60-percent-of-nvidia-b300s-compute/index.html)** — At HAIC 2026 in Beijing, Hygon launched the DCU-4G (Shensuan 4): 290 billion transistors across chiplets, 288GB of HBM3E at 7.2TB/s, 6.3 PFLOPS FP4 and a 3,000W peak TDP cooled by a diamond heat-spreading layer. Hygon claims 42-64% of Nvidia B300 compute; the part is in customer sampling with no price or ship date, and Sugon showed scaleX192 supernodes built on it. *(TweakTown)*
- **[Agility Robotics sets the world premiere of Digit 5 for CES 2027](https://www.agilityrobotics.com/content/agility-robotics-to-showcase-next-generation-humanoid-robot-digit-5-at-ces-2027)** — Agility will debut its next-generation Digit 5 humanoid on January 6 at CES 2027 with live demonstrations; the robot carries more than $300 million in previously announced multiyear orders. Early access is targeted for the first half of 2027 and general availability by the end of the year. *(Agility Robotics)*
- **[Boston Dynamics and Veho put Spot on residential parcel routes](https://bostondynamics.com/news/boston-dynamics-and-veho-partner-to-bring-advanced-robotics-to-parcel-delivery/)** — The two are running a pilot around Boston where Spot carries parcels from the van to the doorstep alongside a driver, following routes a human operator maps first and coordinated by Boston Dynamics' Orbit software. Driver training starts in early 2027 with broader deployment expected later that year. *(Boston Dynamics)*
- **[Renesas to buy Sharp's Kameyama plant for $525M to make AI data center power chips](https://global.sharp/corporate/news/261215-a.html)** — Renesas agreed to acquire Sharp's Kameyama Plant No. 2 in Mie Prefecture for 85 billion yen (about $525 million), with the transfer set for April 2027. It plans a 300mm line making power MOSFETs and other power semiconductors for AI data centers, saying it can start production sooner than building a new fab. *(Sharp Corporation)*
- **[ABB opens its industrial robots to ROS 2, C++ and Python](https://www.abb.com/global/en/news/141074/cstmr-abb-robotics-launches-omnicore-robotdriver-expanding-access-for-physical-ai-developers)** — ABB Robotics released OmniCore RobotDriver, a client library plus official ROS 2 driver that streams positions and commands at up to a 4ms sample rate and returns timestamped joint positions, velocities and torques so developers can record motion to train AI models. It requires a RobotWare 8 option and is not a safety function. *(ABB)*

## Tools & Startups

- **[Google releases Gemini Decision 2 at $0.10 per million input tokens](https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/)** — Gemini Decision 2 scores text, image, audio, video and PDF inputs in roughly 120-170ms and ties for the top spot on the Artificial Analysis Decision Index at 79. It is live in Google AI Studio and in public preview for Gemini for business at $0.10 per 1M input tokens with no output charge. *(Google DeepMind)*
- **[AMDA runs CUDA binaries on AMD GPUs without ROCm](https://github.com/cleett/amda)** — An open-source pure-Rust layer executes unmodified CUDA binaries on AMD GPUs with no ROCm installation, shipping as a roughly 10 MB tool. The Show HN post reached 165 points on December 15. *(GitHub)*
- **[Claude can now generate custom home screen widgets on iOS and Android](https://claude.com/changelog/home-screen-widgets-from-claude)** — In beta on Pro, Max and Ultra plans, Claude builds personal phone widgets on request from one connected app, approved websites or Claude itself, and keeps updating while the app is closed. Requires iOS 26.4 or Android 12+, and requests count toward plan usage limits. *(Anthropic)*
- **[Krisp launches a Voice Isolation API for voice agents](https://krisp.ai/blog/introducing-voice-isolation-api/)** — The hosted API strips background voices and noise in real time so a voice agent keeps only the primary speaker before speech-to-text and turn detection, offered as a WebSocket streaming API and a VIVA SDK for on-server processing. Krisp's benchmark reports a 74.8% lower word error rate than raw audio. *(Krisp)*
- **[SciSpace opens a research agent API for cited reports and systematic reviews](https://platform.scispace.com/products/task-api)** — Search and asynchronous Task endpoints run its research agent over 300M+ papers plus trial registries, patents and 77 databases in one call, returning cited reports, extraction tables and PRISMA flows. Pricing is pay-as-you-go per run at $0.015 per search query. *(SciSpace)*

## Italia AI Spotlight

- **[Sibill closes €25.6M Series B led by CDP Venture Capital and Kfund](https://startupitalia.eu/startup/sibill-round-serie-b-da-256-milioni-guidato-da-cdp-e-kfund/)** — The Milan-based AI platform for SME financial management, accounting and payments raised €25.6M in a round co-led by CDP Venture Capital's Large Ventures Fund and Madrid's Kfund, with Creandum and Keen Venture Partners returning. Total funding reaches €44.3M; Sibill says ARR has more than doubled, with 6,000 customers and 150 employees. *(StartupItalia)*
- **[Proximity Capital closes €40M first tranche of a €60M B2B AI fund](https://venturemagazine.it/articolo/proximity-capital-40-milioni-per-le-startup-b2b-c79aab90)** — The Italian VC's fund, managed by Gradiente SGR and backed by CDP Venture Capital's VenturItaly II fund of funds, targets pre-seed and seed software startups in Italy and Europe. Its first investment is GraceX, the Rome-based enterprise AI memory startup. *(Venture Magazine)*
- **[SIOS26 Winter brings StartupItalia's 'AI for Real' summit to Milan](https://startupitalia.eu/startup/tutto-su-sios26-winter-16-dicembre-milano/)** — The end-of-year event runs on 16 December at Palazzo Mezzanotte in Milan around the technological, labour and financial impact of AI. It also crowns the Italian Startup of the Year from a shortlist of 100 companies. *(StartupItalia)*
- **[AI spending in Italy's financial sector reaches €676M, up 65% year on year](https://www.ai4business.it/intelligenza-artificiale/finance/la-grande-corsa-dellai-nel-finance-opportunita-e-rischi/)** — Banks and insurers are pushing many projects into production, according to a sector report cited by AI4Business, but few scale to enterprise level because of fragmented data and skills gaps. Spending is aimed at operational efficiency rather than new revenue streams. *(AI4Business)*

## Money & Markets

- **[Goodfire, one of OpenAI's safety auditors, raises $200M at a $2.1B valuation](https://techcrunch.com/2026/12/15/goodfire-one-of-openais-safety-auditors-raises-200m-at-2-1b-valuation/)** — The interpretability and safety startup, which audits model behavior for frontier labs including OpenAI, raised $200M in a Series C led by NEA. Zanbato, Battery Ventures and Sound Ventures joined, alongside existing backers Lightspeed, Juniper Ventures, Menlo Park Ventures and Salesforce. *(TechCrunch)*
- **[AI testing startup Irregular raises $200M at a $1.5B valuation](https://www.cnbc.com/2026/12/15/irregular-ai-funding-round.html)** — The Tel Aviv-based evaluation company hosted the testing environments behind this summer's rogue-agent breaches at OpenAI, Anthropic and Meta. Greenoaks led the round, with Thrive Capital, Sequoia and Redpoint Ventures participating. *(CNBC)*
- **[Agent-swarm startup All Purpose emerges with $180M raised](https://siliconangle.com/2026/12/15/ai-agent-swarm-startup-all-purpose-raises-180m-from-prominent-investors/)** — The company configures teams of AI agents for enterprises and public institutions and says it has raised $180M across three rounds, the latest a Series A led by NEA above a $1B valuation. Menlo Ventures, First Round, Sequoia, Mozilla Ventures and dozens of angels joined. *(SiliconANGLE)*
- **[Calcore raises €31M to turn Europe's energy into AI compute](https://tech.eu/2026/12/15/calcore-raises-eur31m-from-serena-and-impala-to-turn-europes-energy-into-ai-compute/)** — The French energy-first AI infrastructure startup, which develops and operates data centres across Europe, raised €31M (about $33M) in a seed round led by Serena and Impala with business angels participating. *(Tech.eu)*
- **[Madrid's Zinco raises €23.28M Series A for AI-native professional services](https://www.eu-startups.com/2026/12/madrids-zinco-raises-e23-28-million-in-series-a-funding-to-expand-ai-powered-professional-services-for-european-smes/)** — Zinco acquires and modernises accounting and advisory practices for European SMEs. Left Lane Capital led the round, with Concept Ventures participating. *(EU-Startups)*
