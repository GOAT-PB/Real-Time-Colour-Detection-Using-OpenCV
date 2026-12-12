# ChromaVision

### Real-Time Color Detection Using OpenCV and HSV Color Segmentation

![Python](https://img.shields.io/badge/Python-3-blue) ![OpenCV](https://img.shields.io/badge/OpenCV-4.10-green) ![Computer Vision](https://img.shields.io/badge/Domain-Computer%20Vision-orange)

## Overview

ChromaVision is a webcam-based computer vision application that detects yellow regions in live video using HSV color thresholding and highlights the detected area with a green bounding box. It uses classical image processing rather than a trained machine learning model.

## Features

- Live webcam video processing
- BGR to HSV color conversion
- Configurable target color and hue tolerance
- Binary color masking
- Green bounding box visualization
- Keyboard-controlled exit

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application logic |
| OpenCV 4.10.0.84 | Video capture, color conversion, masking and visualization |
| NumPy 1.26.4 | HSV threshold arrays |
| Pillow 10.4.0 | Bounding box extraction from the binary mask |

## How It Works

```mermaid
flowchart TD
    A[Webcam input] --> B[Capture video frame]
    B --> C[Convert BGR to HSV]
    C --> D[Calculate target color limits]
    D --> E[Generate binary mask]
    E --> F[Extract bounding box]
    F --> G[Draw green rectangle if detected]
    G --> H[Display frame]
    H --> B
```

The default target is yellow, represented by `[0, 255, 255]` in BGR format. The utility function converts the target to HSV and calculates a hue tolerance of ±10, with saturation and value thresholds of 100–255. OpenCV generates a binary mask, and Pillow extracts a bounding box enclosing all matching pixels.

## Project Structure

```text
ChromaVision/
├── main.py           # Webcam capture and detection loop
├── util.py           # HSV threshold calculation
├── requirements.txt  # Dependencies
└── README.md         # Documentation
```

## Installation

Open a terminal in the project directory. Rename `requirements(2).txt` to `requirements.txt` if necessary.

```bash
python -m venv .venv
```

Activate on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Usage

```bash
python main.py
```

1. Allow webcam access if prompted.
2. Place a yellow object in front of the camera.
3. Observe the green bounding box around matching yellow regions.
4. Press `Q` to exit while the video window is focused.

## Customization

The target color is defined in `main.py`:

```python
yellow = [0, 255, 255]  # BGR
```

Other target colors can be explored by changing this value. Colors near the HSV hue boundary, such as red, require wraparound-aware threshold handling that the current implementation does not provide.

## Potential Applications

- Color-based object tracking prototypes
- Industrial color sorting experiments
- Robotics and computer vision education
- Visual inspection prototypes

## Current Limitations

- Lighting and camera settings can affect detection.
- Multiple matching regions are enclosed in one combined bounding box.
- The current code does not handle failed webcam frame reads explicitly.
- Hue wraparound is not handled.
- No quantitative detection accuracy has been established.

## Future Enhancements

- Interactive HSV threshold controls
- Multiple color detection
- Individual contour-based bounding boxes
- Webcam error handling
- Video file input and recording

## Developer

**Praveen Balaji K**

B.Tech – Artificial Intelligence and Data Science

## Attribution

If this implementation is adapted from an external tutorial or repository, retain the original author's credit and applicable license before publishing.
