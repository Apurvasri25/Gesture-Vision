# 🖐️ Gesture Vision

A real-time, touchless **hand gesture controlled filter app** built with Python, OpenCV and MediaPipe. Pinch your fingers to switch between visual filters, or use both hands to draw a box and apply a filter only inside it.



---

## ✨ Features

- **Real-time hand tracking** using MediaPipe Hands (21 landmarks per hand, up to 2 hands)
- **Pinch gesture control** to switch filters without touching the keyboard or mouse
  - Right-hand pinch → **next** filter
  - Left-hand pinch → **previous** filter
- **Box filter mode:** when both hands are visible, the thumb tips and index tips form a box, and the selected filter is applied **only inside that box**
- **6 filters:** None, Gray, Thermal, Invert, Sketch, Vintage (sepia)
- **On-screen HUD** showing active gesture, box status and controls
- **Mirror view** for a natural, selfie-style experience
- **1-second cooldown** between switches to avoid accidental rapid cycling

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| OpenCV | Webcam capture, image processing, filters, drawing |
| MediaPipe | Hand detection and landmark tracking |
| NumPy | Masks, matrices and array operations |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.9 – 3.11 (recommended)
- A working webcam

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Apurvasri25/Gesture-Vision.git
cd Gesture-Vision

# 2. (Optional) create a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # macOS / Linux

# 3. Install dependencies
pip install -r requirements.txt
```

### Run

```bash
python hand-ditaction.py
```

Press **Q** to quit.

---

## 🎮 Controls

| Gesture | Action |
|---------|--------|
| Pinch (thumb + index) with **right hand** | Next filter |
| Pinch (thumb + index) with **left hand** | Previous filter |
| Show **both hands** | Activates the box; the filter applies only inside it |
| Press **Q** | Quit |

**Box corners:** left thumb tip (L4), right thumb tip (R4), right index tip (R8), left index tip (L8).

---

## 🧠 How It Works

1. **Capture:** OpenCV reads frames from the webcam and flips them horizontally (mirror view).
2. **Detect:** Each frame is converted to RGB and passed to MediaPipe Hands, which returns 21 normalized landmarks per hand.
3. **Pinch detection:** The pixel distance between the thumb tip (landmark 4) and index tip (landmark 8) is computed with `math.hypot`. If it is below **50 px**, a pinch is registered.
4. **Debounce:** A 1-second cooldown stops one pinch from switching several filters at once.
5. **Filter box:** The four fingertip points form a polygon mask (`cv2.fillPoly`). The filter is applied to the frame, and the filtered pixels are kept inside the mask while the original pixels are kept outside it.

### Filters

| Filter | Technique |
|--------|-----------|
| GRAY | `cvtColor` to grayscale |
| THERMAL | Grayscale + `applyColorMap` (JET) |
| INVERT | `bitwise_not` |
| SKETCH | Grayscale → invert → Gaussian blur → color-dodge (`divide`) |
| VINTAGE | Sepia 3×3 color matrix with `cv2.transform` |

---

## 📁 Project Structure

```
Gesture-Vision/
├── hand-ditaction.py   # Main application
├── requirements.txt    # Python dependencies
├── scratch/            # Experiments and test scripts
├── .gitignore
└── README.md
```

---

## ⚠️ Known Limitations

- The pinch threshold is a fixed 50 px, so it depends on your distance from the camera.
- Detection quality drops in poor lighting or with a cluttered background.
- Gestures are **rule-based** (landmark geometry on top of MediaPipe's pretrained models); no custom model is trained.
- The filter is computed on the whole frame, even though only the box region is displayed.

---

## 🔮 Future Improvements

- Normalize the pinch distance by hand size so it works at any distance
- Smooth landmarks to reduce jitter
- Crop to the box region before filtering for better FPS
- Add an FPS counter and performance benchmarks
- Add more gestures (swipe, fist, open palm) and more filters
- Save screenshots or record video with a gesture

---

## 👩‍💻 Author

**Apurvasri K**
B.E. Computer Science and Engineering, V.S.B College of Engineering Technical Campus

[GitHub](https://github.com/Apurvasri25) · [LinkedIn](https://www.linkedin.com/in/apurvasri-k-921876293/) · [Portfolio](https://apurvasrik-portfolio.vercel.app/)

---

⭐ If you found this project interesting, consider giving it a star!
