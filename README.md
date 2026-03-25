YOLOv8 Object Detection, Segmentation and Classification Project

Overview

This project demonstrates the implementation of YOLOv8 for three major computer vision tasks: Object Detection, Instance Segmentation, and Image Classification. The project includes dataset preparation, model training, validation, testing, visualization, fine-tuning, and model export. The entire project was implemented using Google Colab with GPU support.

Project Objectives

The objectives of this project are:

Set up a deep learning environment in Google Colab
Train YOLOv8 models on a standard dataset
Perform object detection, segmentation, and classification
Evaluate model performance using metrics such as Precision, Recall, and mAP
Visualize training results and prediction outputs
Export trained models for deployment
Compare performance of different YOLOv8 models
Dataset

Dataset used in this project: COCO 2017 Dataset (COCO128 subset)

The COCO dataset is a large-scale object detection, segmentation, and captioning dataset. It contains multiple object categories such as people, vehicles, animals, and everyday objects with bounding box and segmentation annotations.

Datasets used:

coco128.yaml → Object Detection
coco128-seg.yaml → Instance Segmentation
mnist160 → Image Classification
Models Used

This project uses multiple YOLOv8 model variants for different tasks:

Task	Model
Object Detection	YOLOv8n
Instance Segmentation	YOLOv8n-seg
Image Classification	YOLOv8n-cls

These models share the same backbone network but have different task-specific heads.

Project Workflow

Environment Setup
↓
Dataset Preparation
↓
Object Detection Training
↓
Segmentation Training
↓
Classification Training
↓
Model Validation
↓
Prediction / Testing
↓
Visualization
↓
Fine Tuning
↓
Model Export

Environment Setup

The project was executed in Google Colab to avoid local environment issues and to use GPU acceleration.

Required libraries:

torch
torchvision
ultralytics
opencv-python
matplotlib
pandas
seaborn

GPU acceleration was enabled for faster training.

Model Training

The models were trained using the following configuration:

Parameter	Value
Image Size	640
Batch Size	16
Epochs	10–20
Optimizer	Adam / SGD
Learning Rate	0.001

Training generated:

Loss curves
Precision-Recall curves
Confusion matrix
mAP scores
Model Evaluation Metrics

The following metrics were used to evaluate model performance:

Precision
Recall
Mean Average Precision (mAP)
Confusion Matrix
Loss Curves

These metrics help determine the accuracy and performance of the model.

Visualization

The following outputs were visualized during the project:

Detection output images with bounding boxes
Segmentation masks
Training loss graphs
Confusion matrix
Precision-Recall curves

Visualization helps in understanding model predictions and training performance.

Model Saving and Export

Trained models were automatically saved after training:

runs/detect/.../best.pt
runs/segment/.../best.pt
runs/classify/.../best.pt

Models were also exported into deployment formats such as:

ONNX
TorchScript
Results Summary
Task	Model	Dataset	Performance
Detection	YOLOv8n	COCO128	Good
Segmentation	YOLOv8n-seg	COCO128	Good
Classification	YOLOv8n-cls	MNIST	Very High Accuracy

Detection and segmentation required more computation, while classification trained faster and achieved higher accuracy.

Applications

This project can be used in real-world applications such as:

Smart surveillance systems
Traffic monitoring
Autonomous vehicles
Retail analytics
Medical image analysis
Industrial automation
Object tracking systems
Conclusion

This project successfully demonstrated the implementation of YOLOv8 for object detection, instance segmentation, and image classification. The models were trained on standard datasets and evaluated using multiple performance metrics. The results show that YOLOv8 is an efficient and flexible framework for performing multiple computer vision tasks using a single architecture.

How to Run the Project
Open the notebook in Google Colab
Install required libraries
Download dataset
Train detection model
Train segmentation model
Train classification model
Run validation
Run prediction
Visualize results
Export models

Author

Student Name: Tanmay Falke
PRN : 202301040103
Course: Deep Learning
Instructor: Dr. Dipti Ghusse
