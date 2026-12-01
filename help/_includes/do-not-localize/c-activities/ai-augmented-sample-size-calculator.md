---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Adobe Target Sample Size Calculator estimates the inputs needed to plan an A/B test before launch, such as traffic, duration, number of experiences, or minimum detectable effect, using the values you provide.

**Intents:**

* Estimate the traffic needed for an A/B test, using the A/B (Target Reporting) tab or the A/B (CJA/Adobe Analytics) tab.
* On the A/B (CJA/Adobe Analytics) tab, estimate how long an A/B test would take to run and whether it is worth running.
* On the A/B (CJA/Adobe Analytics) tab, find out how many experiences (treatments) your traffic could support.
* On the A/B (CJA/Adobe Analytics) tab, find out how much of a lift you need to reach statistical significance (Minimum Detectable Effect).
* Choose the value the calculator determines under What do you want to know? on the A/B (CJA/Adobe Analytics) tab.
* Enable the Apply correction option to adjust the confidence level when comparing more than one offer against the control, on the A/B (Target Reporting) tab.

**Glossary:**

* **Sample Size Calculator** *(product-specific)*: A calculator in the Activities menu that estimates the inputs needed to plan an experiment before you launch it.
* **Daily traffic**: The number of users entering the experiment each day.
* **Lift** (A/B (Target Reporting) tab): The relative improvement over baseline that you want to detect, entered as a percentage of the baseline. For example, a 5% lift on an 11.8% baseline conversion rate targets 12.39%.
* **Baseline conversion rate** (A/B (Target Reporting) tab): The conversion rate of your current experience before the experiment starts.
* **Number of offers** (A/B (Target Reporting) tab): The number of experiences in your experiment, including the control.
* **Bonferroni correction** (A/B (Target Reporting) tab): A correction applied when more than two offers are compared, when Apply correction is enabled, to maintain the overall confidence level.
* **Number of experiences** (A/B (CJA/Adobe Analytics) tab): The number of variants, including the control.
* **Duration of A/B test** (A/B (CJA/Adobe Analytics) tab): The number of days the experiment runs.
* **Expected improvement** (A/B (CJA/Adobe Analytics) tab): The improvement you expect the experiment to produce.
* **Variance** (A/B (CJA/Adobe Analytics) tab): How spread out your metric values are. A click-through rate typically has low variance, while revenue per user can be much higher.
* **Confidence level**: The likelihood that a result is not due to chance. A 95% level allows a 5% chance of a false positive.
* **Statistical power**: The likelihood of detecting a real effect. An 80% power reduces false negatives but requires more traffic or time.
* **Minimum Detectable Effect** (A/B (CJA/Adobe Analytics) tab): The value to select when you have an experiment you want to run but want to know how much of a lift you need to reach statistical significance.

**Guardrails:**

* The Sample Size Calculator is a Beta, provided "as is" without warranty of any kind; Adobe has no obligation to maintain, correct, update, change, modify or otherwise support it, and you are advised to use caution and not to rely in any way on the correct functioning or performance of the Beta.
* The Beta is considered Confidential Information of Adobe.
* The calculator provides an estimate for planning an experiment.

**Terminology:**

* Canonical name: Sample Size Calculator
* Acronym: CJA (Customer Journey Analytics)
* Tab names: "A/B (Target Reporting)" and "A/B (CJA/Adobe Analytics)"

**FAQ:**

* Where do I access the Sample Size Calculator? Go to the Activities menu.
* What does the Sample Size Calculator estimate? It estimates the inputs needed to plan an experiment before you launch it: how much traffic you need, how long the test should run, how many experiences to include, or what minimum effect you can reliably detect.
* What can I choose to determine on the A/B (CJA/Adobe Analytics) tab? Under What do you want to know?, you can select Duration, Number of experiences, Traffic volume, or Minimum Detectable Effect, and the calculator uses the other inputs to determine the selected result.
* What do I do after I enter the values? Select Run calculation to generate the estimate, and select Reset to clear the current inputs and start again.
* What happens if required fields are incomplete? The Result panel prompts you to enter the missing values.
* What are the Advanced statistical settings? You can expand Advanced statistical settings to provide Confidence level and Statistical power when they are available for the selected calculation.

**Best practices:**

* Use the result together with your experiment design, expected traffic, baseline performance, and statistical requirements when deciding how long to run the activity.
* On the A/B (CJA/Adobe Analytics) tab, if you are unsure about Variance, leave the default value at 1.

**Personas:**

* **marketer:** Can select under What do you want to know? the value the calculator determines: Duration, Number of experiences, Traffic volume, or Minimum Detectable Effect. The calculator uses the other inputs to determine the selected result. Can enter the remaining values; the fields in the form change depending on the value selected under What do you want to know?. Can select Run calculation to generate the estimate, or Reset to clear the current inputs. If you are unsure about Variance, leave the default value at 1. Where: "A/B (CJA/Adobe Analytics)".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Access the A/B (CJA/Adobe Analytics) tab to calculate planning inputs for an A/B test.
* **Success check:** The Result panel displays the estimate after you complete the required fields and run the calculation.

+++

<!-- ai-section-version: 1 | source-hash: 41eed440 -->
