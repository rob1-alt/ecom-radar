---
title: "Switching Shopify review apps without losing reviews: leaving Yotpo, Loox, Okendo or Avis Vérifiés (December 2026)"
description: "What really transfers (photos, videos, verified badge, Google stars) when you leave Yotpo, Loox, Okendo, Stamped or Avis Vérifiés, and what you pay afterwards. Checked in December 2026."
category: avis-clients
type: Guide
date: 2026-12-19
updated: 2026-12-19
readTime: 8
tools: ["Yotpo", "Judge.me", "Loox", "Okendo", "Stamped", "Avis Vérifiés", "Trusted Shops"]
cited: [0, 0, 0, 0]
sample: false
slug: switch-shopify-review-app-migrate-reviews-yotpo-loox-judge-me
translationOf: changer-app-avis-shopify-migrer-avis-yotpo-loox-judge-me
answer: "Yes, you can switch review apps without losing your reviews, but not everything transfers. Moving to **Judge.me**, reviews from **Yotpo**, **Loox** or **Stamped** can keep verified status if they were synced to Shopify; those from **Okendo** or a spreadsheet arrive unverified and don't feed Google Shopping. Videos don't follow automatically. Export everything before uninstalling: the Yotpo Product Reviews app could no longer be installed from the Shopify App Store in mid-December 2026."
faq:
  - q: "Can you keep the verified badge when switching review apps?"
    a: "Sometimes. Judge.me can verify reviews imported from Loox, Yotpo or Stamped if they are linked, in Shopify metaobjects, to a customer, an order and a product. Reviews imported from Okendo or a spreadsheet stay unverified, according to its help center checked Dec 19, 2026. Loox and Okendo have a verified purchase column in their file templates."
  - q: "Is the Yotpo app still available on Shopify?"
    a: "On Dec 16, 2026, the Yotpo Product Reviews listing said the app is not currently available on the Shopify App Store. Yotpo says its platform and services remain available. We found no public explanation of the removal from Yotpo or Shopify."
  - q: "Will I lose my Google Shopping stars when I migrate?"
    a: "Possibly. At Judge.me, only verified reviews go into the Google Shopping feed, and Google requires at least 50 product reviews. If your reviews arrive unverified, you start from zero for that feed."
  - q: "Can you get your reviews back when leaving Avis Vérifiés?"
    a: "Yes. Skeepers' terms (Annex 1, version 6.0 of May 1, 2025) say you can retrieve your reviews at any time from your back office, and request them after the contract ends, for five years after each review was submitted. The widget, however, must be removed as soon as the contract ends."
---

## What transfers, app by app

Two questions matter: what your current app lets you take out, and what the new one accepts. Here is the way out first.

| App you're leaving | How to export | Photos and videos | What's missing |
| --- | --- | --- | --- |
| **Yotpo** | Manage > Reviews > Export, CSV sent by email (up to 1 hour), including on the Free plan | Links to photos and videos | Q&A; sometimes reviews from the last 24 hours |
| **Loox** | Manage Reviews, separate CSVs for product and store reviews | Not specified in the help center | Not specified in the help center |
| **Okendo** | Settings > Import/Export, link sent by email | Links to photos and videos | Q&A: export from the Growth plan |
| **Judge.me** | Reviews > Export, from the Free plan, 100,000 reviews per file | Photos yes, videos no | Verified status, SKU, order, tags |
| **Stamped** | Dashboard file | Photos not in the file: ask support for a full export | Not checked by us |
| **Avis Vérifiés** | Retrieval from the back office | Not specified in the terms | The widget stops with the contract |

