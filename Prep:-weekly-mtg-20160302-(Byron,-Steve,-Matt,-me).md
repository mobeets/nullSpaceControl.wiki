
### Hypothesis performance with high vs. low angular error

Compared all hypotheses using trials where abs(angError) < 40 vs. abs(angError) > 40
In this case, EVERYTHING gets worse across the board except Vol's mean error goes down.

If instead you use 20 as your cut-off:

Fitting to high angular errors gives all hypothesis lower mean error. (more trials?)
Kinematics-mean always gets better for both covErrors.
Vol always gets worse for both covErrors.
Habitual's covOrient sometimes gets slightly better (2/4), but not always.
Cloud-hab sometimes gets better for both covErrors (2/4), but not always.


### Behavioral asymptote

Fit a three-parameter saturating exponential to the cursor progress. The trial where learning is said to be saturated is the trial number where the fitted curve achieves 85% of its max. Anywhere where the start height was higher than the end height was ignored.

![screen shot 2016-03-02 at 1 08 32 pm](https://cloud.githubusercontent.com/assets/1677179/13470017/f2ce5284-e077-11e5-8f65-8bbce0273f57.png)
![screen shot 2016-03-02 at 1 07 28 pm](https://cloud.githubusercontent.com/assets/1677179/13470016/f2c9d902-e077-11e5-92d9-95ea0fb1062e.png)


Note that for 20131205, cursor progress decreases over time because though the monkey successfully reorients the activity to point on average towards the target, the overall magnitude drops, so cursor progress goes down. so instead of cursor progress we could also look at cursor non-progress? (e.g., you want to minimize the projection onto the vector orthogonal to the target?)

Where the shuffle starts were set before:

each block starts from trial 1
first number is where pete had it starting
second number is end of block

20120525: 287 1004
20120601: 193 940
20131125: 95 405
20131205: 125 460

### Correlation in changes in activity

Two plans from last week:

__1.__ using CCA, project both Nul and Row into same space with maximum correlation, and __plot that correlation over time__.

this is correlation after doing CCA between cursor progress and YR or YN

shuffled block only:

![screen shot 2016-02-25 at 12 16 11 pm](https://cloud.githubusercontent.com/assets/1677179/13327856/ac2a73ca-dbb9-11e5-9098-2539de4d601d.png)

this was without filtering of angular error.
now, for block 2, on the left is the correlation of correlations with filtering, and on the right without:

![screen shot 2016-02-25 at 12 27 12 pm](https://cloud.githubusercontent.com/assets/1677179/13328154/2db6665a-dbbb-11e5-8c39-2705bc0d0cc2.png)


__2__. take chunks of time points and calculate __norms of all pairwise differences between activity__, for nul and row, separately. do these norms move together?

And now instead of looking for correlations in the norm of the changes, look for maximal correlations (using CCA) in the changes.
Red lines indicate where blocks change, so area in between two red lines is the shuffle block. all trials use the shuffle block's null space.

![screen shot 2016-03-01 at 11 51 49 am](https://cloud.githubusercontent.com/assets/1677179/13434746/ff954c26-dfa4-11e5-90f4-27e1aa5884cf.png)

![screen shot 2016-03-01 at 11 57 50 am](https://cloud.githubusercontent.com/assets/1677179/13434710/d760a764-dfa4-11e5-8da9-bf8871a7d535.png)

__3__. estimate __convergence of neural activity and behavior__ (cursor progress)

Each panel shows data for a given kinematics condition.
The black lines mark the start and end of shuffle trials.
The red line indicates the region of the last 25% of timepoints for a given kinematics condition.
During this time, CCA was used to to project the full latent activity and cursor progress into the highest correlated space.

The idea then is that if the activity _not_ in these last 25% of trials, when projected into the space found by CCA, is _still_ well correlated with cursor progress, then the monkey's model has already converged.

![screen shot 2016-03-02 at 10 36 26 am](https://cloud.githubusercontent.com/assets/1677179/13465222/ab6eadc2-e062-11e5-9b31-c614c23d4d3b.png)

Here's a day where it doesn't align as well:

![screen shot 2016-03-02 at 10 40 42 am](https://cloud.githubusercontent.com/assets/1677179/13465339/3e51da1a-e063-11e5-95d0-96428aaca9d3.png)


### Reaiming

Reaiming now implemented, using intuitive block activity only to fit the rotations, and basically it does better than other hypotheses for the second monkey, but not the first. this kinda makes sense given the perturbations:

(black dots are activity in intuitive block with perturbation mapping--look how they're basically just rotated to the wrong target!)

![screen shot 2016-03-02 at 10 49 26 am](https://cloud.githubusercontent.com/assets/1677179/13465634/9549f84c-e064-11e5-9081-371d64588566.png)


here's the unnormalized version:

![screen shot 2016-03-02 at 10 49 41 am](https://cloud.githubusercontent.com/assets/1677179/13465637/98e73a46-e064-11e5-9326-677fe083fd5d.png)


now here's 20120601, by contrast:

![screen shot 2016-03-02 at 10 56 35 am](https://cloud.githubusercontent.com/assets/1677179/13465868/7715236e-e065-11e5-99cf-4aaad22112ec.png)
![screen shot 2016-03-02 at 10 56 31 am](https://cloud.githubusercontent.com/assets/1677179/13465871/78672c62-e065-11e5-8b56-11324d4c366e.png)

Here's all the reaimings:

![screen shot 2016-03-02 at 11 00 52 am](https://cloud.githubusercontent.com/assets/1677179/13466003/16d33e40-e066-11e5-86e8-ef899efb761f.png)
