---
title: Vanishing and Exploding Gradient Problem
tags:
  - ml
date: 2024-01-28
aliases:
  - vanishing gradient
  - exploding gradient
---
This is a common problem – side effect of [[Backpropagation]]. It can occur due to poor [[Parameter Initialization|parameter initialization]].

The gradient is the slope of the loss function along the error curve. 
- When the gradient is too small, it continues to become smaller, updating the weight parameters until they become insignificant, which means that the algorithm is no longer learning. 
- Exploding gradients occur when the gradient is too large, creating an unstable model (NaN results).

Ways to stop vanishing gradients:
- Residual/skip connections

Ways to stop exploding gradients:
- Gradient clipping

Vanishing/exploding gradient problem
?
As part of the backward pass, we often multiply the gradient by the parameters, e.g..:
$$
\underbrace{\frac{\partial L}{\partial \mathbf f_{k-1}}}_{\text{Gradient at layer }k-1} = \text{ReLU}'(\mathbf f_{k-1}) \odot \left( \underbrace{ \mathbf\Omega_k^T  }_{ \text{Weights} }\underbrace{\frac{\partial L}{\partial \mathbf f_k}}_{\text{Gradient at layer }k} \right)
$$
Thus, if either the gradient or the parameters are too small or too large, the product between them will be cause problems for floating point arithmetic or stall training progress
<!--SR:!fsrs,2026-12-29T05:47:25.284Z,2,2.3065,2.11121424,2,2,0,0,2026-12-27T05:47:25.284Z-->
+++