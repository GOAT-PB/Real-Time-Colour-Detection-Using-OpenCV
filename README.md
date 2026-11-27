# Real-Time Colour Detection Using OpenCV

A Python-based computer vision project that detects yellow objects in real time using a webcam, HSV colour space and OpenCV. The system highlights detected colour regions with a green bounding box.

## Features

- Real-time webcam capture
- BGR to HSV colour space conversion
- Colour detection using HSV thresholds
- Binary mask generation
- Automatic bounding box around detected yellow regions
- Press `Q` to exit

## Technologies Used

- Python 3.11
- OpenCV
- NumPy
- Pillow
- PyCharm

## Project Structure

```text
ColourDetection/
├── main.py
├── util.py
├── requirements.txt
└── README.md
```

## Installation

Open a terminal in the project directory and install the dependencies:

```bash
pip install -r requirements.txt
```

## Usage

Run the application:

```bash
python main.py
```

1. Allow the application to access your webcam.
2. Place a yellow object in front of the camera.
3. A green bounding box should appear around the detected colour region.
4. Press `Q` to close the application.

## How It Works

1. Capture frames from the webcam using OpenCV.
2. Convert each frame from BGR to HSV colour space.
3. Calculate the lower and upper HSV thresholds using `get_limits()`.
4. Generate a binary mask using `cv2.inRange()`.
5. Find the bounding box using Pillow.
6. Draw a rectangle around the detected region and display the frame.

## Applications

- Colour-based object tracking
- Industrial colour sorting prototypes
- Robotics and automation
- Computer vision learning

## Limitations

- Detection accuracy depends on lighting and camera quality.
- The current implementation targets yellow objects.
- Multiple yellow objects may be enclosed in a single bounding box.

## Future Improvements

- Support multiple colours simultaneously.
- Add individual object detection using contours.
- Add a colour selection interface.
- Improve detection under varying lighting conditions.

## Reference

This educational project follows a [Python and OpenCV colour detection tutorial](https://www.youtube.com/watch?v=aFNDh5k3SjU).
