# 🧠 Neural Digit Classifier (MNIST ANN)

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/Keras-Neural%20Net-D00000?style=for-the-badge&logo=keras&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
</p>

An Artificial Neural Network (ANN) for handwritten digit recognition on the MNIST dataset.

## Data
MNIST, loaded with `keras.datasets.mnist`: 60,000 training and 10,000 test images (28×28 grayscale), pixel values scaled to [0, 1].

## Model
Fully connected Keras `Sequential` network:

`Flatten (784) → Dense 128 → Dense 128 → Dense 128 → Dense 70 (ReLU) → Dense 10 (softmax)`

143,244 trainable parameters, Adam optimizer, sparse categorical cross-entropy, 60 epochs.

## Results
| Metric | Value |
|---|---|
| Test accuracy (10,000 images) | **95.32%** |

Training accuracy reached 100% while validation loss kept rising, so the model overfits; dropout, early stopping or a CNN are the next steps.

## How to run
```bash
pip install tensorflow scikit-learn matplotlib
jupyter notebook mnist.ipynb
```

## 📁 Repository Structure
```text
MNIST--ANN/
├── ⚙️ mnist.ipynb    # Training pipeline, network architecture & evaluation code
└── 📄 README.md      # Project documentation
```
