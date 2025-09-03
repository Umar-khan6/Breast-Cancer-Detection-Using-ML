# Breast Cancer Detection Using CNN & VGG16 🧬

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![NumPy](https://img.shields.io/badge/Numpy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge&logo=plotly&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

A deep learning project for **classifying breast histopathology images** as **Cancerous** or **Normal**.  
We trained and compared **a Custom CNN** and **a Transfer Learning model (VGG16)** on a subset of 500 images.

---

## 🚀 Features

- **Data Preprocessing**:
  - Resize images to `128x128`
  - Normalize pixel values to `[0,1]`
  - Prepare training and test datasets
- **Model Training**:
  - Custom CNN (3 Conv layers)
  - VGG16 Transfer Learning (ImageNet pre-trained)
- **Evaluation**:
  - Accuracy & loss comparison
  - Training curves visualization
- **Automated PDF Report**:
  - Model results summary
  - Random sample predictions
  - Final prediction example

---

## 📊 Visuals

| CNN Training Curve             | VGG16 Training Curve             |
| ------------------------------ | -------------------------------- |
| ![CNN](breast-cancer-classification-ml/images/cnn_history.png) | ![VGG16](breast-cancer-classification-ml/images/vgg_history.png) |

| Types of Tumors                          | Sample Predictions                        |
| ------------------------------           | --------------------------------          |
| ![Tumor's Type](breast-cancer-classification-ml/images/Types_of_Tumor.png) | ![Samples](breast-cancer-classification-ml/images/sample_predictions.png) | 

---

## 📂 Project Structure

```
breast-cancer-classification-ml/
├── Breast_Cancer_Detection.ipynb         # Google Colab notebook
├── breast_cancer_report.pdf              # Project report
├── requirements.txt                      # Dependencies
├── images/                               # Plots and sample images
└── README.md                             # Project documentation
```

---

## 📊 Results

- **Custom CNN Accuracy:** ~88%
- **VGG16 Transfer Learning Accuracy:** ~92%
- ✅ **VGG16 performed better for this dataset**

---

## ⚙️ Installation & Setup

### Prerequisites

- **Python 3.8+**
- **Google Colab / Jupyter Notebook**

### 1. Clone Repository

```bash
git clone https://github.com/Umar-khan6/Breast-Cancer-Detection-Using-ML.git
cd breast-cancer-detection-using-ml
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Notebook

```bash
jupyter notebook Breast Cancer Detection.ipynb
```

---

## ▶️ Open directly in Google Colab

Run the notebook easily in Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1WAH6mEOGx_ZopGo-Tl7XNz05QpYYJs3n?usp=sharing)

---

## 📌 Dataset

We used the **Breast Histopathology Images Dataset** from Kaggle:  
👉 [Kaggle Dataset](https://www.kaggle.com/datasets/paultimothymooney/breast-histopathology-images)

Target Classes:

- `0` → **Normal**
- `1` → **Cancerous**

---

## 📜 License

This project is open-source and available for learning and research purposes.

---

## 🤝 Contributing

Contributions are welcome! Fork the repo, open issues, or submit pull requests.

---

## 👨‍💻 Contact

- **LinkedIn:** [Umar khan](https://www.linkedin.com/in/umarkhan24/)
- **Email:** umarkhan655020@gmail.com

---

_Made with ❤️ for Deep Learning & Medical Imaging._
