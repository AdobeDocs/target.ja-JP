---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Hosts are the domains from which Adobe Target requests are made, and this page explains how to recognize, organize and delete hosts, and how to use an allowlist or denylist to limit which hosts work with Target.

**Intents:**

* Understand what a host is and why host management is used.
* Find out which conditions make Target recognize a host and add it to the Hosts list.
* Move a host to another environment, and sort or search the Hosts list.
* Create an allowlist of hosts authorized to send Target requests, or a denylist of hosts that cannot.
* Delete a host from the Hosts list.
* Troubleshoot a host that is missing, an unknown domain in the list, or the unauthorized mbox host response.

**Glossary:**

* **Host:** any domain from which a Target request is made. On a website, it is usually the `location.hostname` property of the URL making the Target request.
* **Allowlist** *(product-specific)*: a list of hosts (domains) authorized to send Target requests to Target. All other hosts generating requests get a commented-out authorization error response.
* **Denylist** *(product-specific)*: a list of hosts (domains) that cannot send Target requests to Target, created by adding the hosts in the Host Does Not Contain box.
* **Production environment:** the environment in which a newly recognized host is placed by default. It is the safest environment because it does not allow inactive activities to be viewed from these hosts.

**Guardrails:**

* The Production environment cannot be deleted, even if you rename it.
* The allowlist takes precedence over environments.

**Prerequisites and permissions:**

* To recognize a host and add it to the Hosts list, at least one Target request must exist on the host.
* A page on the host must have an accurate at.js reference, and a Target request or an auto-generated global Target request.
* The page with the Target request must be viewed in a browser.

**Terminology:**

* Canonical name: Hosts
* Synonyms: "denylist" and "blocklist" (both used on the page for the list of hosts that cannot send Target requests)

**FAQ:**

* **What is the primary goal of host management?** The primary goal of host management is to ensure that no inactive content accidentally appears on websites. Host management also lets you separate report data by environment.
* **Does Target limit which hosts can make Target requests by default?** By default, Target does not limit a host that can make Target requests and receive Target responses, so new hosts automatically work. To override this default behavior, you can set up an allowlist or blocklist to limit which hosts work with Target.
* **Where is a newly recognized host placed?** By default, a newly recognized host is placed in the Production environment.
* **What happens when a Target request is made on an unauthorized host?** The call responds with `/* no display - unauthorized mbox host */`.
* **What happens when mboxHost is passed in an API call?** Conversion is recorded for the environment that is passed in. If no environment is passed, the host in the call defaults to Production.
* **What happens to a deleted host?** The host is listed again if anyone browses to a page that contains a Target request on the host.

**Troubleshooting:**

* **Host does not appear in the list for your account.** Refresh the Hosts page in your browser. Confirm that the Target request is correct, including the at.js reference. Try browsing to one of the Target requests on the host, because it is possible that no Target request on the host was ever rendered in a browser.
* **Random or unknown domains appear in the Host list.** A domain appears in this list if a request to Target is made from the domain. Often, you could see domains from spider engines, language translator sites, or local disk drives. If the listed domain is not one your team uses, you can click Delete to remove it.
* **My Target request returns /* no display - unauthorized mbox host */.** If a Target request is made on an unauthorized host, the request responds with `/* no display - unauthorized mbox host */`.

**Best practices:**

* Security best practices, if you use ubox functionality of Target: the allowlist also controls the list of domains to which your redirectors can navigate, so ensure that you add any domains to which you want to redirect when you use ubox as a part of your implementation. If the allowlist is left unspecified, Adobe is not able to verify the redirect URLs and protect from potential malicious redirects.
* Clear out all hosts before using the allowlist feature, then only the hosts allowed by the allowlist appear in your hosts list. You can then move the hosts into the desired environment.
* The Authorized Hosts list is used for both Target hosts and default redirect hosts. Add all existing domains approved to use the Adobe Target JavaScript SDK (at.js) and all domains used in ubox default redirect URLs. Add any new similar domains to the allowlist in the future.

**Related pages:**

* Separating report data by environment: environment (administrating-target/environments.md)

**Personas:**

* **admin:** Can check that a host is recognized by selecting Administration > Hosts and refreshing the browser if the host is not listed. Can move a host from the Production environment, where a newly recognized host is placed by default, into the Development, Staging, or other environment by selecting the Move icon. The page states that the Production environment cannot be deleted, even if you rename it. Where: "Recognizing hosts".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Make sure at least one Target request exists on the host and that a page on the host has an accurate at.js reference and a Target request or an auto-generated global Target request, then view the page with the Target request in a browser.
* **Success check:** After the page is viewed, the host is listed in the Hosts list under Administration > Hosts.
* **Next:** Separate report data by environment: environment (administrating-target/environments.md)

+++

<!-- ai-section-version: 1 | source-hash: bf3e828e -->
