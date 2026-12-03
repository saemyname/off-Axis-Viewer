https://saemyname.github.io/off-Axis-Viewer

# Off Axis Viewer

A real-time GLB viewer with head-tracked off-axis projection. The screen behaves as a window into the scene — as the viewer's head moves, the camera frustum shears to match, revealing parallax-correct angles of the loaded model.

## Features

- Head-tracked off-axis projection (MediaPipe + sheared frustum)
- Drag-and-drop GLB / glTF upload
- HDRI lighting via PMREM, AgX tone mapping
- Responsive sky-blue display box with auto-fit
- Default placeholder sphere before upload

## How It Works

**Off-axis projection.** The camera position offsets in world space based on your tracked head, and the projection frustum shears so the screen plane stays a fixed window into the scene. Camera doesn't rotate — only the frustum changes.

**Face tracking.** MediaPipe's `FaceLandmarker` runs on the webcam feed every frame. Face center and depth (from inter-eye distance) drive the camera offset, with exponential smoothing.

**IBL lighting.** HDRI → `PMREMGenerator` → `scene.environment`. Direct lights are minimal; the HDRI does the work. Pipeline matches Blender's Material Preview: linear shading → AgX → sRGB output.

**Model fitting.** Uniform scale `min(W/sx, H/sy, D/sz) · margin` fits the GLB into the box. The model is then translated by `−center · scale` so the scaled centroid lands at origin. The box itself sizes to the viewport at the screen plane and refits on resize.

## Usage

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000` in a Chromium browser, allow webcam access, and upload a `.glb`. A local server is required — `file://` blocks ES module imports and webcam.

## Default model

The eyewear frame that loads by default (`assets/frame-c-tortoise.glb`) is my own work: I designed and modelled it. It is not a commercial product.

## Stack

three.js 0.176 · MediaPipe Face Landmarker · AgX · HDRI from [Poly Haven](https://polyhaven.com)
