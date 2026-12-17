# Synchopate — Independent AI Systems Research

Building a **4-pillar AI systems stack** separating **Intelligence & Precision** (Axis 1) from **Physical Efficiency & Silicon Acceleration** (Axis 2), united by **Verifiable Execution & SHA-256 Reproducibility**:

- **Research Hub:** [synchopate.github.io](https://synchopate.github.io/)
- **Interactive Darwin Deck (EN / IT):** [synchopate.github.io/darwin/](https://synchopate.github.io/darwin/)
- **Contact:** `synchopate@gmail.com`

---

## The 4-Pillar Systems Architecture (Decoupled Intelligence & Efficiency)

| Pillar | Axis | Scope & Public Evidence | Availability |
|---|---|---|---|
| **1. Continual Post-Deployment Learning (`Synchopate Darwin`)** | Intelligence (Axis 1) | Evolves open-weight models from execution-verified experience on `100%` frozen base weights using compact additive capacity (`0.041%` / `21.68 MB` BF16). Public OOD-454 scorecard: [`darwin-ood454-scorecard`](https://github.com/synchopate/darwin-ood454-scorecard) | Proprietary core · Public verifiable scorecard |
| **2. Behavioral Refinement & Domain Alignment** | Intelligence (Axis 1) | Post-training reasoning discipline, structural MoE trimming, and controlled domain/policy calibration for authorized enterprise and defensive security workflows without destructive full retraining (e.g., `Monza-RS v3` base checkpoint). | Proprietary R&D (NDA / Enterprise) |
| **3. Sensitivity-Guided Ultra-Low-Bit Compression** | Physical Efficiency (Axis 2) | Global sensitivity-guided mixed-precision bit allocation and single-pass error-compensated quantization fitting `26B–284B` frontier MoE checkpoints cleanly into `16 / 32 / 64 GB` RAM tiers (verified across the CPU fleet benchmarks on [synchopate.github.io](https://synchopate.github.io/#benchmarks)). | Proprietary R&D (NDA / Enterprise) |
| **4. Open-Source Zero-GPU & Multi-Node Runtime (`llama-modchip`)** | Physical Efficiency (Axis 2) | Apache 2.0 CPU/hybrid inference engine featuring `RouteCrack 2.0`, AVX-512 / NEON / Metal fused kernels, `SF1Bit` LM-Head, and hardened Multi-Node CPU/Hybrid Cluster (`./modchip cluster`): [`synchopate/llama-modchip`](https://github.com/synchopate/llama-modchip) | Open Source (Apache 2.0) |

*Cross-Cutting Verification Seal:* Every public benchmark separates intelligence gains (Axis 1) from physical compression/runtime gains (Axis 2) using objective compiler/fuzzer/cgroup harnesses and SHA-256 manifests — zero LLM-as-a-judge.

---

## Flagship Public Proof 1: Synchopate Darwin v7.1 (OOD-454)

**Verifiable Scorecard & Zero-Dependency SHA-256 Verifier:** **[`synchopate/darwin-ood454-scorecard`](https://github.com/synchopate/darwin-ood454-scorecard)**

Evaluated on **OOD-454** binary reverse engineering (Chandelkar 2026, [arXiv:2612.12500](https://arxiv.org/abs/2612.12500), `rexion-ai/rosetta`) under a matched quantized GGUF 2-turn blind CEGAR harness (`16,384` ctx/slot, greedy `T=0`, real GCC/Clang + differential fuzzing + crash parity, zero ground-truth C exposed):

| Model (Matched Quantized GGUF Harness) | Trainable Params & Scope | General-36 | OOD-454 Pass 1 | OOD-454 Retrial (2-Turn) | Unique Programs (`N=219`) |
|---|---|---:|---:|---:|---:|
| **Monza Base** (Frozen) | `0` delta params | `36/36` | `384/454` (84.58%) | `425/454` (93.61%) | `192/219` (87.67%) |
| **Rosetta** (`rosetta-baseline-q5km`) | Rank-32 LoRA (`371.1M` / `1.41%` / `1.48 GB` FP32 · 5,908 tasks + teacher Stage 2) | `36/36` | **`397/454` (87.44%)** | `429/454` (94.49%) | `196/219` (89.50%) |
| **Synchopate Darwin v7.1** | **100% frozen base + `10.84M` (`0.041%` / `21.68 MB` BF16)** · **`34.2x` fewer params than Rosetta LoRA** · 952 clean tasks, zero teacher stage | **`36/36` (100%)** | `383/454` (84.36%) | **`434/454` (95.59%)** | **`200/219` (91.32%)** |

- **Statistical & Protocol Transparency:** On matched quantized Retrial, Darwin v7.1 scores `434/454` vs Rosetta `429/454` (`-20%` residual errors, McNemar `p = 0.3593` — statistical parity / +5 numerical lead at `34.2x` fewer trainable parameters than Rosetta LoRA and `~2,434x` fewer than full-weight RL) and vs Base `425/454` (`p = 0.0784`), with **`100%` (`60/60`) on `crash_parity`**, **`96.11%` (`173/180`) on `arm64_cross_isa`**, and **`0` Turn-0 regressions**. Rosetta leads single-shot Pass 1 (`397` vs `383`) and reports `95.59%` unquantized with 3-turn repair.
- **4-Wave Disjoint Continual Streaming (`W1 -> S1 -> W2 -> S2 -> W3 -> S3 -> W4`):** `0` cross-wave `task_id`/`base_id` overlap (max 3-gram Jaccard `0.2239`). Darwin outperformed quantized Rosetta **3-for-3** on unseen post-cycle waves (`110/112`, **`113/114 = 99.12%`**, `101/114` -> `324/340` vs `319/340`, `p = 0.3323`; `+1` vs static v7.1 `p = 1.0000`; on Wave 4 Base scored `103` vs Darwin `101` vs Rosetta `100`), lifting Pass 1 from `383` to `390/454` with **zero measured forgetting on General-36** (`36/36` across all 4 checkpoints / 3 consolidation cycles).
- **Verify in 1 second:** clone [`synchopate/darwin-ood454-scorecard`](https://github.com/synchopate/darwin-ood454-scorecard) and run `python3 verify_scorecard.py`.

---

## Flagship Public Proof 2: `llama-modchip` (`v4.1.1` + Multi-Node Cluster on `main`)

**Repository:** **[`synchopate/llama-modchip`](https://github.com/synchopate/llama-modchip)** · **Release:** **[`v4.1.1`](https://github.com/synchopate/llama-modchip/releases/tag/v4.1.1)** · **Multi-Node Guide:** **[`docs/MULTI_NODE_CLUSTER.md`](https://github.com/synchopate/llama-modchip/blob/main/docs/MULTI_NODE_CLUSTER.md)**

- **Zero-GPU 176.5B–284B MoE on Commodity CPUs:** `15.64 ± 0.05 t/s` aggregate (`22.00 t/s` W1) on `176.5B` Qwen3.8 inside a cold 60 GiB Cgroup v2 (`0 GPU`, `pgsteal=0`, `Swap=0`) via `RouteCrack 2.0` (832-byte L1 SIMD Micro-Arbiter) and multi-ISA AVX-512 / NEON / Metal kernels.
- **Hardened Multi-Node CPU/Hybrid Cluster (`./modchip cluster` on `main`):** Pool RAM across 2+ heterogeneous machines over 1 Gbps Ethernet or encrypted SSH tunnels (`-sm layer` with anchored coordinator LM-head & MTP pinning, optional 2-node `-sm tensor` with negotiated `auto|f32|bf16|q8` AllReduce, mutual HMAC-SHA256 admission auth, and remote `GGML_OP_CUSTOM` execution blocked).
