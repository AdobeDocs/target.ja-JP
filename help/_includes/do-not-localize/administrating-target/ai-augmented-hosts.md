---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how Adobe Target recognizes hosts, how to manage them in the Hosts list (move, sort, search, delete), how to restrict which hosts can send requests with an allowlist or denylist, and how to troubleshoot common host problems.

**Intents:**

* Understand what a host is and what conditions make Target recognize it and add it to the Hosts list.
* Move a recognized host to an environment such as Development or Staging.
* Sort, search and delete hosts in the Hosts list.
* Create an allowlist or a denylist to limit which hosts can send Target requests.
* Troubleshoot a host that does not appear, unknown domains in the list, and the unauthorized mbox host response.

**Glossary:**

* **Host** *(product-specific)*: Any domain from which a Target request is made. On a website, it is usually the `location.hostname` property of the URL making the Target request.
* **Hosts list** *(product-specific)*: The list, opened from Administration > Hosts, in which recognized hosts appear and are managed. Its columns are Name, Environment and Last Requested.
* **Environment** *(product-specific)*: A grouping of hosts that separates report data and sets whether a host can see inactive activities. Environments named on the page are Production, Development and Staging.
* **Production environment** *(product-specific)*: The environment where a newly recognized host is placed by default. It does not allow inactive activities to be viewed from its hosts, and it cannot be deleted, even if it is renamed.
* **Allowlist** *(product-specific)*: A list of the hosts (domains) that are authorized to send Target requests to Target. It is set up from the Hosts list with the Authorize Hosts button.
* **Denylist** *(product-specific)*: A list of hosts (domains) that cannot send Target requests to Target.
* **Authorized Hosts** *(product-specific)*: The list used for both Target hosts and default redirect hosts.
* **Enable Authorized Hosts for content delivery** *(product-specific)*: The toggle that turns on the allowlist.
* **ubox** *(product-specific)*: Target functionality; when it is used, the allowlist also controls the list of domains to which the redirectors can navigate.

**Guardrails:**

* By default, Target does not limit the hosts that can make Target requests and receive Target responses; new hosts that make requests automatically work.
* The allowlist takes precedence over environments.
* All other hosts generating requests (hosts not in the allowlist) get a commented-out authorization error response.
* When mboxHost is passed in an API call, the conversion is recorded for the environment that is passed in; if no environment is passed, the host in the call defaults to Production.
* If the allowlist is left unspecified when ubox is used, Adobe is not able to verify the redirect URLs and protect against potential malicious redirects.

**Terminology:**

* Canonical name: Adobe Target — Acronym: AT — variants: Target
* Do not confuse: "allowlist" ≠ "denylist" (the allowlist specifies hosts that are authorized to send Target requests; the denylist specifies hosts that cannot send them).
* Do not confuse: "Host contains" box ≠ "Host does not contain" box (the first adds hosts to the allowlist; the second adds hosts to the denylist).

**FAQ:**

* **What is a host in Target?** A host is any domain from which a Target request is made; on a website, it is usually the `location.hostname` property of the URL making the Target request.
* **What must be true for a host to be added to the Hosts list?** At least one Target request must exist on the host, a page on the host must have an accurate at.js reference and a Target request or an auto-generated global Target request, and the page with the Target request must be viewed in a browser.
* **Which environment does a new host go to?** A newly recognized host is placed in the Production environment by default; the Move icon moves it to Development, Staging or another environment.
* **What happens when a deleted host makes a request again?** The host is listed again if anyone browses to a page that contains a Target request on the host.
* **How do I limit which hosts work with Target?** Set up an allowlist or denylist: select Authorize Hosts, enable the Enable Authorized Hosts for content delivery toggle, add hosts in the Host contains box (allowlist) or the Host does not contain box (denylist), then select Save.
* **What response does an unauthorized host get?** The call responds with `/* no display - unauthorized mbox host */`.

**Troubleshooting:**

* **The host does not appear in the list for the account.** Documented actions: refresh the Hosts page in the browser; confirm that the Target request is correct, including the at.js reference; try browsing to one of the Target requests on the host, because it is possible that no Target request on the host was ever rendered in a browser.
* **Random or unknown domains appear in the Hosts list.** A domain appears in the list when a request to Target is made from the domain, that is, when the domain calls at.js. For example, a domain appears when somebody copies a web page to another server; domains from spider engines, language translator sites, or local disk drives might also appear. When the listed domain is not one that the team uses, select Delete to remove it.
* **A Target request returns `/* no display - unauthorized mbox host */`.** The request was made on a host that is not authorized; see Create an allowlist.

**Related pages:**

* To understand how environments separate report data: environment (administrating-target/environments.md)

**Personas:**

* **admin:** Can select Authorize Hosts and enable the Enable Authorized Hosts for content delivery toggle. Can add hosts in the Host contains box to create an allowlist, or in the Host does not contain box to create a denylist, then select Save. The page states that the allowlist takes precedence over environments. Where: "Create an allowlist".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select Administration > Hosts to open the Hosts list.
* **Success check:** After the page with the Target request is viewed in a browser, the host is listed in the Hosts list.

+++

<!-- ai-section-version: 1 | source-hash: 0880e970 -->
