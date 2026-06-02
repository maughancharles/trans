# Recurrent Neural Networks and Transformers

In this repository, we will explore recurrent neural networks (RNNs) and Transformer architectures.

## Overview

These materials will guide you through the fundamentals and advanced concepts of sequential neural networks. You will learn how RNNs and Transformers process sequential data and when each architecture is best suited.

## Task

Please work through all notebooks in pairs in the following order:

### Recurrent Neural Networks (RNNs)

RNNs are specifically designed for processing sequential data. In this tutorial, you will learn how RNNs work, what problems they have (vanishing gradients), and how LSTMs and GRUs solve these problems.

**RNN Tutorial with TensorFlow/Keras**

**Contents:**

- Simple RNN for time series prediction
- The Vanishing Gradient Problem
- LSTM (Long Short-Term Memory)
- GRU (Gated Recurrent Unit)
- Practical application: Time series forecasting
- Comparison: RNN vs. LSTM vs. GRU

### Transformers and Attention Mechanisms

Transformers have revolutionized the way we work with sequential data. Unlike RNNs, Transformers can process all positions in parallel, making them significantly faster and more efficient.

**Transformer Tutorial with TensorFlow/Keras**

**Contents:**

- Scaled Dot-Product Attention
- Multi-Head Attention
- Positional Encoding
- Transformer Encoder Architecture
- Practical application: Sequence classification
- Comparison: Transformer vs. RNN/LSTM

## Setting Up Your Environment

Please make sure you have forked the repo and set up a new virtual environment.

### Framework Choice

- **TensorFlow/Keras**: Easier for beginners, good for production

### Installation for TensorFlow/Keras

**`macOS` or `Linux`:**

```bash
pyenv local 3.11.3
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

**`Windows` (PowerShell):**

```powershell
pyenv local 3.11.3
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

**`Windows` (Git-bash):**

```bash
pyenv local 3.11.3
python -m venv .venv
source .venv/Scripts/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

**For GPU support (CUDA 12.3):**

```bash
pip install tensorflow[and-cuda]==2.16.1
```

**Verify TensorFlow installation:**

```bash
python -c "import tensorflow as tf; print(tf.__version__); print(tf.config.list_physical_devices('GPU'))"
```