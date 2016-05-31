## This week

Just to review, two things I think needing resolving before we can start a paper are:

1. Do our results change if we account for the monkey's estimate of the decoder? (_Does using IME change the relative orderings of hypotheses?_)

2. Can we distinguish between hypotheses within the "task dependent" hypotheses? (_Do the habitual, pruning, and cloud hypotheses make distinct predictions?_)

### 1. Hypotheses with and without IME

See `plots/allNew/compMean` for comparisons of hypothesis errors in mean with (` copy.png`) and without (`.png`) IME. As you can see, IME changes the relative ordering for all dates except for 20120709, in which case under IME habitual is the best hypothesis. On all other dates, pruning is the best and unconstrained the worst on all sessions.

I think this warrants _not_ using IME for the paper--for the sake of simplicity in methods--with us mentioning that accounting for the monkey's estimate of the decoder does not change our results.

### 2. Habitual vs. pruning vs. cloud

To be determined...


