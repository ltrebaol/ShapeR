# ShapeR Integration Analysis for Virabelo

**Analysis Date:** January 2026
**Prepared For:** Virabelo BVLOS Drone Operations Platform
**Repository:** facebook/ShapeR (Meta Reality Labs)
**Analyst Context:** VP Emerging Technology, GreenSight (palm oil canopy drone navigation experience)

---

## Executive Summary

### What is ShapeR?

ShapeR is a **learned 3D reconstruction system** developed by Meta Reality Labs that generates metric 3D meshes from casual image captures. Unlike traditional photogrammetry or SLAM, ShapeR uses:

- **Flow matching transformers** operating on VecSet latents
- **Sparse SLAM points** from visual-inertial SLAM as geometric priors
- **Multi-view posed images** with DINOv2 feature extraction
- **Implicit segmentation** learned from 3D point tokens (no explicit 2D segmentation required)

The system is designed for **object-centric reconstruction** from Meta Aria glasses captures.

### Why Consider ShapeR for Drones?

Based on GreenSight's experience with palm oil canopy navigation, traditional sensing approaches have significant limitations in cluttered, GPS-denied environments:

| Sensor | Limitation in Canopy/Cluttered Environments |
|--------|---------------------------------------------|
| LIDAR/ToF | Reflective surfaces, density confusion, limited range through foliage |
| Ultrasonic | Slow update rate, poor angular resolution |
| Stereo Vision | Calibration drift, low-texture failure, compute-intensive |

ShapeR's **learned approach** potentially addresses these by:
- Learning robust features from training data rather than relying on geometric assumptions
- Handling occlusion and clutter through implicit segmentation
- Extracting metric 3D structure from visual input alone

---

## Go/No-Go Recommendation

### Use Case A: Automated Geofence Generation from Survey Video

| Factor | Assessment | Confidence |
|--------|------------|------------|
| Technical Feasibility | **FEASIBLE with modifications** | Medium |
| Timeline to Prototype | 4-6 weeks | Medium |
| Commercial Viability | **BLOCKED by CC-BY-NC license** | High |
| Recommendation | **CONDITIONAL GO** for research/POC | - |

**Rationale:** The offline geofence generation use case aligns well with ShapeR's batch processing architecture. The 5-30 second inference time per object is acceptable for post-survey processing. However, the CC-BY-NC license prevents commercial deployment without Meta licensing agreement or clean-room reimplementation.

### Use Case B: In-Flight Visual Hazard Detection

| Factor | Assessment | Confidence |
|--------|------------|------------|
| Technical Feasibility | **NOT FEASIBLE near-term** | High |
| Latency Requirement | <100ms (ShapeR: 5,000-30,000ms) | High |
| Edge Deployment | Requires significant R&D | High |
| Recommendation | **NO-GO** for production; **research interest only** | - |

**Rationale:** ShapeR's architecture is fundamentally batch-oriented. The 50-300x gap between required latency (<100ms) and actual performance (5-30s) cannot be bridged through optimization alone. This use case requires architectural redesign or alternative approaches.

---

## Document Index

| Document | Description | Key Findings |
|----------|-------------|--------------|
| [architecture-analysis.md](./architecture-analysis.md) | Deep dive into ShapeR components | Dual-stream transformer, sparse conv encoder, VecSet VAE |
| [sensor-comparison.md](./sensor-comparison.md) | Comparison with LIDAR/ultrasonic/stereo | Learned approach handles clutter better but has latency issues |
| [geofence-pipeline.md](./geofence-pipeline.md) | Technical spec for Use Case A | COLMAP + ShapeR + mesh-to-polygon pipeline |
| [realtime-feasibility.md](./realtime-feasibility.md) | Assessment of Use Case B | Fundamental latency barriers, R&D horizon 2+ years |
| [training-gap-analysis.md](./training-gap-analysis.md) | Domain gap evaluation | Indoor objects vs outdoor/aerial - significant retraining needed |
| [licensing-and-alternatives.md](./licensing-and-alternatives.md) | Legal and alternative approaches | CC-BY-NC blocks commercial; alternatives exist |
| [virabelo-integration-spec.md](./virabelo-integration-spec.md) | ERPNext/Frappe integration design | Site Survey Processing doctype, workflow spec |
| [poc-plan.md](./poc-plan.md) | 4-week proof-of-concept plan | Week-by-week tasks, hardware requirements, success criteria |
| [industry-impact.md](./industry-impact.md) | Strategic analysis | Paradigm shift potential, competitive landscape, IP considerations |

