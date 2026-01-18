# ShapeR Architecture Analysis for Drone Applications

**Document:** Architecture Deep Dive
**Purpose:** Evaluate each ShapeR component for drone obstacle detection and geofence generation

---

## Overview

ShapeR follows a **multi-modal conditioning → generative model → mesh decoding** pipeline:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           ShapeR Architecture                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  INPUTS:                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │ Sparse SLAM  │  │  Multi-View  │  │   Camera     │  │    Text      │    │
│  │   Points     │  │   Images     │  │   Poses      │  │   Caption    │    │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘    │
│         │                  │                  │                 │            │
│         ▼                  ▼                  ▼                 ▼            │
│  ┌──────────────┐  ┌──────────────────────────────┐  ┌──────────────┐       │
│  │  PointCloud  │  │  DinoAndRayFeatureExtractor  │  │    T5/CLIP   │       │
│  │   Encoder    │  │  (DINOv2 + Plucker Rays)     │  │   Embedder   │       │
│  │ (Sparse Conv)│  └──────────────────────────────┘  └──────────────┘       │
│  └──────┬───────┘              │                            │               │
│         │                      │                            │               │
│         └──────────────────────┴────────────────────────────┘               │
│                                │                                             │
│                                ▼                                             │
│                    ┌───────────────────────┐                                │
│                    │  Flow Matching        │                                │
│                    │  Transformer          │                                │
│                    │  (Dual-Stream DiT)    │                                │
│                    └───────────┬───────────┘                                │
│                                │                                             │
│                                ▼                                             │
│                    ┌───────────────────────┐                                │
│                    │  VecSet Latent Codes  │                                │
│                    └───────────┬───────────┘                                │
│                                │                                             │
│                                ▼                                             │
│                    ┌───────────────────────┐                                │
│                    │  3D VAE Decoder       │                                │
│                    │  (UDF → Mesh)         │                                │
│                    └───────────┬───────────┘                                │
│                                │                                             │
│                                ▼                                             │
│  OUTPUT:           ┌───────────────────────┐                                │
│                    │  Metric 3D Mesh       │                                │
│                    │  (GLB format)         │                                │
│                    └───────────────────────┘                                │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Component Analysis

### 1. Flow Matching Denoiser (`model/flow_matching/shaper_denoiser.py`)

#### What It Does

The core generative model that produces VecSet latent codes from multi-modal conditioning. Uses a **rectified flow** formulation trained to predict velocity fields that transport noise to data.

```python
# Key class: ShapeRDenoiser
# Location: model/flow_matching/shaper_denoiser.py

class ShapeRDenoiser(torch.nn.Module):
    def __init__(self, config):
        # Initializes:
        # - PointCloudEncoder (sparse conv)
        # - DinoAndRayFeatureExtractor (image features)
        # - FlowMatchingTransformer (dual-stream DiT)
        # - Text projections (T5, CLIP)

    def infer_latents(self, batch, token_shape, num_steps=25):
        # ODE solver integrates from t=0 (noise) to t=1 (data)
        # Uses midpoint method with configurable steps (10, 25, 50)
```

#### Key Architecture Details

- **Dual-stream transformer** adapted from FLUX (black-forest-labs)
- **Sinusoidal timestep embeddings** (256-dim) injected via MLP
- **Double-stream blocks:** Cross-attention between latents and conditioning
- **Single-stream blocks:** Self-attention on combined features
- **Classifier-free guidance** support for quality-diversity tradeoff

#### Drone Applicability

| Aspect | Assessment | Notes |
|--------|------------|-------|
| **Obstacle Detection** | Partial | Can reconstruct isolated objects, not full scenes |
| **Speed** | Poor | ODE solving requires 10-50 forward passes |
| **Accuracy** | Good | Flow matching produces high-quality reconstructions |
| **Modification Effort** | High | Core architecture, not easily modified |

#### Modifications Needed for Drones

1. **Scene-level reconstruction:** Currently object-centric; would need multi-object attention
2. **Streaming inference:** Replace ODE solver with distillation for single-step inference
3. **Outdoor training:** Retrain on aerial/outdoor datasets

**Estimated Effort:** HIGH (3-6 months R&D)

---

### 2. 3D VAE Autoencoder (`model/vae3d/autoencoder.py`)

#### What It Does

Encodes point clouds to latent space and decodes latent codes to 3D meshes via Unsigned Distance Field (UDF) prediction.

