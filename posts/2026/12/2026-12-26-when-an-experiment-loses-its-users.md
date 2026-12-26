---
title: "When an Experiment Loses Its Users"
date: "2026-12-26"
updated: "2026-12-26"
created_at: "2026-12-26T10:00:00-05:00"
published_at: "2026-12-26T10:00:00-05:00"
slug: "when-an-experiment-loses-its-users"
description: "An A/B test can randomize correctly and still produce a misleading result when users disappear between assignment and analysis."
summary: "Compare the expected allocation at assignment and at each later analysis boundary. A sample ratio mismatch can reveal selective logging or filtering, but a balanced ratio alone cannot establish that an experiment is trustworthy."
tags: [experimentation, software engineering, data engineering, reliability]
author: "vabs"
status: "published"
canonical_url: "https://my-slops.github.io/Blog/posts/2026/12/when-an-experiment-loses-its-users/"
license: "MIT"
audience: "general"
reading_time: "6 min"
---

## TL;DR

A 50/50 experiment reports a conversion lift. Before interpreting it, count distinct randomized units in each arm at assignment, in the exposure log, and in the final analysis population. If the split changes, investigate where and why units disappeared. A sample ratio mismatch is a data-quality alarm, not an estimate of how much the result is biased.

## A plausible 15% conversion rate

Imagine a checkout experiment with 1,000 assigned users per arm. Control has 100 conversions. Treatment has 120. For the complete assigned population, the rates are 10% and 12%.

Now suppose a treatment-side error prevents exposure logging for 200 treatment users, none of whom converted. The analysis starts from logged exposures, so it sees 1,000 control users and 800 treatment users. It reports 10% versus **15%**. The 15% is arithmetically correct for the users left in the table. It is not the conversion rate among everyone assigned to treatment.

The numbers are illustrative, not a measurement of a real experiment. Their point is that assignment can be sound while a later logging or join decision changes the denominator. Microsoft researchers describe sample ratio mismatch (SRM) as a symptom with possible causes across assignment, execution, logging, and analysis—not a diagnosis by itself. [Diagnosing Sample Ratio Mismatch](https://exp-platform.com/Documents/2019_KDDFabijanGupchupFuptaOmhoverVermeerDmitriev.pdf)

## Count the same unit at each boundary

For a user-randomized test, use distinct users, not requests or exposure events. A user can generate many events. For an account-randomized test, count accounts and make the analysis respect that assignment unit. Define the eligible population, experiment version, time window, and expected allocation before looking at outcomes.

A useful diagnostic table might look like this:

| Population | Control | Treatment | Question |
| --- | ---: | ---: | --- |
| Eligible and assigned | 1,000 | 1,000 | Did assignment follow the configured allocation? |
| Exposure recorded | 1,000 | 800 | Did logging or reaching the exposure point differ? |
| Included in conversion analysis | 1,000 | 800 | Did a join, filter, or delayed data remove more units? |

Compare counts across a consistent time window after allowing for known event delays. Track duplicate assignments and users recorded in both variants separately; a clean aggregate split can hide crossover. If allocation changed during the run, use the expected allocation appropriate to each enrollment period rather than applying the final setting to the whole experiment.

A chi-squared goodness-of-fit test can flag a departure from the expected counts when its assumptions are appropriate. Microsoft's experimentation platform uses this kind of test on randomization-unit counts. [Microsoft Research: Alerting in ExP](https://www.microsoft.com/en-us/research/articles/alerting-in-microsofts-experimentation-platform-exp/) A low p-value says the observed imbalance would be unusual under the specified allocation model; it does not identify the cause or give the probability that the experiment is valid. Small samples and repeated monitoring complicate interpretation, so use the experiment platform's documented alert policy rather than improvising a threshold after seeing the result.

## Exposure is a design choice

An assignment record says which variant a unit was allocated. An exposure record may mean that the flag was evaluated, the relevant screen was reached, or a UI component actually rendered. Those are different events. Document which one your system records and whether it is recorded symmetrically in both variants.

Suppose treatment logs exposure after a new widget renders, while control logs on page load. A widget crash can drop precisely the treatment users most affected by the change. Logging both arms at a shared decision point before variant-specific rendering removes that particular asymmetry, though the logging pipeline can still lose events.

Sometimes the question concerns only users who could encounter a feature. A narrower analysis can be useful and more sensitive, but the inclusion condition must be defined consistently for both arms. For example, include control users who **would have** been eligible for the widget under the same pre-treatment condition, not only treatment users who saw it. Microsoft Research discusses this counterfactual trigger and warns that a faulty trigger can exclude people affected by the test. [Patterns of Trustworthy Experimentation](https://www.microsoft.com/en-us/research/articles/patterns-of-trustworthy-experimentation-post-experiment-stage/)

A trigger based on a later user action can itself be changed by treatment. Filtering to people who clicked the new button, for example, answers a different and potentially biased question. An analysis of all assigned users instead estimates the effect of assignment on that population, including users who never encounter the feature; that can dilute the measured effect when few people are reached. Neither population is automatically correct for every decision. State the question before choosing one.

## What to do when counts diverge

First verify the bookkeeping: allocation history, unique-unit definition, event arrival delay, deduplication, and joins. Then locate the first stage at which the split changes. Compare pre-assignment attributes such as platform or region to narrow the investigation, taking care that a large number of exploratory slices can produce coincidences. Look for variant-specific errors and instrument loss; do not simply rebalance the groups or drop a suspect segment because it improves the result.

If the cause is a known, correctable data pipeline error and the missing records can be recovered, rebuild the analysis and recheck the populations. If affected users cannot be recovered or the selection mechanism remains unclear, treat the lift as inconclusive and consider a new run after fixing instrumentation. A persistent SRM is a reason to question a decision, not a reason to guess a correction factor. [Statsig: Managing SRM](https://docs.statsig.com/experiments/monitoring/srm)

The reverse is also true: a 50/50 observed split is not proof of unbiased measurement. Both groups can lose the same number of users for different reasons, or a metric can be logged incorrectly without changing exposure counts. Check event semantics and metric completeness as well as the ratio.

## References

- Microsoft Research, [Diagnosing Sample Ratio Mismatch in Online Controlled Experiments](https://exp-platform.com/Documents/2019_KDDFabijanGupchupFuptaOmhoverVermeerDmitriev.pdf)
- Microsoft Research, [Alerting in Microsoft's Experimentation Platform](https://www.microsoft.com/en-us/research/articles/alerting-in-microsofts-experimentation-platform-exp/)
- Microsoft Research, [Patterns of Trustworthy Experimentation: Post-Experiment Stage](https://www.microsoft.com/en-us/research/articles/patterns-of-trustworthy-experimentation-post-experiment-stage/)
- Statsig, [Managing SRM](https://docs.statsig.com/experiments/monitoring/srm)

## Final Take

Randomization gives an experiment a defensible starting population. The analysis earns its conclusion only if it can explain who remained in that population and who did not.

## Changelog

- 2026-12-26: Initial publish.
