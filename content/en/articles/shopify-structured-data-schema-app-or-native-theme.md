---
title: "Structured data on Shopify: is your theme enough or do you need a schema app? (December 2026 pricing)"
description: "What Shopify's structured_data filter already outputs, what's missing (reviews, returns, shipping) and 6 JSON-LD apps compared, with the cost over a year."
category: visibilite-ia
type: Guide
date: 2026-12-30
updated: 2026-12-30
readTime: 8
tools: ["Webrex: SEO Schema", "Schema Plus for SEO", "Ilana's JSON-LD for SEO", "SEO Schema Pro", "autoSchema", "Trusted Schema"]
cited: [0, 0, 0, 0]
sample: false
slug: shopify-structured-data-schema-app-or-native-theme
translationOf: donnees-structurees-shopify-app-schema-ou-theme-natif
answer: "A Shopify theme that uses the **structured_data** Liquid filter (Dawn has since May 2024) already outputs Product or ProductGroup JSON-LD with name, image, price, currency and availability, which covers Google's required fields. It doesn't output review ratings, and Google says structured data isn't required for its AI features. An app is only useful for reviews, return and shipping policies or a poorly coded theme: from $0 to $399/year according to the Shopify App Store listings."
faq:
  - q: "Does Shopify add product structured data without an app?"
    a: "Yes, if your theme uses the structured_data Liquid filter. According to Shopify's documentation, it turns a product into a Product (no variants) or a ProductGroup (with variants), including brand, category, description, image, name and offers (price, currency, availability). Dawn has used it since May 2024."
  - q: "Does Shopify's native JSON-LD include review stars?"
    a: "No. On Shopify's developer forum, a Shopify team member confirmed in August 2025 that the filter only covers Product, ProductGroup and Article, and that you need a reviews app or custom JSON-LD for the average rating."
  - q: "Do you need structured data to appear in Google AI Overviews or AI Mode?"
    a: "Not according to Google. Its AI optimization guide (updated December 2, 2026) says structured data isn't required for generative AI search and that no special schema.org markup is needed. It remains useful for rich results."
  - q: "Where should I declare my return policy for Google?"
    a: "In Merchant Center or Search Console if you can: according to Google's documentation updated September 8, 2026, those settings take precedence over markup. Otherwise, Google recommends a global MerchantReturnPolicy under Organization, on a single page of your site."
  - q: "What is the cheapest structured data app for Shopify?"
    a: "Trusted Schema is free and Webrex: SEO Schema has a free plan with unlimited product schema. For return and shipping policies, Webrex's Growth plan lists $83.88/year, prices checked on the Shopify App Store listings in December 2026."
---

## Shopify structured data in one table

