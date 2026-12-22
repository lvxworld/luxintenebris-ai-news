# Lux in Tenebris — AI dispatches · December 22, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 180 · https://luxintenebris.news/

## Lead Voyager opens: OpenAI opens Voyager early access with GPT-Ada, an unreleased frontier model

OpenAI launched Voyager, a program giving selected companies and researchers access to capabilities that are not broadly available, starting with a model called GPT-Ada. Early testers named by CNBC include AMD, Epic Games, Shopify, Higgsfield AI and Diode Computers, and OpenAI frames it as early access to the next major leaps in model capability.

Source: [OpenAI / CNBC](https://openai.com/index/voyager)

## Top stories

### Anthropic launches Claude Opus 5.6 and Sonnet 5.6 at unchanged prices

Both models keep the per-token pricing of the 5.5 versions. Opus 5.6 targets complex coding and visual work, while Sonnet 5.6 becomes the default model on the claude.ai Free plan.

Source: [Anthropic](https://www.anthropic.com/news/claude-opus-5-6-and-sonnet-5-6)

### DeepMind says Gemini agents double AlphaFold 3 accuracy on hard CASP17 targets

Google DeepMind reports that Gemini agents substantially improved AlphaFold 3 performance, doubling near-experimental accuracy on several challenging targets involving rare, fast-evolving or large multi-protein structures.

Source: [Google DeepMind](https://x.com/GoogleDeepMind/status/2135015337699451109)

### Senate passes overnight export-control package aimed at Blackwell-class chips

The bundled bill combines the AI Overwatch Act, Chip Security Act and MATCH Act, blocking Blackwell-class GPU exports to China for at least 18 months and adding tracking requirements. It now heads to the House, where a two-thirds majority is needed.

Source: [Tom's Hardware](https://www.tomshardware.com/tech-industry/policy/u-s-senate-passes-overnight-chip-export-control-package-targeting-china-five-act-measure-aims-to-block-nvidia-blackwell-gpus-restrict-chipmaking-tool-servicing-and-add-chip-tracking)

### LeCun's letter to Schumer and Warren backs Nvidia–Hugging Face and hits Anthropic on open models

Yann LeCun argues the main AI risk is a few companies controlling the public's information diet through proprietary assistants, urges funding for open foundation models, and accuses Anthropic of lobbying to restrict open models under the banner of safety.

Source: [Yann LeCun](https://x.com/ylecun/status/2135107275480277207)

## Research & Papers

- **[Riemann-8K mines 8,058 Lean-verified proofs from the Riemann hypothesis formalization](https://huggingface.co/papers/2612.32252)** — After fine-tuning, one attempt beats four pre-training attempts in all twelve model/benchmark comparisons, with Qwen3.8-27B pass@4 rising from 39.34% to 70.49% on miniF2F and 8.60% to 22.04% on ProofNet. *(Hugging Face)*
- **[Behavioral rubrics guide self-evolving agent harnesses](https://huggingface.co/papers/2612.33053)** — Rubric-guided harness evolution inserts implementation-agnostic behavioral rubrics between execution evidence and harness edits. It beats existing harness-evolution and experience-based baselines on SWE-bench Verified and AppWorld, and rubrics learned on one transfer to the other. *(Hugging Face)*
- **[Pixel Perceiver turns a latent video diffusion transformer into a pixel-space generator](https://huggingface.co/papers/2612.32684)** — It replaces the autoencoder and patch embedding of a pretrained latent video DiT with an order-invariant content token plus a few motion tokens, reaching an 84.78 VBench score when fine-tuned from MiniMax-H3. *(Hugging Face)*
- **[Native Sparse DeltaNet pages recurrent state in 4 KiB blocks](https://arxiv.org/abs/2612.30355)** — A purely recurrent linear-time architecture storing memory in 4 KiB-aligned matrix pages lifts RULER 64K accuracy from 20.9% to 53.0% at 1.3B parameters while GPU memory stays at 10.56 GiB from 128K to 10M tokens. *(arXiv)*
- **[Batched transformers add lane count as a cheap second scaling axis](https://arxiv.org/abs/2612.31170)** — In a pre-registered 4.5B test, a two-lane slice forecast final loss within 1.3 milli-nats using 2.4% of target training compute, and 16-lane models match or beat dense baselines from 76M to 4.5B parameters. *(arXiv)*

## Open Source & Models

- **[Mistral opens preview weights for NemoChonk Nano 95B-A7B and Flash 422B-A24B](https://x.com/MistralAI/status/2135053660514054632)** — Two MoE previews built jointly with NVIDIA, both with up to 1M token context under a modified MIT license. Mistral positions Flash as its strongest open-weight model on agentic, Rust verification and design benchmarks. *(Mistral AI)*
- **[NVIDIA ships Nemotron Cascade 3 30B-A3B for agentic coding with 1M context](https://x.com/tdmindfulpause/status/2134800885264023821)** — A hybrid Mamba-2/MoE model with ~3B active parameters under the OpenMDW 1.1 license, trained on about a million agentic tasks. The model card reports 75.7 on SWE-bench Verified and 85.3 on Terminal Bench 2.1. *(X)*
- **[Together AI hosts DeepSeek V4.1 Flash 1214 at 72% lower cost per task than GPT-6.2 Sol](https://x.com/togethercompute/status/2134881721401163991)** — Together reports the MIT-licensed 763B multimodal checkpoint matches GPT-6.2 Sol on Artificial Analysis' coding agent index at roughly 28% of the cost per task. *(Together AI)*

## YouTube & Video

- **[AI Tool Report tests Claude Opus 5.6 and flags a major capability jump](https://www.youtube.com/watch?v=nBIWhEUmnzw)** — A hands-on test of the newest Opus-tier model, which the channel describes as a striking step up. No benchmark numbers are given in the video metadata beyond the testing claim. *(YouTube — AI Tool Report)*
- **[Fireship asks whether Anthropic's latest move displaces Rust](https://www.youtube.com/watch?v=04MpTEsSTHE)** — Fireship frames Anthropic's newest developer tooling as a potential threat to Rust's position, without stating specifics in the available metadata. *(YouTube — Fireship)*

## Hardware & Robotics

- **[SambaNova claims SN50 is the top air-cooled inference chip](https://sambanova.ai/press/sambanova-sn50-is-the-number-1-air-cooled-ai-chip)** — SambaNova cites SemiAnalysis InferenceX and Artificial Analysis results running Kimi K3.1 Pro, claiming over 3x the output tokens per watt of the best air-cooled GPU. The 20 kW-per-rack design targets brownfield data centers without liquid cooling. *(SambaNova)*
- **[Huawei's unreleased Ascend 960 passes end-to-end Qwen3-32B inference in vLLM-Ascend](https://chipdispatch.com/articles/qwen3-32b-already-runs-on-ascend-960-silicon-vllm-code-shows)** — A merged patch verified full inference on real Ascend 960 silicon ahead of a Q1 2027 launch. The chip is specified at 2 petaflops FP8 with 288 GB HBM, while Huawei targets more than 2 million AI chips in 2027. *(Chip Dispatch)*
- **[X-Humanoid puts wheeled TianYi robots to work assembling TianGong 3.0 humanoids](https://www.humanoidsdaily.com/news/x-humanoid-tianyi-robots-assemble-tiangong-3-0-tianyi-3-0-launch)** — At its Beijing conference the company showed TianYi robots installing chips, screws, handles and battery packs on TianGong 3.0, claiming seven core processes run autonomously, and launched TianYi 3.0 with 11 kg per-arm payload and a CN¥3 billion developer program. *(Humanoids Daily)*
- **[Axelera AI unveils two-chiplet Titania architecture for data-center inference](https://cieonline.co.uk/axelera-ai-unveils-two-chiplet-titania-design-for-data-centre-inference/)** — Titania pairs two chiplets in one package with digital in-memory computing and floating-point support, each with a post-quantum-ready secure enclave. Production is slated for the second half of 2027. *(CIE Online)*
- **[Donut Robotics and Nishimatsu ally to put humanoids in heavy-equipment cabs](https://theaiinsider.tech/2026/12/21/japans-donut-robotics-nishimatsu-construction-partner-to-develop-humanoids-for-heavy-equipment/)** — The two companies will build AI letting Donut's 173 cm Cinnamon 2 humanoid drive ordinary excavators and backhoes using existing controls, with soil-loading demos targeted for fiscal 2027. *(The AI Insider)*

## Tools & Startups

- **[Earendil releases Pi Roam, an open-source agentic OS, on a $25M seed](https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/)** — The Vienna startup behind the Pi agent harness published Pi Roam in public alpha, a self-hosted platform for running long-lived agents and the plugins they write. The alpha runs without sandboxing and the round was led by Union Square Ventures, Accel and Balderton. *(TechCrunch)*
- **[Proton launches Proton Translate, a private AI translator](https://techcrunch.com/2026/12/21/proton-takes-on-google-translate-with-a-privacy-focused-translation-service/)** — A free web translator for text, images and documents in dozens of languages, powered by Proton's Lumo model, with no server-side request logs and an API mirroring the Google Translate v2 and DeepL interfaces. *(TechCrunch)*
- **[Boski tops Product Hunt as an AI shopping agent](https://www.producthunt.com/products/boski)** — An agent that finds, compares, buys, tracks and returns purchases for users finished as Product Hunt's top launch for December 21. *(Product Hunt)*

## Italia AI Spotlight

- **[Budget law 2027 carries a 30% cloud software tax credit and €60M in AI vouchers](https://www.ai4business.it/intelligenza-artificiale/legge-di-bilancio-2027-credito-cloud-iperammortamento-e-voucher-ai/)** — The Chamber Budget Committee cleared a tax credit of up to 30% on cloud software fees for 2027-2029 (€90M total) plus €60M in 2027 for AI and cybersecurity adoption by micro, small and medium enterprises. The measures still need Senate approval. *(AI4Business)*
- **[Almaviva secures €45M CDP loan to fund sovereign AI investments](https://www.teleborsa.it/News/2026/12/21/almaviva-finanziamento-di-45-milioni-di-euro-da-cdp-per-investimenti-nell-ia-109.html)** — The credit line runs to March 2030 with a SACE Archimede guarantee and targets R&D and proprietary AI platforms for enterprises and public administration, which the group frames as sovereign AI. *(Teleborsa)*
- **[Fabrick and Subbyx partner to embed payments in AI-native storefronts](https://mediakey.it/news/subbyx-builder-e-fabrick-insieme-per-accelerare-il-lancio-di-nuovi-business/)** — Open Finance player Fabrick will integrate payments and open banking into Subbyx Builder, an AI-native platform that builds working sales infrastructure from a natural-language description. *(Media Key)*

## Money & Markets

- **[Tractian brings the Qatar Investment Authority into its Series D at a $1.4B valuation](https://www.prnewswire.com/news-releases/tractian-secures-additional-funding-from-qia-in-series-d-fundraise-302972275.html)** — QIA's additional ~$40M extends the October $130M round to $145M for the Atlanta-based physical AI platform for industrial asset reliability. Sector: industrial / physical AI. *(PR Newswire)*
- **[Pickle raises $73M Series A for its consumer AI agent](https://news.bgov.com/private-equity/ai-agent-creator-pickle-raises-73-million-to-grow-korea-success)** — The San Francisco/Seoul startup behind Korea's top AI agent raised from Altos Ventures with HongShan and existing backers Y Combinator and NFX. Sector: consumer AI agents. *(Bloomberg Law)*
- **[Desert Ant Labs raises €21M seed for on-device AI models](https://techstartups.com/2026/12/21/startup-funding-news-today-december-21-2026-silicon-innovation-catharos-sablefell-dalpha-sterling-more/)** — The seed was co-led by Plural and Relentless for the Amsterdam startup building models that run locally on phones and laptops, with 18 models and 90,000+ Hugging Face downloads in November. Sector: edge / on-device AI. *(Tech Startups)*
