---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Automated Personalization provides the Activity Level, Offer Level, Automated Segments and Important Attributes reports for Automated Personalization activities in Adobe Target.

**Intents:**

* Open the reports of an Automated Personalization activity.
* Download the summary view of an Automated Personalization activity, broken down by all available success metrics.
* Compare the aggregate performance of an Automated Personalization algorithm to randomly served content (control) with the Activity Level report.
* View the performance of each algorithm-applied offer compared to the same randomly served offer (Control) in the Offer Level report for the Random Forest experience.
* Understand why the data differs between the Activity Level and Offer Level reports.

**Glossary:**

* **Activity Level report:** compares the aggregate performance of using an Automated Personalization algorithm to randomly served content (control). *(product-specific)*
* **Offer Level report:** for the Random Forest experience, compares the performance of each algorithm-applied offer to the same randomly served offer (Control). *(product-specific)*
* **Automated Segments report:** shows how different automated segments defined by Target's personalization models responded to the offers/experiences in the activity. *(product-specific)*
* **Important Attributes report:** shows the top attributes that influenced the model and their relative importance. *(product-specific)*
* **Targeted traffic:** traffic that includes a mix of exploration traffic and personalized traffic. *(product-specific)*
* **Default Content:** the offer group in which impressions of default content are recorded, in locations where default content was an available option. *(product-specific)*
* **Ungrouped:** the offer group in which impressions of offers that were unassigned to a reporting group are recorded. *(product-specific)*
* **Clock icon:** indicates that the algorithm model is still building. *(product-specific)*
* **Check mark icon:** indicates that the base algorithm has been established. *(product-specific)*

**Guardrails:**

* In the Offer Level report for the Random Forest experience, offers should not be compared against each other in this view.

**Prerequisites and permissions:**

* Automated Personalization is available as part of the Target Premium solution. It is not included with Target Standard without a Target Premium license.

**Terminology:**

* Canonical name: Automated Personalization

**FAQ:**

* **Why are there differences in data between the Activity Level and Offer Level reports?** The Activity Level report captures the number of visits to the control experience(s) versus "targeted" traffic, which includes a mix of exploration traffic and personalized traffic. The Offer Level report captures the number of impressions for each offer.
* **Why is the number of impressions in the Offer Level report sometimes not an exact integer multiple of the number of visits in the Activity Level report?** Minor discrepancies occur in the capture of reporting data traffic over the internet (typical discrepancy rate is below 5%). The number of impressions will not be an exact multiple when the number of locations available in the activity changed after the activity was activated.
* **Where are impressions of default content recorded in the Offer Level report?** In the "Default Content" offer group, for locations where default content was an available option.
* **Where are impressions of offers unassigned to a reporting group recorded?** In the "Ungrouped" offer group.

**Related pages:**

* Requirement for Automated Personalization (Target Premium license): Target Premium license (c-intro/intro.md)
* Interpreting the results of the Activity Level report (lift, confidence, trending, duration): Statistical calculations in A/Bn tests (c-reports/statistical-methodology/statistical-calculations.md)
* Viewing offers within reporting groups in the Offer Level report: reporting groups (c-activities/t-automated-personalization/offer-reporting-groups-in-automated-personalization.md)
* More information about the Automated Segments report: Automated Segments report (c-reports/c-personalization-insights-reports/automated-segments-report.md)
* More information about the Important Attributes report: Important Attributes report (c-reports/c-personalization-insights-reports/important-attributes-report.md)

**Personas:**

* **marketer:** Can select the experience algorithm (Random Forest or control) to view the Offer Level report, which compares the performance of each algorithm-applied offer to the same randomly served offer (Control). Can select Control or Targeted in the table to view rolled-up information by reporting groups rather than by offers. The page states that offers should not be compared against each other in this view. Where: "Offer Level report".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Activities, select the Automated Personalization activity from the list, then select the Reports tab.
* **Previous:** Automated Personalization is not included with Target Standard without a Target Premium license: Target Premium license (c-intro/intro.md)
* **Next:** For more information about the Automated Segments report: Automated Segments report (c-reports/c-personalization-insights-reports/automated-segments-report.md); For more information about the Important Attributes report: Important Attributes report (c-reports/c-personalization-insights-reports/important-attributes-report.md)

+++

<!-- ai-section-version: 1 | source-hash: bafaba10 -->
