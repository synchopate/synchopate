# Paolo Colombo (Synchopate)

Personal independent AI systems research by **Paolo Colombo**. I build two things: **Synchopate Darwin**, a system for continual post-deployment learning on frozen base weights, and **llama-modchip**, an open-source Apache 2.0 runtime that runs large open-weight language models on standard CPUs without GPUs.

*Personal project disclaimer: Synchopate is an independent personal research project conducted outside working hours. Opinions, benchmarks, and code here are strictly my own and are not affiliated with or endorsed by my employer.*

- Website and benchmarks: [synchopate.github.io](https://synchopate.github.io/)
- Darwin interactive overview (English and Italian): [synchopate.github.io/darwin/](https://synchopate.github.io/darwin/)
- Darwin verifiable benchmark scorecard: [synchopate/darwin-ood454-scorecard](https://github.com/synchopate/darwin-ood454-scorecard)
- Open-source CPU runtime: [synchopate/llama-modchip](https://github.com/synchopate/llama-modchip)
- Public model checkpoints: [huggingface.co/Synchopate](https://huggingface.co/Synchopate)
- Contact: synchopate@gmail.com

---

## Core Research Tracks

| Track | What it does | Public verifiable evidence | License / Access |
|---|---|---|---|
| **Synchopate Darwin** | Teaches a deployed model new technical skills while keeping 100% of its base weights frozen, using 21.7 MB of auditable additive capacity (0.041% of a 26.4B base). | Per-task logs, SHA-256 manifest, and zero-dependency verifier: [darwin-ood454-scorecard](https://github.com/synchopate/darwin-ood454-scorecard) | Public scorecard; proprietary core |
| **llama-modchip** | Open-source CPU and hybrid inference runtime on `llama.cpp` (`v4.2.0`, 1,493+ stars) with 0-GPU CPU-RAM MoE cache, `RouteCrack 2.0`, `SF1Bit`, `SealKV`, and multi-node RAM pooling. | Source patches, CI-tested portable Linux binaries, paper PDF, and JSON benchmarks: [synchopate/llama-modchip](https://github.com/synchopate/llama-modchip) | Open source (Apache 2.0) |

Alongside these two tracks, I publish open quantized and post-trained GGUF checkpoints on [Hugging Face](https://huggingface.co/Synchopate) (including Apache 2.0 [Inkling-2-Mini Monza-RS v3](https://huggingface.co/Synchopate/Inkling-2-Mini-Monza-RS-v3-GGUF), [Qwen4-35B-A3B](https://huggingface.co/Synchopate/Qwen4-35B-A3B-MaxQ-GGUF), [Qwen3.8-176B](https://huggingface.co/Synchopate/Qwen3.8-Flash-Next-MaxQ-64GB-GGUF), and [Nemotron-30B](https://huggingface.co/Synchopate/NVIDIA-Nemotron-3.5-30B-A3B-MaxQ-16GB-GGUF)) so anyone can inspect and reproduce the resulting model behavior and perplexity/KLD numbers directly.

---

## Proof 1: Continual learning on frozen weights (Darwin v7.1)

Tested on **OOD-454**, a public binary reverse-engineering benchmark of 454 unseen x86_64 and ARM64 binaries by Chandelkar 2026 ([arXiv:2612.12500](https://arxiv.org/abs/2612.12500), [HACKE-RC/rosetta](https://github.com/HACKE-RC/rosetta)). Every solution is graded strictly by compilation, differential fuzzing, and crash parity with no source code shown.

| Model | Trainable parameters | General Knowledge (36 tasks) | Single-shot Pass 1 | 2-turn blind repair | Unique programs solved |
|---|---|---:|---:|---:|---:|
| **Monza Base** (frozen) | 0 | 36/36 | 384/454 (84.6%) | 425/454 (93.6%) | 192/219 (87.7%) |
| **Rosetta** (specialized LoRA RL) | 371.1M (1.41%, trained on 5,908 tasks + teacher) | 36/36 | **397/454 (87.4%)** | 429/454 (94.5%) | 196/219 (89.5%) |
| **Synchopate Darwin v7.1** | **10.8M (0.041% / 21.7 MB, 952 tasks, no teacher)** | **36/36** | 383/454 (84.4%) | **434/454 (95.6%)** | **200/219 (91.3%)** |

- **Honest trade-off:** 434 vs 429 is statistical parity (McNemar p = 0.3593) with 34x fewer trainable parameters than Rosetta LoRA and zero regressions on Pass-1 answers. Rosetta still leads single-shot Pass 1 (397 vs 383) and reports 95.6% unquantized with 3 repair turns.
- **4-wave continual streaming:** Across 4 strictly disjoint waves with zero task overlap, Darwin beat quantized Rosetta on all 3 unseen post-cycle waves (324/340 vs 319/340, p = 0.3323; on Wave 4 Base scored 103 vs Darwin 101), lifted Pass 1 from 383 to 390/454, and kept 36/36 on General Knowledge at every checkpoint.
- **Verify locally:** Clone [synchopate/darwin-ood454-scorecard](https://github.com/synchopate/darwin-ood454-scorecard) and run `python3 verify_scorecard.py`.

---

## Proof 2: Frontier models on CPUs without GPUs (llama-modchip v4.2.0)

**Repository:** [synchopate/llama-modchip](https://github.com/synchopate/llama-modchip) | **Latest release:** [v4.2.0](https://github.com/synchopate/llama-modchip/releases/tag/v4.2.0) | **Methodology:** [Benchmark Methodology](https://github.com/synchopate/llama-modchip/blob/main/docs/BENCHMARK_METHODOLOGY.md) | **Cluster guide:** [Multi-Node Cluster](https://github.com/synchopate/llama-modchip/blob/main/docs/MULTI_NODE_CLUSTER.md)

All single-user CPU numbers below were measured on one 16-core AMD Zen 5 processor with zero GPUs and zero swap:

- **DeepSeek-V4.1-Flash-1214 (763.2B, 213.45 GiB on disk):** 5.87 tokens/s warm (6.88 peak, 95.51% cache hit rate, 61.57 GiB peak RAM) with zero-RAM RouteCrack 2.0, and up to 6.44 tokens/s warm (8.16 peak, 59.08 GiB peak RAM, 100% bit-exact SHA-256 parity) with DSpark + SF1Bit via the v4.2.0 0-GPU CPU-RAM MoE Cache.
- **Qwen4 35B:** 26 to 34 tokens/s in high-precision mode (up to 46.7 tokens/s in compact 16 GB mode).
- **Qwen3.8 176B:** 15.6 to 22.0 tokens/s inside a strict 60 GB cold memory limit with zero swap and zero page reclaim.
- **GLM-5.3 194B:** 9.4 to 11.4 tokens/s on CPU (up to 12.1 tokens/s with optional on-load trunk compression).
- **Inkling-2-Mini Monza-RS v3 (14.3 GB, Apache 2.0):** 227 tokens/s prompt processing and 13.9 tokens/s generation on CPU.
- **Unlimited-SVG 3.3B (vision-to-SVG):** 85 to 100 tokens/s on CPU in under 3 GB.
- **Multi-node clustering (included in v4.2.0):** Pool system RAM across standard 1 Gbps LAN or SSH tunnels with mutual HMAC authentication and fail-closed security defaults.
