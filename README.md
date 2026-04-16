# 🧠 Computer Aided Monitoring System For Alzheimers Disease


## 👋 Overview

The **Alzheimer's Disease Progress Tracker** is a Python-based application designed to analyze and compare MRI brain images to estimate disease progression.

This tool uses **image processing techniques** to evaluate pixel-level differences between two MRI scans and provides a simple progress indicator.

---

## 🚀 Features

* 📊 Compare two MRI brain images
* 🧠 Estimate Alzheimer's progression using image analysis
* 🖼️ Image preprocessing (grayscale, blur, thresholding)
* 📈 Visual comparison using Matplotlib
* 🖥️ User-friendly interface with file selection (Tkinter)
* ℹ️ Built-in Alzheimer’s disease information section

---

## 🛠️ Technologies Used

* **Python**
* **OpenCV (cv2)** – Image processing
* **NumPy** – Numerical computations
* **Matplotlib** – Visualization
* **Tkinter** – GUI file selection

---

## ⚙️ How It Works

1. User selects two MRI images
2. Images are preprocessed:

   * Converted to grayscale
   * Noise reduced using Gaussian blur
   * Binary threshold applied
3. Pixel analysis is performed:

   * White pixels vs black pixels
4. Progress is calculated based on pixel differences
5. Results are displayed with:

   * Percentage change
   * Visual comparison

---

## ▶️ How to Run

1. Install required libraries:

   ```bash
   pip install opencv-python numpy matplotlib
   ```

2. Run the script:

   ```bash
   python your_script_name.py
   ```

3. Choose options from menu:

   * View Alzheimer’s information
   * Calculate progress using MRI images

---

## 📂 Project Structure

```id="f9x3jd"
project-folder/
│── main.py
│── README.md
```

---

## 📊 Sample Output

* Displays **progress percentage**
* Shows processed MRI images side-by-side
* Provides basic interpretation message

---

## ⚠️ Disclaimer

This project is for **educational and research purposes only**.
It is **not a medical diagnostic tool** and should not be used for clinical decisions.

---

## 📈 Future Enhancements

* Integrate Machine Learning models for better prediction
* Add support for large medical datasets
* Improve accuracy using advanced image segmentation
* Build full GUI dashboard



⭐ If you found this project useful, consider giving it a star!
