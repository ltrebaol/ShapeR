# ShapeR Applicability Analysis for DreamBall

**Analysis Date:** January 2026
**Analyzed Repository:** facebook/ShapeR
**Purpose:** Evaluate ShapeR for synthetic camera viewpoint generation from multi-camera sports footage

---

## Executive Summary

### Recommendation: CONDITIONAL NO-GO for direct adoption; SELECTIVE COMPONENTS worth adapting

ShapeR is an impressive 3D reconstruction system, but its architectural assumptions are fundamentally misaligned with DreamBall's sports visualization requirements. The system was designed for:
- **Static objects** (furniture, everyday items) not articulated humans
- **Object-centric reconstruction** with explicit bounding boxes, not full-scene capture
- **Offline processing** with multi-second latency, not real-time applications
- **Non-commercial research** under CC-BY-NC license

However, specific components offer valuable learning opportunities for building a custom sports pipeline.

---

## 1. Architecture Deep Dive

### 1.1 Core Flow Matching Transformer (`model/flow_matching/shaper_denoiser.py`)

**Architecture:**
- Dual-stream transformer with multi-modal conditioning (point cloud + images + text)
- Flow matching generates VAE latent codes via ODE solver (10-50 timesteps)
- Classifier-free guidance support for quality-diversity tradeoff

**Key Code Pattern (lines 390-442):**
```python
def infer_latents(self, batch, token_shape, num_steps=10, cfg_value=-1):
    # ODE solver integrates from t=0 to t=1
    T = torch.linspace(0, 1, num_steps)
    solver = ODESolver(velocity_model=WrappedModel(self, batch, ...))
    x_init = self.get_x0_from_input(batch, token_shape)
    sol = solver.sample(time_grid=T, x_init=x_init, method="midpoint")
    return sol
```

**DreamBall Relevance:**
- Flow matching is state-of-the-art for generative 3D, worth understanding
- The multi-modal conditioning pattern (point cloud + images + text) could inspire athlete reconstruction
- However, the generative nature (predicting shape from sparse inputs) differs from your goal (novel view synthesis from dense captures)

### 1.2 3D VAE for Mesh Generation (`model/vae3d/autoencoder.py`)

**Architecture:**
- Perceiver-style encoder compresses point clouds to latent tokens via cross-attention
- Decoder queries latent codes at 3D positions to get occupancy/UDF values
- Marching cubes mesh extraction at octree depth 8 (256x256x256 resolution)

**Key Design (lines 256-344):**
```python
class MichelangeloLikeAutoencoder(AutoEncoder):
    # Encoder: SharpCoarseCrossAttentionEncoder
    # Uses Farthest Point Sampling (FPS) for variable token counts
    # Supports token scales: [64, 128, 256, 512, 1024, 2048, 4096]

    # Decoder: PerceiverCrossAttentionDecoder
    # Queries at 3D grid positions -> occupancy/UDF field
```

**DreamBall Relevance:**
- **CRITICAL LIMITATION:** VAE outputs untextured meshes (occupancy/UDF only)
- No color/texture information preserved - athletes would be gray blobs
- Mesh extraction takes ~2-5 seconds per object (marching cubes bottleneck)

### 1.3 Point Cloud Encoder (`model/pointcloud_encoder.py`)

**Architecture:**
- ResNet3D with sparse convolutions via TorchSparse
- Stem: 7x7 kernel sparse conv + residual blocks
- Progressive downsampling with stride-2 convolutions
- Fourier encoding (10 bands) for coordinate augmentation

**Key Pattern (lines 226-293):**
```python
class PointCloudEncoder(nn.Module):
    # Converts SparseTensor -> context features
    # Handles variable-size point clouds efficiently
    # Output: [B, maxlen, d_model] with padding mask
```

**DreamBall Relevance:**
- Sparse convolution approach is efficient for irregular point clouds
- Could be adapted for MediaPipe skeleton-derived 3D points
- The voxelization strategy (discretize to bins) may lose fine athlete details

### 1.4 DINO + Ray Feature Extractor (`model/dino_and_ray_feature_extractor.py`)

**Architecture:**
- DINOv2 backbone (ViT-S14 or ViT-L14) for visual features
- Plucker ray coordinates injected post-extraction (6D ray parameterization)
- Optional mask injection for object segmentation hints
- Outputs: feature grid that gets flattened to tokens