---

## Key Technical Findings

### Architecture Highlights

```
Survey Video → SLAM/SfM → Sparse Points + Posed Images
                              ↓
                    ShapeR Flow Matching Transformer
                              ↓
                    VecSet Latent Codes
                              ↓
                    3D VAE Mesh Decoder
                              ↓
                    Metric 3D Mesh (untextured)
```

### Performance Characteristics

| Config | Views | Steps | Latency | GPU Memory | Quality |
|--------|-------|-------|---------|------------|---------|
| speed | 4 | 10 | ~5-8s | ~8GB | Lower |
| balance | 16 | 25 | ~15-20s | ~12GB | Good |
| quality | 16 | 50 | ~25-35s | ~12GB | Best |

### Critical Gaps for Drone Operations

1. **Domain Gap:** Trained on indoor objects (Objaverse, Aria Synthetic Environments), not outdoor/aerial scenes
2. **Latency:** 5-35 seconds per object vs <100ms required for in-flight detection
3. **Scene-Level:** Object-centric design, not full-scene reconstruction
4. **Licensing:** CC-BY-NC prohibits commercial use without separate agreement

---

## Recommended Immediate Actions

### If Proceeding with Research/POC:

1. **Week 1:** Set up ShapeR environment, run on sample data, document any setup issues
2. **Week 2:** Test with drone survey footage (DJI or similar) using COLMAP for SLAM
3. **Week 3:** Build mesh-to-geofence export pipeline (GeoJSON/KML)
4. **Week 4:** Integrate with Virabelo Site doctype as prototype

### If Prioritizing Commercial Deployment:

1. Evaluate alternative approaches (Gaussian Splatting, traditional MVS) with permissive licenses
2. Contact Meta Reality Labs licensing for commercial terms
3. Consider clean-room reimplementation of key concepts (Plucker rays, sparse conv encoder)

---

## Risk Summary

| Risk | Severity | Mitigation |
|------|----------|------------|
| CC-BY-NC license blocks commercial use | **High** | Meta licensing or clean-room reimplement |
| Domain gap requires retraining | **Medium** | Collect aerial training data, curriculum learning |
| SLAM alternatives may not produce compatible data | **Medium** | Test COLMAP/ORB-SLAM3 thoroughly in POC |
| Latency unsuitable for real-time | **High** | Accept batch-only use case or pursue alternatives |
| Team unfamiliar with flow matching/VAE | **Low** | Well-documented, inference-only initially |

---

## Conclusion

ShapeR represents **state-of-the-art research** in learned 3D reconstruction with genuine potential for drone operations. However, the path to commercial deployment in Virabelo faces significant obstacles:

1. **Technical:** Domain gap and latency limitations
2. **Legal:** Non-commercial license
3. **Operational:** Requires alternative SLAM pipeline (Aria MPS unavailable)

**Recommendation:** Proceed with a **bounded 4-week POC** focused on the geofence generation use case to validate technical feasibility. Use findings to inform decision on:
- Meta licensing negotiation
- Clean-room reimplementation investment
- Alternative technology selection

The learned approach to 3D reconstruction is **strategically valuable** for Virabelo's long-term vision, even if ShapeR itself isn't the production solution.

---

*This analysis is part of the Virabelo technology evaluation process. See individual documents for detailed findings.*
