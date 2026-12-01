---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Adobe Target environments bundle hosts so that you can organize your sites and pre-production environments for easy management and separated reporting.

**Intents:**

* Add an environment and choose its active mode.
* Set the default environment for reporting.
* Change the name of an environment.
* Delete an environment.
* Preview the contents of Recommendations collections and exclusions for a selected environment (host group) (Premium section of the page).

**Glossary:**

* **Environment** *(product-specific)*: A bundle of hosts, used for ease of management.
* **Production** *(product-specific)*: The default environment, pre-named Production. Target assumes that this is where you serve final, approved activities and tests. New domains from which a Target request is received always appear in this environment.
* **Active Activities** *(product-specific)*: An active mode that can be specified for an environment.
* **Active and Inactive Activities** *(product-specific)*: An active mode that can be specified for an environment. Hosts from this environment also display inactive activities.
* **Default environment for reporting** *(product-specific)*: The environment that you select as the default for all activity reports.
* **Environment filter** *(product-specific)*: In Recommendations (Premium section of the page), the filter used to preview results for a selected environment (host group) in Catalog Search, Collections, and Exclusions. By default, preview results are based on the default host group.

**Guardrails:**

* The Production environment cannot be deleted, even if you rename it. You can rename it.
* The Production environment cannot have its settings changed.
* Recommendations users must rebuild their behavior database and product database if hosts switch host groups.

**Terminology:**

* Canonical name: Environments
* Synonyms (in the Recommendations section): "environment" = "host group"

**FAQ:**

* **Which environments are preset?** The preset environments include Production, Staging, and Development. You can add new environments and rename your environments, if desired.
* **Where do I manage environments?** Click Administration > Environments.
* **What happens when a Target request is received from a new website or domain?** The new domain always appears in the Production environment. Because the Production environment cannot have its settings changed, unknown or new sites are guaranteed to see only content that is active and ready.
* **Why create a "clean" environment for reporting?** If you use Production as your default, all unknown hosts automatically are added here and report data from there is included in the default report view. Creating a "clean" environment ensures only your core sites/domains are included.
* **What happens if I specify a default environment in an Adobe Experience Platform datastream?** This setting overrides the setting in Target.
* **What must I do after changing the selected environment in the Recommendations Environment filter (Premium section of the page)?** You must click Search to update the returned results.

**Troubleshooting:**

* **If you do not see your products** (Recommendations, Premium section of the page): Make sure that you are using the correct host group. For example, if you set up your recommendation to use a staging environment and you set your host group to Staging, you might need to re-create your collections in the staging environment for the products to show. To see which products are available in each environment, use Catalog Search with each environment.

**Examples:**

* Hosts grouping: you might have dozens of hosts grouped in two or three environments.
* Recommendations (Premium section of the page): an environment can be used to separate the available items in your catalog for different uses. For example, you can use host groups for Development and Production environments, different brands, or different geographies.

**Personas:**

* **admin:** Can add an environment and choose its active mode, set the default environment for reporting, change the name of an environment, and delete an environment. Can also preview the contents of Recommendations collections and exclusions for a selected environment (host group). Where: "Intents".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Administration > Environments, select Add Environment, specify a descriptive name and an active mode, then select Save.

+++

<!-- ai-section-version: 1 | source-hash: 5f0e86ab -->
