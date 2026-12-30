# The uniform doubling condition holds with high probability for independent samples

Yitzchak Shmalo

[Paper (PDF)](uniform-doubling-samples.pdf), [LaTeX source](uniform-doubling-samples.tex)

## Abstract

The uniform doubling condition, introduced by Shmalo as a property of a training set that
yields stability of accuracy for deep neural networks with piecewise linear activation, asks
that widening a truncated slab either multiply the number of data points in it or reach a
fixed fraction of all of them. We prove that independent samples from a density bounded above
and below on a convex body in R^n have this property with high probability. For all truncation
sets whose regions contain a ball of fixed radius it holds at all scales above a multiple of
(log N / N)^(1/n), and for n or more truncations and a small radius this rate cannot be
improved. For a body with C^2 boundary and one set of k half-spaces in general position we
find the critical scale. For k <= n-2 it is (log N / N)^(2/(n+1+k)), under a curvature
condition that is automatic when k = 0. For k = n-1, when the hyperplanes meet on the
boundary, it is N^(-1/n): the logarithm disappears. The proofs use the Brunn-Minkowski
inequality and Vapnik-Chervonenkis bounds, applied in the last case near the two corners.

There is no code or data: the results are proved in the paper.
