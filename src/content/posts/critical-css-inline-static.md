---
title: "Inline Critical CSS on a Static Site"
description: "When inlining the above-the-fold CSS helps, when it makes things worse, and how to keep the inlined block from drifting away from the stylesheet it was extracted from."
pubDate: 2026-12-05
modDate: 2026-12-05
author: "Jun Yang"
category: "Web Performance"
articleType: "tutorial"
tags: ["Web Performance", "Static Publishing"]
draft: false
seoTitle: "Inline Critical CSS on a Static Site"
seoDescription: "When inlining the above-the-fold CSS helps, when it makes things worse, and how to keep the inlined block from drifting away from the stylesheet it was extracted from."
---

```bash
find dist -name "*.html" | wc -l && find dist -name "*.css" | wc -l
```

<figure class="evidence-figure"><img src="/images/evidence/critical-css-inline-static/evidence.png" alt="Terminal output counting generated HTML pages and stylesheets" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. The ratio between pages and stylesheets decides whether inlining is a per-template job or a per-page one.</figcaption></figure>

A stylesheet in the head blocks rendering. The browser will not paint until it has fetched and parsed the file, which means one network round trip stands between the visitor and any visible content.

Inlining the CSS needed for the first screen removes that round trip. It also duplicates CSS into every HTML document, and that duplication is where most implementations go wrong.

## What inlining actually buys

The benefit is one round trip, not a faster stylesheet. On a fast connection that is tens of milliseconds; on a slow mobile connection it can be several hundred, because the CSS request competes with the HTML for bandwidth and connection slots.

The cost is bytes. A page that inlines 14 KB of CSS and also loads the full stylesheet sends the same rules twice. Across a hundred pages, the duplication is measured in megabytes of transfer that the visitor never benefits from.

The trade is worth it when the inlined block is small and the page is the entry point. It is not worth it when the block grows to cover half the stylesheet, which happens when the extraction is done by a tool with a wide viewport definition.

## Measure the block before choosing

Two numbers decide the approach: the size of the CSS needed for the first screen, and the number of distinct templates.

A site with three templates and a 6 KB critical block is a good candidate. The block is generated once per template, cached with the build, and the duplication is bounded.

A site with forty templates and a 20 KB block is not. The build produces forty variants, none of which can be reviewed by hand, and the total inlined bytes exceed the stylesheet they replace.

```bash
gzip -c dist/_astro/*.css 2>/dev/null | wc -c
```

The compressed size is the number that matters for transfer, because the HTML response is compressed too. A 40 KB stylesheet that gzips to 8 KB is a different proposition from one that gzips to 30 KB.

## Keep the inline block generated, never hand-written

The failure mode that appears six months in is a hand-maintained inline block that no longer matches the stylesheet. A class is renamed, the inline copy keeps the old rule, and the first screen renders with a stale style that nobody sees locally because the browser applies the stylesheet afterwards.

Two mechanisms prevent it. A build step that extracts the block from the compiled CSS, so the two are always the same source. Or a lint rule that fails the build when the inline block contains a selector that does not exist in the stylesheet.

The first is better because it removes the possibility rather than detecting it. Most static site setups have a plugin for this; the plugin is worth using even if it adds a dependency, because the alternative is a manual step that will be skipped.

## Load the full stylesheet without blocking

Once the critical block is inline, the rest of the CSS still has to load. The default `<link rel="stylesheet">` blocks rendering again, which defeats the purpose.

Two patterns work. `media="print"` with an `onload` swap is the older trick: the browser fetches the file without blocking, then the handler flips the media attribute. `<link rel="preload" as="style">` plus an `onload` that promotes it to a stylesheet is the modern equivalent.

Both need a `<noscript>` fallback with a normal stylesheet link, or the page renders unstyled when scripting is disabled. That fallback is not optional; a site that depends on JavaScript to apply its CSS is a site that breaks for a small but real share of visitors.

## What inlining does not fix

Inlining removes a blocking request. It does not reduce the cost of the CSS itself: selector matching, layout, and paint all still happen.

A page with 4,000 rules and a deep selector graph will be slow regardless of how the CSS arrived. The fix there is deleting rules, not moving them into the HTML. The same applies to a stylesheet that is inlined and still blocks layout through sheer rule count: the request was never the bottleneck.

It also does not help a page whose LCP element is an image. The render is unblocked earlier, but the image still has to arrive, and that is a separate optimisation with its own budget. Treating the two as one change is how a site ends up with an inlined block that made no measurable difference.

## Verification

Check four things after inlining.

The first screen renders with the inline block alone, confirmed by disabling the stylesheet request in a browser. The inline block is under the size budget you set. The full stylesheet still loads, and the page does not shift when it applies. And the total HTML size has not grown past the point where the round trip saved is worth the bytes added.

```bash
curl -s https://example.com/ | wc -c
```

Compare that number with the size before inlining. An increase larger than the compressed stylesheet means the block is duplicating more than it saves.

## Limitations and recommendation

This guide covers critical CSS for a static multi-page site. It does not cover single-page applications, where the critical block is a shell rather than a page, or per-route code splitting, which is a different mechanism.

The recommendation is to inline only when the block is small and generated, load the remainder without blocking, and keep a `<noscript>` fallback. A hand-maintained inline block is a bug with a delay fuse.

Continue with [render-blocking resources](/blog/render-blocking-css-js/) and the [performance checklist](/blog/astro-performance-checklist/).
