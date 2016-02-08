## Small stuff

* for arbitrary unitary matrix, `V`: `(V^TV = I)`, `L' = (LV^T)(zV)`. Do the errors/norms/results change? No.

## Bigger stuff

### Comparing covariances

* First off, I've gone back and checked Pete's old code just to make sure, and yes, the covRatios I'm getting are the same ones he was getting, and these do not match what was in the write-up: Basically, everything but habitual hypothesis has crazy covRatios.

* The problem does appear to be super tiny eigenvalues (`det(cov(C)) = prod(eigs)`) making the determinant blow up

* I've found a new way of comparing covariance matrices.

a. implementation: `sum((v11 - v21).^2 + (v12 - v22).^2)`, where `v21 = var(D2*U1)` (if covariance matrices are the same, then a given eigenvector should explain the same amount of variance in both samples.)

b. intuitive: percent of variance explained in one data set using the other's eigenvectors.

c. consistent with mean error metric: 0 means perfect match

[insert plot below]

### Results of filtering data

