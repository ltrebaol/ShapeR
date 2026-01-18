# Geofence Generation Pipeline Technical Specification

**Document:** Use Case A - Automated Geofence Generation from Survey Video
**Status:** Technical Specification for POC

---

## Overview

This document specifies a pipeline to automatically generate keep-out geofences from drone survey video using ShapeR-based 3D reconstruction.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                     Geofence Generation Pipeline                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐  │
│  │  Survey  │   │  SLAM/   │   │  ShapeR  │   │  Mesh to │   │ Virabelo │  │
│  │  Video   │──►│  SfM     │──►│  Recon   │──►│ Geofence │──►│  Import  │  │
│  │  (DJI)   │   │ (COLMAP) │   │          │   │          │   │          │  │
│  └──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘  │
│                                                                              │
│  Input: MP4     Output:        Output:        Output:        Output:        │
│  + GPS log      Points,        3D Meshes      GeoJSON/KML    Site record    │
│                 Poses          (GLB)          polygons       with geofences │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Stage 1: Input Acquisition

### Video Requirements

| Parameter | Requirement | Notes |
|-----------|-------------|-------|
| **Resolution** | Minimum 1080p, preferred 4K | Higher resolution improves reconstruction |
| **Frame rate** | 24-30 fps | Higher rates provide more view options |
| **Codec** | H.264/H.265 | Standard drone video codecs |
| **Duration** | 2-10 minutes per object | Longer for complex structures |
| **Coverage** | 360-degree orbit preferred | Minimum 180-degree arc |
| **Distance** | 5-20m from obstacles | Closer = more detail, farther = more context |

### Flight Patterns

```
Recommended Survey Patterns:

1. Orbital Survey (single obstacle)
   ┌─────────────────┐
   │    ●────●       │     ● = camera position
   │   ╱      ╲      │     ○ = obstacle
   │  ●   ○    ●     │
   │   ╲      ╱      │
   │    ●────●       │
   └─────────────────┘

2. Grid Survey (area coverage)
   ┌─────────────────┐
   │ ●──●──●──●──●   │
   │ │  │  │  │  │   │
   │ ●──●──●──●──●   │
   │ │  │  │  │  │   │
   │ ●──●──●──●──●   │
   └─────────────────┘

3. Corridor Survey (linear obstacles)
   ┌─────────────────┐
   │ ●──●──●──●──●   │
   │ ↑  ↑  ↑  ↑  ↑   │     (power lines, fences)
   │ ═══════════════ │
   │ ↑  ↑  ↑  ↑  ↑   │
   │ ●──●──●──●──●   │
   └─────────────────┘
```

### Metadata Requirements

| Data | Source | Format |
|------|--------|--------|
| **GPS positions** | Flight log | CSV with timestamps |
| **Gimbal angles** | Flight log | Pitch, roll, yaw |
| **Camera intrinsics** | Calibration | Focal length, principal point, distortion |
| **Reference point** | User input | Lat/lon for coordinate transform |

---

## Stage 2: SLAM / Structure from Motion

### Option A: COLMAP (Recommended for POC)

COLMAP provides robust SfM for general video inputs.

```bash
# Step 1: Extract frames
ffmpeg -i survey.mp4 -vf "fps=2" frames/frame_%04d.jpg

# Step 2: Feature extraction
colmap feature_extractor \
    --database_path database.db \
    --image_path frames/ \
    --ImageReader.camera_model OPENCV \
    --SiftExtraction.use_gpu 1

# Step 3: Feature matching
colmap exhaustive_matcher \
    --database_path database.db \
    --SiftMatching.use_gpu 1

# Step 4: Sparse reconstruction
colmap mapper \
    --database_path database.db \
    --image_path frames/ \
    --output_path sparse/

# Step 5: Dense reconstruction (optional, for comparison)
colmap image_undistorter \
    --image_path frames/ \
    --input_path sparse/0 \
    --output_path dense/

colmap patch_match_stereo \
    --workspace_path dense/

colmap stereo_fusion \
    --workspace_path dense/ \
    --output_path dense/fused.ply
```

### Option B: ORB-SLAM3 (For tighter SLAM integration)

ORB-SLAM3 provides real-time SLAM with loop closure.

