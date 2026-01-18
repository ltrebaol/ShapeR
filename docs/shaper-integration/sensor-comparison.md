# Sensor Comparison: ShapeR vs Traditional Drone Sensing

**Document:** Sensor Technology Comparison
**Context:** GreenSight palm oil canopy navigation experience

---

## Background: The Sensing Challenge

Autonomous drone navigation in GPS-denied, cluttered environments (under canopy, urban canyons, indoor) requires robust obstacle detection. Traditional approaches have significant limitations that learned methods like ShapeR could potentially address.

### GreenSight Experience: Palm Oil Canopy Navigation

At GreenSight, we extensively tested multiple sensing approaches for autonomous navigation under palm oil tree canopies:

**Environment Characteristics:**
- Dense foliage with irregular geometry
- Highly reflective leaves and trunks
- Low-texture regions (uniform green)
- Rapidly changing lighting conditions
- No GPS signal under canopy
- Tight corridors between trees (2-3m clearance)

**Required Performance:**
- Detection range: 5-15m
- Update rate: >10Hz for dynamic avoidance
- Angular resolution: <5 degrees
- Reliability: >99.9% (safety-critical)

---

## Sensor Analysis

### 1. LIDAR / Time-of-Flight (ToF)

#### Operating Principle
Measures distance by timing laser pulse round-trips or phase shift of modulated light.

#### Performance in Cluttered Environments

| Factor | Assessment | GreenSight Experience |
|--------|------------|----------------------|
| **Range through foliage** | Poor | Multiple partial returns from leaves, ambiguous distance |
| **Reflective surfaces** | Poor | Wet leaves cause saturation, trunk specular reflection |
| **Multi-path** | Moderate | Dense foliage creates false positives |
| **Update rate** | Excellent | 10-30Hz typical, meets requirements |
| **Angular resolution** | Good | 0.1-1 degree typical |
| **Power consumption** | Moderate | 5-15W for lightweight units |
| **Cost** | Moderate-High | $500-5,000 for drone-grade |

#### Specific Failure Modes Observed
1. **Foliage penetration:** LIDAR returns from nearest leaf, not trunk - underestimates clearance
2. **Reflective saturation:** Morning dew on leaves caused complete signal loss
3. **Sparse sampling:** Single-beam LIDAR missed narrow obstacles between scan lines
4. **Range limitation:** Effective range dropped to 3-5m in dense canopy

#### Where ShapeR Could Help
- **Learned filtering:** Distinguish between leaves and solid obstacles from visual context
- **Occlusion reasoning:** Infer obstacle presence behind partial foliage occlusion
- **Semantic understanding:** Recognize obstacle types to predict collision risk

---

### 2. Ultrasonic Sensors

#### Operating Principle
Measures distance by timing acoustic pulse echoes (typically 40kHz).

#### Performance in Cluttered Environments

| Factor | Assessment | GreenSight Experience |
|--------|------------|----------------------|
| **Update rate** | Poor | 10-20Hz max due to speed of sound |
| **Angular resolution** | Very Poor | 30-60 degree cone, no discrimination |
| **Multi-path** | Very Poor | Reflections from all surfaces in cone |
| **Range** | Poor | 0.5-5m effective in practice |
| **Cost** | Excellent | $5-50 per sensor |
| **Power consumption** | Excellent | <1W |
| **Reliability** | Moderate | Humidity and temperature sensitive |

#### Specific Failure Modes Observed
1. **Cone width:** 45-degree beam returned first echo from any surface - branches 3m away triggered when trunk was 5m ahead
2. **Speed of sound:** At 5m range, each measurement takes ~30ms - too slow for agile flight
3. **Cross-talk:** Multiple ultrasonic sensors interfered with each other
4. **Environmental:** Rain and high humidity caused false readings

#### Where ShapeR Could Help
- **Spatial resolution:** Visual reconstruction provides dense obstacle map vs single distance
- **Semantic context:** Understand obstacle shape, not just "something is there"
- **Multi-obstacle:** Resolve multiple obstacles that ultrasonic conflates

