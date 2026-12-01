---
title: Binary Classification
tags:
  - dl
date: 2025-06-24
aliases:
  - binary classification
---
In binary classification, the goal is to assign the data $\mathbf{x}$ to one of two discrete classes $y \in \{ 0,1 \}$. In this context, we refer to $y$ as a *label*.

Examples of binary classification:
- Predicting whether a restaurant review is positive ($y=1$) or negative ($y=0$) from text data $\mathbf{x}$
- Predicting whether a tumor is present ($y=1$) or absent ($y=0$)

How is the binary cross-entropy loss function derived for binary classification?
?
Under the conditional probability view of ML, we set the model to predict a distribution of outputs.

For binary classification:
- We try to predict a Bernoulli distribution, which is parameterized by $\lambda$.
$$
Pr(y|\lambda)= \begin{cases}
1-\lambda, & y=0 \\
\lambda, & y=1
\end{cases} \quad \longrightarrow \quad Pr(y|\lambda)=(1-\lambda)^{1-y} \cdot \lambda^{y}
$$
- Thus we define the model to predict the $\lambda$, using the sigmoid function to constraint the network output between 0 and 1. The likelihood then becomes $Pr(y|\mathbf{x})=(1-\text{sig}[f[\mathbf{x}, \phi]])^{1-y} \cdot \text{sig}[f[\mathbf{x}, \phi]]^{y}$.
- Binary cross entropy loss is then just the negative log-likelihood of the above.
<!--SR:!fsrs,2026-12-12T05:56:10.412Z,11,10.96433194,2.11121424,2,2,0,0,2026-12-01T05:56:10.412Z-->
+++

What kind of distribution do we try to predict for binary classification?::Bernoulli distribution.
<!--SR:!fsrs,2026-12-20T05:56:22.838Z,19,18.52175344,1,2,2,0,0,2026-12-01T05:56:22.838Z-->

Why do we use the sigmoid for the final output in binary classification?::The sigmoid maps the output to $[0,1]$, so that it can appropriately represent a probability for the Bernoulli distribution.
<!--SR:!fsrs,2026-12-12T05:56:19.270Z,11,10.96433194,2.11121424,2,2,0,0,2026-12-01T05:56:19.270Z-->

We can follow the [[Loss Function Recipe|loss function recipe]] to construct the loss function. First, we choose a probability distribution over the output space $y\in \{ 0,1 \}$. A suitable choice is the [[Bernoulli Distribution]], which is defined on the domain $\{ 0,1 \}$. This has a single parameter $\lambda \in [0,1]$ that represents the probability that $y=1$:
$$
Pr(y|\lambda)= \begin{cases}
1-\lambda & &  y=0 \\
\lambda & &  y=1
\end{cases}
$$
![[Binary Classification-20250624101346084.png]]

This can equivalently be written as
$$
Pr(y|\lambda)=(1-\lambda)^{1-y} \cdot \lambda^{y}
$$

Then, we set the model $f[\mathbf{x},\phi]$ to predict the single distribution parameter $\lambda$. However, $\lambda$ can only take values in the range $[0,1]$, and we cannot guarantee that the network output will lie in this range. Thus, we pass the network output through a function that maps the real numbers $\mathbb{R}$ to $[0,1]$. A suitable choice is the [[Sigmoid|sigmoid]]:
$$
\text{sig}[z]=\frac{1}{1+\exp[-z]}
$$
Hence, we predict the distribution parameter as $\lambda=\text{sig}[f[\mathbf{x},\phi]]$. The likelihood then becomes:
$$
Pr(y|\mathbf{x})=(1-\text{sig}[f[\mathbf{x}, \phi]])^{1-y} \cdot \text{sig}[f[\mathbf{x}, \phi]]^{y}
$$
This is shown below for a shallow neural network model:

![[Binary Classification-20250624101937533.png]]

The loss function is the [[Log-Likelihood Criterion|negative log-likelihood]] of the training set:
$$
L[\phi]=\sum_{i=1}^{I}-(1-y_{i})\log \Big[1- \text{sig}[f[\mathbf{x}_{i}, \phi]]\Big] - y_{i} \log \Big[ \text{sig}[f[\mathbf{x}_{i}, \phi]] \Big]
$$
This is known as [[Binary Cross-Entropy Loss|binary cross-entropy loss]].

Binary cross entropy loss
?
$$
\begin{align*}
\text{BCELoss} &= \sum_{i=1}^{N} -t^{(i)}\log y^{(i)}-(1-t^{(i)})\log(1-y^{(i)}) \\[2ex]
\end{align*}
$$
where $y^{(i)}=\text{sig}[f[x_{i}, \phi]]$ is the predicted probability and $t^{(i)}\in \{ 0,1 \}$ is the ground truth. This is derived from the maximizing the likelihood of a Bernoulli distribution.
<!--SR:!fsrs,2026-12-20T07:41:19.014Z,26,26.45324266,9.41872918,2,13,2,0,2026-11-24T07:41:19.014Z-->
+++

The transformed model output $\text{sig}[f[\mathbf{x}, \phi]]$ predicts the parameter $\lambda$ of the Bernoulli distribution. This represents the probability that $y=1$, and it follows that $1-\lambda$ represents the probability that $y=0$. When we perform inference, we may want a point estimate of $y$, so we set $y=1$ if $\lambda>0.5$ and $y=0$ otherwise.

An important result is that:
$$
\frac{ \partial \ell_{i} }{ \partial \text{f}[\mathbf{x}_{i}, \phi] } = \text{sig}[\text{f}[\mathbf{x}_{i}, \phi]]-y_{i}
$$
where $\ell_{i}$ is the loss for a particular data sample. See question 7.5 of [[UDL Chapter 7 Problems]] for how this is derived – I quite liked this derivation!

Derivative of NLL w.r.t. pre-sigmoid activation
?
$$
\begin{align}
\frac{ \partial \ell_{i} }{ \partial \text{f}[x_{i}, \phi] }  & = y_{i}-t_{i} \\[2ex]
 & =\text{sig}[\text{f}[x_{i}, \phi]]-t_{i}
\end{align}
$$
where $y^{(i)}=\text{sig}[f[x_{i}, \phi]]$ is the predicted probability and $t^{(i)}\in \{ 0,1 \}$ is the ground truth.
<!--SR:!fsrs,2027-06-09T00:36:03.489Z,246,245.63613613,2.09058635,2,5,0,0,2026-10-06T00:36:03.489Z-->
+++