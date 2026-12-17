# Synchopate — Independent AI Systems Research

Building two complementary AI systems pillars: **continual post-deployment learning with zero catastrophic forgetting** and **zero-GPU / multi-node frontier MoE inference on commodity CPUs**.

- **Research Hub:** [synchopate.github.io](https://synchopate.github.io/)
- **Interactive Darwin Deck (EN / IT):** [synchopate.github.io/darwin/](https://synchopate.github.io/darwin/)
- **Contact:** `synchopate@gmail.com`

---

## 1. Synchopate Darwin v7.1 — Continual Post-Deployment AI Evolution

> Can an open-weight `26.4B` model acquire hard domain skills after deployment while keeping **100% of its base weights frozen**, using **zero privileged teacher models**, and forgetting nothing?

**Verifiable Scorecard & Zero-Dependency SHA-256 Verifier:** **[`synchopate/darwin-ood454-scorecard`](https://github.com/synchopate/darwin-ood454-scorecard)**

Evaluated on **OOD-454** binary reverse engineering (Chandelkar 2026, [arXiv:2612.12500](https://arxiv.org/abs/2612.12500), `rexion-ai/rosetta`) under a matched quantized GGUF 2-turn blind CEGAR harness (`16,384` ctx/slot, greedy `T=0`, real GCC/Clang + differential fuzzing + crash parity, zero ground-truth C exposed):

| Model (Matched Quantized GGUF Harness) | Trainable Params & Scope | General-36 | OOD-454 Pass 1 | OOD-454 Retrial (2-Turn) | Unique Programs (`N=219`) |
|---|---|---:|---:|---:|---:|
| **Monza Base** (Frozen) | `0` delta params | `36/36` | `384/454` (84.58%) | `425/454` (93.61%) | `192/219` (87.67%) |
| **Rosetta** (`rosetta-baseline-q5km`) | Rank-32 LoRA (`371.1M` / `1.41%` / `1.48 GB` FP32 · 5,908 tasks + teacher Stage 2) | `36/36` | **`397/454` (87.44%)** | `429/454` (94.49%) | `196/219` (89.50%) |
| **Synchopate Darwin v7.1** | **100% frozen base + `10.84M` (`0.041%` / `21.68 MB` BF16)** · **`34.2x` fewer params than Rosetta LoRA** · 952 clean tasks, zero teacher stage | **`36/36` (100%)** | `383/454` (84.36%) | **`434/454` (95.59%)** | **`200/219` (91.32%)** |

- **Statistical & Protocol Transparency:** On matched quantized Retrial, Darwin v7.1 scores `434/454` vs Rosetta `429/454` (`-20%` residual errors, McNemar `p = 0.3593` — statistical parity / +5 lead at `34.2x` fewer trainable parameters than Rosetta LoRA and `~2,434x` fewer than full-weight RL) and vs Base `425/454` (`p = 0.0784`), with **`100%` (`60/60`) on `crash_parity`**, **`96.11%` (`173/180`) on `arm64_cross_isa`**, and **`0` Turn-0 regressions**. Rosetta leads single-shot Pass 1 (`397` vs `383`) and reports `95.59%` unquantized with 3-turn repair.
- **4-Wave Disjoint Continual Streaming (`W1 -> S1 -> W2 -> S2 -> W3 -> S3 -> W4`):** `0` cross-wave `task_id`/`base_id` overlap (max 3-gram Jaccard `0.2239`). Darwin outperformed quantized Rosetta **3-for-3** on unseen post-cycle waves (`110/112`, **`113/114 = 99.12%`**, `101/114` -> `324/340` vs `319/340`), lifting Pass 1 from `383` to `390/454` while preserving **`36/36 (100%)`** General-36 across all 4 consecutive checkpoints.
- **Verify in 1 second:** clone [`synchopate/darwin-ood454-scorecard`](https://github.com/synchopate/darwin-ood454-scorecard) and run `python3 verify_scorecard.py`.

---

## 2. `llama-modchip` — Apache 2.0 Zero-GPU & Multi-Node Frontier MoE Inference

**Repository:** **[`synchopate/llama-modchip`](https://github.com/synchopate/llama-modchip)** · **Multi-Node Guide:** **[`docs/MULTI_NODE_CLUSTER.md`](https://github.com/synchopate/llama-modchip/blob/main/docs/MULTI_NODE_CLUSTER.md)**

- **Zero-GPU 176.5B–284B MoE on Commodity CPUs:** `15.64 ± 0.05 t/s` aggregate (`22.00 t/s` W1) on `176.5B` Qwen3.8 inside a cold 60 GiB Cgroup v2 (`0 GPU`, `pgsteal=0`, `Swap=0`) via `RouteCrack 2.0` (832-byte L1 SIMD Micro-Arbiter) and multi-ISA AVX-512 / NEON / Metal kernels.
- **Hardened Multi-Node CPU/Hybrid Cluster (`./modchip cluster`):** Pool RAM across 2+ heterogeneous machines over 1 Gbps Ethernet or encrypted SSH tunnels (`-sm layer` with anchored coordinator LM-head & MTP pinning, optional 2-node `-sm tensor` with negotiated `auto|f32|bf16|q8` AllReduce, mutual HMAC-SHA256 admission auth, and remote `GGML_OP_CUSTOM` execution blocked).
- **Security-Hardened `v4.1.1` Release:** Fail-closed SSE gateway, strict GGUF metadata sanitization, `trust_remote_code=False` CI AST gate, and cryptographically pinned bootstrap.

---

## Quick Links

| Project | Purpose | Link |
|---|---|---|
| **Darwin v7.1 OOD-454 Scorecard** | 454/454 per-task logs, 4-wave streaming, SHA-256 manifest & verifier | [`synchopate/darwin-ood454-scorecard`](https://github.com/synchopate/darwin-ood454-scorecard) |
| **Darwin v7.1 Presentation** | Bilingual interactive executive & technical overview (EN / IT) | [synchopate.github.io/darwin/](https://synchopate.github.io/darwin/) |
| **`llama-modchip`** | Apache 2.0 Zero-GPU MoE inference & Multi-Node Cluster runtime | [`synchopate/llama-modchip`](https://github.com/synchopate/llama-modchip) |
| **Research Hub** | Live Zero-GPU terminal capture, benchmarks & contact | [synchopate.github.io](https://synchopate.github.io/) |
