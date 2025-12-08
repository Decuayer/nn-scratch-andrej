<div align="center">

# 🧠 Neural Networks from Scratch
### *Inspired by Andrej Karpathy*

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active_Development-orange?style=for-the-badge)
![Maintained](https://img.shields.io/badge/Maintained%3F-yes-brightgreen?style=for-the-badge)

*A deep dive into the fundamental building blocks of Deep Learning, reconstructing the magic of PyTorch/TensorFlow sensor by sensor.*

[Explore the Code](https://github.com/Decuayer/nn-scratch-andrej) · [Report Bug](https://github.com/Decuayer/nn-scratch-andrej/issues)

</div>

---

## 📋 Table of Contents
- [About the Project](#-about-the-project)
- [Key Features](#-key-features)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [Roadmap](#-roadmap)
- [Acknowledgements](#-acknowledgements)
- [Author](#-author)

---

## 📖 About the Project

This repository documents my journey of understanding Neural Networks down to their atomic level. Inspired by **Andrej Karpathy's** lectures (micrograd, makemore), I have rebuilt the core mechanisms of deep learning frameworks from scratch.

Instead of simply using `torch.Tensor`, I created my own **Sensor/Tensor engine** that mimics the behavior of major libraries. This project is not just a clone; it is a comprehensive analysis and reimplementation of the mathematical foundations that power modern AI.

## ✨ Key Features

* **Custom Sensor Engine:** A handmade data structure acting as the scalar/matrix engine, similar to PyTorch's Autograd.
* **Backpropagation from Scratch:** Full implementation of the chain rule and gradient descent without external black-box tools.
* **Micro-Level Transparency:** Every neuron, weight, and bias is exposed for deep analysis.
* **Scalable Architecture:** Designed to evolve from simple MLPs to complex Transformers (GPT).

## 🚀 Getting Started

Clone the repository to start experimenting:

```bash
git clone [https://github.com/Decuayer/nn-scratch-andrej.git](https://github.com/Decuayer/nn-scratch-andrej.git)
cd nn-scratch-andrej
````

Install dependencies:

```bash
pip install -r requirements.txt
```

## 💻 Usage

Here is a snippet showing how the custom engine handles operations and gradients:

```python
from engine import Sensor  # My custom implementation

# Initialize Sensors (similar to Tensors)
x = Sensor(2.0, label='input')
w = Sensor(-3.0, label='weight')
b = Sensor(6.88, label='bias')

# Forward Pass
out = x * w + b
out.tanh()

# Backward Pass (Autograd)
out.backward()

print(f"Output data: {out.data}")
print(f"Gradient w.r.t weight: {w.grad}")
```

## 🗺️ Roadmap

The project is evolving. Upcoming milestones include:

  - [x] Scalar Autograd Engine
  - [ ] Multi-Layer Perceptron (MLP) Implementation
  - [ ] **Deep Learning Integration:** CNN layers and advanced optimizers.
  - [ ] **GPT Implementation:** Building a Transformer architecture from the ground up.

## 📚 Acknowledgements

Special thanks to **Andrej Karpathy** for his exceptional educational resources that paved the way for this project.

## 👤 Author

**Decuayer**

  * GitHub: [@Decuayer](https://www.google.com/search?q=https://github.com/Decuayer)
