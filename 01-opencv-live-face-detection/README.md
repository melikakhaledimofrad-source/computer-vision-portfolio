# Real-Time Face Detection with OpenCV

A real-time computer vision project that detects faces from a live webcam feed using OpenCV’s Haar Cascade classifier. The program continuously captures frames from the computer’s default webcam, converts each frame from BGR color to grayscale, and analyzes it to locate frontal faces. OpenCV’s pre-trained Haar Cascade model checks image regions at multiple scales and returns the coordinates of regions that are likely to contain faces. The program then draws a green bounding box around each detected face and displays the processed frame in a window, updating the result as new frames arrive. Face detection runs continuously until the user presses the Esc key, after which the webcam is released and the display window is closed. This project demonstrates essential computer vision tasks, including webcam access, image preprocessing, object detection, visualization, keyboard input, and resource cleanup. It detects the presence and location of faces, but it does not identify the people in the video. Detection results may vary depending on lighting, face angle, camera quality, and whether the face is partially covered.

<div align= "center">

https://github.com/user-attachments/assets/a1af1424-a102-44d9-b7a9-a53e706f71c5
</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Project Objectives](#project-objectives)
- [Features](#features)
- [Repository Structure](#repository-structure)
- [Technologies Used](#technologies-used)
- [How the Project Works](#how-the-project-works)
- [Detection Parameters](#detection-parameters)
- [Requirements](#requirements)
- [Installation](#installation)
- [Running the Project](#running-the-project)
- [Expected Output](#expected-output)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [Privacy](#privacy)
- [Possible Improvements](#possible-improvements)
- [Author](#author)
- [License](#license)

---

## Project Overview

This project detects faces in real time using a webcam and OpenCV. It loads OpenCV's pre-trained frontal-face Haar Cascade model, captures frames from the default camera, converts each frame to grayscale, and searches for faces at multiple scales.

When a face is detected, the program draws a green rectangle around it and displays the processed frame in a window. Pressing the `Esc` key stops the live loop and closes the camera and OpenCV windows.

This project demonstrates a basic computer-vision workflow, including model loading, webcam access, image preprocessing, face detection, visualization, keyboard input, and resource cleanup.

---

## Project Objectives

- Load a pre-trained Haar Cascade model provided by OpenCV.
- Capture video frames from a webcam.
- Convert color frames from BGR to grayscale.
- Detect faces in each frame using `detectMultiScale`.
- Draw bounding boxes around detected faces.
- Display the live detection result.
- Stop the program with the `Esc` key.
- Release the webcam and close OpenCV windows when the program ends.

---

## Features

- Real-time webcam frame processing.
- Frontal-face detection using OpenCV's Haar Cascade classifier.
- Grayscale preprocessing before detection.
- Multi-scale face detection.
- Green bounding boxes around detected faces.
- Webcam availability check before processing.
- Frame-reading error check during the live loop.
- Exit control using the `Esc` key.
- Camera and window cleanup after the loop.

---

## Repository Structure

    01-opencv-live-face-detection/
    ├── 01-opencv-live-face-detection.ipynb
    └── README.md

- `01-opencv-live-face-detection.ipynb` — Jupyter Notebook containing the project code.
- `README.md` — Documentation for this project.

---

## Technologies Used

- **Python**
- **OpenCV (`opencv-python`)**
- **Jupyter Notebook**
- **Haar Cascade Classifier**
- **Webcam**

---

## How the Project Works

### 1. Import OpenCV

The project imports OpenCV using the alias `cv`.

    import cv2 as cv

### 2. Locate and Load the Haar Cascade Model

OpenCV includes a directory containing pre-trained Haar Cascade models. This project uses the frontal-face model named `haarcascade_frontalface_default.xml`.

    path = cv.data.haarcascades + "haarcascade_frontalface_default.xml"
    detector = cv.CascadeClassifier(path)

The classifier is checked to make sure the model loaded successfully:

    if detector.empty():
        raise RuntimeError("The face detection model could not loaded!")

If the model cannot be loaded, the program stops and raises an error.

### 3. Open the Webcam

The project opens the default camera using camera index `0`.

    camera = cv.VideoCapture(0)

It then checks whether the camera opened successfully:

    if not camera.isOpened():
        raise RuntimeError("The webcam could not opened. Check the permissions or camera index.")

Camera index `0` usually refers to the default webcam. If the computer has multiple cameras, the correct index may be different.

### 4. Capture Frames

The main `while` loop continuously reads frames from the webcam:

    ok, frame = camera.read()

- `ok` indicates whether a frame was captured successfully.
- `frame` contains the captured image.

If a frame cannot be received, the program raises an error:

    if not ok:
        raise RuntimeError("Failed to receive a frame from the webcam")

### 5. Convert the Frame to Grayscale

Each captured frame is converted from OpenCV's BGR color format to grayscale:

    gray = cv.cvtColor(frame, cv.COLOR_BGR2GRAY)

The Haar Cascade classifier processes the grayscale image to detect faces.

### 6. Detect Faces

The classifier searches for faces at multiple scales:

    faces = detector.detectMultiScale(
        gray,
        scaleFactor=1.1,
        minNeighbors=8,
        minSize=(20, 20)
    )

Each detected face is represented by four values:

    (x, y, w, h)

- `x` — horizontal position of the face.
- `y` — vertical position of the face.
- `w` — width of the detected face region.
- `h` — height of the detected face region.

### 7. Draw a Rectangle Around Each Detected Face

The project draws a green rectangle around every detected face on the original color frame:

    for x, y, w, h in faces:
        cv.rectangle(frame, (x, y), (x + w, y + h), (0, 255, 0), 2)

OpenCV uses BGR color order, so `(0, 255, 0)` represents green. The final value, `2`, sets the rectangle's line thickness.

### 8. Display the Live Video

The current frame is displayed in a window titled `Face detection`:

    cv.imshow("Face detection", frame)

This command is inside the main `while` loop, so the window updates continuously.

### 9. Exit with the Escape Key

The program checks for keyboard input and exits the loop when the `Esc` key is pressed:

    key = cv.waitKey(1) & 0xFF

    if key == 27:
        break

The key code for `Esc` is `27`. The call to `cv.waitKey(1)` also allows the video window to refresh.

### 10. Release the Webcam and Close Windows

After the loop ends, the program releases the camera and closes all OpenCV windows:

    camera.release()
    cv.destroyAllWindows()

This cleanup helps prevent the webcam from remaining in use after the program stops.

---

## Complete Code

    import cv2 as cv

    path = cv.data.haarcascades + "haarcascade_frontalface_default.xml"
    detector = cv.CascadeClassifier(path)

    if detector.empty():
        raise RuntimeError("The face detection model could not loaded!")

    camera = cv.VideoCapture(0)

    if not camera.isOpened():
        raise RuntimeError("The webcam could not opened. Check the permissions or camera index.")

    while True:
        ok, frame = camera.read()

        if not ok:
            raise RuntimeError("Failed to receive a frame from the webcam")

        gray = cv.cvtColor(frame, cv.COLOR_BGR2GRAY)

        faces = detector.detectMultiScale(
            gray,
            scaleFactor=1.1,
            minNeighbors=8,
            minSize=(20, 20)
        )

        for x, y, w, h in faces:
            cv.rectangle(frame, (x, y), (x + w, y + h), (0, 255, 0), 2)

        cv.imshow("Face detection", frame)

        key = cv.waitKey(1) & 0xFF

        if key == 27:
            break

    camera.release()
    cv.destroyAllWindows()

---

## Detection Parameters

The project uses the following `detectMultiScale` parameters:

| Parameter | Value | Purpose |
|---|---:|---|
| `scaleFactor` | `1.1` | Determines how much the image size is reduced at each scale. Smaller values check more scales and may take longer to process. |
| `minNeighbors` | `8` | Sets how many nearby candidate detections are needed to retain a detected region. Higher values can reduce false detections but may also miss some faces. |
| `minSize` | `(20, 20)` | Sets the minimum width and height, in pixels, of a region considered for detection. |

These values match the current project code. Changing them may affect detection speed and results.

---

## Requirements

- Python installed on the computer.
- OpenCV installed in the Python environment used by Jupyter.
- Jupyter Notebook or JupyterLab.
- A connected webcam.
- Camera access permission granted to the application running the notebook.

---

## Installation

Install OpenCV with:

    pip install opencv-python

If Jupyter Notebook is not already installed in the same environment, install it with:

    pip install notebook

---

## Running the Project

1. Clone or download the repository.
2. Open a terminal in the project folder.
3. Install the required packages.
4. Start Jupyter Notebook:

       jupyter notebook

5. Open `01-opencv-live-face-detection.ipynb`.
6. Run the notebook cells in order.
7. Allow Python or Jupyter to access the webcam if requested by the operating system.
8. Click the OpenCV video window and press `Esc` to stop the live detection loop.

---

## Expected Output

The program opens a window titled **Face detection** and displays the live webcam feed. When the Haar Cascade classifier detects a face, it draws a green rectangle around the detected region.

Press `Esc` to exit. The program then releases the webcam and closes the OpenCV window.

---

## Troubleshooting

### The face detection model could not be loaded

Check that:

- OpenCV is installed in the environment used by the notebook.
- The model filename is spelled correctly.
- The model path uses `cv.data.haarcascades`.

### The webcam could not be opened

Check that:

- The webcam is connected and enabled.
- Another application is not already using it.
- Python, the terminal, or Jupyter has permission to access the camera.
- The correct camera index is being used. The current code uses `0`.

### A frame could not be received from the webcam

Check that the webcam is still connected and accessible. Close other applications that may be using the camera, then restart the notebook kernel and run the cells again.

### Pressing `Esc` does not stop the program

Click the OpenCV video window to make it active, then press `Esc`. The `cv.waitKey` check must be inside the main `while` loop so the program can check the key on every iteration.

---

## Limitations

- Haar Cascade detection is generally most suitable for frontal faces.
- Detection can be affected by poor lighting, strong shadows, unusual camera angles, or partial occlusion.
- The model may produce false detections or fail to detect some faces.
- The default camera index can vary between systems.
- Performance depends on the computer, camera, lighting, and frame resolution.
- This project detects the location of faces; it does **not** identify who a person is.
- This project does **not** perform face recognition or identity verification.

---

## Privacy

The notebook uses the webcam to process a live video feed. Before publishing a screenshot, recording, or demo, check that it does not show a face or other private information you do not want to share.

This project performs face detection only; it does not identify a person's identity.

---

## Possible Improvements

- Add an optional face-blurring mode for privacy-conscious demonstrations.
- Display the number of detected faces in each frame.
- Add an on-screen frames-per-second (FPS) indicator.
- Allow users to adjust the detection parameters.
- Add support for selecting a different camera.
- Compare Haar Cascade results with a modern deep-learning-based face detector.

---

## Author

**Melika KhalediMofrad**

---

## License

No license file is currently listed in this project. Add a `LICENSE` file if you want to specify how others may use, modify, and distribute this project.
