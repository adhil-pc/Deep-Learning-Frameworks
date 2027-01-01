# Deep Learning Frameworks

Practice notebooks for learning the two main deep learning frameworks, TensorFlow/Keras and PyTorch: from basic tensor operations to custom layers, custom models, callbacks and multi-branch networks.

## Contents

| File | What it covers |
|---|---|
| `DLFrameworks.pdf` | Study notes on deep learning frameworks |
| `TensorFlow0.ipynb` | TensorFlow basics: creating tensors, arithmetic, matrix multiplication, reshaping, reductions, automatic differentiation with `GradientTape`, and `tf.function` graphs |
| `TensorFlow1.ipynb` | Customer churn prediction on `Churn Modeling.csv`: cleaning, one-hot encoding, scaling, then a Keras `Sequential` network. A second, bigger network with ReLU layers is trained for 100 epochs and the loss curves are used to spot overfitting |
| `TensorFlow2.ipynb` | Handwritten digit classification on MNIST with a Keras `Sequential` model (`Flatten` + `Dense`), with accuracy and training curves |
| `CustomAPI.ipynb` | Writing a custom Keras layer and using it in a model trained on MNIST |
| `Study.ipynb` | A small neural network written in NumPy; then on Fashion-MNIST: a custom Keras layer, a two-branch Functional API model, a subclassed `keras.Model`, `EarlyStopping` and a custom callback; and the same kind of two-branch network in PyTorch with a training loop |
| `final.ipynb` | A cleaned-up version of the Keras and PyTorch work on Fashion-MNIST: custom layer, custom model, callbacks, and a two-branch PyTorch network |
| `pytorch1.ipynb` | A PyTorch classifier for the scikit-learn Wine dataset, with a custom scaling layer and dropout |
| `kerasAPI.ipynb`, `pytorch.ipynb` | Empty, not started yet |

Datasets: `Churn Modeling.csv` and `MNIST.csv` are in the repository. MNIST and Fashion-MNIST are also downloaded by Keras and torchvision when the notebooks run.

## Tech stack

- Python and Jupyter Notebook
- TensorFlow / Keras
- PyTorch and torchvision
- scikit-learn, pandas, NumPy, Matplotlib

## Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/adhil-pc/Deep-Learning-Frameworks.git
   cd Deep-Learning-Frameworks
   ```
2. Install the libraries the notebooks use:
   ```bash
   pip install tensorflow torch torchvision scikit-learn pandas numpy matplotlib jupyter
   ```
3. Start Jupyter and open a notebook:
   ```bash
   jupyter notebook
   ```

A good order is `TensorFlow0` → `TensorFlow1` → `TensorFlow2` → `CustomAPI` → `Study` → `final` → `pytorch1`.