---

### 3. Stereo Vision

#### Operating Principle
Triangulates depth from pixel disparity between two synchronized cameras.

#### Performance in Cluttered Environments

| Factor | Assessment | GreenSight Experience |
|--------|------------|----------------------|
| **Low-texture regions** | Poor | Matching fails on uniform foliage |
| **Calibration stability** | Poor | Vibration and temperature drift |
| **Compute requirements** | High | 10-30W for real-time dense stereo |
| **Resolution** | Good | Pixel-level in textured regions |
| **Range** | Moderate | Accuracy degrades quadratically with distance |
| **Cost** | Moderate | $200-2,000 for stereo pair |

#### Specific Failure Modes Observed
1. **Texture desert:** Uniform green canopy had insufficient features for matching
2. **Calibration drift:** 30-minute flights showed significant extrinsic drift from vibration
3. **Occlusion regions:** Half-occlusion near object edges produced artifacts
4. **Compute latency:** Dense stereo on Jetson TX2 achieved only 5Hz at 640x480

#### How ShapeR Differs from Traditional Stereo

| Aspect | Traditional Stereo | ShapeR |
|--------|-------------------|--------|
| **Matching** | Pixel-to-pixel disparity | Learned feature matching |
| **Texture requirement** | Strict (needs gradients) | Relaxed (DINOv2 semantic features) |
| **Number of views** | 2 (fixed baseline) | 4-16 (arbitrary positions) |
| **Calibration** | Critical (sub-pixel) | Tolerant (pose estimation) |
| **Output** | Depth map | Full 3D mesh |
| **Occlusion handling** | Fails at boundaries | Learned completion |

---

## ShapeR as a Sensing Approach

### Advantages Over Traditional Sensors

| Capability | Traditional | ShapeR | Impact |
|------------|-------------|--------|--------|
| **Semantic understanding** | None | Learned from data | Can distinguish obstacle types |
| **Occlusion reasoning** | None | Implicit from training | Handles partial visibility |
| **Low-texture handling** | Fails | DINOv2 semantic features | Works in uniform environments |
| **Multi-view fusion** | Limited | Native | Better accuracy from more views |
| **Metric accuracy** | Sensor-dependent | Learned scale | Comparable to LIDAR |

### Disadvantages vs Traditional Sensors

| Limitation | Traditional | ShapeR | Impact |
|------------|-------------|--------|--------|
| **Latency** | 10-100ms | 5,000-30,000ms | Cannot do real-time avoidance |
| **Power** | 1-15W | 100-200W (GPU) | Not suitable for small drones |
| **Reliability** | Deterministic | Probabilistic | Safety certification challenges |
| **Domain generalization** | Physics-based | Training-dependent | Needs outdoor training data |
| **Edge deployment** | Standard | Requires optimization | Jetson deployment challenging |

---

## Sensor Fusion Opportunities

### Could ShapeR Complement Traditional Sensors?

#### Scenario 1: LIDAR + ShapeR for Survey

```
┌─────────────────────────────────────────────────────────────┐
│                    Survey Flight                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Real-time (LIDAR):           Post-flight (ShapeR):         │
│  ┌──────────────┐             ┌──────────────┐              │
│  │ Obstacle     │             │ High-quality │              │
│  │ Detection    │   ────►     │ 3D Map       │              │
│  │ (10Hz)       │             │ Generation   │              │
│  └──────────────┘             └──────────────┘              │
│         │                              │                     │
│         ▼                              ▼                     │
│  Safe flight path             Refined geofences             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Workflow:**
1. LIDAR provides real-time safety during survey flight
2. Video recorded simultaneously
3. ShapeR post-processes video for detailed 3D reconstruction
4. Refined obstacles update geofences for future autonomous flights

**Value:** Best of both worlds - real-time safety + detailed offline reconstruction

#### Scenario 2: Sparse SLAM + ShapeR

```
┌─────────────────────────────────────────────────────────────┐
│                  Integrated Pipeline                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Camera Input                                                │
│       │                                                      │
│       ▼                                                      │
│  ┌──────────────────┐                                       │
│  │  Visual SLAM     │  (ORB-SLAM3, real-time)               │
│  │  - Sparse points │                                       │
│  │  - Camera poses  │                                       │
│  └────────┬─────────┘                                       │
│           │                                                  │
│     ┌─────┴─────┐                                           │
│     │           │                                            │
│     ▼           ▼                                            │
│  Real-time   Buffered for                                   │
│  odometry    ShapeR                                         │
│     │           │                                            │
│     ▼           ▼                                            │
│  Navigation  Dense 3D                                       │
│  control     reconstruction                                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Workflow:**
1. Visual SLAM runs real-time for navigation
2. Same SLAM outputs (sparse points, poses) feed ShapeR
3. ShapeR runs asynchronously, updating 3D model
4. Navigation uses SLAM for immediate control, ShapeR for planning

