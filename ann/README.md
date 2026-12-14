# Artificial Neural Network (ANN)

This folder contains my learning and implementation of Artificial Neural Networks (ANNs), starting from scratch with Python and NumPy and then progressing to TensorFlow/Keras and automated hyperparameter tuning with KerasTuner.

## Project: Match Outcome Prediction

The goal is to predict whether Team A wins a match using hero-selection features from Mobile Legends match data.

### Dataset

- **Input features:** 238 per match
- **Training samples:** 4,044
- **Test samples:** 1,012
- **Target:** Team A win (`1`) or loss (`0`)

The dataset was cleaned, prepared, and split before model training.

## 1. ANN From Scratch

I implemented the core neural network learning process using Python and NumPy without relying on a deep learning framework for the model itself.

### Concepts Implemented

- Weight and bias initialization
- Forward propagation
- ReLU hidden-layer activation
- Sigmoid output activation
- Binary cross-entropy loss
- Backpropagation and gradient calculation
- Gradient descent and parameter updates
- Training loops and epochs
- Training and test accuracy evaluation
- Understanding overfitting and generalization

### Initial Results

Using one hidden layer with 16 neurons and 500 training epochs:

| Metric | Result |
|---|---:|
| Training accuracy | 59.84% |
| Test accuracy | 59.29% |

I also experimented with longer training and observed that higher training accuracy does not necessarily improve performance on unseen data.

## 2. ANN Using TensorFlow/Keras

Next, I rebuilt the neural network using TensorFlow/Keras to understand how a deep learning framework simplifies model development.

### Concepts Practised

- Building a model using `keras.Sequential`
- Creating dense layers with `Dense`
- Choosing activation functions
- Compiling the model with an optimizer, loss function, and metrics
- Training with `model.fit()`
- Monitoring training and validation loss and accuracy
- Using Dropout to help reduce overfitting
- Using EarlyStopping to stop training when validation loss stops improving
- Evaluating the model on held-out test data

### Observed Challenge: Overfitting

My initial Keras model achieved approximately **99.57% training accuracy**, but only **55.38% validation accuracy**. This showed that the model was learning the training data much better than it generalized to unseen data.

I experimented with Dropout and EarlyStopping to investigate this problem.

One Keras model achieved **54.74% test accuracy**.

## 3. Hyperparameter Tuning With KerasTuner

To explore model configurations more systematically, I used KerasTuner's `RandomSearch` to test different hyperparameter combinations.

### Hyperparameters Explored

- Number of hidden layers: 1–3
- Neurons per hidden layer: 16, 32, 64, or 128
- Dropout rates: 0.0, 0.2, or 0.3
- Adam learning rates: 0.001, 0.0005, or 0.0001

The search tested up to 15 configurations and used validation loss as its selection objective. EarlyStopping was used during training.

### Best Configuration Found

| Hyperparameter | Selected value |
|---|---|
| Hidden layers | 1 |
| Neurons | 32 |
| Dropout rate | 0.2 |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Best validation loss | 0.6811 |

### Test Results

| Metric | Result |
|---|---:|
| Test loss | 0.6795 |
| Test accuracy | 57.51% |

The tuned Keras model improved test accuracy by **2.77 percentage points** compared with my earlier Keras model.

These are preliminary experimental results. Further validation and comparison with simpler baseline models are needed before drawing strong conclusions about predictive performance.

## Technologies Used

- Python
- NumPy
- Matplotlib
- Pandas
- Scikit-learn
- TensorFlow / Keras
- KerasTuner
- Jupyter Notebook
- Git and GitHub

## What I Learned

- How a neural network performs forward propagation and learns through backpropagation.
- How weights and biases are updated during training.
- How to implement a basic ANN manually using NumPy.
- How TensorFlow/Keras simplifies model construction and training.
- How to identify overfitting by comparing training and validation performance.
- How Dropout and EarlyStopping can help address overfitting.
- How KerasTuner searches hyperparameters such as layer count, neuron count, dropout rate, and learning rate.
- Why test data should remain separate from training and hyperparameter selection.



