# mission_2 explanations

## diagnosis

Before the intervention, all groups had a true-positive rate of 1, so no one was missed. However, there were many false alarms: the false-positive rate was high (0.5 and 0.75). Overall accuracy was decent (0.625 and 0.75). So, for this task, the most important errors are false alarms, because they take time

## intervention

Causal mechanism: using an alternate sensor that can see in dark areas gives a better view and therefore fewer mistakes.
Assumption: the sensor detects all groups well.
Changing a threshold alone is insufficient because the threshold is not the problem. The problem is that some people who actually need help got lower scores than people who don't. If we lower the threshold, we catch more people who need help, but at the same time we also flag more people who don't

## tradeoffs

Benefits: there are no more false alarms (fpr  = 0), so staff who check on people will benefit. All people who need help were also flagged correctly (so, they benefit too)
Bears costs: Reviewers get more work (review rate is 0.188). People in darker scenes have the lowest coverage (0.625), so they are sent to review more often and may wait longer for help
Uncertain: the sample size is small, so we can't be certain that it actually works in real life
