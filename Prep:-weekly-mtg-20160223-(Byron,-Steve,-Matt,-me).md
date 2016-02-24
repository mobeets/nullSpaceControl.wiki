### What I learned this week

1. Hypothesis that fits mean and cov via cross-validation are NOT actually that good.
2. Cloud hypothesis is the best so far, both in mean and variance.

![](images/20160224/cv-mean.png)

3. Row and Nul activity are always very correlated. (No sign of consistent directionality of correlation change as trials go on.)

![](images/20160224/nul-time.png)
![](images/20160224/row-time.png)
![](images/20160224/row-nul-corrs.png)

### Sources of null activity

0. __No learning__: Even if monkey knows model, he may not care to change what he's doing (e.g., if perturbation is close enough to intuitive for a given angle that he decides he's good enough). LOOKS LIKE: Cloud.
1. __Model error__: Any mis-estimate of the model on the monkey's part will create "unintentional" null activity. LOOKS LIKE: IME?
2. __Yoking__: Even if monkey knows model, he may not be able to separate Nul and Row. LOOKS LIKE: Vol, Cloud.
3. __Freedom__: Given no other constraints, he may choose some residual null activity. LOOKS LIKE: Baseline, Minimum.

Note that ALL good hypotheses so far require draws from intuitive activity: Hab, Vol, Cloud.

And no real way to tell the difference between _no learning_ and _yoking_.

### Re-aiming hypothesis

Do a cloud fit, only sample from a rotated theta.
Calculating the best rotation per kinematics angle ends up explaining why 20120601 does so well at intermediate angles, but bad on the 0, 315 cases: in those cases, it looks like the monkey is re-aiming!

![](images/20160224/rot-scores-all.png)
![](images/20160224/rot-oneday.png)
![](images/20160224/rot-scores.png)


