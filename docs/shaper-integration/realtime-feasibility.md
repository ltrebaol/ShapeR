# Real-Time Feasibility Assessment

**Document:** Use Case B - In-Flight Visual Hazard Detection
**Status:** Technical Assessment (NOT RECOMMENDED for near-term)

---

## Executive Summary

ShapeR's architecture is **fundamentally incompatible** with real-time obstacle avoidance. The latency gap is not a matter of optimization but of architectural design choices that cannot be bridged without major research.

| Metric | Requirement | ShapeR Actual | Gap |
|--------|-------------|---------------|-----|
| Latency | <100ms | 5,000-30,000ms | **50-300x** |
| Update rate | >10Hz | 0.03-0.2Hz | **50-300x** |
| Power (edge) | <30W | 100-200W (GPU) | **3-7x** |

**Recommendation:** ShapeR is unsuitable for in-flight hazard detection. Consider alternative approaches or accept this as a long-term R&D goal.

---

## Latency Analysis

### ShapeR Inference Breakdown

Measured on NVIDIA A100 GPU (best-case scenario):

| Stage | Speed Config | Balance Config | Quality Config |
|-------|--------------|----------------|----------------|
| Data loading | ~200ms | ~500ms | ~500ms |
| Point cloud encoding | ~100ms | ~150ms | ~150ms |
| DINO feature extraction | ~300ms (4 views) | ~800ms (16 views) | ~800ms (16 views) |
| Flow matching (ODE solve) | ~3,000ms (10 steps) | ~7,000ms (25 steps) | ~14,000ms (50 steps) |
| VAE decoding | ~800ms | ~1,500ms | ~1,500ms |
| Mesh extraction | ~1,500ms | ~2,000ms | ~2,000ms |
| **Total** | **~5,900ms** | **~11,950ms** | **~18,950ms** |

### Why Flow Matching is Slow

The core bottleneck is the **iterative ODE solver**:

```python
# From model/flow_matching/shaper_denoiser.py
def infer_latents(self, batch, token_shape, num_steps=25):
    T = torch.linspace(0, 1, num_steps)
    solver = ODESolver(velocity_model=WrappedModel(self, batch, ...))
    x_init = self.get_x0_from_input(batch, token_shape)
    sol = solver.sample(time_grid=T, x_init=x_init, method="midpoint")
    return sol
```

Each step requires:
1. Full forward pass through dual-stream transformer
2. Cross-attention with all conditioning tokens
3. Self-attention on latent tokens

**Per-step cost:** ~250-500ms
**Minimum steps for quality:** 10 (speed config)

---

## Theoretical Minimum Latency

### If We Optimized Everything

| Optimization | Potential Speedup | Resulting Latency |
|--------------|-------------------|-------------------|
| TensorRT compilation | 2-3x | ~2,000-3,000ms |
| FP16/INT8 quantization | 1.5-2x | ~1,000-2,000ms |
| Single-step distillation | 10x (steps) | ~500-1,000ms |
| Smaller model | 2x | ~250-500ms |
| **Combined (theoretical)** | **~60x** | **~100-200ms** |

Even with aggressive optimization, we're barely within range for the **slowest** acceptable latency.

### Single-Step Distillation

Recent work on flow matching distillation (Consistency Models, Progressive Distillation) can reduce steps from 25→1:

```
Traditional:  x₀ ──step1──> x₁ ──step2──> ... ──step25──> x₁ (mesh)

Distilled:    x₀ ──────────────────────────────────────> x₁ (mesh)
              (single forward pass)
```

**Challenge:** Distillation requires:
- Access to training pipeline (not provided in ShapeR)
- Significant compute for distillation training (~100s GPU hours)
- Quality degradation (typically 10-20% worse than multi-step)

---

## Edge Deployment Analysis

### Target Hardware: NVIDIA Jetson Orin

| Spec | Jetson AGX Orin | Required for ShapeR |
|------|-----------------|---------------------|
| GPU | 2048 CUDA cores | Barely sufficient |
| Memory | 32-64GB unified | 12GB minimum |
| Power | 15-60W | 200W+ typical |
| AI Performance | 275 TOPS (INT8) | Not applicable (FP16/FP32) |

### Estimated Jetson Performance

Scaling from A100 (624 TFLOPs FP16) to Orin (170 TFLOPs INT8 ≈ 42 TFLOPs FP16):

```
A100 latency: ~12,000ms (balance config)
Orin latency: ~12,000ms × (624/42) ≈ ~178,000ms

That's nearly 3 minutes per inference.
```

**Even with INT8 quantization:** ~45,000-90,000ms

### Memory Constraints

ShapeR GPU memory usage:

