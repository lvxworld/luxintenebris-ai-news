# Lux in Tenebris — AI dispatches · December 5, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 163 · https://luxintenebris.news/

## Lead Open weights: Alibaba ships Qwen 4, and the ecosystem adopted it on day one

The Qwen team released Qwen 4 with same-day support in Transformers, llama.cpp, Llama.cpp stacks and MLX, plus day-one quantizations including GGUF and FP8. Community benchmarks point to coding performance competitive with frontier closed models while remaining runnable on a single 24 GB GPU, and abliterated community variants hit the Hub within hours.

Source: [Hugging Face / X](https://x.com/huggingface/status/2128682577812914188)

## Top stories

### AI chip stocks slide after report OpenAI revenue stalled near $50B

Global AI chip names fell Friday after a WSJ report that OpenAI's annualized revenue has stalled at about $50 billion, nearly 20% below its internal Q4 target. Nvidia, AMD, Micron, Broadcom and CoreWeave dropped roughly 4-7% in premarket trading.

Source: [Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/openai-revenue-warning-sends-nvidia-153700256.html)

### TSMC breaks ground on fifth Arizona fab with Trump, Cook and Su in attendance

TSMC held a Dec 4 ceremony in Phoenix for its fifth advanced fab and expanded South Campus, which the company says will support 40,000 construction jobs.

Source: [CNBC](https://www.cnbc.com/2026/12/04/tsmc-arizona-groundbreaking-trump-su.html)

### Meta CTO Bosworth details Muse, Meta's new AI platform

Andrew Bosworth gave Bloomberg the first detailed look at Muse, Meta's AI-driven product push, in a sit-down interview; a companion segment covers the Muse Charm hardware accessory.

Source: [Bloomberg Technology](https://www.youtube.com/watch?v=ZaJeXX0SlEo)

### Anthropic opens up its pretraining loss trends and frontier pacing research

Chief Science Officer Jared Kaplan shared Anthropic's internal pretraining loss trends and argued for new standards, like an effective capabilities index, alongside loss curves for tracking frontier progress. The post drew over 11k likes and 2.7M views.

Source: [Anthropic (X)](https://x.com/AnthropicAI/status/2128932614069444731)

## Research & Papers

- **[Agentic Geometric Perception: tool-composing agents beat monolithic 3D models](https://huggingface.co/papers/2612.06322)** — Agents that dynamically compose tools for 3D structure and motion recovery outperform fixed pipelines and monolithic models on geometric perception from visual observations. *(Hugging Face papers)*
- **[Signals, Not Verdicts: stateful runtime protection for tool-using agents](https://huggingface.co/papers/2612.06137)** — A monitoring design that decouples context handling from verdict generation for tool-using agents, cutting false alarms from truncated transcripts while enabling flexible blocking policies. *(Hugging Face papers)*
- **[Expressive video diffusion world models trained from scratch in under 50 GPU hours](https://arxiv.org/abs/2612.06312)** — Autoregressive video diffusion world models trained from scratch for under 50 GPU-hours reach competitive simulation quality, making world-model training accessible beyond well-funded labs. *(arXiv)*
- **[WBench-Long stress-tests interactive world models over minute-to-hour horizons](https://huggingface.co/papers/2612.05396)** — 840 first-person navigation sessions across 120 environments evaluate interactive world models on navigation-command following and spatial memory far beyond the few-minute range of prior benchmarks. *(Hugging Face papers)*
- **[Emergent symbols or reasoning shortcuts? A critical re-examination](https://arxiv.org/abs/2612.06114)** — Apparent variable-binding behavior behind claims that LLMs spontaneously form symbolic representations can arise from reasoning shortcuts on simple pattern tasks, the paper argues. *(arXiv)*
- **[PLAIDEval brings comparable instruction-following scores across benchmarks](https://arxiv.org/abs/2612.06258)** — An analysis of 11 instruction-following benchmarks identifies testing gaps and introduces a prompt-level dataset with uniform verifiers across controlled constraint axes. *(arXiv)*

## Open Source & Models

- **[Sara Hooker: 'owning your AI' is now every company's question](https://x.com/togethercompute/status/2128958441612058725)** — The Together AI post argues open weights have become strategically critical in 2026 — the path to controllable, customizable AI rather than dependency on closed providers. *(Together AI (X))*
- **[Kimi k3.1 pro opens up for post-training on Together AI](https://x.com/togethercompute/status/2128661017773195453)** — Kimi k3.1 pro is now available for SFT and RL on Together AI's platform, letting teams run their own training loops on top of the model. *(Together AI (X))*
- **[Hugging Face launches an integrated OCI/Docker container registry](https://x.com/huggingface/status/2128879369602867696)** — The Hub now hosts containers alongside models, datasets and Spaces, using Xet chunk-level deduplication for large inference images with CDN delivery and Docker, Kubernetes and GitHub Actions compatibility. *(Hugging Face (X))*

## Tools & Startups

- **[Google launches Pillowfort, an AI experiment for building games from text or sketches](https://www.androidauthority.com/google-pillowfort-build-3d-games-ai-3742947/)** — Pillowfort lets anyone create games from a text idea, a hand-drawn sketch, or by remixing someone else's game. *(Android Authority)*
- **[Gemini API rolls out mid-conversation system instructions](https://x.com/_philschmid/status/2128766079128473762)** — System prompts, tools and constraints can now change dynamically mid-session while preserving caching of earlier turns — useful for steering agents through authentication flows or outages. *(Gemini API (X))*
- **[Show HN: Stk, an agent-native web framework with a built-in verification loop](https://stkit.dev/)** — A web framework designed for AI agents that ships with a built-in verification loop for agent-generated code. *(Hacker News)*
- **[Show HN: ArsGuard, an open-source prompt-injection detector for AI agents](https://github.com/arsentev-ai/arsguard)** — An open-source tool that detects prompt-injection attacks against AI agents. *(GitHub)*
- **[Show HN: Dex by SuperDurable — durable execution with zero dependencies](https://superdurable.io/)** — A lightweight durable-execution engine that runs workflows with zero dependencies. *(Hacker News)*

## Money & Markets

- **[Panthalassa raises $250M for wave-powered AI data centers at sea](https://techstartups.com/2026/12/04/startup-funding-news-today-december-4-2026-cognition-baseten-gestala-pangram-panthalassa-more/)** — The $250M Series B extension at a reported $1.95B valuation was led by Resilience Reserve, ARENA Private Wealth, 8090 Industries and Hanwha Asset Management (USA), bringing total funding to at least $390M. *(Tech Startups)*
- **[Method Security raises $140M Series B to automate cyber defense](https://techstartups.com/2026/12/04/startup-funding-news-today-december-4-2026-cognition-baseten-gestala-pangram-panthalassa-more/)** — Co-led by Elad Gil and Thrive Capital at a $1.4B valuation, with a16z, General Catalyst and Blackstone participating; its AI-powered continuous security testing targets government and Fortune 100 customers. *(Tech Startups)*
- **[Pangram raises $50M Series A to detect AI-generated content](https://techstartups.com/2026/12/04/startup-funding-news-today-december-4-2026-cognition-baseten-gestala-pangram-panthalassa-more/)** — The round was led by Andreessen Horowitz for the AI-content detection platform identifying synthetic text, imagery and video; total raised now $63M. *(Tech Startups)*
- **[Hiverge announces full $40M Series A for AI algorithm discovery](https://techstartups.com/2026/12/04/startup-funding-news-today-december-4-2026-cognition-baseten-gestala-pangram-panthalassa-more/)** — The Cambridge, UK startup founded by ex-DeepMind researchers uses AI agents to discover better-performing algorithms; Plural led with Nvidia participating. *(Tech Startups)*
- **[Services company raises $1.5B for forward-deployed engineering](https://x.com/swyx/status/2128964891298144590)** — A services-oriented company with Anthropic connections raised $1.5B from Ant, Blackstone, Hellman & Friedman and Goldman Sachs, supporting a roughly 100-person team in one of tech's fastest-growing job categories. *(swyx (X))*