**Key Innovation (lines 257-343):**
```python
def forward(self, imgs, camera_to_world, camera_intrinsics, masks, boxes):
    # Extract DINO features with ImageNet normalization
    plucker = get_image_ray_plucker(camera_to_world, camera_intrinsics, H, W)
    dino_out = self._dino.forward_features(dino_input)
    # Concatenate DINO features with Plucker ray encodings
    dino_feats = torch.cat([dino_feats, plucker_feats], dim=-1)
```

**DreamBall Relevance:**
- **VALUABLE:** Plucker ray encoding for camera pose awareness
- DINOv2 features are general-purpose and could work for athletes
- The ray parameterization could be adapted for your multi-GoPro setup

### 1.5 Dataset and View Selection (`dataset/image_processor.py`)

**View Selection Strategies:**
1. **cluster:** K-means clustering on camera positions, pick best from each cluster
2. **last_n:** Select most recent N frames
3. **view_angle:** Hemisphere partitioning for view diversity

**Input Requirements (from `dataset/shaper_dataset.py`):**
- Preprocessed pickle files from Aria MPS pipeline
- Point clouds: Semi-dense SLAM points with uncertainty metrics
- Images: Fisheye rectified, 448x448 after crop/resize
- Camera params: Extrinsics (4x4) and intrinsics (fisheye624 model)

**DreamBall Relevance:**
- View selection strategies could be adapted for multi-GoPro temporal sampling
- **PROBLEM:** Assumes object-centric data with known bounding boxes
- Fisheye rectification logic may be useful for wide-angle GoPro footage

---

## 2. Applicability Assessment

### 2.1 Could ShapeR Replace/Augment MediaPipe + OpenCV Pipeline?

**Short Answer: No, fundamentally different approaches**

| Aspect | Your Pipeline | ShapeR |
|--------|---------------|--------|
| **Goal** | Novel view synthesis | Shape reconstruction |
| **Input** | Dense video frames | Sparse SLAM points + images |
| **Subject** | Articulated humans | Rigid objects |
| **Output** | Rendered viewpoints | Untextured mesh |
| **Latency** | Near-real-time target | 5-30 seconds |
| **Training Data** | N/A (geometry-based) | Objaverse + proprietary |

**Why ShapeR Can't Replace Your Pipeline:**
1. ShapeR reconstructs untextured shapes, not textured views
2. No temporal modeling - each frame is independent
3. Trained on static objects, not humans or articulated bodies
4. Generative model adds uncertainty inappropriate for accurate sports replay

### 2.2 Multi-View Conditioning Comparison

**ShapeR's Approach:**
- 4-16 views at 448x448 resolution (via DINOv2)
- K-means view selection for diversity
- Plucker ray coordinates encode camera geometry
- Cross-attention fuses multi-view features

**Your Planned Approach (MediaPipe + OpenCV):**
- Dense video streams from multiple GoPros
- Triangulated 3D skeleton from 2D pose detections
- OpenCV 3D reconstruction for scene geometry
- Unreal Engine for rendering

**Key Differences:**
- ShapeR uses learned features; you use explicit geometric reconstruction
- ShapeR's conditioning is view-count-limited (scales poorly beyond 16)
- Your approach preserves textures; ShapeR discards them

### 2.3 Inference Latency Analysis

**ShapeR Latency Breakdown (from `infer_shape.py`):**

| Stage | Speed Config | Balance Config | Quality Config |
|-------|--------------|----------------|----------------|
| Views | 4 | 16 | 16 |
| Denoising Steps | 10 | 25 | 50 |
| Token Multiplier | 2 | 4 | 4 |
| **Estimated Total** | ~5-8s | ~15-20s | ~25-35s |

**Latency Components:**
1. DINO feature extraction: ~0.5s (with compilation)
2. Point cloud encoding: ~0.2s
3. Flow matching ODE solve: ~3-15s (scales with steps)
4. VAE decoding + mesh extraction: ~2-5s (marching cubes)

**DreamBall Implications:**
- **NOT suitable for near-real-time** (even "speed" config is 5+ seconds)
- Latency is per-object; multiple athletes = multiplicative slowdown
- No optimization path to sub-second inference

### 2.4 GoPro Footage Implications (280x280 Inference Resolution)

**ShapeR's Image Processing:**
- Input images are cropped around object bounding box
- Resized to 448x448 for DINO (14x14 patches = 32x32 grid = 1024 tokens)
- Paper mentions 280x280 evaluation resolution for some experiments

**GoPro Considerations:**
- GoPro footage is 4K/1080p with significant lens distortion
- ShapeR's fisheye rectification (`preprocessing/helper.py`) could be adapted
- However, you'd need:
  1. Athlete bounding box detection (adds latency)
  2. Per-athlete cropping and processing
  3. Handling of overlapping athletes (ShapeR assumes single object per crop)

