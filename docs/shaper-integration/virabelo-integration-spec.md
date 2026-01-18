# Virabelo ERPNext Integration Specification

**Document:** Integration Design for Site Survey Processing
**Platform:** ERPNext/Frappe
**Module:** Virabelo Flight Operations

---

## Overview

This document specifies how ShapeR-based geofence generation integrates with the Virabelo ERPNext architecture.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    Virabelo ERPNext Architecture                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Existing Doctypes:                 New Doctype:                            │
│  ┌──────────┐  ┌──────────┐        ┌────────────────────┐                  │
│  │   Site   │  │ Mission  │        │ Site Survey        │                  │
│  │          │◄─┤          │        │ Processing         │                  │
│  └────┬─────┘  └────┬─────┘        └─────────┬──────────┘                  │
│       │             │                        │                              │
│       │             │                        │                              │
│       ▼             ▼                        ▼                              │
│  ┌──────────┐  ┌──────────┐        ┌────────────────────┐                  │
│  │ Geofence │  │ Flight   │        │ Background Job     │                  │
│  │ (child)  │  │ Operation│        │ (ShapeR + COLMAP)  │                  │
│  └──────────┘  └──────────┘        └────────────────────┘                  │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## New Doctype: Site Survey Processing

### Schema Definition

```python
# virabelo/flight_ops/doctype/site_survey_processing/site_survey_processing.json

{
    "doctype": "DocType",
    "name": "Site Survey Processing",
    "module": "Flight Ops",
    "naming_rule": "Expression",
    "autoname": "SSP-.YYYY.-.#####",
    "fields": [
        # === Survey Input ===
        {
            "fieldname": "site",
            "fieldtype": "Link",
            "options": "Site",
            "label": "Target Site",
            "reqd": 1
        },
        {
            "fieldname": "survey_video",
            "fieldtype": "Attach",
            "label": "Survey Video",
            "reqd": 1,
            "description": "MP4/MOV from drone camera"
        },
        {
            "fieldname": "flight_log",
            "fieldtype": "Attach",
            "label": "Flight Log",
            "description": "CSV/TXT with GPS timestamps"
        },
        {
            "fieldname": "reference_point",
            "fieldtype": "Geolocation",
            "label": "Reference Point",
            "description": "Lat/Lon for coordinate transform"
        },

        # === Processing Configuration ===
        {
            "fieldname": "section_config",
            "fieldtype": "Section Break",
            "label": "Processing Configuration"
        },
        {
            "fieldname": "processing_quality",
            "fieldtype": "Select",
            "options": "Speed\nBalance\nQuality",
            "default": "Balance",
            "label": "Processing Quality"
        },
        {
            "fieldname": "safety_buffer_m",
            "fieldtype": "Float",
            "default": 2.0,
            "label": "Safety Buffer (meters)"
        },
        {
            "fieldname": "auto_import_geofences",
            "fieldtype": "Check",
            "default": 1,
            "label": "Auto-Import Geofences to Site"
        },

        # === Processing Status ===
        {
            "fieldname": "section_status",
            "fieldtype": "Section Break",
            "label": "Processing Status"
        },
        {
            "fieldname": "status",
            "fieldtype": "Select",
            "options": "Draft\nQueued\nExtracting Frames\nRunning SLAM\nReconstructing\nGenerating Geofences\nCompleted\nFailed",
            "default": "Draft",
            "label": "Status",
            "read_only": 1
        },
        {
            "fieldname": "progress_percent",
            "fieldtype": "Percent",
            "label": "Progress",
            "read_only": 1
        },
        {
            "fieldname": "error_message",
            "fieldtype": "Small Text",
            "label": "Error Message",
            "read_only": 1
        },

        # === Output ===
        {
            "fieldname": "section_output",
            "fieldtype": "Section Break",
            "label": "Output"
        },
        {
            "fieldname": "detected_obstacles",
            "fieldtype": "Int",
            "label": "Detected Obstacles",
            "read_only": 1
        },
        {
            "fieldname": "output_geojson",
            "fieldtype": "Attach",
            "label": "Output GeoJSON",
            "read_only": 1
        },
        {
            "fieldname": "output_kml",
            "fieldtype": "Attach",
            "label": "Output KML",
            "read_only": 1
        },
        {
            "fieldname": "processing_log",
            "fieldtype": "Text",
            "label": "Processing Log",
            "read_only": 1
        },

        # === Child Table: Reconstructed Obstacles ===
        {
            "fieldname": "obstacles",
            "fieldtype": "Table",
            "options": "Survey Obstacle",
            "label": "Reconstructed Obstacles"
        }
    ],
    "permissions": [
        {"role": "Flight Ops Manager", "read": 1, "write": 1, "create": 1},
        {"role": "Pilot", "read": 1}
    ]
}
```

