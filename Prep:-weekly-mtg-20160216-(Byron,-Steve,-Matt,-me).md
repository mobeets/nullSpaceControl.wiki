
To do:

- volitional with max: norms still too large??
- filter out trials where null activity doesn't change?

## Main points

If you just view the perturbation null space activity over time (even starting later in trial count to allow for learning to supposedly be complete), it's clear that things are changing over time:

![](images/20160216/20120525.png)

As Matt puts it, this is a broken assumption of our hypotheses. Learning is still occurring. So how to move forward? He proposes two options:

1. Can choose filtering to insist that there's not that much change
    - i.e., drop out kinematics angle entirely, or at least choose the subset of trials you use based on where the null activity is stable

2. Or could come up with hypotheses that account for changes over time
    - but seems best to focus on where they're not changing, and then approach the learning problem
