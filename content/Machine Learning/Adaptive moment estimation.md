---
title: Adam
tags:
  - ml
date: 2024-01-24
aliases:
  - adaptive moment estimation
  - Adam
  - normalized gradients
---
What weakness of gradient descent with fixed step size motivates normalized gradients and Adam?
?
GD with fixed step size makes large adjustments to parameters associated with large gradients (where perhaps we should be more cautious) and small adjustments to parameters associated with small gradients (where perhaps we should explore further).

Thus, when the gradient of the loss surface is much steeper in one direction than another, it's difficult to choose a learning rate that makes good progress in both directions and is stable.

![[Adam-20250713160759393.png]]
<!--SR:!fsrs,2027-01-14T02:19:41.054Z,18,18.18015363,2.1043314,2,3,0,0,2026-12-27T02:19:41.054Z-->
+++

## Normalized gradients
A straightforward approach is to normalize the gradients so that we move a fixed distance (governed by the learning rate) in each direction. 

Normalized gradient updates
?
Normalized gradient updates move a fixed distance in each direction.

![[Adaptive moment estimation-1797920550246.webp|247]]

We first measure the gradient $\mathbf{m}_{t+1}$ and the pointwise squared gradient $\mathbf{v}_{t+1}$:
$$
\begin{align}
\mathbf{m}_{t+1} \quad \longleftarrow \quad \frac{ \partial L[\phi_{t}] }{ \partial \phi }  \\[2ex]
\mathbf{v}_{t+1} \quad \longleftarrow \quad \left( \frac{ \partial L[\phi_{t}] }{ \partial \phi }  \right)^{2}
\end{align}
$$
Then we apply the update rule:
$$
\phi_{t+1} \quad \longleftarrow \quad \phi_{t} - \alpha \cdot  \frac{\mathbf{m}_{t+1}}{\sqrt{ \mathbf{v}_{t+1} }+\epsilon}
$$
where:
- The square root and division are both pointwise
- $\alpha$ is the learning rate
- $\epsilon$ is a small constant that prevents division by zero

Essentially: the term $\mathbf{v}_{t+1}$ is the squared gradient, and its positive root is used to normalize the gradient itself, so all that remains is the sign in each coordinate direction. The result is that the algorithm moves a fixed distance $\alpha$ along each coordinate, where the direction is determined by whichever way is downhill:
$$
\phi_{t+1} \quad \longleftarrow \quad \phi_{t} - \alpha \cdot  \text{sign}\left( \frac{ \partial L }{ \partial \phi }  \right)
$$
<!--SR:!fsrs,2027-01-14T02:17:36.809Z,18,18.18015363,2.1043314,2,3,0,0,2026-12-27T02:17:36.809Z-->
+++

This simple adjustment makes good progress in both directions but will not converge until it happens to land exactly at the minimum, instead, it will bounce around the minimum.

## Adam

Adam intuition
?
Adaptive moment estimation, or Adam, takes the idea of normalized gradients and adds [[Momentum (ML)|momentum]] to both the estimate of the gradient and the squared gradient.

Basically, this gives each parameter its own adaptive step-size (instead of a completely global learning rate), combined with the momentum estimate for step direction.
<!--SR:!fsrs,2027-01-12T02:19:04.087Z,16,15.9366778,4.01060897,2,3,0,0,2026-12-27T02:19:04.087Z-->
+++

Adam equations
?
Gradient and squared gradient, with momentum:
$$
\begin{align}
\mathbf{m}_{t+1} \quad  & \longleftarrow \quad \beta\cdot \mathbf{m}_{t} + (1-\beta) \frac{ \partial L[\phi_{t}] }{ \partial \phi } \\[2ex]
\mathbf{v}_{t+1} \quad  & \longleftarrow \quad \gamma \cdot  \mathbf{v}_{t} + (1-\gamma)\left( \frac{ \partial L[\phi_{t}] }{ \partial \phi }  \right)^{2}
\end{align}
$$
- $\beta$ and $\gamma$ are the momentum coefficients for the two statistics.

Initialization bias correction:
$$
\begin{align}
\tilde{\mathbf{m}}_{t+1} \quad \longleftarrow \quad \frac{\mathbf{m_{t+1}}}{1-\beta^{t+1}} \\[2ex]
\tilde{\mathbf{v}}_{t+1} \quad \longleftarrow \quad \frac{\mathbf{v}_{t+1}}{1-\gamma^{t+1}}
\end{align}
$$
Parameter update with modified terms:
$$
\phi_{t+1} \quad \longleftarrow \quad \phi_{t} - \alpha \cdot  \frac{\tilde{m}_{t+1}}{\sqrt{ \tilde{\mathbf{v}}_{t+1} } + \epsilon}
$$
<!--SR:!fsrs,2027-01-08T02:16:40.610Z,12,11.85291529,4.74828477,2,3,0,0,2026-12-27T02:16:40.610Z-->
+++

