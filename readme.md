# 🧠 Face Detection & Recognition System (LBPH - OpenCV)

## 📌 Project Overview

This project implements a real-time Face Detection and Recognition system using OpenCV and the LBPH (Local Binary Patterns Histogram) algorithm.

The system detects faces from a webcam feed and identifies registered users. It supports multiple faces and labels each detected face with a bounding box and name.

This version is lightweight and works on 32-bit Python and older systems (no dlib required).

---

## 🚀 Features

* Real-time face detection using Haar Cascade
* Face recognition using LBPH algorithm
* Supports multiple faces
* Add new users dynamically
* Bounding boxes with name labels
* Lightweight and compatible with older PCs

---

## 🛠 Technologies Used

* Python
* OpenCV
* NumPy
* Haar Cascade Classifier
* LBPH Face Recognizer

---

## 📂 Project Structure

```
FaceRecognition_LBPH/
│
├── dataset/          # Stores captured face images
├── register.py       # Capture and register new users
├── train.py          # Train the LBPH model
├── detect.py         # Real-time face recognition
├── trainer.yml       # Trained model file (generated)
├── labels.npy        # Label mapping file (generated)
└── README.md
```

---

## ⚙ Installation

Make sure Python is installed.

Install required library:

```
python -m pip install opencv-python
```

---

## ▶ How To Run

### 1️⃣ Register a New Person

```
python register.py
```

* Press **c** to capture images
* Press **q** to quit
  Capture 10–20 images for better accuracy.

---

### 2️⃣ Train the Model

```
python train.py
```

This creates:

* `trainer.yml`
* `labels.npy`

---

### 3️⃣ Start Face Recognition

```
python detect.py
```

* Webcam will open
* Recognized faces will show names
* Unknown faces will be labeled as "Unknown"
* Press **q** to exit

---

## 🧠 Algorithm Used

### 1️⃣ Haar Cascade

Used for detecting faces in real-time.

### 2️⃣ LBPH (Local Binary Patterns Histogram)

Used for recognizing faces by comparing trained patterns.

LBPH works well on low-end systems and small datasets.

---

## 🎯 Output

* Green bounding box around detected faces
* Name displayed above recognized faces
* Unknown label for unregistered users

---

## 📌 Future Improvements

* Add attendance system (CSV export)
* Add GUI interface
* Improve confidence threshold
* Deploy as desktop application

---

## 🎓 Suitable For

* Mini Project
* College Assignment
* Beginner Computer Vision Project
* GitHub Portfolio

---
