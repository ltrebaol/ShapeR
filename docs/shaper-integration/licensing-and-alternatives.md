# Licensing Analysis and Alternatives

**Document:** Legal Considerations and Alternative Technologies
**Purpose:** Evaluate commercial viability and technology options

---

## ShapeR License: CC-BY-NC 4.0

### License Terms Summary

From `/LICENSE`:

```
Creative Commons Attribution-NonCommercial 4.0 International

You are free to:
- Share: copy and redistribute the material
- Adapt: remix, transform, and build upon the material

Under the following terms:
- Attribution: Give appropriate credit
- NonCommercial: Not for commercial advantage or monetary compensation
```

### Key Restrictions

| Activity | Permitted? | Notes |
|----------|------------|-------|
| Research/evaluation | Yes | Internal testing allowed |
| Academic publication | Yes | With attribution |
| Open source project | Yes | If also non-commercial |
| Internal tools (no revenue) | Ambiguous | Consult legal |
| Commercial product | **NO** | Virabelo is commercial |
| SaaS/API service | **NO** | Monetized service |
| Consulting using ShapeR | **NO** | Commercial advantage |

### Implications for Virabelo

**Virabelo is a commercial BVLOS drone operations platform.** Using ShapeR code or weights in Virabelo would violate CC-BY-NC.

**Prohibited:**
- Deploying ShapeR inference in Virabelo production
- Shipping ShapeR weights with Virabelo
- Offering ShapeR-based geofence generation as a service

**Permitted:**
- Internal evaluation and research
- Learning from architecture for clean-room implementation
- Publishing analysis (like this document)

---

## Third-Party Components

ShapeR incorporates components with separate licenses (from `NOTICE`):

| Component | License | Commercial OK? | Notes |
|-----------|---------|----------------|-------|
| **DINOv2** | Apache 2.0 | Yes | Meta's visual backbone |
| **TorchSparse** | MIT | Yes | Sparse convolution library |
| **DORA-VAE concepts** | Apache 2.0 | Yes | VAE architecture inspiration |
| **FLUX concepts** | Apache 2.0 | Yes | Dual-stream transformer |
| **Trimesh** | MIT | Yes | Mesh processing |
| **PyTorch** | BSD | Yes | Deep learning framework |

**Key insight:** The underlying technologies are permissively licensed. Only ShapeR's specific implementation and trained weights are CC-BY-NC.

---

## Options for Commercial Use

### Option 1: Meta License Negotiation

Contact Meta Reality Labs for commercial licensing.

| Pros | Cons |
|------|------|
| Use official code/weights | Uncertain outcome |
| Support from Meta | Potentially expensive |
| Clear legal standing | Long negotiation process |

**Likelihood of success:** Low-Medium. Meta may not offer commercial licenses for research projects.

**Contact:** reality-labs-research@meta.com (or through legal channels)

### Option 2: Clean-Room Reimplementation

Build equivalent functionality without using ShapeR code.

| Pros | Cons |
|------|------|
| Full commercial rights | Significant engineering effort |
| Can optimize for drones | Need to retrain from scratch |
| No license constraints | Risk of inferior quality |

**Approach:**
1. Study ShapeR paper and architecture (permitted)
2. Implement from scratch using permissively-licensed components
3. Train on your own data

**Effort:** 3-6 months engineering, $50-100K compute

### Option 3: Alternative Technologies

Use different approaches with permissive licenses.

See detailed analysis below.

### Option 4: Research Partnership

Partner with academic institution for non-commercial development.

| Pros | Cons |
|------|------|
| Access to research resources | Slower development |
| Publication opportunities | IP complications |
| Lower cost | Limited commercial path |

**Potential partners:** University drone/robotics labs, Meta AI residency

---

## Alternative Technologies

### 3D Gaussian Splatting

**What:** Represent scenes as 3D Gaussians, render via splatting.