| Question | Verified answer | Source |
| --- | --- | --- |
| Does Shopify output product JSON-LD? | Yes, through the `structured_data` Liquid filter, if your theme uses it | [Shopify documentation](https://shopify.dev/docs/api/liquid/filters/structured_data) |
| Which type for a product with variants? | ProductGroup (since July 2024), Product without variants | [Shopify changelog](https://shopify.dev/changelog/liquid-structured_data-filter-supports-productgroup.md) |
| Does Dawn use it? | Yes, since PR #3380, merged on May 30, 2024 | [GitHub Shopify/dawn](https://www.github.com/Shopify/dawn/pull/3380) |
| Are review ratings included? | No | [Shopify developer forum](https://community.shopify.dev/t/structured-data-should-add-support-for-rating/21484) |
| Do AI Overviews and AI Mode need schema? | No, not required according to Google | [Google guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide), updated December 2, 2026 |
| How much does an app cost? | From $0 to $399/year | Shopify App Store listings, December 2026 |

Pages checked on December 30, 2026.

## What does Shopify output without an app?

Shopify gives themes a Liquid filter, `structured_data`, that outputs the JSON-LD for a product or a blog article. According to [Shopify's documentation](https://shopify.dev/docs/api/liquid/filters/structured_data), a product without variants is output as a `Product`, a product with variants as a `ProductGroup`. The documentation's example contains brand, category, description, image, name, URL and offers (price, currency, availability).

The filter takes no parameters: to change what it outputs, you edit the product in the Shopify admin. The switch to `ProductGroup` dates from [July 16, 2024](https://shopify.dev/changelog/liquid-structured_data-filter-supports-productgroup.md), to follow Google's recommendations.

The Dawn theme has used this filter since [PR #3380](https://www.github.com/Shopify/dawn/pull/3380), merged on May 30, 2024. For any other theme, don't assume: test a product page in Google's Rich Results Test.

## Is it enough for Google?

For the required fields, yes. [Google's merchant listing documentation](https://developers.google.com/search/docs/appearance/structured-data/merchant-listing) requires `name`, `image` and `offers`, with a price and currency in the offer. The native JSON-LD has them.

What's missing are mostly recommended fields. Shopify's documentation mentions neither `sku`, nor `gtin`, nor a review rating. For reviews, it's confirmed: on the [Shopify developer forum](https://community.shopify.dev/t/structured-data-should-add-support-for-rating/21484), a Shopify team member replied in August 2025 that the filter only covers Product, ProductGroup and Article. At that point you needed a reviews app or custom JSON-LD. A feature request was logged in September 2025, with no release date announced in the thread.

Stars in Google Shopping are a separate channel (a review feed through an approved partner): we covered it in [Google Shopping star ratings: how to get them](/en/reviews/google-shopping-star-ratings/).

## Does structured data help you get cited by AI?

Google says no for its own AI features. Its [AI optimization guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide), updated December 2, 2026, states: "Structured data isn't required for generative AI search, and there's no special schema.org markup you need to add." Google advises keeping it for rich results. The same guide says Merchant Center feeds can help your products show up in AI responses.

At Search Central Live in Zurich, a Google slide called it a myth that AI Mode reads a page's raw JSON-LD at query time, according to [Search Engine Journal](https://searchenginejournal.com/google-shows-how-structured-data-reaches-ai-mode-answers/600308) (December 4, 2026). The markup is cleaned and turned into indexed entities, which AI Overviews and AI Mode then use.

For ChatGPT or Perplexity, no vendor has published an equivalent rule in the sources we checked. We have no Refine measurement of what a schema app does: so we don't show one. To measure what AI actually sends you, see [how much traffic ChatGPT, Perplexity and Gemini send your store](/en/ai-visibility/track-chatgpt-perplexity-traffic-store-ga4-shopify-search-console/).

## Returns and shipping: markup isn't the only way

Apps often sell return and shipping policy markup. Yet [Google's return policy documentation](https://developers.google.com/search/docs/appearance/structured-data/return-policy), updated September 8, 2026, sets an order of precedence: the Content API for Shopping, then Merchant Center or Search Console settings, then product-level markup, then `Organization` markup. If you fill in both Search Console and markup, Google only uses Search Console.

If you don't use those settings, Google recommends a global policy under `Organization`, on a single page of your site, rather than a block on every product. Google's merchant listing page says the same for shipping.

## The 6 structured data apps compared

| App | Developer | Free plan | Paid plans | Returns and shipping | Listing reviews | Checked |
| --- | --- | --- | --- | --- | --- | --- |
| **Webrex: SEO Schema** | Webrex | Yes: unlimited product schema, variants, Organization, Breadcrumb, Article | Growth $9.99/month or $83.88/year; Pro $29.99/month or $251.88/year | Yes from Growth (2 countries), 5 countries on Pro | 4.9 (834 reviews), Built for Shopify | Dec 13 |
| **Schema Plus for SEO** | SchemaPlus Inc. | No (14-day trial) | Lite $10.99/month (5 products); Essential $17.99/month (250 products); Premium $28.99/month or $278.30/year (unlimited) | Premium only | 4.9 (594 reviews) | Dec 7 |
| **Ilana's JSON-LD for SEO** | Ilana Davis LLC | No (7-day trial) | Annual Pro $399/year | Not mentioned in the feature list | 4.9 (441 reviews) | Dec 10 |
| **SEO Schema Pro** | KBiz | Yes: 10 products, 5 collections, Organization, Breadcrumb | Pro $7.99/month or $86.29/year (unlimited) | Not mentioned | 5.0 (2 reviews) | Nov 28 |
| **autoSchema** | Ollie | No (14-day trial) | $4.99/month or $48/year | Not mentioned | 5.0 (26 reviews), Built for Shopify | Dec 11 |
| **Trusted Schema** | Trusted apps | Yes, free app | None | Not mentioned | 5.0 (1 review) | Nov 23 |

Pricing read on the Shopify App Store listings for [Webrex](https://apps.shopify.com/webrex-seo-schema), [Schema Plus](https://apps.shopify.com/schema-plus), [Ilana's JSON-LD for SEO](https://apps.shopify.com/json-ld-for-seo), [SEO Schema Pro](https://apps.shopify.com/seo-schema-pro), [autoSchema](https://apps.shopify.com/autoschema-google-structures) and [Trusted Schema](https://apps.shopify.com/trusted-schema), consulted on December 30, 2026; the "Checked" column gives the date of the listing version read (2026). Prices are shown in US dollars, not euros.

### Webrex: SEO Schema

The free plan covers unlimited product schema, including every variant, plus Organization, LocalBusiness, Breadcrumb and Article. Review schema (Judge.me, Loox and 35 apps according to the listing) and return and shipping policies start on the Growth plan. The listing is available in French.

### Schema Plus for SEO

The number of products marked up depends on the plan: 5 on Lite, 250 on Essential, unlimited on Premium. Organization comes with Essential, return and shipping policies with Premium. The listing names Growave, Judge.me, Okendo, Stamped.io and Yotpo among compatible review apps. Interface available in French.

### Ilana's JSON-LD for SEO

A single annual plan at $399, with a structured data audit and Merchant Center compatibility, with or without a feed. The listing claims over 20 compatible review apps, including Judge.me, Klaviyo Reviews and Stamped.io. Interface in English.

### SEO Schema Pro, autoSchema and Trusted Schema

Three lightweight options. SEO Schema Pro is free up to 10 products. autoSchema costs $48/year with a 14-day trial. Trusted Schema is free and lists compatibility with Judge.me, Loox, Okendo, Stamped and Yotpo. None of the three listings mention return and shipping policies, and the last two have few reviews.

## How much does it cost over a year for an unlimited catalog?

| Need | App | Listed annual cost |
| --- | --- | --- |
| Product schema only | Webrex (Free) or Trusted Schema | $0 |
| Product + reviews, no returns | autoSchema | $48 |
| Product + reviews + returns and shipping | Webrex Growth | $83.88 |
| Product + reviews + returns and shipping | Schema Plus Premium | $278.30 |
| Audit and Merchant Center compatibility | Ilana's JSON-LD for SEO | $399 |

Calculated from the annual prices on the listings above. For autoSchema, the listing promises "review stars" without listing the supported review apps: check yours during the trial.

## Watch out for duplicates

An app adds its own JSON-LD. If your theme keeps its own, the page carries two Product blocks. Schema Plus, Webrex (Pro) and Trusted Schema advertise duplicate markup removal on their listings. With another app, or if you code your own block, remove the theme's. Then test a product page in the Rich Results Test.

## How to choose

- **Your theme uses `structured_data` and you have no reviews**: no app. Declare your returns and shipping in Merchant Center or Search Console.
- **You want stars in Google results**: first check whether your reviews app already adds the rating to the JSON-LD. If not, Webrex Growth or autoSchema are the cheapest in the table.
- **Your theme outputs nothing, or outputs it badly**: Webrex Free or Trusted Schema to start at $0.
- **You want an audit and monitoring**: Schema Plus Premium or Ilana's JSON-LD for SEO, the most expensive in this comparison.
- **You're targeting AI answers**: a schema app isn't the priority according to Google. Look at your Merchant Center feed and your [llms.txt file](/en/ai-visibility/llms-txt-shopify-app-or-native/) instead.

## Related reading

- [llms.txt on Shopify: your store already has one, should you pay for an app?](/en/ai-visibility/llms-txt-shopify-app-or-native/)
- [Google Shopping star ratings: how to get them and what it costs](/en/reviews/google-shopping-star-ratings/)
- [How much traffic do ChatGPT, Perplexity and Gemini send your store?](/en/ai-visibility/track-chatgpt-perplexity-traffic-store-ga4-shopify-search-console/)
