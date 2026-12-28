# Neural Networks from Scratch: micrograd study notes

> **Archived learning project.** This repository is kept as a record and is not developed further. It covers the first lecture only.

Study notebooks written while following Andrej Karpathy's lecture [*The spelled-out intro to neural networks and backpropagation: building micrograd*](https://www.youtube.com/watch?v=VMj-3S1tku0). The code follows the lecture closely.

## Contents

| File | Purpose |
| --- | --- |
| `micrograd_from_scratch.ipynb` | Derivatives, a scalar `Value` class with automatic differentiation, a comparison with PyTorch, and a small multilayer perceptron |
| `micrograd_demo.ipynb` | Karpathy's micrograd demo: a classifier for the two-moons data, using the `micrograd` package |

In the first notebook you can follow:

1. Numerical derivatives and the chain rule by hand
2. The `Value` class with `+`, `*`, `**`, `tanh` and `exp`, and its `backward()` method
3. The same gradients computed with PyTorch
4. `Neuron`, `Layer` and `MLP` classes, trained with gradient descent on four examples

There is no installable package or separate engine module; all the code is in the notebooks.

## Getting started

```bash
git clone https://github.com/Decuayer/nn-scratch-andrej.git
cd nn-scratch-andrej
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

The graph drawings also need the [Graphviz](https://graphviz.org/download/) program. The code of both notebooks ran from top to bottom on 28 December 2026 with Python 3.12.

## Sources and license

The author's own work is under the [MIT License](LICENSE). Third-party sources:

- **Lecture series:** Andrej Karpathy, [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html), with [lecture code](https://github.com/karpathy/nn-zero-to-hero) under the MIT License.
- **micrograd:** [karpathy/micrograd](https://github.com/karpathy/micrograd), MIT License, Copyright (c) 2020 Andrej Karpathy. `micrograd_demo.ipynb` is a lightly changed copy of its demo notebook.
