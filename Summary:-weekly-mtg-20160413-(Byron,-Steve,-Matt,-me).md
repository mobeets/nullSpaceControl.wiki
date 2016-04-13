First we look at my evidence for a case where the IME decoder helps drastically:

Left column is IME decoder, Right column is true decoder.
Bottom panel is change in mean for each column (null: 1-8, row: 9-10) from intuitive activity to perturbation, conditioned on activity from the same thetaGrps, both in the perturbation's mapping.
Top panel is the average of each row in the bottom panel: blue is average of null (columns 1-8), red is average of row (columns 9-10).

So under IME decoder (and not under the true decoder), we see that changes in the mean row space activity are correlated with changes in the mean null space activity for a sparse set of aiming angles and columns.

![screen shot 2016-04-13 at 11 58 25 am](https://cloud.githubusercontent.com/assets/1677179/14500310/8918a506-016f-11e6-82f5-2e2804d2ec6d.png)
![screen shot 2016-04-13 at 12 01 33 pm](https://cloud.githubusercontent.com/assets/1677179/14500309/8917a58e-016f-11e6-9581-ab4049c4a37d.png)
![screen shot 2016-04-13 at 12 00 30 pm](https://cloud.githubusercontent.com/assets/1677179/14500311/8919abb8-016f-11e6-9a85-af703ff07aa1.png)
![screen shot 2016-04-13 at 11 59 31 am](https://cloud.githubusercontent.com/assets/1677179/14500308/8917705a-016f-11e6-9861-4145e8a20c1c.png)

* question: how can we relate changes in row space to changes in behavior? more change in row space means more learning, maybe?
* question: do row space pdfs change? (they're just 2d, so I can view them in whole)

Then we went through my cartoons.

* next week: smarter bounds control (don't just bound predictions by the marginal bounds)
* next week: mean shift hypothesis (sample from points in intuitive cloud that match the mean row space activity of the current aiming angle)
* next week: pair cartoons with evidence for/against for each hypothesis
* future-direction: SfN abstract (if we convince ourselves we have enough convincing results in the next few weeks)
* future-direction: sample all points instead of just one for each hypothesis
