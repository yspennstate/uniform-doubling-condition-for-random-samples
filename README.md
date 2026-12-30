# The uniform doubling condition holds with high probability for independent samples

Yitzchak Shmalo

[Paper (PDF)](uniform-doubling-samples.pdf), [LaTeX source](uniform-doubling-samples.tex)

## Abstract

The uniform doubling condition, introduced by Shmalo as a property of a training set that
yields stability of accuracy for deep neural networks with piecewise linear activation, asks
that widening a truncated slab either multiply the number of data points in it or reach a
fixed fraction of all of them. We prove that independent samples have this property with
high probability. Let mu be a probability measure with density bounded above and below on a
convex body in R^n. For all truncation sets whose regions contain a ball of fixed radius and
all large N, with probability at least 1-1/N a sample of size N satisfies the condition with
constants independent of N, at all scales above a multiple of (log N / N)^(1/n). With n or
more truncations and a small radius the rate cannot be improved for the family of all such
sets. For a convex body with
C^2 boundary cut by k <= n-2 half-spaces in general position we obtain the exact critical
scale (log N / N)^(2/(n+1+k)), with matching bounds including the logarithm, under a
curvature condition that is automatic when k = 0. The proof uses a one-dimensional dichotomy
for log-concave profiles, the Brunn-Minkowski inequality, a lower bound for the caps of a
truncated body and Vapnik-Chervonenkis deviation bounds.

There is no code or data: the results are proved in the paper.
