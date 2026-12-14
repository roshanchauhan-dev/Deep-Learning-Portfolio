# Artificial Neural Network (ANN)

This folder contains my learning and implementation of an Artificial Neural Network (ANN) from scratch using Python and NumPy.

## Project: Match Outcome Prediction

The model attempts to predict whether Team A wins a match using hero-selection features from Mobile Legends match data.

### Dataset

- Input features: 238 per match
- Training samples: 4,044
- Test samples: 1,012
- Target: Team A win (`1`) or loss (`0`)

The dataset was prepared before model training.

### Concepts Implemented

- Weight and bias initialization
- Forward propagation
- ReLU activation function
- Sigmoid output activation
- Binary cross-entropy loss
- Backpropagation and gradient calculation
- Gradient descent
- Training loop and epochs
- Training and test accuracy evaluation
- Understanding overfitting

### Technologies

- Python
- NumPy
- Matplotlib
- Jupyter Notebook

### Current Baseline Results

Using a hidden layer with 16 neurons and 500 training epochs:

| Metric | Result |
|---|---:|
| Training accuracy | 59.84% |
| Test accuracy | 59.29% |

These are initial experimental results, not a production-ready prediction model. Further experiments with validation data, regularization, optimizers, and model architecture are needed.

### What I Learned

I implemented the core learning process of a neural network manually, including forward propagation, loss calculation, backpropagation, and parameter updates. I also observed how training for too long can increase training accuracy without improving performance on unseen data.

### Next Steps

- Rebuild the ANN using TensorFlow/Keras.
- Experiment with optimizers such as Adam and Adagrad.
- Explore Dropout and early stopping.
- Compare models using validation and test data.