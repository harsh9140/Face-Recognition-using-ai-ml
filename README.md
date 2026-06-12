# 🎭 Face Recognition System using OpenCV and KNN

A real-time Face Recognition System built with **Python**, **OpenCV**, and **NumPy**. This project uses the **K-Nearest Neighbors (KNN)** algorithm for face classification and **Haar Cascade Classifiers** for face detection.

The system allows users to create a custom face dataset and recognize known faces in real-time through a webcam.

---

## 📌 Features

✅ Real-time face detection using OpenCV

✅ Face dataset creation from webcam

✅ Face recognition using K-Nearest Neighbors (KNN)

✅ Supports multiple users

✅ Lightweight and beginner-friendly implementation

✅ No external machine learning frameworks required

---

## 🛠️ Tech Stack

- Python 3.x
- OpenCV
- NumPy

---

## 📂 Project Structure

```text
Face-Recognition-KNN/
│
├── data/
│   ├── Harsh.npy
│   ├── John.npy
│   └── ...
│
├── face_data_collection.py
├── face_recognition.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/<your-username>/Face-Recognition-KNN.git
cd Face-Recognition-KNN
```

### 2️⃣ Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 📸 Step 1: Create Face Dataset

Run the dataset collection script:

```bash
python face_data_collection.py
```

Enter your name when prompted:

```text
Enter the name of the person: Harsh
```

### What Happens?

- Webcam opens
- Face is detected automatically
- Face samples are captured and stored
- Data is saved as a NumPy file

Example:

```text
data/Harsh.npy
```

Press **Q** to stop capturing and save the dataset.

---

## 🤖 Step 2: Start Face Recognition

Run:

```bash
python face_recognition.py
```

### What Happens?

- Loads all saved datasets from the `data/` directory
- Detects faces from webcam feed
- Predicts identity using KNN
- Displays the person's name above the detected face

Press **Q** to exit.

---

## 🧠 How the Recognition Works

### Face Detection

The project uses OpenCV's Haar Cascade Classifier:

```python
haarcascade_frontalface_alt.xml
```

to detect human faces in real time.

### Face Representation

Each detected face is:

1. Converted to grayscale
2. Resized to 100 × 100 pixels
3. Flattened into a feature vector

### Classification using KNN

For every detected face:

1. Calculate Euclidean distance from all training samples
2. Select the K nearest neighbors
3. Perform majority voting
4. Predict the most frequent label

Default value:

```python
k = 5
```

---

## 📊 Workflow

```text
Collect Face Data
        │
        ▼
Save Dataset (.npy)
        │
        ▼
Load Training Data
        │
        ▼
Detect Face
        │
        ▼
Apply KNN Classification
        │
        ▼
Display Predicted Name
```

---

## 📷 Demo

### Dataset Collection

Add your screenshot here:

```markdown
![Dataset Collection](screenshots/data_collection.png)
```

### Face Recognition

Add your screenshot here:

```markdown
![Face Recognition](screenshots/face_recognition.png)
```

---

## 📝 Requirements

Create a `requirements.txt` file:

```text
opencv-python
numpy
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## 🚀 Future Improvements

- Deep Learning-based Face Recognition
- Face Embeddings (FaceNet / Dlib)
- Attendance Management System
- GUI Application using Tkinter or PyQt
- Database Integration
- Cloud Deployment
- Multi-face Tracking

---

## 🐛 Known Limitations

- Sensitive to lighting conditions
- Works best with frontal faces
- Recognition accuracy depends on dataset quality
- KNN becomes slower with larger datasets

---

## 🤝 Contributing

Contributions are welcome!

If you'd like to improve the project:

1. Fork the repository
2. Create a feature branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Add feature"
```

4. Push to your branch

```bash
git push origin feature-name
```

5. Open a Pull Request

---

## 👨‍💻 Author

**Harsh Patel**

If you found this project useful, consider giving it a ⭐ on GitHub!

---

## 📄 License

This project is licensed under the MIT License.

Feel free to use, modify, and distribute it for educational and personal projects.
