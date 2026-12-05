---
title: "Reduce Third Party Scripts on Content Sites"
description: "Find which external scripts actually cost the reader, remove the ones that do not earn their place, and isolate the rest."
pubDate: 2026-06-07
modDate: 2026-12-04
author: "Jun Yang"
category: "Web Performance"
articleType: "troubleshooting"
tags: ["Web Performance", "PageSpeedLab.io"]
draft: false
seoTitle: "Reduce Third Party Scripts on Content Sites"
seoDescription: "Find which external scripts actually cost the reader, remove the ones that do not earn their place, and isolate the rest."
---

## The symptom

The site's own JavaScript is minimal, and the page still takes three seconds to become interactive. The network panel shows requests to four origins that are not yours, and none of them look large individually.

Third-party cost is not proportional to file size. A 12 KB script that runs synchronously on the main thread can cost more than a 200 KB image.

## Inventory what is actually loading

Start with the complete list, not the ones you remember adding.

```bash
grep -rhoE 'src="https://[^"]+"' dist --include="*.html" | sort | uniq -c | sort -rn
```

The count column matters: a script loaded on every page costs more than one loaded on a single template. A consent manager on all pages is a different decision from an embed on one article.

Then check which of those block rendering:

```bash
grep -rhoE '<script[^>]*src="https://[^"]+"[^>]*>' dist --include="*.html" | grep -v "defer\|async" | head
```

Any output is a synchronous third-party script, which means the parser waits for it.

## Classify by what the page loses without it

Three categories, and the classification decides the action.

**Essential.** Something the site does not function without. Rare on a content site — a payment form on a product page, an authentication widget on an account page. If it is essential on an article page, that is a design problem.

**Valuable.** Analytics, if you actually read it. A comment system, if comments are part of the product. These stay, but should be deferred and isolated.

**Decorative.** Chat widgets, social share counters, heat maps that nobody reviews, A/B testing tools running an experiment that ended. These should be removed.

The test for the third category: name the decision this script changed in the last six months. If there is no answer, it is decorative.

## Remove before optimizing

Deleting a script is faster and more effective than any loading strategy. Two common candidates deserve specific mention.

A social share widget that loads a script from each network to render a counter. The share links work without the script; only the counts disappear.

A chat widget that loads a full application to display a bubble. If nobody staffs the chat, the bubble is a cost with no benefit.

```bash
# Find what a removed script was responsible for
grep -rn "widget\|embed\|share" src/components src/layouts | head -10
```

## Check whether the script loads on article pages at all

A third-party script that loads only on the homepage costs less than one in the shared layout. The distinction is easy to check and often surprising.

```bash
for f in dist/index.html dist/blog/example/index.html; do
  echo "== $f"
  grep -oE 'src="https://[^"]+"' "$f" | sort -u
done
```

If the article page shows the same list as the homepage, the script is in the layout and every article pays for it. Moving the import into the specific page template that needs it removes the cost from the rest of the site in one edit.

## Defer what remains

A script that must load should not block the parser and should not run before it is needed.

```html
<script src="https://example.com/analytics.js" defer></script>
```

`defer` downloads in parallel and executes after parsing, in order. `async` executes as soon as it arrives, which is fine for an independent script and wrong for one that depends on the DOM.

For anything below the fold or behind an interaction, load on demand:

```js
const loadChat = () => import("https://example.com/chat.js");
document.querySelector("#chat-trigger")?.addEventListener("click", loadChat, { once: true });
```

## Isolate what cannot be removed

Some third parties inject their own styles or global handlers. Containing them limits the damage.

An iframe isolates completely: the script runs in its own document, with its own main thread. The cost is layout and communication complexity, which is acceptable for an embed that must exist.

```html
<iframe src="https://example.com/embed" loading="lazy" width="600" height="400" title="Embedded content"></iframe>
```

`loading="lazy"` on an iframe is well supported and defers the entire third-party load until the element approaches the viewport.

## Check the cost after a year, not only at launch

Third-party scripts accumulate. A widget added for one campaign stays after the campaign, and a tracking script added for a test stays after the test. The inventory you took at launch is not the inventory you have now.

Run the inventory check on a schedule — quarterly is enough — and compare it against the previous list. Any script that appeared without a corresponding decision is a candidate for removal.

The same check catches the scripts that changed on their own: a vendor that added a dependency, a tag manager that gained a container, a consent tool that started loading a second library.

## Measure the actual cost per script

Blocking status and file size are proxies. The direct measurement is main-thread time, and it is available in a lab run.

```bash
npx lighthouse https://example.com/blog/example/ --only-categories=performance \
  --output=json --output-path=/tmp/lh.json
python3 -c "
import json
d=json.load(open('/tmp/lh.json'))['audits']['third-party-summary']
for item in d.get('details',{}).get('items',[]):
    print(round(item['blockingTime']), 'ms blocking |', item['entity']['text'])
"
```

The blocking time column ranks the scripts by the metric that matters. A script with 300 ms of blocking time is the one to remove first, regardless of its size.

<figure class="evidence-figure"><img src="/images/evidence/reduce-third-party-scripts/evidence.png" alt="Network and timing measurements for third-party script cost"><figcaption>Recorded measurement for this site. Third-party cost is measured in main-thread blocking time rather than transfer size, because a small synchronous script can cost more than a large image.</figcaption></figure>

## Verification

After removing or deferring a script, confirm three things. The request is gone from the network panel or now arrives after parsing. The feature the script provided still works, or its loss is accepted and documented. And the blocking-time total for the page fell by a measurable amount.

Then confirm the page still renders correctly with the script blocked entirely. That is what a reader with an aggressive blocker experiences, and it should be the same page minus the widget.

## Limitations and recommendation

Not all third-party cost is removable. Analytics has value if you read it; a comment system may be part of the product. The decision is not "remove everything" but "keep only what earns its cost."

The recommendation is to inventory, classify, and remove before optimizing. Most content sites can delete two scripts outright, and that produces more improvement than deferring six.

Continue with [setting a JavaScript budget](/blog/javascript-budget-static-site/) and [the website speed audit checklist](/blog/website-speed-audit-checklist/).
