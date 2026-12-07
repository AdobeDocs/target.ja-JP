---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** The page explains what profile attributes are in Adobe Target, the two attribute types (mbox and Profile), how to create, run, limit and debug profile scripts, and gives a JavaScript reference with examples for script profile parameters.

**Intents:**

* Identify the types of profile attributes that are available (mbox and Profile).
* Create a profile script, either by writing a new one or by duplicating an existing one.
* Understand how profile scripts run on each location request and how to refer to profile script attributes with `user.get('parameterName')`.
* Open the profile script information cards to see which activities reference a profile script.
* Recognize why Target disables profile scripts and write simple scripts that stay within the limits.
* Debug a profile script with response tokens or with the mboxTrace debugging tool.

**Glossary:**

* **Profile attributes** *(product-specific)*: Parameters that are specific to a visitor. They are stored in the visitor's profile to provide information about the visitor that can be used in activities.
* **User profile**: Contains demographic and behavioral information of a web page visitor, which can include age, gender, products purchased and last time of visit. Target uses this information to personalize the content served to that visitor.
* **mbox (Parameter Type)**: A profile attribute type that is passed in directly through page code when creating the mbox.
* **Profile (Parameter Type)**: A profile attribute type that is defined directly with a JavaScript code snippet. These snippets can store running totals, such as total money spent by consumer, and are executed on each mbox request.
* **Profile script** *(product-specific)*: A code snippet defined within Target using a form of server-side JavaScript. Profile scripts capture visitor attributes across multiple visits.
* **Profile parameters**: Capture information about visitors using the mbox code implementation of Target.
* **`user.` tag**: Profile script attributes have the `user.` tag inserted before the attribute name.
* **`user.setLocal('variable_name', 'value')` and `user.getLocal('variable_name')`**: Save a variable that can be accessed the next time the script is run (on the next mbox request), then reference it. These values persist just like a profile script, but they can be accessed only within the script in which they were set.
* **Profile script information card**: A pop-up card, similar to offer information cards, that shows the activities that reference the selected profile script, along with other metadata. The Script Info tab contains the name, the description and the script code. The Script Usage tab shows the audiences and activities that reference the selected profile script.
* **Objects and methods for script profile parameters**: `page.url`, `page.protocol`, `page.domain`, `page.query`, `page.param('<par_name>')`, `page.referrer`, `landing.url`, `landing.protocol`, `landing.query`, `landing.param`, `mbox.name`, `mbox.param('<par_name>')`, `profile.get('<par_name>')`, `user.get('<par_name>')`, `user.categoryAffinity`, `user.categoryAffinities`, `user.isFirstSession` and `user.browser`. For `profile.get('<par_name>')` and `user.get('<par_name>')`, null is returned if no value has been set.

**Guardrails:**

* Target has a limit of 50 unique profile attributes per mbox call. If more than 50 profile attributes must be passed to Target, pass them using the Profile Update API method.
* JavaScript instructions per script: Do not exceed 2,000 (hard limit). Scripts exceeding 2,000 instructions are automatically disabled.
* The 2,000 limit cannot be calculated by manually reading the JavaScript. Rhino treats all function calls and "new" calls as 100 instructions, so any call to any function consumes 100 instructions. The size of any entry data, such as URL values, can also affect the instruction count.
* Characters in a script: Do not exceed 1,300.
* Loop iterations in a script: Do not exceed 50.
* JavaScript instructions in total: Adobe recommends fewer than 5,000 (recommended).
* Active profile scripts: should not exceed 300.
* Profile scripts cannot be deleted while they are being used in an activity.
* The parameter remains in the profile after disabling the script. Users whose profiles already contain a parameter that is used in the audience of an activity qualify in that activity.
* Parameters and values are case-sensitive. Match the case of the parameters and values received during the activity or test.
* Profile scripts are unable to read a page directly, including a page that resides in a data layer, because they are executed server side. The data must be passed in through an mbox request or through other methods of getting data into Target. After the data is in Target, profile scripts can read the data as an mbox parameter or profile parameter.
* Using console.log within a profile script does not output the profile value, because profile scripts execute server-side.
* The Script Usage tab does not display activities that reference the selected profile script when the activity is in the Draft state. It also does not display them when the content or offer used in the activity uses script variables (either an inline offer within the activity or an offer within the Offer library).

**Prerequisites and permissions:**

* Basic JavaScript knowledge is required to use script profile parameters effectively.
* The mboxTrace debugging tool method requires an authorization token. It can be generated by selecting Target > Administration > Implementation > Generate Authorization Token in the Debugger tools section.
* For the landing page URL to work as expected with `landing.url`, `landing.protocol`, `landing.query` and `landing.param`, set the `context` > `browser` > `host`.

**Terminology:**

* Canonical name: profile attributes (page heading: "Profile attributes"). Variants used on the page: "profile script attribute" and "script profile parameters" (heading: "JavaScript reference for script profile parameters").
* Canonical name: Adobe Target — Acronym: AT — variants: Target.
* Do not confuse: "profile scripts" ≠ "profile parameters". The page states that profile scripts are not the same as profile parameters, and that profile parameters capture information about visitors using the mbox code implementation of Target.
* Do not confuse: the Parameter Type "mbox" (passed in directly through page code when creating the mbox) ≠ the Parameter Type "Profile" (defined directly with a JavaScript code snippet).

**FAQ:**

