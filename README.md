# Ayna ML Assignment – Conditional UNet for Color-Filled Polygon Generation

**Author:** Arsha Akshara  
**Project Type:** Conditional Image Generation  
**Frameworks:** PyTorch, Weights & Biases (wandb)

---

## 🚀 Project Overview

This project implements a simple **Conditional UNet model** that takes an input image of a polygon and a target color name, and generates the same polygon filled with the specified color. The model is trained using PyTorch, and the training process is logged with [Weights & Biases](https://wandb.ai/pushpakvishnu1316-mahindra-university/ayna-unet).

---

## 🧠 Model Objective

> To generate an image of a polygon filled with a specified color using both visual (polygon edge) and textual (color name) inputs.

---

## 🔧 Hyperparameters

| Parameter      | Value       | Rationale |
|----------------|-------------|-----------|
| Learning Rate  | 0.001       | Standard choice for Adam |
| Optimizer      | Adam        | Performs well for image-based tasks |
| Loss Function  | MSE (Mean Squared Error) | Suitable for pixel-wise image generation |
| Epochs         | 2           | Minimal training due to time/GPU limits |
| Batch Size     | 1           | Trained sample-by-sample for simplicity |

> 📌 **Note:** For better performance, increase epochs (e.g., 20+) and use larger batch sizes.

---

## 🧱 UNet Architecture

- **Input:** 7-channel image (3 from base image + 4 from one-hot encoded color name)
- **Output:** 3-channel RGB image
- **Encoder:** 2 convolutional layers with ReLU
- **Decoder:** 2 convolutional layers ending with Sigmoid activation
- **Conditioning Method:**  
  The color name is one-hot encoded and broadcasted across spatial dimensions, concatenated as extra channels to the input image.

> ⚠️ Skip connections and deeper layers were intentionally omitted for simplicity.

---

## 🔄 Training Summary

- **Dataset Size:** 15 samples (for demo purposes)
- **Epochs Trained:** 2
- **Observations:**
  - Model started learning color conditioning
  - Struggled with exact shape generation (outputted blobs)
  - Expected to improve with more data and training time

> 📉 Training logs and loss curves are available on wandb.

🔗 [wandb Training Logs](https://wandb.ai/pushpakvishnu1316-mahindra-university/ayna-unet)

---

## 📚 Key Learnings

- Built a **UNet from scratch** with conditioning support
- Learned to handle **image + metadata (color)** inputs
- Gained experience with **wandb** for experiment tracking
- Understood how to create paired image datasets with auxiliary info
- Learned the basics of conditional image generation in PyTorch

---

## 📁 Repository Structure

```bash
.
├── data/                   # Input/output polygon images
├── models/                 # UNet model definition
├── train.py                # Training loop
├── inference.ipynb         # Inference and demo notebook
├── utils.py                # Utility functions (e.g., one-hot encoding)
├── requirements.txt        # Required packages
└── README.md               # Project overview (this file)