| Factor | Assessment |
|--------|------------|
| **License** | MIT (most implementations) |
| **Latency** | Minutes (training), real-time (rendering) |
| **Output** | Point cloud + attributes, not mesh |
| **Drone suitability** | Medium - per-scene optimization |

**Relevant implementations:**
- `graphdeco-inria/gaussian-splatting` (MIT)
- `nerfstudio-project/gsplat` (Apache 2.0)

**Limitations:** Requires per-scene optimization, not generalizable inference.

### Neural Radiance Fields (NeRF)

**What:** Implicit neural representation of 3D scenes.

| Factor | Assessment |
|--------|------------|
| **License** | Varies by implementation |
| **Latency** | Minutes-hours (training), seconds (rendering) |
| **Output** | Implicit field, extractable mesh |
| **Drone suitability** | Medium - per-scene optimization |

**Relevant implementations:**
- `nerfstudio-project/nerfstudio` (Apache 2.0)
- `NVlabs/instant-ngp` (NVIDIA license - check terms)

**Limitations:** Similar to 3DGS - per-scene, not generalizable.

### Multi-View Stereo (Traditional)

**What:** Classic photogrammetry, triangulation from correspondences.

| Factor | Assessment |
|--------|------------|
| **License** | Varies, many open source |
| **Latency** | Minutes-hours |
| **Output** | Point cloud, mesh |
| **Drone suitability** | High - proven in industry |

**Relevant implementations:**
- **COLMAP** (BSD) - gold standard
- **OpenMVG/OpenMVS** (MPL 2.0)
- **Meshroom/AliceVision** (MPL 2.0)

**Pros:** Mature, well-understood, no ML training needed.
**Cons:** Struggles with low-texture, requires many views.

### Depth Prediction Networks

**What:** Single/few image depth estimation via learned models.

| Factor | Assessment |
|--------|------------|
| **License** | Varies |
| **Latency** | 10-100ms |
| **Output** | Depth map (2.5D) |
| **Drone suitability** | High for real-time |

**Relevant implementations:**
- **Depth Anything** (Apache 2.0) - Intel ISL
- **ZoeDepth** (MIT) - Intel ISL
- **MiDaS** (MIT) - Intel ISL

**Pros:** Fast, generalizable, metric depth available.
**Cons:** 2.5D only, no full 3D reconstruction.

### LRM / Large Reconstruction Models

**What:** Transformer-based single/few-view 3D reconstruction.

| Factor | Assessment |
|--------|------------|
| **License** | Varies - check carefully |
| **Latency** | 1-10 seconds |
| **Output** | 3D mesh or NeRF |
| **Drone suitability** | Medium - generalizable |

**Relevant implementations:**
- **LRM** (Adobe) - research license
- **One-2-3-45** (research license)
- **OpenLRM** (Apache 2.0) - community implementation

**Note:** This is the closest alternative to ShapeR's approach. OpenLRM is Apache 2.0 licensed.

---

## Technology Comparison Matrix

| Technology | License | Latency | Generalize? | Mesh Output | Drone Ready |
|------------|---------|---------|-------------|-------------|-------------|
| **ShapeR** | CC-BY-NC | 5-30s | Yes | Yes | Medium |
| **3DGS** | MIT | Min (train) | No | Extractable | Medium |
| **NeRF** | Varies | Min-Hr | No | Extractable | Medium |
| **COLMAP** | BSD | Min-Hr | N/A | Yes | High |
| **Depth Pred** | MIT/Apache | 10-100ms | Yes | No (2.5D) | High |
| **OpenLRM** | Apache 2.0 | 1-10s | Yes | Yes | Medium |

---

## Recommended Approach

### For Virabelo Commercial Product:

