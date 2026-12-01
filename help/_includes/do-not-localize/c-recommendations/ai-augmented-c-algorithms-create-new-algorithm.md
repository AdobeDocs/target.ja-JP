---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to create criteria in Adobe Target Recommendations, which control the content of Recommendations activities, and how to configure each section of a criteria.

**Intents:**

* Reach the Create New Criteria screen from the Criteria library, while creating a Recommendations activity in the Visual Experience Composer (VEC), or while editing a Recommendations activity.
* Identify a criteria and categorize it by industry vertical and page type for reuse in other activities.
* Select an algorithm type and algorithm, and configure it.
* Decide what happens when the criteria returns fewer recommendations than the design calls for (Partial Design Rendering and Show Backup Content).
* Choose the Behavioral Data Source and the Lookback Window.
* Narrow or nudge the recommended items with Content Similarity rules, inclusion rules and attribute weighting.

**Glossary:**

* **Criteria** *(product-specific)*: control the content of Recommendations activities. Criteria use the actions of the visitor to determine which content or products to display.
* **Industry Vertical**: selected based on the goals of the recommendations activity: Retail/Ecommerce (conversion resulting in purchase), Lead Generation/B2B/Financial Services (conversion with no purchase), Media/Publishing (engagement). Other criteria options change based on the selected industry vertical.
* **Page Type**: together with the industry vertical, helps categorize saved criteria. Multiple page types can be selected.
* **Algorithm Type**: Cart-Based (recommendations based on the contents of the cart of the user), Popularity-Based (overall popularity of an item across the site, or popularity of items within the favorite or most-viewed category, brand, genre, and so forth of the user), Item-Based (items similar to an item that the user is currently viewing or has recently viewed), User-Based (behavior of the user), Custom Criteria (an uploaded custom file).
* **Profile Attribute** *(product-specific)*: for Most Viewed by Profile Attribute or Top Sellers by Profile Attribute, the attribute that groups the interaction data. It comes from a profile script that captures a visitor characteristic, such as region or country; the script name must carry the `recsAttribute` prefix, so it is stored as `user.recsAttribute<Name>`, for example `user.recsAttributeRegion`.
* **Backup Content**: rules that determine what happens if the number of recommended items does not fill the recommendations design.
* **Partial Design Rendering**: option that fills as many slots as possible, while the design template might include blank space for the remaining slots.
* **Show Backup Content**: option that enables backup recommendations, which fill any remaining empty slots in the design with a random selection of most-viewed products from across the site.
* **Behavioral Data Source**: the behavioral data that the criteria uses: Adobe Target or Analytics.
* **Lookback Window**: the time range of available historical user behavior data to use when determining which recommendations to show.
* **Content Similarity**: rules that make recommendations based on item or media attributes, by comparing item attribute keywords and counting how many keywords different items have in common.
* **Inclusion rules**: rules that narrow the items that display in the recommendations. Inclusion rules are optional.
* **Attribute Weighting**: rules that "nudge" the algorithm based on important information or metadata about the content catalog, so that certain items are more likely to be shown.

**Guardrails:**

* Attribute Weighting: the weight options range from 0 to 100 in increments of 25.

**Applicability:**

* Lookback Window: applies to all algorithms except Items with Similar Attributes and Custom Algorithms.
* Behavioral Data Source section: displays only if the implementation uses Analytics for Target (A4T).
* Lookback Window options, with the update frequency displayed on hover and the supported algorithms:
    * Six hours (algorithm runs every 3-6 hours): Popularity-Based algorithms when the selected Behavioral Data Source is Adobe Target.
    * One day (algorithm runs every 12-24 hours): Popularity-Based algorithms.
    * Two days (algorithm runs every 12-24 hours): Popularity-Based, Item-Based, User-Based and Cart-Based algorithms.
    * One week, Two weeks, One month (30 days), Two months (61 days) (algorithm runs every 24-48 hours): Popularity-Based, Item-Based, User-Based and Cart-Based algorithms.
* Content Similarity rules: can be set when Items/Media with Similar Attributes is selected.

**Terminology:**

* Canonical name: criteria.
* Acronym: VEC (Visual Experience Composer)
* Acronym: A4T (Analytics for Target)
* Do not confuse: "Criteria Name" is the internal name used to describe the criteria, while "Display Title" is the public-facing title that appears on the page for any recommendations that use this criteria.

**FAQ:**

