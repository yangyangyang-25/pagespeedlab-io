---
title: "Create a Performance Changelog for Site Updates"
description: "Record what changed, what was measured, and what happened next so performance work can be evaluated instead of assumed."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Monitoring"
articleType: "tutorial"
tags: ["Monitoring", "PageSpeedLab.io"]
draft: false
seoTitle: "Create a Performance Changelog for Site Updates"
seoDescription: "Record what changed, what was measured, and what happened next so performance work can be evaluated instead of assumed."
---

Most performance work is unfalsifiable. Someone makes a change, the site feels faster, and nobody records a number. Three months later the page is slow again and there is no way to tell which change helped and which was noise.

A performance changelog fixes that with a file in the repository and a fixed set of fields. It costs two minutes per change and it is the difference between a practice and a ritual.

## Prerequisites

- A build you can measure
- A place to keep a plain text log, preferably in the repository
- One measurement method used consistently

## Choose four metrics and never change them

A changelog is only comparable if the measurements are. Pick four and treat them as a schema.

| Metric | How measured | Why |
| --- | --- | --- |
| HTML transfer size | `curl` against production | Catches template bloat |
| Total image bytes on the heaviest page | Build output | Catches the largest asset |
| Blocking resources | Count of stylesheet and script tags | Catches third parties |
| LCP (lab, mobile, throttled) | Same tool, same settings | Catches render delay |

The specific numbers matter less than their consistency. A changelog that switches tools halfway is two datasets pretending to be one.

## Record the entry before deploying

Writing the entry before the change forces you to state the hypothesis. Writing it after invites you to describe the outcome as the intention.

```markdown
## 2026-12-04 — subset heading font

- Change: replaced full Inter woff2 with Latin subset, headings only
- Hypothesis: font payload falls from 186 KB to under 25 KB, LCP improves 200-400 ms on mobile
- Measured before: html 38 KB, images 142 KB, blocking 1 css + 0 js, LCP 2.9s
- Deployed: commit 8520dcc
- Measured after (lab, same settings): html 38 KB, images 142 KB, blocking 1 css + 0 js, LCP 2.4s
- Field check (2026-12-18): p75 mobile LCP 2.6s, down from 3.1s
- Verdict: keep. The subset was the cause; the fallback metric adjustment contributed the rest.
```

Six fields: what changed, the hypothesis, the baseline, the deploy reference, the immediate measurement, and the delayed field check. The last two are what turn an entry into evidence.

## Keep the entry short enough to actually write

The failure mode of a changelog is ambition. A template with twelve fields and a narrative section will be filled in twice and then abandoned.

Six lines is enough. What changed, what you expected, what you measured before, the commit, what you measured after, and the verdict. If a change needs more explanation than that, the explanation belongs in the pull request, not in the log.

The same applies to frequency. Logging every commit produces a log nobody reads; logging every change that touches HTML size, fonts, images, scripts, or caching produces a log with perhaps two entries a month and every one of them worth reading.

## Separate the lab result from the field result

The lab number is available immediately and is the one that tells you whether the change did what you expected mechanically. The field number arrives weeks later and tells you whether readers noticed.

Keeping them in separate lines prevents the common mistake of treating an immediate lab improvement as a win. A change can improve lab LCP by 400 ms and produce no field movement, which means the lab was measuring a condition the audience does not have.

## Record the changes that made things worse

The most useful entries are the ones that record a regression. A change that was reverted, with the measurement that justified the revert, prevents the same change from being proposed again.

```markdown
## 2026-11-20 — add client-side search to header

- Change: hydrated search box in the shared layout
- Hypothesis: better navigation, negligible cost
- Measured before: blocking 1 css + 0 js, LCP 2.2s
- Measured after: blocking 1 css + 1 js (48 KB), LCP 2.9s on article pages
- Reverted: 2026-11-21, commit 5bb3ac8
- Verdict: do not re-add to the shared layout; scope to /search/ only
```

That entry is worth more than three successful ones, because it encodes a decision that would otherwise be re-litigated.

## Make the measurement reproducible

A measurement that changes with the weather is worse than no measurement, because it produces confident wrong conclusions. Three settings remove most variance.

Use the same tool and version, since audit rules change between releases. Use the same device emulation and throttling profile. And run the measurement three times, taking the median rather than the first result.

```bash
for i in 1 2 3; do
  npx lighthouse https://example.com/blog/example/ --quiet \
    --form-factor=mobile --throttling-method=simulate \
    --output=json --output-path="/tmp/lh-$i.json"
done
python3 -c "
import json, statistics
vals=[json.load(open(f'/tmp/lh-{i}.json'))['audits']['largest-contentful-paint']['numericValue'] for i in (1,2,3)]
print('median LCP', round(statistics.median(vals)), 'ms')
"
```

The median of three is stable enough to compare against a baseline. A single run is not.

## Keep the log in the repository, not in a document

A changelog in a shared document drifts from the code. A changelog in the repository is reviewed with the change and survives the person who wrote it.

```bash
work/perf/changelog.md
```

Keeping it under `work/` rather than `docs/` signals that it is an operational record, not published documentation. It should not be part of the built site.

## Review it quarterly, not continuously

The value of the log appears when you read it as a series. Three questions are answerable from a year of entries:

Which changes produced field movement, and which produced only lab movement?

Is the baseline drifting? A page whose HTML grew from 38 KB to 62 KB over six months is a template problem that no single entry flags.

Are the same regressions recurring? A second entry about a header script means the first revert did not change the practice.

<figure class="evidence-figure"><img src="/images/evidence/performance-changelog/evidence.png" alt="Performance measurements recorded before and after a site change"><figcaption>Recorded measurement for this site. The value of the log comes from repeated measurements under identical conditions; a single entry proves nothing, and a series shows whether the site is drifting.</figcaption></figure>

## Close the loop on entries with no effect

An entry that measured no change is not a failure of the process; it is the process working. Record the verdict as "neutral" rather than deleting the entry, so the same change is not proposed again next quarter under a different name.

## Verification

Confirm the log has an entry for the change you just deployed, with a baseline measured before it and a post-deploy measurement taken under the same conditions.

Then confirm the entry names a commit. An entry that cannot be tied to a specific deploy is a diary, not a record.

## Limitations and recommendation

A changelog does not improve performance. It makes the work evaluable, which is a precondition for improving it deliberately rather than by accident.

The recommendation is to keep the schema to six fields and the measurement to four metrics, and to accept that most entries will say "no measurable change." That outcome is informative: it tells you the change was neutral, which is better than not knowing.

Continue with [using field data to prioritize fixes](/blog/field-data-performance/) and [catching performance regressions before publishing](/blog/catch-performance-regressions/).
