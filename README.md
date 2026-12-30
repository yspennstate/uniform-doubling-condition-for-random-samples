# The uniform doubling condition holds with high probability for independent samples

Yitzchak Shmalo

[Paper (PDF)](uniform-doubling-samples.pdf), [LaTeX source](uniform-doubling-samples.tex)

## Abstract

The uniform doubling condition, introduced by Shmalo as a property of a training set that
yields stability of accuracy for deep neural networks with piecewise linear activation,
asks that widening a truncated slab either multiply the number of data points in it or
reach a fixed fraction of all of them. We prove that independent samples have this
property with high probability. Let mu be a probability measure with density bounded above
and below on a convex body K in R^n. For every family of truncation sets whose truncation
regions contain a ball of radius r_0, and for all large N, a sample of size N from mu
satisfies the condition with constants that do not depend on N, at all scales above a
constant multiple of (log N / N)^(1/n), with probability at least 1 - 1/N. With n or more truncations and r_0 small, the rate cannot be improved for the family of all
such truncation sets. For uniform data in a ball without truncation it
improves to (log N / N)^(2/(n+1)). The proof uses a one-dimensional dichotomy for
densities with a log-concave profile, the Brunn-Minkowski inequality, a cone volume
estimate and Vapnik-Chervonenkis relative deviation bounds. The thickness assumption on
the truncation regions cannot be dropped.

There is no code or data: the results are proved in the paper.
