# Face Classification using CNN

A Deep Learning project that classifies celebrity faces using a Convolutional Neural Network (CNN).

## 📌 Overview

This project recognizes celebrity faces using a CNN trained on a custom dataset.

### Classes
- Samantha
- Thalapathy Vijay
- Trisha

---

## ✨ Features

- CNN-based image classification
- Custom dataset training
- Model evaluation
- Saved trained model (`Face_Classification.h5`)
- TensorFlow/Keras implementation

---

## 📂 Project Structure

```text
CNN-Face-Classification/
│
├── Train Data/
├── Test Data/
├── Evalu Data/
├── Face_Detect_model.ipynb
├── Face_Classification.h5
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

---

## 🛠 Technologies

- Python
- TensorFlow
- Keras
- NumPy
- OpenCV
- Pillow
- Matplotlib
- Scikit-learn

---

## 🚀 Installation

```bash
git clone https://github.com/yourusername/CNN-Face-Classification.git
cd CNN-Face-Classification
pip install -r requirements.txt
```

---

## ▶️ Training

Open and run:

```text
Face_Detect_model.ipynb
```

---

## 🔮 Prediction

```python
from tensorflow.keras.models import load_model

model = load_model("Face_Classification.h5")
```

---

## 📈 Future Improvements

- Transfer Learning (EfficientNet/MobileNet)
- Flask Web App
- Better dataset
- Data augmentation
- Deployment

---

## 👨‍💻 Author

**Tharun Shree**

Aspiring Data Scientist | AI Engineer
