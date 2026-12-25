## Projects Directory

| # | Project Name | Tech Stack | Description | Notebook |
| :---: | :--- | :--- | :--- | :---: |
| 01 | Live Face Detection | Python, OpenCV | Real-time face detection using Haar Cascade (`haarcascade_frontalface_default.xml`), BGR to Grayscale conversion, dynamic bounding box rendering, and safe resource cleanup. | [View Project](01-opencv-live-face-detection.ipynb) |

# Project 01: Live Face Detection with OpenCV

## Objective
Implement a real-time face detection system using OpenCV, leveraging pre-trained Haar Cascade classifiers to detect frontal faces from a video capture stream, draw bounding boxes, and handle resource cleanup safely.

## Workflow and Architecture

1. **Model Loading:** Loads the pre-trained Haar Cascade XML file (`haarcascade_frontalface_default.xml`) via OpenCV's built-in cascade path.
2. **Webcam Initialization:** Opens the primary video capture stream (`cv.VideoCapture(0)`) and validates connection status.
3. **Frame-by-Frame Processing Loop (`while True`):**
   - Captures frames sequentially and verifies frame-read success (`ok`).
   - Converts BGR frames to Grayscale (`cv.cvtColor`) to optimize detection speed and reduce computational overhead.
   - Applies `detector.detectMultiScale()` with tuned parameters (`scaleFactor=1.1`, `minNeighbors=8`, `minSize=(20, 20)`) to extract face bounding box coordinates `(x, y, w, h)`.
   - Draws green rectangles (`cv.rectangle`) around detected facial regions.
4. **Display and Event Handling:** Renders the processed frame in a GUI window using `cv.imshow` and listens for keyboard interrupts (`Esc` key, ASCII code `27`) via `cv.waitKey(1)` to gracefully terminate the loop.
5. **Resource Release:** Releases the hardware camera stream (`camera.release()`) and destroys all active OpenCV highgui windows (`cv.destroyAllWindows()`).

## Skills and Technologies
- **Languages:** Python 3
- **Libraries:** OpenCV (`cv2`)
- **Algorithms:** Haar Cascade Classifier (Sliding Window & Object Detection)
- **Tools:** Jupyter Notebook, Git, GitHub

