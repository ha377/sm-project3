# Project 3 — MNIST Classifiers

This repository contains several example implementations of classifiers trained and evaluated on the MNIST dataset: a CNN (Keras/TensorFlow), K-Nearest Neighbors, Support Vector Machine, and a Random Forest classifier.

**Repository Structure**
- `CNN_Keras/` — Keras/TensorFlow CNN example and helper `cnn/` package.
- `cnn/` — neural network implementation used by the Keras example.
- `knn/` — KNN implementation and MNIST dataset loader.
- `svm/` — SVM implementation and MNIST dataset loader.
- `random forest/` — Random Forest classifier (`rfc.py`) and its MNIST loader.
- `Images/` — (optional) images used by examples or outputs.

**Quick Start**
1. Use a standard CPython install (CPython 3.12 is recommended on Windows).
2. Create and activate a virtual environment, then install required packages:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1    # PowerShell
pip install --upgrade pip
pip install numpy scikit-learn matplotlib pillow tensorflow keras
```

3. Run the examples (from the repository root):

```powershell
# CNN (Keras/TensorFlow)
python CNN_Keras/CNN_MNIST.py

# KNN
python knn/knn.py

# SVM
python svm/svm.py

# Random Forest (note folder name contains a space on Windows)
python "random forest/rfc.py"
```

**MNIST Dataset**
- Each algorithm folder contains a `MNIST_Dataset_Loader/` subfolder that expects the raw IDX files in its `dataset/` directory (train-images, train-labels, t10k-images, t10k-labels).
- If the dataset files are missing, some scripts include a synthetic MNIST fallback so the code can still run for testing (see individual loaders).

**Notes & Troubleshooting**
- If you use an MSYS/MinGW-built Python, some binary wheels (numpy/scikit-learn) may not be compatible. For smooth installs, prefer the standard CPython distribution on Windows (for example, the installer from python.org).
- If you see issues installing `tensorflow` on Windows, consult TensorFlow's official installation guide for the correct package for your Python version.

**Files to Inspect**
- CNN example: CNN_Keras/CNN_MNIST.py
- KNN script: knn/knn.py
- SVM script: svm/svm.py
- Random Forest script: random forest/rfc.py

**Author**
Harshavardhan Reddy
