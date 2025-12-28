
# Full Body & Hand Pose Detection using OpenCV and MediaPipe

This project demonstrates **real-time full body pose detection combined with hand tracking** using **OpenCV** and **MediaPipe**.  
It captures live video from a webcam, detects body and hand landmarks, and displays them side-by-side with the original video feed.

---

## 🚀 Features
- Real-time webcam input
- Full body pose detection
- Two-hand tracking support
- Skeleton rendering on a black background
- Side-by-side visualization (Original + Detected Pose)
- Lightweight and beginner-friendly ML project

---

## 🧠 Technologies Used
- Python
- OpenCV
- NumPy
- MediaPipe

---

## 📂 Project Structure
```
pose-detection/
│
├── pose_detection.py   # Main Python script
├── README.md           # Project documentation
```

---

## ⚙️ Installation

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/pose-detection.git
cd pose-detection
```

### 2. Install Dependencies
Make sure Python 3.8+ is installed.

```bash
pip install opencv-python mediapipe numpy
```

---

## ▶️ How to Run
```bash
python pose_detection.py
```

- Press **`q`** to quit the application.

---

## 📸 Output
- Left side: Live webcam feed
- Right side: Pose & hand landmarks drawn on a black background

---

## 🧩 How It Works
1. Captures frames using OpenCV
2. Converts frames to RGB
3. Uses MediaPipe Pose for body detection
4. Uses MediaPipe Hands for hand tracking
5. Draws landmarks and connections
6. Displays combined output

---

## 📌 Use Cases
- Computer vision learning
- Human pose analysis
- Gesture recognition projects
- AI/ML academic projects
- Internship & portfolio projects

---

## 🔮 Future Improvements
- Gesture classification
- Pose-based activity recognition
- FPS optimization
- Record detected pose data

---

## 🧑‍💻 Author
**Sibgha Mursaleen**  
Engineering Student

---

## 📜 License
This project is open-source and free to use for educational purposes.
