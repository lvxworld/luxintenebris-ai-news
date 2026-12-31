# Lux in Tenebris — AI dispatches · December 31, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 189 · https://luxintenebris.news/

## Lead CHINA SILICON: Moore Threads unveils the MTT S6000, its first all-domestic AI training GPU

At MDC 2026 in Beijing, Moore Threads showed the MTT S6000 training GPU with triple the AI compute of its S5000, plus the T1000 data-center inference chip and a liquid-cooled C256 supernode it claims scales to 100,000 GPUs and 240 EFLOPS. The all-domestic training chip landed days before new US export controls take effect January 1, though no production timeline was given.

Source: [Chip Dispatch](https://chipdispatch.com/articles/moore-threads-unveils-s6000-training-chip-t1000-and-s180-inference-parts)

## Top stories

### MIT and NVIDIA's ReDAPT adds recurrence to post-trained reasoning models without retraining from scratch

A two-stage recipe (SFT then on-policy distillation) grafts looping middle layers onto already post-trained reasoning models, adding +13.4 points on math, +19.3 on code and +17.1 on multi-turn tool use. Qwen3-8B jumps from 68.44% to 86.35% on AIME 2026.

Source: [X (@gurtej__gill_)](https://x.com/gurtej__gill_/status/2138224065399886015)

### Broadcom lends Oracle up to $15.7B to buy custom AI chips co-designed with OpenAI

The financing loop has Broadcom lending Oracle up to $15.7B to purchase custom accelerators, including 'Jalapeno' chips co-designed with OpenAI, with the loan secured by the AI racks themselves. Repayment is tied to OpenAI data-center revenue.

Source: [X (@BullTheoryio)](https://x.com/BullTheoryio/status/2138260720529678391)

### Xiaomi humanoids fold 3,294 boxes in a 20-hour autonomous shift on the new Robotics-2 model

Two Xiaomi humanoid robots ran an autonomous 20-hour box-folding shift at the company's EV factory, running on the Xiaomi-Robotics-2 foundation model announced the same day. The model scored 54.2% on zero-shot attempts across 48 varied tasks, and Xiaomi plans to open-source it.

Source: [Humanoids Daily](https://www.humanoidsdaily.com/news/xiaomi-robotics-2-humanoids-20-hour-box-folding)

### Sharon AI raises $330M led by Oaktree and signs a ~$920M GPU compute deal

The Nasdaq-listed AI cloud firm raised $330 million in a private placement led by Oaktree to fit out the first 80MW of its Albury, Australia data centre. It also signed an approximately $920 million, 4.75-year GPU compute contract with a US AI company, 25% prepaid.

Source: [The Next Web](https://thenextweb.com/news/sharon-ai-330m-albury-data-centre)

## Research & Papers

- **[Dory2.0 4B: a looped language model that teaches itself](https://huggingface.co/papers/2612.47240)** — NVIDIA's 4B looped LM reuses a shared recurrent block 1-4 times per token; raising loops from 1 to 4 lifts its 13-benchmark average from 43.3 to 58.6, matching a model with ~9x the parameters. Weights are out in BF16, NVFP4 and GGUF. *(HuggingFace)*
- **[BlenderWorks asks whether multimodal agents can do real work in Blender](https://huggingface.co/papers/2612.43824)** — The 67-task benchmark covers end-to-end 3D work in Blender verified by 505 executable checks. GPT-6.2 Sol leads at 81.4%, but even the strongest model fully solves fewer than half the tasks. *(HuggingFace)*
- **[Does looping really reduce chain-of-thought length in reasoning LLMs?](https://huggingface.co/papers/2612.45939)** — A controlled comparison of weight-tied vs untied looped Transformers across six open-weight models finds parameter reuse alone yields no accuracy gain or CoT shortening. The reported benefits of looped LLMs come from compute scaling, with looping acting only as a memory-efficient mechanism. *(HuggingFace)*
- **[PreciseGen brings precise image generation and editing to unified multimodal models](https://huggingface.co/papers/2612.47191)** — Adobe's plan-and-execute framework lets the understanding tower produce explicit object-level bounding-box plans that the generation tower executes, with no extra trainable parameters. It introduces the PreciseGen360K dataset for fine-grained generation and editing. *(HuggingFace)*
- **[WorldBind anchors persistent world generation to surfel geometry and keyframe textures](https://huggingface.co/papers/2612.47186)** — TencentARC's video world model couples explicit 3D surfel geometry with historical keyframe textures to suppress closed-loop drift, outperforming existing explicit-3D and retrieval-based memory systems on long-horizon roaming benchmarks. Models are released on Hugging Face. *(HuggingFace)*

## Waves & Weights

- **[ACE Music V1 Flash: open-weight song generation that streams faster than it plays](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)** — The local-inference edition generates whole sung songs up to 10 minutes in 30 languages from one prompt, built on a Qwen3.5-2B looped transformer with a DiT and audio decoder, with first audio in ~4.4 s on an RTX 5090. Weights are on Hugging Face with INT4/INT8/FP8/MLX variants down to 8 GB GPUs, and it holds the highest open-weight WildSongBench score (6.582, ahead of YuE2's 6.494). *(HuggingFace)*
- **[Qwen3-TTS hits the browser and CPU with ONNX and Q4 ports within 48 hours](https://huggingface.co/BricksDisplay/Qwen3-TTS-12Hz-0.6B-Base-ONNX)** — Two independent ports arrived Dec 30-31: an ONNX build of the 0.6B base model ready for the browser, and a CPU-Q4 packaging of the 1.7B base for local inference without a GPU. Community variants including VoiceDesign re-hosts and CoreML ANE exports followed within days. *(HuggingFace)*
- **[Meta's Stem Fission sets a new open state of the art in music source separation](https://github.com/facebookresearch/stem-fission)** — MIT-licensed code and checkpoints condition on features from the PupuM2D self-supervised music foundation model, splitting songs into vocals, drums, bass and other; human listeners rate its output on par with ground-truth stems. The small model runs in ~4 GB VRAM and kept trending through Dec 30-31. *(GitHub)*
- **[MOSS-TTS shrinks to 100M parameters as an ONNX port](https://huggingface.co/BricksDisplay/MOSS-TTS-Nano-100M-ONNX)** — BricksDisplay published an ONNX export of MOSS-TTS-Nano-100M, continuing their line of small-speech-model ports that make open TTS runnable in browsers and low-power runtimes. It is the third small-TTS ONNX re-host this week from the same publisher. *(HuggingFace)*
- **[YuE2-Turbo: 1.68x faster concurrent inference for open song generation](https://github.com/NoizAI/YuE2-Turbo)** — NoizAI's YuE2-Turbo (Apache-2.0) runs the same YuE2 model and recipe with concurrent batched inference, reporting 1.68x faster per song. It lands alongside YuE2-Studio, the local song generator with an editable score. *(GitHub)*
- **[HT-Demucs packed for Apple Silicon and edge with a CoreML/ONNX port](https://huggingface.co/nilsbc/pansecho-htdemucs-coreml-onnx)** — A new CoreML+ONNX conversion of Facebook's HT-Demucs music separator brings classic four-stem separation to the Apple Neural Engine and ONNX runtimes, complementing this week's newer Stem Fission for laptop and phone users. *(HuggingFace)*

## Hardware & Robotics

- **[Intel Israel reveals an inference-focused AI accelerator in development](https://www.calcalistech.com/ctechnews/article/rygq00czz7l)** — Intel VP Karin Eibschitz Segal showed a development-stage GPU designed from the ground up for running models and AI agents rather than training. She argued agent-heavy data centers will flip the CPU:GPU ratio from 1:8 to as much as 2:1. *(Calcalist Tech)*
- **[ROBOTIS shows its AI Sapiens humanoid backflipping, and a sim-to-real pipeline](https://en.edaily.co.kr/news/eda202612305235/)** — Korea's ROBOTIS released a video of its bipedal AI Sapiens humanoid performing backflips and mid-air spins, trained in NVIDIA Isaac Sim/Isaac Lab with reinforcement learning and closed sim-to-real with its own Dynamixel actuators. It will open design blueprints and source code at CES 2027. *(EDAILY)*
- **[Emotiv and Donut Robotics to demo a brain-controlled humanoid at CES 2027](https://www.roboticsbusinessnews.com/news/14/4183/emotiv-and-donut-robotics-partner-to-advance-brain-controlled-humanoid-robots-and-hands-free-human-robot-interaction-at-ces-2027.html)** — Donut Robotics' cinnamon 2 humanoid will be directed via Emotiv's non-invasive EPOC X EEG headset, hands-free and voice-free, aimed at loud worksites, healthcare and accessibility. Donut is also developing its low-power 'Gamma' AI chip for offline generative AI on humanoids. *(Robotics Business News)*

## Tools & Startups

- **[Warp STT: 16MB speech recognition running in WebAssembly](https://chuanqisun.github.io/warp-stt/)** — A Show HN project ships a ~16MB speech-to-text model that runs fully in the browser via WebAssembly, no server or GPU required. *(Hacker News)*
- **[PCBsmith turns a YAML file into a routed KiCad PCB](https://github.com/wellkilo/pcbsmith)** — PCBsmith converts a ~45-line YAML board description into a routed KiCad PCB, automating schematic-to-layout for hobbyist hardware. *(GitHub)*
- **[Realdetector MCP: a prompt-injection firewall for AI agents](https://realdetector.ai/agents)** — Realdetector launched an MCP server that acts as a reality check and injection firewall, screening content before it reaches AI agents. *(Hacker News)*
- **[Mx: a coordination layer for parallel coding agents](https://github.com/robinsadeghpour/mx-agents)** — Mx is an open-source coordination layer for running multiple coding agents in parallel, managing workspaces and task handoff. *(GitHub)*
- **[Refactory automates TypeScript refactoring with Lean 4 proofs](https://refactory.uriv.me/)** — Refactory proves behavior preservation with Lean 4 to make large-scale TypeScript code changes verifiably safe. *(Hacker News)*

## Money & Markets

- **[Pudu Robotics raises ~$150M at over $2B valuation](https://en.yna.co.kr/view/RPR20261230005800353)** — The commercial robotics and embodied AI company secured roughly $150 million, pushing its post-money valuation above $2 billion, with funds going to new products, manufacturing expansion and R&D. Pudu has shipped over 150,000 robots across 100+ countries under a 'One Brain, Multiple Embodiments' strategy. *(Yonhap News Agency)*
- **[Rerun raises $36M Series A led by Spark Capital at $185M valuation](https://dealroom.co/news/185724-rerun-raises-36m-series-a-for-robotics-data-valued-at-185m/)** — The Stockholm-based maker of multimodal data infrastructure for robotics and physical AI raised $36 million (SEK 380M), up more than 180% from a year earlier. Its database is in open beta with usage tied to Hugging Face LeRobot, Google, Meta, NVIDIA and Unitree projects. *(Dealroom)*
- **[Kauel closes $28M Series B at $350M valuation](https://app.fundz.net/fundings/kauel-funding-round-series-b-c64181)** — The Chilean-founded computer-vision and digital-twin company, which monitors critical infrastructure like energy lines and pipelines for 100+ industrial clients, roughly doubled its 2025 valuation in the round led by A4X4 Investment Fund. *(Fundz)*
- **[Mobilint raises $41.3M Series C for edge NPUs](https://agenccy.ai/ai-funding/2026-12/30/)** — The South Korean AI-chip startup raised a $41.3 million Series C announced December 30, one of the largest Korean AI-chip raises of the month. No lead investor was named in the aggregated listing. *(Agenccy AI Funding Tracker)*
- **[Bamboocloud raises nearly RMB 300M Series D for AI agent governance](https://www.unite.ai/bamboocloud-raises-nearly-rmb-300m-series-d-for-ai-agent-governance/)** — The Chinese identity-and-access vendor will build verifiable agent identities, task-level dynamic permission controls and tamper-proof audit chains. Backers include state-owned platforms Shenzhen Nanshan Strategic Emerging Industry Investment and Hunan Energy Group's Xiangtou Fund. *(Unite.AI)*
