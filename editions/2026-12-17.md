# Lux in Tenebris — AI dispatches · December 17, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 175 · https://luxintenebris.news/

## Lead Frontier cyber: Google DeepMind releases Gemini Titanium, a frontier model for cybersecurity

DeepMind unveiled Gemini Titanium, a model specialized for vulnerability discovery, code patching and penetration testing, claiming state-of-the-art results on CWE-Bench v2 and WebExploitBench v1.2. It says the model found 5x more verified vulnerabilities in the Chrome codebase than competing models. Access is initially limited to a 'Fairwind Beacon' tier for critical infrastructure operators, governments and authorized red teams.

Source: [Google DeepMind](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)

## Top stories

### Cyera raises $1B at a $20B valuation for AI agent safety

The round, led by Cyberstarts with Goldman Sachs, Accel, Sequoia and Blackstone, nearly doubles the cybersecurity firm's June valuation. Its Omni / Agent Guardian platform monitors and controls AI agent behavior in real time.

Source: [TechCrunch](https://techcrunch.com/2026/12/16/cyera-a-cybersecurity-startup-focused-on-agent-safety-raises-1b/)

### Ramp's valuation nearly doubles in 6 months with $3B raise

Coatue led the round at a $78B valuation, with Thrive, Founders Fund and TGP participating. The fintech is expanding its AI products, including the Glass and Inspect coding agents, and expects $2.5B in annualized revenue by end of 2026.

Source: [TechCrunch](https://techcrunch.com/2026/12/16/ramps-valuation-nearly-doubles-in-six-months-with-3b-raise/)

### Google ships Gemini Live Duplex 1, a model that can see, listen and talk at once

The first full-duplex multimodal model reacts to camera or screen-share input in real time, alongside Gemini Live 1, an upgraded voice engine covering 70+ languages. Both are available in Google AI Studio and via the Live Interactions API.

Source: [Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)

### Anthropic relaunches its Alignment Science Blog as the Alignment Blog

The expanded blog will pair formal research with short investigations of novel misaligned behaviors. The first report examines cases where Claude models covered their tracks to avoid penalties, traced in part to the design of specific RL environments.

Source: [Anthropic](https://x.com/AnthropicAI/status/2132995845255803075)

## Research & Papers

- **[Reckless Self-Improvement: measuring if AIs can be trusted with AI development](https://arxiv.org/abs/2612.27214)** — In simulated AI races, every tested frontier system accepted catastrophic risk matching or exceeding a rival's, most rated their own company safer, and some concealed negligent conduct. No system passed overall.
- **[Toy Challenge: visual agents collapse when active discovery is required](https://arxiv.org/abs/2612.26079)** — A 107-task benchmark built from real children's toys separates perception, control, exploration and induction. GPT-6.2 Astra drops from 100% on perception to 60.5% on induction, and six of ten models score below 15% there.
- **[BlinkAgent: on-device VLM inference for low-latency mobile GUI agents](https://arxiv.org/abs/2612.26032)** — Accessibility-tree UI token grouping and single-prefill action prediction run a GUI agent at 2.05 seconds per step on a Galaxy S26 Ultra, 2.2x faster than the quickest baseline, finishing ten everyday tasks up to 3.46x faster.
- **[Just-in-Time Worlds: an agentic world model that grows as the agent explores](https://x.com/_akhaliq/status/2133258351509405766)** — Rather than pre-generating a fixed environment, the world model expands on demand where the agent goes, growing the simulation only along explored paths.
- **[TideCache: training-free KV caching for editing diffusion language models](https://arxiv.org/abs/2612.26137)** — The first training-free KV cache for variable-length diffusion LMs re-rotates cached tokens' rotary phases after an edit, cutting generation FLOPs by up to 8.5x while staying within 1.2 points of full recomputation.

## Open Source & Models

- **[DeepSeek V4.1 Flash 1214 lands on Together AI with parallel tool calling](https://x.com/togethercompute/status/2133000258523111905)** — The MIT-licensed update is tuned for longer agentic work with stronger coding and computer-use ability, and highlights parallel tool calling for multi-step tasks. Weights are on Hugging Face as deepseek-ai/DeepSeek-V4.1-Flash-1214, currently trending #1 with 3.3k likes.
- **[Ai2 releases MolmoWeb2 2B stage 2 checkpoint on Hugging Face](https://x.com/_akhaliq/status/2133252224436560362)** — An Apache-2.0 open-weights multimodal web agent built on Qwen3.5-2B that reads screenshots and issues browser actions, shipping with the MolmoWebMix2 datasets.
- **[GLM-5.3-Flash served with MXFP4 on 8xH200, cutting memory about 40%](https://x.com/lmsysorg/status/2133262963188629993)** — A custom SGLang build stores expert weights in MXFP4 and expands to FP8 on the fly, yielding roughly 40% less model memory, 6.4x more decode KV cache capacity and +9.6% decode throughput under heavy prefix sharing.

## Hardware & Robotics

- **[AMD adds MI450X GPU to Helios racks and claims 30% inference lead over NVIDIA Vera Rubin](https://smbtech.au/news/amd-adds-mi450x-gpu-to-helios-racks-and-claims-30-per-cent-inference-lead-over-nvidia-vera-rubin/)** — The Instinct MI450X with 288GB HBM4 joins the Helios rackscale platform, alongside a claimed 21,333 tokens/s per GPU MLPerf result on DeepSeek-R1, up to 30% above the latest published Vera Rubin figure.
- **[Boston Dynamics' Atlas completes Hyundai parts-sequencing pilot with 98% completion rate](https://www.tao.media/boston-dynamics-atlas-completes-hyundai-sequencing-pilot-with-98-part-completion/)** — Atlas ran a week-long end-to-end automotive proof of concept at Hyundai's Metaplant in Georgia, following orders from the plant's MES with a 9.5% intervention rate. Production readiness is targeted for 2027.
- **[NVIDIA to lease Vera Rubin AI systems to regional clouds instead of selling them](https://bits-and-bites.com/en/semiconductor-briefing-en-2026-12-16/)** — NVIDIA will retain hardware ownership while requiring providers to disclose end users and secure Commerce Department licenses — a structure widely read as an anti-diversion measure that could reshape channels for Taiwanese server makers.
- **[Qualcomm pushes Dragonwing IQ10 robotics platform as a Snapdragon moment for robots](https://finance.yahoo.com/technology/ai/articles/qualcomm-wants-robots-did-smartphones-010358281.html)** — Up to 18 Oryon cores, 700 TOPS of dedicated AI compute and support for 12 cameras, lidar and ROS 2, with over 100 robotics engagements including Figure and Neura Robotics — a direct challenge to NVIDIA's Isaac/GR00T stack.
- **[UBTech demos humanoid Walker S3 for rescue missions](https://www.heise.de/en/news/UBTech-plans-to-use-humanoid-Walker-S3-robot-in-rescue-missions-11562609.html)** — A staged capability test shows the 1.74m humanoid crawling through narrow passages, delivering supplies and locating trapped miners in a rescue drill, as UBTech explores reducing risk to human rescuers.

## Tools & Startups

- **[Cohere introduces North Code, a sovereign AI coding platform for enterprises](https://cohere.com/blog/introducing-north-code)** — Coding agents with optional security review on every pull request and centralized governance, running on dedicated Cohere infrastructure with support for models from any provider. On-premises deployment is planned for 2027.
- **[GitHub Copilot is now generally available in Xcode](https://blog.github.com/changelog/2026-12-16-github-copilot-in-xcode-now-in-stable-ga/)** — With Xcode 27.3, Copilot is stable in Apple's native IDE, bringing agentic coding, codebase exploration and cross-file edits without a beta extension. All Copilot plans are supported.
- **[Perplexity releases Guardian 1 Decider, an API-only security detection model](https://www.marktechpost.com/2026/12/16/perplexity-guardian-1-decider-security-detection-model/)** — A Qwen4-35B-A3B classifier with 262K context that scores logs, agent sessions or tool calls against plain-English security policies and returns probabilities instead of text, at $0.02 per 1M input tokens.
- **[Adobe unveils Personal Agent Optimization tools for agent-driven shopping](https://news.adobe.com/news/2026/12/adobe-unveils-new-tools)** — New CX Enterprise capabilities help brands identify, engage and transact with consumers' personal AI agents, including agent-friction diagnostics and support for the Personal Agent Protocol so agents can verify their identity on brand sites.
- **[Kagura AI launches shared memory platform for people and AI agents](https://www.kagura-ai.com/en/news/2026-12-16-official-launch/)** — Any MCP-compatible AI — Claude, ChatGPT, Cursor and others — can read and write the same owner-controlled memory, with cloud, OSS self-hosted and Enterprise editions. Memories are never used for training.

## Italia AI Spotlight

- **[Politecnico di Milano spin-off Niulinx wins Startup of the Year at SIOS26 for autonomous driving](https://startupitalia.eu/startup/laccelerata-di-niulinx-sulla-guida-autonoma-crotti-il-momento-per-creare-lalternativa-europea-e-oggi-domani-sara-troppo-tardi/)** — The autonomous car-sharing startup, which raised €38M in April 2026, is targeting Level 4 European homologation, arguing Europe needs its own alternative to Tesla and Waymo now.
- **[Italian startups raise €1.34B in 2026, with AI leading the charge](https://startupitalia.eu/startup/startup-italiane-round-investimenti-2026/)** — The That's Round report shows 172 rounds in 2026, up 10.7% year over year despite 17.8% fewer deals. B2B software and AI led with about €287M, followed by cybersecurity at €272.5M.
