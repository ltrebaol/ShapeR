# Proof of Concept Plan

**Document:** 4-Week POC for ShapeR Geofence Generation
**Budget:** ~$10-15K (compute + personnel)
**Goal:** Validate technical feasibility before major investment

---

## POC Objectives

### Primary Goals
1. **Validate COLMAP → ShapeR pipeline** works with real drone footage
2. **Assess reconstruction quality** on outdoor obstacles
3. **Build working mesh-to-geofence export** prototype
4. **Measure end-to-end latency** for survey processing

### Success Criteria

| Metric | Target | Acceptable | Unacceptable |
|--------|--------|------------|--------------|
| Obstacle detection rate | >80% | 60-80% | <60% |
| Mesh quality (visual) | Good | Acceptable | Unusable |
| Geofence accuracy | <2m error | 2-5m error | >5m error |
| Processing time (5-min video) | <1 hour | 1-2 hours | >2 hours |
| GPU memory usage | <16GB | 16-24GB | >24GB |

---

## Week 1: Environment Setup & Sample Data

### Day 1-2: Development Environment

**Tasks:**
- [ ] Set up development machine (Ubuntu 22.04, CUDA 12.1)
- [ ] Install ShapeR dependencies per `INSTALL.md`
- [ ] Install COLMAP with GPU support
- [ ] Run ShapeR on provided sample data to verify setup
- [ ] Document any setup issues

**Environment Requirements:**
```bash
# Hardware
GPU: NVIDIA RTX 4090 or A100 (24GB+ VRAM)
RAM: 64GB minimum
Storage: 500GB SSD (for video processing)

# Software
OS: Ubuntu 22.04 LTS
CUDA: 12.1
Python: 3.10
PyTorch: 2.1+
```

**Deliverable:** Working ShapeR environment, successful inference on sample data

### Day 3-4: Acquire Test Data

**Tasks:**
- [ ] Identify existing drone survey footage (GreenSight/Virabelo archives)
- [ ] If no existing footage, plan quick capture mission
- [ ] Collect GPS flight logs for test footage
- [ ] Document camera model and intrinsics for test drone

**Test Data Requirements:**
| Parameter | Requirement |
|-----------|-------------|
| Video resolution | 1080p minimum |
| Duration | 2-5 minutes |
| Frame rate | 24-30 fps |
| Coverage | 180-360 degree around obstacles |
| Obstacle types | Buildings, trees, towers (at least 2 types) |
| Ground truth | Manual measurements or existing survey |

**Deliverable:** 3-5 test survey videos with metadata

### Day 5: COLMAP Baseline

**Tasks:**
- [ ] Run COLMAP on test videos
- [ ] Evaluate COLMAP reconstruction quality
- [ ] Identify any COLMAP failures or issues
- [ ] Establish baseline point cloud density

**Commands:**
```bash
# Extract frames
ffmpeg -i survey.mp4 -vf "fps=2" frames/frame_%04d.jpg

# Run COLMAP (automatic reconstruction)
colmap automatic_reconstructor \
    --workspace_path ./colmap_output \
    --image_path ./frames \
    --camera_model OPENCV
```

**Deliverable:** COLMAP reconstructions for all test videos, quality assessment

---

## Week 2: COLMAP-to-ShapeR Pipeline

### Day 1-2: Format Conversion

**Tasks:**
- [ ] Implement COLMAP-to-ShapeR pickle converter
- [ ] Handle camera model differences (OpenCV vs Fisheye624)
- [ ] Test converter on COLMAP outputs
- [ ] Verify pickle file validity

**Code to Implement:**
```python
# colmap_to_shaper.py
def convert_colmap_to_shaper_pickle(
    colmap_sparse_dir: Path,
    images_dir: Path,
    output_pkl: Path,
) -> None:
    """
    Convert COLMAP sparse reconstruction to ShapeR pickle format.
    See geofence-pipeline.md for full specification.
    """
    pass
```

**Deliverable:** Working converter script, validated pickle files

### Day 3-4: ShapeR on Drone Data

**Tasks:**
- [ ] Run ShapeR inference on converted pickles
- [ ] Evaluate mesh quality (visual inspection)
- [ ] Measure inference time per obstacle
- [ ] Identify failure modes

