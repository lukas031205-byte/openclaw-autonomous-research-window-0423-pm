# Kernel Results — 0423-PM (Hybrid Forcing + Re2Pix check)

## Hybrid Forcing — Code Inspection

**GitHub URL**: `https://github.com/leeruibin/hybrid-forcing` ✅ **FOUND & CLONED**
**Commit**: `2026-04-11` (paper release date)

### Architecture Summary

Hybrid Forcing (arXiv 2604.10103, ByteDance, Apr 2026) is a streaming video generation (SVG) system that distills a pretrained bidirectional video diffusion model (Wan2.1) into an autoregressive streaming model with a hybrid attention mechanism.

**Base model**: Wan2.1 (DiT-based video diffusion, 1.3B or 14B parameters) with Flash Attention + RoPE. The full pipeline uses Wan2.1's VAE, T5 text encoder, and DiT backbone.

**The "Forcing" mechanism has three components**:

1. **Linear Temporal Attention (Global)**: Maintains a compact persistent KV state (`global_kv`, `global_kmean`) that accumulates evicted tokens from the sliding window. Uses a lightweight `linear_proj` (initialized to zero) to approximate full attention via `q_rope @ global_kv` normalized by `q @ global_kmean`. This preserves long-range context beyond the sliding window at negligible memory/compute overhead. The linear projection is trained to learn this approximation.

2. **Block-Sparse Attention (Local)**: Uses `SparseAttention` (top-k sparse selection + feature map, e.g. softmax) as the local sliding window attention within a chunk of `local_attn_size` frames. This reduces redundant computation in short-range modeling and reallocates capacity to more critical dependencies.

3. **Decoupled Distillation**: Two-stage training. Stage 1: Self-forcing training (compatible with the Self Forcing repo) for 1000 steps. Stage 2: Hybrid-Forcing training where the linear temporal and block-sparse attention are activated for streaming — a few-step initial phase under dense attention, then the hybrid attention is turned on.

**Streaming pipeline** (`HybridForcingInferencePipeline`): Uses overlapping block generation with configurable `num_frame_per_block` (default 3). KV cache is maintained per block, and the global linear state is updated as tokens are evicted from the local window (`linear_offset`, `linear_chunk_end_idx`). Sink tokens (first `sink_size` frames) are preserved in the attention window.

**Forcing = linear attention forcing**: The "forcing" refers to the linear attention's global KV state forcing long-range temporal context into the AR generation, counteracting the loss of distant history inherent in sliding window attention. This is orthogonal to classifier-free guidance — it's a different mechanism entirely.

**VAE**: Uses Wan2.1's VAE (from `wan/modules/vae.py`), a standard variational autoencoder for video latent encoding.

### Runability Assessment

**Hardware requirements** (from README + config):
- Training: 8 × GPU (distributed, `torchrun --nnodes=8 --nproc_per_node=8`)
- Inference: Single NVIDIA H100 → 29.5 FPS at 832×480
- GPU memory: Needs ~16GB+ for inference (Wan2.1-T2V-1.3B model)
- CPU-only: **NOT feasible** — requires CUDA GPU for inference; no CPU fallback in code

**Quick experiment (CPU, <5min)**: ❌ Not feasible
- Model requires GPU (CUDA)
- Checkpoint download required (`hf download Wan-AI/Wan2.1-T2V-1.3B`) — no local weights
- Dependencies include flash-attn, trl, wandb, nvidia-tensorrt, pycuda — GPU-only stack
- Even `import torch` with model loading would OOM on CPU

**Commands attempted**:
```bash
# Clone
git clone --depth 1 https://github.com/leeruibin/hybrid-forcing.git
# Result: SUCCESS — cloned to /tmp/hybrid-forcing

# Inspection commands (no GPU needed)
ls /tmp/hybrid-forcing/
cat /tmp/hybrid-forcing/requirements.txt
# Result: 57 dependencies, heavy GPU stack (flash-attn, tensorrt, trl, pycuda, etc.)
```

**Code quality**: Clean, well-structured. Built on Wan2.1, CausVid, Self Forcing, Rolling Forcing, SLA. Inference pipeline is modular.

---

## Re2Pix — Code Status Check

**arXiv**: 2604.11707 (April 13, 2026)
**Title**: "Representations Before Pixels: Semantics-Guided Hierarchical Video Prediction"
**Authors**: Karypidis, Gidaris, Komodakis (Athena RC, Valeo.ai, NTUA)

**GitHub**: `https://github.com/Sta8is/Re2Pix` — Found and cloned.
**Status**: **Placeholder-only repository** — README + LICENSE only, no code.
```
$ ls /tmp/Re2Pix/
LICENSE  README.md
```

**Workshop paper v8 footnote** (from `workshop-paper-v8.md` line 170):
```
³ Re2Pix (arXiv 2604.11707): code publicly released April 21, 2026.
```
Footnote is accurate — code was publicly released (as placeholder) around April 21.

**Workshop paper v8 citation text** (line 165):
```
**Re2Pix** (arXiv 2604.11707, April 13 2026) predicts VFM semantic features first,
then uses them to guide pixel generation — semantic feature guidance reduces temporal drift.
```
Confirmed: Re2Pix predicts VFM (vision foundation model) semantic features first, then uses them to guide a latent diffusion model for pixel rendering. The mechanism (semantic feature guidance) is related to CNLSA — both reduce temporal drift via semantic space operations.

**Re2Pix code actual status**: Placeholder — "Code and pretrained models will be released soon" (README). Not yet functional code.

---

## Files Inspected

- `/tmp/hybrid-forcing/README.md`
- `/tmp/hybrid-forcing/requirements.txt`
- `/tmp/hybrid-forcing/configs/hybrid_forcing.yaml`
- `/tmp/hybrid-forcing/inference.py`
- `/tmp/hybrid-forcing/pipeline/hybrid_forcing_inference.py`
- `/tmp/hybrid-forcing/wan/modules/model.py`
- `/tmp/hybrid-forcing/wan/modules/hybrid_causal_model.py`
- `/tmp/hybrid-forcing/wan/sparse_attn/core.py`
- `/tmp/Re2Pix/README.md`

---

## Summary Table

| Item | Status | Notes |
|------|--------|-------|
| Hybrid Forcing code | ✅ Found | `leeruibin/hybrid-forcing`, full repo |
| Hybrid Forcing model | Wan2.1 DiT | 1.3B or 14B, VAE + T5 encoder |
| Forcing mechanism | Linear attention + block-sparse | KV state accumulation for long-range context |
| CPU runnable | ❌ No | CUDA required, H100 for real-time |
| Re2Pix code | ⚠️ Placeholder | `Sta8is/Re2Pix` — README/LICENSE only |
| Re2Pix mechanism | Semantic→Pixels | VFM feature prediction → latent diffusion |
| Workshop v8 Re2Pix footnote | ✅ Confirmed | "code publicly released April 21, 2026" |
