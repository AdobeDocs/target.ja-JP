---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Describes ten common pitfalls of A/B testing in Adobe Target, such as ignoring the significance level, monitoring tests, or stopping them early, and how to avoid each one.

**Intents:**

* Understand the effect of the significance level and the confidence level on false positives.
* Apply the Bonferroni correction for post-test segmentation and for tests of multiple offers.
* Decide when to declare one winner, several winners, or a tie in a test of multiple offers.
* Plan the sample size, the statistical power and the length of a test before starting it.
* Decide whether to use a one-tailed test, monitor a test, stop it, or change its traffic allocation.
* Choose a metric that reflects the business objective and account for novelty effects and the consideration period.

**Glossary:**

* **Significance level:** the likelihood that a test reports a significant difference in conversion rate between two offers when in fact there is none. The marketer selects it before the test is designed.
* **Confidence level:** the likelihood that a test does not report such a false positive. It is determined before a test is run. 100% - confidence level = significance level.
* **Confidence interval:** determined after a test is complete. It is impacted by three key factors: the sample size of the test, the significance level, and the population standard deviation.
* **Type I error (false positive):** a test that reports a significant difference when there is none, that is, incorrectly rejecting the null hypothesis that is true.
* **Type II error (false negative):** a test that shows no statistical difference between the experiences when there actually is a true difference.
* **Statistical power:** the probability that a test detects a real difference in conversion rate between offers. Two key factors determine it: the sample size, and the magnitude of the difference in conversion rate that you want the test to detect.
* **Post-test segmentation:** slicing and dicing the results of a test based on visitor segments after the A/B test concludes. Each post-test segment represents a separate test.
* **Bonferroni correction:** divides the significance level by the number of comparisons to come up with the significance level that you must achieve to keep the confidence level at 95%.
* **One-tailed test:** a test of whether offer B is better than offer A; the direction of the test must be determined before the test commences ("a priori").
* **Regression to the mean:** the phenomenon where conversion rates converge toward their true long-term values as the test collects more data points, so an offer that performed well in the initial days can fail to keep up that performance.
* **Novelty effect:** a reaction of visitors to change, not a statistics problem. Returning visitors might at first engage less fully with a new offer, or visitors might react positively only because the change introduces something new.
* **Consideration period:** the time period from when the A/B testing solution presents an offer to a visitor to when the visitor converts.

**Terminology:**

* Canonical name: A/B testing; variant: A/B/n testing, where n is the number of offers that you are testing simultaneously.
* "False positive" = "Type I error"; "false negative" = "Type II error".
* Acronym: CTR (click-through rate)

**FAQ:**

* **How do the confidence level and the significance level relate?** 100% - confidence level = significance level, so a 95% confidence level corresponds to a significance level of 5%.
* **Should you not do post-test segmentation?** No, post-test segments are valuable. To avoid the cumulative false positive issue, after you have identified a post-test segment, consider testing it in a new test, or apply the Bonferroni correction.
* **Can you look at the results during a test?** It is fine to look at the test results during the test to make sure that you implemented the test correctly, but do not draw conclusions or stop the test before the required number of visitors is reached.
* **What happens to visitors when the traffic allocation changes during a test?** Visitors who were originally allocated to an experience remain in their initially assigned experience; the change in traffic allocation impacts new entrants only.
* **How can you tell whether a new offer under-performs because of a novelty effect?** You can segment your visitors into new and returning visitors and compare the conversion rates. If the novelty effect is the only cause, the new offer wins with new visitors and eventually with returning visitors too.
* **Which kind of tests does Adobe Target use?** Adobe Target always uses two-tailed tests.

**Examples:**

* Ten tests at a 95% confidence level: approximately a 40% chance of detecting one or more false positives, given that there is no real lift (1 - 0.95^10 = 40%).
* An A/B/C/D/E test with a 95% confidence level: four comparisons (control to B, C, D and E) give an 18.5% probability of a false positive instead of 5%. With the Bonferroni correction, the significance level is 5%/4 = 1.25%, which is a 98.75% confidence level for an individual test.
* To identify the offer with the highest conversion rate among n = 5 offers, n(n-1)/2 = 10 comparisons are needed, so the Bonferroni correction requires a significance level of 5%/10 = 0.5%, a confidence level of 99.5%. Such a high confidence level might require running the test for an unreasonably long period.
* Skiing offer (CTR of 20%, average revenue of $50, expected revenue of $10) compared with a cycling offer (CTR of 10%, average revenue of $250, expected revenue of $25): an A/B test with CTR as the metric would pick an offer that does not maximize revenue.
* Traffic allocation split 50/50 then changed to 80/20 with an average time to conversion of two days: for the first days the results might look skewed, as if the conversion rate plummeted, and they normalize after the visitors have taken two days to convert.

**Best practices:**

* Carefully consider the right metric for the test based on relevant business goals; monitor your business metrics, or use a metric that is closer to your business goal, if possible.
* Decide on a confidence level before the test starts, and adhere to this threshold when evaluating the results after the test ends.
* Calculate the sample size (number of visitors) before the test is started, and wait for the calculated sample size to be reached before stopping the test.
* To avoid under-powering your test, consider that a typical standard for a well-powered test includes a confidence level of 95% and a statistical power of 80%.
* Adjust the confidence level when doing post-test segmentation or evaluating more than one alternative, for example, by using the Bonferroni correction.
* One-tailed tests should only be used in the rare situations in which you are only interested in whether one offer is better than the other and not the other way around.
* We recommend that you do not change the traffic allocation percentages during the testing period because this can skew your test results until the data normalizes. If you want to change percentages or greatly affect the flow of visitors into each experience, we recommend that you create a new activity or copy the activity, and then edit the traffic allocation percentages.
* Allow some time for visitors who were exposed to the test offers to convert after a new entry to the test has been stopped.

**Personas:**

* **marketer:** Can follow the steps listed to avoid A/B testing pitfalls. The steps are to carefully consider the right metric based on relevant business goals and to decide on a confidence level before the test starts. They also include calculating the sample size (number of visitors) before the test is started and waiting for it to be reached before stopping the test. Another step is to adjust the confidence level when doing post-test segmentation or evaluating more than one alternative, for example by using the Bonferroni correction. Where: "Conclusion: Success with A/B testing by recognizing and stepping around the pitfalls".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Calculate the sample size (number of visitors) before the test is started.

+++

<!-- ai-section-version: 1 | source-hash: a55f7767 -->