```bash
# Using ROS wrapper
roslaunch orb_slam3_ros euroc_mono.launch

# Process video as ROS bag
rosbag play survey.bag --clock
```

### Output Format Conversion

Convert COLMAP/ORB-SLAM3 output to ShapeR pickle format:

```python
# colmap_to_shaper.py

import numpy as np
import pickle
from pathlib import Path
import cv2

def colmap_to_shaper_pickle(
    colmap_sparse_dir: Path,
    images_dir: Path,
    output_pkl: Path,
    object_bounds: np.ndarray,  # 3x2 array [[min_x, max_x], ...]
    caption: str = "surveyed obstacle"
):
    """
    Convert COLMAP sparse reconstruction to ShapeR pickle format.
    """
    # Load COLMAP outputs
    cameras = read_colmap_cameras(colmap_sparse_dir / "cameras.bin")
    images = read_colmap_images(colmap_sparse_dir / "images.bin")
    points3d = read_colmap_points3d(colmap_sparse_dir / "points3D.bin")

    # Extract 3D points
    points_model = np.array([p.xyz for p in points3d.values()])

    # Compute bounds
    bounds = np.max(np.abs(points_model), axis=0)

    # Select views (using ShapeR's clustering strategy)
    selected_images = select_views_cluster(images, num_views=16)

    # Load and process images
    image_data = []
    Ts_camera_model = []
    camera_params = []

    for img_id in selected_images:
        img_info = images[img_id]
        cam_info = cameras[img_info.camera_id]

        # Load image
        img_path = images_dir / img_info.name
        img = cv2.imread(str(img_path))
        _, encoded = cv2.imencode('.jpg', img)
        image_data.append(encoded.tobytes())

        # Camera extrinsics (world to camera)
        R = img_info.qvec2rotmat()
        t = img_info.tvec
        T = np.eye(4)
        T[:3, :3] = R
        T[:3, 3] = t
        Ts_camera_model.append(np.linalg.inv(T))  # camera to world

        # Camera intrinsics (convert to ShapeR format)
        params = convert_colmap_to_shaper_intrinsics(cam_info)
        camera_params.append(params)

    # Build pickle dictionary
    pkl_data = {
        'points_model': torch.tensor(points_model, dtype=torch.float32),
        'bounds': torch.tensor(bounds, dtype=torch.float32),
        'inv_dist_std': torch.zeros(len(points_model)),  # No uncertainty from COLMAP
        'dist_std': torch.zeros(len(points_model)),

        'image_data': image_data,
        'Ts_camera_model': torch.tensor(np.stack(Ts_camera_model), dtype=torch.float32),
        'camera_params': torch.tensor(np.stack(camera_params), dtype=torch.float32),

        'caption': caption,
        'T_model_world': torch.eye(4),  # Identity for now, set from GPS later
    }

    with open(output_pkl, 'wb') as f:
        pickle.dump(pkl_data, f)

    return output_pkl
```

---

## Stage 3: ShapeR Reconstruction

### Input Preparation

```python
# prepare_survey_batch.py

from pathlib import Path
import subprocess

def prepare_survey_for_shaper(
    video_path: Path,
    gps_log_path: Path,
    output_dir: Path,
    reference_latlon: tuple,
):
    """
    Full pipeline from video to ShapeR-ready pickle files.
    """
    output_dir.mkdir(parents=True, exist_ok=True)

    # 1. Extract frames
    frames_dir = output_dir / "frames"
    frames_dir.mkdir(exist_ok=True)
    subprocess.run([
        "ffmpeg", "-i", str(video_path),
        "-vf", "fps=2",
        str(frames_dir / "frame_%04d.jpg")
    ])

    # 2. Run COLMAP
    colmap_dir = output_dir / "colmap"
    run_colmap_pipeline(frames_dir, colmap_dir)

    # 3. Detect objects in scene (bounding boxes)
    # For POC: manual annotation or simple clustering
    objects = detect_obstacles_in_pointcloud(
        colmap_dir / "sparse/0/points3D.bin"
    )

    # 4. Generate per-object pickle files
    pkl_files = []
    for i, obj_bounds in enumerate(objects):
        pkl_path = output_dir / f"obstacle_{i:03d}.pkl"
        colmap_to_shaper_pickle(
            colmap_sparse_dir=colmap_dir / "sparse/0",
            images_dir=frames_dir,
            output_pkl=pkl_path,
            object_bounds=obj_bounds,
            caption=f"obstacle {i}"
        )
        pkl_files.append(pkl_path)

    return pkl_files
```

