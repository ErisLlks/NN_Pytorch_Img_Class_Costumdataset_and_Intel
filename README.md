# Image Classification with PyTorch

A comprehensive collection of Deep Learning notebooks focused on image classification using PyTorch. This repository covers everything from standard datasets like CIFAR-10 to handling custom image datasets (Intel Scene Classification) using advanced PyTorch techniques.

## Project Structure

- **`Img_clas_CIFAR.ipynb`**: Implementation of a Convolutional Neural Network (CNN) trained on the CIFAR-10 dataset. Includes data normalization, training loops, and evaluation metrics.
- **`mrdbourke_custom_dataset.ipynb`**: Following the modular approach (inspired by Daniel Bourke) for handling custom datasets. Focuses on:
  - Data preparation and organization.
  - Creating custom `Dataset` and `DataLoader` classes.
  - Building a modular CNN architecture (TinyVGG style).
  - Visualization of training/testing performance.
- **`img_clas_intel.ipynb`**: Image classification task using the Intel Scene Classification dataset. Covers data exploration, CSV-based metadata handling, and model training.
- **`requirements.txt`**: List of Python dependencies required to run the notebooks.
- **`data/`**: Directory for storing local datasets.
- **`CIFAR10/`**: Local cache for the CIFAR-10 dataset.

## Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd Img_Clas_NN_Pytorch
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # Linux/macOS
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Key Learning Objectives

- Understanding PyTorch Tensors and Autograd.
- Building CNN architectures from scratch.
- Working with `torchvision` transforms for data augmentation and normalization.
- Implementing custom `Dataset` classes for non-standard image folders.
- Monitoring loss and accuracy during the training phase.

---

*Written by Tim (AI Assistant)* ✅
