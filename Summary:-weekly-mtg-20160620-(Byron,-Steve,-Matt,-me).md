## Main changes

Multiple things have changed since the SfN abstract:

- using IME
- scoring with thetaActuals, not thetas
- no longer correcting bounds based on factor values
- cloud hypothesis now uses closest point, rather than sampling from set of near points

## Fitting 2d KDEs

__tl;dr__: null space activity is low-dimensional, and errors in joint KDEs (fit to 2d PCA projection matches) for the most part match the overall shape of mean error.

Null space is 2- or 3-d.

![screen shot 2016-06-15 at 1 49 35 pm](https://cloud.githubusercontent.com/assets/1677179/16091078/10f3c6d8-3300-11e6-939e-656d163aefc0.png)

![screen shot 2016-06-20 at 11 01 08 am](https://cloud.githubusercontent.com/assets/1677179/16199108/58dfd520-36d6-11e6-89a6-b8ed4ade0a56.png)

all dates agree in mean and kde error essentially exactly! so using mean is a good proxy for fitting the entire distribution, which is cool.

Still to do:
- what is the striping below?
- still need to look for visual agreement in the kdes (e.g., you can tell unconstrained is different, but what about the others?)

![screen shot 2016-06-15 at 5 23 35 pm](https://cloud.githubusercontent.com/assets/1677179/16097833/0ed28e0c-331e-11e6-875b-6685e20f9875.png)

## Misc.

results appear to be _mostly_ consistent across null space columns

