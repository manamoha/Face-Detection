# Face Detection with YOLO

## 📌 Introduction
This project implements face detection using the YOLOv8 model. The provided code covers the complete pipeline including library installation, dataset preparation, model training, and evaluation.

## 📚 Table of Contents
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Dataset Preparation](#dataset-preparation)
- [Model Training](#model-training)
- [Evaluation](#evaluation)
- [Results](#results)
- [Folder Structure](#folder-structure)

## Prerequisites
- Python 3.x
- Ultralytics library for YOLOv8
- OpenCV, NumPy, Matplotlib, Pillow libraries

## Installation
Install the required dependencies using pip:

```bash
pip install ultralytics numpy opencv-python pillow matplotlib requests
```

## Dataset Preparation
The project uses a face detection dataset downloaded from a public source. The dataset contains:
- Training images and labels
- Validation images and labels 

A `data.yaml` configuration file is created to specify the dataset paths and class information.

## Model Training
The YOLOv8n model is trained on the face detection dataset with the following specifications:
- Input image size: 224x224
- Batch size: 16
- Number of epochs: 30
- Training device: GPU

## Evaluation
The trained model is evaluated on the validation set, with metrics including:
- Precision
- Recall 
- mAP (mean Average Precision)

## Results
The project demonstrates how YOLOv8 can be effectively used for face detection tasks. The trained model can be applied to various real-world applications like surveillance systems, authentication systems, etc.

## Folder Structure
- `dataset/images/train`: Training images
- `dataset/images/val`: Validation images
- `dataset/labels/train`: Training labels
- `dataset/labels/val`: Validation labels
- `runs/detect/train`: Training outputs and results