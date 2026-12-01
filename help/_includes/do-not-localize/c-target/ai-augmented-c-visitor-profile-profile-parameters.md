---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** Explains profile attributes in Adobe Target (parameters specific to a visitor, stored in the visitor's profile), how to create, view and debug profile scripts, the limits and best practices that apply to them, and a JavaScript reference for script profile parameters.

**Intents:**

* Set up profile attributes of the mbox type or the Profile type.
* Create a profile script, or copy an existing one with Duplicate.
* Refer to profile script attributes in code and save local variables with `user.setLocal`.
* View the activities and audiences that reference a profile script with the profile script information card.
* Debug a profile script with response tokens or with the mboxTrace debugging tool.
* Identify why Target disables a profile script.

**Glossary:**

* **Profile attributes** *(product-specific)*: parameters that are specific to a visitor and are stored in the visitor's profile to provide information about the visitor that can be used in activities.
* **mbox (parameter type)** *(product-specific)*: a profile attribute passed in directly through page code when creating the mbox.
* **Profile (parameter type)** *(product-specific)*: a profile attribute defined directly with a JavaScript code snippet. These snippets can store running totals, such as total money spent by consumer, and are executed on each mbox request.
* **Profile script** *(product-specific)*: a code snippet defined within Target using a form of server-side JavaScript, used to capture visitor attributes across multiple visits.
* **Profile script attributes**: attributes defined with a profile script. They have the `user.` tag inserted before the attribute name.
* **`user.get('parameterName')`**: refers to profile script attributes (including itself) in the code.
* **`user.setLocal('variable_name', 'value')` and `user.getLocal('variable_name')`**: save a variable that can be accessed the next time the script is run (on the next mbox request), and reference it. These values persist just like a profile script, but access is limited to the script in which they were set.
* **Profile script information card** *(product-specific)*: a pop-up card, similar to offer information cards, that lists the activities that reference the selected profile script along with other useful metadata.

**Guardrails:**

* Target has a limit of 50 unique profile attributes per mbox call. Profile attributes beyond 50 are passed using the Profile Update API method.
* Target has a limit of 2,000 JavaScript instructions per script. This limit cannot simply be calculated by manually reading the JavaScript: Rhino treats all function calls and "new" calls as 100 instructions, any call to any function consumes 100 instructions, and the size of any entry data, such as URL values, can impact the instructions count. Scripts exceeding 2,000 instructions are automatically disabled.
* Parameters and values are case-sensitive.
* Profile scripts cannot be deleted while they are being used in an activity.
* The Script Usage tab does not display activities that reference the selected profile script when the activity is in the Draft state, or when the content or offer used in the activity uses script variables (either an inline offer within the activity or an offer within the Offer library).
* Using console.log within a profile script does not output the profile value, because profile scripts execute server-side.

**Prerequisites and permissions:**

* Simple JavaScript knowledge is required to effectively use script profile parameters.
* The mboxTrace debugging method requires an authorization token, generated with Target > Administration > Implementation > Generate Authorization Token in the Debugger tools section.
* For the landing page URL (`landing.url`, `landing.protocol`, `landing.query` and `landing.param`) to work as expected, set `context` > `browser` > `host`.

**Terminology:**

* Canonical name: Profile attributes.
* Do not confuse: "profile scripts" ≠ "profile parameters" (profile parameters capture information about visitors using the mbox code implementation of Target).

**FAQ:**

* **Is it possible to use profile scripts to capture information from a page that resides in a data layer?** Profile scripts are unable to read the page directly because they are executed server side. The data must be passed in through an mbox request or through other methods of getting data into Target. After the data is in Target, profile scripts can read the data as an mbox parameter or profile parameter.
* **What happens to the parameter after the profile script is disabled?** The parameter remains in the profile after disabling the script. Users whose profiles already contain a parameter that is used in an activity's audience qualify in that activity.
* **How do I copy an existing profile script?** From the Profile Scripts list, click the ellipsis icon for the desired script, then click Duplicate.
* **How do I see the audiences and activities that reference a profile script?** Click the Info icon for the profile script in Audiences > Profile Scripts, then click View full details.
* **How can I debug a profile script?** Add the profile script as a response token (Administration > Response Tokens), or use the mboxTrace debugging tool.

**Troubleshooting:**

* **A yellow alert icon displays next to the profile script in the Target UI:** Target automatically disables profile scripts in certain situations, such as if they take too long to execute or have too many instructions. On hover, details on the error display. Typical reasons for the system to disable profile scripts are an undefined variable referenced, an invalid value referenced (this error is often caused by referencing URL values and other user-inputted data without proper validation), too many JavaScript instructions used, or not following the best practices.

**Examples:**

* Profile script attribute `user.recency`: used on the orderThankyouPage mbox to set a local (invisible) user profile attribute named `lastPurchaseTime`, then return the number of days since the last purchase.
* Profile script attribute `user.frequency`: initializes `frequency` to the previous value or 0 and, if the mbox name is `orderThankyouPage`, returns the incremented value.
* Profile script attribute `user.monetaryValue`: looks up the current value for a visitor (or 0 if there was no previous value) and, if the mbox name is `orderThankyouPage`, returns the previous value plus the value of the `orderTotal` parameter passed to the mbox.
* Profile script attribute `adobeQA`: used to track a user for Activity QA.
* A profile script can be used to capture how frequently a visitor visits the site, and when that visitor last visited.
* `user.browser` can be used in an expression to target Safari users only.

**Best practices:**

The page presents these guidelines as best practices for profile scripts.

* Set the current script value to a local variable in the user script, set a failover to a blank string, and validate the local variable by ensuring it is not a blank string.
* Use string-based manipulation functions vs. regular expressions.
* Use limited for loops vs. open ended for or while loops.
* Do not exceed 1,300 characters or 50 loop iterations.
* Adobe recommends fewer than 5,000 instructions in total across all scripts. The number of active profile scripts should not exceed 300. Each script is executed with every single mbox call, so run only as many scripts as needed.
* In a regex, having dot-star at the beginning is almost never needed, and the script execution can be interrupted if such a regex is matched to a long enough input data.
* If all fails, wrap the script in a try/catch.
* Keep profile scripts small and as simple as possible, avoid regular expressions or use only simple regular expressions, and avoid recursion.
* Profile scripts should be performance-tested before being added to Target, because all profile scripts execute on every mbox request.
* Creating dependent profile scripts that use the result of one profile script in another profile script is not recommended, because the order of profile script execution is not guaranteed.
* If profile scripts become too complex, consider using response tokens instead.

**Related pages:**

* If profile scripts become too complex: response tokens (administrating-target/response-tokens.md)
* To track a user for Activity QA with the adobeQA profile script: Activity QA (c-activities/c-activity-qa/activity-qa.md)

**Personas:**

* **marketer:** Can add a profile script by selecting the Profile Scripts tab and Create Script, then writing the script. Can also copy an existing profile script by selecting the ellipsis icon for the script and then Duplicate. Where: "Create profile scripts".
* **developer:** Can refer to profile script attributes in the code with `user.get('parameterName')`. Can save variables for the next mbox request with `user.setLocal('variable_name', 'value')` and reference them with `user.getLocal('variable_name')`. The page states that parameters and values are case-sensitive. Where: "Create profile scripts".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Select Audiences > Profile Scripts, then select Create Script.
* **Next:** Profile scripts become too complex: response tokens (administrating-target/response-tokens.md); Track a user with the adobeQA profile script: Activity QA (c-activities/c-activity-qa/activity-qa.md)

+++

<!-- ai-section-version: 1 | source-hash: 9b31fe70 -->