### ShapeR Inference

```python
# run_shaper_batch.py

import torch
from pathlib import Path

def run_shaper_on_survey(
    pkl_files: list,
    output_dir: Path,
    config: str = "balance"
):
    """
    Run ShapeR inference on all detected obstacles.
    """
    from infer_shape import main as shaper_main

    output_dir.mkdir(parents=True, exist_ok=True)
    meshes = []

    for pkl_path in pkl_files:
        # Run ShapeR inference
        mesh_path = output_dir / f"{pkl_path.stem}.glb"

        # Call ShapeR (simplified - actual implementation uses argparse)
        shaper_main(
            input_pkl=str(pkl_path),
            config=config,
            output_dir=str(output_dir),
        )

        meshes.append(mesh_path)

    return meshes
```

---

## Stage 4: Mesh to Geofence Conversion

### Footprint Extraction

```python
# mesh_to_geofence.py

import trimesh
import numpy as np
from shapely.geometry import Polygon, MultiPolygon
from shapely.ops import unary_union
import json

def mesh_to_footprint(
    mesh_path: str,
    ground_height: float = 0.0,
    buffer_distance: float = 2.0,  # Safety margin in meters
    simplify_tolerance: float = 0.5,
) -> Polygon:
    """
    Extract 2D footprint polygon from 3D mesh.

    Args:
        mesh_path: Path to GLB/OBJ mesh file
        ground_height: Z coordinate of ground plane
        buffer_distance: Safety buffer around obstacle (meters)
        simplify_tolerance: Douglas-Peucker simplification tolerance

    Returns:
        Shapely Polygon representing obstacle footprint
    """
    # Load mesh
    mesh = trimesh.load(mesh_path)

    # Project vertices to XY plane
    vertices_2d = mesh.vertices[:, :2]

    # Compute convex hull (simple approach)
    from scipy.spatial import ConvexHull
    hull = ConvexHull(vertices_2d)
    hull_points = vertices_2d[hull.vertices]

    # Create polygon
    footprint = Polygon(hull_points)

    # Apply safety buffer
    buffered = footprint.buffer(buffer_distance)

    # Simplify for efficient storage
    simplified = buffered.simplify(simplify_tolerance)

    return simplified


def mesh_to_3d_geofence(
    mesh_path: str,
    ground_height: float = 0.0,
    ceiling_height: float = 120.0,  # FAA max altitude
    buffer_distance: float = 2.0,
    simplify_tolerance: float = 0.5,
) -> dict:
    """
    Extract 3D geofence volume from mesh.

    Returns dict with:
        - footprint: 2D polygon
        - min_height: Bottom of keep-out zone
        - max_height: Top of keep-out zone
    """
    mesh = trimesh.load(mesh_path)

    # Get footprint
    footprint = mesh_to_footprint(
        mesh_path, ground_height, buffer_distance, simplify_tolerance
    )

    # Get height bounds from mesh
    min_z = mesh.vertices[:, 2].min()
    max_z = mesh.vertices[:, 2].max()

    # Add vertical buffer
    vertical_buffer = 3.0  # meters above/below obstacle

    return {
        'footprint': footprint,
        'min_height': max(ground_height, min_z - vertical_buffer),
        'max_height': min(ceiling_height, max_z + vertical_buffer),
    }
```

### Coordinate Transformation

