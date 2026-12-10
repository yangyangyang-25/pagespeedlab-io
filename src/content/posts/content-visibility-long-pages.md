---
title: "Using content-visibility on Long Pages"
description: "content-visibility skips rendering for off-screen content. What it actually saves, the scrollbar problem it creates, and the pages where it makes things worse."
pubDate: 2026-12-10
modDate: 2026-12-10
author: "Jun Yang"
category: "Web Performance"
articleType: "tutorial"
tags: ["Web Performance"]
draft: false
seoTitle: "Using content-visibility on Long Pages"
seoDescription: "content-visibility skips rendering for off-screen content. What it actually saves, the scrollbar problem it creates, and the pages where it makes things worse."
---

```bash
find dist -name "*.html" | wc -l
```

<figure class="evidence-figure"><img src="/images/evidence/content-visibility-long-pages/evidence.png" alt="Terminal output counting the built pages that could use the property" width="1400" height="988" /><figcaption>Recorded repository command and output for this site. The property helps pages with many repeated blocks, so the page count is less relevant than the template that repeats.</figcaption></figure>

`content-visibility: auto` tells the browser that a section's contents can be skipped during rendering until they approach the viewport. On a long page with hundreds of elements, it removes work from the initial render.

It is not a free win. It changes layout behaviour in ways that surprise people, and on a page with twenty elements it does nothing except add a property and a placeholder size that may be wrong.

## What it actually skips

Two phases are affected: layout and paint. Style calculation still happens, because the browser needs the computed style to decide the element's size.

That distinction matters. A page whose cost is in style recalculation — thousands of rules, deep selectors — does not benefit much. A page whose cost is in laying out and painting many blocks benefits a lot.

The property is most effective on a page with a repeated structure: a long list, a feed, a documentation page with many sections. Each block can be skipped independently.

## contain-intrinsic-size is not optional

A skipped element has no content, so the browser has no size for it. Without a hint, the element collapses to zero height, the scrollbar jumps as the reader scrolls, and the page length changes as sections render.

`contain-intrinsic-size` supplies the placeholder size.

```css
.card {
  content-visibility: auto;
  contain-intrinsic-size: auto 320px;
}
```

The `auto` keyword lets the browser remember the last rendered size and use it as the estimate, which is better than a fixed value after the first pass. The fallback number is the initial estimate, and it should be close to the average block height rather than the maximum.

Getting this wrong is the most common complaint: the scrollbar thumb jumps while scrolling, which feels worse than the delay the property saved.

## Where it helps and where it hurts

It helps a page with many independent blocks below the fold: an archive, a changelog, a long article with many code samples.

It hurts a page whose sections depend on each other's layout, such as a grid where the height of one cell affects the next row. Skipping the content changes the measured height, and the grid reflows when the section renders.

It also hurts a page where the reader uses find-in-page. Browsers handle this by rendering matched sections, but the behaviour varies, and a search that scrolls to a match in a skipped section can land in the wrong place.

## Measure the effect, not the property

The only way to know whether it helps is a trace before and after, on a throttled CPU.

Two numbers matter: the time to first contentful paint, and the total layout time during the first few seconds. A page that improved the first and worsened the second has moved work rather than removed it, and the move usually shows up later as a stutter while scrolling, which no load metric reports.

A trace also shows whether the skipped sections are actually being skipped. A property applied to an element that is always within the viewport margin does nothing, which is the most common way the change ships without an effect and is declared a success anyway.

## It does nothing without a block to skip

The property applies to an element, and the element has to be tall enough to matter. Applying it to every paragraph produces many small skipped regions and no measurable saving, because the browser's per-element overhead is comparable to the work avoided.

The unit should be a section: a card, a chapter, a list row group. Something that takes real layout work to produce and appears several times down the page.

A useful test is to count the elements the property applies to. Fewer than five on a page is usually not worth the CSS, and more than fifty is a sign the unit is too small to skip anything meaningful.

## The scroll-anchoring interaction

Browsers anchor the scroll position to an element when content above it changes size. A skipped section that renders as the reader scrolls changes the height above the viewport, and the anchor tries to compensate.

The result is a small jump that is hard to attribute, and it usually gets blamed on the scroll position rather than on the property that caused it. `overflow-anchor: none` on the container disables the compensation, which trades the jump for a different one.

The reliable fix is a good `contain-intrinsic-size` estimate, so the height changes little when the section renders. The anchoring behaviour is a symptom of a bad estimate, not a separate problem.

## Verification

Check four things after applying the property.

The scrollbar does not jump while scrolling through the page. A trace shows layout time reduced rather than moved. Find-in-page still locates text in a skipped section. And the page's total height is close to the height without the property.

```bash
grep -c "content-visibility" dist/_astro/*.css 2>/dev/null || echo "not in the built CSS"
```

A zero means the rule was purged, which happens when the selector does not match anything in the scanned content.

## Limitations and recommendation

This guide covers `content-visibility` for long static pages. It does not cover the accessibility tree implications in detail, or the interaction with virtualised lists, which solve the same problem differently.

The recommendation is to apply it to repeated blocks below the fold, always pair it with `contain-intrinsic-size`, and measure with a trace. A property that moves work without removing it is not an optimisation.

Continue with [render-blocking resources](/blog/render-blocking-css-js/) and [the static site waterfall](/blog/static-site-waterfall-analysis/).
