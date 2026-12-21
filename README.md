# Zoom-Using-Hand-Gestures
Gesture-Controlled Image Zoom is a computer vision app that lets you zoom in and out of an image using only hand gestures, without a mouse, keyboard or touchscreen. It reads frames from a webcam, uses MediaPipe Hands to find 21 hand landmarks in real time, and measures the distance between the thumb and index fingertips. Spreading the fingers apart zooms in and pinching them together zooms out, and OpenCV resizes and overlays the image live on the video feed. Smoothing keeps the zoom from jittering, and clamping keeps the scale within limits.

Tech stack: Python, OpenCV, MediaPipe, NumPy
