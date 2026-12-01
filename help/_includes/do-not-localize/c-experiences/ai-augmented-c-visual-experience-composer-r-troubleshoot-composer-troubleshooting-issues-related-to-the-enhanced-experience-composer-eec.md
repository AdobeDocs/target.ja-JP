---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page explains how to resolve the display problems that affect only the Adobe Target Enhanced Experience Composer (EEC), such as pages that do not load because the IP addresses of the EEC proxy are blocked.

**Intents:**

* Resolve an EEC that does not load an internal QA URL that is not accessible on a public IP address.
* Find the IP addresses of the Adobe server used for the EEC proxy for the US (va7), EMEA (nld2) and APAC (aus) regions.
* Find the legacy IP addresses to allowlist.
* Resolve the error message that the website domain (ISP) is blocking the Enhanced Experience Composer.
* Resolve an EEC that does not load on secure pages of a site that uses TLS 1.0.
* Resolve timeouts or "access denied" errors when sites are loaded with the proxy enabled.

**Glossary:**

* **Enhanced Experience Composer (EEC)** *(product-specific)*: the Adobe Target composer that the issues on this page affect.
* **EEC proxy**: the Adobe server whose IP addresses are allowlisted to resolve the EEC display issues.
* **Legacy IP addresses**: a separate list of IP addresses, given after the US (va7), EMEA (nld2) and APAC (aus) lists.

**Terminology:**

* Canonical name: Enhanced Experience Composer
* Acronym: EEC (Enhanced Experience Composer)
* Acronym: TLS (Transport Layer Security)

**FAQ:**

* **Why does the EEC not load an internal QA URL?** The EEC does not load an internal QA URL that is not accessible on a public IP address. Allowlisting the IP addresses of the Adobe server used for the EEC proxy resolves this issue.
* **Do visitors to the site need the EEC proxy IP addresses allowlisted?** No. These IP addresses are required only for activity editing, and visitors to the site do not need them allowlisted.
* **Who allowlists the IP addresses?** Ask the IT team to allowlist them.
* **What should I do when timeouts or "access denied" errors display with the proxy enabled?** Make sure that the proxy IP addresses are not blocked in the environment.

**Troubleshooting:**

* **The EEC displays an error message that the website domain is blocking it:** the error message is `Error: Your website domain (ISP) is blocking the Enhanced Experience Composer. You can allowlist the Enhanced Experience Composer's IP addresses or turn off Enhanced Experience Composer in Configure > Page Delivery menu.` It has two possible causes. Cause 1: the website domain (ISP) blocks the EEC; allowlist the IP addresses listed in "Allowlist the IP addresses of the EEC proxy". Cause 2: the IP addresses are allowlisted, but the website does not support TLS 1.2; see the next entry.
* **The EEC does not load on secure pages of a site that uses TLS 1.0:** the error message of the previous entry can display when the IP addresses are allowlisted but the website does not support TLS 1.2. Target currently uses version 1.2 as the default configuration. Before Target 18.4.1 (April 25, 2018), the default configuration supported TLS 1.0. If the website shows TLS 1.0, see the TLS (Transport Layer Security) Encryption Changes page for the TLS support policy of Target. To remedy the situation for now (valid until September 12, 2018), reach out to Customer Care for configuration with the TLS version and the domain.
* **Timeouts or "access denied" errors display when sites are loaded with the proxy enabled:** make sure that the proxy IP addresses are not blocked in the environment. The addresses are listed in "Allowlist the IP addresses of the EEC proxy".

**Best practices:**

* The legacy IP addresses should continue to be allowlisted until further notice.

**Personas:**

* **admin:** Can ask the IT team to allowlist the IP addresses of the Adobe server used for the EEC proxy, listed for the US (va7), EMEA (nld2) and APAC (aus) regions, so that the EEC loads an internal QA URL that is not accessible on a public IP address. The page states that these IP addresses are required only for activity editing, and visitors to the site do not need them allowlisted. Where: "Allowlist the IP addresses of the EEC proxy".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Ask the IT team to allowlist the IP addresses of the Adobe server used for the EEC proxy.

+++

<!-- ai-section-version: 1 | source-hash: 7e23979a -->
