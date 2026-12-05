---
title: "Website Speed Audit Checklist for Static Sites"
description: "A prioritised speed audit for static sites: transfer size, render-blocking resources, fonts, images, and third-party cost."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Web Performance"
articleType: "pillar"
tags: ["Web Performance", "PageSpeedLab.io"]
draft: false
seoTitle: "Website Speed Audit Checklist for Static Sites"
seoDescription: "A prioritised speed audit for static sites: transfer size, render-blocking resources, fonts, images, and third-party cost."
---

A speed audit that lists forty findings produces zero fixes. The useful version ranks by bytes and by blocking, because on a static site those two account for almost all of the difference between a page that renders in half a second and one that takes three.

This checklist runs in one pass, in this order, and produces a short list of changes with an expected effect.

## Record the baseline before touching anything

Four numbers, taken on the same connection, define the starting point.

```bash
curl -s -o /dev/null -w "html=%{size_download}B ttfb=%{time_starttransfer}s\n" https://example.com/blog/example/
```

Then from the browser's network panel or a lab run: total transfer size, number of requests, number of render-blocking resources, and LCP. Write them down with a date. Without a baseline, every later comparison is a memory.

## Check HTML size first

A text article's HTML should be small. When it is not, the cause is usually inlined CSS, inline SVG icons, or a large JSON blob embedded for a client-side feature.

```bash
curl -s https://example.com/blog/example/ | wc -c
```

Above roughly 60 KB of HTML for an article page, something is being inlined that should be a separate cached file. Astro inlines small stylesheets by design, which is correct for a few kilobytes and wrong for a full design system.

The fix is a build configuration change, not a content change, and it usually recovers more bytes than any image optimization on the page.

## Count render-blocking resources

Every stylesheet and synchronous script in the head must arrive before the first paint.

```bash
curl -s https://example.com/blog/example/ | grep -oE '<(link[^>]*rel="stylesheet"|script[^>]*src)[^>]*>'
```

The target for a static content page is one stylesheet and zero synchronous scripts. Each additional blocking resource adds a round trip, and on a slow connection a round trip is 200 to 600 milliseconds.

Three common causes on content sites: a font loaded via a third-party stylesheet, a CSS framework imported in addition to the site's own, and a script tag placed in the layout head for analytics.

## Measure the font payload

```bash
grep -o 'url([^)]*woff2[^)]*)' dist/_astro/*.css | sort -u | wc -l
du -ch dist/_astro/*.woff2 2>/dev/null | tail -1
```

Two weights and one family is a reasonable budget. Four weights plus italics is 150 to 250 KB, which is larger than every image on a typical article.

The three fixes in order of effect: drop the webfont for body text and use a system stack, subset the remaining font to Latin plus the punctuation you use, and set `font-display: swap` so text renders before the font arrives.

## Measure image bytes per page, not per file

```bash
grep -o '/_astro/[^"]*\.\(webp\|avif\|png\|jpg\)' dist/blog/example/index.html \
  | sort -u | while read -r p; do du -b "dist$p"; done \
  | awk '{s+=$1} END {printf "%.0f KB across images\n", s/1024}'
```

A page with one screenshot should be under 200 KB of images. Above 500 KB, the cause is a hero image at source resolution or a missing `srcset`.

Check the largest single file next. One 800 KB image is a different fix from eight 100 KB images.

## Audit third-party scripts by cost, not by count

A single analytics script can cost more than six small ones, because cost is execution time plus network, not request count.

```bash
curl -s https://example.com/blog/example/ | grep -oE 'src="https://[^"]*"' | grep -v "example.com"
```

For each third-party origin, ask three questions: does it block rendering, does it run on the main thread, and does the page work without it. A script that fails all three should be removed rather than deferred.

The cheapest performance improvement on most content sites is deleting a widget nobody uses.

## Check caching and compression at the edge

```bash
curl -sI https://example.com/_astro/example.abc123.css | grep -iE "cache-control|content-encoding"
curl -sI https://example.com/blog/example/ | grep -iE "cache-control|content-encoding"
```