```
┌─────────────────────────────────────────────────────────────────┐
│                  Recommended Technology Stack                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Use Case A: Geofence Generation                                │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Primary: COLMAP (BSD)                                     │  │
│  │  - Mature, proven for drone photogrammetry                │  │
│  │  - Dense reconstruction pipeline                          │  │
│  │  - Mesh extraction via Poisson reconstruction             │  │
│  │                                                            │  │
│  │  Alternative: OpenLRM (Apache 2.0)                        │  │
│  │  - If COLMAP quality insufficient                         │  │
│  │  - Generalizable like ShapeR                              │  │
│  │  - May require fine-tuning                                │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│  Use Case B: Real-Time Hazard Detection                         │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  Primary: Depth Anything v2 (Apache 2.0)                  │  │
│  │  - 10-50ms on edge GPU                                    │  │
│  │  - Metric depth available                                 │  │
│  │  - Generalizes to outdoor scenes                          │  │
│  │                                                            │  │
│  │  Fallback: Traditional sensors                            │  │
│  │  - LIDAR for safety-critical                              │  │
│  │  - Stereo for redundancy                                  │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│  Long-Term: Clean-Room ShapeR-Inspired System                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │  - Implement key concepts (Plucker rays, sparse conv)     │  │
│  │  - Use permissive components (DINOv2, TorchSparse)        │  │
│  │  - Train on proprietary drone dataset                     │  │
│  │  - Full commercial rights                                 │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Decision Framework

```
Is real-time (<100ms) required?
├── Yes → Use Depth Prediction (Depth Anything v2)
│         + Traditional sensors for safety
└── No  → Is per-scene optimization acceptable?
          ├── Yes → Use COLMAP (mature, BSD)
          │         or 3DGS (fast rendering)
          └── No  → Is commercial license available?
                    ├── Yes → Use ShapeR (best quality)
                    └── No  → Use OpenLRM (Apache 2.0)
                              or Clean-room implementation
```

---

## IP and Patent Considerations

### ShapeR Novel Contributions

From the paper, potentially patentable innovations:

1. **Curriculum training** for casual captures
2. **Multi-modal conditioning** architecture
3. **Implicit segmentation** from 3D point tokens
4. **Specific loss functions** and training procedures

### Prior Art / Published Methods

These concepts are NOT novel to ShapeR:

| Concept | Prior Art |
|---------|-----------|
| Flow matching | Lipman et al., Liu et al. |
| VecSets | Wu et al. (3DShape2VecSet) |
| DINOv2 features | Oquab et al. |
| Sparse 3D convolutions | Minkowski Engine, TorchSparse |
| Plucker coordinates | Classical geometry |
| Dual-stream transformers | FLUX, DiT |

### Freedom to Operate

A clean-room implementation using:
- Published methods (flow matching, VecSets)
- Permissive libraries (DINOv2, TorchSparse)
- Original training data

Would likely have **freedom to operate** without infringing ShapeR IP.

**Recommendation:** Consult patent attorney before major clean-room investment.

---

## Budget Summary

| Option | Engineering | Compute | Legal | Total |
|--------|-------------|---------|-------|-------|
| **COLMAP only** | 2-4 weeks | ~$0 | ~$0 | ~$20K |
| **OpenLRM** | 4-8 weeks | ~$5K | ~$2K | ~$50K |
| **Clean-room ShapeR** | 3-6 months | ~$50K | ~$10K | ~$150-250K |
| **Meta license** | 2-4 weeks | ~$0 | ~$20K+ | Unknown (license fee) |

---

## Conclusion

The CC-BY-NC license is a **hard blocker** for using ShapeR in commercial Virabelo. However, viable paths exist:

1. **Short-term (POC):** Use ShapeR for internal research to validate approach
2. **Medium-term:** Evaluate OpenLRM or COLMAP for commercial deployment
3. **Long-term:** Consider clean-room implementation if learned reconstruction proves strategic

The underlying technologies (flow matching, DINOv2, sparse convolutions) are **all available under permissive licenses**. ShapeR's specific implementation is restricted, but the approach can be legally replicated.

**Key recommendation:** Don't let the license block exploration. Use ShapeR for research, then make build/buy decision based on results.