```python
# Key class: MichelangeloLikeAutoencoder
# Location: model/vae3d/autoencoder.py

class MichelangeloLikeAutoencoder(AutoEncoder):
    # Encoder: SharpCoarseCrossAttentionEncoder
    #   - Perceiver-style cross-attention
    #   - Farthest Point Sampling (FPS) for variable tokens
    #   - Token scales: [64, 128, 256, 512, 1024, 2048, 4096]

    # Decoder: PerceiverCrossAttentionDecoder
    #   - Queries latent codes at 3D grid positions
    #   - Outputs UDF values for mesh extraction

    def extract_mesh(self, z, resolution=128):
        # Octree-based marching cubes at depth=8
        # Isosurface at UDF=0.375
        # Returns trimesh.Trimesh
```

#### Key Architecture Details

- **VecSet representation:** Learned set of 3D tokens, not fixed grid
- **UDF vs SDF:** Uses unsigned distance (better for thin structures)
- **Variable token count:** Training samples different token scales
- **Mesh extraction:** Marching cubes on octree grid

#### Drone Applicability

| Aspect | Assessment | Notes |
|--------|------------|-------|
| **Obstacle Shape** | Good | Handles complex geometries |
| **Terrain** | Unknown | Not designed for ground surfaces |
| **Power Lines** | Uncertain | Thin structures may be challenging |
| **Modification Effort** | Medium | Decoder is modular |

#### Modifications Needed for Drones

1. **Output format:** Add geofence polygon export alongside mesh
2. **Scale handling:** Ensure metric accuracy for large outdoor structures
3. **Terrain mode:** Potentially add ground plane constraint

**Estimated Effort:** MEDIUM (1-2 months)

---

### 3. Point Cloud Encoder (`model/pointcloud_encoder.py`)

#### What It Does

Converts sparse 3D points to dense feature representations using sparse 3D convolutions (TorchSparse).

```python
# Key class: PointCloudEncoder
# Location: model/pointcloud_encoder.py

class PointCloudEncoder(nn.Module):
    def __init__(self, config):
        # ResNet3D-style architecture with sparse convolutions
        # Stem: 7x7 kernel sparse conv + residual block
        # Down blocks: Stride-2 convolutions
        # Bottleneck: 2-layer MLP

    def forward(self, sparse_tensor):
        # Input: SparseTensor (coords, features)
        # Output: Context features [B, max_points, d_model]
        #         Mask tensor for attention
```

#### Key Architecture Details

- **TorchSparse backend:** Efficient sparse convolutions
- **Fourier coordinate encoding:** 10 bands for position augmentation
- **Voxelization:** Points discretized to `num_bins` grid (configurable)
- **Variable point count:** Handles different density inputs

#### Drone Applicability

| Aspect | Assessment | Notes |
|--------|------------|-------|
| **SLAM Integration** | Good | Designed for sparse SLAM points |
| **Point Density** | Flexible | Handles varying density |
| **Outdoor Scale** | Unknown | Tested on room-scale objects |
| **Modification Effort** | Low | Drop-in replacement possible |

#### Modifications Needed for Drones

1. **Coordinate scaling:** Adjust `num_bins` for larger outdoor scenes
2. **Point filtering:** Add outlier rejection for noisy SLAM
3. **COLMAP compatibility:** Ensure input format matches COLMAP output

**Estimated Effort:** LOW (1-2 weeks)

---

### 4. DINO + Ray Feature Extractor (`model/dino_and_ray_feature_extractor.py`)

#### What It Does

Extracts visual features from multi-view images using DINOv2 backbone with Plucker ray coordinate injection for camera awareness.

```python
# Key class: DinoAndRayFeatureExtractor
# Location: model/dino_and_ray_feature_extractor.py

@dataclass
class DinoAndRayFeatureExtractor(torch.nn.Module):
    backbone_arch: str = "vits14_reg"  # or "vitl14_reg" for giant model
    freeze: bool = True
    patchified_grid_size: int = 32  # 32x32 = 1024 tokens per image

    def forward(self, imgs, camera_to_world, camera_intrinsics, masks, boxes):
        # 1. Normalize images with ImageNet stats
        # 2. Compute Plucker ray coordinates from camera params
        # 3. Extract DINOv2 features (frozen backbone)
        # 4. Concatenate DINO + Plucker features
        # 5. Optionally inject projection masks
        # Returns: [B, num_views, H*W+1, feat_dim] feature tokens
```

#### Plucker Ray Encoding

The Plucker parameterization encodes camera rays as 6D vectors (direction + moment):

```python
# From preprocessing/ray_utils.py
def get_image_ray_plucker(camera_to_world, intrinsics, H, W):
    # For each pixel (u, v):
    #   ray_direction = R @ K_inv @ [u, v, 1]
    #   ray_moment = camera_position × ray_direction
    #   plucker = [direction, moment]  # 6D
```

This is **highly valuable** for drone applications because it provides explicit 3D geometric understanding to the visual features.

#### Drone Applicability

| Aspect | Assessment | Notes |
|--------|------------|-------|
| **Multi-camera** | Excellent | Designed for multi-view fusion |
| **Camera Awareness** | Excellent | Plucker rays encode geometry |
| **Outdoor Images** | Good | DINOv2 is general-purpose |
| **Modification Effort** | Low | Modular, reusable |