```python
# geo_transform.py

import pyproj
from shapely.geometry import Polygon, mapping
from shapely.ops import transform

def local_to_latlon(
    polygon: Polygon,
    reference_latlon: tuple,  # (lat, lon) of local origin
    reference_altitude: float = 0.0,
) -> Polygon:
    """
    Transform polygon from local ENU coordinates to lat/lon.

    Args:
        polygon: Shapely polygon in local East-North-Up meters
        reference_latlon: (latitude, longitude) of local coordinate origin
        reference_altitude: Altitude of local origin (meters MSL)

    Returns:
        Polygon in WGS84 lat/lon coordinates
    """
    lat_ref, lon_ref = reference_latlon

    # Create transformer: local ENU -> WGS84
    # Using pyproj for accurate transformation
    local_crs = pyproj.CRS.from_proj4(
        f"+proj=tmerc +lat_0={lat_ref} +lon_0={lon_ref} +k=1 +x_0=0 +y_0=0 +datum=WGS84"
    )
    wgs84 = pyproj.CRS("EPSG:4326")

    transformer = pyproj.Transformer.from_crs(
        local_crs, wgs84, always_xy=True
    )

    # Transform polygon
    def transform_coords(x, y):
        lon, lat = transformer.transform(x, y)
        return lon, lat

    return transform(transform_coords, polygon)
```

### GeoJSON Export

```python
# export_geojson.py

import json
from shapely.geometry import mapping

def export_geofences_geojson(
    geofences: list,  # List of dicts from mesh_to_3d_geofence
    reference_latlon: tuple,
    output_path: str,
    site_name: str = "Survey Site",
):
    """
    Export geofences as GeoJSON FeatureCollection.
    """
    features = []

    for i, gf in enumerate(geofences):
        # Transform to lat/lon
        polygon_latlon = local_to_latlon(gf['footprint'], reference_latlon)

        feature = {
            "type": "Feature",
            "id": f"obstacle_{i:03d}",
            "geometry": mapping(polygon_latlon),
            "properties": {
                "name": f"Obstacle {i+1}",
                "type": "keep_out",
                "min_altitude_m": gf['min_height'],
                "max_altitude_m": gf['max_height'],
                "buffer_m": 2.0,
                "source": "shaper_reconstruction",
                "confidence": 0.85,  # Estimated
            }
        }
        features.append(feature)

    geojson = {
        "type": "FeatureCollection",
        "name": site_name,
        "crs": {
            "type": "name",
            "properties": {"name": "urn:ogc:def:crs:OGC:1.3:CRS84"}
        },
        "features": features,
    }

    with open(output_path, 'w') as f:
        json.dump(geojson, f, indent=2)

    return output_path
```

### KML Export

```python
# export_kml.py

from lxml import etree

def export_geofences_kml(
    geofences: list,
    reference_latlon: tuple,
    output_path: str,
    site_name: str = "Survey Site",
):
    """
    Export geofences as KML for Google Earth / DJI compatibility.
    """
    kml = etree.Element("kml", xmlns="http://www.opengis.net/kml/2.2")
    document = etree.SubElement(kml, "Document")
    etree.SubElement(document, "name").text = site_name

    # Style for keep-out zones
    style = etree.SubElement(document, "Style", id="keepout")
    polystyle = etree.SubElement(style, "PolyStyle")
    etree.SubElement(polystyle, "color").text = "7f0000ff"  # Semi-transparent red
    etree.SubElement(polystyle, "outline").text = "1"

    for i, gf in enumerate(geofences):
        polygon_latlon = local_to_latlon(gf['footprint'], reference_latlon)

        placemark = etree.SubElement(document, "Placemark")
        etree.SubElement(placemark, "name").text = f"Obstacle {i+1}"
        etree.SubElement(placemark, "styleUrl").text = "#keepout"

        # Extended data for altitude
        extended = etree.SubElement(placemark, "ExtendedData")
        min_alt = etree.SubElement(extended, "Data", name="min_altitude")
        etree.SubElement(min_alt, "value").text = str(gf['min_height'])
        max_alt = etree.SubElement(extended, "Data", name="max_altitude")
        etree.SubElement(max_alt, "value").text = str(gf['max_height'])

        # Polygon geometry
        polygon = etree.SubElement(placemark, "Polygon")
        etree.SubElement(polygon, "altitudeMode").text = "relativeToGround"

        outer = etree.SubElement(polygon, "outerBoundaryIs")
        ring = etree.SubElement(outer, "LinearRing")

        coords = polygon_latlon.exterior.coords
        coord_str = " ".join(
            f"{lon},{lat},{gf['max_height']}"
            for lon, lat in coords
        )
        etree.SubElement(ring, "coordinates").text = coord_str

    tree = etree.ElementTree(kml)
    tree.write(output_path, pretty_print=True, xml_declaration=True)

    return output_path
```

