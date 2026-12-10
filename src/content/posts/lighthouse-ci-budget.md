---
title: "Lighthouse CI Budgets That Do Not Get Ignored"
description: "A performance budget fails when it is noisy. How to pick assertions that catch regressions, where to run them, and the two metrics that are not worth gating."
pubDate: 2026-12-10
modDate: 2026-12-10
author: "Jun Yang"
category: "Monitoring"
articleType: "tutorial"
tags: ["Monitoring", "Web Performance"]
draft: false
seoTitle: "Lighthouse CI Budgets That Do Not Get Ignored"
seoDescription: "A performance budget fails when it is noisy. How to pick assertions that catch regressions, where to run them, and the two metrics that are not worth gating."
---

```bash
ls .github/workflows
```

<figure class="evidence-figure"><img src="/images/evidence/lighthouse-ci-budget/evidence.png" alt="Terminal output listing the workflow files available for a CI budget" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. The budget has to run somewhere on every change; the workflow directory is where that decision becomes visible.</figcaption></figure>

A Lighthouse score in a pull request is a number nobody reads after the second week. A budget that fails the build is a different thing: it makes the cost of a regression immediate.

The difference between the two is the assertions. A budget that asserts the overall score fails on changes that do not matter and passes on changes that do, because the score is an average of measurements with different noise levels.

## Assert on what you control

Three quantities are stable enough to gate.

**Total transfer size** for the page, which changes only when something is added. **The size of the largest JavaScript bundle**, which is a direct measure of what a change cost. And **the number of requests**, which catches a dependency that pulled in a dozen files.

Those are deterministic. The same commit produces the same numbers, which is what makes a failure actionable rather than a coin flip.

Timing metrics are a different matter. LCP and TBT vary with the runner's load, and a budget on them fails intermittently, which trains the team to ignore the check.

## Timing metrics belong in a trend, not a gate

LCP is the metric that matters and the one least suited to a hard threshold in CI. The same build can produce 1.2 seconds and 2.4 seconds on the same runner ten minutes apart.

Two uses are defensible. A very loose ceiling, set at twice the expected value, catches a catastrophic regression without failing on noise. And a stored trend that shows the direction over weeks, which is where a slow drift is visible.

The strict budget belongs on sizes, because sizes are the cause. A page that grows by 300 kilobytes of JavaScript will show up in LCP within a release or two, and the size check fails first and more clearly.

## Run on a built artifact, not a dev server

A budget measured against a development server measures the wrong thing: unbundled modules, no compression, and a different HTML structure.

The workflow should build, serve the output directory, and run the audit against that server. That is the artefact that will be deployed, and it is the only measurement that predicts production.

Serving the output is one command in most setups. The important part is that the server is static and the URLs match production, including trailing slashes.

## Fail on the diff, not the absolute

An absolute budget on a site that already exceeds it produces a permanently red check, which is the same as no check.

Two ways to avoid it. Set the threshold just above the current value and lower it after a cleanup. Or compare against the base branch and fail only when the number increased by more than a margin.

The second is more work and more useful: it lets a large site adopt a budget without a cleanup project first, and it fails only on regressions.

## Keep the report where it can be read

A budget that fails without an explanation produces a revert rather than a fix. The output should name the page, the metric, the previous value, and the new one.

Storing the report as an artefact is enough. Publishing a comment on the pull request is better, because the number appears where the decision is being made.

The failure to avoid is a check that says "performance budget exceeded" with no detail, which is indistinguishable from a flaky test.

## Keep the budget small enough to trust

A configuration with thirty assertions is a configuration nobody maintains. The first time one fails for a reason the team disagrees with, the whole check gets disabled.

Three or four assertions, chosen for stability, survive longer than a comprehensive set. Each one should be explainable in a sentence: this is the size of the JavaScript we ship, and it must not grow by more than ten percent.

The number matters less than the direction. A budget that is slightly too loose still catches a dependency that doubles the bundle, which is the regression that actually happens.

## What a budget cannot catch

It cannot catch a regression on a page it does not audit. A budget that checks the homepage misses the article template, which is the page most visitors see.

It cannot catch a slow third-party script that loads after the audit window. And it cannot catch a layout shift caused by a font that loads late on a slow connection.

Those need field data, which is why a budget complements monitoring rather than replacing it.

## Verification

Check four things after adding the budget.

The check runs against the built output rather than a dev server. A deliberate 100-kilobyte addition fails the build with a message naming the page and the metric. The threshold is close enough to the current value to be meaningful. And the report is available where a reviewer will see it.

```bash
du -sh dist | cut -f1
```

That number is the crudest budget of all, and it is worth printing in the log even if nothing gates on it.

## Limitations and recommendation

This guide covers Lighthouse CI budgets for a static site. It does not cover the runner variance in detail, or the setup of a performance dashboard across branches.

The recommendation is to gate on sizes and request counts, keep timing metrics as a loose ceiling and a trend, and fail on the diff rather than the absolute. A budget that fails intermittently is worse than no budget.

Continue with [catching performance regressions](/blog/catch-performance-regressions/) and [field data](/blog/field-data-performance/).
