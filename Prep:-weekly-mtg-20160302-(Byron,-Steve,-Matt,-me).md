### Behavioral asymptote

Fit a three-parameter saturating exponential to the cursor progress. The trial where learning is said to be saturated is the trial number where the fitted curve achieves 85% of its max. Anywhere where the start height was higher than the end height was ignored.

![screen shot 2016-02-29 at 6 16 50 pm](https://cloud.githubusercontent.com/assets/1677179/13412478/7875358c-df11-11e5-8575-1ef491dff604.png)
![screen shot 2016-02-29 at 6 21 17 pm](https://cloud.githubusercontent.com/assets/1677179/13412480/7b480474-df11-11e5-9848-8793bf47641d.png)

Where the shuffle starts were set before:

each block starts from trial 1
first number is where pete had it starting
second number is end of block

20120525: 287 1004
20120601: 193 940
20131125: 95 405
20131205: 125 460

### Hypothesis performance with high vs. low angular error

Compared all hypotheses using trials where abs(angError) < 40 vs. abs(angError) > 40
In this case, EVERYTHING gets worse across the board except Vol's mean error goes down.

If instead you use 20 as your cut-off:

Fitting to high angular errors gives all hypothesis lower mean error. (more trials?)
Kinematics-mean always gets better for both covErrors.
Vol always gets worse for both covErrors.
Habitual's covOrient sometimes gets slightly better (2/4), but not always.
Cloud-hab sometimes gets better for both covErrors (2/4), but not always.

### Correlation in changes in activity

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
