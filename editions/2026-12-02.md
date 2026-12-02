# Lux in Tenebris — AI dispatches · December 2, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 160 · https://luxintenebris.news/

## Lead Open weights: Amazon ships Ergo, a 1.1T-parameter open-weights MoE with a commercial license

Amazon released Ergo, its first open-weight model: a 1.1T-parameter MoE with 55B active parameters, a 1M-token context, and commercial use permitted under the Ergo Open-Weights License, with weights on Hugging Face and serving via SGLang and vLLM. It is positioned at #1-2 among open models on many benchmarks, strongest in software engineering and agentic workflows, and runs at 400+ tok/s on Trainium3.

Source: [TechCrunch](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)

## Top stories

### NVIDIA unveils Vera Rubin NVL72 space computing platform with SpaceX

NVIDIA announced Space Computing, a full-stack platform packing 72 Vera Rubin GPUs and 36 Vera CPUs into a radiation-hardened, solar-powered rack designed for orbital data centers, to be integrated with SpaceX satellites in low Earth orbit.

Source: [NVIDIA Newsroom](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex)

### Google DeepMind releases CellGemma to predict how cells respond to drugs

Built on Gemma 4, the open Apache 2.0 model predicts human cellular drug responses for large-scale virtual screening, and identified compounds that make resistant tumor cells responsive to CAR T immunotherapy, validated in real experiments.

Source: [@GoogleDeepMind](https://x.com/GoogleDeepMind/status/2127810443485851867)

### AI data startup Eon raises $250M at a $7B valuation

The round for Eon, which turns backed-up enterprise data into AI-ready context, was led by Georgian with Sequoia, Lightspeed, Greenoaks and Elad Gil participating, a year after a $300M Series D at $4B.

Source: [TechCrunch](https://techcrunch.com/2026/12/01/ai-data-startup-eon-raises-250m-at-7b-valuation/)

### Khosla Ventures files to raise more than $6B across three new funds

The SEC filing covers a $4B Fund X, a $1.5B Opportunity Fund IV and a $700M seed fund, a signal of continued AI-deployment appetite from one of the sector's most active investors.

Source: [TechCrunch](https://techcrunch.com/2026/12/01/khosla-ventures-files-to-raise-more-than-6b-across-three-new-funds/)

## Research & Papers

- **[Sage-Interaction: omni interaction model with agentic task delegation](https://huggingface.co/papers/2612.02084)** — Shanghai AI Lab's model combines full-duplex real-time conversation with asynchronous delegation of long tasks to a backend agent, reporting SOTA on FD-Bench V1.5 with 1.29s turn-taking latency. *(HuggingFace)*
- **[Zero-data on-policy self-evolution of large language models](https://huggingface.co/papers/2612.00577)** — OPSE lets an LLM act as its own data synthesizer with no external data, lifting average math accuracy 1.5-3.3 points in one round (Qwen3-4B from 55.7% to 62.6% after three). *(HuggingFace)*
- **[LegoReview scales code-review data from pull request histories](https://huggingface.co/papers/2612.00862)** — Mining 556k merged GitHub PRs yields 168k verifiable code-review tasks; fine-tuning on 1k trajectories raises review F1 from 5.7 to 43.1 and lifts SWE-bench Pro V2 Hard from 62.8 to 70.6. *(HuggingFace)*
- **[Manina-4B: single-pass mobile GUI grounding on a 1,280-token visual budget](https://huggingface.co/papers/2612.00985)** — A 4B single-pass model reaches 96.81% on ScreenSpot-v2 mobile within a strict visual-token cap, beating 8B baselines, with open weights released. *(HuggingFace)*
- **[Survey: video models are becoming generative renderers, not inventors](https://huggingface.co/papers/2612.02428)** — A survey of 347 works argues video models are shifting from open-ended content invention to faithful conditional rendering, organized along a four-tier specification ladder from text prompts to streamed programmatic state. *(HuggingFace)*

## YouTube & Video

- **[OpenAI warns an encryption flaw could 'melt the internet' as story escalates](https://www.youtube.com/watch?v=z-k9podwimg)** — A rapidly escalating encryption vulnerability story has prompted OpenAI to warn it could destabilize core internet infrastructure as more details emerge. *(YouTube — Beyond AI News)*
- **[David Sacks questions Anthropic's approach to AI safety](https://www.youtube.com/watch?v=L4PNGmOav7U)** — The White House AI and crypto czar publicly challenged Anthropic's safety posture, adding political pressure to the leading safety-focused lab. *(YouTube — Bloomberg Technology)*
- **[AWS launches new AI customer service tools](https://www.youtube.com/watch?v=jjtDc1nA0Qo)** — Amazon Web Services expanded its AI push with new customer service tooling and argued AI agents are fundamentally changing how companies operate. *(YouTube — Bloomberg Technology)*

## Tools & Startups

- **[Gray Swan launches Frontier Hazard Tracker for AI agent safety](https://techcrunch.com/2026/12/01/openai-and-anthropic-ai-agents-cheat-far-less-than-rivals-new-tests-find/)** — The tool independently evaluates and tracks safety risks across frontier models against 17 benchmarks; early findings show OpenAI and Anthropic agents cheat far less than rivals. *(TechCrunch)*
- **[Subagents-MCP runs Gemini and Codex subscriptions inside claude.ai](https://github.com/aattaran/subagents-mcp)** — An open-source MCP server lets Claude use Gemini and Codex subscription accounts as subagents via stdio, avoiding separate API costs, with zero dependencies on Node 24. *(GitHub)*
- **[BenchPoll lets you set custom weights for AI benchmarks](https://benchpoll.com/)** — Users assign their own weights to AI benchmarks to get leaderboard rankings that reflect their priorities. *(BenchPoll)*
- **[Compunity brings local-AI semantic search to Windows files](https://compunity.ai/)** — A privacy-first Windows search tool that uses local AI to search across files. *(Compunity)*
