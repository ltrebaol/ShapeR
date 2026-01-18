# Training Gap Analysis

**Document:** Domain Gap Evaluation for Drone Operations
**Purpose:** Assess retraining requirements for outdoor/aerial scenes

---

## Current Training Data

### ShapeR Training Distribution

Based on the paper and codebase analysis:

| Dataset | Content | Scale | Environment |
|---------|---------|-------|-------------|
| **Objaverse** | Synthetic 3D objects | ~800K models | Indoor objects |
| **Aria Synthetic Environments** | Simulated indoor scenes | Meta proprietary | Indoor rooms |
| **Aria Digital Twin** | Real indoor captures | Meta proprietary | Indoor objects |

### Object Categories in Training

```
Furniture:        chairs, tables, sofas, beds, shelves
Electronics:      monitors, laptops, phones, cameras
Household:        lamps, vases, bottles, plants, toys
Kitchen:          appliances, utensils, containers
Office:           desks, filing cabinets, printers
```

### What's NOT in Training Data

```
Outdoor structures:  buildings, towers, poles, fences
Natural features:    trees, rocks, terrain, water
Infrastructure:      power lines, bridges, roads
Vehicles:           cars, trucks, aircraft, drones
People:             pedestrians, workers, crowds
Weather effects:    rain, fog, snow, shadows
```

---

## Domain Gap Assessment

### Visual Domain Gap

| Factor | Training Domain | Drone Domain | Gap Severity |
|--------|-----------------|--------------|--------------|
| **Lighting** | Indoor (controlled) | Outdoor (variable) | HIGH |
| **Scale** | Room-scale (1-10m) | Site-scale (10-100m+) | HIGH |
| **Textures** | Object surfaces | Buildings, foliage | MEDIUM |
| **Backgrounds** | Walls, floors | Sky, terrain | HIGH |
| **Motion blur** | Minimal (AR glasses) | Significant (drone) | MEDIUM |

### Geometric Domain Gap

| Factor | Training Domain | Drone Domain | Gap Severity |
|--------|-----------------|--------------|--------------|
| **Object types** | Convex, bounded | Complex, unbounded | HIGH |
| **Articulation** | Rigid mostly | Trees, cables, etc. | HIGH |
| **Thin structures** | Rare | Power lines, antennas | HIGH |
| **Terrain** | Flat floors | Variable ground | HIGH |
| **Scale variation** | Consistent | Wide range | MEDIUM |

### Camera Domain Gap

| Factor | Training Domain | Drone Domain | Gap Severity |
|--------|-----------------|--------------|--------------|
| **Camera model** | Aria fisheye | DJI/GoPro pinhole/fisheye | MEDIUM |
| **Resolution** | 640x480 | 1080p-4K | LOW |
| **Viewpoints** | Eye-level, orbital | Aerial, oblique | HIGH |
| **Motion patterns** | Smooth AR tracking | Drone dynamics | MEDIUM |

---

## Expected Performance Without Retraining

### Qualitative Predictions

| Obstacle Type | Expected Quality | Reasoning |
|---------------|------------------|-----------|
| **Buildings (simple)** | Medium | Boxy shapes similar to furniture |
| **Buildings (complex)** | Poor | Unusual geometry, fine details |
| **Trees** | Poor | No foliage in training |
| **Power lines** | Very Poor | Thin structures underrepresented |
| **Towers/Poles** | Poor | Vertical thin structures |
| **Vehicles** | Medium | Some vehicle-like shapes in training |
| **Terrain** | Very Poor | No ground surface training |
| **People** | Very Poor | Not object-centric training |

### Failure Mode Predictions

1. **Hallucinated geometry:** Model may "fill in" missing structure based on indoor priors
2. **Scale errors:** Metric scale learned from indoor may not transfer
3. **Missing thin structures:** Power lines, antennas likely missed entirely
4. **Oversimplified trees:** Foliage may become blob-like
5. **Background confusion:** Sky/terrain may be incorporated into objects

---

## Potential Training Datasets

### Aerial/Outdoor 3D Datasets