---

## Stage 5: Virabelo Integration

See [virabelo-integration-spec.md](./virabelo-integration-spec.md) for detailed ERPNext integration.

### Quick Integration API

```python
# virabelo_api.py

import frappe
import json

def import_geofences_to_virabelo(
    geojson_path: str,
    site_name: str,
):
    """
    Import GeoJSON geofences into Virabelo Site doctype.
    """
    with open(geojson_path) as f:
        geojson = json.load(f)

    # Find or create Site
    if frappe.db.exists("Site", site_name):
        site = frappe.get_doc("Site", site_name)
    else:
        site = frappe.new_doc("Site")
        site.site_name = site_name

    # Add geofences to Site
    for feature in geojson['features']:
        site.append("geofences", {
            "name": feature['properties']['name'],
            "geofence_type": feature['properties']['type'],
            "geometry_json": json.dumps(feature['geometry']),
            "min_altitude": feature['properties']['min_altitude_m'],
            "max_altitude": feature['properties']['max_altitude_m'],
            "source": feature['properties']['source'],
        })

    site.save()
    frappe.db.commit()

    return site.name
```

---

## Sequence Diagram

```
┌──────┐     ┌──────┐     ┌──────┐     ┌──────┐     ┌──────┐     ┌─────────┐
│Pilot │     │ Drone│     │COLMAP│     │ShapeR│     │Export│     │Virabelo │
└──┬───┘     └──┬───┘     └──┬───┘     └──┬───┘     └──┬───┘     └────┬────┘
   │            │            │            │            │              │
   │ Fly survey │            │            │            │              │
   │───────────►│            │            │            │              │
   │            │            │            │            │              │
   │            │ Record video + GPS log  │            │              │
   │            │─────────────────────────│            │              │
   │            │            │            │            │              │
   │ Upload video            │            │            │              │
   │──────────────────────────────────────────────────────────────────►
   │            │            │            │            │              │
   │            │            │            │            │   Extract    │
   │            │            │            │            │   frames     │
   │            │            │◄───────────────────────────────────────│
   │            │            │            │            │              │
   │            │            │ SfM processing          │              │
   │            │            │──────────────────────►  │              │
   │            │            │            │            │              │
   │            │            │ Points + poses          │              │
   │            │            │───────────►│            │              │
   │            │            │            │            │              │
   │            │            │            │ 3D meshes  │              │
   │            │            │            │───────────►│              │
   │            │            │            │            │              │
   │            │            │            │            │ GeoJSON      │
   │            │            │            │            │─────────────►│
   │            │            │            │            │              │
   │            │            │            │            │              │ Store
   │            │            │            │            │              │ geofences
   │            │            │            │            │              │
   │ Confirmation            │            │            │              │
   │◄─────────────────────────────────────────────────────────────────│
   │            │            │            │            │              │
```

---

## Processing Time Estimates

| Stage | Duration | Notes |
|-------|----------|-------|
| Video upload | 1-5 min | Depends on file size, connection |
| Frame extraction | 30s-2min | FFmpeg, ~1000 frames |
| COLMAP feature extraction | 5-15 min | GPU-accelerated |
| COLMAP matching | 5-30 min | Depends on frame count |
| COLMAP mapping | 5-20 min | Sparse reconstruction |
| ShapeR inference (per object) | 15-30s | Balance config |
| Mesh to geofence | <5s | Per obstacle |
| GeoJSON/KML export | <1s | - |
| Virabelo import | <5s | Database write |

**Total for 5-minute survey, 5 obstacles:** ~30-60 minutes

---

## Error Handling

| Error | Detection | Recovery |
|-------|-----------|----------|
| COLMAP failure (sparse features) | No points output | Request better survey coverage |
| ShapeR failure (OOM) | CUDA OOM error | Reduce num_views or token_multiplier |
| Poor reconstruction | Low mesh quality | Flag for manual review |
| GPS sync failure | Large position errors | Use manual georeferencing |
| Invalid polygon | Self-intersection | Apply buffer then simplify |
