# Motion Detector

A simple Python program that uses your webcam and OpenCV to detect movement. It draws a green box around anything that moves.

## Uses

- Basic home or room monitoring
- Watching for movement at a door or desk
- Learning the basics of computer vision
- A starting point for projects such as alarms or motion-triggered recording

## How it works

1. Reads a frame from the webcam.
2. Converts it to grayscale and blurs it to reduce noise.
3. Compares it with the previous frame.
4. Marks the pixels that changed noticeably.
5. Finds the changed areas, ignoring very small ones.
6. Draws a box around each remaining area.

## Requirements

- Python 3
- A webcam
- OpenCV

## Installation

```bash
pip install opencv-python
```

## Usage

Save the code as `motion.py`, then run:

```bash
python motion.py
```

Press `q` while the video window is selected to quit.

## Troubleshooting

If the camera does not open on Windows, change `cv2.VideoCapture(0)` to `cv2.VideoCapture(0, cv2.CAP_DSHOW)`.

## Limitations

- Changes in lighting or moving the camera can be detected as motion.
- Very slow or small movements may be missed.
- It does not save video or send alerts.
