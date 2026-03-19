
# MNIST Digit Classifier — FCN vs CNN Comparison

A machine learning project comparing a fully connected neural network against a convolutional neural network on the MNIST handwritten digit dataset, built using PyTorch, skorch, and scikit-learn.

This was developed as my *Atestat de Competențe Profesionale* project — Romania's national professional competency certification for graduates of the Mathematics–Computer Science high school profile. The exam, coordinated by the Ministry of Education, requires students to independently design and present a software project demonstrating their technical skills. I chose machine learning as my topic because it was the area I was most curious about, and used it as an opportunity to go beyond the standard curriculum.

---

## What it does

The project trains and compares two neural network architectures on the MNIST dataset (70,000 handwritten digit images, 28×28 pixels):

- **FCN (Fully Connected Network)** — a dense network with an input layer of 784 neurons, a hidden layer of 98 neurons, and an output layer of 10 neurons (one per digit class)
- **CNN (Convolutional Neural Network)** — a convolutional architecture better suited to spatial image data

Both models are implemented in PyTorch and wrapped with skorch to integrate cleanly with scikit-learn's training and evaluation API. The comparison focuses on accuracy, training behaviour, and the architectural trade-offs between treating image data as flat vectors versus preserving spatial structure.

---

## Tech Stack

- **Python**
- **PyTorch** — model definition and training
- **skorch** — PyTorch/scikit-learn integration
- **scikit-learn** — data loading, train/test split, evaluation
- **Matplotlib** — visualisation
- **Google Colab** (T4 GPU) — training environment

---

## Key findings

The CNN outperforms the FCN on MNIST by leveraging local spatial patterns in the image data that a fully connected architecture cannot efficiently capture. The gap illustrates why convolutional layers became the standard approach for image classification tasks.

---

## Getting started

The project is a self-contained Jupyter notebook. The easiest way to run it is in Google Colab:

1. Open the notebook in Colab
2. Set the runtime to GPU: **Runtime → Change runtime type → T4 GPU**
3. Run all cells — dependencies (skorch, torch) are installed automatically

To run locally:

```bash
pip install scikit-learn skorch torch matplotlib
jupyter notebook
```

---

## Background

MNIST is one of the most well-known benchmark datasets in machine learning — 60,000 training images and 10,000 test images of handwritten digits (0–9), each stored as a 28×28 greyscale pixel array. It's often used as a first benchmark when learning image classification, which made it a natural choice for this project. The goal was not just to achieve good accuracy, but to understand *why* one architecture outperforms another on this type of data.
