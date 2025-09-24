# 🩺 Skin Diseases Detection using Deep Learning

This project implements a **skin disease detection system** using deep learning techniques. The notebook `Skin_diseases_detection.ipynb` trains and evaluates models to classify skin images into different disease categories.

---

## 📌 Project Overview
Skin diseases are among the most common medical conditions worldwide. Early detection can help in timely treatment and improved patient outcomes. This project leverages **deep learning (CNN/ANN/MLP models)** to automatically classify skin disease images.

---

## 📂 Project Structure
```
├── Skin_diseases_detection.ipynb   # Main Jupyter/Colab notebook
├── README.md                       # Project documentation
├── requirements.txt                # Python dependencies (to be created)
└── data/                           # Dataset folder (not included in repo)
```

---

## ⚙️ Requirements
To run this project, install the following dependencies:

```bash
pip install tensorflow keras matplotlib seaborn scikit-learn numpy pandas opencv-python
```

---

## 🚀 Running the Project

### 1. Run in Google Colab
- Open the notebook in [Google Colab](https://colab.research.google.com/).
- Upload your dataset (`.zip` of skin images).
- Follow the cells step by step:
  1. Import libraries  
  2. Load and preprocess dataset  
  3. Train models (ANN, CNN, etc.)  
  4. Evaluate and visualize results  

### 2. Run Locally
```bash
git clone https://github.com/your-username/Skin-Diseases-Detection.git
cd Skin-Diseases-Detection
pip install -r requirements.txt
jupyter notebook Skin_diseases_detection.ipynb
```

---

## 📊 Features
- Image preprocessing (resizing, normalization)  
- Model training with accuracy/epoch visualization  
- Evaluation metrics (accuracy, confusion matrix)  
- Comparison of different deep learning models  

---

## 📌 Dataset
- Dataset should be placed inside the `data/` folder.  
- Any skin disease dataset (e.g., **ISIC, Kaggle Skin Disease datasets**) can be used.  

---

## 📈 Results
- The notebook outputs accuracy per epoch during training.  
- Performance metrics and graphs are shown for each model.  

---

## 🤝 Contribution
Pull requests are welcome! For major changes, please open an issue first to discuss your ideas.

---

## 📜 License
This project is licensed under the MIT License.
