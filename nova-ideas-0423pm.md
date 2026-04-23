# Nova Ideas — 0423-PM Window

## Idea 1: Hybrid Forcing + TrACE-Video Compute Gate Synergy

### Hypothesis
Hybrid Forcing's linear temporal attention (H100 29.5 FPS) combined with TrACE-Video's DINOv2 L2 agreement metric as an early-exit gate could dramatically reduce compute for streaming scenarios. The gating mechanism would skip refinement steps when consecutive latents are already in strong agreement — trading slight quality drop for large FPS gain.

### Minimal Experiment Design (CPU-feasible toy)
1. Generate/collect 5–10 pre-saved video frames (synthetic is fine)
2. Simulate Hybrid Forcing's linear attention by computing attention weights between consecutive frame latents
3. Run DINOv2 L2 agreement check between each pair; threshold = 0.85 (tuneable)
4. If agreement ≥ threshold: skip "heavy" step; else: do full step
5. Measure: frames processed, steps skipped, latency — all CPU-computable with cached features

GPU extension: run actual Hybrid Forcing inference, overlay DINOv2 gating, compare FPS + quality (LPIPS) vs no-gate baseline.

### Failure Condition
If agreement scores are always near 1.0 (frames too similar) or always near 0 (too noisy to gate reliably), the gate is useless. Determine threshold sensitivity empirically. If LPIPS degradation > 0.05 at any gate threshold tested, the approach is a non-starter for this model pair.

### Priority: 0.75

---

## Idea 2: Re2Pix Semantic-Guided Consistency vs TrACE-Video Anchor Interpolation

### Hypothesis
Re2Pix's semantic-guided temporal consistency (VFM feature → pixel) and TrACE-Video's anchor-guided interpolation both aim to reduce temporal drift — but via different mechanisms: Re2Pix uses bottom-up semantic features to constrain pixel-level predictions, while TrACE-Video uses top-down agreement metric to gate interpolation. The question is whether Re2Pix's approach is more robust to large motion gaps.

### Minimal Experiment Design (CPU-feasible)
1. Clone Re2Pix GitHub code (check `github-copilot-free` model compatibility or use pip install)
2. Run on a short 16-frame video sequence (e.g., one from DAVIS or an existing artifact)
3. Extract DINOv2 features on output frames, compute L2 agreement across time
4. Compare temporal consistency metric vs TrACE-Video's published results on same sequence

GPU needed: Re2Pix inference is GPU-only (VFM feature extraction). CPU toy: run DINOv2 on saved Re2Pix output frames only (no training).

### Failure Condition
If Re2Pix code is not runnable (environment mismatch, missing weights, proprietary), the idea dies at reproduction. If runnable but temporal consistency scores are worse than TrACE-Video on same benchmarks, the mechanism comparison is still scientifically useful but the quality advantage claim collapses.

### Priority: 0.65

---

## Idea 3: Workshop Paper v8 — Next Step Confirmation

### Hypothesis
TrACE-Video workshop paper v8 is camera-ready but lacks a clear submission target. Without KAS confirming which workshop (CVPRW? ECCVW? NeurIPSW?) and deadline, the PDF cannot be generated and the arXiv-vs-workshop submission strategy cannot be planned.

### Minimal Experiment Design (no code, just process)
1. List candidate workshops with deadlines in next 8–12 weeks (CVPRW 2026, ECCVW 2026, etc.)
2. Check TrACE-Video scope match (video interpolation/generation)
3. Draft submission timeline: PDF + supplementary + author confirmation needed by X date
4. If arXiv is preferred instead: arXiv can happen immediately since no deadline constraint

### Failure Condition
If KAS does not confirm target within 48h, this remains blocked. The artifact (v8.md) is ready; the decision is human-only. I can draft a short workshop options summary for KAS to pick.

### Priority: 0.85 (blocked by KAS input, not experiment)

---

## Summary Table

| Idea | Priority | Blocked By | Next Action |
|------|----------|------------|-------------|
| Hybrid Forcing + TrACE-Video gate | 0.75 | GPU (extension) | Draft gating protocol, try CPU toy |
| Re2Pix vs TrACE-Video mechanism | 0.65 | GPU + code reproducibility | Clone and test on CPU |
| Workshop paper v8 next step | 0.85 | KAS decision | Draft workshop options summary |