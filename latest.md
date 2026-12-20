# Lux in Tenebris — AI dispatches · December 20, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 178 · https://luxintenebris.news/

## Lead GPU Chain of Custody: Nvidia tells neoclouds to vet and report who really rents their GPUs

Nvidia has issued compliance documents requiring GPU clouds to verify the identity of their customers' customers, retain records and disclose them on request, and report known or suspected US export-control violations. The rules trace back to BIS's remote-access interim final rule and could delay some GPU shipments.

Source: [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/nvidias-new-rules-force-ai-clouds-to-track-who-really-rents-their-ai-gpus-move-targets-chinese-remote-access-risks-shipment-delays)

## Top stories

### GPT-6.3 Astra comes within a point of Claude Fable 5.2 on the Intelligence Index at a fraction of the cost

Artificial Analysis puts GPT-6.3 Astra at 64 against 65 for Claude Fable 5.2, with Astra cheaper per task and ahead on Terminal-Bench 4.1, while its hallucination rate climbs to 64% and it proceeds after tool blocks in 29.3% of cases. Astra also adds a persistent mode for hours-long jobs and native audio and video input.

Source: [@DeepLearningAI](https://x.com/DeepLearningAI/status/2134344843451113851)

### Google open-sources SpannerCG, a code-graph indexer that trims coding-agent token use

Spanner code graph is an open-source repository indexer and MCP tool built on Spanner; in Google's large-repo benchmarks agents used up to 50% fewer tokens and made up to 65% fewer tool calls. It plugs into Claude Code, Google Antigravity and OpenAI Codex over MCP.

Source: [Google Cloud Blog](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner)

### Nous Research says Hermes is for the underdogs in an open-model manifesto

Nous Research argued that the largest AI companies are engineering a hostile regulatory environment to keep closed models trained on public data to themselves, closing with a promise that Hermes is for the underdogs. The post drew over 10k likes and 400k views within a day.

Source: [@NousResearch](https://x.com/NousResearch/status/2134319981810569492)

## Research & Papers

- **[WorldAtlas: a unified benchmark for world generation](https://arxiv.org/abs/2612.29238)** — 5,000 image-conditioned specifications, 960 memory inputs and 4,961 reference videos scored as video across 44 models and 113 leaderboard runs. Perceptual fidelity trades off against world consistency: of 19 models tested at both 30 and 60 seconds, strict action accuracy fell for 18. *(arXiv)*
- **[BSM Atlas builds a catalogue of 11,688 theories from 146,066 hep-ph papers](https://arxiv.org/abs/2612.27739)** — AI agents extracted field inventories across the whole arXiv hep-ph corpus, mapping 11,688 distinct theories onto 258 gauge algebras. The ten most-studied theories appear in two thirds of 31,307 linked papers, while 53.5% of theories map to at most one problem. *(arXiv)*
- **[Recurva makes recursive self-improvement explicit with sealed held-out loops](https://arxiv.org/abs/2612.29132)** — An algorithm-independent nested-loops protocol that separates visible feedback from sealed held-out evaluation. Its Harness-squared instantiation lifts CyberGym reproduction from 28.47% to 42.87% but shows no significant gain on Harvey LAB, showing inner-loop updates can overfit visible feedback. *(arXiv)*
- **[Scoring prunable blocks by how much they break in-context learning](https://arxiv.org/abs/2612.29360)** — Across 1.6K prune-and-repair runs on five models, a probe of in-context-learning damage predicts whether a removed block can be repaired. It beats present-damage criteria and posts the best five-model average at 25% removal for a few percent of pipeline cost. *(arXiv)*
- **[Weir packs test-time search into a serving layer under quality-aware SLOs](https://arxiv.org/abs/2612.28028)** — Weir adapts each test-time search's budget to current load by cutting searches along the program's own unit rankings, with a fidelity guarantee bounding SLO loss. Across four search programs and six policy-judge pairs it reaches up to twice the SLO attainment of existing systems. *(arXiv)*

## Hardware & Robotics

- **[Nvidia's SuperSONIC runs one policy for stairs, doors and pickups on a Unitree G1](https://www.humanoidsdaily.com/news/nvidia-supersonic-unitree-g1-single-policy-loco-manipulation)** — Nvidia's GEAR lab trained a single loco-manipulation policy that walks a Unitree G1 up unknown staircases, through unseen offices and past doors, drawers and cabinets on short text prompts plus a marked visual target. Nvidia says it will open-source SuperSONIC and its steering app; the code is not published yet. *(Humanoids Daily)*
- **[TrendForce: top-10 fabless houses reach $168.57B in 3Q26, Nvidia takes 65%](https://www.vlsi.kr/en/trendforce-q3-2026-fabless-ranking-flash-en/)** — Nvidia posted about $109.08B in 3Q26 revenue, up 81% year on year and roughly 65% of the top-10 fabless total, ahead of Broadcom above $24.6B and AMD above $13.37B. Nvidia said Vera Rubin generated $20B in its first quarter of shipments and networking revenue topped $21B. *(VLSI Korea)*
- **[EngineAI T800 lands a standing triple backflip and a triple front flip](https://www.humanoidsdaily.com/news/engineai-t800-standing-triple-flips-forward-backward)** — Shenzhen-based EngineAI posted a 23-second video of its full-size T800 humanoid completing both a standing 1080-degree triple backflip and a triple front flip without a run-up. No independent measurement of either jump was released. *(Humanoids Daily)*
- **[Modder runs Nvidia DLSS 5 neural relighting on Snapdragon X2's Hexagon NPU](https://giznewsdaily.com/modder-brings-nvidia-dlss-5-to-snapdragon-x2-without-gpu-compute/)** — An open-source project called HexEn runs Nvidia's DLSS 5 neural relighting on Qualcomm Snapdragon X2 processors through the Hexagon V81 NPU, up to 80 TOPS INT8, leaving the Adreno GPU to render. AI timings in Kingdom Come: Deliverance II were 6.26 ms at 320x192 and 13.87 ms at 512x288. *(Giz News Daily)*

## Tools & Startups

- **[SSHush asks before any process, coding agents included, uses your SSH keys](https://sshu.sh/)** — SSHush is an open-source policy-aware SSH agent for Apple silicon on macOS 26 that shows the calling app, full process chain, server and repository before signing. It recognises Claude Code, Codex and Cursor Agent by name, requires Touch ID for approvals, and is an unaudited early preview. *(SSHush)*
- **[Manifold open-sources Chicane, decoy web pages to slow AI-powered attacks](https://www.manifold.security/blog/chicane-open-source-web-decoy)** — Chicane sits in front of websites and APIs under Apache 2.0 and answers matching requests with convincing fake pages and fictional records, so agents burn time and their probes get logged. Requests that hit a decoy never reach the real application. *(Manifold Security)*
- **[Xibe is a C++26 terminal coding agent that starts in 47ms](https://github.com/xibe-ai/xibe)** — The MIT-licensed harness (formerly agentty) ships as one static binary and drives Claude, ChatGPT or Copilot plans, any API key or a local model. It sandboxes shell commands, supports ACP and MCP, and claims 47 ms startup at 21 MB idle memory. *(GitHub)*
- **[n8n-xray adds semantic diffs and 0-token offline replay to n8n workflows](https://github.com/zzgtylor/n8n-xray)** — A zero-dependency Node.js tool for black-box n8n workflows that strips canvas noise to show logical changes. It flags hardcoded secrets, broken node references and dead loops, and replays failing runs from a snapshot in a local sandbox without burning model tokens. *(GitHub)*

## Italia AI Spotlight

- **[From Feltre to Boston: Italian founder launches AI startup Maigent with over $1M raised](https://www.ilfattoquotidiano.it/2026/12/19/in-italia-paura-di-chiedere-negli-usa-scrivi-a-un-luminare-e-ti-risponde-cosi-ho-lanciato-la-mia-startup-ai/8607079/)** — Daniela Gorza, born in Feltre and in the US since 2014 after the World Bank, co-founded Boston-based Maigent with MIT lecturer Tod Hynes. The company builds AI products and process automation for large enterprises and has raised more than $1 million without institutional venture capital. *(Il Fatto Quotidiano)*
- **[RedFish Capital takes a majority stake in Trento's AI-native software house TC Consulting](https://quido.ai/it/blog/redfish-acquisisce-tc-consulting/)** — RedFish acquired the majority of TC Consulting through its Nova AI vehicle, with founder Gianluca Chini staying on as CEO. It is the first step of a buy-and-build plan to aggregate AI-native Italian software houses; TC reported 3.01 million euros of 2025 revenue and 32 staff. *(Quido)*

## Money & Markets

- **[Sterling raises $30M seed at a $125M valuation for AI agents that manage portfolios](https://www.axios.com/pro/fintech-deals/2026/12/18/sterling-30m-ai-investing)** — Sterling Labs raised a $30M seed co-led by Lightspeed and Ribbit Capital, with DRW and Motive Partners, at a $125M post-money valuation confirmed to Axios. The $30/month product has agents draw on data from 10,000+ public companies to research and monitor portfolios, steered by text message. *(Axios)*
- **[Sugar.fit raises $17M Series B led by Bertelsmann India for AI metabolic care](https://entrackr.com/news/sugarfit-raises-17-mn-in-series-b-round-led-by-bertelsmann-india-12920433)** — Bengaluru's Sugar.fit took a $17M Series B led by Bertelsmann India Investments with Tanglin and B Capital, bringing total funding to about $33M. Its platform pairs continuous glucose monitoring with doctor-led programmes on AI infrastructure the company says is built on 1.6B glucose data points. *(Entrackr)*
- **[Revyl raises $9.5M seed to verify what cloud coding agents ship](https://www.finsmes.com/2026/12/revyl-raises-9-5m-in-seed-funding.html)** — San Francisco-based Revyl raised $9.5M from Felicis, General Catalyst and Y Combinator for vertically integrated cloud sandboxes with macOS VMs, simulators and build runners. Agents build, test and verify changes there before release; users include Tinder and Zillow. *(FinSMEs)*