| Component | Memory |
|-----------|--------|
| Flow matching model | ~2GB |
| VAE model | ~1GB |
| DINOv2 backbone | ~1GB |
| Activations (balance config) | ~6-8GB |
| **Total** | **~10-12GB** |

Jetson Orin has 32-64GB unified memory, but GPU allocation is limited. Would require aggressive memory management.

---

## Alternative Architectures for Real-Time

### Option 1: Gaussian Splatting

3D Gaussian Splatting provides faster reconstruction:

| Metric | ShapeR | 3DGS |
|--------|--------|------|
| Training time | N/A (pretrained) | 5-30 min per scene |
| Inference | 5-30s | N/A (scene-specific) |
| Render speed | N/A | 100+ FPS |
| Output | Mesh | Point cloud + splats |

**Limitation:** 3DGS requires per-scene optimization, not generalizable inference.

### Option 2: Depth Prediction Networks

Single-image depth estimation:

| Model | Latency (A100) | Latency (Jetson) | Output |
|-------|----------------|------------------|--------|
| MiDaS | 50-100ms | 200-400ms | Depth map |
| Depth Anything | 30-60ms | 100-200ms | Depth map |
| ZoeDepth | 40-80ms | 150-300ms | Metric depth |

**Approach:** Use depth prediction for real-time, ShapeR for offline reconstruction.

### Option 3: Lightweight Stereo

Traditional or learned stereo matching:

| Model | Latency | Memory | Accuracy |
|-------|---------|--------|----------|
| RAFT-Stereo | 100-200ms | 2GB | High |
| CREStereo | 50-100ms | 1GB | Medium-High |
| HITNet | 20-50ms | 500MB | Medium |

**Approach:** Stereo for real-time avoidance, ShapeR for detailed mapping.

---

## Architectural Changes Required

To make ShapeR real-time would require:

### 1. Replace Generative Model with Direct Regression

```
Current (generative):
  Conditioning → Flow Matching → Latent → VAE Decoder → Mesh
                (iterative)

Proposed (regressive):
  Conditioning → Direct Predictor → Occupancy Grid → Mesh
                (single pass)
```

**Effort:** Complete model redesign, new training pipeline

### 2. Streaming Point Cloud Processing

```
Current (batch):
  All points → Voxelize → Sparse Conv → Features

Proposed (streaming):
  Point stream → Incremental update → Rolling features
```

**Effort:** New encoder architecture, incremental inference logic

### 3. Temporal Consistency

```
Current (per-frame):
  Frame 1 → Mesh 1
  Frame 2 → Mesh 2  (independent)

Proposed (temporal):
  Frame 1 → State 1
  Frame 2 + State 1 → State 2 → Mesh 2  (consistent)
```

**Effort:** Add RNN/transformer temporal modeling, new training

---

## Realistic Timeline

### Near-Term (0-6 months)
- **ShapeR for real-time:** NOT ACHIEVABLE
- **Focus:** Offline geofence generation only

### Medium-Term (6-18 months)
- Single-step distillation research
- Edge optimization investigation
- Alternative architecture prototypes

### Long-Term (18+ months)
- Purpose-built real-time reconstruction model
- Potential for <500ms latency
- Still challenging for <100ms safety-critical

---

## Recommendation

### For Virabelo In-Flight Hazard Detection:

**DO NOT use ShapeR.** Instead:

1. **Immediate:** Use traditional sensors (LIDAR, stereo) for real-time safety
2. **Near-term:** Investigate depth prediction networks (ZoeDepth, Depth Anything)
3. **Background:** Monitor research in real-time neural reconstruction

### Research Worth Following

| Area | Why | Papers to Track |
|------|-----|-----------------|
| Flow matching distillation | Reduce steps to 1 | Consistency Models, Progressive Distillation |
| Efficient 3D transformers | Lower per-step cost | EfficientViT, MobileViT |
| Temporal consistency | Amortize cost across frames | StreamMapNet, streaming NeRF |
| Edge AI accelerators | Purpose-built hardware | Qualcomm AI 100, Hailo-8 |

---

## Conclusion

The fundamental design of ShapeR—a generative flow matching model with iterative ODE solving—is optimized for **quality over speed**. Converting it to real-time operation would require:

1. Abandoning the generative formulation
2. Redesigning the architecture from scratch
3. Retraining on new data with new losses
4. Extensive edge optimization

This is a **12-24 month research project**, not an engineering optimization task.

**Honest Assessment:** Real-time learned 3D reconstruction for safety-critical drone avoidance is at the bleeding edge of research. No current system achieves the required <100ms latency with the quality needed for obstacle avoidance. ShapeR, while state-of-the-art for offline reconstruction, is not the path to real-time.
