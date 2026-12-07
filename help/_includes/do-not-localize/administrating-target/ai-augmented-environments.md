---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Environments in Target bundle hosts for easier management and separated reporting, and the page explains how to add, rename and delete environments, set the default environment for reporting, and filter Recommendations collections and exclusions by environment (host group).

**Intents:**

* Add an environment with a descriptive name and an active mode.
* Rename or delete an environment that is no longer needed.
* Set the default environment for all activity reports.
* Understand how new or unknown domains are handled in the Production environment.
* Preview Recommendations collections and exclusions for a selected environment (host group).

**Glossary:**

* **Environment** *(product-specific)*: a bundle of hosts, used for ease of management and separated reporting.
* **Preset environments** *(product-specific)*: Production, Staging and Development.
* **Default environment** *(product-specific)*: the environment pre-named Production. Target assumes that this is where the final, approved activities and tests are served.
* **Active Activities** and **Active and Inactive Activities** *(product-specific)*: the two active modes that can be specified for an environment. With Active and Inactive Activities, the hosts from the environment also display inactive activities.
* **Default environment for reporting** *(product-specific)*: the one environment selected as the default for all activity reports, set with the Star icon.
* **Host group** *(product-specific)*: the term used on the page for an environment in the context of Recommendations. Delivered recommendations depend on the host group or environment ID specified in the request.
* **Environment filter** *(product-specific)*: the filter used to preview the results in Catalog Search, Collections and Exclusions for a selected host group.

**Guardrails:**

* The default environment, pre-named Production, cannot be deleted, even if it is renamed.
* The settings of the Production environment cannot be changed.
* When a Target request is received from a new website or domain, the domain always appears in the Production environment.
* When Production is the default environment for reporting, all unknown hosts are automatically added there, and the report data from those hosts is included in the default report view.
* Recommendations users must rebuild their behavior database and product database if hosts switch host groups.
* When a default environment is specified in an Adobe Experience Platform datastream, this setting overrides the setting in Target.
* By default, newly added items are available in all host groups unless an environment ID is specified when creating or updating the item.

**Terminology:**

* Canonical name: Environment — variants: host group (used for Recommendations).
* Canonical name: Adobe Experience Platform — Acronym: AEP — short form: Platform.
* Do not confuse: "Active Activities" ≠ "Active and Inactive Activities" (the two active modes).

**FAQ:**

* **Can the Production environment be deleted?** No. The default environment, pre-named Production, cannot be deleted, even if it is renamed.
* **What happens when a request comes from a new website or domain?** The domain always appears in the Production environment.
* **Which setting wins when a default environment is specified in an Adobe Experience Platform datastream?** The datastream setting overrides the setting in Target.
* **Where is the Environment filter available?** In Catalog Search, and in the Create and Update dialog boxes for Collections and Exclusions.

**Troubleshooting:**

* Products are not visible in Recommendations: make sure that the correct host group is used. When a recommendation is set up to use a staging environment and the host group is set to Staging, the collections might need to be re-created in the staging environment for the products to show. To see which products are available in each environment, use Catalog Search with each environment.

**Examples:**

* Recommendations: an environment can be used to separate the available items in the catalog for different uses, for example the Development and Production environments, different brands, or different geographies.

**Personas:**

* **admin:** Can add an environment with a descriptive name and an active mode (Active Activities or Active and Inactive Activities), rename or delete environments, and set the default environment for activity reports with the Star icon. The page states that the default environment, pre-named Production, cannot be deleted, even if it is renamed. Where: "Manage environments".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Administration > Environments, then select Add Environment from the Environments list.
* **Success check:** When Active and Inactive Activities is specified for an environment, the hosts from this environment also display inactive activities.

+++

<!-- ai-section-version: 1 | source-hash: ca856b0b -->
