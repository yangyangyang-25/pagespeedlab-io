---
title: "Astro Performance Checklist for Content Sites"
description: "A build-time and runtime checklist for Astro content sites: what to measure, what to fix first, and which defaults are already correct."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Static Publishing"
articleType: "pillar"
tags: ["Static Publishing", "PageSpeedLab.io"]
draft: false
seoTitle: "Astro Performance Checklist for Content Sites"
seoDescription: "A build-time and runtime checklist for Astro content sites: what to measure, what to fix first, and which defaults are already correct."
---

Astro is fast by default in a way that makes performance work both easier and harder. Easier because there is no client-side router shipping a framework to every page. Harder because when a page is slow, the cause is almost always something you added rather than something the framework did.

This checklist is ordered by impact per unit of effort on a static content site. Work it top to bottom; most sites find their problem in the first three items.

## Measure the right thing before changing anything

A content site has two performance questions that are often confused. "How fast does the HTML arrive" is a network and hosting question. "How fast does the page become readable" is an HTML, CSS, and image question.

The first number is usually fine on any modern CDN. The second is where sites fail, and it is measured by Largest Contentful Paint rather than by time to first byte.

```bash
# Transfer size and TTFB for the document itself
curl -s -o /dev/null -w "ttfb=%{time_starttransfer}s total=%{time_total}s size=%{size_download}B\n" \
  https://example.com/blog/example-article/
```

If `size_download` for the HTML is above roughly 40 KB, the page is carrying more markup than a text article needs. That is a content and template problem, not a hosting problem.

## Check what the build emits for CSS and JS

Astro inlines small stylesheets and emits hashed bundles for larger ones. Both behaviours are reasonable; the problem is a page that loads a full framework because one component was made interactive.

```bash
npm run build
du -sh dist/_astro/*.css dist/_astro/*.js 2>/dev/null | sort -h | tail -10
grep -o '<script[^>]*src="[^"]*"' dist/blog/example-article/index.html
```

An article page with no interactive component should have zero script tags. If it has one, find the component that added it. The usual suspects are a client-side table of contents, a theme toggle implemented as an island, and an analytics snippet placed in the layout.

Every kilobyte of JavaScript costs parse time before it costs execution time, and parse time on a mid-range phone is several times what it is on a laptop.

## Audit fonts before images

Fonts are the most commonly underestimated cost on content sites. A single weight of a web font is 15 to 40 KB, and a family with four weights plus italics can exceed 200 KB — more than every image on a typical article.

```bash
grep -o 'fonts[^"]*\.woff2' dist/_astro/*.css | sort -u
du -ch dist/_astro/*.woff2 2>/dev/null | tail -1
```

Three decisions reduce this more than any optimization: use a system font stack for body text, self-host any webfont you keep, and subset it to the characters the site actually uses. A Latin-only subset of a display face is often under 20 KB.

`font-display: swap` prevents invisible text during load, at the cost of a visible reflow. For body text that is the right trade. For a headline that appears above the fold, `optional` avoids the swap entirely by using the fallback if the font is not ready.

## Set an image budget and enforce it in the build

Images are usually the largest transfer on an article page, and the easiest to fix because the fix is mechanical.

```bash
# Total image bytes for one page
grep -o '/_astro/[^"]*\.\(webp\|avif\|png\|jpg\)' dist/blog/example-article/index.html \
  | sort -u | xargs -I{} du -b dist{} | awk '{s+=$1} END {print s " bytes"}'
```

A defensible budget for a technical article with one screenshot is 150 KB on mobile and 250 KB on desktop. If the measured number is above that, the cause is one of three things: the image is wider than it needs to be, the format is wrong for the content, or the responsive markup is missing so the browser downloads the largest variant.

## Check the critical path, not the total

Total page weight is a weak metric. What matters is how many resources must arrive before the first screen renders.

```bash
curl -s https://example.com/blog/example-article/ | grep -oE '<(link|script)[^>]*(stylesheet|src)="[^"]*"'
```

A page with one stylesheet and no blocking script renders as soon as the HTML and CSS arrive. A page with three stylesheets, a synchronous script, and a font preload has four round trips before anything is visible.

Move non-critical CSS out of the blocking path, defer scripts, and preload only the font actually used above the fold.

## Verify the server sends the right headers

Performance is partly a hosting configuration question. Two headers matter most for a static site.

