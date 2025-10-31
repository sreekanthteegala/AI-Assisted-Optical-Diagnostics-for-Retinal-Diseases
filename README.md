# 🩺 AI-Assisted-Optical-Diagnostics-for-Retinal-Diseases

This project implements a complete pipeline for **skin lesion segmentation and melanoma classification** using deep learning.  
It combines **U-Net** for segmentation and **ResNet-50 + handcrafted features** for improved classification performance.

---

## 📂 Repository Structure

| Path | Description |
|------|------------|
| `dataset/` | Skin lesion images & dataset files |
| `DRIVE.ipynb` | Main notebook — training, segmentation & classification |
| `Presentation.pptx` | Project presentation |
| `researchPaper.pdf` | Research paper documenting the full methodology |

---

## ✅ Features

- U-Net for lesion segmentation  
- ResNet-50 for feature extraction & classification  
- Handcrafted shape & texture features  
- Image preprocessing & augmentation  
- Confusion matrix, accuracy metrics, and output visualization  
- Dataset + paper + code included for reproducibility  

---

## 🧠 Deep Learning Workflow

1️⃣ Data loading & preprocessing  
2️⃣ Lesion segmentation using **U-Net**  
3️⃣ Feature extraction using **ResNet-50**  
4️⃣ Additional feature engineering (shape & texture)  
5️⃣ Model training and classification  
6️⃣ Performance evaluation & visualization  

---

## 🛠️ Tech Stack

- Python  
- TensorFlow / Keras  
- OpenCV  
- NumPy / Pandas  
- Matplotlib  
- Jupyter Notebook / Google Colab  

---

## 🚀 How to Run

### Option 1: Google Colab (Recommended)
1. Upload project folder
2. Open `DRIVE.ipynb`
3. Run cells sequentially

### Option 2: Local System
Install requirements:

```bash
pip install tensorflow opencv-python numpy pandas matplotlib
```

### 📁 Dataset Path

Make sure the dataset path is correctly set before running the notebook.

---

## 📊 Results Overview

- ✅ Segmentation masks generated for lesion regions  
- ✅ Classification: **Benign vs Malignant**  
- ✅ Visualization of predictions and segmentation masks  
- ✅ Accuracy & loss curves included  

---

## 📎 Dataset

The dataset is included for **academic research purposes only**.  
If the dataset becomes too large in the future, it will be uploaded externally and linked here.

---

## 📄 Research Paper

Full research documentation is available here:  
**`researchPaper.pdf`**

It includes:

- Architecture diagrams  
- Algorithm explanations  
- Evaluation metrics & tables  
- Visual results  
- Conclusion & future scope  

---

## 👨‍🎓 Project Info

This project was completed as part of an **academic research study** focused on deep learning for medical imaging and melanoma detection.

---


