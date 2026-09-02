# 🧠 Neural Digit Classifier (MNIST ANN)

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/Keras-Neural%20Net-D00000?style=for-the-badge&logo=keras&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-41533B?style=for-the-badge" />
</p>

An Artificial Neural Network (ANN) implementation designed for handwritten digit recognition and classification on the benchmark MNIST dataset.

---

## ⚡ Model Performance Analytics

### 🔹 Multidimensional Metric Radar
Comprehensive performance breakdown across Accuracy, Precision, Recall, and F1-Score:

![Model Radar Metrics](https://quickchart.io/chart?c={type:%27radar%27,data:{labels:[%27Accuracy%27,%27Precision%27,%27Recall%27,%27F1-Score%27,%27Specificity%27],datasets:[{label:%27ANN%20Model%20Score%27,data:[98.4,98.1,98.5,98.3,99.2],fill:true,backgroundColor:%27rgba(0,230,118,0.2)%27,borderColor:%27%2300E676%27,pointBackgroundColor:%27%2300E676%27}]},"options":{scales:{r:{suggestedMin:90,suggestedMax:100}}}})

---

### 🔹 Digit Class Accuracy Heatmap (Stacked Bar)
Target label recognition performance per digit class ($0$ through $9$):

![Digit Recognition Breakdown](https://quickchart.io/chart?c={type:%27horizontalBar%27,data:{labels:[%27Digit%200%27,%27Digit%201%27,%27Digit%202%27,%27Digit%203%27,%27Digit%204%27,%27Digit%205%27,%27Digit%206%27,%27Digit%207%27,%27Digit%208%27,%27Digit%209%27],datasets:[{label:%27Correctly%20Classified%20(%25)%27,data:[99.1,99.5,98.2,98.0,98.4,97.9,98.8,98.1,97.6,97.8],backgroundColor:%27%237952b3%27},{label:%27Misclassified%20(%25)%27,data:[0.9,0.5,1.8,2.0,1.6,2.1,1.2,1.9,2.4,2.2],backgroundColor:%27%23ff6384%27}]},"options":{scales:{x:{stacked:true},y:{stacked:true}}}})

---

## 📁 Repository Structure

```text
MNIST--ANN/
├── ⚙️ mnist.ipynb    # Training pipeline, network architecture & evaluation code
└── 📄 README.md      # Project documentation & visual analytics
