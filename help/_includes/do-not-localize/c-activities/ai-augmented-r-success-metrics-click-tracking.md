---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Adobe Target lets you track clicks on any page element as a conversion success metric, and this page explains how to set it up, how to manage the selected elements, and what to consider when you select elements.

**Intents:**

* Set up click tracking as a Conversion success metric on the Goals & Settings page of an activity.
* Select the page elements to track in the Visual Experience Composer (VEC).
* Manage the selected elements in the Selected Elements panel, including editing the CSS selector, deleting an element, or adding an element manually.
* Understand how clicks are counted when several elements or several activities are involved.
* Understand how click tracking interacts with Analytics for Target (A4T) activities and with Analytics AppMeasurement.
* Identify the limits that prevent click tracking from working or from being recorded.

**Glossary:**

* **Click tracking:** the process of monitoring and recording user interactions, specifically clicks, on elements within a webpage or experience. It is a type of conversion success metric that counts the clicks activity entrants make on the page elements you select.
* **Clicked an element:** the action you select for the Conversion success metric before you select **Select elements**.
* **Visual Experience Composer (VEC):** the tool in which your page opens so that you can select the elements to track *(product-specific)*.
* **Selected Elements panel:** a panel on the left side that lists the selected elements for click tracking, for A/B Test, Experience Targeting (XT), Automated Personalization (AP), and Multivariate Test (MVT) activities.
* **Add Component icon:** the icon at the top of the Selected Elements panel that lets you add an element manually when you already know the DOM path to the selector.
* **DOM path:** the path of the selected element, displayed at the bottom of the page, that shows information about the element (type, ID, and class) and lets you move up or down the path.

**Guardrails:**

* Tracking clicks is not supported on the global Target request when it is used as a location in a form-based activity.
* To track clicks on a different page where you might not be changing content, that page must be included in the activity using the multipage feature and at.js must be implemented on it.
* Click events are sent to Target on the same page as the click.
* Click-tracking metrics are not linked to any specific experience in an activity.
* If the click-tracking metric is the Goal metric of an Analytics for Target (A4T) activity, the visitor must click the element within 60 seconds of the page loading for the metric to track.
* If you use at.js click tracking and you also use Analytics AppMeasurement, at.js click tracking cancels all other click event handlers, so the AppMeasurement click handler never executes.
* When click tracking is attached to an `A` (link) tag or a `FORM` tag, at.js invokes `event.preventDefault()`, fires the Target request, and on the Target request success or error callback executes the default behavior: navigating to the URL defined by the HREF attribute for an `A` tag, or submitting the form for a `FORM` tag. This default behavior might interfere with Analytics click tracking.
* Click tracking does not work on elements that include escaped characters in their selectors: # (number sign or hash), : (colon), . (period), $ (dollar sign), and `[ ]` (square brackets).
* Click tracking is not recorded on pages where the page and activity URL belong to different properties.

**Terminology:**

* Canonical name: Visual Experience Composer — Acronym: VEC.
* Canonical name: Experience Targeting — Acronym: XT.
* Canonical name: Automated Personalization — Acronym: AP.
* Canonical name: Multivariate Test — Acronym: MVT.
* Canonical name: Analytics for Target — Acronym: A4T.

**FAQ:**

* **How do I start tracking clicks on an element?** On the Goals & Settings page of your activity, select the Conversion success metric, select Clicked an element as the action, then select Select elements. Your page opens in the VEC, where you select the elements and then select Done.
* **Where can I see which elements are selected?** On the Goals & Settings page, the goal metric shows the number of selected elements, and you can hover over it to see the elements. For A/B Test, Experience Targeting (XT), Automated Personalization (AP), and Multivariate Test (MVT) activities, the Selected Elements panel lists them on the left side.
* **What happens when I select more than one element?** If an entrant clicks any one of the chosen elements, the click is counted. To count each item separately, set up individual success metrics for each element. To count one item by clicking several elements on a page, edit the CSS Element Selector to match multiple elements.
* **What happens when several activities define a click-track metric for the same selector?** When a visitor qualifies for one of those activities and clicks that selector, the click-track metric increases for all associated activities that the visitor qualified for.
* **How can I restrict the scope of the click-tracking metrics?** Use audiences if it is necessary to restrict the scope.

**Related pages:**

* Information about the selected element and moving up or down the DOM path: Navigate elements using the DOM path (c-experiences/c-visual-experience-composer/viztarget-options.md)
* Tracking clicks on a different page where you might not be changing content: multipage feature (c-experiences/c-visual-experience-composer/multipage-activity.md)

**Personas:**

* **marketer:** Can track clicks on any page element as a Conversion success metric. On the Goals & Settings page, select Conversion, then Clicked an element, then Select elements, choose the elements in the Visual Experience Composer (VEC) and select Done. Can manage selected elements in the Selected Elements panel: edit the CSS selector, delete an element, or add one manually with the Add Component icon. Can set up individual success metrics to count each element separately, and use audiences to restrict the scope of click-tracking metrics. The page states that click tracking does not work on elements with escaped characters in their selectors (#, :, ., $, [ ]). The page also states that for an Analytics for Target (A4T) Goal metric the visitor must click within 60 seconds of the page loading. Where: "Set up click tracking".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** On the Goals & Settings page of your activity, select the Conversion success metric, select Clicked an element as the action, then select Select elements.
* **Success check:** The goal metric on the Goals & Settings page shows the number of selected elements, and you can hover over it to see the elements.

+++

<!-- ai-section-version: 1 | source-hash: 237c618e -->
