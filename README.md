# Paolo Colombo (Synchopate)

I am **Paolo Colombo**. I have led global cybersecurity and offensive and defensive operations for more than 20 years, and I still build AI systems myself, close to the metal.

**Synchopate** is my independent personal research lab. It is run outside working hours and is not affiliated with or endorsed by my employer. I work on one stack, in four layers.

- **Security agents and cognitive memory.** Multi-agent systems for code auditing, vulnerability discovery and exploitability verification, backed by a local-first cognitive memory layer, Crystalline. Public results: UC Berkeley CyberGym, [89.6% pass@1](https://github.com/synchopate/cybergym-logos), and ARC-AGI-3, [97.69% on the public set](https://github.com/synchopate/arc-agi-crystalline).
- **Continual learning on frozen weights.** Darwin v7.1 learns after deployment with under 0.05% bounded additive capacity (~22 MB) on a 26.4B base that stays 100% frozen. On OOD-454 it reached 434/454 in blind repair against 429/454 for Rosetta, a rank-32 LoRA GRPO specialist. Statistical parity, p = 0.3593, and 36/36 on general capability. [Scorecard and SHA-256 verifier](https://github.com/synchopate/darwin-ood454-scorecard). The continual-learning engine and training code stay private; the frozen compiled stock GGUF release, Darwin Reverse Engineering (Frozen) (18.20 GiB, zero runtime hooks), is public on [Hugging Face](https://huggingface.co/Synchopate/Darwin-Reverse-Engineering-Frozen-GGUF) for open testing.
- **Model engineering and compression.** Monza behavioral post-training and MaxQ extreme quantization, published as 18 verifiable GGUF checkpoints on [Hugging Face](https://huggingface.co/Synchopate).
- **Open-source CPU runtime.** [llama-modchip v4.2.0](https://github.com/synchopate/llama-modchip), Apache 2.0, 1,493+ stars. It runs sparse MoE models from 3B to 763B on standard CPUs with 16 to 64 GB of RAM.

*Synchopate is an independent personal project. The opinions, benchmarks and code here are mine alone.*

- Website and benchmarks: [synchopate.github.io](https://synchopate.github.io/)
- Darwin interactive overview (English and Italian): [synchopate.github.io/darwin/](https://synchopate.github.io/darwin/)
- Darwin verifiable benchmark scorecard: [synchopate/darwin-ood454-scorecard](https://github.com/synchopate/darwin-ood454-scorecard)
- Open-source CPU runtime: [synchopate/llama-modchip](https://github.com/synchopate/llama-modchip)
- Public model checkpoints: [huggingface.co/Synchopate](https://huggingface.co/Synchopate)
- LinkedIn: [linkedin.com/in/paolocolombo](https://www.linkedin.com/in/paolocolombo)
- Contact: synchopate@gmail.com

---

## Proof 1: Continual learning on frozen weights (Darwin v7.1)

Tested on **OOD-454**, a public binary reverse-engineering benchmark of 454 unseen x86_64 and ARM64 binaries by Chandelkar 2026 ([arXiv:2612.12500](https://arxiv.org/abs/2612.12500), [HACKE-RC/rosetta](https://github.com/HACKE-RC/rosetta)). Every solution is graded strictly by compilation, differential fuzzing, and crash parity with no source code shown.

| Model | Trainable parameters | General Knowledge (36 tasks) | Single-shot Pass 1 | 2-turn blind repair | Unique programs solved |
|---|---|---:|---:|---:|---:|
| **Monza Base** (frozen) | 0 | 36/36 | 384/454 (84.6%) | 425/454 (93.6%) | 192/219 (87.7%) |
| **Rosetta** (specialized LoRA RL) | 371.1M (1.41%, trained on 5,908 tasks + teacher) | 36/36 | **397/454 (87.4%)** | 429/454 (94.5%) | 196/219 (89.5%) |
| **Synchopate Darwin v7.1** | **<0.05% bounded capacity (~22 MB, 952 tasks, no teacher)** | **36/36** | 383/454 (84.4%) | **434/454 (95.6%)** | **200/219 (91.3%)** |

- **Honest trade-off:** 434 vs 429 is statistical parity (McNemar p = 0.3593) with >30x smaller additive footprint than Rosetta LoRA and zero regressions on Pass-1 answers. Rosetta still leads single-shot Pass 1 (397 vs 383) and reports 95.6% unquantized with 3 repair turns.
- **4-wave continual streaming:** Across 4 strictly disjoint waves with zero task overlap, Darwin beat quantized Rosetta on all 3 unseen post-cycle waves (324/340 vs 319/340, p = 0.3323; on Wave 4 Base scored 103 vs Darwin 101), lifted Pass 1 from 383 to 390/454, and kept 36/36 on General Knowledge at every checkpoint.
- **Darwin Reverse Engineering (Frozen) (Apache 2.0, zero hooks):** Download [Darwin Reverse Engineering (Frozen)](https://huggingface.co/Synchopate/Darwin-Reverse-Engineering-Frozen-GGUF) (18.20 GiB, runs drop-in on unmodified `llama.cpp`, Ollama, LM Studio, and `llama-modchip v4.2.0`; [working Google Colab notebook](https://colab.research.google.com/github/synchopate/llama-modchip/blob/main/notebooks/darwin_re_frozen_colab.ipynb)). Directly measured on stock `llama-server`: 36/36 General-36 and 15/21 blind repair on all 21 discordant OOD-454 tasks (matching raw Darwin v7.1 15/21, +9 vs Monza Base 6/21; Pass 1: 12/21 vs 8/21 raw hook and 3/21 base). We did not re-run the remaining 433 concordant tasks on the compiled build; independent full OOD-454 verification and discrepancy reports are welcome.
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