Hashed assets: `public, max-age=31536000, immutable`. HTML: `public, max-age=0, must-revalidate`. Both compressed. A site serving uncompressed HTML is sending five times the bytes it needs to.

## Audit a template, then audit the outlier

Templates determine the baseline; individual pages determine the tail. Run the audit on one page per template first, then find the heaviest article and audit that separately.

```bash
find dist/blog -name index.html -exec du -b {} + | sort -rn | head -5
```

The top of that list is where a single oversized image or an embedded iframe lives. Fixing it improves one page; fixing the template improves every page. Both are worth doing, and they are different jobs.

Do not average the two. A site with a fast template and one 6 MB article has a template that is fine and an article that is broken.

## Check the 404 and redirect paths too

A speed audit usually measures pages that work. The paths that fail have their own cost: a 404 page that loads a full template, a redirect chain with two hops, and an error page that pulls in analytics.

```bash
curl -s -o /dev/null -w "404: %{http_code} %{time_total}s %{size_download}B\n" https://example.com/does-not-exist/
curl -sI https://example.com/blog/old-slug/ | grep -iE "^(HTTP|location)"
```

A 404 that transfers 80 KB is a page that a crawler will fetch and a reader will leave. A redirect chain that takes two hops adds a round trip to every legacy URL, and legacy URLs are exactly what search engines keep requesting after a consolidation.

## Record the audit date

An audit without a date is an opinion. Six months later the numbers are meaningless because the platform, the dependencies, and the content have all changed.

Put the date and the four baseline numbers at the top of the audit document, and keep the previous audit next to it. The comparison between two dated audits is what reveals slow drift that no single run flags.

## The audit summary

| Area | Budget | Typical finding |
| --- | --- | --- |
| HTML size | under 60 KB | Inlined design system |
| Blocking resources | 1 stylesheet, 0 scripts | Third-party font CSS |
| Fonts | 2 files, under 80 KB | Four weights |
| Images per page | under 200 KB | Hero at source size |
| Third parties | none blocking | Chat widget |
| Compression | brotli | gzip only or none |

Work top to bottom. The first four rows account for most of the measurable improvement, and each is verifiable in the built output.

<figure class="evidence-figure"><img src="/images/evidence/website-speed-audit-checklist/evidence.png" alt="Build and transfer measurements collected during a static site speed audit"><figcaption>Recorded measurements for this site. The audit reads the built output and the served headers, so its findings describe what a visitor downloads rather than what the source repository contains.</figcaption></figure>

## Compare against a peer only for shape, not for numbers

Comparing your page to a competitor's is useful for one thing: seeing which resource categories they spend bytes on. It is misleading for everything else, because their audience, content type, and hosting differ.

If you do compare, compare the shape — HTML, CSS, fonts, images, scripts as a proportion of total. A page that spends 60 percent of its bytes on fonts is unusual regardless of whose page it is. A page that spends 60 percent on images is normal for a photo-heavy article and suspicious for a text tutorial.

Do not copy a competitor's total byte count as a target. Their page may be faster because it has less content, not because it is better engineered.

## Re-audit after the template changes

A template change invalidates the previous audit for every page it renders. Re-run the four baseline measurements on one page per changed template, and compare against the stored numbers rather than against memory.

## Verification

Re-run the four baseline measurements after the changes and compare. Confirm each change is visible in the output: fewer blocking tags in the HTML, a smaller font payload, fewer bytes of images on the page.

Then test on a throttled connection rather than a fast one. Improvements that only appear on a fast connection are improvements to a condition your readers may not have.

## Limitations and recommendation

Byte and blocking counts do not capture perceived performance. A page that renders instantly but puts the article below a full-screen hero feels slower than a heavier page that shows text immediately. That is a layout judgment, and this audit does not measure it.

The recommendation is to run this audit once per template, not once per page, and to convert the budgets into build checks. The audit finds the problem; only a check keeps it fixed.

Continue with [setting a JavaScript budget](/blog/javascript-budget-static-site/) and [reducing third-party scripts](/blog/reduce-third-party-scripts/).
