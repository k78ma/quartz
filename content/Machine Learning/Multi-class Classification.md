---
title: Multi-class Classification
tags:
  - dl
date: 2025-06-24
aliases:
  - multi-class classification
  - multiclass cross-entropy loss
---
The goal of multi-class classification is to assign an input data example $\mathbf{x}$ to one of $K>2$ classes, so the target label is $t \in \{1,2,\dots,K\}$.

Examples:
- Predicting which of $K=10$ digits $t$ is present in an image of a handwritten number.
- Predicting which of $K$ possible words $t$ follows an incomplete sentence $\mathbf{x}$.

Following the [[Loss Function Recipe|loss function recipe]], we first choose a distribution over the target space $t$. In this case, we have $t \in \{1,2,\dots,K\}$, so we choose the *categorical distribution*, which is defined on this domain. This has $K$ parameters $\lambda_1,\lambda_2,\dots,\lambda_K$, which determine the probability of each category:
$$
P(t=k)=\lambda_k.
$$
- Constraints: Each $\lambda_k$ is in the range $[0,1]$ and they sum to $1$.

What kind of distribution do we predict in a multi-class classification problem?
?
Categorical distribution — each class has an associated probability, which sum to one.

![[Multi-class Classification-1796375521798.webp]]
<!--SR:!fsrs,2026-12-09T00:42:37.757Z,2,2.3065,2.11121424,2,2,0,0,2026-12-07T00:42:37.757Z-->
+++

How is the multi-class cross-entropy loss function derived for multi-class classification?
?
Under the conditional probability view of ML, we set the model to predict a distribution of outputs.

For multi-class classification:
- We try to predict a **categorical distribution**, which is parameterized by probabilities $\lambda_{1}, \dots, \lambda_{K}$ for each class:
$$
Pr(y=k) = \lambda_{k}
$$
- Thus, we define the model to predict these $K$ outputs.
- We use the **softmax function** to so that each $\lambda_{k}$ is in range $[0,1]$ and they sum to one.
- Then, the likelihood that input $\mathbf{x}$ has label $y=k$ is the $k$-th term of the softmaxed output vector, $Pr(y=k|\mathbf{x})=\text{softmax}_{k}\big[f[x,\phi]\big]$.
- The multi-class cross entropy loss is then just the negative log-likelihood of the above.
<!--SR:!fsrs,2026-12-21T00:32:27.403Z,14,13.8358397,2.1043314,2,3,0,0,2026-12-07T00:32:27.403Z-->
+++

We use a network $f[\mathbf{x},\phi]$ with $K$ outputs to compute these $K$ probability parameters from input $\mathbf{x}$. Unfortunately, the network outputs do not necessarily obey the aforementioned constraints; thus, we pass them through a function that ensures these constraints are respected. This is usually a [[Softmax|softmax]] function.

The softmax takes an arbitrary vector of length $K$ and returns a vector of the same length but where the elements are now in the range $[0,1]$ and sum to $1$. The $k$-th output of the softmax function is
$$
\text{softmax}_k[\mathbf{z}]
=
\frac{\exp[z_k]}
{\sum_{k'=1}^{K}\exp[z_{k'}]},
$$
where the exponential functions ensure positivity, and the sum in the denominator ensures that the $K$ numbers sum to one.

The predicted probability that input $\mathbf{x}$ belongs to class $k$ is therefore
$$
y_k
=
P(t=k\mid\mathbf{x})
=
\text{softmax}_k\!\Big[f[\mathbf{x},\phi]\Big].
$$

Given a training set $\{(\mathbf{x}_i,t_i)\}_{i=1}^I$, the negative log-likelihood loss is
$$
\begin{aligned}
L[\phi]
&=
-\sum_{i=1}^{I}
\log\!\Big[
\text{softmax}_{t_i}\big[f[\mathbf{x}_i,\phi]\big]
\Big] \\[2ex]
&= -\sum_{i=1}^{I}\log\left[ \frac{\exp[f_{t_{i}}[\mathbf{x}_{i}, \phi]]}{\sum_{k'=1}^{K}\exp(f_{k'}[\mathbf{x}_{i}, \phi])} \right] \\[2ex]
&=
-\sum_{i=1}^{I}
\left(
f_{t_i}[\mathbf{x}_{i,\phi]}-\log\!\left[
\sum_{k'=1}^{K}
\exp\!\big(f_{k'}[\mathbf{x}_i,\phi]\big)
\right]
\right)
\end{aligned}
$$
where $f_{t_i}[\mathbf{x}_i,\phi]$ and $f_{k'}[\mathbf{x}_i,\phi]$ denote the $t_i$-th and $k'$-th outputs of the network, respectively. This is called *multiclass cross-entropy loss*.



![[Multi-class Classification-1785273313741.webp]]

In multi-class classification, the transformed model output represents a categorical distribution over the possible classes $t\in\{1,2,\dots,K\}$. How do we do inference/get a point estimate?
?
We predict the most probable class:
$$
\hat{y}
=
\underset{k}{\operatorname{argmax}}\;
P(t=k\mid\mathbf{x},\hat{\phi})
=
\underset{k}{\operatorname{argmax}}\;
y_k.
$$
<!--SR:!fsrs,2026-12-21T00:25:17.047Z,14,13.82690327,2.11121424,2,2,0,0,2026-12-07T00:25:17.047Z-->
+++

The original negative log-likelihood loss is:
$$
L[\phi] = -\sum_{i=1}^{I}\log y_{t_{i}}^{(i)}
$$
Let $\mathbf{t}^{(i)}$ be a one-hot encoding of the ground-truth class $t_i$, so that $t_{t_i}^{(i)}=1$ and every other element is zero. Then the loss can be written more explicitly in **cross-entropy form** as:
$$
L[\phi]
=
-\sum_{i=1}^{I}\sum_{k=1}^{K}
t_k^{(i)}\log y_k^{(i)},
$$
- Can think of this as a similarity measure between true distribution and predicted distribution, like a [[Kullback-Leibler Divergence|KL divergence]].

where
$$
y_k^{(i)}
=
\text{softmax}_k\!\Big[f[\mathbf{x}_i,\phi]\Big].
$$
Because the target vector is one-hot, only the correct class contributes to the loss. For the correct class, we take the negative log of its predicted probability. Every other class has a target value of zero, so its contribution to the sum is zero.


Multiclass cross-entropy
?
$$
L[\phi] =-\sum_{i=1}^{I}\sum_{k=1}^{K} t_k^{(i)}\log y_k^{(i)},
$$
where $t$ is a one-hot vector such that only the correct class contributes to the loss.
- $K$ classes, $I$ data samples
<!--SR:!fsrs,2026-12-20T03:52:12.883Z,128,128.44813239,2.09745544,2,4,0,0,2026-08-14T03:52:12.883Z-->
+++