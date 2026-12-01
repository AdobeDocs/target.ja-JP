---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** An A/A test splits traffic between two identical experiences to check that the activity, the implementation, and the reporting work as expected in Target, and the page explains why identical experiences can still show lift and how to run the test.

**Intents:**

* Understand what an A/A test is and how it differs from an A/B test.
* Decide whether to run an A/A test when implementing a new testing tool such as Target.
* Understand why identical experiences can show lift.
* Run an A/A test by using regular A/B testing methodology.

**Glossary:**

* **A/A test:** A test that splits traffic between two identical experiences, normally with a 50/50 traffic allocation split.
* **Data peeking:** Looking at the test data early and frequently while trying to determine which experience is performing better.
* **Significance level:** A threshold specified by the user that determines how likely it is that the test reports a significant difference in conversion rates between two different experiences when, in fact, there is no real difference. A commonly used significance level in A/A and A/B testing is 5%.
* **Confidence level:** 100% - significance level. A 5% significance level corresponds to a confidence level of 95%.
* **False positive (Type I error):** A test that reports a significant difference in conversion rates between two experiences when, in fact, there is no real difference.
* **Minimum effect size:** The minimum lift below which an effect is not important to your business.
* **Adobe Target Sample Size Calculator** *(product-specific)*: A tool that helps you determine what sample size you should aim for and how long you should run the test.

**Terminology:**

* Canonical name: A/A test. Variant: A/A testing.
* Synonyms: "False positive" = "Type I error".
* Do not confuse: "A/A test" ≠ "A/B test". In an A/B test, traffic is allocated to two or more different experiences; one experience is typically the "control" and variations are tested against it, and you typically want to discover a lift in conversion. In an A/A test, your goal is usually to determine that there is no difference in lift between the identical experiences.

**FAQ:**

* **Why would an organization run an A/A test?** Some organizations perform A/A testing when implementing a new testing tool, such as Target, to determine whether the activity was set up correctly, the code was implemented correctly, and the reporting is accurate.
* **Do many organizations run A/A tests?** Few organizations run A/A tests, but it is good practice to run them as sanity-check experiments.
* **Why can identical experiences show lift?** There are two main reasons: the A/A test was monitored continually (data peeking), and statistical significance impacts your test results.
* **Can an A/A test show statistical significance?** With continuous peeking, A/A tests are guaranteed to show "statistical significance" (a confidence above a certain threshold, such as 95%) at some point during the test. With a 95% confidence level, 1 in 20 A/A tests could show statistically significant lift in conversions; with a 90% confidence level, 1 in 10 tests could show lift in conversions when testing identical experiences.
* **What is the goal of an A/A test after the desired sample size is reached?** In an A/A test, the goal is to not see a statistically significant result after the test has reached the desired sample size.

**Best practices:**

* Run A/A tests as sanity-check experiments to build trust after implementing the tool or before performing A/B tests that could impact conversion and revenue.
* If you decide that an A/A test is necessary in your organization, be aware that the identical experiences might temporarily show a difference from the control. This can be normal, depending on the time the test is allowed to run. The difference should shrink given more time and visitors. Depending on the significance level of your test, there is also a chance that one experience shows a difference in lift and is even declared the winner.
* Use regular A/B testing methodology: decide ahead of time what sample size to use, based on the minimum effect size, power, and significance levels you find acceptable.
* Allow adequate time and visitors before you reach any conclusions.

**Related pages:**

* Determining the sample size to aim for and how long to run the test: Adobe Target Sample Size Calculator (c-activities/t-test-ab/sample-size-determination.md)
* How long to run an activity, and other helpful tips and tricks: How long should you run an A/B test? (c-activities/t-test-ab/sample-size-determination.md)
* Tips and tricks for running tests: Ten common A/B pitfalls and how to avoid them (c-activities/t-test-ab/common-ab-testing-pitfalls.md)

**Personas:**

* **marketer:** Can run an A/A test by using regular A/B testing methodology. Can decide ahead of time what sample size to use, based on the minimum effect size, power, and significance levels that are acceptable. Can use the Adobe Target Sample Size Calculator, an important tool to help determine what sample size to aim for and how long to run the test. Can allow adequate time and visitors before reaching any conclusions. The page states that identical experiences might temporarily show a difference from the control. Where: "Best practice".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Decide ahead of time what sample size to use, based on the minimum effect size, power, and significance levels you find acceptable.
* **Success check:** In an A/A test, the goal is to not see a statistically significant result after your test has reached the desired sample size.
* **Next:** To learn how long to run an activity and find helpful tips: How long should you run an A/B test? (c-activities/t-test-ab/sample-size-determination.md); To learn more helpful tips and tricks for running tests: Ten common A/B pitfalls and how to avoid them (c-activities/t-test-ab/common-ab-testing-pitfalls.md)

+++

<!-- ai-section-version: 1 | source-hash: 417da641 -->
