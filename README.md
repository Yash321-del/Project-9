# 👁 Male vs Female Eye Detection using K-Nearest Neighbors (KNN)

## 📌 Project Overview

This project is a Machine Learning web application developed using **Python**, **Scikit-learn**, and **Streamlit**. It predicts whether an uploaded eye image belongs to a **Male** or **Female** using the **K-Nearest Neighbors (KNN)** classification algorithm.

The model is trained on a dataset containing thousands of male and female eye images and is deployed using **Streamlit Community Cloud**.

---

## 🚀 Features

- Upload an eye image (.jpg, .jpeg, .png)
- Automatic image preprocessing
- Predicts Male or Female
- Displays prediction confidence
- Simple and user-friendly Streamlit interface
- Fast real-time prediction

---

## 🛠️ Technologies Used

- Python
- Streamlit
- Scikit-learn
- OpenCV
- NumPy
- Pillow
- Joblib

---

## 📂 Project Structure

```
Male-Female-Eye-Detection/
│
├── app.py
├── train.py
├── requirements.txt
├── README.md
├── eye_gender_knn.pkl
│
└── Male and Female Eyes Dataset/
    ├── femaleeyes/
    └── maleeyes/
```

---

## 📊 Dataset

The dataset contains eye images divided into two classes:

- Female Eyes
- Male Eyes

The images are resized to **64 × 64 pixels**, converted to grayscale, and flattened before training the KNN classifier.

---

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/yourusername/Male-Female-Eye-Detection.git
```

### Navigate to the Project Folder

```bash
cd Male-Female-Eye-Detection
```

### Install Required Packages

```bash
pip install -r requirements.txt
```

---

## 🧠 Train the Model

Run the following command:

```bash
python train.py
```

After training, the model file `eye_gender_knn.pkl` will be created automatically.

---

## ▶️ Run the Streamlit App

```bash
streamlit run app.py
```

The application will open automatically in your web browser.

---

## 📷 How to Use

1. Open the Streamlit application.
2. Upload an eye image.
3. Wait for the prediction.
4. View the predicted class (Male/Female) and confidence score.

---

## 📈 Machine Learning Algorithm

- Algorithm: K-Nearest Neighbors (KNN)
- Image Size: 64 × 64
- Image Type: Grayscale
- Train-Test Split: 80% Training, 20% Testing

---

## 📌 Future Improvements

- Replace KNN with a CNN model for higher accuracy.
- Add support for webcam image capture.
- Improve UI with advanced visualization.
- Deploy using Docker and cloud platforms.

---

## 👨‍💻 Author

**Yash Prajapati**

B.Tech (Information Technology)

Machine Learning & Streamlit Project

---

## ⭐ Acknowledgements

- Streamlit
- Scikit-learn
- OpenCV
- NumPy
- Pillow

---

## 📜 License

This project is developed for educational purposes.
