
updates IME will make:
- cursor-target relationship
- direction he thinks cursor is moving
- null space

questions regarding ime:
- does IME estimate depend on null space?
- cross-validated estimates of IME model?

motivation for ime:
- want to make sure monkey knows what null space is
- think about 1st trial of perturbation: his null space activity is still the old mapping's null space

ime to do:
- evaluate habitual with CORRECTION in ime model
- evaluate all hypotheses with null space defined by ime
- fit ime on latents vs. on spikes, compare
- plots of whiskers and errors for ime fits

byron concern:
- monkey clearly never learns perturbation mapping as well--are our results solely driven by this?

fit null space for orthogonal movement directions
- e.g., use targ=0 to fit targ=90
- but then there's no unconstrained activity

future direction for estimating unconstrained:
- 2d moving BCI vs 3d moving BCI

unconstrained:
- null space distribution that doesn't change with task
    - steve says now call this "task invariant"
- vs. null space distribution takes up full range of possible activity (e.g., even when that space is not in the null of the current mapping)

to do:
- fit task invariant (hypothesis formerly known as unconstrained) hypothesis to intuitive data using different sets of targets
- fit intuitive using perturbation

