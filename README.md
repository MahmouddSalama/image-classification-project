# Deep Learning Image Classification - Basketball & More

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.0+-orange.svg)](https://www.tensorflow.org/)

A comprehensive deep learning project for image classification focusing on sports-related imagery (e.g., Basketball). This project implements both a custom Convolutional Neural Network (CNN) and a transfer learning approach using VGG16.

## 📖 Table of Contents
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Models](#models)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features
- **Data Augmentation**: Robust preprocessing using `ImageDataGenerator`.
- **Custom Model**: A lightweight sequential CNN for efficient training.
- **Transfer Learning**: Optimized VGG16 implementation for high accuracy.
- **Visualizations**: Training history logs and confusion matrices (in-notebook).
- **Label Encoding**: Automated categorical conversion for multi-class classification.

## 🛠 Tech Stack
- **Languages**: Python
- **Deep Learning**: TensorFlow, Keras
- **Computer Vision**: OpenCV (cv2), Pillow (PIL)
- **Data Manipulation**: NumPy, Pandas
- **Machine Learning**: Scikit-Learn (Preprocessing, Model Selection)
- **Visualization**: Matplotlib

## 📂 Project Structure
```text
.
├── custome_model/        # Directory for custom model checkpoints/logs
├── data/                 # Dataset folder (Train/Test subfolders)
├── doc/                  # Project reports and team documentation
├── weights/              # Pre-trained model weights (.h5)
├── custome_model.h5      # Main custom model file
├── model_vgg.h5          # VGG16 model file
├── nn-project.ipynb      # Main development notebook (CNN Focus)
├── nn-project2.ipynb     # Secondary development notebook (VGG Focus)
├── requirements.txt      # Project dependencies
└── Submission11.csv      # Sample prediction output
```

## 🚀 Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
   ```

2. **Set up a virtual environment** (optional but recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

## 💻 Usage

### 1. Data Preparation
Ensure your images are organized in the `data/` directory:
- `data/Train/`: Contains labeled training images (Format: `Category_index.jpg`).
- `data/Test/`: Contains unlabeled images for inference.

### 2. Training
Run the Jupyter notebooks to train or fine-tune models:
- Use `nn-project.ipynb` for the custom CNN approach.
- Use `nn-project2.ipynb` for VGG16-based transfer learning.

### 3. Hyperparameters
- **Image Size**: 224x224
- **Batch Size**: 8
- **Input Color**: 3 (RGB)

## 🧠 Models

### Custom CNN
A sequential model featuring multiple Conv2D layers followed by MaxPooling and Dropout for regularization.

### VGG16 (Transfer Learning)
Utilizes the pre-trained VGG16 base with custom top layers tailored for the specific sports categories.

## 🤝 Contributing
Contributions are welcome! Please follow these steps:
1. Fork the project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

## 📝 License
Distributed under the MIT License. See `LICENSE` for more information (if applicable).

## 🙏 Acknowledgements
- Team CS Members
- Level 4 Level 1 DEEP LEARNING Project Course Staff
