# 🧘 AI Yoga Trainer

A real-time AI-based yoga pose detection and voice-guided training system that analyzes human posture using a webcam and provides live feedback to ensure correct and safe yoga practice.

---

## 📌 Overview

Practicing yoga without proper guidance can lead to incorrect posture and potential injuries. This project addresses that problem by using **computer vision and machine learning** to detect yoga poses in real time and guide users through voice instructions, corrections, and pose validation.

The system works completely offline using a standard webcam and does not require any additional sensors or wearable devices.

---

## 🚀 Features

- Real-time human pose detection using **MediaPipe Pose**
- Machine learning–based yoga pose classification
- Smooth confidence tracking to avoid false detections
- Pose hold validation using time-based logic
- Step-by-step **voice guidance and corrections**
- Live hints for posture improvement
- Visual UI with reference pose images and progress bars
- Keyboard-based pose navigation

---

## 🧘 Supported Yoga Poses

- Downward Dog (Adho Mukha Svanasana)
- Goddess Pose (Utkata Konasana)
- Tree Pose (Vrikshasana)
- Warrior II (Virabhadrasana II)
- Plank Pose

---

## 🛠️ Tech Stack

- **Python**
- **OpenCV** – video capture and UI rendering
- **MediaPipe** – real-time pose landmark detection
- **NumPy** – mathematical computations
- **Scikit-learn (Joblib)** – pose classification model
- **pyttsx3** – offline text-to-speech voice feedback

---

## 📂 Project Structure

