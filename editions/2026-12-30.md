# Lux in Tenebris — AI dispatches · December 30, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 188 · https://luxintenebris.news/

## Lead Chip Shift: Nvidia's grip on AI chips loosens as Google's TPU output is set to roughly match its volumes

Reuters reports Nvidia customers are openly weighing alternatives: Google expects its TPU production volumes at TSMC to roughly match Nvidia's next year, and Meta has agreed to lease most of the 2027 TPU capacity held by Crux AI, the Google-Blackstone joint venture. The shift lands amid Jensen Huang's political troubles in Washington and tightening financing conditions.

Source: [Yahoo Finance / Reuters](https://finance.yahoo.com/technology/ai/articles/nvidias-grip-ai-market-loosens-170325560.html)

## Top stories

### XPeng CEO says humanoid robots could become more profitable than its cars

Founder He Xiaopeng told TechCrunch the robotics business should out-earn the automotive business within three to four years, with IRON humanoid mass production slated for January 2027. Roughly 75% of XPeng's auto technologies, including VLA systems and in-house AI chips, carry over to the robots.

Source: [TechCrunch](https://techcrunch.com/2026/12/29/xpeng-ceo-says-humanoid-robots-could-become-more-profitable-than-its-cars/)

### Ant Group-founded AI firm Robbyant raises $840 million Series A

Robbyant, the Chinese AI company founded by fintech giant Ant Group, raised 6 billion yuan (~$840 million) in a Series A announced Dec 29.

Source: [Reuters](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/)

### Musk, Altman and Amodei set for unprecedented joint House AI hearing

Bloomberg reports the three rival lab leaders will testify together before the US House in a single session on artificial intelligence — a line-up that signals Congress is moving toward concrete AI legislation.

Source: [Bloomberg Technology](https://www.youtube.com/watch?v=KsI-CdePQ8w)

### ByteDance Seed formally launches SeedWorld, a programmable world model

SeedWorld 1.0 Preview simulates interactive worlds with natively generated sound and lets users steer spatial layout, camera paths, object motion and event logic via keyboard, mouse, natural language or coding agents. It claims the best published results on five public world-model benchmarks, doubles as a robot-training simulator, and opens with invited enterprise partners plus a waitlist.

Source: [ByteDance Seed](https://seed.bytedance.com/en/blog/world-model-seedworld-launch)

## Research & Papers

- **[PixelWorld: physically consistent video generation with pixel programming](https://huggingface.co/papers/2612.47147)** — Proposes pixel programming as an alternative to decoupled 3D-simulation-plus-diffusion pipelines, keeping physics consistent end-to-end and avoiding geometry and material distortion from intermediate 3D scene construction. *(arXiv)*
- **[Discovering efficient formulas from code world models](https://huggingface.co/papers/2612.47064)** — Studies world-modeling code written by frontier coding agents — single-file Three.js/WebGL2/GLSL programs — and extracts efficient formulas for procedural worlds and games generated without external assets. *(arXiv)*
- **[EchoCUA accelerates computer-use agents with lossless speculation on tokens and screenshots](https://arxiv.org/abs/2612.47105)** — Speculates on both tokens and screenshots instead of using fixed post-action delays, reporting lossless speculation with better GPU utilization and fewer redundant decode outputs. *(arXiv)*
- **[Think long, read once: reasoning models still pay for the size of their input](https://arxiv.org/abs/2612.46915)** — Reasoning models freeze the prompt KV cache after prefill and pay a size penalty: adding candidate facts cuts multi-hop accuracy by 10.4–24.0 points across four models, with controls isolating the effect. *(arXiv)*
- **[When agents can rewrite model weights](https://huggingface.co/papers/2612.44245)** — Re-evaluates a published gradient-free weight edit claimed to improve MATH-500 and finds the original model nearly matches it when truncated responses are retried with thinking disabled, building a framework to test whether agent weight edits yield real gains. *(arXiv)*

## Waves & Weights

- **[InclusionAI ships LLaDA3.0-Live, an open-weights full-duplex speech-to-speech model](https://huggingface.co/inclusionAI/LLaDA3.0-Live)** — Apache-2.0 model (7.9B MoE Thinker with 1.3B active params, streaming 24 kHz Talker) that listens while it speaks and can update agent tasks by voice mid-run; it scores 94.3/100 on Artificial Analysis Conversational Dynamics and stops within 600 ms of an interruption. Weights and inference code are on Hugging Face and GitHub with a technical report (arXiv:2612.44721). *(HuggingFace)*
- **[Kanti TTS: a 254 KB neural TTS that runs on a microcontroller](https://github.com/kantiai/kanti-tts)** — Apache-2.0 English TTS whose whole stack is 254 KB, synthesizing CPU-only with ~1.6 MB peak memory and running client-side in the browser; the author benchmarks ~0.5 s per second of audio on an ESP32-P4. It topped Hacker News with 224 points and ships as pip/npm packages. *(GitHub)*
- **[Meta's Stem Fission stem splitter gets a no-PyTorch Apple MLX port](https://huggingface.co/jasperketon3/stem-fission-mlx)** — Pre-converted fp16 MLX safetensors of all three MIT-licensed Stem Fission models from Meta FAIR run natively on Apple Silicon with measured parity (60–72 dB SNR vs PyTorch fp32), powering the open StemLab/deformer-stems CLI and app. *(HuggingFace)*
- **[ShiKuang releases official weights for autoregressive-in-time, parallel-in-polyphony symbolic music generation](https://huggingface.co/LiZesheng/ShiKuang)** — MIT-licensed 127–164M parameter checkpoints for a hierarchical generator that is autoregressive across onsets while masked diffusion runs polyphonic notes in parallel, beating REMI, MMT, NMT and Amadeus on orchestral overlap accuracy (0.8968 OA) at 1.6–4.3x higher speed. *(HuggingFace)*
- **[DiffSynth-Studio publishes a differential-LoRA pack for ACE-Step v1.5 XL-sft](https://huggingface.co/DiffSynth-Studio/acestep15xlsft-lora-music)** — Five new LoRA adapters — accompaniment enhancement, vocals-to-music, drums, guitar and piano — turn the open music model into steerable stems and instrument-boost variants you can load in one line. *(HuggingFace)*
- **[TideSVC: streaming bilingual singing voice conversion at 0.035 RTF on one checkpoint](https://arxiv.org/abs/2612.45736)** — A single-checkpoint Mandarin-English SVC model with pitch-aware neighborhood interaction that runs at 0.035 RTF with 10.1 ms compute TTFB and 0.68 GiB VRAM on an RTX 4090, ranking first in a 16-listener blind naturalness study. Code and demos released alongside the paper. *(arXiv)*

## YouTube & Video

- **[Musk, Altman and Amodei set for unprecedented House AI hearing](https://www.youtube.com/watch?v=KsI-CdePQ8w)** — A single session gathering all three rival lab leaders signals Congress is moving toward concrete AI legislation. *(Bloomberg Technology)*
- **[Hacker steals Google Gemini AI code](https://www.youtube.com/watch?v=opcy3IlEovo)** — Bloomberg Technology reports a hacker has stolen Google Gemini AI source code, raising fresh questions about security practices around proprietary frontier-model codebases. *(Bloomberg Technology)*

## Hardware & Robotics

- **[AgiBot debuts NORA, a 103-degree-of-freedom 'hyper-humanoid' performer robot](https://technode.com/2026/12/29/agibot-debuts-nora-humanoid-robot-with-human-like-looks-dance-skills-and-outfit-changing-capabilities/)** — A 174 cm, 49 kg humanoid with 103 degrees of freedom, 30+ facial micro-expressions and multimodal interaction via the company's WITA-Omni model, targeting entertainment and retail. A commercial version is expected in 2027 after a multi-city exhibition tour starting in Zhuhai. *(TechNode)*
- **[Tencent's Hypa framework ports coding-agent architectures to physical robot control](https://technode.com/2026/12/29/tencent-adapts-claude-code-and-codex-frameworks-to-control-robots/)** — Hypa adapts the agent architectures behind Claude Code and OpenAI's Codex to command robots through five interfaces; its Hy4-Hypa model lifted task-completion rates by 30.7 percentage points on two simulation benchmarks while cutting token use by about 66%. *(TechNode)*
- **[Unitree G1-D humanoids complete an autonomous pilot shift at a Spanish auto-parts plant](https://bigtechandai.com/news/unitree-g1d-robots-novares-spain/)** — Two wheeled dual-arm humanoids ran a 60-minute autonomous loading-and-transport shift at auto supplier Novares' plant in Sesena after just 11 minutes of demonstration learning — one of the first humanoid pilots on a European automotive production site. *(Big Tech and AI)*
- **[Broadcom turns to LiquidJet coldplates to cool its multi-kilowatt 3.5D AI XPUs](https://www.prnewswire.com/news-releases/frore-systems-collaborates-with-broadcom-to-deliver-liquidjet-to-cool-next-generation-3-5d-ai-xpus-302975480.html)** — Frore Systems will deliver LiquidJet 3D ultra-short-loop coldplates for Broadcom's next-generation 3.5D XDSiP AI accelerators, which exceed 3,000 W per device with >400 W/cm2 hot spots; the direct-to-chip design is claimed to improve tokens-per-watt by up to 25%. *(PR Newswire)*

## Tools & Startups

- **[Telegram releases TinyASR, on-device speech recognition for 75 languages](https://github.com/dkaraush/tinyasr)** — An open-source speech recognition library with quantized INT4 models of roughly 30–38 MiB each, covering 75 languages on mobile, desktop and browser via WebAssembly — fully offline, 120–155x realtime on CPU, and now #1 trending on Hugging Face after relicensing to Apache 2.0. *(GitHub)*
- **[Stint: an Apache 2.0 headless browser written from scratch in Rust](https://github.com/vdsd82/stint)** — Loads pages, runs their JavaScript in V8 and returns text, Markdown, JSON or images with no Chromium inside, drivable by Playwright, Puppeteer, Selenium or MCP from AI agents. The project notes it is young and covers only part of the web platform. *(GitHub)*
- **[Surplus Intelligence opens an order-book marketplace for AI inference](https://www.surplusintelligence.ai/)** — A new venue where buyers purchase model inference below list price and sellers offload spare capacity, listing discounted models such as DeepSeek V4.1 Flash 1214 with claimed discounts of up to 90% versus direct pricing. *(Surplus Intelligence)*
- **[tablextract turns HTML and text-based PDF tables into JSON with a 39 KB model](https://github.com/context-dot-dev/tablextract)** — An MIT-licensed library from Context.dev that extracts tables to JSON entirely offline: HTML extraction has zero runtime dependencies and works in Node.js and browsers, while PDF extraction requires selectable text. On 195 tables from 179 PDF pages the authors report 0.709 mean per-table record F1. *(GitHub)*
- **[blood-browser: a 26 MB headless browser with no Chromium, built for scraping agents](https://github.com/context-dot-dev/blood-browser)** — Written from scratch as a single 26 MB executable that runs page JavaScript and returns HTML, Markdown, screenshots, PDFs or JSON, with an MCP server for Claude Code, Codex and Cursor; a 933-page crawl used 29 MB of memory versus 1,011 MB for headless Chromium. *(GitHub)*
