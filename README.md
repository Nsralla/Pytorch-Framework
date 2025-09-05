# PyTorch Framework - Deep Learning Tutorial Series

[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626.svg?&style=for-the-badge&logo=Jupyter&logoColor=white)](https://jupyter.org/)

## 📋 Table of Contents

- [Overview](#overview)
- [Learning Path](#learning-path)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Notebooks](#notebooks)
- [Topics Covered](#topics-covered)
- [Key Concepts](#key-concepts)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Contributing](#contributing)
- [Resources](#resources)
- [License](#license)

## 🌟 Overview

This repository contains a comprehensive tutorial series for learning **PyTorch**, one of the most popular deep learning frameworks. The tutorials are designed to take you from fundamental concepts to advanced applications through hands-on Jupyter notebooks with practical examples and clear explanations.

Whether you're a beginner starting your machine learning journey or an experienced developer looking to master PyTorch, this repository provides structured learning materials with real-world applications.

## 🎯 Learning Path

Our learning path is carefully structured to build knowledge progressively:

```
00_pytorch_fundamentals.ipynb
       ↓
01_PyTorch_Workflow_Fundamentals.ipynb
       ↓
02_py_torch_classification.ipynb
       ↓
[More notebooks to be added...]
```

## 📚 Prerequisites

- **Python**: Version 3.7 or higher
- **Mathematics**: Basic understanding of linear algebra and calculus
- **Machine Learning**: Fundamental concepts (helpful but not required)
- **Programming**: Intermediate Python knowledge

## 🚀 Installation

### 1. Clone the Repository
```bash
git clone https://github.com/Nsralla/Pytorch-Framework.git
cd Pytorch-Framework
```

### 2. Set Up Environment
```bash
# Create virtual environment
python -m venv pytorch_env

# Activate environment
# On Windows:
pytorch_env\Scripts\activate
# On macOS/Linux:
source pytorch_env/bin/activate
```

### 3. Install Dependencies
```bash
pip install torch torchvision torchaudio
pip install jupyter notebook
pip install numpy pandas matplotlib scikit-learn
pip install seaborn plotly
```

### 4. Launch Jupyter Notebook
```bash
jupyter notebook
```

## 📖 Notebooks

### 00. PyTorch Fundamentals
**File**: `00_pytorch_fundamentals.ipynb`

**What you'll learn**:
- Creating and manipulating tensors
- Understanding tensor dimensions and shapes
- Basic tensor operations and mathematical functions
- Working with different data types
- GPU acceleration with CUDA
- Tensor indexing and slicing
- Broadcasting and reshaping

**Key Topics**:
- Scalars, vectors, matrices, and tensors
- Tensor attributes (dtype, device, shape)
- Tensor operations (element-wise, matrix multiplication)
- Tensor-NumPy interoperability

### 01. PyTorch Workflow Fundamentals
**File**: `01_PyTorch_Workflow_Fundamentals.ipynb`

**What you'll learn**:
- The standard PyTorch machine learning workflow
- Building your first neural network
- Training and evaluation loops
- Loss functions and optimizers
- Model saving and loading

**Key Topics**:
- Data preparation and preprocessing
- Model architecture design
- Forward and backward propagation
- Gradient descent optimization
- Model evaluation metrics

### 02. PyTorch Classification
**File**: `02_py_torch_classification.ipynb`

**What you'll learn**:
- Binary and multi-class classification
- Classification-specific loss functions
- Evaluation metrics for classification
- Working with real-world datasets
- Model improvement techniques

**Key Topics**:
- Binary classification with sigmoid activation
- Multi-class classification with softmax
- Cross-entropy loss functions
- Accuracy, precision, recall, and F1-score
- Confusion matrices and classification reports

## 🔑 Key Concepts

### Fundamental Concepts
- **Tensors**: Multi-dimensional arrays that are the building blocks of PyTorch
- **Autograd**: Automatic differentiation system for computing gradients
- **Neural Networks**: Deep learning models built with layers and activation functions
- **Loss Functions**: Methods to measure prediction accuracy
- **Optimizers**: Algorithms for updating model parameters

### Advanced Concepts
- **Backpropagation**: Algorithm for training neural networks
- **Regularization**: Techniques to prevent overfitting
- **Transfer Learning**: Using pre-trained models for new tasks
- **Model Evaluation**: Methods to assess model performance

## 🏁 Getting Started

1. **Start with Fundamentals**: Begin with `00_pytorch_fundamentals.ipynb` to understand tensor operations
2. **Learn the Workflow**: Progress to `01_PyTorch_Workflow_Fundamentals.ipynb` for the complete ML pipeline
3. **Apply Classification**: Practice with `02_py_torch_classification.ipynb` for real-world problems
4. **Experiment**: Modify code examples and try different parameters
5. **Build Projects**: Apply learned concepts to your own datasets

### Quick Start Example
```python
import torch
import torch.nn as nn

# Create a simple neural network
class SimpleNet(nn.Module):
    def __init__(self):
        super(SimpleNet, self).__init__()
        self.layer1 = nn.Linear(10, 5)
        self.layer2 = nn.Linear(5, 1)
        self.relu = nn.ReLU()
    
    def forward(self, x):
        x = self.relu(self.layer1(x))
        x = self.layer2(x)
        return x

# Initialize model
model = SimpleNet()
print(model)
```

## 📁 Project Structure

```
Pytorch-Framework/
│
├── 00_pytorch_fundamentals.ipynb          # Tensor basics and operations
├── 01_PyTorch_Workflow_Fundamentals.ipynb # Complete ML workflow
├── 02_py_torch_classification.ipynb       # Classification problems
├── README.md                              # This file
├── requirements.txt                       # Python dependencies
├── data/                                  # Dataset storage (to be added)
├── models/                                # Saved models (to be added)
├── utils/                                 # Helper functions (to be added)
└── experiments/                           # Additional experiments (to be added)
```

## 🔄 Future Updates

This repository is actively maintained and will be expanded with:

- **Advanced Topics**: CNN, RNN, LSTM, Transformers
- **Computer Vision**: Image classification, object detection
- **Natural Language Processing**: Text analysis, sentiment analysis
- **Deployment**: Model serving and production deployment
- **MLOps**: Experiment tracking, model versioning
- **Advanced Architectures**: ResNet, BERT, GPT implementations

## 🤝 Contributing

We welcome contributions! Here's how you can help:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add some AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

### Contribution Guidelines
- Follow PEP 8 style guidelines
- Add comprehensive comments and docstrings
- Include examples and test cases
- Update documentation as needed

## 📚 Resources

### Official Documentation
- [PyTorch Documentation](https://pytorch.org/docs/stable/index.html)
- [PyTorch Tutorials](https://pytorch.org/tutorials/)
- [PyTorch Examples](https://github.com/pytorch/examples)

### Learning Materials
- [Deep Learning with PyTorch](https://pytorch.org/deep-learning-with-pytorch)
- [PyTorch Fundamentals](https://pytorch.org/tutorials/beginner/basics/intro.html)
- [Fast.ai Course](https://www.fast.ai/)

### Community
- [PyTorch Forum](https://discuss.pytorch.org/)
- [PyTorch Slack](https://pytorch.slack.com/)
- [Reddit r/MachineLearning](https://www.reddit.com/r/MachineLearning/)

## 📧 Contact

- **Author**: Nsralla
- **GitHub**: [@Nsralla](https://github.com/Nsralla)
- **Repository**: [Pytorch-Framework](https://github.com/Nsralla/Pytorch-Framework)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- PyTorch team for the incredible framework
- The open-source community for inspiration and resources
- Contributors who help improve this educational resource

---

⭐ **Star this repository** if you find it helpful!

📢 **Follow** for updates on new tutorials and improvements!

🐛 **Report issues** or suggest improvements via GitHub issues!

---

*Happy Learning! 🚀*