### Child Doctype: Survey Obstacle

```python
# virabelo/flight_ops/doctype/survey_obstacle/survey_obstacle.json

{
    "doctype": "DocType",
    "name": "Survey Obstacle",
    "istable": 1,
    "fields": [
        {
            "fieldname": "obstacle_name",
            "fieldtype": "Data",
            "label": "Name"
        },
        {
            "fieldname": "category",
            "fieldtype": "Select",
            "options": "Building\nTower\nTree\nPower Line\nVehicle\nOther",
            "label": "Category"
        },
        {
            "fieldname": "mesh_file",
            "fieldtype": "Attach",
            "label": "3D Mesh (GLB)"
        },
        {
            "fieldname": "footprint_area_m2",
            "fieldtype": "Float",
            "label": "Footprint Area (m²)"
        },
        {
            "fieldname": "height_m",
            "fieldtype": "Float",
            "label": "Height (m)"
        },
        {
            "fieldname": "confidence",
            "fieldtype": "Percent",
            "label": "Confidence"
        },
        {
            "fieldname": "imported_to_site",
            "fieldtype": "Check",
            "label": "Imported to Site"
        }
    ]
}
```

---

## Workflow State Machine

```
                    ┌─────────┐
                    │  Draft  │
                    └────┬────┘
                         │ submit()
                         ▼
                    ┌─────────┐
                    │ Queued  │
                    └────┬────┘
                         │ background_job_start
                         ▼
              ┌──────────────────────┐
              │ Extracting Frames    │
              └──────────┬───────────┘
                         │
                         ▼
              ┌──────────────────────┐
              │ Running SLAM         │
              └──────────┬───────────┘
                         │
                         ▼
              ┌──────────────────────┐
              │ Reconstructing       │
              └──────────┬───────────┘
                         │
                         ▼
              ┌──────────────────────┐
              │ Generating Geofences │
              └──────────┬───────────┘
                         │
           ┌─────────────┴─────────────┐
           │                           │
           ▼                           ▼
      ┌─────────┐                 ┌─────────┐
      │Completed│                 │ Failed  │
      └─────────┘                 └─────────┘
```

---

## Backend Processing

### Controller Class

```python
# virabelo/flight_ops/doctype/site_survey_processing/site_survey_processing.py

import frappe
from frappe.model.document import Document
from frappe.utils.background_jobs import enqueue

class SiteSurveyProcessing(Document):
    def validate(self):
        if not self.reference_point and self.site:
            # Auto-populate from Site if available
            site = frappe.get_doc("Site", self.site)
            if site.location:
                self.reference_point = site.location

    def on_submit(self):
        self.status = "Queued"
        self.save()

        # Enqueue background processing
        enqueue(
            "virabelo.flight_ops.tasks.process_survey",
            queue="long",
            timeout=3600,  # 1 hour max
            doc_name=self.name,
        )

    def update_progress(self, status, progress, log_message=None):
        """Update processing status (called from background job)."""
        self.status = status
        self.progress_percent = progress
        if log_message:
            self.processing_log = (self.processing_log or "") + f"\n{log_message}"
        self.save(ignore_permissions=True)
        frappe.db.commit()

    def mark_completed(self, geojson_path, kml_path, obstacles):
        """Mark processing as complete and optionally import geofences."""
        self.status = "Completed"
        self.progress_percent = 100
        self.output_geojson = geojson_path
        self.output_kml = kml_path
        self.detected_obstacles = len(obstacles)

        for obs in obstacles:
            self.append("obstacles", obs)

        if self.auto_import_geofences:
            self.import_geofences_to_site()

        self.save(ignore_permissions=True)
        frappe.db.commit()

    def mark_failed(self, error_message):
        """Mark processing as failed."""
        self.status = "Failed"
        self.error_message = error_message
        self.save(ignore_permissions=True)
        frappe.db.commit()

    def import_geofences_to_site(self):
        """Import detected obstacles as geofences to linked Site."""
        import json

        site = frappe.get_doc("Site", self.site)

        with open(frappe.get_site_path(self.output_geojson)) as f:
            geojson = json.load(f)

        for feature in geojson["features"]:
            site.append("geofences", {
                "geofence_name": feature["properties"]["name"],
                "geofence_type": "Keep Out",
                "geometry": json.dumps(feature["geometry"]),
                "min_altitude_m": feature["properties"].get("min_altitude_m", 0),
                "max_altitude_m": feature["properties"].get("max_altitude_m", 120),
                "source": f"Survey: {self.name}",
            })

        site.save()

        # Mark obstacles as imported
        for obs in self.obstacles:
            obs.imported_to_site = 1
        self.save(ignore_permissions=True)
```

