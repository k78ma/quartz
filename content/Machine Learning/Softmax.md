---
title: Softmax
tags:
  - ml
date: 2024-01-17
aliases:
  - softmax
---
Softmax formula
?
$$
\text{Softmax}(z) = \begin{bmatrix}
\exp(z_{1}) / \sum_{i} \exp(z_{i}) \\
\vdots \\
\exp(z_{n}) / \sum_{i} \exp(z_{i})
\end{bmatrix}
$$
<!--SR:!fsrs,2027-04-14T06:52:00.919Z,127,126.55322625,4.01060897,2,3,0,0,2026-12-08T06:52:00.919Z-->
+++

What can we interpret the output of softmax as?::Softmax takes a whole vector $Z \in \mathbb{R}^{n}$ and generates as output a vector $A \in [0, 1]$  with the property that $\sum_{i=1}^{n}A_{i}=1$, which means we can interpret it as a ==probability distribution== over $n$ items.
<!--SR:!fsrs,2027-01-28T07:38:39.675Z,66,65.62422648,1,2,2,0,0,2026-11-23T07:38:39.675Z-->

Softmax is the higher-dimensional analogue to::[[Sigmoid]]. Both output probabilities/confidences.
<!--SR:!fsrs,2027-01-01T07:51:37.850Z,39,38.90515015,1,2,2,0,0,2026-11-23T07:51:37.850Z-->

## Stable Softmax
Numerically stable softmax implementation
?
Subtracting the same constant $c$ from every input does not change the output of the softmax. So we subtract the maximum element to prevent overflow.
```python
def softmax(items_in):
    shifted = items_in - np.max(items_in)
    exps = np.exp(shifted)
    return exps / np.sum(exps)
```
<!--SR:!fsrs,2027-04-14T06:18:09.936Z,185,185.14011494,4.73915103,2,5,0,0,2026-10-11T06:18:09.936Z-->
+++

Naive implementation:
```python
def softmax(items_in):
    exps = np.exp(items_in)
    items_out = exps / np.sum(exps)
    return items_out
```

This has issues with numerical stability. If any element of `items_in` is large, then `np.exp(items_in)` will overflow.

Numerically stable implementation:
```python
def softmax(items_in):
    shifted = items_in - np.max(items_in)
    exps = np.exp(shifted)
    return exps / np.sum(exps)
```

This works because subtracting the same constant $c$ from every input does not change the output of the softmax:
$$
\frac{e^{x_i-c}}{\sum_j e^{x_j-c}} = \frac{e^{x_i}}{\sum_j e^{x_j}}
$$

Proof:
$$
\begin{align}
\frac{e^{x_i-c}}{\sum_j e^{x_{j}-c}} & = \frac{e^{x_{i}}e^{-c}}{\sum_{j}e^{x_{j}}e^{-c}} \\[2ex] 
     & = \frac{e^{x_{i}}e^{-c}}{e^{-c}\sum_{j}e^{x_{j}}} \\[2ex] 
     & = \frac{e^{x_{i}}}{\sum_{j}e^{x_{j}}}
\end{align}
$$


