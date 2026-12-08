# Paddy Leaf Disease Detection System

A web-based deep learning system developed as a Final Year Project (Bachelor of Computer Science, UiTM Sarawak) to detect and classify common paddy leaf diseases from images.

## Features
- **Two-Stage Deep Learning Pipeline:** Uses **YOLOv8** for leaf/lesion detection and **ResNet-50** (transfer learning) for disease classification.
- **4-Class Classification:** Identifies **Rice Blast**, **Bacterial Leaf Blight**, **Brown Spot**, and **Healthy** leaves.
- **Web Interface:** Built with **Gradio** for easy image upload and real-time prediction.

## Tech Stack
- **Language:** Python
- **Deep Learning & CV:** PyTorch, Ultralytics YOLOv8, ResNet-50, OpenCV
- **Interface & Environment:** Gradio, Google Colab, Roboflow

## Usage
Open `YOLOv8_and_Resnet_50_Paddy_Disease_Detection.ipynb` in Google Colab, insert your own Roboflow API key in Step 2, and run the cells sequentially.