### Background Task

```python
# virabelo/flight_ops/tasks.py

import frappe
from pathlib import Path
import subprocess
import tempfile

def process_survey(doc_name):
    """
    Background job to process survey video through COLMAP + ShapeR pipeline.
    """
    doc = frappe.get_doc("Site Survey Processing", doc_name)

    try:
        with tempfile.TemporaryDirectory() as tmpdir:
            tmpdir = Path(tmpdir)

            # Stage 1: Extract frames
            doc.update_progress("Extracting Frames", 10, "Starting frame extraction...")
            frames_dir = extract_frames(doc.survey_video, tmpdir)
            doc.update_progress("Extracting Frames", 20, f"Extracted {len(list(frames_dir.glob('*.jpg')))} frames")

            # Stage 2: Run COLMAP
            doc.update_progress("Running SLAM", 25, "Starting COLMAP reconstruction...")
            colmap_dir = run_colmap(frames_dir, tmpdir)
            doc.update_progress("Running SLAM", 50, "COLMAP completed")

            # Stage 3: Detect obstacles
            doc.update_progress("Reconstructing", 55, "Detecting obstacles in point cloud...")
            obstacles = detect_obstacles(colmap_dir)
            doc.update_progress("Reconstructing", 60, f"Detected {len(obstacles)} obstacles")

            # Stage 4: Run ShapeR on each obstacle
            meshes = []
            for i, obs in enumerate(obstacles):
                progress = 60 + (i / len(obstacles)) * 25
                doc.update_progress("Reconstructing", progress, f"Reconstructing obstacle {i+1}/{len(obstacles)}...")

                pkl_path = prepare_shaper_input(colmap_dir, frames_dir, obs, tmpdir)
                mesh_path = run_shaper_inference(pkl_path, doc.processing_quality, tmpdir)
                meshes.append((obs, mesh_path))

            doc.update_progress("Reconstructing", 85, "All obstacles reconstructed")

            # Stage 5: Generate geofences
            doc.update_progress("Generating Geofences", 90, "Converting meshes to geofences...")
            reference_latlon = parse_geolocation(doc.reference_point)
            geojson_path, kml_path, obstacle_data = generate_geofences(
                meshes,
                reference_latlon,
                doc.safety_buffer_m,
                tmpdir,
            )

            # Save outputs to Frappe file system
            final_geojson = save_output_file(geojson_path, doc_name, "geofences.geojson")
            final_kml = save_output_file(kml_path, doc_name, "geofences.kml")

            # Save mesh files
            for obs_data in obstacle_data:
                if obs_data.get("mesh_file"):
                    obs_data["mesh_file"] = save_output_file(
                        obs_data["mesh_file"],
                        doc_name,
                        f"{obs_data['obstacle_name']}.glb"
                    )

            doc.mark_completed(final_geojson, final_kml, obstacle_data)

    except Exception as e:
        frappe.log_error(f"Survey processing failed: {str(e)}", "Site Survey Processing")
        doc.mark_failed(str(e))


def extract_frames(video_path, output_dir):
    """Extract frames from video using FFmpeg."""
    frames_dir = output_dir / "frames"
    frames_dir.mkdir()

    video_file = frappe.get_site_path(video_path)

    subprocess.run([
        "ffmpeg", "-i", video_file,
        "-vf", "fps=2",  # 2 frames per second
        str(frames_dir / "frame_%04d.jpg")
    ], check=True)

    return frames_dir


def run_colmap(frames_dir, output_dir):
    """Run COLMAP SfM pipeline."""
    colmap_dir = output_dir / "colmap"
    colmap_dir.mkdir()

    db_path = colmap_dir / "database.db"
    sparse_dir = colmap_dir / "sparse"
    sparse_dir.mkdir()

    # Feature extraction
    subprocess.run([
        "colmap", "feature_extractor",
        "--database_path", str(db_path),
        "--image_path", str(frames_dir),
        "--ImageReader.camera_model", "OPENCV",
    ], check=True)

    # Matching
    subprocess.run([
        "colmap", "exhaustive_matcher",
        "--database_path", str(db_path),
    ], check=True)

    # Mapping
    subprocess.run([
        "colmap", "mapper",
        "--database_path", str(db_path),
        "--image_path", str(frames_dir),
        "--output_path", str(sparse_dir),
    ], check=True)

    return colmap_dir


def detect_obstacles(colmap_dir):
    """Detect individual obstacles in COLMAP point cloud using clustering."""
    from sklearn.cluster import DBSCAN
    import numpy as np

    points = read_colmap_points(colmap_dir / "sparse/0/points3D.bin")

    # DBSCAN clustering
    clustering = DBSCAN(eps=1.0, min_samples=50).fit(points)

    obstacles = []
    for label in set(clustering.labels_):
        if label == -1:  # Noise
            continue

        mask = clustering.labels_ == label
        cluster_points = points[mask]

        # Compute bounding box
        min_pt = cluster_points.min(axis=0)
        max_pt = cluster_points.max(axis=0)

        obstacles.append({
            "label": label,
            "bounds": np.array([min_pt, max_pt]),
            "center": (min_pt + max_pt) / 2,
            "num_points": len(cluster_points),
        })

    return obstacles


# Additional helper functions would be implemented similarly...
```

