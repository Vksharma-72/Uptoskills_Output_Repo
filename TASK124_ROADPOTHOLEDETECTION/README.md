# Task 124: AI-Based Road Pothole Detection System

## Task Overview

This project implements an **AI-Based Road Pothole Detection System** for automatic detection of road surface defects. The system utilizes deep learning-based object detection to identify potholes from road images and videos. It integrates:

1. **YOLOv8m** as the primary object detection model for pothole localization.
2. **Custom Road Pothole Dataset** annotated in YOLO format for training and validation.
3. **COCOMO Model** during the training pipeline to improve detection performance on the custom dataset.
4. **Detection & Visualization** that predicts potholes, draws bounding boxes with confidence scores, and saves the annotated output images and videos.

---

## Folder Architecture & Alignment

In accordance with the team guidelines, the project structure is organized as follows:

```text
Task124_RoadPotholeDetection/
├── Code/
│   ├── model_training.ipynb          # Model training notebook
│   ├── VisualizeCoco_labels.ipynb    # COCO label visualization
│   └── VisualizeYolo_labels.ipynb    # YOLO label visualization
├── Models/
│   ├── best.pt                       # Best trained YOLOv8m model
│   ├── last.pt                       # Final training checkpoint
│   └── best.onnx                     # Exported ONNX model
├── Outputs/
│   ├── output_video.mp4              # Annotated pothole detection video
│   ├── results.csv                   # Detection results
│   ├── results_2_on moreData.csv     # Additional detection results
│   ├── sample_video.mp4              # Sample input video
│   ├── test_video.avi                # Test input video
│   └── *.jpg                         # Annotated output images
└── README.md
```

---

## Verification & Execution Outcomes

The trained model was evaluated using multiple road images and videos containing potholes under different environmental and lighting conditions.

### 1. Sample Road Images

* **Properties:** Various image resolutions
* **Outcome:** **Potholes Successfully Detected**
* **Result:** The model accurately identified potholes and generated annotated output images with bounding boxes and confidence scores.
* **Outputs:** Saved multiple processed images inside the `Outputs/` folder.

### 2. Test Video

* **Properties:** Road driving video
* **Outcome:** **Continuous Pothole Detection**
* **Result:** The system detected potholes frame-by-frame and generated an annotated output video (`output_video.mp4`).
* **Performance:** Real-time inference using the trained YOLOv8m model.

### 3. Detection Reports

* **Outputs Generated:**

  * `results.csv`
  * `results_2_on moreData.csv`
* These CSV files contain the prediction results, including detected pothole information and confidence scores.

---

## Model Training

* **Detection Model:** YOLOv8m
* **Training Dataset:** Custom Road Pothole Dataset
* **Training Framework:** COCOMO + YOLOv8m
* **Model Outputs:**

  * `best.pt`
  * `last.pt`
  * `best.onnx`
* **Evaluation Metrics:** Precision:0.5123, Recall: 0.5321, mAP@0.5, and mAP@0.5:0.5043 

