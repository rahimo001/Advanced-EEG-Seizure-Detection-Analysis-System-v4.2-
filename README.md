# Advanced-EEG-Seizure-Detection-Analysis-System-v4.2-
Advanced EEG seizure detection system with PyQt5 GUI integrating ML (SVM, RF) and deep learning (CNN, LSTM). Supports real-time analysis, spike/artifact detection, hybrid AI fusion, and rich visualizations using the Bonn EEG dataset for research and clinical applications.
Here’s a **complete and professional description + requirements** for your project, ideal for your **GitHub README.md**:

---

## 🧠 Advanced EEG Seizure Detection & Analysis System (v4.2)

### 📋 Project Description

This project is an advanced **EEG-based seizure detection and prediction system** built in **Python** with a **PyQt5 graphical interface**.
It enables researchers and clinicians to **analyze EEG signals**, **train AI models**, and **visualize seizure events** in real time.

It integrates **traditional machine learning (SVM, Random Forest)** with **deep learning architectures (CNN, LSTM)**, along with **heuristic and hybrid models** for optimal seizure classification.

The system supports:

* Automatic **data loading** from the **Bonn EEG dataset**.
* **Spike and artifact detection** (EOG, EMG, ECG).
* **Feature extraction** (statistical, spectral, and spike-based).
* **Real-time seizure detection** with adjustable thresholds.
* **Model training, saving, and loading**.
* **Visualization tabs**: EEG signal, confusion matrices, ROC curves, PCA, power spectrum, feature importance, and more.
* **Hybrid AI ensemble** combining all models for improved performance.
* Full **export support** (metrics, figures, trained models).

---

### 🚀 Features

✅ Multi-model training: SVM, Random Forest, CNN, LSTM, Heuristic, and Hybrid
✅ Advanced feature extraction (energy, entropy, Hjorth, band power)
✅ Real-time EEG analysis and seizure alerts
✅ Interactive PyQt5 GUI with dark/light mode
✅ Model comparison with metrics (accuracy, F1, AUC, MCC, sensitivity, specificity)
✅ Configurable detection thresholds
✅ Artifact detection (EOG, EMG, ECG)
✅ Save/Load trained models and configurations
✅ Supports **Bonn EEG dataset** (Z/O/N/F/S sets)

---

### 🧩 Requirements

Create a file named **`requirements.txt`** with the following:

```txt
numpy
pandas
matplotlib
seaborn
scipy
scikit-learn
pyqt5
pyqtgraph
tensorflow
joblib
pickle-mixin
```

You can install them using:

```bash
pip install -r requirements.txt
```

---

### 🧠 How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/yourusername/eeg-seizure-detection.git
   cd eeg-seizure-detection
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Run the application:

   ```bash
   python ain.py
   ```

4. Load the Bonn EEG dataset (subfolders `N` and `S` required):

   ```
   /dataset/
      ├── N/
      │   ├── file1.txt
      │   └── ...
      ├── S/
      │   ├── file1.txt
      │   └── ...
   ```

5. Train, visualize, and analyze EEG signals directly from the GUI.

---

### 📊 Output Examples

* Model metrics (accuracy, F1, AUC)
* ROC and confusion matrices
* Spike and artifact visualization
* Power spectrum and PCA visualization

---

### 💾 Saving and Loading Models

Models, scaler, and metrics are saved automatically as:

```
/saved_models/
   ├── rf_model.joblib
   ├── svm_model.joblib
   ├── cnn_model.keras
   ├── lstm_model.keras
   ├── scaler.joblib
   ├── metadata.json
   └── metrics.pkl
```

---

### 🧑‍💻 Author

**Developed by:** BOUABDALLAH ABDRAHIM
**Project Lead:** BOUABDALLAH ABDRAHIM
**Email:** bouabdallahabdrahim@gmail.com

**Version:** 4.2
**License:** MIT

---


