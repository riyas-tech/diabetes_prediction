

# diabetes_prediction

Tensors Basics
A tensor is a generalization of vectors and matrices and is easily understood as a multidimensional array.It is a term and set of techniques known in machine learning in the training and operation of deep learning models can be described in terms of tensors. In many cases tensors are used as a replacement for NumPy to use the power of GPUs.

Tensors are a type of data structure used in linear algebra, and like vectors and matrices, you can calculate arithmetic operations with tensors.

Back propagation using pytorch

1. Forward Propagation (Forward Pass)
What it is

Forward propagation is the process of:

Taking input data

Passing it through the neural network layers

Producing an output (prediction)

What happens mathematically

For each layer:

Input data is passed through the layer

The layer performs a linear transformation (weights and biases)

Activation function is applied (e.g., ReLU)

Output is passed to the next layer

Repeat for all layers

Final output is produced

output = activation(W · input + b)

Purpose

Compute the model’s prediction

Compute the loss (how wrong the prediction is)

Example (concept)

Input → Linear Layer → ReLU → Linear Layer → Output

2. Backpropagation (Backward Pass)
What it is

Backpropagation is the process of:

Calculating how much each parameter (weight/bias) contributed to the error

Computing gradients using the chain rule

Updating weights to reduce the loss

Purpose

Learn from mistakes

Minimize the loss by adjusting weights

2. Backpropagation (Backward Pass)
What it is

Backpropagation is the process of:

Calculating how much each parameter (weight/bias) contributed to the error

Computing gradients using the chain rule

Updating weights to reduce the loss

Purpose

Learn from mistakes

Minimize the loss by adjusting weights