---

## 3. Integration Opportunities

### 3.1 Object-Centric Reconstruction for Athletes

**Can ShapeR's approach be adapted for humans?**

**Challenges:**
1. **Articulation:** ShapeR's VAE assumes rigid geometry. Human bodies have ~24 major joints with complex kinematics.
2. **Clothing dynamics:** Loose jerseys, shorts create complex deformable geometry
3. **Training data:** No human body data in Objaverse training set
4. **Skeleton inconsistency:** ShapeR expects consistent object-centric frame, humans change shape

**Potential Adaptation Path:**
- Use SMPL/SMPL-X body model as prior instead of ShapeR's unconditional prior
- Replace generic DINOv2 features with human-specific features (e.g., HMR2.0)
- Add temporal consistency loss for video sequences

**Verdict:** Major architectural changes required; not a simple adaptation

### 3.2 Sparse SLAM Points for Rapid Athlete Motion

**ShapeR's SLAM Integration:**
- Semi-dense points from visual-inertial SLAM
- Quality metrics: `inv_dist_std`, `dist_std` for uncertainty filtering
- Normalized to [-0.9, 0.9] coordinate frame

**Sports Scenario Problems:**
1. **SLAM failure:** Fast camera or subject motion breaks tracking
2. **Dynamic subjects:** SLAM assumes static scene; moving athletes violate this
3. **Multi-person:** ShapeR processes one object at a time
4. **Occlusion:** SLAM points may be sparse or missing for occluded athletes

**Verdict:** ShapeR's SLAM approach is unsuitable for sports; consider structure-from-motion with athlete-aware priors instead

### 3.3 Implicit Segmentation for Player Occlusions

**How ShapeR Handles Segmentation:**
- No explicit 2D segmentation required
- 3D point tokens implicitly learn object boundaries
- Point projection masks guide attention (`masks_ingest`)

**Team Sports Occlusion Challenges:**
1. **Multi-person scenes:** ShapeR assumes single object per reconstruction
2. **Overlapping bounding boxes:** No mechanism for disambiguation
3. **Depth ordering:** ShapeR doesn't model occlusion relationships

**Verdict:** ShapeR's implicit segmentation only works for isolated objects; team sports require explicit instance segmentation (e.g., SAM2, Mask2Former)

---

## 4. Technical Gaps for Sports Applications

### 4.1 Articulated Human Body Modifications

**Required Changes to Support Humans:**

1. **VAE Architecture:**
   - Current: Uniform occupancy field decoder
   - Needed: Part-aware decoder with skeletal priors
   - Complexity: Major rewrite of `model/vae3d/autoencoder.py`

2. **Training Data:**
   - Current: Objaverse (synthetic objects)
   - Needed: BEDLAM, Human3.6M, or custom athletic captures
   - Complexity: Full retraining (~1000 GPU-hours)

3. **Conditioning:**
   - Current: Generic point cloud + images
   - Needed: Skeleton pose + temporal context
   - Complexity: New encoder branch required

**Estimated Effort:** 6-12 months research project

### 4.2 Textured Athlete Models

**Current ShapeR Output:**
- Untextured mesh (vertices + faces only)
- UDF-based extraction produces smooth but colorless geometry

**Required for Sports Visualization:**
- Per-vertex color or UV-mapped textures
- Jersey numbers, team colors, skin tones
- Consistent texture across frames

**Potential Approaches:**
1. **Post-hoc texturing:** Project source images onto mesh
2. **Learned texture decoder:** Add texture branch to VAE
3. **Neural radiance fields:** Replace mesh output with NeRF representation

**Verdict:** ShapeR's mesh-only output is incompatible with textured rendering; would need fundamental output format change

### 4.3 Temporal Coherence (Video Frames)

**ShapeR's Current Approach:**
- Each frame processed independently
- No temporal consistency loss
- View selection can pick frames from any time

**Sports Video Requirements:**
- Frame-to-frame mesh correspondence
- Smooth motion interpolation
- Temporally consistent textures

**Required Additions:**
1. Temporal attention across frame latents
2. Correspondence loss between adjacent reconstructions
3. Video-aware view sampling strategy

**Verdict:** ShapeR has no temporal modeling; this is a fundamental research gap

---

## 5. Licensing Review

### License: CC-BY-NC 4.0

**Key Restrictions:**
- **NonCommercial:** Cannot use for "commercial advantage or monetary compensation"
- **Attribution:** Must credit Meta/Facebook Research
- **ShareAlike:** Derived works must use compatible license

