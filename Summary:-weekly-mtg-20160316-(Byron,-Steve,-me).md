
initial re-aiming
then slower timescale change (null?) not picked up by behavioral change
    - re-mapping?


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
