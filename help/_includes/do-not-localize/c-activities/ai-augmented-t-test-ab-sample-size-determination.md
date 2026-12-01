---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to decide how long to run an A/B test in Adobe Target, using Auto-Allocate and the Sample Size Calculator with its five parameters.

**Intents:**

* Understand why an activity should not be stopped early.
* Understand how Auto-Allocate helps identify a winner.
* Use the Sample Size Calculator to estimate the sample size needed for a manual A/B Test activity.
* Understand how statistical significance, statistical power, minimum reliably detectable lift, baseline conversion rate and number of visitors are linked.
* Configure the RPV Metric version of the calculator.
* Understand the correction for comparing multiple offers.

**Glossary:**

* **Auto-Allocate** *(product-specific)*: a type of A/B test that identifies a winner among two or more experiences and automatically reallocates more traffic to the winner while the test continues to run and learn.
* **Sample Size Calculator** *(product-specific)*: the Adobe Target calculator that gives a rough estimate of the sample size needed for a successful test.
* **Fixed horizon test**: the page calls a manual A/B test a fixed horizon test.
* **Statistical significance**: the parameter that sets how much tolerance there is for false positives; a commonly used level is 5%, which corresponds to a confidence level of 95%.
* **Confidence level**: 100% minus the significance level.
* **p-value**: the probability of the observed outcome, computed by assuming that both offers have the same conversion rate; if it is smaller than the significance level, Target concludes that the conversion rates of A and B are statistically different.
* **Statistical power**: the probability of detecting a real difference in conversion rate of a certain magnitude; a commonly used value is 80%.
* **Minimum reliably detectable lift**: the smallest difference in conversion rate that the test detects reliably.
* **Baseline conversion rate**: the conversion rate of the control offer (offer A).
* **Number of visitors**: the sample size that the test needs.

**Guardrails:**

* To get accurate results, you must reload the page before changing any parameter numbers, and repeat this every time you change any parameter numbers.
* Monitoring the activity until statistical significance is achieved causes the confidence interval to be vastly underestimated, making the test unreliable.
* Obtaining zero false positives can never be guaranteed by a statistical test.
* Each time you compare two offers, the chance of getting a false positive is equal to the significance level.
* In the RPV Metric tab of the calculator, make sure that the extreme order filter is selected (control offer total revenue) and checked (control offer sum of squares revenue).

**Prerequisites and permissions:**

* To use the RPV version of the calculator, you need the number of visitors to the control offer, the total revenue for the control offer and the sum of squares revenue for the control offer.

**Applicability:**

* A manual A/B Test activity (a fixed horizon test): the Sample Size Calculator helps determine the sample size needed for a successful test.
* An Auto-Allocate activity: using the Sample Size Calculator is optional because Auto-Allocate declares a winner.

**Terminology:**

* Canonical name: Sample size — variant: number of visitors
* Synonyms: "false positive" = "Type I error"; "false negative" = "Type II error"
* Acronym: RPV (Revenue per Visit)

**FAQ:**

* Why should an activity not be stopped early? When the number of observations is low, there is a high likelihood that a positive or negative lift is observed by chance because the conversion rate is averaged over a low number of visitors.
* What does Auto-Allocate do differently from a standard A/B test? Auto-Allocate monitors the goal metric performance of all experiences and sends more new entrants to the high-performing experiences proportionately, while a standard A/B test keeps a fixed traffic distribution.
* What does Target display for an Auto-Allocate activity before and after a winner is found? Target displays a badge indicating "No Winner Yet" until the activity reaches the minimum number of conversions with sufficient confidence, and then displays a badge declaring the winning experience.
* How are the five parameters of an A/B test related? They are interlinked, so when four of them are established, the fifth can be calculated.
* Which parameters does the analyst set, and what is calculated? The statistical significance, statistical power, minimum reliably detectable lift and baseline conversion rate are set by the analyst, and the required number of visitors is calculated from these numbers.
* What does the calculator output? After you enter the baseline conversion rate and the daily traffic across all offers, the spreadsheet outputs the number of visitors required for detecting a lift of 1%, 2%, 5%, 10%, 15%, and 20%, accepts a custom minimum reliably detectable lift, and outputs the number of weeks required for the test, rounded up to the nearest whole week.

**Examples:**

* Sample size and confidence intervals: if offers A and B have true conversion rates of 10% and 15% and are shown to 100 visitors each, there is a 95% chance of observing 4% to 16% for offer A and 8% to 22% for offer B, so the test cannot distinguish between the two offers; with 5,000 visitors each, the ranges are 9% to 11% and 14% to 16%, so the test can distinguish between them.
* Calculating the time to run the test: to detect a lift of 5% in 80 out of 100 tests, a sample size of 100,000 visitors to each offer is needed; with 20,000 visitors per day and two offers, the test runs 2*100,000/20,000 = 10 days, which is rounded up to two weeks.
* Correction for comparing multiple offers: with five offers A/B/C/D/E and A as the control, four comparisons are done, and the probability of a false positive is 18.5% even when the confidence level is 95%.

**Best practices:**

* It is recommended to always use a confidence level of 95% or above.
* As a general guideline, a 95% confidence level and an 80% statistical power are recommended.
* It is recommended that the required time always be rounded up to the nearest whole week, so day-of-week effects are avoided.
* Calculate the sample size with the Sample Size Calculator before any A/B test begins.
* Determine the minimum reliably detectable lift by the business requirements, considering the trade-offs between detecting small lifts and running the test for longer periods of time.
* When using Revenue per Visit (RPV) as a metric, in general it requires 20-30% longer to achieve the same level of statistical confidence for the same level of measured lift; consider this when choosing between straight conversion rate and RPV as the metric on which to base your final business decision.

**Related pages:**

* Stopping an activity prematurely as one of the ten pitfalls of A/B testing: Ten common A/B testing pitfalls and how to avoid them (c-activities/t-test-ab/common-ab-testing-pitfalls.md)
* The full explanation of Auto-Allocate: Auto-Allocate overview (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)
* Using the calculator in the Target UI: Sample Size Calculator (c-activities/sample-size-calculator.md)

**Personas:**

* **marketer:** Can enter the baseline conversion rate and the daily traffic across all offers in the sample size calculator, and decide on the statistical significance (recommendation: 95%) and the statistical power (recommendation: 80%). The spreadsheet outputs the number of visitors required for detecting a lift of 1%, 2%, 5%, 10%, 15%, and 20%, lets the user input a custom minimum reliably detectable lift, and outputs the number of weeks required for the test, rounded up to the nearest whole week. Where: "Number of visitors".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Access the Adobe Target Sample Size Calculator before setting up your A/B test.
* **Next:** To use the calculator in the Target UI: Sample Size Calculator (c-activities/sample-size-calculator.md); For the full explanation of Auto-Allocate: Auto-Allocate overview (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)

+++

<!-- ai-section-version: 1 | source-hash: 452d5edb -->
