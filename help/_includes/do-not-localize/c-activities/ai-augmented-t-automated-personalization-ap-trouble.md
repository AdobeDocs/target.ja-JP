---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page lists common problems in Automated Personalization (AP) activities, with the cause, the expected behavior or the suggested solution for each.

**Intents:**

* Find out why an Automated Personalization activity takes too long to build models and what to change to speed it up.
* Find out why an Automated Personalization activity did not generate lift.
* Fix offer content that shows on incorrect pages because of URL and template testing rules.
* Understand why a metric that depends on a conversion metric never converts.
* Fix Experience URLs that do not work as expected.

**Glossary:**

* **Optimization goal / post goal**: the two kinds of conversion metric named on the page. In both cases, once the metric is converted, the visitor is released from the experience and the activity is restarted.
* **Target request entry constraint** *(product-specific)*: the place where the URL and template testing rules are added in an Automated Personalization activity (for example, target-global-mbox). It is evaluated only once.
* **Input audience**: the audience of the activity where the necessary template rules are added. Audience evaluation happens upon each request (call).

**Terminology:**

* Canonical name: Automated Personalization — Acronym: AP

**FAQ:**

* **Why is my Automated Personalization activity taking too long to build models?** The page names the number of experiences, the traffic to your site, and the selected success metric as activity setup choices that affect the time models need to build.
* **Do I lose activity data if I change the success metric from RPV to conversion?** No. The page states that you do not lose activity data if you change the success metric from RPV to conversion.
* **Why does a metric that depends on a conversion metric never convert?** The page states this behavior is expected: once a conversion metric is converted, the visitor is released from the experience and the activity is restarted.
* **When are URL and template testing rules evaluated in an Automated Personalization activity?** They are added to the Target request entry constraint, where they are evaluated only once. Audience evaluation happens upon each request (call).

**Troubleshooting:**

* **My Automated Personalization activity is taking too long to build models**
  * Cause: the number of experiences, the traffic to your site, and the selected success metric affect the time that models need to build.
  * Solution: review the activity setup. Check whether the success metric set to RPV can change to conversion (conversion activities tend to require less traffic to build models). Check whether the success metric is far down the sales funnel from the activity experiences (a lower activity conversion rate increases the traffic requirements, as a minimum number of conversions is required). Check whether some offers or experiences can be excluded (fewer experiences speed up model building). Check whether a higher-traffic page would suit the activity better (more traffic and conversions in the activity locations make models build quicker).
* **My Automated Personalization activity did not generate lift**
  * Cause: several factors are required for lift: the offers must be different enough to influence visitors, the offers must be located somewhere that makes a difference to the optimization goal, there must be enough traffic and statistical "power" in the test to detect the lift, and the personalization algorithm must work well. Typically, the issue stems from the offers or locations not having a large enough impact on the optimization goal to be detected with statistical significance.
  * Solution: first make sure that the content and locations of the activity experiences truly make a difference to the overall response rates, by using a simple, non-personalized A/B test. Compute the sample sizes ahead of time to ensure that there is enough power to see a reasonable lift, then run the A/B test for a fixed duration without stopping it or making any changes. If the A/B test results show statistically significant lift on one or more of the experiences, a personalized activity is likely to be successful. Personalization can work even if there are no differences in the overall response rates of the experiences.
* **My Automated Personalization activity URL is showing offer content on incorrect pages**
  * Cause: the URL and template testing rules are added to the Target request entry constraint (for example, target-global-mbox) and evaluated only once. After a visitor qualifies for an activity, the Target request-level targeting rules are not reevaluated, whereas the targeting audience is added to the location targeting rules.
  * Solution: add the necessary template rules as the input audience of the activity.
* **Any metric dependent on a conversion metric never converts**
  * Cause: the page states this behavior is expected. Once a conversion metric (whether an optimization goal or a post goal) is converted, the visitor is released from the experience and the activity is restarted.
* **My Experience URLs are not working as expected**
  * Solution: if you are not able to see the preview in the new tab (due to the browser cache), try refreshing two or three times. You can also copy the link and open it in a new browser or a new session. If you changed any content, regenerate the Experience URL links and share the new links with your teammates.

**Examples:**

* Dependent metric in an Automated Personalization activity: an activity has a conversion metric (C1) and an additional metric (A1) that depends on C1. When a visitor enters the activity for the first time and has converted neither C1 nor A1, A1 is not converted due to the success metric dependency. If the visitor converts C1 and then converts A1, A1 is still not converted, as the visitor is released when C1 is converted.

**Personas:**

* **marketer:** Can troubleshoot Automated Personalization (AP) activities, for example by changing the success metric from RPV to conversion without losing activity data, or by excluding some offers or experiences to speed up model building. Can also add the necessary template rules as the input audience of the activity when offer content shows on incorrect pages. The page states that a metric that depends on a conversion metric never converts, because the visitor is released from the experience once the conversion metric is converted. Where: "Troubleshooting".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Review your activity setup and check whether you can make changes that improve the speed at which models build.

+++

<!-- ai-section-version: 1 | source-hash: 03f8e9ba -->
