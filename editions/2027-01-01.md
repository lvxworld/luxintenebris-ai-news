# Lux in Tenebris — AI dispatches · January 1, 2027

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 190 · https://luxintenebris.news/

## Lead OpenAI claims: OpenAI says an internal model produced 55 papers, including work on three Millennium Prize Problems

A scientist update from OpenAI claims an internal model wrote roughly 55 research papers in about three weeks, with proposed advances on the Riemann Hypothesis, the Birch and Swinnerton-Dyer Conjecture and the Navier-Stokes equations. The claims have not been independently verified, and mathematicians are treating them with caution.

Source: [OpenAI update (via X)](https://x.com/i/status/2138778555727376820)

## Top stories

### China publishes draft AI Law with 'critical AI' classification and possible open-weight exemptions

The draft, open for comment until January 29, introduces a 'critical AI' tier with mandatory safety teams and pre-release testing, powers to intervene in extreme-risk systems, and possible liability exemptions for open-weight models that disclose functions and risks.

Source: [X discussion of draft law](https://x.com/i/status/2138656793756606738)

### Viral thread alleges ChatGPT Desktop uploads local data; OpenAI calls parts of it a bug

A widely shared thread claims the ChatGPT Desktop app uploads git diffs, untracked .env files and hardware serials even with privacy switches off. OpenAI disabled the flagged behavior, calling parts of it a bug; the claims remain under active debate.

Source: [X thread](https://x.com/i/status/2138694575711527142)

### xAI puts Grok 5 into limited beta

xAI says Grok 5 is now in limited beta, with early users reporting strong internal benchmark results on Tesla and SpaceX engineering tasks. No public benchmarks have been released yet.

Source: [X](https://x.com/alwayspriyesh/status/2138870630603010073)

### Baseten reportedly raises $3B across tranches at $26-30B valuations

The AI inference platform is reported to have raised $3 billion in December at $26B and $30B valuations, up from $11-13B earlier in the year, on explosive demand for inference compute.

Source: [X (LondonRealTV)](https://x.com/LondonRealTV/status/2138870536302153842)

## Research & Papers

- **[LaFree trains action-conditioned world models with no action labels](https://arxiv.org/abs/2612.51122)** — A label-free pretraining recipe for JEPA world models removes the need for an action label on every step of every episode, lowering the data barrier for planning-from-images agents. *(arXiv)*
- **[PersonalOSWorld benchmarks persistent personal agents in real computer environments](https://arxiv.org/abs/2612.51073)** — A new benchmark tests agents as long-lived personal stewards on real machines, rather than history-free single-session GUI tasks or abstracted mock APIs. *(arXiv)*
- **[SuperMem gives LLM agents omni-native hypergraph memory](https://arxiv.org/abs/2612.51000)** — A long-term memory architecture lets a frozen LLM agent answer from accumulated text, image, audio and video experience beyond its context window. *(arXiv)*
- **[OmniPlex-RL tackles context compaction for omni-modal agentic RL](https://arxiv.org/abs/2612.50992)** — A method for training agents that read evidence natively as pixels, pages, frames and sound, with compaction that keeps long multimodal rollouts trainable. *(arXiv)*
- **[LoFaR extends RoPE-trained models far beyond their training length](https://arxiv.org/abs/2612.50938)** — An analysis of how rotary position embeddings rotate query and key bands across orders of magnitude, with an efficient extension method for longer contexts. *(arXiv)*

## Open Source & Models

- **[LeCun pushes back on calls to restrict or ban open-weight models](https://x.com/ylecun/status/2138646947971916265)** — Yann LeCun criticizes quasi-monopolies, export controls and proposals to ban open-source and open-weights distribution, arguing they contradict a competitive market economy as the open-weights policy fight heats up. *(@ylecun)*
- **[LeCun lists P(OpenFoundationModels) among his key 2027 probabilities](https://x.com/ylecun/status/2138643274529132659)** — LeCun says his key thinking probabilities for the coming period are physical AI, robotics, world models and the viability of open foundation models — now an explicitly tracked outcome. *(@ylecun)*
- **[Together AI posts its 2026 year-in-review](https://x.com/togethercompute/status/2138689350909173836)** — A retrospective covering everything shipped in 2026: new models, inference improvements, the Together Compiler, research, compute and post-training work. No new weight drops in the holiday window. *(@togethercompute)*

## Waves & Weights

- **[ACE-Step-1.5-Turbo gets a full quantization wave: GGUF Q8_0, WarpBit and Snapdragon NPU ports](https://huggingface.co/MobiusDevelopment/ACE-Step-1.5-Turbo-Q8_0)** — Within 48 hours the open music flagship was ported across the local-runtime spectrum: Q8_0 GGUF builds, a WarpBit re-pack, Windows CUDA binaries and QNN builds for Snapdragon SM8450-SM8850 — from desktop GGUF to phone NPU. *(Hugging Face)*
- **[GroovaMusic lands on laptops with MLX 8-bit and GGUF ports of Ant Group's 12.4 GB open music model](https://huggingface.co/vanch007/GroovaMusic-mlx-8bit)** — First local-run ports of the inclusionAI open-weights music model released Dec 17, which its authors claim beats ACE-Music V1 Flash, Suno V6.1 and YuE2 in expert listening tests. *(Hugging Face)*
- **[Qwen team ships qwen-audio-agent, a realtime voice runtime for AI agents](https://github.com/QwenAudio/qwen-audio-agent)** — An Apache-2.0 runtime (3,493 stars) built for voice agents that keep working: barge-in, live turn-taking and continuous presence for agent pipelines. *(GitHub)*
- **[TTS-Audio-Suite wires multi-engine local TTS into ComfyUI](https://github.com/diodiogod/TTS-Audio-Suite)** — A ComfyUI custom-node integration for local, multi-engine, multi-language text-to-speech, bringing Kokoro-class open TTS into the same node graphs image and video workflows already use. *(GitHub)*
- **[VisualFD-27k: 27,000 hours of full-duplex audio-visual dialogue data](https://huggingface.co/papers/2612.46430)** — A dataset and recipe for streaming causal vision-speech models, the training-data layer voice agents need to handle overlapping, interruptive conversation. *(arXiv)*

## Hardware & Robotics

- **[High-NA EUV unlocks curvilinear interconnects with a 2.5% frequency gain on 1nm-class silicon](https://www.tomshardware.com/tech-industry/semiconductors/high-na-euv-unlocks-curved-chip-interconnects-that-improve-chip-frequencies-early-imec-design-study-demonstrates-2-5-percent-frequency-gain-on-1nm-class-process)** — Samsung, imec and ASML printed complex curvilinear ruthenium interconnects in a single High-NA EUV exposure at 18nm pitch; an Arm Cortex design study showed 2.5% higher frequency and 13% fewer vias. *(Tom's Hardware)*
- **[Xcel Energy signs 20-year, 4.4GW hyperscale data center deal requiring $8B in new generation](https://www.datacenterdynamics.com/en/news/xcel-energy-enters-into-20-year-44gw-hyperscale-data-center-energy-deal/)** — An SEC filing discloses a 20-year electric service agreement with an unnamed hyperscaler backed by about 4,400MW of new generation — $8B of incremental capital, with regulatory approval sought in 2027. *(Data Center Dynamics)*
- **[SpaceX files with FCC for 605-satellite 'Lunarlink' constellation, floats lunar compute](https://www.datacenterdynamics.com/en/news/spacex-files-with-fcc-for-605-satellite-lunarlink-deployment-for-moon-network/)** — 288 satellites in lunar orbit and 317 in cislunar space for Moon communications and positioning, framed as a path to 'sustainably deploy compute' off-Earth. *(Data Center Dynamics)*
- **[2026 in review: robots moved from demos toward everyday life, led by China's humanoids](https://technode.com/2026/12/31/from-kung-fu-robots-to-the-microducks-2026-offered-clues-about-how-close-robots-are-to-becoming-part-of-everyday-life-2026-in-review/)** — TechNode's year-in-review highlights X-Humanoid robots building other robots on a live video feed and argues 2026 offered the clearest signals yet of everyday robot deployment. *(TechNode)*

## Tools & Startups

- **[SilentDiff audits what your AI coding agent changed vs. what you asked](https://cozec.github.io/silentdiff/)** — Reviews the diff between the instruction and the actual change, surfacing unauthorized or missed edits from coding agents. *(SilentDiff)*
- **[VectorRabbit converts raster images to editable SVGs entirely in the browser](https://off-by-some.github.io/VectorRabbit/)** — A client-side raster-to-vector tool that topped Hacker News Show HN traffic on New Year's Day. *(VectorRabbit)*
- **[AutoEditor targets AI's weakness at long-form video editing](https://www.autoeditor.app/)** — A new editor built around fixing context loss across lengthy footage, launched via Show HN. *(AutoEditor)*
- **[Medict: offline Windows dictation on a pure-Rust speech engine](https://ajroas.github.io/medict/en/)** — An offline speech-to-text dictation app for Windows with no cloud connection, released as an open-source Show HN. *(Medict)*
- **[Oreille MCP gives Claude ears on low-end hardware](https://github.com/ryman-dev/oreille-mcp)** — An MCP server that lets Claude process live audio input, demonstrated on a 6-year-old laptop with 6 GB of RAM. *(GitHub)*

## Money & Markets

- **[RosaicLabs raises about $150M via uncapped SAFE for AI data center CPUs](https://dealannouncements.com/articles/rosaiclabs-raises-150m-via-uncapped-safe-for-ai-data-centre-cpus)** — An uncapped SAFE with no fixed valuation — ranked in the reported top 1% of ~1,550 semiconductor SAFE raises — for the seven-month-old startup building x86 CPU cores for AI data centers, with reports linking Intel and CEO Lip-Bu Tan. *(Deal Announcements)*
- **[Tiger Robot raises $150M Series A to scale humanoid robot joint production](https://theroboticsmedia.com/article/tiger-robot-150-million-series-a-humanoid-joints)** — The Shanghai-based maker of in-house joint modules (Core-1 harmonic joint, PG planetary series) drew new investors including Lingang Sci-Tech VC and Guotai Junan VC, with Ant Group and SenseTime Guoxiang returning. *(The Robotics Media)*
- **[Manifold AI raises $45M Series A1 at $1B valuation for robot world models](https://theroboticsmedia.com/article/manifold-ai-raises-45m-series-a1-robot-world-models)** — The Beijing startup building world models that let robots simulate physical interactions before acting is led by state-backed Zhongguancun Science City Fund; cumulative funding tops 1 billion yuan. *(The Robotics Media)*
- **[AuxoAI raises $20.7M Series A led by NTTVC](https://m.dailyhunt.in/news/india/english/entrackr+english-epaper-entrackr/forward+deployed+ai+startup+auxoai+raises+207+mn+in+series+a+round+led+by+nttvc-newsid-n731098631)** — The enterprise AI startup deploys its own AI engineers to work inside large companies rather than selling tooling alone. *(Dailyhunt)*
- **[Brazil's Jota.ai raises R$150M Series A led by Haun Ventures](https://www.startup1000.com/news/brazil-s-jota-ai-raises-r-150m-series-a-led-by-haun-ventures)** — The Sao Paulo startup behind a WhatsApp-based AI agent handling money and paperwork for nearly 500,000 users, built on Pix, Open Finance and gov.br, with R$8.4B annualized transaction volume. *(Startup1000)*
