---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains how to display and interpret the Activity Level and Offer Level summary reports of an Automated Personalization activity in Adobe Target, and how the data of the two reports differs.

**Intents:**

* Display the reports of an Automated Personalization activity from its Reports tab.
* Interpret the Activity Level report, which compares the aggregate performance of an Automated Personalization algorithm with randomly served content (control).
* Interpret the Offer Level report and its algorithm model icons.
* Open the Automated Segments and Important Attributes reports from the Automated Personalization reports.
* Explain why the visits in the Activity Level report and the impressions in the Offer Level report differ.

**Glossary:**

* **Automated Personalization** *(product-specific)*: Type of activity in Adobe Target for which specialized summary reports compare the performance of the personalization algorithm with randomly served content, at the level of the activity and at the level of each offer.
* **Activity Level report** *(product-specific)*: Report that compares the aggregate performance of an Automated Personalization algorithm with that of randomly served content (control). It records visits to the control experience (or experiences) versus the "targeted" traffic.
* **Offer Level report** *(product-specific)*: Report that compares the performance of each algorithm-applied offer with the same randomly served offer (Control). It records the number of impressions of each offer.
* **Personalization Insights reports** *(product-specific)*: The two reports opened by the Automated Segments and Important Attributes icons.
* **Automated Segments report** *(product-specific)*: Shows how automated segments defined by the Target personalization models responded to the offers and experiences in the activity.
* **Important Attributes report** *(product-specific)*: Shows the top attributes that influenced the model and their relative importance.
* **Targeted traffic:** Includes a mix of exploration traffic and personalized traffic.
* **Reporting groups** *(product-specific)*: Groups in which offers can be shown. They can be collapsed and expanded. Select Control or Targeted in the table to view the information rolled up by reporting group, rather than by offer.
* **Default Content offer group:** Records the impressions of default content that occur in locations where default content was an available option.
* **Ungrouped offer group:** Records the impressions of offers that were not assigned to a reporting group.
* **Algorithm model icons:** A clock means the algorithm model is still building. A check mark means the base algorithm has been established.

**Guardrails:**

* In the Offer Level report, each algorithm-applied offer is compared with the same randomly served offer (Control). For this reason, do not compare offers against each other in this view.

**Prerequisites and permissions:**

* Automated Personalization is available as part of the Target Premium solution. It is not included with Target Standard without a Target Premium license.

**Terminology:**

* Canonical names: Automated Personalization Summary reports, Activity Level, Offer Level, Automated Segments, Important Attributes, Personalization Insights.
* Traffic labels: Control, Targeted.

**FAQ:**

* **Where do I find the Automated Personalization summary reports?** They are available from the Reports tab of the activity. Select the Automated Personalization activity from the Activities menu, then access the Reports menu.
* **What can I download from the reports?** Optionally, you can select the Download icon to download the summary view (for example, the comparison of Control and Targeted traffic), broken down by all available success metrics.
* **Do the standard rules of results interpretation apply to the Activity Level report?** Yes. The standard rules of results interpretation for A/B testing still apply, including lift, confidence, trending, duration, and so on.
* **Can I compare offers against each other in the Offer Level report?** No. Each algorithm-applied offer is compared with the same randomly served offer (Control), so do not compare offers against each other in this view.
* **Why do the data of the Activity Level and Offer Level reports differ?** Each report counts a different element: the Activity Level report records visits, and the Offer Level report records impressions of each offer.

**Troubleshooting:**

* The number of impressions recorded in the Offer Level report might not be an exact integer multiple of the number of visits recorded in the Activity Level report. The page gives two causes: minor discrepancies that occur in the capture of reporting data traffic over the internet (the typical discrepancy rate is below 5%), and a change in the number of locations available in the activity after the activity was activated.

**Related pages:**

* For more information about interpreting results: Statistical calculations in A/Bn tests (c-reports/statistical-methodology/statistical-calculations.md)
* For offers shown within reporting groups: reporting groups (c-activities/t-automated-personalization/offer-reporting-groups-in-automated-personalization.md)
* For the Automated Segments report: Automated Segments report (c-reports/c-personalization-insights-reports/automated-segments-report.md)
* For the Important Attributes report: Important Attributes report (c-reports/c-personalization-insights-reports/important-attributes-report.md)
* For a Target Premium license: Target Premium license (c-intro/intro.md)

**Personas:**

* **marketer:** Can display the Activity Level and Offer Level reports from the Reports tab of an Automated Personalization activity. Can compare the algorithm with randomly served content (control), and select Control or Targeted to view the Offer Level information rolled up by reporting group. Can download the summary view, broken down by all available success metrics. Can open the Automated Segments and Important Attributes reports. Where: "Display the reports".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select the Automated Personalization activity from the Activities menu, then access the Reports menu.
* **Success check:** After you select the experience algorithm (Random Forest or control) to view the Offer Level report, icons show the state of the algorithm model. A clock means the model is still building. A check mark means the base algorithm has been established.
* **Next:** For the Automated Segments report: Automated Segments report (c-reports/c-personalization-insights-reports/automated-segments-report.md); For the Important Attributes report: Important Attributes report (c-reports/c-personalization-insights-reports/important-attributes-report.md)

+++

<!-- ai-section-version: 1 | source-hash: 4719781c -->
