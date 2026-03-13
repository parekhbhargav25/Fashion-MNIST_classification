# Fashion-MNIST Classification

A simple TensorFlow-based image classification notebook that trains a small convolutional neural network (CNN) on the Fashion-MNIST dataset.

## 📌 What this repository contains

- `Fashion-MNIST.ipynb`: A Jupyter notebook that:
  - Loads the Fashion-MNIST dataset from `tf.keras.datasets`
  - Normalizes the pixel values
  - Builds a small CNN model with `Conv2D`, `MaxPooling2D`, and `Dense` layers
  - Trains the model using an `EarlyStopping` callback
  - Evaluates the model and visualizes predictions and training curves

## 🚀 Getting Started (Run Locally)

### 1) Clone the repo

```bash
git clone https://github.com/<your-username>/Fashion-MNIST_classification.git
cd Fashion-MNIST_classification
```

### 2) Create a Python environment (recommended)

```bash
python -m venv .venv
source .venv/bin/activate  # macOS / Linux
# .venv\Scripts\activate  # Windows
```

### 3) Install dependencies

```bash
pip install -r requirements.txt
```

> ⚠️ System dependency: `graphviz` (required for `pydot`)
> - macOS (Homebrew): `brew install graphviz`
> - Ubuntu/Debian: `sudo apt-get install graphviz`

### 4) Open the notebook

Launch Jupyter Lab or Notebook:

```bash
jupyter lab
```

Then open `Fashion-MNIST.ipynb` and run the cells.

## ✅ What You’ll See

- A sample grid of training images with labels
- Model training progress (loss & accuracy)
- Final test accuracy printed in the notebook
- A prediction visualization for a test image
- Training vs validation loss curve

## 📌 Notes

- The notebook uses `EarlyStopping` to prevent overfitting and stop training when validation loss stops improving.
- The dataset is small and should train quickly on modern hardware (CPU + GPU).

---

If you want to extend this project, consider:
- Adding data augmentation
- Trying different architectures (e.g., ResNet-style, MobileNet)
- Saving/loading model weights for later inference
- Adding a simple Flask/FastAPI web demo
