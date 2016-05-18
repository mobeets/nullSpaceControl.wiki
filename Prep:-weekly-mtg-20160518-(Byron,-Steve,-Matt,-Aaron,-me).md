## Questions

* should we continue fitting by thetaGrps?
* is optimizing tuning parameters by date cheating?

## Completed

### Fit unconstrained using pairs of targets

so say:
* 0,180 to fit 90,270
* 90,270 to fit 0,180
* 45,225 to fit 135,315
* 135,315 to fit 45,225

Example:

![screen shot 2016-05-12 at 2 52 16 pm](https://cloud.githubusercontent.com/assets/1677179/15226599/621275b0-1851-11e6-99b0-65ee42f1cf27.png)

For all dates, no real change in errors! Kinda cool.

### Perturbation predicting intuitive

changes:
* for means: ordering mostly preserved, except for 20120709 habitual is better than pruning
* for means: pruning/habitual becomes _less_ better than zero/unconstrained
* for cov: unconstrained usually gets better (all but 20131205), and sometimes is actually the lowest (20120525, 20120601)

For example of cov getting better, see below (top row is normal, bottom row is fitting reverse):

![screen shot 2016-05-17 at 11 23 45 am](https://cloud.githubusercontent.com/assets/1677179/15328479/01a19a78-1c23-11e6-94ca-57901465e5aa.png)

### Resampling when null space activity out of bounds

For example:

![screen shot 2016-05-18 at 10 24 23 am](https://cloud.githubusercontent.com/assets/1677179/15364952/66d2ce16-1cec-11e6-9599-5b720ffa95fb.png)

### Histograms of marginals

### IME

#### hypothesis errors

Cloud becomes one of the best hypotheses--other hyps stay the same (mean shift becomes less good).

![screen shot 2016-05-18 at 12 46 12 pm](https://cloud.githubusercontent.com/assets/1677179/15367480/3a885668-1cf7-11e6-827d-e2e84fa734b5.png)
![screen shot 2016-05-18 at 12 46 04 pm](https://cloud.githubusercontent.com/assets/1677179/15367495/51b184cc-1cf7-11e6-98b0-f302bd2f9790.png)


#### IME fits

see `plots/ime` for all figs. here's an example:
![20131205_1](https://cloud.githubusercontent.com/assets/1677179/15218693/10c73082-182f-11e6-8ebd-8f92c0699f96.png)
![20131205_2](https://cloud.githubusercontent.com/assets/1677179/15218694/10c8cbd6-182f-11e6-96f5-3d04219f4f4d.png)
![20131205_bytrial](https://cloud.githubusercontent.com/assets/1677179/15219293/38cb46a2-1831-11e6-9e6b-39a29dd66bf1.png)

![screen shot 2016-05-12 at 11 11 08 am](https://cloud.githubusercontent.com/assets/1677179/15219559/3da9a0d2-1832-11e6-8754-7af1e2d6bcee.png)

#### IME fit on latents just adds a constant offset to angular errors.

ratio of mean(abs(ang_errors)) = range of 1.25 - 1.75
difference of mean(abs(ang_errors)) = range of 0.3 - 0.45

so basically it's a 25-75% addition to the errors, but still better than true decoder

#### IME makes perturbation null space activity the same size as intuitive activity.

![screen shot 2016-05-17 at 1 40 08 pm](https://cloud.githubusercontent.com/assets/1677179/15332751/e472a89a-1c34-11e6-91d1-8ca0a5023dd4.png)

