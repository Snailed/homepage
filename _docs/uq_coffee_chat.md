---
title: "Uncertainty Quantification: Ideals, realizations and how to measure them"
---
# Introduction
As Bayesian deep learning methods become bigger and better, it becomes increasingly relevant to ask: are they ready for the real world? Why do we need UQ, and do existing methods fulfil this need?
Answering this requires a holistic view of UQ that extends beyond Bayesianism and takes the perspective of practitioners: engineers, scientists, policy-makers, doctors etc.
We discussed this in a coffee chat on December 1st, 2026. The goal was to sketch a benchmark to rank different UQ methods.
 
# The role of UQ in the real world
First, we discussed _"who needs UQ?"_.
 
There was consensus that decision-making requires uncertainty estimates. When poor decisions have severe consequences, decision-makers should be informed when confidence is low, so they can abstain or decide differently.
 
Examples of such cases are
- Medical diagnostics
- Robotics in safety-critical applications
- Policy-making
- Finance
- Science (when to trust a result)
 
Regulators and stakeholders may also want robust UQ when evaluating novel methods in sensitive fields.
 
An important point was that all applications could benefit from UQ to some degree. However, UQ is currently not free: it costs accuracy, compute, data, assumptions, time to learn, code complexity etc., so the return on investment is not worth it in all settings. A great, cheap UQ method could benefit many more applications than those listed above.
 
UQ may also be relevant beyond these settings, for example in generative models for entertainment: an LLM writing a novel might be highly uncertain about a specific paragraph, meaning that many different phrasings or meanings of it would be valid.
 
# UQ qualities important to users
Next, we discussed *"which qualities make UQ valuable to these users?"*
 
An overall theme was that users should be able to place some _blind trust in the system_: if applied according to good practice or a standard protocol, the method should be _calibrated_, _robust_ and _interpretable_.
 
Calibrated here means providing a score that is correlated with correctness: if the uncertainty is low, so should the error be; if it is high, so should the error be. Preferably, the score should take the individual prediction into account.
Calibration should also, within reason, hold both in- and out-of-distribution, though we agreed that certain assumptions on the input data are fair.
 
Robustness covers several different but adjacent targets. The quality of the uncertainty estimates should not depend too much on hyperparameter tuning - both so users can trust that whatever configuration they found is good enough, and so adversarial users cannot tune hyperparameters to achieve desirable metrics (e.g. to get a paper accepted or pass regulation).
There is also a stability perspective: uncertainty estimates should be similar regardless of seed, initialization, floating-point precision and hardware.
 
From an interpretability point of view, a decision-maker must be able to infer a decision (or decide not to decide) from the score, linking back to calibration. Scores should therefore have an understandable range (e.g. 0-100%), and may need to be split into different kinds of uncertainty depending on the problem. For instance, in an image generative model, uncertainty may need to be given per patch/pixel rather than as a single number.
 
Interpretability also means that users can evaluate the quality of the uncertainty estimates without being specialists in the field; Bayesian methods, for instance, often require specific training to evaluate. The assumptions made by the UQ method should be fair and understandable (hint: a weight-space prior does not satisfy this...). A non-specialist practitioner implementing a UQ method should be able to tell _whether_ it is well-calibrated - which, for a robust method, it should be most of the time. The same goes for regulators and stakeholders.
 
Ideally, there should be a standard protocol or library that achieves calibrated, robust and interpretable uncertainty estimates without relying too much on the expertise of the practitioner, regulator or stakeholder.
 
# Metrics of UQ
Finally, we brought these qualities back to the real world: *"how do we measure a method against these qualities?"*
 
For calibration, many methods are already in common use: apply the method to a model and measure score vs. error, both in-distribution and at various levels of out-of-distribution. A method can thus be evaluated on both "Is uncertainty correlated with error?" and "Does uncertainty classify in- vs. out-of-distribution data?". Aleatoric uncertainty estimates can also be compared with real error estimates from scientific measurement devices.
 
For robustness, we generally expect a limited impact of hyperparameters.
This can be investigated by evaluating each method on a (fair) grid of its hyperparameters: is there a large variance in performance across configurations?
Then, take the best configuration on one dataset and check how it performs on other datasets compared to the optimal configuration for each of those. If it holds up well across datasets and models, the method is robust.
 
An important consensus was that UQ rarely exists in a vacuum and is often part of a decision loop, which a benchmark should reflect. One example is an active learning setting on MNIST: train a model on a small subset, then use uncertainty estimates to decide which data points to learn from next. There should be some active learning theorem stating that well-calibrated UQ estimates give optimal learning. A risk setting can also be emulated by assigning a "cost" to each label.