* **What types of profile attributes are available?** The mbox type, which is passed in directly through page code when creating the mbox, and the Profile type, which is defined directly with a JavaScript code snippet.
* **How do I create a profile script?** Select Audiences > Profile Scripts. Then either select Create Script and write the script, or open the advanced menu for an existing script in the Profile Scripts list and select Duplicate to edit the copy.
* **How do I refer to a profile script attribute in the code?** Use `user.get('parameterName')`. This also applies to the script itself.
* **Why was my profile script disabled?** Target automatically disables profile scripts in certain situations, such as if they take too long to execute or have too many instructions. A yellow alert icon displays next to the profile script in the Target UI.
* **How can I debug a profile script?** Add the profile script as a response token (Administration > Response Tokens), or use the mboxTrace debugging tool by adding `mboxTrace=window&authorization=YOURTOKEN` to the page URL after the "?". The page states that mboxTrace is a little more informative than the response token, because it shows a before-executed snapshot and an after-snapshot of the profile, and all available profiles.
* **Can a profile script read a data layer?** No, profile scripts are unable to read a page directly, including a page that resides in a data layer, because they are executed server side. The data must be passed in through an mbox request or through other methods of getting data into Target.

**Troubleshooting:**

* Symptom: a yellow alert icon displays next to the profile script in the Target UI, and details on the error display on hover. Cause: Target disabled the profile script automatically. Typical reasons for the system to disable profile scripts:
  * An undefined variable is referenced.
  * An invalid value is referenced. This error is often caused by referencing URL values and other user-inputted data without proper validation.
  * Too many JavaScript instructions are used.
  * The items highlighted in the best practices section are not followed.

**Examples:**

* Track_Interest sample: when `mbox.name == 'Track_Interest'` and `profile.get('model') == "A5"` and `profile.get('subcat') == "KS6"`, the script returns `(user.get('A5KS6') || 0) + 1`.
* `user.recency`: if the mbox name is `orderThankyouPage`, sets a local (invisible) user profile attribute named `lastPurchaseTime` to the value of the current date and time. When `lastPurchaseTime` is defined, Target returns the time that has passed since it, divided by the number of milliseconds in a day, which results in the number of days since the last purchase.
* `user.frequency`: creates a variable called `frequency`, initialized to the previous value or 0. If the mbox name is `orderThankyouPage`, the incremented value is returned.
* `user.monetaryValue`: creates a variable called `monetaryValue`, set to the current value for the visitor or 0. If the mbox name is `orderThankyouPage`, the previous value plus the value of the `orderTotal` parameter passed to the mbox is returned.
* `adobeQA`: creates a variable called `adobeQA` to track a user for Activity QA.
* A profile script can capture how frequently a visitor visits the site, and when that visitor last visited.

**Best practices:**

* The following guidelines help write simplified profile scripts that fail gracefully, so that the scripts are processed without forcing a system-script-halt. They are to be applied alongside the principles and recommendations of the Rhino development community.
* Set the current script value to a local variable in the user script, and set a failover to a blank string. Validate the local variable by ensuring it is not a blank string.
* Use string-based manipulation functions instead of regular expressions.
* Use limited for loops instead of open-ended for or while loops.
* Keep profile scripts small and as simple as possible.
* Avoid regular expressions or use only simple regular expressions. Even simple expressions can take many instructions to evaluate.
* In a regex, having dot-star in the beginning (for example `/.*match/`, `/a|.*b/`) is almost never needed. The regex search starts from all positions in a string (unless bound with `^`), so dot-star is already assumed. The script execution can be interrupted if such a regex is matched to a long enough input data (which can be as low as several hundred characters).
* Avoid recursion.
* If profile scripts become too complex, consider using response tokens instead.
* Be mindful of not only the performance of a script, but the combined performance of all scripts. Each script is executed with every single mbox call, so run only as many scripts as needed.
* Performance-test profile scripts before adding them to Target. All profile scripts execute on every mbox request. If profile scripts do not execute correctly, mbox requests take longer to execute, which can impact traffic and conversion.
* If all fails, wrap the script in a try/catch.
* Creating dependent profile scripts that use the result of one profile script in another profile script is not recommended. The order of profile script execution is not guaranteed.

**Related pages:**

* When profile scripts become too complex: response tokens (administrating-target/response-tokens.md)
* To track a user with the `adobeQA` profile script: Activity QA (c-activities/c-activity-qa/activity-qa.md)

**Personas:**

* **marketer:** Can create a profile script by selecting Audiences > Profile Scripts, then Create Script, or copy an existing script with Duplicate from its advanced menu. Can select the Info icon to open the information card, whose Script Usage tab shows the audiences and activities that reference the script. The page states that profile scripts cannot be deleted while they are being used in an activity. Where: "Create a profile script".
* **developer:** Can refer to profile script attributes with `user.get('parameterName')` and save variables with `user.setLocal('variable_name', 'value')`, then reference them with `user.getLocal('variable_name')`. The page states that parameters and values are case-sensitive. Where: "How profile scripts run".

**Onboarding:**

* **Level:** Intermediate, Experienced
* **First minimal step:** Select Audiences > Profile Scripts, then select Create Script and write the script.
* **Success check:** When a page of the site with Target on it is loaded and the profile script is enabled as a response token, the response from Target contains the value for the given profile script.
* **Next:** When profile scripts become too complex: response tokens (administrating-target/response-tokens.md); To track a user with the adobeQA profile script: Activity QA (c-activities/c-activity-qa/activity-qa.md)

+++

<!-- ai-section-version: 1 | source-hash: a2e0e7c2 -->
