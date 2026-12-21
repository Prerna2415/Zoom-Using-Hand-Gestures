# Gesture-Controlled Image Zoom

Gesture-Controlled Image Zoom is a real-time computer vision app that lets you resize an image with both hands, without a mouse, keyboard or touchscreen. It reads a live 1280×720 webcam feed and uses cvzone's HandDetector (built on MediaPipe Hands) to track both hands. When each hand holds up only the thumb and index finger, the app records the distance between the two hand centers as a reference. Moving your hands apart enlarges the image and bringing them together shrinks it. The image is overlaid on the video feed and stays centered between your hands, so you can move it around as you zoom.

**Tech stack:** Python, OpenCV, cvzone, MediaPipe

## How it works

1. Detect up to two hands in each webcam frame.
2. Check that both hands are making the zoom gesture (thumb + index finger up, other fingers down).
3. When the gesture starts, store the distance between the hand centers as the starting distance.
4. In each frame after that, scale the image by the change from the starting distance.
5. Draw the resized image centered on the midpoint between the hands.
6. Lower either hand or drop the gesture to reset.

## Requirements

- Python 3.9–3.12 (MediaPipe doesn't support every Python release)
- A working webcam

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/gesture-zoom.git
   cd gesture-zoom
   ```

2. (Optional, recommended) Create and activate a virtual environment:
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # macOS / Linux
   source venv/bin/activate
   ```

3. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
   Or install them directly:
   ```bash
   pip install opencv-python cvzone mediapipe
   ```

4. Put the image you want to zoom in the project folder as `one.jpg`, or change the file name in `main.py`.

## Usage

```bash
python main.py
```

- Hold **both hands** in front of the webcam.
- On each hand, raise only your **thumb and index finger**.
- **Move your hands apart** to zoom in and **bring them together** to zoom out.
- Move both hands to drag the image around.
- Press **`q`** to quit.

## Credits

Based on the tutorial by Problem Solve with Ridoy (YouTube: @problemsolvewithridoy).
