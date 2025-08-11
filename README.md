# Face Emotion Recognition

A simple deep learning project that detects human emotions from facial images in real time.  
Built with **Python**, **TensorFlow/Keras**, and **OpenCV**, it can recognize emotions like **Happy**, **Sad**, **Angry**, **Surprise**, and **Neutral**.

---

## Features
- Trains a CNN on a face emotion dataset
- Saves and loads trained models (`.h5`)
- Shows accuracy/loss graphs and confusion matrix
- Works with your webcam for live emotion detection

---

## Dataset
The dataset should be arranged like this:
```
data/
   train/
      angry/
      happy/
      sad/
      surprise/
      neutral/
   test/
      angry/
      happy/
      sad/
      surprise/
      neutral/
```
You can use datasets like **FER2013** or your own images.

---

## How to Run

1. **Clone the repo**
```bash
git clone https://github.com/Amith-appi-85/face-emotion-recognition.git
cd face-emotion-recognition
```

2. **Install requirements**
```bash
pip install -r requirements.txt
```

3. **Train the model**
```bash
python train.py
```

4. **Test/Evaluate**
```bash
python evaluate.py
```

5. **Run real-time detection**
```bash
python realtime_emotion.py
```

---

## Tech Used
- Python
- TensorFlow / Keras
- OpenCV
- NumPy, Pandas
- Matplotlib, Seaborn

---

## Author
**Amith S**  
[GitHub](https://github.com/Amith-appi-85)
