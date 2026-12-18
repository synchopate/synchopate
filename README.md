# Synchopate — Independent AI Systems Research

We build continual post-deployment learning systems and CPU/hybrid inference software that run 26B–284B frontier models on commodity RAM without GPUs — backed by open-source code and SHA-256 verifiable execution logs.

- **Web & Benchmarks:** [synchopate.github.io](https://synchopate.github.io/) · **Darwin Deck (EN / IT):** [synchopate.github.io/darwin/](https://synchopate.github.io/darwin/) · **Contact:** `synchopate@gmail.com`

---

## Products & R&D Capabilities

| System | Scope & Verified Public Evidence | Availability |
|---|---|---|
| **`Synchopate Darwin`** | Continual post-deployment skill acquisition on 100% frozen base weights using `0.041%` (`21.68 MB` BF16) additive capacity. Public OOD-454 scorecard: [`darwin-ood454-scorecard`](https://github.com/synchopate/darwin-ood454-scorecard) | Proprietary core · Public SHA-256 scorecard |
| **Post-Training & Domain Alignment** | Reasoning discipline, truncation suppression, and controlled policy calibration without destructive full retraining — demonstrated on [`Inkling-2-Mini Monza-RS v3`](https://huggingface.co/Synchopate/Inkling-2-Mini-Monza-RS-v3-GGUF) (`93.0%` vs `78.0%` on 4K budget). | Proprietary R&D (available under NDA) |
| **Ultra-Low-Bit MoE Compression** | Sensitivity-guided mixed-precision quantization fitting 26B–284B models into 16 / 32 / 64 GB RAM tiers ([CPU Fleet Benchmarks](https://synchopate.github.io/#benchmarks)). | Proprietary R&D (available under NDA) |
| **`llama-modchip` Runtime** | Apache 2.0 CPU/hybrid engine (`v4.1.1` security release, `v4.1.0` portable binaries, `./modchip cluster` on `main`): [`synchopate/llama-modchip`](https://github.com/synchopate/llama-modchip) | Open Source (Apache 2.0) |

---

## Proof 1: Synchopate Darwin v7.1 (OOD-454)

**Scorecard & Zero-Dependency Verifier:** [`synchopate/darwin-ood454-scorecard`](https://github.com/synchopate/darwin-ood454-scorecard) (`python3 verify_scorecard.py`)

Evaluated on **OOD-454** binary reverse engineering (Chandelkar 2026, [arXiv:2612.12500](https://arxiv.org/abs/2612.12500), [`HACKE-RC/rosetta`](https://github.com/HACKE-RC/rosetta)) under matched quantized GGUF 2-turn blind CEGAR (`16,384` ctx/slot, greedy `T=0`, zero ground-truth C code):

| Model (Quantized GGUF) | Trainable Params & Scope | General-36 | OOD-454 Pass 1 | OOD-454 Retrial | Unique Programs (`219`) |
|---|---|---:|---:|---:|---:|
| **Monza Base** (Frozen) | `0` delta params (`26.4B` / `26.07B` GGUF) | `36/36` | `384/454` (84.58%) | `425/454` (93.61%) | `192/219` (87.67%) |
| **Rosetta** (`rosetta-baseline-q5km`) | Rank-32 LoRA (`371.1M` / `1.41%` · 5,908 tasks + teacher) | `36/36` | **`397/454` (87.44%)** | `429/454` (94.49%) | `196/219` (89.50%) |
| **Synchopate Darwin v7.1** | **100% frozen base + `10.84M` (`0.041%` / `21.68 MB` BF16)** · 952 clean tasks, zero teacher | **`36/36`** | `383/454` (84.36%) | **`434/454` (95.59%)** | **`200/219` (91.32%)** |

- **Statistical parity & stability:** `434/454` vs Rosetta `429/454` (`-20%` errors, McNemar `p = 0.3593`; `p = 0.0784` vs Base) at **`34.2x` fewer trainable parameters** than Rosetta LoRA (`~2,434x` vs full-weight RL), with `100%` (`60/60`) `crash_parity`, `96.11%` (`173/180`) `arm64_cross_isa`, and `0` Turn-0 regressions. Rosetta leads single-shot Pass 1 (`397` vs `383`, `p = 0.0980`) and reports `95.59%` unquantized at 3-turn repair.
- **4-Wave Disjoint Streaming (`W1 → W4`):** Zero cross-wave overlap (max Jaccard `0.2239`). Darwin won **3-for-3** on unseen post-consolidation waves (`324/340` vs `319/340`, `p = 0.3323`; `+1` vs static v7.1 `p = 1.0000`; on Wave 4 Base scored `103` vs Darwin `101`), lifting Pass 1 to `390/454` with `36/36` General Knowledge across all 4 checkpoints.

---

## Proof 2: `llama-modchip` (`v4.1.1` + Multi-Node Cluster on `main`)

**Repository:** [`synchopate/llama-modchip`](https://github.com/synchopate/llama-modchip) · **Release:** [`v4.1.1`](https://github.com/synchopate/llama-modchip/releases/tag/v4.1.1) · **Cluster Guide:** [`docs/MULTI_NODE_CLUSTER.md`](https://github.com/synchopate/llama-modchip/blob/main/docs/MULTI_NODE_CLUSTER.md)

- **Hardened `v4.1.1` Runtime (`v4.1.0` portable binaries):** Fail-closed SSE gateway auth, sanitized GGUF launchers, `trust_remote_code=False` AST gate, and pinned `install.sh` commit bootstrap.
- **`Qwen4-35B-A3B` & `GLM-5.3-Flash 194B` on Zen 5 (0 GPU, `Swap=0`):** `Qwen4 Q8-Smart + MXFP4` (`85.33%` MMLU, `6.0275` PPL) reaches `25.95 wTG / 33.77 coding t/s` (`MaxQ-16GB + SF1Bit + SealKV` up to `46.74 t/s`); `GLM-5.3-Flash 194B` (`70.38 GiB`) reaches `9.41 wTG / 11.43 coding t/s` (`12.09` with opt-in `MODCHIP_SLIM_TRUNK=1`).
- **`Qwen3.8`, `DeepSeek-V4 284B`, `Nemotron` & `Unlimited-SVG`:** `Qwen3.8 176.5B` runs at `15.64 agg / 22.00 W1 t/s` in cold 60 GiB cgroup (`pgsteal=0`); [`Monza-RS v3`](https://huggingface.co/Synchopate/Inkling-2-Mini-Monza-RS-v3-GGUF) (`14.34 GiB`, Apache 2.0) hits `227.43 pp512 / 13.87 tg128` (`-t 8 -lm none`); opt-in security [`Nemotron-3.5-Super-VL-120B`](https://huggingface.co/Synchopate/NVIDIA-Nemotron-3.5-Super-VL-120B-A12B-MaxQ-64GB-Abliterated-GGUF) (`54.27 GiB`, `100%` std `ggml`) hits `9.8–13.4` tg (`14.7` peak); [`Unlimited-SVG 3.34B`](https://huggingface.co/Synchopate/Unlimited-SVG-GGUF) hits `85–100 t/s` CPU (`2.99 GiB` w/ mmproj).
- **Multi-Node Cluster (`./modchip cluster` on `main`):** Pools RAM over 1 Gbps LAN or SSH tunnels (`-sm layer` w/ coordinator pinning, `-sm tensor` w/ negotiated AllReduce, mutual HMAC-SHA256 auth, remote `GGML_OP_CUSTOM` blocked).