**Implications for DreamBall (Commercial Sports Product):**

| Use Case | Permitted? |
|----------|------------|
| Research/prototyping | Yes |
| Internal evaluation | Yes |
| Commercial product | **NO** |
| Paid API service | **NO** |
| Freemium model | **Ambiguous** |

**Recommendation:**
- ShapeR code/weights cannot be used in DreamBall's commercial product
- You can learn from the architecture and implement from scratch
- Contact Meta Legal for potential commercial licensing (unlikely for research project)

### Third-Party Components

From `NOTICE` file (referenced in README):
- DORA-VAE components under Apache 2.0 (permissive)
- DINOv2 under Apache 2.0 (permissive)
- TorchSparse under MIT (permissive)

**Only the ShapeR-specific code is CC-BY-NC**

---

## 6. Specific Code Sections Worth Adapting vs. Building Fresh

### Worth Studying/Adapting (Build Inspired-By Version):

| Component | Location | Value | Build From Scratch? |
|-----------|----------|-------|-------------------|
| Plucker ray encoding | `preprocessing/ray_utils.py` | Camera geometry | Implement directly |
| View selection strategies | `dataset/image_processor.py` | Multi-camera sampling | Adapt algorithm |
| Sparse 3D convolutions | `model/pointcloud_encoder.py` | Efficient point processing | Use TorchSparse directly |
| Fisheye rectification | `preprocessing/helper.py` | GoPro distortion | Adapt for your cameras |

### Not Worth Adapting (Build Fresh):

| Component | Reason |
|-----------|--------|
| Flow matching denoiser | Generative approach wrong for novel view synthesis |
| 3D VAE mesh decoder | No texture support, wrong output format |
| SLAM preprocessing | Assumes static scenes |
| Training pipeline | Not included, would need full reimplementation |

---

## 7. Recommended Next Experiments (If Proceeding)

### Experiment 1: Plucker Ray Integration (Low Risk)
**Goal:** Test if Plucker ray encoding improves your existing pipeline
**Approach:** Implement `get_image_ray_plucker()` for your GoPro array
**Time:** 1-2 days
**Expected Outcome:** Better camera-aware feature extraction

### Experiment 2: DINOv2 for Athlete Features (Low Risk)
**Goal:** Evaluate DINOv2 vs. your current feature extractor
**Approach:** Replace feature extraction with ShapeR's `DinoAndRayFeatureExtractor`
**Time:** 2-3 days
**Expected Outcome:** Richer visual features, but may not improve pose estimation

### Experiment 3: Single-Athlete Reconstruction (Medium Risk)
**Goal:** Test ShapeR on isolated athlete captures
**Approach:** Create object-centric athlete pickle files, run inference
**Time:** 1-2 weeks (data prep + evaluation)
**Expected Outcome:** Likely poor results (untrained domain) but informative

### NOT Recommended:
- Attempting to fine-tune ShapeR on athletes (no training code, massive compute)
- Using ShapeR in production (license + latency)
- Multi-person reconstruction (architectural limitation)

---

## 8. Alternative Approaches to Investigate

Given ShapeR's limitations, consider these alternatives for DreamBall:

### For Novel View Synthesis:
1. **4D Gaussian Splatting** - Real-time, handles dynamic scenes
2. **NeRF variants** (K-Planes, HexPlane) - Better temporal modeling
3. **IBRNet** - Image-based rendering with generalizable features

### For Human Reconstruction:
1. **SMPL-X + multi-view fitting** - Strong body prior, textured output
2. **HuMoR** - Human motion reconstruction from video
3. **PHORHUM** - Photorealistic human reconstruction

### For Sports-Specific:
1. **Sports Field Localization** - Homography-based view synthesis
2. **Player tracking + 2D sprite compositing** - Lower quality, much faster
3. **Custom multi-view stereo** - Traditional but reliable

---

## Conclusion

ShapeR represents impressive research in 3D reconstruction, but it's fundamentally misaligned with DreamBall's requirements:

1. **Wrong output format:** Meshes vs. rendered views
2. **Wrong subject type:** Static objects vs. articulated athletes
3. **Wrong latency profile:** Seconds vs. sub-second
4. **Wrong license:** Non-commercial vs. commercial product

**Final Recommendation:** Use ShapeR as a learning resource for multi-view 3D understanding, but build DreamBall's core technology using approaches designed for dynamic human reconstruction and novel view synthesis. The Plucker ray encoding and view selection strategies are the most portable concepts worth implementing from scratch.

---

*Analysis performed by examining ShapeR v1.0 codebase (commit cb057f8)*