**Evaluation Criteria:**
- Does the mesh resemble the obstacle?
- Are thin structures (branches, wires) captured?
- Is the scale approximately correct?
- Any hallucinated geometry?

**Deliverable:** ShapeR reconstructions for test obstacles, quality report

### Day 5: Quality Comparison

**Tasks:**
- [ ] Compare ShapeR output to COLMAP dense reconstruction
- [ ] Compare to ground truth (if available)
- [ ] Document quality differences by obstacle type
- [ ] Identify cases where ShapeR helps vs hurts

**Comparison Matrix:**
| Obstacle | COLMAP Quality | ShapeR Quality | Winner |
|----------|----------------|----------------|--------|
| Building 1 | | | |
| Tree 1 | | | |
| Tower 1 | | | |
| ... | | | |

**Deliverable:** Quality comparison report with recommendations

---

## Week 3: Geofence Export Pipeline

### Day 1-2: Mesh-to-Footprint

**Tasks:**
- [ ] Implement mesh footprint extraction (convex hull)
- [ ] Add safety buffer logic
- [ ] Handle coordinate transformation (local → lat/lon)
- [ ] Test on ShapeR outputs

**Code to Implement:**
```python
# mesh_to_geofence.py
def mesh_to_footprint(mesh_path: str, buffer_m: float) -> Polygon:
    """Extract 2D footprint polygon from 3D mesh."""
    pass

def local_to_latlon(polygon: Polygon, ref_latlon: tuple) -> Polygon:
    """Transform from local ENU to WGS84."""
    pass
```

**Deliverable:** Working footprint extraction for all test meshes

### Day 3-4: Export Formats

**Tasks:**
- [ ] Implement GeoJSON export
- [ ] Implement KML export
- [ ] Validate exports in GIS software (QGIS)
- [ ] Validate KML in Google Earth

**Validation Steps:**
1. Load GeoJSON in QGIS
2. Overlay on satellite imagery
3. Verify geofences align with visible obstacles
4. Measure offset from actual obstacle locations

**Deliverable:** GeoJSON and KML export working, validated in GIS tools

### Day 5: End-to-End Test

**Tasks:**
- [ ] Run full pipeline: Video → Frames → COLMAP → ShapeR → Geofence
- [ ] Measure total processing time
- [ ] Document any manual steps required
- [ ] Create end-to-end script

**Timing Template:**
| Stage | Duration | Notes |
|-------|----------|-------|
| Frame extraction | | |
| COLMAP | | |
| Obstacle detection | | |
| ShapeR (per obstacle) | | |
| Geofence export | | |
| **Total** | | |

**Deliverable:** End-to-end script, timing measurements

---

## Week 4: Virabelo Integration & Documentation

### Day 1-2: Basic Virabelo Integration

**Tasks:**
- [ ] Create Site Survey Processing doctype (simplified)
- [ ] Implement background job for processing
- [ ] Add file upload handling
- [ ] Test full workflow in Frappe

**Simplified Doctype Fields:**
- Site (Link)
- Video (Attach)
- Status (Select)
- Output GeoJSON (Attach)

**Deliverable:** Working Frappe doctype with background processing

### Day 3: DJI FlightHub / GCS Import

**Tasks:**
- [ ] Research DJI FlightHub geofence import format
- [ ] Test KML import in DJI GS Pro (if available)
- [ ] Document import process for operators

**Deliverable:** Verified geofence import path to flight planning software

### Day 4: Documentation & Handoff

**Tasks:**
- [ ] Write user guide for POC system
- [ ] Document known limitations
- [ ] Create troubleshooting guide
- [ ] Record demo video

**Documentation Outline:**
1. System requirements
2. Installation steps
3. Usage walkthrough
4. Expected results
5. Troubleshooting
6. Limitations

**Deliverable:** Complete POC documentation

### Day 5: POC Review & Decision

**Tasks:**
- [ ] Present POC results to stakeholders
- [ ] Review success criteria achievement
- [ ] Discuss go/no-go decision
- [ ] Plan next steps if proceeding

**Review Agenda:**
1. Demo of working system
2. Quality assessment results
3. Performance metrics
4. Identified risks and mitigations
5. Investment required for production
6. Alternative options
7. Recommendation

**Deliverable:** POC summary report, go/no-go recommendation

---

## Hardware Requirements

### Development Machine

