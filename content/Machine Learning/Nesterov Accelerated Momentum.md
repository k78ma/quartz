---
title: Nesterov Accelerated Momentum
tags:
  - dl
date: 2025-07-10
aliases:
  - Nesterov accelerated momentum
---
The momentum term can be considered a coarse prediction where the SGD algorithm will move next. 

Nesterov Accelerated Momentum
?
Nesterov accelerated momentum computes the gradients at the point predicted by the current momentum rather than at the current point:
$$
\begin{align}
\mathbf{m}_{t+1} \quad  & \longleftarrow \quad \beta\cdot \mathbf{m}_{t} + (1-\beta) \sum_{i\in  \mathcal{B}_{t}} \frac{ \partial \ell_{i} [\phi_{t} - \alpha\beta \cdot \mathbf{m}_{t}] }{ \partial \phi } \\[2ex]
\phi_{t+1} \quad  & \longleftarrow \quad \phi_{t} - \alpha \cdot  \mathbf{m}_{t+1}
\end{align}
$$
where now the gradients are evaluated at $\phi_{t}-\alpha \beta\cdot \mathbf{m}_{t}$.

![[Nesterov Accelerated Momentum-20250710160416676.png]]
<!--SR:!fsrs,2027-01-14T02:12:27.357Z,18,18.18015363,2.1043314,2,3,0,0,2026-12-27T02:12:27.357Z-->
+++

- One way to think about this that the gradient term now corrects the path provided by momentum alone.

