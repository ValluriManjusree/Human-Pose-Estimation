# Human Pose Estimation

## 1. Project Overview

Human Pose Estimation is a computer vision project that detects human body posture and identifies body joint coordinates from images using MediaPipe Pose Landmarker.

The system detects 33 body landmarks, visualizes the connected human skeleton, extracts joint coordinates, and calculates joint angles to understand human body posture.

## 2. Features

1. Detect a human body from an uploaded image.
2. Identify 33 body landmarks using MediaPipe.
3. Extract coordinates of shoulders, elbows, wrists, hips, knees, and ankles.
4. Calculate joint angles such as elbow, shoulder, and knee angles.
5. Visualize the connected human skeleton over the detected person.
6. Display calculated joint angles on the output image.
7. Save processed images and export body coordinates and joint angles as CSV files.

## 3. Technologies Used

1. Python – Main programming language.
2. Google Colab – Development environment.
3. MediaPipe – Human pose detection.
4. OpenCV – Image processing and skeleton visualization.
5. NumPy – Mathematical calculations.
6. Pandas – Coordinate and angle data management.
7. Matplotlib – Image visualization.
   
## 4. Project Workflow

1. Upload a human image.
2. Process the image using OpenCV.
3. Detect human body landmarks using MediaPipe.
4. Extract the X, Y, and Z coordinates.
5. Calculate shoulder, elbow, and knee angles.
6. Draw the connected skeleton structure.
7. Display the final annotated image.
8. Export the results as image and CSV files.

## 5. Output Files

- `human_pose_result.jpg` – Processed image with skeleton and joint angles.
- `body_coordinates.csv` – Extracted body landmark coordinates.
- `joint_angles.csv` – Calculated joint angles.

## 6. Applications

- Fitness and exercise posture analysis.
- Human movement analysis.
- Sports performance monitoring.
- Gesture recognition.
- Computer vision applications.

## 7. Development Environment

The project was developed and tested using Google Colab with Python and MediaPipe Pose Landmarker.
