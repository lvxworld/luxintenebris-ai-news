# Lux in Tenebris — AI dispatches · December 1, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 159 · https://luxintenebris.news/

## Lead Governance: Sam Altman calls for explicit limits on superintelligence

Sam Altman published a statement arguing AI should expand human potential without diminishing agency, and that development of smarter systems will require explicit limits on how intelligent they can become relative to humans. He says those limits could loosen over time as alignment and monitorability improve, naming both as the immediate bottlenecks.

Source: [sama (X)](https://x.com/sama/status/2127475421830852976)

## Top stories

### LeCun calls the superintelligence-limits push 'intellectual arrogance'

Yann LeCun sharply criticized the safety-limits statement from Altman and OpenAI, calling it 'intellectual arrogance dressed up as moral responsibility' and taking aim at safety-focused lab leaders like Anthropic's Dario Amodei. The exchange is a fresh flare-up of the lab-vs-lab safety debate.

Source: [ylecun (X)](https://x.com/ylecun/status/2127510872025100400)

### Anthropic publishes lattice cryptography results from unreleased Claude models

Anthropic released four papers describing an algorithm, discovered with unreleased Claude models, that asymptotically speeds up quantum attacks on structured lattice problems underpinning ML-KEM and ML-DSA. The company stresses there is no practical threat to current deployments — it only matters for very large key sizes — and drafts were shared with outside cryptographers and the US government before publication.

Source: [AnthropicAI (X)](https://x.com/AnthropicAI/status/2127538548119339339)

### Nuvacore raises $200M Series A at $2.2B to build AI inference CPUs

The ex-Apple and Nuvia founders behind Nuvacore — Gerard Williams, John Bruno and Ram Srinivasan — raised over $200M led by Coatue at a $2.2B valuation, with Arm as a strategic investor. The startup is building energy-efficient CPUs for AI inference workloads.

Source: [TechCrunch](https://techcrunch.com/2026/11/30/next-gen-cpu-startup-nuvacore-hits-2-2b-valuation/)

### Amazon launches AI-native Docs, Sheets and Slides in AWS Quick

Amazon added AI-native productivity apps to AWS Quick, its AI workspace for businesses, directly challenging Microsoft and Google. Quick Docs enters preview in December, with Sheets and Slides following in January 2027.

Source: [TechCrunch](https://techcrunch.com/2026/11/30/amazon-launches-ai-native-docs-sheets-and-slides-to-challenge-microsoft-and-google/)

## Research & Papers

- **[SCRO-Bench finds MLLMs lack human-like spatial commonsense](https://arxiv.org/abs/2611.40964)** — The benchmark uses occlusion to test whether multimodal LLMs can infer unseen scene content the way humans do, reporting systematic gaps under partial visibility. *(arXiv)*
- **[U-JEPA: multimodal alignment from predictive learning alone](https://arxiv.org/abs/2611.41048)** — An EMA teacher-student joint-embedding architecture learns aligned multimodal representations without contrastive objectives or negative samples. *(arXiv)*
- **[Youtu-VL 2.0: native multimodal MoE with modality-aware routing and memory](https://arxiv.org/abs/2611.40926)** — Tencent's native multimodal architecture feeds Qwen3-VL features into a shared decoder interleaving KDA and gated DSA layers, with recurrent states and latent-compressed KV memory; released as Youtu-VL2.0-32B-A4B-Base. *(arXiv)*
- **[JARVIS-Bench tests personal agents on real long-horizon daily traces](https://arxiv.org/abs/2611.40844)** — A benchmark built on real-user traces evaluates whether personal agents can anticipate needs and infer preferences never explicitly stated. *(arXiv)*
- **[Frontier-aligned SFT targets late-task collapse in long-horizon agents](https://arxiv.org/abs/2611.40408)** — Instead of outcome-based GRPO or uniform distillation, the paper gives dense feedback on where long-horizon bottlenecks lie, improving recursive self-improvement of agents. *(arXiv)*

## Open Source & Models

- **[Mistral releases Clipstral, an open-weight multimodal retrieval model](https://x.com/AIAbove9/status/2127656027411595348)** — Clipstral aligns images, video clips and multilingual text so a scene described in words retrieves matching footage, reducing reliance on filenames. *(@AIAbove9 (X))*
- **[BharatGen Patram 1.5: a 7.8B open-weight model for messy paperwork](https://x.com/unboxdailyhq/status/2127655268238635346)** — The India-focused model handles handwritten forms, faded scans and stamped bills with multilingual understanding, and runs locally on a 24 GB GPU. *(@unboxdailyhq (X))*
- **[Open-weight models now take 33% of AI model spending, up from 19%](https://x.com/MaxshotAI/status/2127655183433752980)** — Spending data shows the open-weight share rising from roughly 19% in Jan-Jun to 33% in Jul-Nov, led by DeepSeek, Kimi/Moonshot, Zai and Qwen. *(@MaxshotAI (X))*
- **[Revolut cut AI coding inference costs ~90% by self-hosting open weights](https://x.com/leomaaaaaa/status/2127655029708624359)** — Revolut moved coding workloads to open-weight models on its own GPUs, reserving closed frontier models for only the hardest tasks. *(@leomaaaaaa (X))*

## YouTube & Video

- **[Nvidia tightens security as Jensen Huang heads to Capitol Hill](https://www.youtube.com/watch?v=kxLUZJdRd3Q)** — Nvidia has reportedly tightened internal security protocols while its CEO prepares to testify before Congress amid escalating scrutiny of AI chip dominance and export policy. *(Bloomberg Technology)*
- **[Dario Amodei calls for federal AI regulation](https://www.youtube.com/watch?v=XZsTtGeft4E)** — The Anthropic CEO publicly called for US federal AI regulation, a renewed push by a frontier-lab chief for national oversight of advanced AI systems. *(Bloomberg Technology)*
- **[Nuvacore CEO outlines bid to challenge the biggest chipmakers](https://www.youtube.com/watch?v=s1AZs2a_pv8)** — The semiconductor startup's CEO discussed its strategy to take on Nvidia, AMD and Intel in the AI accelerator market. *(Bloomberg Technology)*

## Hardware & Robotics

- **[China imposes export controls on robotics](https://www.therobotreport.com/china-imposes-export-controls-on-robotics)** — New MOFCOM announcements cover certain humanoid and legged robots, components, software and development technologies, and could disrupt global robotics supply chains. *(The Robot Report)*
- **[Samsung prepares first humanoid robot reveal for CES in January](https://qz.com/samsung-first-humanoid-robot-ces-unveil-113026)** — Samsung is preparing to unveil its first internally developed humanoid robot, possibly at CES, marking its entry into the humanoid race, Bloomberg reports. *(Quartz)*
- **[NVIDIA and partners power Israel's AI infrastructure buildout](https://nvidianews.nvidia.com/news/nvidia-and-partners-power-israels-ai-infrastructure-buildout)** — NVIDIA, Crusoe, Highrise AI, Nebius and SDS AI will deploy more than 200,000 Blackwell and Rubin GPUs plus Grace and Vera CPUs across AI factories phasing in through 2030; media estimates value the project at $20-30 billion. *(NVIDIA Newsroom)*
- **[Generative Bionics unveils Gene.01 humanoid with full-body tactile sensing](https://www.therobotreport.com/generative-bionics-unveils-humanoid-robot-with-full-body-tactile-sensing/)** — The Italian company's humanoid, built in six months and unveiled at AMD Advancing AI 2026, pairs full-body smart-skin tactile sensing with physics-native AI; first industrial use case is a welding humanoid for Fincantieri shipyards. *(The Robot Report)*
- **[Volvo tests AEON humanoid robots at Belgium plant ahead of 2027 rollout](https://interestingengineering.com/ai-robotics/volvo-trains-humanoid-robots-to-handle-factory-tasks-targets-production-in-2027)** — Volvo is training wheeled AEON humanoids to support factory workers with production tasks, targeting production integration in 2027. *(Interesting Engineering)*

## Money & Markets

- **[Qisuan Guangqi raises over RMB 500M for optical AI computing](https://techstartups.com/2026/11/30/startup-funding-news-today-november-30-2026-astrobase-allink-biotherapeutics-ripik-ai-ziina-more/)** — The Shanghai startup building photonic computing chips for energy-efficient AI inference raised an angel-stage round led by a strategic tech investor with Baidu Ventures participating, bringing cumulative angel financing to nearly RMB 1 billion. *(Tech Startups)*
- **[Ripik.ai raises $14M Series B for industrial vision AI](https://techstartups.com/2026/11/30/startup-funding-news-today-november-30-2026-astrobase-allink-biotherapeutics-ripik-ai-ziina-more/)** — Gaja Capital led the round for the Noida-based startup, whose computer vision runs in 250+ steel, cement and mining plants; it is expanding into digital twins and robotics. *(Tech Startups)*
- **[Alike raises $5.5M seed to coordinate AI coding agents](https://techstartups.com/2026/11/30/startup-funding-news-today-november-30-2026-astrobase-allink-biotherapeutics-ripik-ai-ziina-more/)** — a16z's Speedrun program and Heartcore Capital backed the San Francisco/London startup building a coordination layer for multiple AI coding agents, alpha-tested with 100+ developers. *(Tech Startups)*
- **[Guangxiang Technology raises for physical AI industrial robots](https://techstartups.com/2026/11/30/startup-funding-news-today-november-30-2026-astrobase-allink-biotherapeutics-ripik-ai-ziina-more/)** — Primavera Capital led a pre-Series A worth several hundred million yuan for the Tsinghua-incubated maker of the Phi-Bot X1 adaptive industrial robot, validated on automotive production lines. *(Tech Startups)*
- **[Caelus Space raises $3M pre-seed to predict building collapses from orbit](https://techcrunch.com/2026/11/30/this-startup-uses-ai-to-predict-building-and-bridge-collapses-from-space/)** — Verdict Capital backed the Israeli startup, founded by ex-military officers, which applies AI to satellite imagery to predict structural instability, with three paying insurance customers. *(TechCrunch)*
