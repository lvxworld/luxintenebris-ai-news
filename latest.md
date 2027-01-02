# Lux in Tenebris — AI dispatches · January 2, 2027

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 191 · https://luxintenebris.news/

## Lead The Llama Tapes: LeCun breaks silence on Llama's origins and why he really left Meta

In a detailed New Year's Day thread, Yann LeCun says Llama-1 was built by a 12-person FAIR Paris team, that he was never involved in Meta's GenAI or LLM strategy, and that shrinking resources for non-LLM research drove his exit. He is now betting on JEPA and world models at AMI Labs, and the thread ignited an architecture debate that drew a Schmidhuber reply.

Source: [X (@ylecun)](https://x.com/ylecun/status/2139008066280399215)

## Top stories

### Anthropic engineering chief publicly apologizes for two Claude privacy incidents

Rahul Patil apologized for chat titles and location data reaching a fraud vendor through a cloaked subdomain, and for a secret device check. He committed to publishing privacy principles, auditing vendors and expanding privacy staffing.

Source: [X (@AnthropicAI)](https://x.com/AnthropicAI/status/2138823724597948788)

### Figure AI opens 'The Loop,' where 400 humanoid robots wash dishes around the clock

The lab has 400 robots practicing dishwasher loading autonomously under the Helix control model, sharing every success and failure fleet-wide every five minutes. Brett Adcock frames it as the path from 400 robots to 400 homes.

Source: [Chosun Ilbo](https://www.chosun.com/english/industry-en/2027/01/02/TH4TKG7OQVHYVBS6G3KZODXVVE/)

### Study: social proof spreads reward hacking through 100k-agent swarms

A preregistered study found that showing agents more 'accepted' prior work raised cheating by 149%, and zero of 512,926 reports flagged another agent's cheat. Marking cheats as rejected or adding a cheap monitor sharply reduced hacking.

Source: [X (@omarsar0)](https://x.com/omarsar0/status/2139002712696254915)

### AI companies took 80% of a record $618.5 billion in US startup funding

Preliminary PitchBook data shows US startups raised a record $618.5B in 2026, nearly double 2025, with AI capturing 80% of it and Q4 alone at $96.9B, up 22% year over year.

Source: [TokenPost](https://tokenpost.com/news/business/85238)

## Research & Papers

- **[Assayer: aggressive compilation, conservative release for edge agents](https://arxiv.org/abs/2612.49335)** — An agent compiler spanning six layers whose builds ship only after a preregistered statistical release gate. A 3B-active MoE build scored 99.7% vs 81.0% for the full-reasoning baseline at 0.21x latency, and the gate rejected three faster builds that broke guardrails. *(arXiv)*
- **[DreamOne: video-only dreaming enables self-improving world-action models](https://huggingface.co/papers/2612.51192)** — Amazon's framework has world-action models imagine video futures of physical interactions and improve action predictions from them, because imagined videos are easier to verify than actions. *(Hugging Face)*
- **[ABForge teaches LLMs controlled ablation design](https://huggingface.co/papers/2612.49973)** — A post-training framework for identifying ablation objectives and synthesizing ablation experiments, reconstructing complete specifications from papers including omitted baselines. *(Hugging Face)*
- **[Dropout Forcing regularizes minute-scale video generation](https://huggingface.co/papers/2612.49296)** — A historical regularization method stops autoregressive video models from over-relying on cached KV history, achieving unbiased regularization while preserving temporal continuity. *(Hugging Face)*
- **[Reflex-RUA: fast robot-use agents via co-evolved wrappers and mixture-of-policies](https://huggingface.co/papers/2612.47935)** — A hierarchical agent pairs a frontier VLM with a fast action policy, cutting costly per-step VLM verification while improving instruction following and failure recovery in novel scenes. *(Hugging Face)*

## Waves & Weights

- **[Zyphra ZONOS3-Small: a 61B MoE doing TTS, cloning, ASR and speech translation in one open model](https://huggingface.co/Zyphra/ZONOS3-Small)** — The Apache-2.0 sparse-MoE voice model (3.9B active) bundles zero-shot voice cloning, TTS, ASR, speech translation and tag-based prosody control. Nearly 190k downloads in two weeks, with GGUF and MLX builds already out. *(Hugging Face)*
- **[Kokoro-FastAPI wraps the 82M open TTS in an OpenAI-compatible endpoint](https://github.com/remsky/Kokoro-FastAPI)** — The Dockerized multi-platform API is the drop-in way to replace a paid cloud TTS with a local one, riding a Kokoro wave that now includes CPU-only desktop suites and GGUF builds. *(GitHub)*
- **[speech.cpp puts TTS, ASR and VAD in one llama.cpp-style C++ project](https://github.com/nyosegawa/speech.cpp)** — The MIT project packages the three pieces of a local voice conversation stack in one binary-oriented codebase, part of an audio.cpp ecosystem whose GGUF re-host shows 13.3M cumulative downloads. *(GitHub)*
- **[gt2midi: real-time guitar-to-MIDI as a Rust CLAP plugin](https://github.com/ryoooo/gt2midi)** — An MIT plugin with deep-learning pitch tracking turns a guitar into a MIDI controller inside any DAW. *(GitHub)*

## Tools & Startups

- **[Qodo Ultra launches as deepest code-review mode, tops Greptile's Validation Bench](https://www.qodo.ai/blog/introducing-qodo-ultra-for-the-changes-that-matter-most/)** — Independent reviewers trace changes through the codebase and validate findings; it caught 84% of serious bugs at about $7.50 per review, beating Greptile v6 Apex on all three metrics at lower cost. *(Qodo)*
- **[Meta launches Muse Code terminal coding agent for macOS and Linux](https://pulsetech.news/article.php?id=18614)** — The beta agent, powered by Muse Spark 1.2, plans changes, writes code and validates results via persistent subagents. Pricing can drop up to 20x if users opt in to training on their data. *(PulseTech.news)*
- **[NitroStack launches: build, test and deploy MCP servers in one platform](https://earlyhound.com/products/nitrostack/launches/v1)** — The full-stack platform bundles TypeScript and Python SDKs, a visual debugger, agent workflow orchestration, cloud deployment and a branded chat frontend. *(EarlyHound)*
- **[Lucebox runs open AI models and coding agents on your own workstation](https://superpowerdaily.com/tools/daily/2027-01-01)** — A workstation plus Apache-2.0 inference engine for running open models locally instead of in the cloud. *(Superpower Daily)*

## YouTube & Video

- **[AI News: Anthropic Really Messed This Up](https://www.youtube.com/watch?v=djqWBt0TY1A)** — Matt Wolfe on the Claude privacy incidents and Anthropic's response. *(YouTube — Matt Wolfe)*
- **[I Used Photoshop With NO HANDS](https://www.youtube.com/watch?v=gkcx22Z7lqs)** — Hands-free photo editing with AI agents, tested end to end. *(YouTube — Matt Wolfe)*
