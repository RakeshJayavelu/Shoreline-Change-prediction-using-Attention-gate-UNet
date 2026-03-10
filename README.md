# 🌊 Shoreline Change Detection using Deep Learning

Semantic segmentation of coastal shoreline changes from satellite imagery using **U-Net** and **Attention U-Net** with a VGG16 backbone.

---

## 📌 Overview

Coastal erosion and shoreline change are critical environmental concerns. This project applies deep learning-based image segmentation to automatically detect and map shoreline change from **NDWI (Normalized Difference Water Index)** satellite images.

Two architectures are compared:
- **U-Net** with VGG16 backbone (ImageNet pretrained)
- **Attention U-Net** with VGG16 backbone (ImageNet pretrained)


---

## 🧠 Model Architectures

| Model           | Backbone | Filters                     | Pretrained |
|----------------|----------|-----------------------------|------------|
| U-Net           | VGG16    | [64, 128, 256, 512, 1024]   | ImageNet   |
| Attention U-Net | VGG16    | [64, 128, 256, 512, 1024]   | ImageNet   |

- Input size: `256 × 256 × 3`
- Output: Binary segmentation mask (shoreline change / no change)
- Loss: Binary Cross-Entropy
- Optimizer: Adam (lr = 1e-3)


## 📦 Requirements

```
tensorflow>=2.10
keras-unet-collection
opencv-python
albumentations
scikit-learn
imbalanced-learn
tqdm
Pillow
numpy
pandas
matplotlib
```

---

## 📈 Results

Both models are trained for **100 epochs** with a **90/10 train-test split**. Performance is visualised via:
- Training vs. validation accuracy curves
- Loss curves
- Dice coefficient curves
- Precision & recall curves
- Side-by-side prediction vs. ground truth masks

---

## 🔭 Future Work

- Experiment with **TransUNet** or **Swin-UNet** transformers
- Incorporate **multi-temporal** satellite image pairs
- Deploy as a **GIS-ready inference pipeline**
- Augment dataset with more coastal regions for generalization

---

