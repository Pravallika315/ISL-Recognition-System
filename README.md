🤟 Indian Sign Language Recognition System

A real-time Indian Sign Language (ISL) Recognition System developed using MediaPipe Holistic and Machine Learning. The system detects hand, face, and pose landmarks from a webcam feed and predicts Indian Sign Language phrases in real time.

📌 Project Overview

Communication can be challenging for deaf and mute individuals when people around them are unfamiliar with sign language. This project aims to bridge that gap by automatically recognizing Indian Sign Language gestures using computer vision and machine learning techniques.

The system uses MediaPipe Holistic for landmark extraction and compares multiple machine learning models including ANN, LSTM, and Random Forest. Based on experimental results, Random Forest was selected as the final deployment model.

---

 🚀 Features

- Real-time sign language recognition using webcam
- MediaPipe Holistic landmark extraction
- Recognition of 41 Indian Sign Language phrases
- Comparison of ANN, LSTM, and Random Forest models
- Random Forest based live prediction system
- OpenCV visualization with confidence score display
- Lightweight and fast inference

---

🛠️ Technologies Used

 Programming Language
- Python

Libraries & Frameworks
- OpenCV
- MediaPipe
- NumPy
- Scikit-learn
- TensorFlow / Keras
- Joblib
- Jupyter Notebook

---

# 📂 Project Structure


Indian-Sign-Language-Recognition-System
│
├── notebooks
│   ├── train_ann.ipynb
│   ├── train_lstm_mpdata.ipynb
│   ├── train_rf_mpdata.ipynb
│   └── predict_rf.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore


---

 📊 Dataset

Dataset Used:

Dataset of Common Phrases in Indian Sign Language (ISL)

- 41 Indian Sign Language phrases
- 30 samples per class
- Captured under varying lighting conditions
- Includes face, pose, and hand gestures

---

#🔍 Data Processing Pipeline

1. Capture webcam images
2. Extract landmarks using MediaPipe Holistic
   - Face Landmarks
   - Pose Landmarks
   - Left Hand Landmarks
   - Right Hand Landmarks
3. Convert landmarks into numerical feature vectors
4. Train machine learning models
5. Perform real-time prediction using Random Forest

---

# 🤖 Models Evaluated

 Artificial Neural Network (ANN)
- Fully connected neural network
- Tested on extracted landmark features

 Long Short-Term Memory (LSTM)
- Sequence-based deep learning model
- Trained on landmark sequences

 Random Forest Classifier
- Ensemble machine learning model
- Best performing model
- Selected for deployment

---
# 🤟 Supported ISL Phrases

The system is trained to recognize the following 41 Indian Sign Language phrases:

- aboard
- afternoon
- bad
- beside
- byebye
- camera
- car
- college
- come
- computer
- day
- evening
- food
- friend
- good
- hello
- help
- house
- I
- iloveyou
- man
- morning
- namaste
- night
- no
- place
- please
- question
- school
- sign
- sorry
- strong
- sweet
- teacher
- thanks
- time
- understand
- water
- week
- woman
- yes

---
 📈 Results

| Model | Accuracy |
|---------|----------|
| ANN | 3.66% |
| LSTM | Evaluated |
| Random Forest | 91.46% |

### Final Model Selected

✅ Random Forest Classifier

Reasons:
- Highest accuracy
- Faster training time
- Faster inference
- Better performance on extracted landmark features
- Suitable for real-time applications

---

🎥 Real-Time Prediction

The prediction system:

- Accesses webcam feed
- Detects landmarks using MediaPipe
- Extracts feature vectors
- Uses trained Random Forest model
- Displays predicted ISL phrase with confidence score

---

💻 Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/Indian-Sign-Language-Recognition-System.git
cd Indian-Sign-Language-Recognition-System
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

▶️ Running the Project

# Train Models


train_ann.ipynb
train_lstm_mpdata.ipynb
train_rf_mpdata.ipynb

# Run Real-Time Prediction

predict_rf.ipynb


Press **ESC** to exit the webcam window.

---

📌 Future Improvements

- Expand vocabulary beyond 41 phrases
- Add sentence formation capability
- Integrate Text-to-Speech conversion
- Deploy as a web application
- Mobile application support
- Improve robustness under varying environments

---

👩‍💻 Author

Pravallika Uddandam

B.Tech Computer Science (AI & ML)

GitHub:
https://github.com/Pravallika315

---

⭐ Project Highlights

- Computer Vision Project
- Machine Learning Classification
- Real-Time Gesture Recognition
- MediaPipe Landmark Processing
- Indian Sign Language Translation
- Model Comparison Study (ANN vs LSTM vs Random Forest)
