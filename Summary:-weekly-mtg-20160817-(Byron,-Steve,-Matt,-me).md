## To discuss

* lack of Lincoln sessions... (18 vs 4)
* __uncontrolled uniform hypothesis__: uniform distribution between `min(Y1*NB2), max(Y1*NB2)`, as long as the spike count is valid
* __minimal energy sampling hypothesis__: given `Y2(t,:)`, pick `Y1*(NB2*NB2')` such that the final spike count is nearest the minimal energy point, as long as the spike count is valid
* proposal: Only present sampling-based hypotheses. Cartoons still work as a guide, but we just implement them by using actually observed latent values on a held-out set.
* how to illustrate habitual
* rotation hypothesis

### New hyps results

Equation-based
![screen shot 2016-08-17 at 11 18 58 am](https://cloud.githubusercontent.com/assets/1677179/17742039/7bcc9136-646c-11e6-949d-a3f9dc2224a2.png)

Sampling-based
![screen shot 2016-08-17 at 11 18 38 am](https://cloud.githubusercontent.com/assets/1677179/17742040/7be5f96e-646c-11e6-82da-ad6c12f2597f.png)

## Discussed

## Extra


### Hypotheses

First approach is pure equation-based. Either small variance (minimal energy), or variance filling the allowable space (uncontrolled).

A. Equation-based
   * Minimal/baseline energy
   * Uncontrolled

But maybe there's some allowable range of null space activity, and so we want to sample observed activity for it. So we split up the trials into train and test, and then for each timepoint we reproduce the observed row space activity. The uncontrolled hypothesis then says null and row have nothing to do with one another as long as the total activity is in within physiological ranges. The minimal energy hypotheses says that, given the produced row space value, null space activity is chosen so as to produce the final value closest to minimal energy use.

B. Sampling-based
   * Minimal/baseline energy
   * Uncontrolled

But then both of these fail. So maybe there's some empirical structure to activity. The question is then how is it adjusted after learning a new mapping. One approach says nothing at all changes (cloud). The other says corrections are made depending on context (cursor-target angle), and then only in the row-space, which are the minimally-required directions (habitual).

C. Learning-focused
   * Cloud (yoking)
   * Uncontrolled (no yoking)
   * Habitual (no yoking)
