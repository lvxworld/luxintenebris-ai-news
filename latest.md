# Lux in Tenebris — AI dispatches · December 4, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 162 · https://luxintenebris.news/

## Lead Inference money: Baseten raises $3B at a $30B valuation as inference infrastructure demand triples revenue

The AI inference startup closed a two-tranche Series G led by Sands Capital and Altimeter at valuations of $26B and $30B, six months after a $1.5B raise at $11-13B. Its annual revenue run rate has tripled in that window, underscoring how much of the AI buildout's money is now flowing to the serving layer rather than model training.

Source: [TechCrunch](https://techcrunch.com/2026/12/03/inference-startup-baseten-raises-3b-at-30b-valuation/)

## Top stories

### Cognition reaches $78B valuation just three months after hitting $48B

The maker of Devin raised over $3B from Founders Fund, General Catalyst, Lightspeed, Khosla Ventures and Avenir, with annualized revenue up from ~$900M to $1.4B.

Source: [TechCrunch](https://techcrunch.com/2026/12/03/cognition-reaches-78b-valuation-just-3-months-after-hitting-48b/)

### Google DeepMind launches MedGemma 2, its most capable open health AI model

Built on Gemma 4, MedGemma 2 ships as a 26B model (4B active) plus a compact E4B version for offline on-device use, available on Hugging Face and Google AI Edge.

Source: [Google DeepMind](https://x.com/GoogleDeepMind/status/2128536778009108496)

### Ai2 releases MolmoWeb 2, open-weight visual web agents up to 27B

The 4B/9B/27B agents are trained with RL for complex browsing tasks and ship with weights, training data and code; the 27B model reportedly solves 75.3% of Online-Mind2Web.

Source: [Allen Institute for AI](https://allenai.org/blog/molmoweb2)

### OpenAI expands AI agents to ChatGPT Plus users worldwide, adds ChatGPT Wallet

Agents are now available globally to Plus subscribers, with the ability to complete online purchases through a new ChatGPT Wallet built with major credit card partners.

Source: [Economic Times](https://m.economictimes.com/tech/artificial-intelligence/openai-expands-ai-agents-to-chatgpt-plus-users-globally/articleshow/136388258.cms)

## Research & Papers

- **[Adaptive reasoning for vision-language-action models: think less, act better](https://arxiv.org/abs/2612.05733)** — Instead of emitting long chain-of-thought at every control step, the robot policy learns when reasoning is needed, improving performance and generalization while cutting reasoning overhead. *(arXiv)*
- **[A survey of LLM agent trajectory analysis, from failure attribution to enhancement](https://arxiv.org/abs/2612.05702)** — Covers how to attribute failures in nondeterministic, multi-turn, tool-using agent runs and how to turn that diagnosis into concrete enhancements. *(arXiv)*
- **[Thoughtful Prediction: a data-efficient pretraining objective](https://arxiv.org/abs/2612.05253)** — Proposes learning more per document than next-token compression, targeting the mismatch between compute growth and the supply of human-written web data. *(arXiv)*
- **[RubricRobustness shows rubric-based LLM benchmarks break under simple perturbations](https://arxiv.org/abs/2612.05184)** — Expert-curated rubric evaluators for long-form reasoning prove sensitive to trivial rewrites of responses, questioning their reliability as benchmarks. *(arXiv)*
- **[RLVR makes agents win more, but not necessarily reason more reliably](https://arxiv.org/abs/2612.06002)** — RL from verifiable rewards improves interactive task success without improving the reliability of visible reasoning across turns, separating outcome gains from reasoning quality. *(arXiv)*

## Open Source & Models

- **[StepFun releases Step-5: a 600B MoE with 1M context, served on Together AI](https://x.com/togethercompute/status/2128287507166933280)** — The new flagship has ~27B active parameters per token, targets agentic work and coding, and adds vision; Together AI is the launch partner. Weights appear proprietary. *(@togethercompute)*
- **[Nous Research ships OpenShell plugin (beta) for Hermes Agent](https://x.com/NousResearch/status/2128613249595699212)** — Runs agent execution inside the NVIDIA OpenShell sandbox for process isolation with keys kept outside the sandbox; users can review and revert file, cron, script and hook changes. Available on Windows 11, macOS and Linux. *(@NousResearch)*
- **[HF papers roundup: RoMA robot policies, PaddleOCR-VL-1.8, pixel-space VLMs, Synchro video world model](https://x.com/_akhaliq/status/2128579025300025471)** — Heavy vision-language and world-model activity, including RoMA (VLM as universal robot policy), Beers (pixel-space generation in pretrained VLMs) and Synchro (unified video world model). *(@_akhaliq)*

## Hardware & Robotics

- **[China unveils lifelike humanoid robot soldier ahead of Airshow China](https://www.globaltimes.cn/page/202612/1375547.shtml)** — State TV showed a humanoid operating with quadruped 'robot wolves' on combat-engineer and reconnaissance tasks, including placing demolition charges and mirroring a human operator's movements over a 5G/fiber node. *(Global Times)*
- **[Congressman accuses Nvidia and Trump of violating constitutional restrictions on GPU export fees](https://www.tomshardware.com/pc-components/gpus/congressman-accuses-nvidia-trump-of-violating-constitutional-restrictions-on-gpu-export-fees-to-china-they-were-trying-to-do-something-illegal-says-gregory-meeks)** — House Foreign Affairs ranking member Gregory Meeks charged the administration with evading constitutional limits over GPU export license fees tied to H200 and AMD chip sales to China. *(Tom's Hardware)*
- **[China proposes an 'emotions kill switch' for robot companions](https://www.theguardian.com/technology/2026/dec/03/china-proposes-emotions-kill-switch-for-robot-companions)** — Draft regulations would require companion robots to include a one-click emotional-mode shutdown, as the world's largest humanoid producer moves to regulate human-robot emotional bonds. *(The Guardian)*

## Tools & Startups

- **[Melon: an open-source browser with built-in agent orchestration](https://melon.surf/)** — A new open-source browser that ships agent orchestration and remote development support out of the box. *(Hacker News)*
- **[Readback: control Claude Code by voice](https://github.com/badedokun/readback)** — Reads Claude Code output aloud and lets developers approve its prompts by voice for hands-free coding sessions. *(GitHub)*
- **[Linedesk: a self-hosted open-source AI phone receptionist](https://github.com/linedesk/linedesk)** — Handles inbound calls on infrastructure you control, with no hosted service required. *(GitHub)*
- **[DNey Guard blocks sensitive data before it reaches ChatGPT or Claude](https://github.com/gkasinath2020/dney-guard-chrome)** — A Chrome extension that detects and intercepts sensitive data before it is pasted into AI chatbots. *(GitHub)*
- **[Warm worktrees cuts build time and disk use for coding agents](https://github.com/theblixguy/warm-worktrees)** — Reduces build time and disk usage when running coding agents across multiple Git worktrees. *(GitHub)*

## Money & Markets

- **[Aikido quadruples its valuation to $4B, becoming Europe's most valuable cybersecurity startup](https://techcrunch.com/2026/12/03/aikido-quadruples-its-valuation-to-4b-becoming-europes-most-valuable-cybersecurity-startup/)** — The Belgium-based AI developer-security platform raised a $370M Series C led by PSG Equity, with revenue up 400% in ten months to ~$100M. *(TechCrunch)*
