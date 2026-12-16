# Gradient Descent from Scratch

Practical assignment for the Artificial Intelligence course (Fall 2022) at Sharif University of Technology. Written in Python with NumPy and Matplotlib.

## What is inside

1. **Convexity check:** a numerical test that looks for points where a function breaks the convexity rule, tried on three functions.
2. **Gradient descent:** minimizes a 2D function with several local minima, using a numerical gradient.
   - Plain gradient descent with 5 learning rates (0.001, 0.01, 0.1, 1, 10) and 5 random starting points
   - Gradient descent with learning rate decay
   - Gradient descent with momentum

## What the results show

- A small learning rate is slow, and a large one can jump over the minimum. Around 0.1 works well here.
- The final point depends on the starting point. Most of the decay and momentum runs stop at a local minimum near (±1, ±1), and one run reaches the global minimum near (0, 0).

## Run it

```bash
pip install numpy matplotlib seaborn pandas tqdm jupyter
jupyter notebook HW1_Continuous_Optimization.ipynb
```

The assignment text and the code template are from the course. The solutions are mine.
