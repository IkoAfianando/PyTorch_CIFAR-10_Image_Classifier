# PyTorch CIFAR-10 Image Classifier

A simple Convolutional Neural Network (CNN) built with PyTorch to classify images from the CIFAR-10 dataset.

## Project Overview

* **Dataset**: Uses the `torchvision` CIFAR-10 dataset. The training set is augmented with random flips and crops to improve model robustness.
* **Model**: A simple CNN architecture consisting of two convolutional layers (each with ReLU and Max Pooling) followed by a fully connected classifier.
* **Training**:
    * Trained for 5 epochs.
    * Uses `CrossEntropyLoss` as the loss function.
    * Uses the `Adam` optimizer.
    * Automatically utilizes a GPU (`cuda`) if available for faster training.
* **Output**:
    * Prints the final validation accuracy on the test set.
    * Saves the trained model weights to `cifar10_cnn_model.pth`.

## How to Run in Google Colab

1.  Open a new notebook in [GoogleColab](https://colab.research.google.com/drive/1W2xRlWlrN9tHEJnY7fAO1Bqlvo28SOpV?usp=sharing).
2.  **Enable GPU acceleration**: Go to `Runtime` -> `Change runtime type` and select `T4 GPU`.
3.  Copy and paste the entire Python script into a code cell.
4.  Run the cell to start the process. The script will download the data, train the model, print the final accuracy, and save the model file.