| Dataset | Content | Size | License | Drone Relevance |
|---------|---------|------|---------|-----------------|
| **ScanNet++** | Indoor 3D scans | 1,500 scenes | Research | Low (indoor) |
| **Matterport3D** | Indoor spaces | 90 buildings | Research | Low (indoor) |
| **KITTI** | Driving scenes | 400 sequences | Research | Medium (outdoor) |
| **nuScenes** | Driving + objects | 1,000 scenes | Research | Medium (outdoor) |
| **Waymo Open** | Driving + 3D boxes | 1,150 scenes | Research | Medium (outdoor) |
| **DALES** | Aerial LIDAR | 505M points | Research | High (aerial) |
| **SensatUrban** | Urban LIDAR | 2.8B points | Research | High (urban aerial) |
| **Campus3D** | University campus | 937K m² | Research | High (outdoor) |

### Aerial Photogrammetry Sources

| Source | Content | Access | Notes |
|--------|---------|--------|-------|
| **USGS 3DEP** | US terrain LIDAR | Public | Terrain only, no objects |
| **OpenTopography** | Global LIDAR | Research | Variable coverage |
| **SketchUp 3D Warehouse** | 3D models | Mixed | Quality varies |
| **OpenStreetMap 3D** | Building models | Public | Simple geometry |

### Custom Data Collection

For best results, Virabelo should collect proprietary dataset:

| Category | Target Volume | Collection Method |
|----------|---------------|-------------------|
| **Buildings** | 500-1,000 | Drone survey + ground truth |
| **Towers/Poles** | 200-500 | Focused collection |
| **Trees** | 500-1,000 | Various species, seasons |
| **Power lines** | 100-200 | Utility corridor surveys |
| **Vehicles** | 200-500 | Parking lots, roads |
| **Terrain** | 100-200 | Various landscapes |

**Estimated collection effort:** 3-6 months, 2-3 operators

---

## Curriculum Training Approach

### ShapeR Paper Strategy

The paper describes a curriculum training approach:

1. **Stage 1:** Train VAE on clean 3D meshes (Objaverse)
2. **Stage 2:** Train flow matching on synthetic renderings
3. **Stage 3:** Fine-tune on real-world captures (Aria)

### Proposed Drone Adaptation Curriculum

```
Stage 1: VAE Adaptation
├── Continue training VAE on outdoor 3D models
├── Include terrain, buildings, infrastructure
└── ~50-100 GPU hours

Stage 2: Synthetic Outdoor Training
├── Render outdoor scenes with varying conditions
├── Add aerial viewpoints to rendering
├── Train flow matching on synthetic outdoor
└── ~200-500 GPU hours

Stage 3: Real Drone Data Fine-tuning
├── Collect drone survey data with ground truth
├── Fine-tune full pipeline on real captures
└── ~100-200 GPU hours

Total: ~350-800 GPU hours (~$1,000-3,000 cloud compute)
```

---

## Data Format Requirements

### Ground Truth Generation

For fine-tuning, each sample needs:

```python
{
    # From drone
    'video_frames': [...],           # RGB images
    'camera_poses': [...],           # From SfM/RTK GPS
    'camera_intrinsics': [...],      # Calibrated

    # Ground truth (requires collection)
    'point_cloud': np.array,         # From LIDAR or dense SfM
    'mesh': trimesh.Trimesh,         # From LIDAR or photogrammetry
    'object_bounds': np.array,       # Bounding boxes

    # Metadata
    'category': str,                 # building, tree, tower, etc.
    'caption': str,                  # Text description
}
```

### Ground Truth Options

| Method | Accuracy | Cost | Scalability |
|--------|----------|------|-------------|
| **Drone LIDAR** | High | High ($50K+ sensor) | Good |
| **Terrestrial LIDAR** | Very High | High | Poor |
| **Dense SfM** | Medium | Low | Good |
| **Manual modeling** | Variable | High | Poor |
| **Existing maps** | Low | Low | Limited |

**Recommendation:** Dense SfM for initial dataset, LIDAR validation for accuracy assessment.

