# Lux in Tenebris — AI dispatches · December 28, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 186 · https://luxintenebris.news/

## Lead Cryptanalysis Safeguards: Google DeepMind adds dedicated cryptanalysis safeguards to Gemini

Google DeepMind updated its Generative AI Prohibited Use Policy to explicitly prohibit using Gemini to reduce the security of widely used cryptography. Safeguards rolling out on Gemini Carbon and Neon block cryptanalytic attacks while keeping defensive security work and research allowed.

Source: [Google DeepMind](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)

## Top stories

### Kawasaki Heavy CEO calls the humanoid factory race "almost meaningless"

In a Financial Times interview published December 27, Yasuhiko Hashimoto said he has not yet seen a humanoid doing real work in mass production and argued purpose-built machines win on repetitive manufacturing lines. He still sees a role for general-purpose humanoids in multi-task maintenance work.

Source: [TMCnet](https://insight.tmcnet.com/insight/humanoid-robots-face-a-factory-reality-check-kawasaki-ceo-says-b8c1f7)

### Mizuho forecasts custom ASIC shipments overtaking GPUs in 2027

A Mizuho Securities note projects custom ASIC share of AI accelerator shipments rising from about 41% in 2026 to 54% in 2027, naming Broadcom as the main beneficiary and flagging OpenAI's Jalapeño as an inference-optimised driver.

Source: [Open Market Notes](https://openmarketnotes.com/briefing/mizuho-forecast-custom-chips-could-account-more-than-half-global-ai-chip-shipments-2027-reaching/)

### Simon Willison tests Muse Glimmer 1.5 fully offline

Willison downloaded the open-weight Muse Glimmer 1.5, cut the machine off the internet and used it to generate 3D models, as an argument for how far self-contained local models have come.

Source: [simonw](https://x.com/simonw/status/2137121683232461003)

## Research & Papers

- **[Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure](https://arxiv.org/abs/2612.41435)** — Ramulus keeps each line of research in a program-maintained tree of claims so work persists across agent sessions and campaigns. It determined the worst-case stretch factor of planar Delaunay triangulations, a problem open for nearly four decades. *(arXiv)*
- **[RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](https://arxiv.org/abs/2612.41437)** — A generalist robot-use agent trained from Qwen3.8-27B with online RL alone across 13,890 scenarios spanning seven simulators, five physics engines and ten robot embodiments, plus harnesses for cross-embodiment exploration and async rollout balancing. *(arXiv)*
- **[HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models](https://arxiv.org/abs/2612.41283)** — HyLin pairs global context compression with exact token-level retrieval and exploits heterogeneity across modalities, heads and depth, arguing visual rows are compressible while text rows need exact retrieval. *(arXiv)*
- **[Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses](https://arxiv.org/abs/2612.41397)** — A threat model in which two modified components from different carriers — skills, memory, MCP tools — each pass individual review yet violate a security boundary when combined. CrossCraft, a red-teaming framework, splits a violation into complementary parts across carriers. *(arXiv)*
- **[WAM beats VLA on most tasks in a controlled comparison](https://arxiv.org/abs/2612.41454)** — Identically designed 638M-parameter flow-matching action experts trained on the same robot demonstrations, one on a Qwen3-VL-8B VLA backbone and one on a Wan2.2-TI2V-5B world action model. The world action model wins 62 of 114 tasks across LIBERO and Robo. *(arXiv)*

## Hardware & Robotics

- **[UBTECH builds its 5,000th industrial humanoid robot](https://theroboticsmedia.com/article/ubtech-5000th-industrial-humanoid-walker-s3-liuzhou)** — UBTECH rolled out its 5,000th industrial humanoid, a Walker S3, at its Liuzhou plant on December 26, roughly four times the cumulative total it reported a year earlier. The line is designed for more than 10,000 units a year, about one robot every 10 minutes. *(The Robotics Media)*
- **[AGIBOT and Chimelong launch a daily 101-robot parade](https://www.dronenews.org/story/101-agibot-robots-now-parade-and-dance-every-day-at-a-theme-park-in-southern-china)** — AGIBOT and Chimelong Group began a daily parade on December 25 at the Chimelong Spaceship park in Zhuhai: 48 humanoids and quadruped robots on a 216-metre route, with 53 more joining the finale. The resort now uses AGIBOT robots at over 100 locations. *(DroneNews.org)*
- **[New Unigroup powers on a 3D near-memory GPGPU in Tianjin](https://pandaily.com/new-unigroup-3d-near-memory-gpgpu-chip-powered-on-tianjin)** — A New Unigroup chip subsidiary powered on its 3D near-memory GPGPU in Tianjin on December 23 and passed its test items, stacking DRAM directly over logic dies without HBM3 or HBM4. The design claims up to 120 GB per chip, with system-level validation still ahead. *(Pandaily)*
- **[Suzhou starts China's first 8-inch silicon photonics mass-production line](https://pandaily.com/suzhou-taihu-photonics-valley-8-inch-silicon-photonics-mass-production-line)** — An 8-inch, 90nm silicon photonics line in Suzhou's Taihu Photonics Valley went into operation on December 26 with its first production wafer unveiled, targeting 60,000 wafers a year and starting with 1.6T optical interconnects for AI data-centre links. *(Pandaily)*

## Tools & Startups

- **[OxMCP mounts MCP servers as a folder of shell commands](https://github.com/anatolykoptev/oxmcp)** — OxMCP exposes each MCP server as a read-only filesystem mount where tools are executables and resources are files, so agents read only what they need. The author reports about 60x fewer tokens than loading full tool schemas (22.5k versus 0.33k for two servers and 49 tools). *(GitHub)*
- **[AgentRules & MCP Guard: a security linter for agent rule files and MCP configs](https://github.com/yannabadie/agentrules-mcp-guard)** — A local-only editor extension and CLI that scans AGENTS.md, CLAUDE.md, .cursorrules and mcp.json for hidden Unicode tag prompt smuggling, Trojan Source bidi characters, hardcoded keys and unpinned npx servers across 18 rules. *(GitHub)*
- **[Dither: a programming language for creative coding](https://dither-lang.netlify.app/)** — Dither is a new C-like language aimed at creative coding, with Processing-style immediate-mode drawing, direct sound-card output, GPU-accelerated 3D graphics, a browser editor and a Scratch-like block editor. It drew 195 points on Hacker News. *(Dither)*

## Italia AI Spotlight

- **[Philosophers, historians and linguists: Milan's gig workers who train AI](https://milano.repubblica.it/cronaca/2026/12/28/news/addestratori_intelligenza_artificiale_chi_sono_precari_professionisti-425829397/)** — Italian professionals — professors and researchers among them — are paid up to 100 euros an hour to annotate and teach AI agents to handle human conversations, with interviews conducted by a chatbot. la Repubblica describes the work as largely precarious and concentrated in Milan. *(la Repubblica (Milano))*
- **[Italian care company's AI avatar companion for the elderly now understands dialects](https://www.lastampa.it/torino/rubriche/un-mondo-di-salute/2026/12/28/news/avatar_anziani_comprende_dialetti_solitudine-15837203/)** — Agrate Brianza-based International Care Company promotes 'Un Amico per Te', a conversational avatar with voice and video for elderly users, built in-house on OpenAI models and HeyGen and able to follow colloquial speech and regional dialect variants. *(La Stampa)*

## Money & Markets

- **[NanoTrix raises funding for 3D-stacked AI inference chips](https://chinaaiwire.com/news/nanotrix-3d-dram-ai-inference-chips)** — The Chinese chip startup raised hundreds of millions of yuan across two early rounds to mass-produce its Fuguang inference chips, which stack custom DRAM onto logic. Investors include Vision Plus Capital and SenseTime's Guoxiang Capital; it is now raising at a 10bn yuan valuation. *(China AI Wire)*
- **[Qijia Technology raises Pre-A for AI virtual organ models](https://dev.to/976905690/qijia-technology-raises-tens-of-millions-of-yuan-for-ai-virtual-organs-2ahp)** — The Shanghai/Suzhou startup closed a Pre-A round worth tens of millions of yuan to build multimodal, cross-scale AI virtual organ models on human organoid data, co-led by Huafang Capital and Shanghai Science and Technology Investment. *(DEV Community)*
- **[LG Technology Ventures joins SiMa.ai's $150M Series C](https://shattered.io/lg-sima-ai-150m-series-c-amount-undisclosed-dec-28/)** — LG Technology Ventures participated in the $150 million Series C of edge-AI chip startup SiMa.ai, reported December 28. LG confirmed participation but disclosed neither the amount nor the date. *(Shattered)*