#### Modifications Needed for Drones

1. **Camera model:** Adapt from fisheye to DJI/GoPro models
2. **Resolution:** Adjust for higher-res drone cameras (4K vs 448x448)
3. **View selection:** Adapt clustering for drone flight paths

**Estimated Effort:** LOW (1-2 weeks)

---

### 5. Dataset and Data Loading (`dataset/shaper_dataset.py`)

#### What It Does

Loads preprocessed pickle files containing point clouds, images, camera parameters, and captions. Implements view selection strategies.

```python
# Key class: InferenceDataset
# Location: dataset/shaper_dataset.py

class InferenceDataset(torch.utils.data.Dataset):
    def __init__(self, config, paths, override_num_views=None):
        self.strategy = "cluster"  # or "last_n", "view_angle"

    def __getitem__(self, idx):
        # Load pickle file
        # Apply point cloud filtering (theta/phi thresholds)
        # Select views based on strategy
        # Rectify fisheye images
        # Crop and resize to DINO input size
        # Returns: dict with all preprocessed data
```

#### View Selection Strategies

| Strategy | Description | Drone Use Case |
|----------|-------------|----------------|
| `cluster` | K-means on camera positions | Survey with coverage diversity |
| `last_n` | Most recent N frames | Temporal consistency |
| `view_angle` | Hemisphere partitioning | Orbital survey patterns |

#### Input Data Format (Pickle)

```python
{
    # Point cloud
    'points_model': torch.Tensor,      # (N, 3) 3D points
    'bounds': torch.Tensor,             # (3,) bounding box half-extents
    'inv_dist_std': torch.Tensor,       # (N,) point uncertainty theta
    'dist_std': torch.Tensor,           # (N,) point uncertainty phi

    # Images (SLAM camera)
    'image_data': list,                 # JPEG-encoded images
    'Ts_camera_model': torch.Tensor,    # (num_views, 4, 4) extrinsics
    'camera_params': torch.Tensor,      # (num_views, 15) fisheye params

    # Optional RGB camera
    'rgb_image_data': list,
    'Ts_rgbCamera_model': torch.Tensor,
    'rgb_camera_params': torch.Tensor,

    # Metadata
    'caption': str,                     # Text description
    'T_model_world': torch.Tensor,      # (4, 4) to world coords

    # Ground truth (optional)
    'mesh_vertices': torch.Tensor,
    'mesh_faces': torch.Tensor,
}
```

#### Drone Applicability

| Aspect | Assessment | Notes |
|--------|------------|-------|
| **Data Format** | Adaptable | Pickle format is flexible |
| **View Selection** | Good | Strategies applicable to drones |
| **Camera Support** | Limited | Aria fisheye only, needs adaptation |
| **Modification Effort** | Medium | Need new preprocessing pipeline |

#### Modifications Needed for Drones

1. **COLMAP integration:** Convert COLMAP output to ShapeR pickle format
2. **Camera models:** Support DJI, GoPro intrinsics
3. **Scale handling:** Adjust normalization for outdoor scenes (>10m vs room-scale)
4. **Batch processing:** Process multiple objects from single survey

**Estimated Effort:** MEDIUM (2-3 weeks)

---

### 6. Preprocessing (`preprocessing/helper.py`)

#### What It Does

Fisheye rectification, camera projection, point cloud preprocessing, and image cropping/resizing.

```python
# Key functions
# Location: preprocessing/helper.py

def rectify_images(images, masks, camera_params):
    # Convert Fisheye624 distortion to pinhole projection
    # Uses CameraTW class for camera model handling

def crop_and_resize(image, mask, camera_intrinsics, target_size=448):
    # Crop around object bounding box
    # Resize to DINO input size (448x448)
    # Update camera intrinsics accordingly

def project_point_to_image_with_distortion(points, T_camera, params, dims):
    # Project 3D points to 2D using FISHEYE624 model
    # Returns binary mask of projected points
```

#### Camera Model (FISHEYE624)

ShapeR uses Meta's Aria fisheye camera model with 15 parameters:
- Focal length (1 or 2 params)
- Principal point (2 params)
- Radial distortion (6 params)
- Tangential distortion (2 params)
- Thin prism distortion (4 params)

#### Drone Applicability

| Aspect | Assessment | Notes |
|--------|------------|-------|
| **DJI Cameras** | Not supported | Different distortion model |
| **GoPro** | Partially | Similar fisheye, different params |
| **Rectification Logic** | Reusable | Core math is camera-agnostic |
| **Modification Effort** | Medium | Need new camera model support |

#### Modifications Needed for Drones

