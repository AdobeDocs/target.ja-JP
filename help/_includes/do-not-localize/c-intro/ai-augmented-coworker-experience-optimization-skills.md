---
title: AI Knowledge Reference
---
# AI Knowledge Reference

+++ AI Knowledge Reference

This section contains structured knowledge intended to support interpretation, retrieval, and question answering related to this topic.

For complete understanding, this information should be combined with the documentation on this page. Neither source is intended to stand alone; the page describes the feature, while this section provides additional context that helps disambiguate terminology, intent, applicability, and constraints.

* **TL;DR:** This page lists the Coworker skills of the Experience Optimization plugin, which plan, evaluate, and improve tests across Adobe Target and Experimentation Accelerator (Adobe Journey Optimizer experiments), with prompts to try for each skill.

**Intents:**

* Find the Optimization skill that matches a task, such as browsing experiments, getting a verdict on a test, sizing a test, or choosing what to test next.
* Find the example prompts to use for each skill.
* Decide whether to ship, wait, stop, fix, or conclude a test with Optimization Verdict.
* Plan the size and the duration of a test with Optimization Sizing.

**Glossary:**

* **Experience Optimization plugin** *(product-specific)*: The plugin that plans, evaluates, and improves tests across Adobe Target and Experimentation Accelerator (Adobe Journey Optimizer experiments).
* **Coworker Chat** *(product-specific)*: The place where the user describes the task, then reviews the returned recommendations or analysis before taking action.
* **Optimization Explorer**: Looks up experiments, activities, tests, and AI-generated Insights and Opportunities across Adobe Target and Adobe Journey Optimizer.
* **Optimization Portfolio**: Shows the health of the optimization program: live experiments, historical results, and testing maturity.
* **Optimization Verdict**: Gives a ship, wait, stop, fix, or conclude call on a single test, backed by a significance calculation and configuration checks.
* **Optimization Root Cause**: Checks for anomalies, investigates metric changes, and assesses side effects for one Target activity or Adobe Journey Optimizer experiment.
* **Optimization Sizing**: Finds how big a test needs to be or how long it needs to run, including multi-armed bandit planning.
* **Optimization Blueprint**: Recommends what to test next, ready to build: hypothesis, treatments, metrics, audience, and risk.
* **Optimization Guide**: Walks the user step by step through building and launching a new test, starting from a blueprint.
* **Optimization Hygiene**: Audits the optimization program for collisions, clutter, and cleanup opportunities.
* **Optimization Knowledge Base**: Searches what the team has already learned, or adds new results to learn from.
* **Optimization CJA Query**: Runs a Customer Journey Analytics experimentation panel report for per-variant lift and confidence on a Target activity or Adobe Journey Optimizer experiment.

**Guardrails:**

* Adobe renamed, merged, or split several skills; the previous-skills table on the overview page lists the skill that replaces each one.
* Creative copy generation, previously available with Experiment Strategist, is not available in the new skills.

**Terminology:**

* Canonical name: Adobe Target — variants: Target
* Canonical name: Adobe Journey Optimizer — Acronym: AJO
* Canonical name: Customer Journey Analytics — Acronym: CJA
* Do not confuse: "Optimization Explorer" (looks up experiments) ≠ "Optimization Portfolio" (shows program health)

**FAQ:**

* **Which skill tells me whether to ship a test?** Optimization Verdict gives a ship, wait, stop, fix, or conclude call, backed by a significance calculation and configuration checks.
* **Which skill tells me what to test next?** Optimization Blueprint recommends what to test next, ready to build.
* **Which skill sizes a test?** Optimization Sizing finds how big a test needs to be or how long it needs to run.
* **Where do I find the skill that replaces a previous one?** In the "Previous skills and their replacements" section of the overview page.
* **Do these skills cover Adobe Journey Optimizer experiments?** Yes. Several skills work across Adobe Target and Adobe Journey Optimizer.

**Examples:**

* Optimization Explorer: "Show me my experiments."
* Optimization Verdict: "Should I ship this test?"
* Optimization Sizing: "How many visitors do I need for a 5% lift?"
* Optimization Blueprint: "What should I test next?"
* Optimization Hygiene: "What should I clean up in Target?"

**Related pages:**

* For the overview of the plugins and the previous skills: Coworker skills for Adobe Target (c-intro/coworker-skills.md)

**Personas:**

* **marketer:** Can use Optimization Verdict to get a call on a test, Optimization Sizing to plan a test, and Optimization Blueprint to choose what to test next. Where: "Experience Optimization plugin".

**Onboarding:**

* **Level:** Beginner, Intermediate
* **First minimal step:** In Coworker Chat, describe the task you want an Optimization skill to perform.
* **Success check:** You can review the returned recommendations or analysis before taking action.

+++

<!-- ai-section-version: 1 | source-hash: 00000000 -->