**Challenge:** ShapeR latency means 3D model lags real position by 5-30 seconds

---

## Comparative Matrix: All Approaches

| Factor | LIDAR | Ultrasonic | Stereo | ShapeR |
|--------|-------|------------|--------|--------|
| **Latency** | 33-100ms | 50-100ms | 100-200ms | 5,000-30,000ms |
| **Range** | 10-100m | 0.5-5m | 1-20m | N/A (reconstruction) |
| **Angular Resolution** | 0.1-1 deg | 30-60 deg | Pixel | Full 3D |
| **Low Texture** | Good | Good | Poor | Good |
| **Clutter/Foliage** | Poor | Poor | Poor | Better (learned) |
| **Power** | 5-15W | <1W | 10-30W | 100-200W |
| **Cost** | $500-5K | $5-50 | $200-2K | GPU cost |
| **Certification** | Established | Established | Established | Novel (no standards) |

---

## Conclusions for Virabelo

### Use Case A: Geofence Generation (Offline)

**Recommended Approach:** ShapeR or similar learned reconstruction

**Rationale:**
- Latency not critical for post-processing
- Higher quality 3D reconstruction than real-time sensors
- Handles challenging environments where LIDAR struggles
- Single camera sufficient (vs multi-sensor payload)

### Use Case B: In-Flight Hazard Detection (Real-Time)

**Recommended Approach:** Traditional sensors (LIDAR preferred)

**Rationale:**
- ShapeR latency (~10,000x too slow) is fundamental architectural limitation
- Even optimized learned methods (Gaussian Splatting) struggle with <100ms
- Safety-critical application requires deterministic performance
- Consider ShapeR for non-safety path planning (longer horizon)

### Hybrid Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                    Virabelo Sensing Architecture                  │
├──────────────────────────────────────────────────────────────────┤
│                                                                   │
│  Layer 1: Immediate Safety (Real-time)                           │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │  LIDAR / Ultrasonic / Stereo                               │   │
│  │  - 10-30Hz update                                          │   │
│  │  - Reactive obstacle avoidance                             │   │
│  │  - Geofence boundary enforcement                           │   │
│  └───────────────────────────────────────────────────────────┘   │
│                                                                   │
│  Layer 2: Path Planning (Near-real-time)                         │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │  Visual SLAM (ORB-SLAM3)                                   │   │
│  │  - Sparse 3D map                                           │   │
│  │  - 5-10Hz update                                           │   │
│  │  - Local trajectory optimization                           │   │
│  └───────────────────────────────────────────────────────────┘   │
│                                                                   │
│  Layer 3: Environment Mapping (Offline/Background)               │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │  ShapeR / Learned Reconstruction                           │   │
│  │  - Dense 3D reconstruction                                 │   │
│  │  - Geofence generation                                     │   │
│  │  - Post-mission processing                                 │   │
│  └───────────────────────────────────────────────────────────┘   │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘
```

This layered approach leverages ShapeR's strengths (detailed reconstruction, occlusion handling, low-texture robustness) while using traditional sensors for safety-critical real-time functions.
