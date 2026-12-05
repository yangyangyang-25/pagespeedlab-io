---
title: "Font Loading Performance for Blog Templates"
description: "Measure font payload, choose between system and web fonts, and control swap, subsetting, and preload without causing layout shift."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Web Performance"
articleType: "tutorial"
tags: ["Web Performance", "PageSpeedLab.io"]
draft: false
seoTitle: "Font Loading Performance for Blog Templates"
seoDescription: "Measure font payload, choose between system and web fonts, and control swap, subsetting, and preload without causing layout shift."
---

Fonts are the quiet cost on content sites. Nobody notices a 180 KB font payload the way they notice a 180 KB hero image, and yet the font is on every page while the hero is on one.

This tutorial measures the font payload, walks through the three decisions that determine its cost, and verifies the result without introducing layout shift.

## Prerequisites

- A built site you can inspect
- Access to the font files being served
- A way to test on a throttled connection

## Measure what is actually loaded

Start with the files, not the CSS.

```bash
npm run build
grep -o 'url([^)]*woff2[^)]*)' dist/_astro/*.css | sort -u
du -ch dist/_astro/*.woff2 2>/dev/null | tail -1
```

Two numbers matter: how many font files are served, and their total size. A single weight of a text face is 15 to 30 KB as a Latin subset; a family with regular, italic, medium, and bold can exceed 150 KB.

Then check which of those files the first screen actually needs:

```bash
grep -o 'preload[^>]*woff2' dist/index.html
```

A preload for a font that is not used above the fold competes with the LCP image for bandwidth, which makes the page slower rather than faster.

## Decide whether you need a webfont at all

The cheapest font is the one you do not load. A system stack renders instantly, costs zero bytes, and looks familiar to readers on every platform.

```css
body {
  font-family: ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto,
    "Helvetica Neue", Arial, sans-serif;
}
```

The trade-off is visual identity: a system stack looks like the operating system, which is fine for documentation and less fine for a publication that wants a distinct voice.

The middle option that most content sites should take: system stack for body text, one webfont for headings only. Headings are short, so a subset is small, and they appear above the fold where the identity matters.

## Subset before you compress

A full font file includes glyphs for languages the site does not publish in. Subsetting removes them.

```bash
# Using pyftsubset from fonttools
pyftsubset Inter-Regular.ttf \
  --unicodes="U+0000-00FF,U+2000-206F,U+2190-21BB" \
  --flavor=woff2 \
  --output-file=inter-latin.woff2
ls -lh inter-latin.woff2
```

The range above covers Latin plus common punctuation and arrows. A file that was 120 KB often becomes 18 KB, which is a larger saving than any compression setting.

Be careful with the unicode range you declare in `@font-face`. If the CSS claims a wider range than the file contains, the browser will use the font for characters it does not have and render fallback glyphs mid-word.

## Self-host rather than rely on a font CDN

A third-party font stylesheet adds a DNS lookup, a TLS handshake, and a blocking request to another origin before the font file itself is requested. That is three round trips where self-hosting needs one.

Self-hosting also removes a dependency that can change without your knowledge, and it lets you set cache headers that match the rest of your assets. The cost is that you own the licensing and the subsetting, which is a small amount of work done once.

If you must use a hosted font service, load the stylesheet asynchronously and accept a flash of fallback text. Blocking render for a font is the worse trade.

## Choose the right font-display value per role

`font-display` decides what happens while the font loads. The values have different costs.

| Value | Behaviour | Use for |
| --- | --- | --- |
| `swap` | Fallback shown immediately, swapped when ready | Body text |
| `optional` | Fallback used if font is slow | Headings above the fold |
| `block` | Invisible text up to 3s | Nothing on a content site |
| `fallback` | Short block, then fallback | A compromise, rarely optimal |

`swap` causes a visible reflow when the font arrives, which contributes to CLS. `optional` avoids the reflow entirely by giving the font a very short window and keeping the fallback if it misses — the reader may never see the webfont on a slow connection, which is an acceptable outcome for a heading.

Never use `block` on a content site. Three seconds of invisible text is the worst possible experience and it directly harms LCP when the LCP element is text.

## Reduce the shift when swapping

If you use `swap`, the reflow is proportional to the difference in metrics between the fallback and the webfont. Two techniques reduce it.

Pick a fallback with similar metrics. For many webfonts there is a system font that is close in x-height and width.

Or adjust the fallback's metrics explicitly:

```css
@font-face {
  font-family: "Inter Fallback";
  src: local("Arial");
  size-adjust: 107%;
  ascent-override: 90%;
  descent-override: 22%;
}
```

The percentages come from comparing the two fonts' metrics; browser devtools will compute them for you when you inspect a font swap. This is the technique that lets `swap` behave almost like `optional` for CLS purposes.

## Verify on a throttled connection

A font optimization that only helps on a fast connection is not an optimization for most readers.

```bash
# Count font requests and their transfer size from the served page
curl -s https://example.com/blog/example/ | grep -o 'woff2' | wc -l
curl -sI https://example.com/_astro/inter-latin.abc123.woff2 | grep -i "content-length"
```

Then load the page with network throttling set to Slow 4G and watch the first render. Text should appear before the font arrives; if the page is blank until the font loads, `font-display` is missing or set to `block`.

<figure class="evidence-figure"><img src="/images/evidence/font-loading-performance/evidence.png" alt="Build output showing emitted font files and their references in CSS"><figcaption>Recorded build for this site. Font files appear in the build output alongside the CSS that references them, so the payload can be counted before deployment rather than estimated from the design file.</figcaption></figure>

## Verification

Confirm four things after a change. The number of font files served matches the number of weights the design actually uses. The total font payload is under your budget. Text is visible before the font arrives on a throttled connection. And CLS measured in the lab does not increase after enabling `swap`.

If CLS rises, the fallback metrics are too different from the webfont; apply `size-adjust` before accepting the change.

## Limitations and recommendation

Font optimization has a ceiling. Once the payload is small and text renders early, further work produces no measurable improvement, and the remaining cost is the font itself.

The recommendation is to use a system stack for body text and at most one subset webfont for headings, with `optional` on the heading face and `swap` plus metric-adjusted fallback on anything else. That combination is usually under 25 KB and produces no visible shift.

Continue with [auditing Core Web Vitals](/blog/core-web-vitals-audit/) and [fixing CLS in blog layouts](/blog/fix-cls-blog-layout/).
