---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The Network category of the audience builder in Adobe Target lets you create an audience that includes or excludes visitors based on network details: ISP, Domain Name and Connection Speed.

**Intents:**

* Create an audience in Adobe Target based on the network a visitor uses to access the site.
* Choose between the ISP, Domain Name and Connection Speed options.
* Understand what the ISP, Domain Name and Connection Speed fields contain.
* Test ISP and domain name values with the `mboxOverride.browserIp=` URL parameter.

**Glossary:**

* **Network** *(product-specific)*: The audience builder category that targets visitors based on network details, such as ISP, domain name and connection speed.
* **ISP** *(product-specific)*: The organization that provides internet access to the visitor. An ISP is an organization that provides internet access to its subscribers, usually at a monthly or yearly fee. The ISP field is either a commercial ISP (such as Comcast or TimeWarner) or another entity such as a business or educational institution.
* **Domain Name** *(product-specific)*: The domain name for the IP address of the visitor, sometimes called a hostname. It is similar to the ISP name.
* **Connection Speed** *(product-specific)*: The type of internet connection of the visitor. Options include: broadband, cable, dialup, mobile, oc3, oc12, satellite, t1, t2, wireless and xdsl.

**Guardrails:**

* Adobe Target cannot determine the exact connection speeds of connections. The Connection Speed field is based on the type of connection and not the actual speed itself.
* The Broadband connection type is used when there is no indication of other connection types, so a specific type cannot be chosen.

**Terminology:**

* Canonical name: Network (audience builder category) with the options ISP, Domain Name and Connection Speed.
* Synonyms: "domain name" = "hostname" (the page says the domain name is sometimes called a hostname).
* Do not confuse: the Domain Name option (the domain name for the IP address of the visitor) ≠ the domain name of the website used with Target.
* Do not confuse: the ISP name ≠ the popular name of the ISP (for example "Comcast Cable Communications, Inc." is the ISP name and "Comcast" is the popular name).
* Do not confuse: the Connection Speed type of connection ≠ the actual speed.

**FAQ:**

* **Which options does the Network category offer?** ISP, Domain Name and Connection Speed.
* **Is the Domain Name option the domain name of my website?** No. It is the domain name for the IP address of the visitor, not the domain name of the website used with Target.
* **Does Connection Speed give the actual speed of the visitor?** No. The field is based on the type of connection and not the actual speed itself, and Target cannot determine the exact connection speeds of connections.
* **When is the Broadband connection type used?** When there is no indication of other connection types, so a specific type cannot be chosen.
* **Should I target an ISP by its popular name?** The page says to use the ISP name, not the popular name.
* **Can I test ISP and domain name values?** Yes. The ISP and domain name values can be tested by using the `mboxOverride.browserIp=` URL parameter to mimic an IP address.

**Examples:**

* An audience that targets visitors using AT&T with a connection speed of Mobile (shown in the illustration of the page).
* Popular ISPs in the United States listed on the page, each with its ISP name, domain name and sample IP address: for example, Comcast, ISP name "Comcast Cable Communications, Inc.", domain name `*.comcast.net`, sample IP address 76.27.24.28.
* Testing: use one of the sample IP addresses of the table, or enter another IP address, then use the `mboxOverride.browserIp=` URL parameter to mimic that IP address. The page names https://www.whoismyisp.org as a good resource for targeting purposes.

**Best practices:**

* When targeting based on ISP, use the ISP name, not the popular name (stated in a note of the page).
* Ensure that the rule is built to be case-insensitive, or always use lowercase format (stated in a note of the page).

**Personas:**

* **marketer:** Can create an audience in Adobe Target that includes or excludes visitors based on network details, by dragging Network into the audience builder pane and selecting ISP, Domain Name or Connection Speed. Can choose a Connection Speed type such as broadband, cable, dialup, mobile, oc3, oc12, satellite, t1, t2, wireless or xdsl. Can test ISP and domain name values with the `mboxOverride.browserIp=` URL parameter and a sample IP address. The page states that Target cannot determine the exact connection speeds, and that the ISP name, not the popular name, is used when targeting based on ISP. Where: "Network options".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** In the Target interface, select Audiences > Create Audience, name the audience and drag Network into the audience builder pane.

+++

<!-- ai-section-version: 1 | source-hash: 869a9281 -->
