---
title: "AI crawlers and your online store: GPTBot, ClaudeBot, PerplexityBot… which ones should robots.txt block? (2026)"
description: "What each AI crawler does, what you lose by blocking it, what Shopify and Cloudflare do by default, and the robots.txt we suggest for a store. Docs checked Dec 8, 2026."
category: visibilite-ia
type: Guide
date: 2026-12-08
updated: 2026-12-08
readTime: 9
tools: ["Shopify", "Cloudflare", "Google Search Console"]
cited: [0, 0, 0, 0]
sample: false
slug: ai-crawlers-online-store-gptbot-claudebot-block
translationOf: robots-ia-boutique-en-ligne-gptbot-claudebot-bloquer
answer: "To keep a store visible in AI answers, let the search crawlers through: **OAI-SearchBot** (ChatGPT), **Claude-SearchBot** and **Claude-User** (Claude), **PerplexityBot** (Perplexity). Training crawlers (**GPTBot**, **ClaudeBot**, the **Google-Extended** token) can be blocked separately with no effect on search, according to the vendors' documentation. For Google AI Overviews and AI Mode, robots.txt isn't what decides: a **Google Search Console** setting is."
faq:
  - q: "If I block GPTBot, does my store disappear from ChatGPT?"
    a: "Not according to OpenAI: GPTBot is for model training, OAI-SearchBot for ChatGPT search, and each setting is independent. However, a site that blocks OAI-SearchBot isn't shown in ChatGPT search answers (it can still appear as a navigational link)."
  - q: "Does blocking Google-Extended remove my store from AI Overviews?"
    a: "No. Google says Google-Extended doesn't affect inclusion in Google Search and isn't a ranking signal. For AI Overviews and AI Mode, Google points to the \"Search generative AI control\" in Search Console."
  - q: "Does Shopify block AI crawlers by default?"
    a: "Shopify's robots.txt documentation doesn't mention AI crawlers. According to a report posted on the Shopify developer forum on October 6, 2026, the default served file has no group dedicated to an AI crawler, but it bars agents from checkout (\"Checkouts are for humans\"). Check your-domain.com/robots.txt yourself."
  - q: "Does robots.txt stop ChatGPT or Perplexity from reading a page a shopper gives them?"
    a: "Not necessarily. OpenAI says robots.txt rules may not apply to ChatGPT-User, because the visit is requested by a user, and Perplexity says Perplexity-User generally ignores robots.txt for the same reason."
  - q: "How long does ChatGPT take to pick up a robots.txt change?"
    a: "OpenAI says it can take about 24 hours after a robots.txt update for its search systems to adjust."
---

## AI crawlers in one table

| Crawler (user-agent) | Vendor | What it does | If you block it |
| --- | --- | --- | --- |
| **OAI-SearchBot** | OpenAI | Surfaces websites in ChatGPT search | Your site isn't shown in ChatGPT search answers |
| **GPTBot** | OpenAI | Collects content that may be used to train models | Your content should not be used for training; no stated effect on search |
| **ChatGPT-User** | OpenAI | Visits a page when a user asks ChatGPT to | robots.txt "may not apply" |
| **OAI-AdsBot** | OpenAI | Checks landing pages of ChatGPT ads | robots.txt behavior not stated |
| **Claude-SearchBot** | Anthropic | Indexes the web for Claude's search answers | Your content is no longer indexed for search, reduced visibility |
| **Claude-User** | Anthropic | Reads a page when a user asks Claude a question | Claude can no longer retrieve your page to answer |
| **ClaudeBot** | Anthropic | Collects content that may be used for training | Your future content is excluded from training |
| **PerplexityBot** | Perplexity | Surfaces and links websites in Perplexity results | Perplexity recommends allowing it; it isn't used for training |
| **Perplexity-User** | Perplexity | User-requested actions | Generally ignores robots.txt |
| **Google-Extended** (a token, not a crawler) | Google | Training and grounding of Google's generative AI outside Search | No effect on Google Search or ranking |

