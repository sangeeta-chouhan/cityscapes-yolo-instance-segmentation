Cityscapes Instance Segmentation using YOLO
Project Overview

This project implements instance segmentation on the Cityscapes dataset using a YOLO segmentation model.

The original Cityscapes annotations were provided in polygon JSON format. The annotations were converted into YOLO segmentation TXT format, the dataset was organized according to the YOLO segmentation directory structure, and a YOLO segmentation model was trained for instance segmentation.

After training, the model was evaluated and used to perform predictions on unseen images.

Features

Cityscapes dataset preprocessing
Polygon JSON to YOLO TXT annotation conversion
YOLO segmentation dataset preparation
Instance segmentation model training
Model evaluation
Inference on unseen images
Visualization of segmentation predictions


Dataset Preparation
Original Annotation Format

Cityscapes annotations:

polygon.json
Converted Annotation Format

YOLO segmentation annotations:

class_id x1 y1 x2 y2 x3 y3 ...
Dataset Structure
dataset/
├── train/
│   ├── images/
│   ├── labels/
│   
├── test/
│   ├── images/
│   └── labels/
├── val/
│   ├── images/
│   └── labels/

└── data.yaml

Model

Model Used:

yolo26n-seg.pt

Task:

Instance Segmentation

Framework:

Ultralytics YOLO Training

Train the segmentation model:

results = model.train( data=coco_path, epochs=epochs, imgsz=input_image_size,
    patience=patience,
    project=project,
    name='trained_model'          #  cache=cache,
)


Predict on unseen images:
custom_model = YOLO("/content/drive/MyDrive/Cityscapes_dataset/dataset2/trained_model/weights/best.pt")

results = custom_model.predict(source="image path.png", save=True, conf=0.25)

Organize dataset into YOLO directory structure.
Create data.yaml file.
Train YOLO segmentation model.
Save trained weights.
Load trained model.
Perform predictions on unseen images.
Visualize segmentation masks.
Results

The trained model successfully detects and segments objects in unseen images using instance segmentation.

Example outputs:

Predicted masks
Segmented objects
Confidence scores



Technologies Used
Python
Ultralytics YOLO
OpenCV
NumPy
Matplotlib
Future Improvements
Hyperparameter tuning
Larger YOLO segmentation models
Real-time video segmentation
Deployment using Gradio
Deployment on Hugging Face Spaces
Author

