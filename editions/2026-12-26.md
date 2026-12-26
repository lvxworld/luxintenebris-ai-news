# Lux in Tenebris — AI dispatches · December 26, 2026

> A daily dark-broadsheet recap of the most disruptive AI news from the last 24 hours.
> Issue No. 184 · https://luxintenebris.news/

## Lead Physical AI, public money: Japan backs Sakana AI with up to ¥22B for physical AI and world models

Japan's industry ministry, through NEDO, picked Tokyo-based Sakana AI from five applicants for up to ¥22 billion (about $136M) in non-dilutive commissioned research funding running fiscal 2026-2028. Sakana will pretrain from scratch a language model for AI agents and a world model for physical AI, using agents to speed up its own model development, with results shared with SoftBank- and Sony-backed Noetra. It is the largest public grant to a Japanese AI startup on record, roughly a third of Sakana's private funding to date.

Source: [The Japan News (Yomiuri)](https://japannews.yomiuri.co.jp/politics/politics-government/20261225-365787/)

## Top stories

### LeCun: Sora was cancelled, its group disbanded, and a robotics revival was also shut down

Yann LeCun posted that OpenAI's Sora video model "totally sucked at capturing physics," that Sora was cancelled and its group disbanded, and that a brief revival as a robotics group under Aditya Ramesh was disbanded too. OpenAI has not confirmed or commented on the account.

Source: [@ylecun](https://x.com/ylecun/status/2136449013754863647)

### Cerebras sued over wafer-scale chip lifespan as CS-3 idles at 80% of rated power

A proposed class action in Northern California alleges CS-3 wafers wear out far faster than the 3-5 year depreciation schedule Cerebras gave IPO investors, with short-seller Culper Research putting real lifespan at 1.5-2.5 years. The suit cites measurements of CS-3 idling at 80% of rated power versus about 20% for Nvidia GPUs and claims the "dummy operations" that keep the wafer thermally even accelerate wear; Cerebras says fewer than 0.5% of CS-3 chips have been retired since 2024.

Source: [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/worlds-largest-chip-is-wearing-out-far-faster-than-cerebras-told-investors-lawsuit-alleges-short-seller-pegs-real-lifespan-at-1-5-to-2-5-years-wafer-scale-system-measured-idling-at-80-percent-of-its-rated-power-versus-20-percent-for-nvidia-gpus)

### Neutrino-2 squeezes a 26.4B reasoning model into 4.8 GB for local use

Fermion Research compressed a 26.4B looped reasoning model built on Thinking Machines' Inkling-2-Mini 10.87x, from 52.14 GB of 16-bit weights to 4.80 GB while keeping 98.8% of the original accuracy. It sustains 102.1 tok/s on a fanless 16 GB MacBook Air M5 and holds a 131K context in 6.3 GB of RAM with Fermion-KV; it was Product Hunt's top launch of the day.

Source: [Fermion Research](https://www.fermionresearch.com/research/neutrino-2/)

## Research & Papers

- **[RSIBench: can AI agents improve their own harnesses?](https://huggingface.co/papers/2612.41450)** — The benchmark lets an agent revise its own open-source Pi agent harness across rounds with model weights frozen, then scores it on 100 held-out tasks across terminal work, environment learning, software engineering and science. Seven models are evaluated, with an "RSI lift" metric for how much the final harness gains generalize beyond the training tasks. *(HuggingFace)*
- **[QuickGameBench tests AI systems that see, think and act in real time](https://arxiv.org/abs/2612.40075)** — Twenty browser games of at most one minute, played without pausing, across 18 AI systems and a five-person human panel: humans average 0.793 with 72% of runs cleared, while the best AI, a live-video desktop agent, reaches 0.605 — nearly 34x the same model in a turn-based harness, and every API or local-GPU harness caps out at 0.126. *(arXiv)*
- **[CDLM-Solver gets 1,000 tokens out of continuous diffusion LMs in 16 steps](https://arxiv.org/abs/2612.41338)** — A training-free sampler extrapolates changes in model predictions to strengthen feedback between token positions and concentrates network evaluations in a narrow noise band, producing better text from the same pretrained models with far fewer function evaluations. *(arXiv)*
- **[NumericBridge tracks down numerical drift when models move from GPU to NPU](https://arxiv.org/abs/2612.41334)** — An open-source tool for reproducing, diagnosing and fixing the numerical discrepancies that appear when large models move between GPU and NPU stacks or across software versions, aimed at infrastructure engineers who lack NPU depth when results diverge from a GPU baseline. *(arXiv)*
- **[Audit starvation: fixed human-audit budgets miss whole classes of agent violations](https://arxiv.org/abs/2612.41276)** — Spending a small audit budget on the actions monitors rank as most suspicious misallocates oversight across kinds of instruction violations. Ranking audits by the true likelihood ratio of monitor scores is shown to maximize overall violation recall at a fixed budget. *(arXiv)*

## Open Source & Models

- **[Ant Group's inclusionAI drops Ling-3.3-flash: 560B MoE, native multimodal, MIT licence](https://huggingface.co/inclusionAI/Ling-3.3-flash)** — The 560B-parameter mixture-of-experts with 25B active per token takes text, image and video in a 1M-token context, and jumps from 30 to 41 on the Artificial Analysis Intelligence Index v5.1.1 versus Ling-3.2-flash, with Terminal-Bench-Science rising from 19.1% to 39.0% and AA-Omniscience hallucinations down from 34.7% to 20.8%. Weights are MIT-licensed with SGLang and vLLM quickstarts, alongside a terminal coding agent called Ling-Harness. *(Hugging Face)*
- **[Japan's NII releases llm-jp-4.2-8b-thinking under Apache 2.0](https://huggingface.co/llm-jp/llm-jp-4.2-8b-thinking)** — The National Institute of Informatics published the 8B thinking model of its LLM-jp-4.2 series, post-trained with SFT, DPO, RL for specialist experts and distillation, covering English, Japanese and 13 programming languages. FP8, GGUF and Eagle3 speculative-decoding variants are already on the hub. *(Hugging Face)*
- **[BAAI's BrainToken maps human, monkey and mouse neural recordings into one token vocabulary](https://huggingface.co/baai-brain/braintoken-1221-human)** — A family of Apache 2.0 encoders turns neural and behavioural recordings, from spikes to fMRI, into a single discrete token space so downstream models can be shared instead of retrained per modality. Per-modality checkpoints for human, monkey, mouse and behaviour are published separately. *(Hugging Face)*

## Waves & Weights

- **[ACE-Step 1.5 XL MIDI-Singing V2 sings any MIDI melody with zero-shot voice cloning in 51 languages](https://huggingface.co/laion/ACE-Step-1.5-XL-25Hz-MIDI-Singing-V2-SFT)** — LAION's 4.17B flow-matching DiT, Apache-2.0, turns a MIDI melody, lyrics and a vocal caption — plus an optional 3-15 s reference vocal — into singing across 51 languages, reaching 0.706 EARS speaker similarity against 0.267 caption-only. The release includes an SFT checkpoint, a Stage-3 Flow-DPO variant trained over 35 styles, and a public 51k-clip latent dataset. *(HuggingFace)*
- **[VOX: a 4B text LLM speaks raw 24 kHz waveforms with no codec or vocoder](https://arxiv.org/abs/2612.38633)** — VOX adapts Qwen3-4B to emit 1,024-sample waveform patches with inter-chunk KV-cached autoregression and intra-chunk flow matching, using a harmonic refiner and early-time WavLM grounding to hold speaker identity. Trained on 100K hours of Emilia, it reports 2.59% WER, 0.66 SIM-O and 3.89 UTMOS on Seed-TTS-Eval; no weights link appears in the abstract. *(arXiv)*
- **[ZONOS3-Mini ported to the Snapdragon 8 Elite Gen 5 NPU: first audio in 0.36 s](https://huggingface.co/nnopt-dev/ZONOS3-Mini-QAIRT)** — A community port compiles Zyphra's Apache-2.0 ZONOS3-Mini TTS and the ZAC-1 codec into 24 Qualcomm QNN context binaries for the Hexagon v81 NPU, with a custom C++ runner and no llama.cpp or ONNX Runtime path. On a Galaxy S26+ it produces 5.9 s of 44.1 kHz speech in 1.22 s, first audio after 0.36 s. *(HuggingFace)*
- **[Qwen3-ASR-Enhanced-0.6B cuts hallucination on non-speech audio from 43% to 1.45%](https://huggingface.co/hynt/Qwen3-ASR-Enhanced-0.6B)** — An Apache-2.0 fine-tune of Qwen3-ASR-0.6B on about 2,500 hours of Vietnamese and empty-target silence, noise and music, trained for one epoch on a single RTX 3090. Vietnamese WER falls from 11.88 to 9.07 while the 29-language average holds at 23.38. *(HuggingFace)*
- **[An 8,979-parameter neural voice that fits entirely inside one QR code](https://ampixa.com/Q)** — Ampixa packed every weight of a 24 kHz English voice plus 80 harmonic-synth phases into the URL fragment of a single QR code and synthesizes speech in pure JavaScript once the page loads, with the network off. On 200 held-out sentences the 9k voice scores 8.53% WER and 2.60 UTMOS, versus 4.23% and 3.69 for the 53 KB voice in sanotts 0.7.1. *(ampixa.com)*
- **[SpeechReader: frozen text LLMs read, edit and clone voices through a plain-text spectrogram](https://arxiv.org/abs/2612.39974)** — Utterances are encoded as SpectroText — phones annotated with duration, pitch, loudness and spectral shape in physical units — so a text LLM that has never heard audio can understand, edit and generate speech. Frontier text LLMs reach 83.7% on the speech questions of MMAU test-mini, and a learned skill cuts voice-cloning WER from 28.6% to 5.4%. *(arXiv)*

## Tools & Startups

- **[Comilla is a free Mac app that types by reading your lips, microphone off](https://comilla.app/)** — Comilla uses the camera to read lip movement and types the sentence at your cursor on a shortcut, processing video on-device with the microphone left off. It is open source, English-only, requires macOS 26.2 or later on Apple silicon, and launched on Product Hunt on December 25. *(Comilla)*
- **[Hey Mint: open-source Jarvis-style voice assistant for the Mac notch](https://github.com/shivatmax/heymint)** — The GPL-3.0 macOS assistant lives in the notch: say "Hey Mint" and it clicks and types in your apps, browses, finds files and replies to messages out loud. It also adds dictation, bot-free meeting notes, phone-to-Mac texting and Claude Code approvals from the notch. *(GitHub)*
- **[Rogue edits open-weight language models without a refusal vector](https://news.ycombinator.com/item?id=51051890)** — A Show HN project that modifies model weights directly instead of steering behaviour at inference time, aimed at people who want to edit open-weight models rather than apply a refusal vector. It drew 76 points on Hacker News. *(Hacker News)*
- **[Diffkind reviews pull requests against each API provider's current docs](https://diffkind.com/)** — The service compares third-party API calls with the provider's live documentation to flag retired endpoints, missed pagination and unsafe retries, and can open a draft PR when an API changes. Public repository scans are free without an account; it launched on Product Hunt on December 25. *(Diffkind)*

## Italia AI Spotlight

- **[AI4I in Turin plans 2027 growth: more companies, a robotics hub and a supercomputer upgrade](https://torino.repubblica.it/cronaca/2026/12/25/news/ai4i_torino_accelera_sull_intelligenza_artificiale-425825784/)** — Italy's national institute for AI in industry, based at OGR Tech, says its SUK platform should grow from 300 to 550 certified technology providers and from 170 to 300 client companies. The roadmap adds a robotics hub, an upgrade of the Peano supercomputer and recruitment of young researchers from abroad. *(la Repubblica Torino)*
- **[Reply's Sprint Reply built the MCP integration that lets easyJet book flights inside Meta's Muse agent](https://www.borsaitaliana.it/borsa/notizie/radiocor/finanza/dettaglio/reply-partnership-con-easyjet-per-abilitare-prenotazioni-con-agente-ai-muse-nRC_25122026_1340_251151150.html)** — Sprint Reply wired easyJet and easyJet holidays inventory into Muse, Meta's personal AI agent, over a Model Context Protocol server giving real-time access to prices and availability. Booking completes only after the user confirms; easyJet is one of the first UK brands on the platform. *(Borsa Italiana (Radiocor))*

## Money & Markets

- **[TCS and TPG add ₹850 crore to their HyperVault AI data centre joint venture](https://cio.eletsonline.com/artificial-intelligence/tcs-tpg-hypervault-ai-data-centre/77438/)** — Tata Consultancy Services and TPG put another ₹850 crore (about $91.5M) into HyperVault AI Data Centre Ltd, keeping the 51:49 split, per Indian regulatory filings. Total investment in the entity is now ₹1,250 crore since the November 2025 partnership, funding a planned 1 GW campus in Hyderabad. *(Elets CIO)*
- **[China's Xilian raises about $15M for invasive brain-computer interfaces](https://dealroom.co/news/184908-china-s-xilian-raises-15m-angel-round-for-invasive-brain-implants/)** — Shanghai-based Xilian Technology (SiClink) raised more than RMB 100 million in an angel+/Pre-A round to build invasive bidirectional brain-computer interfaces and neural datasets, with Shenzhen Capital Group, Vision Plus Capital and Industrial Securities participating alongside GL Ventures and BlueRun. The company was founded in December 2025. *(Dealroom News)*
- **[H2Corporation raises ¥2.3B Series A co-led by Brick & Mortar Ventures and NEA for construction AI](https://dealroom.co/news/184903-japan-s-h2-raises-14-2m-series-a-for-construction-ai/)** — The Tokyo company raised about $14.2M with Coral Capital, Spiral Capital, JAFCO, MetaProp and others participating, and says ARR is up 10x since 2024. Its AISekisan platform reads construction drawings and generates material takeoffs, quotes and orders for building-materials suppliers. *(Dealroom News)*
- **[Moke Robotics closes an angel-plus round reported at hundreds of millions of yuan](https://www.ai-market-watch.com/news/beijing-robotics-ai-startup-moke-robotics-closes-angel-plus-round-worth-hundreds-he6t55)** — The Beijing embodied-AI startup, founded in April 2026, says it builds foundation models for real-time physical intelligence; STAR Market Daily reported the round at hundreds of millions of yuan without naming terms or investors. DeepTech instead frames the number as cumulative capital across three rounds in under eight months, so the total remains unconfirmed. *(AI Market Watch)*
