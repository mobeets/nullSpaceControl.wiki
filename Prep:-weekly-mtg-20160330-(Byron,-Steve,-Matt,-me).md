### New hypothesis

Sources of information about 8-d null space activity:

* Dependence on theta

![screen shot 2016-03-30 at 11 57 10 am](https://cloud.githubusercontent.com/assets/1677179/14148714/92be5878-f66e-11e5-9b21-0d2c4cb8c18e.png)

* Dependence on row space activity

![screen shot 2016-03-30 at 11 54 19 am](https://cloud.githubusercontent.com/assets/1677179/14148614/2d29f3dc-f66e-11e5-931c-3d5e7cb7db9f.png)

* Correlations amongst the [8x1] vectors

![screen shot 2016-03-30 at 11 53 48 am](https://cloud.githubusercontent.com/assets/1677179/14148615/2d2bc31a-f66e-11e5-9a6d-56ee47247694.png)

Note: We can actually drop all but three dimensions to maintain most of the hypotheses' scores (using the SVD from intuitive activity in the perturbation block). Only covErrorOrient seems even slightly affected, and then only minorly.

Here's my current approach:

1. Fit a model on the intuitive data in the perturbation null space that predicts the 1st column of null space activity given the two columns of row space activity.
2. Fit a model that now predicts the 2nd column, given the row activity and the 1st column. And so on...
3. Now just use this model to predict null space columns in the perturbation block.

Note that this doesn't use thetas at all, and yet it looks pretty good! Not only that, but there's no sampling either: The variability comes solely from the row space activity.

![screen shot 2016-03-30 at 12 46 47 pm](https://cloud.githubusercontent.com/assets/1677179/14150115/8047876c-f675-11e5-9240-bfababee14e6.png)

Also, I've clearly been ignoring the raw cloud hypothesis for some reason? (This one also doesn't use thetas.)

### Errors by cursor-to-target angle

(Note: reveals difference between otherwise-similar hab and cloud-hab hypotheses.)

![20120525-errorbykin](https://cloud.githubusercontent.com/assets/1677179/14147716/a28570b0-f66a-11e5-9bdf-9643d60a6859.png)
![20120601-errorbykin](https://cloud.githubusercontent.com/assets/1677179/14147717/a29a6b6e-f66a-11e5-81d0-e117edb11d79.png)
![20120709-errorbykin](https://cloud.githubusercontent.com/assets/1677179/14147720/a2b58fa2-f66a-11e5-9d83-146c8a30fa7e.png)
![20131125-errorbykin](https://cloud.githubusercontent.com/assets/1677179/14147718/a2a9b5f6-f66a-11e5-82ae-5618d58b9cfc.png)
![20131205-errorbykin](https://cloud.githubusercontent.com/assets/1677179/14147719/a2ad08e6-f66a-11e5-819d-ffd58a62d850.png)


### Learning and Error

* implemented Patrick's learning metrics: Lbest, Lmax, lrn (not yet validated)
* for cloud-hab: more learning --> less mean error

(axes flipped so that more positive always means more learning)

![screen shot 2016-03-29 at 10 38 43 am](https://cloud.githubusercontent.com/assets/1677179/14111860/6e5bb07c-f59a-11e5-92a0-305abe14879b.png)
```
rsq =

    0.5075    6.1823    0.0474    0.5056
    0.0312    0.1934    0.6755    1.0650
    0.0595    0.3796    0.5605    0.0838
    0.1102    0.7428    0.4219    0.6043
    0.5782    8.2258    0.0285    0.0796
```
where 1st col = rsq, 3rd col = p-val of F-test

and the trends are the same for habitual and cloud-hab


### IME plots

* compare to normal decoder: for two days, very similar observed null activity

First shown them `hypsByTrials` and how the ones that increase with time are the same ones that in the right plot below (the non-IME model scores) have higher mean errors.

![screen shot 2016-03-30 at 11 39 48 am](https://cloud.githubusercontent.com/assets/1677179/14148090/22bebe7a-f66c-11e5-93ec-3301395e22f5.png)

Now show them `hypsByTrials_ime` and how the better score also results in errors not going up as much over time.

![screen shot 2016-03-30 at 11 39 32 am](https://cloud.githubusercontent.com/assets/1677179/14148091/22c331bc-f66c-11e5-9664-a0d5440e136f.png)

### DataHigh

* comparing distributions

### Behavior, error, and CCA over time

* plots
