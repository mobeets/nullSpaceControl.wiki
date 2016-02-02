## Tiny things

* Minimum c-v score: basically 0.

* Covariance scores: unconstrained and habitual are the only ones even slightly on the mark. Finding a discrepancy between the figure in Pete's write-up, and what his code is actually generating. Will look into this...

## Explorations

### Orthonormalized factors

`L = USV'`, `Znew = VZ`, `M2new = M2*V'`

Norms are preserved as long as you're just doing a rotation.
Thus, can't stretch with S. Anyway, factors are now orthogonal and sorted by variance.

### Hypothesis performance across days and monkeys

[plots here]

### New volitional hypotheses

* Standard
* Standard, no precursor
* FA w/ 2 PCs + baseline [e.g., RB = eye(2, 10)]
* FA w/ 3-4 PCs + baseline [e.g., RB = eye(3, 10)]

![](images/20160203/errOfMeans.png)

### Why does habitual fail?

### Kinematics-dependent norms


