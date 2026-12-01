---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page lists common issues with Automated Personalization (AP) activities, with the cause and the suggested solution for each.

**Intents:**

* Find out why an Automated Personalization activity takes too long to build models and how to speed it up.
* Find out why an Automated Personalization activity did not generate lift and how to check the experiences with a non-personalized A/B test.
* Fix an Automated Personalization activity URL that shows offer content on incorrect pages.
* Understand why a metric that depends on a conversion metric never converts.
* Fix Experience URLs that are not working as expected.

**Terminology:**

* Canonical name: Automated Personalization
* Acronym: AP (Automated Personalization)

**FAQ:**

* Why is my Automated Personalization activity taking too long to build models? Several activity setup choices affect the time that models need to build, including the number of experiences in the activity, the traffic to your site, and your selected success metric.
* Do I lose activity data if I change the success metric from RPV to conversion in an Automated Personalization activity? No, you do not lose activity data if you change the success metric from RPV to conversion.
* Why does a metric that depends on a conversion metric never convert in an Automated Personalization activity? This behavior is expected: once a conversion metric (whether an optimization goal or a post goal) is converted, the visitor is released from the experience, and the activity is restarted.
* What should I do first when my Automated Personalization activity did not generate lift? First make sure that the content and locations that make up the activity experiences truly make a difference to the overall response rates, by using a simple, non-personalized A/B test.
* How do I fix Experience URLs that are not working as expected? If you changed any content, regenerate the Experience URL links and share the new links with your teammates.

**Troubleshooting:**

* My Automated Personalization activity is taking too long to build models
  * Cause: several activity setup choices affect the time that models need to build, including the number of experiences in your Automated Personalization activity, the traffic to your site, and your selected success metric.
  * Solution: review your activity setup and check whether you can make changes that improve the speed at which models build. If your success metric is set to RPV, consider changing to conversion: conversion activities tend to require less traffic to build models. A success metric far down the sales funnel from your activity experiences means a lower activity conversion rate, which increases the traffic requirements for models to build, as a minimum number of conversions is required. Excluding some offers or experiences from your activity decreases the number of experiences and speeds up the time to build models. A higher-traffic page can make the activity more successful: the more traffic and conversions in your activity locations, the quicker models build.
* My Automated Personalization activity did not generate lift
  * Cause: several factors are required for an Automated Personalization activity to generate lift: the offers must be different enough to influence visitors, the offers must be located somewhere that makes a difference to the optimization goal, there must be enough traffic and statistical "power" in the test to detect the lift, and the personalization algorithm must work well. Typically, the issue stems from the offers or locations not having a large enough impact on the optimization goal to be detected with statistical significance.
  * Solution: the best course of action is to first make sure that the content and locations that make up the activity experiences truly make a difference to the overall response rates, by using a simple, non-personalized A/B test. Compute the sample sizes ahead of time to ensure that there is enough power to see a reasonable lift, then run the A/B test for a fixed duration without stopping it or making any changes. If the A/B test results show statistically significant lift on one or more of the experiences, a personalized activity is likely to be successful. Personalization can work even if there are no differences in the overall response rates of the experiences.
* My Automated Personalization activity URL is showing offer content on incorrect pages
  * Cause: in Automated Personalization, the URL and template testing rules are added to the Target request entry constraint (for example, target-global-mbox), where they are evaluated only once. After a visitor qualifies for an activity, the Target request-level targeting rules are not reevaluated, whereas the targeting audience is added to the location targeting rules.
  * Solution: add the necessary template rules as the input audience of the activity. Audience evaluation happens upon each request (call).
* Any metric dependent on a conversion metric never converts
  * Cause: this behavior is expected. In an Automated Personalization activity, once a conversion metric (whether an optimization goal or a post goal) is converted, the visitor is released from the experience, and the activity is restarted. For example, an activity has a conversion metric (C1) and an additional metric (A1) that depends on C1. When a visitor enters the activity for the first time, and has converted neither C1 nor A1, A1 is not converted due to the success metric dependency. If the visitor converts C1 and then converts A1, A1 is still not converted, as the visitor is released when C1 is converted.
* My Experience URLs are not working as expected
  * Solution: if you are not able to see the preview in the new tab (due to the browser cache), try refreshing two or three times. You can also copy the link and open it in a new browser or a new session. If you changed any content, regenerate the Experience URL links and share the new links with your teammates.

**Personas:**

* **marketer:** Can troubleshoot Automated Personalization activities. Can review the activity setup to speed up model building, for example by checking whether the RPV success metric can change to conversion, excluding offers or experiences, or choosing a higher-traffic page. Can check lift with a simple, non-personalized A/B test, computing sample sizes ahead of time and running it for a fixed duration without stopping it or making changes. Can add the necessary template rules as the input audience of the activity when the activity URL shows offer content on incorrect pages. Can regenerate the Experience URL links and share the new links if content changed. The page states that a metric dependent on a conversion metric never converts, which is expected. Where: "Troubleshooting".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Review your activity setup and check whether you can make changes that improve the speed at which models build.

+++

<!-- ai-section-version: 1 | source-hash: c18e566f -->
