
## Discussed

- We discuss the changes in CCA between YR and YN over time. Seems to always ramp up? Hard to interpret, would probably take multiple weeks to unpack. Will table as a potential future direct.
- I show them the view of ||YR|| and ||YN|| over time, and then ||YR||/(||YR|| + ||YN||). Steve says he likes this view.


![20120709-](https://cloud.githubusercontent.com/assets/1677179/13816755/042f49a4-eb66-11e5-8f21-946da3e604f5.png)
![20120709-cca](https://cloud.githubusercontent.com/assets/1677179/13816756/04407a1c-eb66-11e5-878a-9e8c5c19b902.png)

- I show them how I used the behavioral saturating thresholds to pick my sessions.

- Finally, I show them how we can score hypothesis performance over time, since the hypotheses predict activity independently over time.

Sometimes the cloud/habitual fits get better along with performance:

![20120709-](https://cloud.githubusercontent.com/assets/1677179/13750337/67ed526a-e9db-11e5-95d5-be8dae148180.png)

![screen shot 2016-03-14 at 11 48 38 am](https://cloud.githubusercontent.com/assets/1677179/13750360/802f248e-e9db-11e5-969d-93d93cde7e83.png)

And sometimes they get worse:

![20120525-](https://cloud.githubusercontent.com/assets/1677179/13750400/aced38a8-e9db-11e5-8116-71f6f1ce4a1c.png)
![screen shot 2016-03-14 at 11 48 55 am](https://cloud.githubusercontent.com/assets/1677179/13750405/af7efeda-e9db-11e5-8d2f-8dd1b5aa8845.png)

Steve interprets this as fatal news: Habitual/Cloud, in two out of four sessions, gets worse with time.
He doesn't seem to buy my "poor man's version" of a rotated hypothesis, as even the 20131125 rotated version seems to get worse right at the end:

Note how initially, no rotation is the best model, but with time, the -45 model becomes the best.

![screen shot 2016-03-16 at 12 26 27 pm](https://cloud.githubusercontent.com/assets/1677179/13820117/583aaf6e-eb72-11e5-830b-021cf7690d83.png)

But I count this method of looking at hypothesis scores over time as a WIN! We now have a clear metric for a good hypothesis: The hypothesis should get lower errors over time if the monkey is _transitioning_ to the new hypothesis, or stay the same if he is using the same hypothesis throughout the block.

* Instead of this poor man's stuff, we need to use IME...

* Steve notes lessons from Xiao's experiment:
- initially: re-aiming
- then: slower timescale change (null space change?) not picked up by behavioral change = re-mapping


## TO DO
check null activity per 100 trial bins
(compare using actuals across whole block
    vs. actuals within current trial bin block)

simulate true hypothesis and see if errors truly go down over time


ways it should go down:
- changing model, same hypothesis
- changing hypothesis


SIMULATIONS
- keep true row activity as close as possible
- sample this as mean from normal, with private variance of factor analysis
- then go to spikes using factor
    Lz + mu + private noise
- feed that into hypothesis assessment
    - make sure experiment is loading up latents from spikes
- just do this for perturbation

FIT HYPOTHESIS using B2 as baseline, B1 as what you're fitting
- if same hypothesis does best going in both directions, that's good...


IME
- fit to the intuitive block--should outperform true decoder
