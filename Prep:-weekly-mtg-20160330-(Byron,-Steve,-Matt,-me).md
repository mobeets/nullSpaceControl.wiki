### Behavior, error, and CCA over time

* plots

### IME plots

* compare to normal decoder: for two days, very similar observed null activity

### DataHigh

* comparing distributions

### Errors by cursor-to-target angle

(Note: reveals difference between otherwise-similar hab and cloud-hab hypotheses.)

![screen shot 2016-03-28 at 2 35 57 pm](https://cloud.githubusercontent.com/assets/1677179/14086295/67bc1214-f4f2-11e5-99d3-5b8a6b9a452b.png)

![screen shot 2016-03-28 at 2 37 12 pm](https://cloud.githubusercontent.com/assets/1677179/14086322/923d8d2e-f4f2-11e5-8f4a-1457e14941a8.png)

(cov shapes along with true)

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