**CNN Image Classification with PyTorch (CIFAR-100)**

This project implements a Convolutional Neural Network (CNN) using PyTorch to classify images from the CIFAR-100 dataset. The model is trained and evaluated on GPU (if available) and demonstrates a full deep-learning pipeline: data loading, preprocessing, model definition, training, and testing.

**📌 Project Overview**

Dataset: CIFAR-100 (100 image classes, 32×32 RGB images)

Framework: PyTorch

Model Type: Custom CNN

Task: Multi-class image classification

Hardware Support: CUDA (GPU) if available

**🧠 Model Architecture**

The CNN consists of:

3 convolutional blocks:

Conv2D → Batch Normalization → ReLU → Max Pooling

Fully connected classifier:

Dense layer (512 units)

Dropout (0.5) for regularization

Output layer with 100 classes

Input: 3 × 32 × 32 images
Output: 100-class probability scores

📂 File Structure
CNN Project.py
README.md

**🧪 Dataset**

The CIFAR-100 dataset is automatically downloaded using torchvision.datasets.

Training samples: 50,000

Test samples: 10,000

Classes: 100

Images are converted to tensors using ToTensor().

**⚙️ Requirements**

Install the required dependencies before running the project:

pip install torch torchvision numpy pandas matplotlib

**🚀 How to Run**

Clone the repository or download the script.

Make sure CUDA is available (optional but recommended).

Run the script:

python "CNN Project.py"


The model will:

Download the CIFAR-100 dataset

Train for 50 epochs

Print training loss per epoch

Evaluate test accuracy at the end

**📈 Training Details**

Batch size (train): 64

Batch size (test): 32

Optimizer: Adam

Learning rate: 0.001

Loss function: CrossEntropyLoss

Epochs: 50

**📊 Evaluation Metrics**

After training, the model reports:

Test Loss

Overall Classification Accuracy (%)

**🖥 Device Handling**

Automatically uses GPU (CUDA) if available

Falls back to CPU otherwise
