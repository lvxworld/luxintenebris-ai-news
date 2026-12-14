# Lux in Tenebris — AI dispatches · December 14, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 172 · https://luxintenebris.news/

## Lead Export Leak: Deleted GitHub posts suggest Baidu trained ERNIE on 6,144 banned Nvidia B300 GPUs

A PaddlePaddle developer posted, then deleted, bug-report lines describing a training run on an unnamed "B30Z" cluster whose specs match Nvidia's B300: 275GB per chip, SM 10.3 compute. At eight GPUs per node across 768 servers that is roughly three times the 2,048 H800s DeepSeek used for V3. Baidu appears to have trained ERNIE-5.5-Omni-Flash on the hardware, which U.S. export controls bar Nvidia from selling into China.

Source: [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/deleted-github-bug-report-posts-suggest-baidu-trained-ai-models-on-6-144-banned-nvidia-b300-gpus-disguised-b30z-cluster-packs-3x-the-chips-deepseek-used-for-v3)

## Top stories

### Huawei to detail a 4,096-bit custom HBM stack at ISSCC 2027

A 64-channel interface twice as wide as HBM4, with integrated memory controllers and five hybrid-bonded wafer layers, aims for HBM4-class bandwidth at roughly half the per-pin data rate — a route around China's lack of advanced DRAM process.