| Component | Specification | Cost (if purchasing) |
|-----------|---------------|---------------------|
| GPU | NVIDIA RTX 4090 24GB | $1,600 |
| CPU | AMD Ryzen 9 / Intel i9 | $500 |
| RAM | 64GB DDR5 | $200 |
| Storage | 1TB NVMe SSD | $100 |
| **Total** | | **~$2,400** |

### Cloud Alternative

| Provider | Instance | Cost/Hour | 4-Week Cost |
|----------|----------|-----------|-------------|
| AWS | p4d.24xlarge | $32.77 | ~$5,000 (40hr usage) |
| Lambda Labs | 1x A100 | $1.29 | ~$200 (40hr usage) |
| RunPod | 1x A100 | $1.99 | ~$320 (40hr usage) |

**Recommendation:** Use Lambda Labs or RunPod for POC (cheapest GPU cloud)

---

## Personnel Requirements

| Role | Hours/Week | 4-Week Total |
|------|------------|--------------|
| ML Engineer | 30 | 120 hours |
| DevOps (Frappe) | 10 | 40 hours |
| GIS Specialist | 5 | 20 hours |
| Project Manager | 5 | 20 hours |

**Estimated Personnel Cost:** ~$15-25K (depends on rates)

---

## Risk Mitigation

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| ShapeR quality insufficient | Medium | High | Fallback to COLMAP-only pipeline |
| COLMAP fails on drone video | Low | High | Try ORB-SLAM3 or manual SfM |
| GPU memory exceeded | Medium | Medium | Reduce batch size, use cloud GPU |
| Geofence accuracy poor | Medium | High | Add manual adjustment workflow |
| Timeline slip | Medium | Medium | Cut scope to core functionality |

---

## Budget Summary

| Category | Low Estimate | High Estimate |
|----------|--------------|---------------|
| **Compute (cloud GPU)** | $500 | $2,000 |
| **Development machine** | $0 (existing) | $2,500 (new) |
| **Personnel (if contractor)** | $10,000 | $25,000 |
| **Test data collection** | $0 (existing) | $2,000 |
| **Contingency (20%)** | $2,000 | $6,000 |
| **Total** | **$12,500** | **$37,500** |

**Recommended Budget:** $15,000 (assumes existing hardware, internal team)

---

## Decision Framework

### After Week 2: Go/No-Go on ShapeR

**Continue with ShapeR if:**
- Mesh quality is acceptable for >50% of test obstacles
- Processing completes within reasonable time
- No fundamental blockers identified

**Pivot to COLMAP-only if:**
- ShapeR quality consistently worse than COLMAP
- ShapeR fails on most outdoor obstacles
- Processing time unacceptably slow

### After Week 4: Production Decision

**Proceed to Production if:**
- Success criteria met
- Clear path to commercial license or alternative
- ROI justified for production investment

**Pause/Reconsider if:**
- Key success criteria missed
- License issues unresolved
- Better alternatives identified

---

## Appendix: Daily Checklist Template

```markdown
## Day X - [Date]

### Planned Tasks
- [ ] Task 1
- [ ] Task 2
- [ ] Task 3

### Completed
- [x] Completed task 1
- [x] Completed task 2

### Blockers
- Blocker description and impact

### Notes
- Observations, learnings, decisions

### Tomorrow
- Next priority tasks
```

---

## Appendix: POC Folder Structure

```
poc/
├── data/
│   ├── raw_videos/           # Original survey videos
│   ├── frames/               # Extracted frames
│   ├── colmap_output/        # COLMAP reconstructions
│   ├── shaper_pickles/       # Converted pickle files
│   ├── shaper_meshes/        # ShapeR output meshes
│   └── geofences/            # Final GeoJSON/KML
├── scripts/
│   ├── extract_frames.sh
│   ├── run_colmap.sh
│   ├── colmap_to_shaper.py
│   ├── run_shaper.py
│   ├── mesh_to_geofence.py
│   └── export_geojson.py
├── notebooks/
│   ├── quality_evaluation.ipynb
│   └── visualization.ipynb
├── docs/
│   ├── setup_guide.md
│   ├── user_guide.md
│   └── troubleshooting.md
└── results/
    ├── quality_report.md
    ├── timing_measurements.csv
    └── screenshots/
```
