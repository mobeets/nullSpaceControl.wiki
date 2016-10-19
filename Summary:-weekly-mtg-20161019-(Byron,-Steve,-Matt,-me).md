## To discuss

### SSS

![screen shot 2016-10-19 at 10 28 15 am](https://cloud.githubusercontent.com/assets/1677179/19522892/c599a30c-95e6-11e6-8dcb-e6ea0bbe7b77.png)

### Nelson's data

### Minimum energy as factors, with noise

Spike version:
1. Find spikes with minimum norm such that latent kinematics are satisfied.
2. Add gaussian spiking noise using spikeCountStd.
3. Convert to latents (will satisfy latent row space values by design.)

Latent version:
1. Find latents meeting cursor velocity while minimizing norm of null space value.
2. Subject to min and max total factor activity (using held out data).
3. Spiking noise: generate under factor analysis model (i.e., gaussian noise), then infer latents.

(And then, could set to nan anything that _now_ has invalid spiking values, but I don't.)


