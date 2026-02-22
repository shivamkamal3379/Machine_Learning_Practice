# Neural Network Training Fundamentals
## Forward Pass, Backpropagation & Gradient Descent (AI Engineer Notes)

---

# 1️⃣ Overview

This document explains the complete training pipeline of a neural network:

1. Forward Pass (Prediction)
2. Loss Computation
3. Backpropagation (Gradient Computation)
4. Gradient Descent (Weight Update)
5. Batch GD vs SGD vs Mini-batch GD
6. Important Interview Insights

---

# 2️⃣ Forward Pass

## Definition

The forward pass is the process where input data flows through the network to generate predictions.

> Forward Pass = Computing the model output.

---

## Single Neuron Example

Given:
- Input: x
- Weight: w
- Bias: b

Linear transformation:
z = wx + b

Apply activation:
a = f(z)


Example:
x = 2
w = 3
b = 1

z = (3 × 2) + 1 = 7


If ReLU activation:


ReLU(7) = 7


---

## Multi-Layer Neural Network

For layer l:


Z[l] = W[l]A[l-1] + b[l]
A[l] = f(Z[l])


Forward Flow:

Input → Linear → Activation → Linear → Activation → Output

---

# 3️⃣ Loss Function

After prediction, we measure how wrong the model is.

Example: Mean Squared Error (MSE)


Loss = (y_actual - y_predicted)^2


Purpose:
- Quantifies prediction error
- Guides optimization

---

# 4️⃣ Backpropagation

## Definition

Backpropagation computes gradients of the loss function with respect to each weight using the chain rule.

> Backpropagation = Calculating how much each weight contributed to the error.

---

## Why It Is Needed

To update weights, we must compute:


∂Loss / ∂w


Backprop efficiently computes gradients from output layer → hidden layers → input layer.

---

## Chain Rule Concept

If:


Loss depends on a
a depends on z
z depends on w


Then:


∂Loss/∂w = (∂Loss/∂a) × (∂a/∂z) × (∂z/∂w)


This is the core of backpropagation.

---

## Numerical Example

Assume:


y = wx
Loss = (y - y_actual)^2


Derivative:


∂Loss/∂w = 2(y - y_actual) × x


Gradient tells:
- Positive → decrease weight
- Negative → increase weight

---

# 5️⃣ Gradient Descent

## Definition

Gradient Descent is an optimization algorithm that minimizes the loss function by updating weights in the opposite direction of the gradient.

---

## Update Rule


w = w - η * (∂Loss / ∂w)


Where:
- η = learning rate
- ∂Loss/∂w = gradient

---

## Why Subtract?

Gradient shows direction of steepest increase.  
To minimize loss, we move in the opposite direction.

---

# 6️⃣ Learning Rate (η)

Controls step size during optimization.

If:
- Too small → Slow convergence
- Too large → Divergence
- Optimal → Smooth convergence

---

# 7️⃣ Types of Gradient Descent

---

## 7.1 Batch Gradient Descent

Uses entire dataset to compute gradient before updating weights.

If dataset size = N:


w = w - η * (1/N) Σ ∇L_i


### Advantages
- Stable
- Smooth convergence

### Disadvantages
- Slow
- High memory usage
- Not scalable for very large datasets

---

## 7.2 Stochastic Gradient Descent (SGD)

Updates weights using one training sample at a time.


w = w - η * ∇L_i


Where:
- i = randomly selected sample

---

### Why "Stochastic"?

Because gradient is calculated using randomly selected data.

---

### Advantages
- Fast updates
- Works well for large datasets
- Can escape local minima

### Disadvantages
- Noisy updates
- Loss fluctuates
- Less stable

---

## 7.3 Mini-Batch Gradient Descent

Most commonly used in deep learning.

Uses small batch sizes (32, 64, 128).

Balances:
- Speed of SGD
- Stability of Batch GD

Industry standard approach.

---

# 8️⃣ Complete Training Pipeline

1. Initialize weights randomly
2. Forward pass → Compute predictions
3. Compute loss
4. Backpropagation → Compute gradients
5. Update weights using Gradient Descent
6. Repeat for multiple epochs

---

# 9️⃣ Visual Intuition

Think of loss function as a valley.

- Gradient = slope direction
- Gradient Descent = walking downhill
- Learning rate = step size
- Backpropagation = calculating slope efficiently

---

# 🔟 Interview Key Points

- Backpropagation uses chain rule.
- Gradient indicates direction of steepest increase.
- We subtract gradient to minimize loss.
- SGD is computationally efficient.
- Mini-batch GD is industry standard.
- Learning rate is a critical hyperparameter.
- Forward pass computes activations.
- Backward pass computes gradients.

---

# 1️⃣1️⃣ One-Line Summary

Forward pass → Predict  
Loss → Measure error  
Backpropagation → Compute gradients  
Gradient Descent → Update weights  
SGD → Update using one sample  

---

# End of Document