Sources checked Dec 19, 2026: help centers of [Yotpo](https://support.yotpo.com/docs/exporting-reviews-from-yotpo), [Loox](https://help.loox.io/article/21-how-do-i-export-my-reviews), [Okendo](https://support.okendo.io/en/articles/13909417-exporting-data-from-okendo) and [Judge.me](https://judge.me/help/en/articles/8236266-exporting-reviews); for Stamped, [Judge.me's migration guide](https://judge.me/help/en/articles/10837266-migrating-reviews-from-stamped-to-judge-me); for Avis Vérifiés, [Annex 1 of Skeepers' terms (in French)](https://skeepers.io/app/uploads/2025/09/20250501-Annexe-1-Description-des-solutions-V6.0.pdf).

## What is going on with Yotpo in December 2026?

If you're on Yotpo, the question has become urgent. The established facts:

- **Security incident.** In its [official notice](https://www.yotpo.com/blog/notice-of-security-incident.md), updated Dec 14, 2026, Yotpo confirms unauthorized access to data, including data from some customers' stores: names, emails, phone numbers, order and product details, depending on the store. The access is described as contained.
- **Affected stores.** They were sent a notice with a report on Dec 12. Yotpo recommends that all customers rotate their API keys.
- **App unavailable.** The [Yotpo Product Reviews listing](https://apps.shopify.com/yotpo-social-reviews) said on Dec 16 that the app is not available on the App Store. [ProveSource](https://provesrc.com/blog/yotpo-data-breach/) reported the same on Dec 17. No official reason has been given: don't treat the two facts as linked for certain.

Yotpo says its services remain available. If you use it, **don't uninstall the app before exporting your reviews**: you may not be able to reinstall it.

### What about GDPR?

If Yotpo told you your customers' data is involved, your store, as data controller, has to assess the risk. The French regulator, the [CNIL](https://www.cnil.fr/fr/violations-de-donnees-personnelles-les-regles-suivre), requires notification within 72 hours at most when there is a risk to people, informing customers when the risk is high, and an entry in your register in every case. Switching apps doesn't exempt you. This is not legal advice.

## Which app accepts what on import?

| Destination app | "Verified" status of imported reviews | Photos and videos | Limits |
| --- | --- | --- | --- |
| **Judge.me** | Possible from Loox, Yotpo and Stamped (through Shopify). Not from Okendo or a spreadsheet | Photos yes (Yotpo, spreadsheet); videos added by hand | 10 MB per file and a daily cap (Yotpo and Stamped guides) |
| **Loox** (custom file) | `verified_purchase` column | 5 photos per review; no videos | 100,000 reviews per store, 15 MB; no store reviews |
| **Okendo** (import template) | `isVerifiedBuyer` column, "false" by default | Photos and videos by link | Not specified |
| **Yotpo** | Premium and Enterprise; imported as "Anonymous" on other plans | From the Pro plan | 100,000 reviews per import |
| **Trusted Shops** | No: marked "imported" and excluded from the average rating | Not specified | Shown on the profile if 12 months old at most |

Sources checked Dec 19, 2026: [verified reviews at Judge.me](https://judge.me/help/en/articles/8376284-verified-reviews), [Yotpo to Judge.me import](https://judge.me/help/en/articles/10826029-importing-reviews-from-yotpo), [Okendo to Judge.me import](https://judge.me/help/en/articles/11697859-migrating-reviews-from-okendo-to-judge-me), [Loox custom file](https://help.loox.io/article/60-how-do-i-import-reviews-custom-file), [Okendo template](https://support.okendo.io/en/articles/2057320-importing-reviews-using-the-okendo-import-template), [Yotpo import](https://support.yotpo.com/v1/docs/importing-reviews-to-yotpo), [Trusted Shops import](https://help.etrusted.com/hc/en-gb/articles/23970884732434-How-can-I-import-reviews-I-have-collected-from-other-providers-into-eTrusted).

Only tick "verified purchase" for reviews whose purchase you can prove. Presenting a review as checked when it wasn't exposes you: see [what French law requires for customer reviews](/en/reviews/online-reviews-legal-requirements-france-ecommerce/).

## Why do some reviews stay verified and others don't?

Shopify has a shared review format, the ["product review" metaobject](https://shopify.dev/docs/apps/build/metaobjects/standard-review-metaobject), restricted to approved apps. When your old app synced a review there, the new one can find it with its status.

At Judge.me, the review must be linked to a customer, an order and a product. From Yotpo, the "Metaobject handle" column in the CSV is the key: without it, everything arrives unverified. **Don't casually open and clean up that file**, and keep an untouched copy.

Another trap: Judge.me's export doesn't include verified status. The day you leave Judge.me, that file alone won't be enough to prove it.

## What about Google Shopping stars?

At Judge.me, only verified reviews go into the Google Shopping feed, and the count updates weekly. Google requires [at least 50 product reviews](/en/reviews/google-shopping-star-ratings/).

Example: you import 300 reviews, 40 of which are matched as verified. All 300 can show on your store, but only 40 count for the feed: you're 10 short. Check that number **before** switching off the old app.

## What does it cost after the migration?

Monthly prices at 1,000 orders a month, on the first paid plan that covers that volume (Judge.me also has a free plan, without Google Shopping):

| App | Plan | Price per month |
| --- | --- | --- |
| **Judge.me** | Awesome (Google Shopping included) | $15 |
| **Okendo** | Growth, up to 1,500 orders | $119 |
| **Yotpo** | Starter, price at 1,000 orders | $129 |
| **Loox** | Convert: $49.99 + 3 blocks of $50 (Google included) | $199.99 |

Prices in US dollars, checked between Dec 17 and 19, 2026 on [Judge.me's pricing page](https://judge.me/pricing), the Shopify listings of [Okendo](https://apps.shopify.com/okendo-reviews) and [Loox](https://apps.shopify.com/loox), and [Yotpo's pricing page](https://www.yotpo.com/pricing/reviews/). Radar Ecom calculation for Loox, in full blocks of 300 orders.

One inconsistency to know about: Judge.me's migration guides say importing is available on the Free plan, while its pricing page lists "Import & Sync Reviews" under Awesome. Check in the app before choosing your plan. Also budget for paying both apps during the overlap.

## Leaving Avis Vérifiés: read your contract first

Three clauses in Skeepers' public documents change the timeline:

- **Notice.** The [general terms (in French)](https://skeepers.io/app/uploads/2025/09/20250915-CG-Skeepers-VF-V-7.0-du-20250915.pdf) (version 7.0 of Sept 15, 2025) provide for automatic one-year renewal unless you give notice by registered letter at least three months before. Your signed quote prevails.
- **Widget.** It is forbidden as soon as the contract ends, with a penalty of €100 per day and per URL, according to [Annex 1](https://skeepers.io/app/uploads/2025/09/20250501-Annexe-1-Description-des-solutions-V6.0.pdf). Remove the code from your theme the same day.
- **Reviews.** They remain retrievable, but Judge.me lists no migration guide dedicated to Avis Vérifiés: through a spreadsheet, they arrive unverified.

To choose what comes next, see the [Avis Vérifiés alternatives](/en/reviews/avis-verifies-alternatives-shopify-pricing/).

## The migration in 7 steps

1. Write down your starting numbers: review count, average rating, number of reviews with photos.
2. Export everything, with no filter, and keep an untouched copy of the file.
3. Copy by hand what doesn't come out (Yotpo Q&A, for example) and download the videos.
4. Install the new app and import, with the verification option on if there is one.
5. Compare with your starting numbers and count the **verified** reviews.
6. Run one last export right before the cutover, for reviews that came in meanwhile. At Judge.me, re-importing the same Yotpo file creates duplicates: import only the new ones.
7. Remove the old widgets, then uninstall and cancel last.

## Related reading

- [3 Yotpo alternatives: pricing and plans compared](/en/reviews/yotpo-alternatives/)
- [Judge.me vs Loox](/en/reviews/judge-me-vs-loox/)
- [Avis Vérifiés alternatives on Shopify](/en/reviews/avis-verifies-alternatives-shopify-pricing/)
- [Customer reviews on WooCommerce: native, CusRev, Avis Garantis or Trustpilot?](/en/reviews/woocommerce-product-reviews-plugin-free-cusrev-guaranteed-reviews-trustpilot/)
