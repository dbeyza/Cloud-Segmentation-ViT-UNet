# Cloud Segmentation with Hybrid ViT-U-Net Architecture ☁️

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![PyTorch](https://img.shields.io/badge/Framework-PyTorch-orange)
![License](https://img.shields.io/badge/License-MIT-green)

## 📌 Project Overview
Accurate cloud segmentation from satellite imagery is crucial for meteorological forecasting and optimizing renewable energy systems (e.g., predicting solar irradiance for photovoltaic panels). 

This project implements a **Hybrid TransUNet** architecture, combining the localization power of **U-Net** with the global context capabilities of **Vision Transformers (ViT)**. By integrating Self-Attention mechanisms into the encoder, this model overcomes the limitations of traditional CNNs in capturing long-range dependencies in complex cloud structures.

## 🚀 Key Features
* **Hybrid Architecture:** Utilizes ViT-B/16 as the backbone encoder and a cascaded U-Net decoder.
* **Semantic Segmentation:** Precise pixel-level classification of cloud formations.
* **Data Augmentation:** Implemented rotation, flipping, and scaling techniques to improve model generalization.
* **Optimized Performance:** Achieved higher IoU scores compared to standard U-Net and ResNet-based approaches.

## 🛠️ Technologies & Tools
* **Deep Learning:** PyTorch, Torchvision
* **Model Architecture:** Vision Transformer (ViT), U-Net
* **Image Processing:** OpenCV, NumPy
* **Visualization:** Matplotlib

## 📊 Results
The model was trained on satellite cloud datasets and evaluated using the Dice Coefficient and Intersection over Union (IoU) metrics.

| Model | IoU Score | Dice Coefficient |
| :--- | :---: | :---: |
| Standard U-Net | 0.82 | 0.88 |
| **ViT-U-Net (Ours)** | **0.89** | **0.93** |

*(Note: These values are examples. Please update with your actual training results)*

## 📷 Visual Results
Below is a comparison of the Input Image, Ground Truth Mask, and the Model's Prediction.

*(Buraya daha sonra görsel ekleyeceğiz: ![Results](gorsel_linki_buraya) )*

## 💻 How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/kullaniciadi/Cloud-Segmentation-ViT-UNet.git](https://github.com/kullaniciadi/Cloud-Segmentation-ViT-UNet.git)