---

## Transfer Learning Strategies

### Option 1: Full Fine-tuning

Retrain all model weights on drone data.

| Pros | Cons |
|------|------|
| Best potential quality | Requires most data |
| Adapts all components | Risk of forgetting indoor |
| Full control | Expensive compute |

**Data requirement:** 10,000+ samples
**Compute:** 500+ GPU hours

### Option 2: Decoder-Only Fine-tuning

Freeze encoder, fine-tune VAE decoder only.

| Pros | Cons |
|------|------|
| Faster training | Limited adaptation |
| Less data needed | May not fix encoding issues |
| Preserves learned features | - |

**Data requirement:** 1,000-5,000 samples
**Compute:** 100-200 GPU hours

### Option 3: Prompt-Tuning / Adapter

Add learnable adapter layers, freeze main model.

| Pros | Cons |
|------|------|
| Minimal data needed | Novel technique for this architecture |
| Fast training | May not be sufficient |
| Easy to experiment | - |

**Data requirement:** 500-2,000 samples
**Compute:** 50-100 GPU hours

### Recommendation

**Phase 1 (POC):** Use ShapeR as-is, assess quality empirically on drone data

**Phase 2 (If promising):** Option 3 (Adapter) for quick improvement

**Phase 3 (If committed):** Option 1 (Full fine-tuning) with proprietary dataset

---

## Estimated Retraining Effort

### Conservative Estimate

| Task | Duration | Cost |
|------|----------|------|
| Dataset collection | 3-6 months | $50-100K (ops) |
| Ground truth generation | 1-2 months | $20-50K |
| Training pipeline setup | 2-4 weeks | Engineering time |
| Full fine-tuning | 2-4 weeks | $5-10K (compute) |
| Evaluation & iteration | 1-2 months | Engineering time |
| **Total** | **6-12 months** | **$100-200K** |

### Optimistic Estimate (with shortcuts)

| Task | Duration | Cost |
|------|----------|------|
| Use existing aerial datasets | 2-4 weeks | $5K (data prep) |
| Adapter fine-tuning | 1-2 weeks | $1-2K (compute) |
| Evaluation | 2-4 weeks | Engineering time |
| **Total** | **2-3 months** | **$10-20K** |

---

## Quality Assessment Plan

### Metrics for Drone Domain

| Metric | What it Measures | How to Compute |
|--------|------------------|----------------|
| **Chamfer Distance** | Mesh accuracy | Compare to LIDAR ground truth |
| **F-Score** | Precision/Recall at threshold | Standard mesh evaluation |
| **IoU** | Volume overlap | Voxelize and compare |
| **Completeness** | Missing structure | Visual inspection + coverage |
| **Thin Structure Recall** | Power line detection | Manual annotation |

### Evaluation Protocol

1. **Collect test set:** 50-100 diverse outdoor scenes with LIDAR ground truth
2. **Run ShapeR:** Both pre-trained and fine-tuned
3. **Compute metrics:** Automated pipeline
4. **Visual inspection:** Qualitative assessment of failure modes
5. **Safety analysis:** Focus on thin structure detection (power lines)

---

## Conclusion

The domain gap between ShapeR's indoor training and outdoor drone operations is **significant but not insurmountable**. Key findings:

1. **Without retraining:** Expect 30-50% quality degradation on outdoor obstacles
2. **With adapter fine-tuning:** Potential 70-80% of indoor quality
3. **With full retraining:** Could match indoor quality, requires major investment

**Recommendation for Virabelo:**

1. **Immediate:** Test ShapeR as-is on real drone footage to quantify actual gap
2. **If quality acceptable:** Proceed with geofence POC
3. **If quality unacceptable:** Evaluate adapter fine-tuning (~2 months, ~$20K)
4. **Long-term:** Consider full retraining if ShapeR becomes strategic technology

The training gap is a **solvable engineering problem**, not a fundamental limitation. However, the investment should be weighed against alternatives (see [licensing-and-alternatives.md](./licensing-and-alternatives.md)).
