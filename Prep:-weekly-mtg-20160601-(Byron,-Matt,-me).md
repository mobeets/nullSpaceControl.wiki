## This week

Just to review, two things I think needing resolving before we can start a paper are:

1. Do our results change if we account for the monkey's estimate of the decoder? (_Does using IME change the relative orderings of hypotheses?_)

2. Can we distinguish between hypotheses within the "task dependent" hypotheses? (_Do the habitual, pruning, and cloud hypotheses make distinct predictions?_)

### 1. Hypotheses with and without IME

See `plots/allNew3/compare` for comparisons of hypothesis errors in mean without (` copy.png`) and with (`.png`) IME. As you can see, IME preserves the relative ordering for all dates except for 20120709, in which case under IME habitual is the best hypothesis, and then on 20120525 and 20120601 when cloud alone improves relative to the others. On all other dates, pruning is basically the best and unconstrained the worst on all sessions.

### 2. Habitual vs. pruning vs. cloud

In the course of trying to choose the best tuning parameter for the cloud hypothesis, I realized that just taking the _closest_ point in terms of row space (for both cloud and pruning) does just as good (pruning, except for on 20120709 when the covariance error gets slightly higher) or better (cloud) as the parameters I was using before. This made cloud a very competitive hypothesis for most dates.
