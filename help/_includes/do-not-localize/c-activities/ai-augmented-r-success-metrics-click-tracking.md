---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains how Adobe Target tracks clicks on page elements as a success metric, how to manage the selected elements, and what to consider when you select elements.

**Intents:**

* Set up click tracking as a Conversion success metric with the Clicked an element action.
* Select the elements to track in the Visual Experience Composer (VEC).
* Manage the selected elements in the Selected Elements panel, including adding an element manually.
* Choose how clicks on several elements are counted.
* Identify the limits that prevent click tracking from working or from being recorded.

**Glossary:**

* **Click tracking:** the process of monitoring and recording user interactions, specifically clicks, on elements within a webpage or experience. It is a type of conversion success metric that counts the clicks that activity entrants make on the page elements that you select.
* **Selected Elements panel:** for A/B Test, Experience Targeting (XT), Automated Personalization (AP), and Multivariate Test (MVT) activities, the panel on the left side that lists the selected elements for click tracking. Its actions are Tracked actions (displays the element action), CSS selector (lets you edit the CSS selector), and Delete (deletes the element).
* **Add Component icon:** the icon at the top of the Selected Elements panel that lets you add an element manually when you already know the DOM path to the selector.
* **DOM path:** the path of the element that displays at the bottom of the page when you click an element in the VEC. It shows information about the element (type, ID, and class) and lets you move up or down the path to select the element that you want.

**Guardrails:**

* Tracking clicks is not supported on the global Target request when it is used as a location in a form-based activity.
* Click tracking does not work on elements that include escaped characters in their selectors: # (number sign or hash), : (colon), . (period), $ (dollar sign), and [ ] (square brackets).
* Click tracking is not recorded on pages where the page and activity URL belong to different properties.
* If the click-tracking metric is the Goal metric of an Analytics for Target (A4T) activity, the visitor must click the element within 60 seconds of the page loading for the metric to track.

**Prerequisites and permissions:**

* To track clicks on a different page that you browse to in the VEC, that page must be included in the activity using the multipage feature and at.js must be implemented on it.

**Terminology:**

* Canonical name: Click tracking
* Variants: click-tracking metric, click-track metric
* Acronym: VEC (Visual Experience Composer)
* Acronym: XT (Experience Targeting)
* Acronym: AP (Automated Personalization)
* Acronym: MVT (Multivariate Test)
* Acronym: A4T (Analytics for Target)
* Acronym: SPAs (single page applications)

**FAQ:**

* **When is a click counted as a conversion?** When an activity entrant clicks a selected element, that click is counted as a conversion.
* **What happens when I select more than one element?** If an entrant clicks on any one of the chosen elements, the click is counted.
* **Are click-tracking metrics linked to a specific experience in an activity?** No. Click-tracking metrics are not linked to any specific experience in an activity.
* **What happens when multiple activities define a click-track metric for the same selector?** When a visitor qualifies for one of those activities and clicks that selector, the click-track metric increases for all associated activities that the visitor qualified for.
* **Where are click events sent?** Click events are sent to Target on the same page as the click.
* **Can I select elements that belong to a specific Target View?** For Automated Personalization (AP) and Auto-Target activities on single page applications (SPAs), you can select elements for click tracking that belong to a specific Target View.

**Troubleshooting:**

* The AppMeasurement click handler never executes: if you use at.js click tracking and you also use Analytics AppMeasurement, at.js click tracking cancels all other click event handlers. When the underlying element is an `A` (link) tag or a `FORM` tag, at.js invokes `event.preventDefault()`, fires the Target request, then on the Target request success or error callback executes the default behavior (for an `A` tag, navigating to the URL defined by the HREF attribute; for a `FORM` tag, submitting the form). This default behavior might interfere with Analytics click tracking. If you are using Analytics, you should rely on Analytics for click tracking rather than Target.

**Best practices:**

* Make sure you select the level of element you want to track. For example, when specifying a button, make sure you select the link and not the button text.
* Use audiences if it is necessary to restrict the scope of the click-tracking metrics.
* To count each item separately when you select more than one element, set up individual success metrics for each element. To count one item by clicking several elements on a page, edit the CSS Element Selector to match multiple elements.

**Related pages:**

* To see information about an element and move up or down the DOM path to select the element you want: Navigate elements using the DOM path (c-experiences/c-visual-experience-composer/viztarget-options.md)
* To browse to a different page to track clicks on a page where you might not be changing content: multipage feature (c-experiences/c-visual-experience-composer/multipage-activity.md)
* To select elements that belong to a specific Target View in Automated Personalization and Auto-Target activities on single page applications: Adobe Target Views and Single Page Applications (c-experiences/spa-visual-experience-composer.md)
* For Enterprise user permissions, a Target Premium feature related to pages whose page and activity URL belong to different properties: Enterprise user permissions (administrating-target/c-user-management/property-channel/property-channel.md)

**Personas:**

* **marketer:** Can set up click tracking by selecting the Conversion success metric on the Goals & Settings page, selecting the Clicked an element action, and selecting the elements to track in the Visual Experience Composer (VEC). Can select Done to save the selections, after which the goal metric shows the number of selected elements. The page states that any element of a page can be tracked, such as a link, a button, or an image. Where: "Set up click tracking".

**Onboarding:**

* **Level:** Intermediate
* **First minimal step:** Select the Conversion success metric on the Goals & Settings page of your activity, then select the Clicked an element action and Select elements.
* **Success check:** The goal metric on the Goals & Settings page shows the number of selected elements, and you can hover over it to see the elements.
* **Next:** See element information and move up or down the DOM path: Navigate elements using the DOM path (c-experiences/c-visual-experience-composer/viztarget-options.md); Track clicks on a different page where you might not change content: multipage feature (c-experiences/c-visual-experience-composer/multipage-activity.md)

+++

<!-- ai-section-version: 1 | source-hash: 08b9675f -->
