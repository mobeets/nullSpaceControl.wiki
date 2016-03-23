bug for within-trial alignment: bug for volitional, minimum, baseline (but not serious)

simulations:

- latents to spikes to latents: `U = Lz + diag(ph)/L'` instead of `U = Lz`
- roughly, it seems that adding noise to latents make the covErrorShape better, but the covErrorOrient worse.
- and curiously, the volitional errMean seems to be the same in hab or cloud sims, but the covError is somehow basically dead on.
- also, for cloud-sim data, the covErrors for habitual seem to be the same as the true data; not so for hab-sim

![screen shot 2016-03-23 at 12 36 15 pm](https://cloud.githubusercontent.com/assets/1677179/13992801/da5cb9c0-f0f3-11e5-94c7-21c8aafa5892.png)
![screen shot 2016-03-23 at 12 36 01 pm](https://cloud.githubusercontent.com/assets/1677179/13992800/da15dcd0-f0f3-11e5-9eb5-e8b25a7d0bb5.png)


ime

- outperforming cursor errors in intuitive block
- mild hypothesis improvement?

![screen shot 2016-03-23 at 12 21 47 pm](https://cloud.githubusercontent.com/assets/1677179/13992370/36946654-f0f2-11e5-804e-9af1dd732d75.png)

![screen shot 2016-03-23 at 12 24 20 pm](https://cloud.githubusercontent.com/assets/1677179/13992366/3209ba76-f0f2-11e5-85e8-1f55d210eecc.png)

- also, volitional hypothesis totally blows up for some reason (like, from errOfMeans of 6, to 1000)
