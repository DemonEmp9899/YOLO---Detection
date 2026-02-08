# YOLO---Detection
This project implements person detection and posture classification using YOLOv8 and OpenCV.
The system works on images and videos and supports pose-based posture detection using YOLOv8-Pose.

# Features:
- Person detection using YOLOv8
- Bounding box visualization with OpenCV
- Posture classification:
  - Standing
  - Sitting
  - Bending
- Pose-based posture detection using YOLOv8-Pose
- Image and video inference
- Kaggle and local environment compatible

# Tech Stack:
- Python
- YOLOv8 (Ultralytics)
- OpenCV
- Matplotlib
- NumPy

# Project Structure
```
yolo-posture-detection/
│
├── data/
│   ├── images/
│   │   └── 
│   └── video/
│       └── 
│
├── detection.ipynb
└── README.md
```

# How to Create the Data Folder
Create the following folder structure manually:
```
mkdir data
mkdir data/images
mkdir data/video
```

Place:
- Images inside data/images/
- Videos inside data/video/

Example:
```
data/images/person.jpg
data/video/people_walking.mp4
```
# How It Works:

- A pre-trained YOLOv8 model detects persons in images or video frames.
- Bounding boxes are drawn using OpenCV.
- For posture detection:
  - Initial approach: Bounding box height-to-width ratio.
  - Improved approach: YOLOv8-Pose keypoints (hips, knees, ankles).
- Posture is classified as Standing, Sitting, or Bending.

# Notes
- Webcam-based real-time detection is not supported on Kaggle.
- Real-time behavior is simulated using frame-by-frame video processing.
- Pose-based posture detection significantly improves accuracy over bounding box heuristics.

# Future Improvements
- Skeleton visualization
- Action recognition
- Multi-person tracking
- Temporal posture analysis in videos
