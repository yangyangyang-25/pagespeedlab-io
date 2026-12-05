---
title: "Finding Render-Blocking Resources"
description: "How to identify the CSS and JavaScript that delays first paint, why the network waterfall hides the real culprit, and the three fixes that work on a static site."
pubDate: 2026-12-05
modDate: 2026-12-05
author: "Jun Yang"
category: "Web Performance"
articleType: "tutorial"
tags: ["Web Performance"]
draft: false
seoTitle: "Finding Render-Blocking Resources"
seoDescription: "How to identify the CSS and JavaScript that delays first paint, why the network waterfall hides the real culprit, and the three fixes that work on a static site."
---

```bash
grep -c '<script' dist/index.html && grep -c 'rel="stylesheet"' dist/index.html
```

<figure class="evidence-figure"><img src="/images/evidence/render-blocking-css-js/evidence.png" alt="Terminal output counting script tags and stylesheet links in the built homepage" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. The counts are a first estimate of blocking work: every synchronous script in the head is a stop before first paint.</figcaption></figure>

Render-blocking resources are the CSS and JavaScript the browser must download and execute before it can paint anything. They are the reason a page with a fast server can still show a blank screen for a second.

The difficulty is not fixing them; it is finding them. The network waterfall shows every request, and the blocking ones are not visually distinguished from the rest.

## What actually blocks

In the head, a `<link rel="stylesheet">` blocks rendering. A `<script>` without `async` or `defer` blocks both parsing and rendering, because the browser must execute it before continuing.

Everything else is non-blocking by default. Images, fonts, and `async` scripts delay paint only if the page is waiting on them for layout, which is a different problem with a different fix, and conflating the two leads to compressing images when the real cost is a synchronous script in the head.

That gives a short list to audit: stylesheet links, synchronous scripts, and any `@import` inside a stylesheet, which creates a second blocking request that is easy to miss because it does not appear in the HTML.

## Read the waterfall with a question

A waterfall answers "what happened when", not "what blocked the paint". Reading it without a question produces a list of slow requests rather than a cause.

The question to ask: what is the last request that finished before the first paint? That resource, and anything it depended on, is on the critical path. Everything that finished after first paint did not block it.

In practice, the first paint usually lands shortly after the main stylesheet completes. If a script finished before it, the script is also on the path, because parsing stopped for it.

## Count what the HTML asks for

A static page can be audited from its source before any measurement.

```bash
grep -o '<script[^>]*src="[^"]*"' dist/index.html
grep -o 'rel="stylesheet"[^>]*' dist/index.html
```

The first command lists the external scripts in document order. Any of them without `defer` or `async` blocks parsing, and a blocking script before the stylesheet delays everything after it.

The second lists stylesheets. More than one is usually a sign that a component imported its own CSS and the bundler emitted a separate file rather than merging it.

A third check is worth running once: search the compiled CSS for `@import`. An import inside a stylesheet creates a blocking request that never appears in the HTML, so the page looks like it has one stylesheet and behaves like it has three.

## Fix one: defer the scripts

`defer` downloads in parallel and executes after parsing, in document order. For a script that needs the DOM, it is almost always the correct attribute.

`async` downloads in parallel and executes as soon as it arrives, which means order is not guaranteed. That is right for an independent script such as analytics, and wrong for anything that depends on another script.

For Astro, the equivalent is an island with `client:visible` or `client:idle`, which loads the component's JavaScript after the page is interactive rather than before.

## Fix two: split the stylesheet

A single stylesheet containing every rule for every template is the most common cause of a large blocking request. The homepage downloads the styles for the documentation page it will never show.

Two approaches reduce it. Per-template stylesheets, so each page loads only what it uses, at the cost of more requests and a cache that fragments. Or a critical block inlined in the head plus the full stylesheet loaded without blocking, which keeps one cacheable file.

The first is simpler and works well for a site with a handful of distinct layouts. The second is better for a site where every page shares most of its CSS, because the shared file stays cached across navigations while the inline block stays small.

## Fix three: remove what nothing uses

The cheapest fix is deletion, and it is usually available. A UI framework imported for two components ships its entire reset and utility set. An icon package imported by name ships every icon if the bundler cannot tree-shake it.

Two checks find the waste. Compare the size of the compiled CSS with the number of distinct selectors used in the HTML. And look for a stylesheet whose selectors do not appear in any page.

A static site has an advantage here: the full set of pages is known at build time, so an unused-selector scan is exact rather than a sample. Run it once per release and treat the number as a budget, the same way you would treat the size of the JavaScript bundle.

## Verification

Check four things after a change.

The first paint happens before any script executes, confirmed in a trace. The number of blocking stylesheets per page is one or zero. No script in the head lacks `defer` or `async`. And the total blocking time drops without the page rendering unstyled at any point.

```bash
curl -s https://example.com/ | grep -c 'script src'
```

A count that includes scripts in the body is fine; the ones that matter are in the head and lack an attribute.

## Limitations and recommendation

This guide covers render-blocking resources on a static multi-page site. It does not cover the main-thread cost of long tasks after first paint, which affects interaction rather than rendering.

The recommendation is to defer every script that does not need to run before paint, keep one blocking stylesheet at most, and delete unused CSS before optimising what remains. Most blocking problems are accumulation, not configuration.

Continue with [critical CSS](/blog/critical-css-inline-static/) and the [JavaScript budget](/blog/javascript-budget-static-site/).