```bash
curl -sI https://example.com/_astro/example.abc123.css | grep -i cache-control
curl -sI https://example.com/blog/example-article/ | grep -iE "cache-control|content-encoding"
```

Hashed assets should be `public, max-age=31536000, immutable`. HTML should revalidate. And the response should be compressed — brotli where available. An uncompressed HTML response of 40 KB is 8 KB on the wire with brotli, which is a real improvement on a slow connection.

<figure class="evidence-figure"><img src="/images/evidence/astro-performance-checklist/evidence.png" alt="Astro production build output showing generated pages and asset bundles"><figcaption>Recorded build for this site. The build step is where asset budgets are enforceable: bundle sizes and generated pages are known before deployment, so a regression can fail the pipeline rather than reach a visitor.</figcaption></figure>

## Check the mobile layout before the desktop one

Most content-site performance failures are mobile failures. The desktop page loads on a fast connection with a large screen and looks fine; the mobile page chooses a different image variant, loads the same CSS, and renders on a slower CPU.

Test mobile first, with throttling, and treat a desktop pass as insufficient evidence.

```bash
npx lighthouse https://example.com/blog/example/ --form-factor=mobile --throttling-method=simulate --only-categories=performance --quiet --output=json --output-path=/tmp/m.json
npx lighthouse https://example.com/blog/example/ --form-factor=desktop --only-categories=performance --quiet --output=json --output-path=/tmp/d.json
```

Comparing the two runs tells you whether the problem is device-specific. A 1.4-second gap in LCP between them points at image selection or CPU-bound work; an equal gap points at the network path or the server.

## Do not ship a framework for a table of contents

The most common way a static Astro site becomes slow is a small interactive feature implemented with a framework island. A table of contents that highlights the current section, a theme toggle, a copy button — each can be done in a few lines of vanilla JavaScript, and each can accidentally ship a runtime.

Check what a page actually loads before adding a component:

```bash
grep -o '<script[^>]*src="[^"]*"' dist/blog/example-article/index.html
```

An empty result is the target for an article page. If a component needs interactivity, prefer an inline script under a kilobyte over a hydrated island, and verify the script count did not change.

## Treat the 404 and the redirect chain as pages too

Two paths that never appear in a page audit still cost the reader time: the 404 and the legacy redirect.

A 404 page that loads the full template, the font, and analytics transfers the same bytes as an article and delivers nothing. A redirect chain with two hops adds a round trip to every old URL, and old URLs are what search engines keep requesting after a consolidation.

```bash
curl -s -o /dev/null -w "404 %{http_code} %{size_download}B %{time_total}s\n" https://example.com/missing/
curl -sI https://example.com/blog/old-slug/ | grep -icE "^HTTP"
```

The second command returning more than one `HTTP` line means a chain. Both are cheap to fix and both are invisible in a lab run of the pages you chose to test.

## The checklist in order

| Order | Check | Typical finding | Effort |
| --- | --- | --- | --- |
| 1 | Scripts on article pages | An island added for one component | Low |
| 2 | Font payload | Four weights where one would do | Low |
| 3 | Image bytes per page | Hero image at full resolution | Low |
| 4 | Blocking CSS and JS | Third-party CSS in the head | Medium |
| 5 | Cache headers | HTML cached for a year | Low |
| 6 | Compression | No brotli at the edge | Low |
| 7 | Render-blocking third parties | A chat widget | Medium |

The first three account for most of the measurable improvement on a typical Astro content site, and none of them require changing the framework configuration.

## Verification

Measure one article page before and after each change, using the same connection and the same tool. Record four numbers: HTML transfer size, total image bytes, number of blocking resources, and LCP from a lab run.

Then confirm the change on a second page. A fix that improves one article and not another is usually a template fix that did not reach every template.

## Limitations and recommendation

This checklist optimizes delivery, not perceived speed. A page can hit every budget and still feel slow if the first paragraph is buried under a table of contents, an author box, and a newsletter prompt. That is a layout decision, and no byte budget captures it.

The recommendation is to pick three budgets — HTML size, image bytes, script count — and enforce them in the build. Performance work that depends on someone remembering to check decays immediately; budgets that fail the build do not.

Continue with [auditing Core Web Vitals](/blog/core-web-vitals-audit/) and [reading PageSpeed Insights without chasing the score](/blog/pagespeed-insights-workflow/).