---

## API Endpoints

### REST API

```python
# virabelo/flight_ops/api.py

import frappe
from frappe import _

@frappe.whitelist()
def submit_survey(site, video_file, flight_log=None, reference_point=None, quality="Balance"):
    """
    API endpoint to submit a new survey for processing.

    Args:
        site: Site doctype name
        video_file: File path or URL to survey video
        flight_log: Optional flight log file
        reference_point: Optional lat/lon string
        quality: Processing quality (Speed/Balance/Quality)

    Returns:
        dict: {name: doc_name, status: "Queued"}
    """
    doc = frappe.new_doc("Site Survey Processing")
    doc.site = site
    doc.survey_video = video_file
    doc.flight_log = flight_log
    doc.reference_point = reference_point
    doc.processing_quality = quality
    doc.insert()
    doc.submit()

    return {"name": doc.name, "status": doc.status}


@frappe.whitelist()
def get_survey_status(doc_name):
    """
    Get current status of survey processing.

    Returns:
        dict: {status, progress_percent, detected_obstacles, error_message}
    """
    doc = frappe.get_doc("Site Survey Processing", doc_name)
    return {
        "status": doc.status,
        "progress_percent": doc.progress_percent,
        "detected_obstacles": doc.detected_obstacles,
        "error_message": doc.error_message,
    }


@frappe.whitelist()
def get_geofences(doc_name, format="geojson"):
    """
    Download generated geofences.

    Args:
        doc_name: Site Survey Processing name
        format: "geojson" or "kml"

    Returns:
        File content
    """
    doc = frappe.get_doc("Site Survey Processing", doc_name)

    if doc.status != "Completed":
        frappe.throw(_("Survey processing not complete"))

    file_path = doc.output_geojson if format == "geojson" else doc.output_kml

    with open(frappe.get_site_path(file_path)) as f:
        return f.read()
```

### Webhook for External Integration

```python
@frappe.whitelist(allow_guest=True)
def survey_webhook(site, video_url, callback_url, api_key):
    """
    Webhook endpoint for external systems to submit surveys.

    Sends POST to callback_url when processing completes.
    """
    # Validate API key
    if not validate_api_key(api_key):
        frappe.throw(_("Invalid API key"), frappe.AuthenticationError)

    # Download video to temporary location
    video_file = download_video(video_url)

    # Submit survey
    result = submit_survey(site, video_file)

    # Register callback
    frappe.cache().hset(
        "survey_callbacks",
        result["name"],
        callback_url
    )

    return result
```

---

## Frontend Components

### Survey Upload Form (Vue.js)