1. **Camera model plugins:** Add DJI, GoPro, other drone camera support
2. **Lens profiles:** Build calibration database for common drones
3. **No-crop mode:** Support full-frame processing for scene reconstruction

**Estimated Effort:** MEDIUM (2-4 weeks)

---

### 7. Postprocessing (`postprocessing/helper.py`)

#### What It Does

Mesh cleanup (floating geometry removal) and visualization.

```python
# Key functions
# Location: postprocessing/helper.py

def remove_floating_geometry(mesh):
    # Split mesh into connected components
    # Keep components with >= 5% of largest component's faces
    # Concatenate qualifying components

def render_mesh_to_image(mesh, color, resolution=(512, 512)):
    # Render mesh using pyrender (EGL/OSMesa backend)
    # Used for visualization only
```

#### Drone Applicability

| Aspect | Assessment | Notes |
|--------|------------|-------|
| **Mesh Cleanup** | Good | Applicable to obstacle meshes |
| **Visualization** | Limited | Not needed for geofence export |
| **Export Formats** | Needs extension | Add GeoJSON, KML output |
| **Modification Effort** | Low | Add new export functions |

#### Modifications Needed for Drones

1. **Geofence export:** Add mesh → 2D footprint → GeoJSON/KML pipeline
2. **Coordinate transform:** World coordinates to lat/lon
3. **Height encoding:** Extract obstacle heights for 3D geofences
4. **Simplification:** Aggressive mesh simplification for geofences

**Estimated Effort:** LOW (1-2 weeks)

---

## Summary: Modification Effort by Component

| Component | File | Drone Relevance | Modification Effort |
|-----------|------|-----------------|---------------------|
| Flow Matching Denoiser | `model/flow_matching/shaper_denoiser.py` | Core generation | HIGH (3-6 months) |
| 3D VAE Autoencoder | `model/vae3d/autoencoder.py` | Mesh output | MEDIUM (1-2 months) |
| Point Cloud Encoder | `model/pointcloud_encoder.py` | SLAM integration | LOW (1-2 weeks) |
| DINO + Ray Extractor | `model/dino_and_ray_feature_extractor.py` | Visual features | LOW (1-2 weeks) |
| Dataset/Data Loading | `dataset/shaper_dataset.py` | Data pipeline | MEDIUM (2-3 weeks) |
| Preprocessing | `preprocessing/helper.py` | Camera handling | MEDIUM (2-4 weeks) |
| Postprocessing | `postprocessing/helper.py` | Export pipeline | LOW (1-2 weeks) |

---

## Components Worth Adapting vs. Building Fresh

### Worth Adapting (Implement Inspired-By Versions)

| Component | Concept | Implementation Approach |
|-----------|---------|------------------------|
| **Plucker Ray Encoding** | Camera-aware visual features | Port `preprocessing/ray_utils.py` directly |
| **Sparse 3D Convolutions** | Efficient point cloud processing | Use TorchSparse with custom encoder |
| **View Selection Strategies** | Multi-view sampling | Adapt clustering for drone trajectories |
| **DINOv2 Features** | General-purpose visual features | Use directly (Apache 2.0 license) |

### Build From Scratch

| Component | Reason |
|-----------|--------|
| **Full Pipeline** | CC-BY-NC prevents commercial use of ShapeR code |
| **Generative Model** | Flow matching is overkill; consider direct regression |
| **Camera Models** | ShapeR's Aria-specific code not reusable |
| **Data Format** | Design for COLMAP/OpenSfM from start |

---

## Recommended Architecture for Drone Geofence System

Based on this analysis, a practical drone geofence system would:

```
Drone Survey Video
        │
        ▼
┌───────────────────────────────┐
│  COLMAP / ORB-SLAM3           │  ← Replace Aria MPS
│  (Structure from Motion)       │
└───────────────┬───────────────┘
                │
        ┌───────┴───────┐
        │               │
        ▼               ▼
┌──────────────┐ ┌──────────────┐
│ Sparse Points│ │ Posed Images │
└──────┬───────┘ └──────┬───────┘
        │               │
        └───────┬───────┘
                │
                ▼
┌───────────────────────────────┐
│  ShapeR-Inspired Reconstruction│  ← Adapt concepts, clean-room implement
│  - Sparse Conv Encoder        │
│  - DINOv2 + Plucker Features  │
│  - Simplified Decoder         │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│  Mesh → Geofence Pipeline      │  ← Build custom
│  - Footprint extraction       │
│  - Height encoding            │
│  - GeoJSON/KML export         │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│  Virabelo Integration          │  ← ERPNext/Frappe
│  - Site Survey Processing     │
│  - Mission Planning           │
└───────────────────────────────┘
```

This architecture leverages ShapeR's key innovations (Plucker rays, sparse convolutions, learned features) while avoiding license issues and unnecessary complexity.
