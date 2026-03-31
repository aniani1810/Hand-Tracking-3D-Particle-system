# Hand Tracking 3D Particles

A real-time, interactive 3D particle system built entirely within a single `index.html` file using **Three.js** and **MediaPipe Hands**. The application utilizes your device's webcam to track your hand gestures, mapping them to the dynamic scale and orientation of a 10000-particle cloud in 3D space.

## Features

- **No Build Tools Required**: Pure Vanilla Web API integration via pure CDN imports. Everything is self-contained in `index.html`.
- **MediaPipe Handpose Integration**: Detects your hand in real-time.
  - **Dynamic Scaling**: Analyzes "tension" (the distance between your wrist and fingertips). Opening your hand expands the particle system, while closing it into a fist shrinks it.
  - **Dynamic Orientation**: Tracks the position of your hand on screen and smoothly maps it to the 3D rotation of the entire particle system. Move your hand to the corners of the camera to tilt and pan the shape!
- **Three.js Particle WebGL**: Renders 10,000 dense points morphed using `TWEEN.js` matrix blending.
- **Glassmorphism UI**: Beautifully constructed, floating parameter panel with a minimize (▼) toggle for maximum immersion.
- **Shape Templates**: Morph the particles into various procedural forms:
  - `Hearts`
  - `Flowers`
  - `Saturn`
  - `Buddha` Silhouette
  - `Fireworks`
  - `Galaxy` (A milky-way inspired twin-arm spiral with a dense core)
- **Dynamic Recoloring**: Instantaneous `THREE.PointsMaterial` color updates via a native browser color picker.

## How It Works

1. The camera streams hidden frames dynamically via `@mediapipe/camera_utils`.
2. At 30 FPS, MediaPipe's underlying WASM framework processes hand landmark spatial data. 
3. The 21 nodes of the primary hand map its "tension state". By averaging absolute differences between the Wrist `0` node and the Fingertips `8, 12, 16, 20` nodes, we deduce an open-or-closed hand state smoothly.
4. The Wrist's `x` and `y` normalized coordinates dictate the target Eulerian rotation axes.
5. `requestAnimationFrame` continuously dampens a target scalar and target rotation angles using an interpolation function applied directly to `THREE.Points`.
6. `TWEEN.js` is used to blend point coordinates from one Float32Array shape to another, giving you seamless morphs when selecting a new template from the UI.

---

## Setup & Running the Project Locally

Because the browser's `navigator.mediaDevices.getUserMedia` requires a secure context (`HTTPS` or `localhost`), you cannot simply double click `index.html` via the `file://` protocol. Your browser will block webcam access.

To run the project, use a lightweight HTTP server in the repository directory.

### Requirements
You will need an environment capable of starting an arbitrary HTTP server. Python 3 is the most common approach. See `requirements.txt` for alternative Node.js solutions.

### Quick Start (Python)

1. Open a terminal and navigate to this directory (`hand-tracking-particles`).
2. Run the built-in Python HTTP server:
   ```bash
   python -m http.server 8000
   ```
3. Open your modern web browser (Chrome, Edge, Firefox) and navigate to:
   ```
   http://localhost:8000
   ```
4. Accept the browser prompt requesting camera permissions.

## Usage Guide

1. **Initialization**: Wait a few seconds for Mediapipe to load its WASM binaries in the background. A loading indicator at the bottom will vanish once hand-tracking begins.
2. **Gesture Controls**: 
   - Raise one hand into the camera frame.
   - **Scale**: Open your palm wide to expand the particles. Close your hand into a fist to shrink them.
   - **Rotate**: Move your hand left, right, up, and down across the camera frame to rotate the 3D shape in space.
3. **UI Controls**:
   - Use the **Shape Templates** buttons to smoothly morph the particles into different geometries like the `Galaxy` or `Saturn`.
   - Click the **Particle Color** input to change the global color of the glowing particles.
   - Click the **▼ / ▲** icon in the top right of the control panel to minimize it, giving you a full, unobstructed view of the visualization.
