## Problem set-up

Inputs:

* Y1 [nt1 x 10] - latent activity during intuitive block
* theta1 [nt1 x 1] - cursor-to-target angle during intuitive block
* YR2 [nt2 x 2] - row space latent activity during perturbation block
* theta2 [nt2 x 1] - cursor-to-target angle during perturbation block

Outputs:

* YB2 [nt2 x 8] - null space latent activity during perturbation block

## Perspectives

So basically the intuitive block serves as our training data, and the perturbation block as our testing data. But we get additional information: the row space activity.

Intuitively, then, there are three sources of information to predict each [8x1] null space latent activity:

1. Dependence on theta
2. Dependence on row space activity
3. Correlations amongst the [8x1] vectors.

I'll discuss each of these in turn..
(Figures from `plot.highLevelCorrelations`.)

### 1. Dependence on theta

Perturbation null space activity projected into space with maximal correlation with (sin(theta), cos(theta)), with points colored by thetaGrp:

![screen shot 2016-03-29 at 3 37 40 pm](https://cloud.githubusercontent.com/assets/1677179/14121139/315c3d84-f5c4-11e5-982d-30eb8ae9ab4d.png)

### 2. Dependence on row space activity

![screen shot 2016-03-29 at 3 57 35 pm](https://cloud.githubusercontent.com/assets/1677179/14121860/2c66c90e-f5c7-11e5-9f40-e591043d7f9a.png)
![screen shot 2016-03-29 at 3 57 49 pm](https://cloud.githubusercontent.com/assets/1677179/14121862/2c6a7e50-f5c7-11e5-9fac-f7787f653ffb.png)


### 3. Correlations amongst the [8x1] vectors

These appear to be somewhat different in different blocks, but still:

![screen shot 2016-03-29 at 3 58 53 pm](https://cloud.githubusercontent.com/assets/1677179/14121861/2c69e774-f5c7-11e5-9034-7e71468dab1e.png)
![screen shot 2016-03-29 at 3 58 39 pm](https://cloud.githubusercontent.com/assets/1677179/14121863/2c6b7fbc-f5c7-11e5-9453-cdf840e45384.png)

## Approaches