Initialization bias correction for Adam
?
Using momentum is equivalent to taking weighted average over the history of each of these statistics. At the start of the procedure, all the previous measurements are effectively zero as we start with $\mathbf{m}_{0} =0, \mathbf{v}_{0} = 0$, resulting in unrealistically small estimates. Consequently, we modify these statistics using the rule:
$$
\begin{align}
\tilde{\mathbf{m}}_{t+1} \quad \longleftarrow \quad \frac{\mathbf{m_{t+1}}}{1-\beta^{t+1}} \\[2ex]
\tilde{\mathbf{v}}_{t+1} \quad \longleftarrow \quad \frac{\mathbf{v}_{t+1}}{1-\gamma^{t+1}}
\end{align}
$$
Since $\beta$ and $\gamma$ are in the range $[0,1)$, the terms with exponents $t+1$ become smaller with each time step, the denominators become closer to one, and this modification has a diminishing effect.
<!--SR:!fsrs,2027-01-14T02:18:04.294Z,18,18.18015363,2.1043314,2,3,0,0,2026-12-27T02:18:04.294Z-->
+++

Adam has the advantage of being {=less sensitive=} to the initial learning rate, so it doesn't need complex learning rate schedules.
<!--SR:!fsrs,2026-12-30T06:39:45.474Z,8,8.2956,1,2,1,0,0,2026-12-22T06:39:45.474Z-->
+++

The gradient magnitudes of neural network parameters can depend on their {=depth=} in the network; Adam helps compensate for this tendency and balances out changes across the different layers.
<!--SR:!fsrs,2027-01-28T02:19:47.271Z,32,32.01322223,1,2,2,0,0,2026-12-27T02:19:47.271Z-->
+++

Note that Adam is usually used in a stochastic setting where the gradients and their squares are computed from mini-batches:
$$
\begin{align}
\mathbf{m}_{t+1} \quad  & \longleftarrow \quad \beta\cdot \mathbf{m}_{t} + (1-\beta) \sum_{i \in  \mathcal{B}_{t}} \frac{ \partial L[\phi_{t}] }{ \partial \phi } \\[2ex] 
\mathbf{v}_{t+1} \quad  & \longleftarrow \quad \gamma \cdot  \mathbf{v}_{t} + (1-\gamma)\left( \sum_{i \in  \mathcal{B}_{t}} \frac{ \partial L[\phi_{t}] }{ \partial \phi }  \right)^{2}
\end{align}
$$
so the trajectory is noisy in practice.


## Notes
Adam has become the default method for managing step sizes in neural networks. It combines the ideas of [[Momentum (ML)]] and [[Adadelta|adagrad/adadelta]].
- Take the average of the gradient
- Moderate step size based on magnitude of gradient

We start by writing the moving averages of the gradient and squared gradient, which reflect estimates of the mean and variance of the gradient for weight $j$:
$$
\begin{align}
g_{t,j} & =\nabla_{W}J(W_{t-1})_{j} \\
m_{t,j} & =B_{1}m_{t-1,j} + (1-B_{1})g_{t,j} \\
v_{t,j} & =B_{2}v_{t-1,j}+(1-B_{2})g_{t,j}^{2}
\end{align}
$$
A problem with these estimates is that, if we initialize $m_{0} = v_{0} = 0$, they will always be biased (slightly too small). So we will correct for that bias by defining:
$$
\begin{align}
\hat{m}_{t,j}  & = \frac{m_{t,j}}{1-B_{1}^{t}} \\[2ex] 
\hat{v}_{t,j} & = \frac{v_{t,j}}{1-B_{2}^{t}} \\[2ex] 
W_{t,j} & =W_{t-1,j}- \frac{\eta}{\sqrt{ \hat{v}_{t,j} + \epsilon }}\hat{m}_{t,j}
\end{align}
$$
Note that $B_{1}^{t}$ is $B_{1}$ raised to the power of $t$ and likewise for $B_{2}^{t}$. To justify these corrections, note that if we were to expand $m_{t,j}$ in terms of $m_{0,j}$ and $g_{0,j}, g_{1,j}, \dots, g_{t,j}$ the coefficients would sum to $1.$ However, the coefficient behind $m_{0,j}$ is $B_{1}^{t}$ and since $m_{0,j}=0$, the sum of coefficients of non-zero terms is $1-B_{1}^{t}$ , hence the correction. The same justification holds for $v_{t,j}$.

Now, our update for weight $j$ has a step size that takes the steepness into account (like [[Adadelta]]) but also tends to move in the same direction (like [[Momentum (ML)|momentum]]). The authors of adam like setting:
- $B_{1}=0.9$
- $B_{2} = 0.990$
- $\epsilon = 10^{-8}$

Although we now have even more parameters, adam is not highly sensitive to their values. Even though we now have a step-size for each weight, and we have to update various quantities on each iteration of gradient descent, it’s relatively easy to implement by maintaining a matrix for each quantity $(m_{t}^{l}, v_{t}^{l}, g_{t}^{l}, g_{t}^{2^{l}})$ in each layer of the network.