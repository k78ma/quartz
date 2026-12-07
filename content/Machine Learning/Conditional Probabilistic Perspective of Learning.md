---
title: Conditional Probabilistic Perspective of Learning
tags:
  - dl
date: 2025-06-19
aliases:
  - conditional probabilistic perspective of learning
---
In the conditional probabilistic perspective of ML, what does a model try to compute?::It computes a conditional probability distribution $Pr(y \,|\, x)$ of possible outputs $y$ given $x$, instead of directly computing a prediction $y$.
<!--SR:!fsrs,2027-01-06T08:16:09.416Z,39,38.90515015,1,2,2,0,0,2026-11-28T08:16:09.416Z-->

What does the loss function encourage in the conditional probability perspective of ML?::The [[Loss Function|loss]] encourages each training output $y_{i}$ to have a high probability under the distribution $Pr(y_{i}\, | \, x_{i})$, computed from the corresponding $x_{i}$.
<!--SR:!fsrs,2026-12-08T07:42:37.628Z,14,14.21704924,4.01060897,2,3,0,0,2026-11-24T07:42:37.628Z-->

> [!example]- Conditional probability model examples
> 
> ![[Maximum Likelihood for Loss Functions-20250609235217601.png]]
>
>- **a)** Regression task, where the goal is to predict a real-valued output $y$ from the input $x$ based on training data $\{ x_{i}, y_{i} \}$ (orange points). For each input value x, the model predicts a distribution $Pr(y\, | \,x)$ over the output $y \in  R$. The loss function aims to maximize the probability of the observed training outputs $y_{i}$ under the distribution predicted from the corresponding inputs $x_{i}$. 
>- **b)** To predict discrete classes $y \in  \{1, 2, 3, 4\}$ in a classification task, we use a discrete probability distribution, so the model predicts a different histogram over the four possible values of $y_{i}$ for each value of $x_{i}$.
>
>![[Maximum Likelihood for Loss Functions-20250609235734997.png]]
>
>- **c)** To predict counts $y\in \{ 0,1,2,\dots \}$ we use distributions defined over positive integers
>- **d)** To predict directions $y \in  (-\pi, \pi]$, we use distributions defined over circular domains

## Computing a distribution over outputs

How can a model $f(x,\phi)$ be adapted to compute a probability distribution?
?
We choose a parametric distribution $Pr(y\,|\,\theta)$ defined on the output domain $y$. Then, the network computes the parameters $\theta$ of this distribution.
- Example: Predicting the mean and variance parameters that characterize a normal distribution.
<!--SR:!fsrs,2026-12-30T07:41:35.941Z,36,35.93233085,1,2,3,0,0,2026-11-24T07:41:35.941Z--> 
+++

For example, suppose the prediction domain is the set of real numbers, so $y \in \mathbb{R}$. Here, we might choose the univariate normal distribution, which is defined on $\mathbb{R}$. This distribution is defined by the mean $\mu$ and variance $\sigma^{2}$, so $\theta=\{ \mu, \sigma^{2} \}$. The model might predict the mean $\mu$, and the variance $\sigma^{2}$ could be treated as an unknown constant.

## Inference
We use [[Log-Likelihood Criterion|log-likelihood]] as a loss function to find the best parameters. 

Under the conditional probability view of ML, the network no longer predicts the outputs $y$ but instead determines a probability distribution over $y$. However, we often want to use a point estimate rather than a distribution. How can we do this?
?
To do this, we return the maximum of the distribution (the most likely):
$$
\hat{y}=\underset{y}{\operatorname{argmax}}\Big[Pr(y|f(x,\hat{\phi}))\Big]
$$
It's usually possible to find an expression for this in terms of the distribution parameters $\theta$ predicted by the model. For example, in the univariate normal distribution, the maximum occurs at the mean $\mu$.
<!--SR:!fsrs,2027-01-30T08:49:06.394Z,57,56.75502863,1,2,3,0,0,2026-12-04T08:49:06.394Z-->
+++

## Multiple Outputs
Often, we wish to make more than one prediction with the same model, so the target output $\mathbf{y}$ is a vector. For example, we might want to predict a molecule's melting and boiling point (multivariate regression), or the obstacle class at every point in an image (multivariate classification). While it's possible to define multivariate probability distributions and use a neural network to model their parameters as a function of the input, it's more usual to treat each prediction as independent.

For networks with multiple outputs, what can we do instead of using multivariate probability distributions?
?
Treat each prediction as independent, such that the probability becomes a product of univariate terms:
$$
Pr(\mathbf{y}\, | \,\mathbf{f}[\mathbf{x}, \phi]) = \prod_{d} Pr(y_{d}\, | \,\mathbf{f}_{d}[\mathbf{x}, \phi])
$$
<!--SR:!fsrs,2026-12-07T01:16:16.390Z,0,2.3065,2.11810397,1,1,0,1,2026-12-07T01:06:16.390Z-->
+++
<!--SR:!fsrs,2026-12-07T00:52:45.814Z,0,2.3065,2.11810397,1,1,0,1,2026-12-07T00:42:45.814Z-->

**Independence** implies that we treat the probability $Pr(\mathbf{y}|\mathbf{f}[\mathbf{x}, \phi])$ as a product of univariate terms for each element $y_{d} \in  \mathbf{y}$:
$$
Pr(\mathbf{y}\, | \,\mathbf{f}[\mathbf{x}, \phi]) = \prod_{d} Pr(y_{d}\, | \,\mathbf{f}_{d}[\mathbf{x}, \phi])
$$
where $\mathbf{f}_{d}[\mathbf{x}, \mathbf{\phi}]$ is the $d$-th set of network outputs, which describe the parameters of the distribution over $y_{d}$. For example: 
- To predict multiple continuous variables $y_{d}\in \mathbb{R}$, we use a normal distribution for each $y_{d}$, and the network outputs $f_{d}[\mathbf{x}, \mathbf{\phi}]$ predict the means of these distributions. 
- To predict multiple discrete variables $y_{d} \in \{ 1,2,\dots,K \}$, we use a categorical distribution for each $y_{d}$. Here, each set of network outputs $\mathbf{f}_{d}[\mathbf{x}, \mathbf{\phi}]$ predicts the $K$ values that contribute to the categorical distribution for $y_{d}$.

When we minimize the [[Log-Likelihood Criterion|negative log-likelihood]], this product becomes a sum of terms:
$$
L[\phi]= - \sum_{i=1}^{I} \log[Pr(\mathbf{y}_{i} \, | \,\mathbf{f}[\mathbf{x}_{i}, \mathbf{\phi}])] = - \sum_{i=1}^{I} \sum_{d} \log \Big[ Pr(y_{id} \, | \, \mathbf{f}_{d}[\mathbf{x}_{i}, \mathbf{\phi}]) \Big]
$$
where $y_{id}$ is the $d$-th output from the $i$-th training example.

To make two or more prediction types simultaneously, we similarly assume the errors in each are independent. 
- Example: To predict wind direction and strength, we might choose the von Mises distribution (defined on circular domains) for the direction, and the exponential distribution (defined on positive real numbers) for the strength.

For multi-output neural networks, the independence assumption implies that the joint likelihood of the predictions is the {=product=} of individual likelihoods. These terms will become {=additive=} when we compute the negative log-likelihood.
<!--SR:!fsrs,2026-12-09T01:05:15.401Z,2,2.3065,2.11121424,2,2,0,0,2026-12-07T01:05:15.401Z!fsrs,2026-12-09T01:03:02.581Z,2,2.3065,2.11121424,2,2,0,0,2026-12-07T01:03:02.581Z-->
