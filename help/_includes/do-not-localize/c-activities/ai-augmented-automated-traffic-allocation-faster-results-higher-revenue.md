---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** An Auto-Allocate activity can deliver faster results and higher revenue than a manual A/B test because Target serves more visitors the experience or experiences that are winning more, and a manual test remains the better choice in some cases.

**Intents:**

* Understand why an Auto-Allocate activity can deliver faster results and higher revenue than a manual A/B test.
* Understand how Auto-Allocate works, using the multi-armed bandit principle.
* Decide when to stick with manual traffic allocation.

**Glossary:**

* **Auto-Allocate** *(product-specific)*: an activity type in Target that uses the principle of the multi-armed bandit to serve more visitors the experience or experiences that are winning more.
* **Multi-armed bandit**: the principle that Auto-Allocate uses. In the page's analogy, a one-armed bandit is a colloquial term for a slot machine, the test variations are the slot machines whose handles are pulled equally at first, and a gambler naturally starts pulling the handles of the machines that win more often.

**Terminology:**

* Canonical name: Auto-Allocate
* Variants: auto-allocation of traffic
* Do not confuse: "Auto-Allocate" ≠ "manual traffic allocation" (a manual A/B test, where the traffic distribution remains fixed)

**FAQ:**

* **How does Auto-Allocate work?** Auto-Allocate uses the principle of the multi-armed bandit: as a winning experience emerges, Target diverts more of the traffic to that winner early in the test.
* **How does Auto-Allocate provide faster results?** More visitors see the variations that perform best, and as a single variation pulls ahead, even more visitors are diverted to that winning experience while the test is still running.
* **How can Auto-Allocate provide higher revenue?** Auto-Allocate finds the winner faster than a manual A/B split and allows you to exploit that winner immediately, and it directs more traffic to the experience with the highest conversion rate, so it can increase your revenue while the activity runs and learns.
* **In what cases should I stick with manual traffic allocation?** A manual A/B test is the most applicable option when you must rank-order how every experience performed relative to the others, because Auto-Allocate does not guarantee differentiation among the lower-performing experiences.
* **Why might I lose conversions with a manual A/B activity?** You cannot deliver the winning experience to your entire audience until the activity completes, because your traffic distribution remains fixed even after you recognize that some experiences are outperforming others.

**Examples:**

* Two-week A/B activity: with Auto-Allocate, as a winning experience emerges, Target diverts more of the traffic to that winner early in the test.
* Higher revenue example: Auto-Allocate gained more revenue during the test by pushing more traffic (40%) to Experience D, which had the highest conversion rate.

**Best practices:**

* Auto-Allocate is your best option if you want to serve the winning experience more often and earlier in the activity, while also removing or reducing the set-up and calculation cost of picking sample sizes, confidence levels, and other statistical concepts.
* Auto-Allocate is especially helpful if the A/B activity runs during a core business moment, such as a holiday, a product launch, or a world news event.
* Use manual traffic allocation for complete control of how much of your visitor traffic sees each test variant and for customization of the statistical thresholds that are relevant for your business.

**Related pages:**

* To launch your first Auto-Allocate activity: Create an Auto-Allocate activity (c-activities/automated-traffic-allocation/create-auto-allocate-activity.md)
* To launch your first Auto-Allocate activity: Auto-Allocate overview (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)

**Personas:**

* **marketer:** Can compare an Auto-Allocate activity with a manual A/B test. Auto-Allocate uses the principle of the multi-armed bandit, and Target diverts more of the traffic to a winning experience early in the test. More visitors see the variations that perform best, and Auto-Allocate directs more traffic to the experience with the highest conversion rate, so it can increase revenue while the activity runs and learns. Can choose a manual A/B test when you must rank-order how every experience performed relative to the others. The page states that Auto-Allocate does not guarantee differentiation among the lower-performing experiences. Where: "FAQ".

**Onboarding:**

* **Level:** Beginner
* **First minimal step:** See Create an Auto-Allocate activity to launch your first Auto-Allocate activity.
* **Next:** To launch your first Auto-Allocate activity: Create an Auto-Allocate activity (c-activities/automated-traffic-allocation/create-auto-allocate-activity.md); To launch your first Auto-Allocate activity: Auto-Allocate overview (c-activities/automated-traffic-allocation/automated-traffic-allocation.md)

+++

<!-- ai-section-version: 1 | source-hash: 955648cb -->
