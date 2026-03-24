Here’s a **clean, professional, portfolio-level README.md** tailored for your advanced lane detection pipeline 👇

---

# 🚗 Advanced Lane Detection Pipeline (Computer Vision)

## 🎥 Explanation Video

https://drive.google.com/drive/folders/1mM6702gmuPLONdZt8-PhSMzvr-EIoDAw?usp=sharing

---

## 📌 Overview

This project implements an **advanced lane detection pipeline** using classical computer vision techniques. It improves upon basic lane detection by incorporating:

* Camera calibration & distortion correction
* Color + gradient thresholding
* Bird’s Eye View (Perspective Transform)
* Histogram-based lane detection
* Polynomial curve fitting
* Lane curvature estimation
* Lane area visualization

The system processes a video (`challenge.mp4`) and outputs a new video with **detected lanes and driving area overlay**.

---

## 🧠 Pipeline Breakdown

### 1. Camera Calibration & Undistortion

* Removes lens distortion using calibration matrix (`mtx`, `dist`)
* Uses:

```python
cv2.undistort()
```

---

### 2. Color & Gradient Thresholding

* Combines multiple filters:

  * RGB
  * HLS
  * HSV
  * Gradient thresholds
* Enhances lane visibility under different lighting conditions

📁 Module: `ALD_COLORANDGRAD.py`

---

### 3. Bird’s Eye View (BEV)

* Warps the road into top-down view
* Makes lane lines **parallel and easier to detect**

📁 Module: `ALD_BEV.py`

---

### 4. Normalization

* Converts image into range **[0,1]**
* Improves numerical stability

---

### 5. Histogram + Sliding Window + Polynomial Fit

* Detects lane pixels using histogram peaks
* Fits **2nd degree polynomial**:

  [
  x = ay^2 + by + c
  ]

📁 Module: `ALD_HISTOGRAM.py`

---

### 6. Radius of Curvature Calculation

Lane curvature is calculated using:

[
R = \frac{(1 + (2ay + b)^2)^{3/2}}{|2a|}
]

* Helps estimate steering behavior
* Computed for both left & right lanes

---

### 7. Lane Visualization

* Creates a **green polygon** between lanes
* Warps back to original perspective
* Overlays on original frame

---

## 🛠️ Requirements

Install dependencies:

```bash
pip install opencv-python numpy matplotlib nbimporter
```

---

## ▶️ Usage

1. Place input video:

```
challenge.mp4
```

2. Run the script:

```bash
python main.py
```

3. Output:

* Processed video: `output_lane_detection.avi`
* Live visualization window

Press **`q`** to exit.

---

## 📂 Project Structure

```
.
├── main.py
├── challenge.mp4
├── output_lane_detection.avi
├── ALD_CAMERA_CAL.py
├── ALD_COLORANDGRAD.py
├── ALD_BEV.py
├── ALD_HISTOGRAM.py
├── ALD_Updated_Lane_search.py
└── README.md
```

---

## ⚙️ Key Concepts Used

* Perspective Transformation
* Edge Detection
* Color Space Filtering
* Sliding Window Search
* Polynomial Curve Fitting
* Lane Curvature Estimation

---

## 🚀 Features

✔ Robust lane detection under varying lighting
✔ Handles curved lanes
✔ Real-time processing
✔ Modular pipeline (easy to extend)

---

## 🔧 Parameters You Can Tune

* Threshold values in `Color_and_Grad()`
* BEV transformation points
* Histogram window size
* Polynomial smoothing
* Curvature sensitivity

---

## 🧪 Future Improvements

* Lane departure warning system
* Vehicle position offset from center
* Integration with steering control
* Deep learning-based segmentation (e.g., U-Net)
* Real-time optimization with GPU

---

## 🤝 Contributing

Feel free to fork and improve the project. Suggestions and PRs are welcome!

---

## 📜 License

This project is open-source under the MIT License.

---