Sources: [OpenAI crawler documentation](https://developers.openai.com/api/docs/bots), [Anthropic help article on its crawlers](https://support.claude.com/en/articles/8896518) (dated November 4, 2026), [Perplexity crawler documentation](https://docs.perplexity.ai/docs/resources/perplexity-crawlers.md) and [Google-Extended page](https://developers.google.com/crawling/docs/google-extended) (updated November 24, 2026), checked on December 8, 2026.

## Why shouldn't a store block everything?

Every major AI vendor now separates the crawler that **trains** its models from the one that **searches** for pages to answer with. The first brings you no visits. The second decides whether your store can be cited when a shopper asks "which natural candle brand should I buy?".

A `Disallow: /` on every AI crawler cuts both. OpenAI says it plainly: a site that opts out of OAI-SearchBot isn't shown in ChatGPT search answers. Anthropic also warns that blocking Claude-SearchBot or Claude-User may reduce your visibility in Claude's answers.

Conversely, blocking GPTBot or ClaudeBot has no stated effect on search. OpenAI writes that "each setting is independent of the others," and gives the example of a site that allows OAI-SearchBot while disallowing GPTBot.

## What about Google AI Overviews: is it robots.txt?

No, and this is the most common trap. The **Google-Extended** token controls whether your content is used for training and for grounding in Google's generative AI products other than Search. Google says it doesn't affect inclusion in Google Search and isn't a ranking signal.

For AI Overviews and AI Mode, the [Google-Extended page](https://developers.google.com/crawling/docs/google-extended) points to the "Search generative AI control" in **Google Search Console**. According to [Search Engine Journal](https://www.searchenginejournal.com/google-search-console-ai-reports-rolled-out-worldwide/587836/), Google rolled it out alongside AI performance reports, to all sites since August 31, 2026 according to a Google note. The setting excludes the site from AI Overviews, AI Mode and Discover's generative AI features.

For a store, turning that setting off means giving up those surfaces. Only touch it if you have a specific reason.

## What does Shopify do by default?

**Shopify** generates a default robots.txt that "works for most stores," according to its [developer documentation](https://shopify.dev/docs/storefronts/themes/seo/robots-txt.md). You can replace it by adding a `robots.txt.liquid` template to your theme. That documentation doesn't mention AI crawlers.

According to a [report posted on October 6, 2026 on the Shopify developer forum](https://community.shopify.dev/t/robots-default-groups-returns-an-older-rule-set-than-the-robots-txt-shopify-serves-by-default/38352), the default served file starts with instructions for agents (pointer to `/agents.md`, UCP and MCP endpoints) and the rule "Checkouts are for humans." It has no group dedicated to an AI crawler. [Digiday](https://digiday.com/marketing/shopify-has-quietly-set-boundaries-for-buy-for-me-ai-bots-on-merchant-sites/) had already spotted on July 15, 2025 a line that doesn't allow "buy-for-me" agents to complete a payment without a final review step.

In short: on Shopify, AI search crawlers aren't blocked by the default file described in that report, but agents aren't supposed to check out on their own. Open `your-domain.com/robots.txt` to check your own store.

## Careful if you edit robots.txt.liquid

The same report shows a trap: the Liquid object `robots.default_groups`, which templates use to keep the default rules, returns an older rule set that differs from the served file. For example, `/search` is allowed in the served file but disallowed as soon as your template loops over `default_groups`. A Shopify team member replied on October 7, 2026 that the team was looking into updating the object and the docs.

Shopify's documentation acknowledges it: the template output "doesn't always match Shopify's generated file exactly." It advises saving your current `/robots.txt` and comparing before you publish.

To block a single crawler, Shopify shows adding a group by hand, after the default rules. Example to refuse OpenAI and Anthropic training without touching search:

```text
User-agent: GPTBot
Disallow: /

User-agent: ClaudeBot
Disallow: /
```

Anthropic also says it honors the non-standard `Crawl-delay` extension if you only want to slow ClaudeBot down rather than block it.

## And WooCommerce or PrestaShop behind Cloudflare?

If your store runs through your own **Cloudflare** account, check its settings. In its [July 1, 2025 press release](https://www.cloudflare.com/en-ca/press/press-releases/2025/cloudflare-just-changed-how-ai-crawlers-scrape-the-internet-at-large/), Cloudflare announced it blocks AI crawlers without permission by default, and asks every new domain whether it wants to allow them. The release doesn't say whether existing domains changed setting, but says every customer can check their settings and re-enable access.

A robots.txt that allows OAI-SearchBot is useless if Cloudflare blocks it upstream. On the [Shopify forum](https://community.shopify.com/t/cloudflare-s-new-default-ai-crawler-blocking-policy/554723), the question of the effect on Shopify stores got no answer from Shopify staff.

## The robots.txt we suggest for a store

| Crawler | Your store wants AI recommendations | You also refuse training |
| --- | --- | --- |
| OAI-SearchBot, Claude-SearchBot, Claude-User, PerplexityBot | Allow | Allow |
| GPTBot, ClaudeBot | Allow | Block |
| Google-Extended | Allow | Block |
| ChatGPT-User, Perplexity-User | robots.txt may not apply | robots.txt may not apply |
| Search Console AI setting | Leave on | Leave on (it doesn't govern training) |

## How to choose

- **You sell and want to be cited:** don't block any search crawler, check your `/robots.txt` and, if you're on Cloudflare, its AI crawler settings.
- **You don't want to feed training:** block GPTBot and ClaudeBot only; according to OpenAI and Anthropic, your search visibility isn't affected. Google-Extended also covers grounding in Google's generative AI products other than Search: blocking it may also remove you from their answers, with no effect on Google Search.
- **You edit robots.txt.liquid on Shopify:** compare the output with your current file, especially `/search`.
- **You want to know if it changes anything:** allowing crawlers doesn't guarantee a recommendation. Measure your actual presence in answers with an [AI visibility tool](/en/ai-visibility/best-geo-tools-ecommerce/).

For the neighboring file, read our guide to [llms.txt on Shopify](/en/ai-visibility/llms-txt-shopify-app-or-native/). To see how a competitor is set up, open their `/robots.txt` following our method to [analyze a competitor's Shopify store](/en/competitor-intel/analyze-competitor-shopify-store/).

## Related reading

- [llms.txt on Shopify: your store already has one, should you pay for an app?](/en/ai-visibility/llms-txt-shopify-app-or-native/)
- [The best GEO tools for e-commerce in 2026](/en/ai-visibility/best-geo-tools-ecommerce/)
- [Selling in ChatGPT, Gemini or Copilot from France: what's open](/en/ai-visibility/sell-in-chatgpt-gemini-copilot-from-france/)
- [How much traffic do ChatGPT, Perplexity and Gemini send your store? Measuring it in GA4, Shopify and Search Console](/en/ai-visibility/track-chatgpt-perplexity-traffic-store-ga4-shopify-search-console/)