Source: [Tom's Hardware](https://www.tomshardware.com/pc-components/dram/huawei-to-detail-new-64-channel-4-096-bit-custom-hbm-at-trade-show-5-layer-hybrid-bonded-design-doubles-hbm4-width-to-bypass-chinas-process-limits)

### LeCun says AMI Labs raised $1B to turn JEPA research into systems

LeCun credits the roughly 4,300 JEPA papers published since 2022, and the research community around them, with enabling the raise, and compares the research-to-product lag to the six years between "Attention Is All You Need" and ChatGPT.

Source: [@ylecun](https://x.com/ylecun/status/2132046597387178193)

## Research & Papers

- **[MIT CSAIL's activation contexts give agents a second channel beside text tokens](https://x.com/omarsar0/status/2132199382548394262)** — Small adapters feed information directly into a frozen model's embeddings, residual streams and KV pairs. Reported results include 9-19x fewer tokens on retrieval QA, a 10x token cut on LongHealth at 79.5% accuracy, and 86.6% versus about 77% on DeepMath sub-agent coordination. *(@omarsar0)*
- **[ReCaP runs compiled robot policies and calls an LLM only when something breaks](https://arxiv.org/abs/2612.17848)** — A zero-token coded monitor watches execution and hands control to a recovery agent on an upset. On roboSEUBench it lifts task success to 62% over compiled code-as-policy baselines while cutting nominal runtime output tokens 11.5x, with recovery validated on a 7-DoF xArm7. *(arXiv)*
- **[HARVEST rescues failed agent questions with actions from the agent's own verified traces](https://arxiv.org/abs/2612.17878)** — The self-training loop retrieves actions from previously verified trajectories on similar questions, then trains on guided rollouts after removing the guidance. Across five benchmarks and three models it adds 0.4 to 4.9 points of average pass@1 while cutting training compute 88%. *(arXiv)*
- **[CHARMED splits medication recommendation into a small planner and deterministic control](https://arxiv.org/abs/2612.17860)** — On MIMIC-IV the harness raises Qwen3-1.7B candidate recall from 0.9105 to 0.9565 and eliminates invalid-action terminations, from 243 to zero; GRPO post-training lifts the selector's admission-averaged F1 from 0.4465 to 0.4931. *(arXiv)*
- **[Premix co-schedules KV and recurrent-state caches for hybrid LLM serving](https://arxiv.org/abs/2612.17776)** — Caches are placed on a RadixGraph so eviction is near-optimal, with tiered memory and replica scheduling behind it. On agentic workloads across three hybrid models it reports 2.8-7.1x higher throughput, 1.9-2.0x lower mean TTFT and 59-99% of the gap to an offline-optimal cache closed. *(arXiv)*

## Open Source & Models

- **[Panda-1 ships writing adapters on Qwen4-35B-A3B, Inkling-2-Mini and Gemma-4-E2B](https://huggingface.co/aicodeking2/panda-1)** — AICodeKing released three LoRA adapters (Panda-1, Mini, Nano) preference-tuned for conversational prose rather than benchmarks. The authors openly flag weak instruction-following and occasional confabulation, and ship under a custom "mit-attribution-panda" license. *(Hugging Face)*
- **[moss bakes retrieval into the decode path for agent workloads](https://github.com/usemoss/moss)** — The YC F25 inference engine runs retrieval inside inference instead of as a separate tool call, ships Python and TypeScript SDKs plus an OpenAI-compatible API, and claims sub-200ms time-to-first-token on its fastlane-1 model. The repo is at about 5.6k stars. *(GitHub)*
- **[SGLang meetup in Sydney spotlights Ripple-65B Preview and DaisyRose-27B](https://x.com/lmsysorg/status/2132183055679066595)** — LMSYS Org and RicursiveAI drew more than 200 people during NeurIPS 2026, with talks on cross-chip SGLang serving, multi-GPU rollouts on Nvidia B300s, and training DaisyRose-27B with the Miles framework. *(@lmsysorg)*

## Hardware & Robotics

- **[SMIC co-founder says China is now five to six years behind TSMC, up from one](https://www.tomshardware.com/tech-industry/semiconductors/co-founder-of-chinas-leading-chipmaker-says-country-is-now-five-or-six-years-behind-tsmc-collapsing-from-one-year-at-its-best-smic-blames-us-restrictions-on-chipmaking-equipment)** — Xie Zhifeng, who helped found SMIC in 2001 and spent 17 years competing with TSMC, blamed export controls on EUV lithography, inspection gear, EDA tools and materials, and called China's AI chip startups a capital bubble that will leave two or three survivors. *(Tom's Hardware)*
- **[China shows a 1,010-drone drill with 610 AI interceptors at Airshow China](https://www.tomshardware.com/tech-industry/drones/china-showcases-1-010-drone-swarm-warfare-drill-at-airshow-china-2026-610-ai-driven-interceptors-use-nets-blasts-and-collisions-to-finish-off-400-uav-assault-with-triple-layer-defense)** — Footage at China Electronics Corporation's booth depicted a 400-drone assault on a strategic facility met by a three-layer defence. Defenders claim the swarm was thinned to 100 before 610 interceptors using collision, capture nets and directional blasts launched. *(Tom's Hardware)*
- **[Tesla's Cybercab paid service opens in Miami at $5 a ride](https://www.tomshardware.com/tech-industry/robotics/tesla-cybercab-rider-held-hostage-by-a-cat-during-usd5-per-ride-miami-launch-elon-musk-promises-improvements-are-coming-after-two-minute-standoff)** — Public rides began December 10, Tesla's latest U.S. city after Austin launched in September. A widely shared rider video shows the vehicle waiting about two minutes for a cat in the road, with Musk replying that "improvements are coming". *(Tom's Hardware)*

## Tools & Startups

- **[Universal Audio opens a beta for vibecoded plugins in its LUNA DAW](https://www.theverge.com/tech/1055567/universal-audio-is-adding-vibecoded-custom-plugins-to-its-luna-daw)** — UA Universe lets users create and share custom music-making add-ons by prompting an agent: LUNA Builder turns prompts into add-ons, styles their UI and lets them drive the DAW and UAD plugins. *(The Verge)*
- **[Carillon runs a 35B mixture-of-experts model across a ring of CPU-only PCs](https://github.com/lucapersichini/carillon)** — The MIT-licensed Rust project splits Qwen3.6-35B-A3B across ordinary machines with no GPUs at all, with a chat interface and a coding agent on top. *(GitHub)*
- **[Superglass renders architecture diagrams in 2D and 3D that agents can edit](https://superglass.dev/)** — The local, open-source editor simulates load and exposes each diagram through a CLI and MCP server, so coding agents can read and modify the architecture directly. *(Superglass)*
- **[Safe C project checks C and C++ memory safety at compile time](https://safe-c-project.github.io/)** — A static analyzer built into Clang verifies memory safety without inventing a new language dialect; the post drew more than 300 points on Hacker News within a day. *(Safe C Project)*
- **[Gravity Linux ships an alpha for M4 Macs with Vulkan 1.4 and AAA gaming](https://gravitylinux.org/blog/m4-release/)** — The Fedora-based distro adds external monitors over USB-C, an overhauled audio stack and a new GUI installer offering KDE, GNOME or Sway, with untested devices gated behind a developer-mode flag. *(Gravity Linux)*

## Italia AI Spotlight

- **[Framework Security's CEO says AI gave attackers a 100x speed boost](https://startupitalia.eu/startup/dopo-ventanni-nella-difesa-oggi-guida-una-startup-di-cybersicurezza-con-i-computer-quantistici-rischiamo-lhackmageddon/)** — Giovanni Ronconi said AI has accelerated the attack phase a hundredfold and warned that open models can be turned "heretic" by ordinary users, calling for a supra-national body able to audit AI companies. The startup took part in Nana Bianca's first Cybershield cohort. *(StartupItalia)*
- **[Italian Datacenter Association says many AI data center fears were imported from the U.S.](https://startupitalia.eu/tech/la-paura-fa-90-data-center-possiamo-convivere-con-le-cattedrali-dellai-beltramino-ida-molte-paure-le-abbiamo-importate-dagli-usa/)** — President Luca Beltramino told StartupItalia that every 100 megawatts of installed power generates about 3,000 direct and indirect jobs and 3 billion euros of added value in four years, while Italy still has no national data center law. *(StartupItalia)*
- **[Techbricks launches an AI-native venture builder to turn patents into deep tech startups](https://www.economymagazine.it/techbricks-trasforma-brevetti-e-ricerca-in-startup-deep-tech/)** — The Rome-based operator, one of nine picked by Lazio Innova for Venture Tech Lazio, targets up to 14 startups in three years with 2.15 million euros of co-investment, and runs a Frontier Lab that uses agents to speed up prototyping of university research. *(Economy Magazine)*
- **[Siemens Italia: the Italian risk in physical AI is deployment, not frontier models](https://startupitalia.eu/tech/physical-ai-siemens/)** — A StartupItalia report on how manufacturing know-how is being turned into physical AI, with managing director Floriano Masoero arguing the gap that matters is industrial rollout, including a Parma line where a robot tested recovery strategies on a digital twin first. *(StartupItalia)*