* Where is a criteria created? On the Recommendations > Criteria library screen, with Create Criteria > Create Criteria (criteria created there are automatically made available for all Recommendations activities); in the Select Criteria screen when creating a Recommendations activity using the Visual Experience Composer (VEC); or in the Select Criteria screen when editing a Recommendations activity, after selecting Change Criteria in a Recommendations Location box.
* What happens if the criteria returns fewer recommendations than the design calls for? With Partial Design Rendering and Backup Content both disabled, the recommendations design is replaced by default content and no recommendations are displayed. With Partial Design Rendering enabled and Backup Content disabled, the design is rendered but might include blank space. With both enabled, backup recommendations fill the available design slots, fully rendering the design. With Partial Design Rendering disabled and Backup Content enabled, backup recommendations also fill the available design slots.
* What happens if inclusion rules restrict the backup recommendations? If applying inclusion rules to backup recommendations restricts the number of qualifying backup recommendations to the point that the design cannot be filled, the design is partially rendered when Partial Design Rendering is enabled, and replaced by default content when it is disabled. If the criteria does not return any recommendations and inclusion rules restrict backup recommendations to zero, the design is replaced with default content when both options are enabled.
* How are inclusion rules combined? Multiple items in a list are evaluated with OR, and multiple rules are combined with an AND. By default, inclusion rules are applied to backup recommendations.
* What does the inclusion rule Allow recently purchased items to be recommended do? It is based on the `productPurchasedId`; the default behavior is to not recommend previously purchased items.
* How can a criteria be prevented from being used in other activities? When a new Recommendations activity is created or an existing one is edited, the Save criteria for later check box is selected by default; clear the check box before saving.

**Examples:**

* Criteria Name: a criteria can be named "Highest margin products" without that title displaying publicly (the Display Title is set separately).
* Display Title: "People who viewed this viewed that" or "Similar products" can be displayed when the criteria is used to show recommendations.
* Backup Content: with a 4 x 1 design and a criteria that causes only two items to be recommended, Partial Design Rendering enabled fills the first two slots and the remaining two slots stay empty; with Show Backup Content enabled, the remaining two slots are filled based on the backup recommendations.
* Inclusion rules: display only women's shoes that have an inventory of more than 50 and a price between $25 and $45; or display job openings only to visitors who visit the site from certain cities and who have the required college degrees.
* Content Similarity: for items such as books, the importance of attributes like genre, author and series can be boosted to recommend similar books; attributes such as message or description can introduce "noise" into the comparison, and rules can be created to ignore them.
* Attribute Weighting: a higher weighting can be applied to on-sale items so they appear more often in the recommendation; non-sale items are not completely excluded, but they appear less often. A complete rule might be "Category contains substring shoes."

**Best practices:**

* Lookback Window: for a site with a lot of traffic where behaviors change frequently, choose a shorter data window, which makes Recommendations more responsive to changes in the market and in the business. If the site does not have a lot of data, or visitor behavior does not change frequently, select a longer window. For many sites, a shorter window results in higher-quality recommendations.
* Inclusion rules: use them cautiously. They are useful if, for example, the organization has rules that demand that one brand is not recommended while another brand is being shown, but restricting items that the activity criteria would normally show could lose a percentage of lift.
* Allow recently purchased items to be recommended: in most cases, items that a customer has recently purchased should not be promoted; enable this option for items that people purchase repeatedly, such as shampoo or other personal items.
* Description: it should help identify the criteria and might include information about its purpose.

**Related pages:**

* More information on creating a Recommendations activity with the Visual Experience Composer: Create a Recommendations activity (c-recommendations/t-create-recs-activity/create-recs-activity.md)
* Choosing a Recommendation Key: Base the recommendation on a recommendation key (c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md)
* Backup Content, when the number of recommended items does not fill the design: recommendations design (c-recommendations/c-design-overview/design-overview.md)
* More information on backup recommendations: Use a backup recommendation (c-recommendations/c-algorithms/backup-recs.md)
* Behavioral Data Source section, displayed only if the implementation uses Analytics for Target: Analytics for Target (c-integrating-target-with-mac/a4t/a4t.md)
* More information when Analytics is the data source: Use Adobe Analytics with Target Recommendations (c-recommendations/c-algorithms/use-adobe-analytics-with-recommendations.md)
* More information on inclusion rules: Use dynamic and static inclusion rules (c-recommendations/c-algorithms/use-dynamic-and-static-inclusion-rules.md)

**Personas:**

* **marketer:** Can create a criteria on the Recommendations > Criteria library screen with Create Criteria > Create Criteria, or in the Select Criteria screen when creating a Recommendations activity using the Visual Experience Composer (VEC). Can choose what happens when the criteria returns fewer recommendations than the design calls for with Partial Design Rendering and Backup Content. The page states that multiple items in an inclusion rule list are evaluated with OR and multiple rules are combined with an AND. Where: "FAQ".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** On the Recommendations > Criteria library screen, select Create Criteria > Create Criteria.
* **Previous:** Reaching the Select Criteria screen while creating a Recommendations activity with the VEC: Create a Recommendations activity (c-recommendations/t-create-recs-activity/create-recs-activity.md)
* **Next:** Choosing a Recommendation Key for the algorithm: Base the recommendation on a recommendation key (c-recommendations/c-algorithms/base-the-recommendation-on-a-recommendation-key.md); Learning more about backup recommendations: Use a backup recommendation (c-recommendations/c-algorithms/backup-recs.md)

+++

<!-- ai-section-version: 1 | source-hash: 24cdac5f -->
