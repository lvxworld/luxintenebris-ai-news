# Lux in Tenebris — AI dispatches · November 30, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 158 · https://luxintenebris.news/

## Lead Ascend-only frontier: China Telecom trains a 285B open model entirely on Huawei Ascend chips

China Telecom released Xing4.1-Preview, a 285B-parameter mixture-of-experts model with about 17B parameters active per token, native 1M context, Apache-2.0 weights and a 32-page technical report. It was trained end to end on 8,192 Huawei Ascend 910C NPUs using MindSpore, with no Nvidia GPUs in the loop — the clearest full-stack domestic training run yet produced under export controls.

Source: [@TheEastFrontier](https://x.com/TheEastFrontier/status/2127273949658583075)

## Top stories

### LeCun and Starcloud's CEO trade calculations over orbital data centers

Yann LeCun ran a back-of-the-envelope estimate using ISS thermal hardware, concluding a 120 kW orbital GPU rack would need roughly 5,000 kg of radiators, 1,000 m2 of solar panels and 8,000 kg of launch mass. Starcloud CEO Philip Johnston rebutted point by point with modern radiators and Starship-era launch costs, and Elon Musk weighed in against LeCun's analysis.

Source: [@ylecun](https://x.com/ylecun/status/2126914506026582279)

### Samsung emerges as a 2nm contender for Amazon's Graviton 6 and Google's Axion 3

With TSMC's leading-edge capacity saturated — unmet 3nm wafer demand estimated near 600,000 wafers in 2026 while Nvidia alone absorbs 55-60% of output — Samsung is reportedly in the running to fabricate Amazon's Graviton 6 and Google's Axion 3 on its 2nm node. Both chips are due in H2 2027, with initial volumes still expected at TSMC and Samsung orders starting in 2028.

Source: [Wccftech](https://wccftech.com/samsung-2nm-contender-amazon-graviton-6-google-axion-3-cpus/)

### AI data centers move into downtown skyscrapers

Developers are pitching vertical data centers inside city high-rises, 11 to 13 stories tall, citing NYU research that 97% of data centers sit in or near an urban core. Floor retrofits for heavy racks, heavy-lift elevators and stacked cooling are the main engineering obstacles, alongside neighbourhood backlash.

Source: [Tom's Hardware](https://www.tomshardware.com/tech-industry/data-centers/ai-data-centers-are-moving-into-downtown-skyscrapers-developers-propose-11-to-13-story-urban-towers-despite-heavy-floor-retrofits-and-electrical-grid-strain)

## Research & Papers

- **[PRFT: supervising only the reasoning prefix beats standard rejection fine-tuning](https://arxiv.org/abs/2611.37223)** — The method supervises only the informative reasoning prefix of teacher trajectories and drops repetitive self-checking tails. It beats standard rejection fine-tuning by 6.7 points on Qwen3.5-4B (68.0 to 74.7) and 4.7 points on Qwen3.5-9B (70.8 to 75.5) while roughly halving thinking tokens. *(arXiv)*
- **[EngineTailor has coding agents build minimal complete inference engines](https://arxiv.org/abs/2611.37129)** — Manager and worker agents generate target-scoped inference engines that keep the full execution path but drop unrelated serving code, admitting only independently verified changes. On Jetson AGX Orin it cut Pi0.5 action latency 43.0% (333.9 to 190.3 ms) and lifted Qwen c16 throughput 51.2% on SM100. *(arXiv)*
- **[Intern-Med assigns credit per reasoning step against clinical checkpoints](https://arxiv.org/abs/2611.37274)** — Built from Intern-S2-Preview with step-delimited clinical data and MedState-GPO, an RL algorithm that scores each reasoning step against clinical checkpoints. It reaches 62.4 on MedBench, a 10.6% relative gain over its 56.4 base, and averages 84.1% across six other medical benchmarks. *(arXiv)*
- **[LEAP writes robot actions as Lean 4 proofs and machine-checks them before motion](https://huggingface.co/papers/2611.36564)** — A language-model agent expresses the feasible action set of a manipulation task as a Lean 4 family over physical laws, so every action is machine-checked against the spec before the robot moves. It was validated on RoboDojo, RoboCasa365 and LIBERO-Pro. *(HuggingFace)*
- **[LongWM-Bench tests whether interactive world models remember where they have been](https://huggingface.co/papers/2611.36088)** — A 300-task benchmark with 60-180 second rollouts measuring sustained control and revisit memory, combining visual and motion metrics with per-scene checklists. Across 12 models, similar appearance consistency did not predict revisit retention, and accurate camera response often coexisted with weak physical validity. *(HuggingFace)*

## Hardware & Robotics

- **[Fire-suited robot dog endures 1,832°F blaze for 10 minutes](https://www.tomshardware.com/tech-industry/robotics/fire-suited-robot-dog-withstood-1-832-fahrenheit-blaze-in-tests-operated-for-10-minutes-in-the-extreme-heat-without-damage-lightweight-6mm-material-will-soon-be-tested-for-human-firefighters)** — Engineers at the Jiangsu Provincial Intelligent Robot Technology Innovation Center wrapped a quadruped in a 5-6mm aerospace thermal-protection suit and ran it through fires reaching 1,000°C with 5G-connected laser range-gated sensors. The lithium battery never exceeded 110°F, and the fabric is slated for trials on human firefighter gear. *(Tom's Hardware)*
- **[NextSilicon shows Arbel RISC-V server CPU test silicon at SC26](https://www.servethehome.com/nextsilicon-arbel-risc-v-cpu-shown-at-sc26/)** — NextSilicon displayed its Arbel host processor on a carrier test board at SC26: a 5nm TSMC part at 2.5GHz with a 10-wide issue core, 480-entry reorder buffer, RVV vector support and DDR5 plus CXL. It was spun out of the control processor for the company's Maverick-2 dataflow accelerator. *(ServeTheHome)*
- **[Data center developer Lian plans a $500m London IPO](https://www.datacenterdynamics.com/en/news/ai-data-center-developer-lian-plans-500m-ipo-in-london-uk/)** — AI data center developer Lian is planning an initial public offering of roughly $500 million in London, adding another capital-markets vehicle to the AI infrastructure buildout as UK investors weigh datacenter exposure. *(Data Center Dynamics)*

## Tools & Startups

- **[Wideband sells flat-fee coding-agent inference limited by speed, not tokens](https://wideband.dev/)** — Wideband offers unlimited DeepSeek V4.1 Flash to Claude Code, OpenCode and Cline for $25 a month with no five-hour windows or token caps, targeting 100 tokens per second on one continuous stream. Requests run on Microsoft Azure and prompts are not retained. *(Wideband)*
- **[Kokoro-82M distilled into a 3.27M-parameter, 13 MB TTS model](https://huggingface.co/drmhse/nano-edge-tts-standalone)** — nano-edge-tts-standalone v2.3 reproduces Kokoro's 28 English voices with 13 MB of weights and no espeak-ng, spaCy or misaki installs, running about 31 times faster than Kokoro on a single CPU thread. Weights, training chain and paper are published under Apache-2.0. *(Hugging Face)*
- **[Agents Director is a desktop workspace for AGENTS.md and CLAUDE.md files](https://github.com/candiun/agents-director)** — The open-source Tauri app edits agent instruction files with blueprints and reusable snippets, plus a Playground that runs two instruction variants against the same task to compare answers. Editing and library work stay offline; OpenAI-compatible models are optional. *(GitHub)*
- **[Supalock scans vibe-coded Supabase apps for RLS gaps and secret leaks](https://github.com/hermes-lekkas/supalock)** — A zero-dependency Python CLI with 128 curated vulnerability patterns, 76 static checks and 8 agent skills, aimed at apps generated by Lovable, Bolt, v0, Cursor and Claude Code. It installs into the major coding agents and can emit SARIF for CI. *(GitHub)*