```vue
<!-- virabelo/flight_ops/page/survey_upload/survey_upload.vue -->

<template>
  <div class="survey-upload">
    <h2>Upload Site Survey</h2>

    <div class="form-group">
      <label>Target Site</label>
      <frappe-control
        type="Link"
        :options="'Site'"
        v-model="form.site"
      />
    </div>

    <div class="form-group">
      <label>Survey Video</label>
      <input
        type="file"
        accept="video/mp4,video/quicktime"
        @change="handleVideoUpload"
      />
      <div v-if="uploadProgress > 0" class="progress">
        <div :style="{width: uploadProgress + '%'}"></div>
      </div>
    </div>

    <div class="form-group">
      <label>Processing Quality</label>
      <select v-model="form.quality">
        <option value="Speed">Speed (Fastest, Lower Quality)</option>
        <option value="Balance">Balance (Recommended)</option>
        <option value="Quality">Quality (Slowest, Best Quality)</option>
      </select>
    </div>

    <div class="form-group">
      <label>Safety Buffer (meters)</label>
      <input type="number" v-model="form.safety_buffer" min="0" step="0.5" />
    </div>

    <button @click="submitSurvey" :disabled="!canSubmit">
      Start Processing
    </button>

    <div v-if="processingDoc" class="status-panel">
      <h3>Processing Status</h3>
      <div class="status">{{ processingDoc.status }}</div>
      <div class="progress-bar">
        <div :style="{width: processingDoc.progress_percent + '%'}"></div>
      </div>
      <div v-if="processingDoc.status === 'Completed'">
        <p>Detected {{ processingDoc.detected_obstacles }} obstacles</p>
        <button @click="downloadGeofences('geojson')">Download GeoJSON</button>
        <button @click="downloadGeofences('kml')">Download KML</button>
      </div>
      <div v-if="processingDoc.status === 'Failed'" class="error">
        {{ processingDoc.error_message }}
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      form: {
        site: null,
        video: null,
        quality: 'Balance',
        safety_buffer: 2.0,
      },
      uploadProgress: 0,
      processingDoc: null,
      pollInterval: null,
    };
  },
  computed: {
    canSubmit() {
      return this.form.site && this.form.video;
    },
  },
  methods: {
    async handleVideoUpload(event) {
      const file = event.target.files[0];
      // Upload to Frappe file system with progress tracking
      this.form.video = await this.uploadFile(file);
    },
    async submitSurvey() {
      const result = await frappe.call({
        method: 'virabelo.flight_ops.api.submit_survey',
        args: {
          site: this.form.site,
          video_file: this.form.video,
          quality: this.form.quality,
        },
      });
      this.processingDoc = result.message;
      this.startPolling();
    },
    startPolling() {
      this.pollInterval = setInterval(async () => {
        const status = await frappe.call({
          method: 'virabelo.flight_ops.api.get_survey_status',
          args: { doc_name: this.processingDoc.name },
        });
        this.processingDoc = { ...this.processingDoc, ...status.message };

        if (['Completed', 'Failed'].includes(status.message.status)) {
          clearInterval(this.pollInterval);
        }
      }, 5000);
    },
  },
};
</script>
```

---

## Storage Considerations

### File Storage

| File Type | Size Range | Storage Location | Retention |
|-----------|------------|------------------|-----------|
| Survey video | 100MB - 5GB | S3/MinIO | 30 days |
| Extracted frames | 50MB - 500MB | Temp | Delete after processing |
| COLMAP output | 10MB - 100MB | Temp | Delete after processing |
| GLB meshes | 1MB - 50MB | Permanent files | Permanent |
| GeoJSON/KML | <1MB | Permanent files | Permanent |

### Database Size

| Table | Rows per Survey | Row Size | Total per Survey |
|-------|-----------------|----------|------------------|
| Site Survey Processing | 1 | ~5KB | 5KB |
| Survey Obstacle | 5-50 | ~1KB | 5-50KB |

Estimated database growth: ~50KB per survey

---

## Security Considerations

1. **File Upload Validation:** Verify video file type and size limits
2. **Processing Isolation:** Run COLMAP/ShapeR in sandboxed containers
3. **API Authentication:** Require valid Frappe session or API key
4. **Output Sanitization:** Validate GeoJSON before storing
5. **Resource Limits:** Cap concurrent processing jobs per tenant

---

## Deployment Requirements

### System Dependencies

```bash
# Required packages
apt-get install ffmpeg colmap

# Python dependencies (add to requirements.txt)
trimesh>=3.9.0
shapely>=1.8.0
pyproj>=3.0.0
scikit-learn>=0.24.0
```

### GPU Requirements

For ShapeR inference (optional - can use cloud GPU):
- NVIDIA GPU with 12GB+ VRAM
- CUDA 11.7+
- PyTorch 2.0+

### Background Worker Configuration

```python
# site_config.json
{
    "background_workers": 2,
    "gunicorn_workers": 4,
    "redis_queue": "redis://localhost:6379/1"
}
```

Recommend dedicated worker for `long` queue to handle survey processing.
