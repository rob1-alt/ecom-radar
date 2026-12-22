---
title: "How much traffic do ChatGPT, Perplexity and Gemini send your store? Measuring it in GA4, Shopify, Search Console and Bing (December 2026)"
description: "Where to see your store's AI traffic: GA4's AI Assistant channel, the Shopify referrer report, AI Overviews clicks in Search Console, Copilot citations in Bing. Checked Dec 22, 2026."
category: visibilite-ia
type: Guide
date: 2026-12-22
updated: 2026-12-22
readTime: 9
tools: ["Google Analytics", "Shopify", "Google Search Console", "Bing Webmaster Tools", "ChatGPT", "Perplexity", "Gemini", "Microsoft Copilot"]
cited: [0, 0, 0, 0]
sample: false
slug: track-chatgpt-perplexity-traffic-store-ga4-shopify-search-console
translationOf: trafic-chatgpt-perplexity-boutique-ga4-shopify-search-console
answer: "No single tool sees everything. **Google Analytics** groups ChatGPT, Gemini, DeepSeek, Copilot and Grok into an \"AI Assistant\" channel, but Perplexity stays in Referral and clicks with no referrer end up in Direct. **Shopify** shows them in the \"Sessions by referrer\" report. For AI Overviews and AI Mode, **Google Search Console** shows impressions, clicks and CTR since December 1, 2026, and **Bing Webmaster Tools** counts your citations in Copilot, without clicks."
faq:
  - q: "How do I see ChatGPT traffic in Google Analytics 4?"
    a: "Look at the \"AI Assistant\" channel in the default channel group, then the Source / medium dimension: chatgpt.com / ai-assistant. According to Google's documentation, GA4 sets the ai-assistant medium when the referrer matches a recognized AI assistant. Also check chatgpt.com / referral and chatgpt.com / (not set), which land in other channels."
  - q: "Why doesn't Perplexity show up in GA4's AI Assistant channel?"
    a: "Google's documentation, checked on December 22, 2026, names ChatGPT, Gemini, DeepSeek, Copilot and Grok, not Perplexity. According to Search Engine Journal, Perplexity traffic stays in Referral. A custom channel group fixes this."
  - q: "Does ChatGPT add a UTM parameter to its links?"
    a: "Yes: utm_source=chatgpt.com on links in its search results, according to OpenAI's publisher FAQ as quoted by Leadfeeder. The tags disappeared in early October 2026 with GPT-6, then came back on October 15: it was a bug, according to Search Engine Roundtable."
  - q: "Does Search Console show clicks from AI Overviews and AI Mode?"
    a: "Yes since December 1, 2026, according to Search Engine Roundtable: the \"Generative AI performance\" report shows clicks, impressions and CTR for AI Overviews and AI Mode. Impressions had been visible for all sites since August 31, 2026. The report only appears if your property has enough AI impressions."
  - q: "Is AI traffic counted as Direct?"
    a: "Partly. Google says traffic with no referrer header, for example from a mobile app or a copied link, stays in Direct, according to Search Engine Journal. No tool can recover it after the fact."
---

## Where to see your store's AI traffic, in one table

| Tool | What it shows | AI covered | Clicks? | Main limitation |
| --- | --- | --- | --- | --- |
| **Google Analytics** (GA4) | Sessions, conversions, revenue by source | ChatGPT, Gemini, DeepSeek, Copilot, Grok (AI Assistant channel) | Yes | Perplexity in Referral, no-referrer visits in Direct |
| **Shopify** (reports) | Sessions by referrer, attributed sales | Any referrer the browser passes on | Yes | No dedicated AI channel in the documentation |
| **Google Search Console** | Impressions, clicks, CTR in AI Overviews and AI Mode | Google only, not the Gemini app | Yes since December 1, 2026 | Report only shows with enough AI impressions |
| **Bing Webmaster Tools** | Citations, cited pages, grounding queries | Copilot, Bing AI summaries, some partners | No | In preview, no traffic |

Sources checked on December 22, 2026: [GA4 traffic-source dimensions](https://support.google.com/analytics/answer/9756891?hl=en), [Shopify acquisition reports](https://help.shopify.com/en/manual/reports-and-analytics/shopify-reports/report-types/default-reports/acquisition-reports), [Search Console help on the generative AI report](https://support.google.com/webmasters/answer/16984139?hl=en), [Search Engine Roundtable, December 1, 2026](https://seroundtable.com/google-search-console-generative-ai-data-42650.html) and [Bing's February 10, 2026 announcement](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview).

## Why is your AI traffic undercounted?

An AI assistant doesn't always send a referrer. When a shopper clicks inside a mobile app or copies a link, your analytics tool can't tell where they came from. Google admits it: that traffic stays in Direct, according to [Search Engine Journal](https://www.searchenginejournal.com/google-analytics-adds-ai-assistant-as-default-channel-group/574974/).

ChatGPT makes up for it with a tag. According to OpenAI's publisher FAQ, quoted by [Leadfeeder](https://www.leadfeeder.com/blog/marketing-analytics/utm-source-chatgpt/), it adds `utm_source=chatgpt.com` to links in its search results. Links given outside search often don't carry it.

The tag is fragile. In early October 2026, with GPT-6, it disappeared and visits moved to Direct. [Search Engine Roundtable](https://seroundtable.com/utm-parameters-missing-chatgpt-42299.html) reports it came back on October 15, after a bug. A one-week dip in ChatGPT traffic can come from tracking, not from your visibility.

## How do you read GA4's "AI Assistant" channel?

GA4 added this channel to the default channel group on May 13, 2026, according to [Search Engine Journal](https://searchenginejournal.com/ga4s-ai-assistant-channel-undercounts-your-ai-traffic-how-to-build-one-that-doesnt/580133). The rule is simple: the medium exactly matches `ai-assistant`. GA4 sets it itself when the referrer is on its list of AI assistants.

[Google's documentation](https://support.google.com/analytics/answer/9756891?hl=en) names ChatGPT, Gemini, DeepSeek, Copilot and Grok. Perplexity isn't there. Claude was in the May announcement, but not in the current list.

Three traps to know:

- `chatgpt.com / referral` goes to Referral, not AI Assistant. That includes sessions from before the channel existed.
- `chatgpt.com / (not set)` goes to Unassigned.
- Traffic from AI Overviews and AI Mode counts as **Organic Search**, as Google's documentation states. Don't look for it under AI Assistant.

## Should you create a custom channel group?

Yes, if Perplexity or Claude matter to you. In GA4, go to Admin > Data display > Channel groups, create a group and add an "AI" channel placed above Referral. Condition: Source matches the following regular expression (our suggestion, adapt it):

```
(chatgpt\.com|openai\.com|perplexity|gemini\.google\.com|copilot\.microsoft\.com|claude\.ai|deepseek\.com|grok\.com)
```

Search Engine Journal publishes a longer version and advises never using a bare token like `gpt`, which would catch any source. The author also recommends reviewing the list every quarter. A custom group fixes classification, not collection: traffic with no referrer stays invisible.

## Where do you see AI traffic in Shopify?

In Shopify reports (Analytics > Reports), open **Sessions by referrer**. [Shopify's documentation](https://help.shopify.com/en/manual/reports-and-analytics/shopify-reports/report-types/default-reports/acquisition-reports) describes the Referring channel and Referring medium dimensions, and UTM dimensions that show the session's raw data.

Add the referrer site and the UTM source, then filter on chatgpt.com, perplexity.ai, gemini.google.com or copilot.microsoft.com. Shopify's documentation doesn't mention any dedicated AI channel. For sales, the [Sales attributed to marketing report](https://help.shopify.com/en/manual/reports-and-analytics/shopify-reports/report-types/default-reports/marketing-reports) uses last non-direct click by default.

Sales made inside the chat are a separate case. For Gemini and Copilot, Shopify says Google Analytics and pixels don't fire; we cover those channels in our guide to [selling in ChatGPT, Gemini or Copilot from France](/en/ai-visibility/sell-in-chatgpt-gemini-copilot-from-france/).

## How do you see your clicks from AI Overviews and AI Mode?

In **Google Search Console**, open the "Generative AI performance" report. According to [Google's help](https://support.google.com/webmasters/answer/16984139?hl=en), it covers AI Overviews and AI Mode, not the Gemini app. It breaks down by page, country, date and device.

Google counts an impression when a link to your site is shown in a generative AI feature. Two links to your site in the same answer count as one impression.

The report opened to all sites on August 31, 2026 with impressions. Clicks and CTR arrived on December 1, 2026, with query groups and an AI impression share still rolling out, according to [Search Engine Roundtable](https://seroundtable.com/google-search-console-generative-ai-data-42650.html). If you don't see the report, your property doesn't have enough AI impressions yet.

## What about Copilot?

**Bing Webmaster Tools** has an **AI Performance** report, in preview since [February 10, 2026](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview). It counts your citations in Microsoft Copilot, Bing's AI summaries and some partners. It lists cited pages and a sample of grounding queries.

Since [June 16, 2026](https://blogs.bing.com/search/June-2026/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare), it also sorts those queries by intent and topic, and gives your citation share for a query. It doesn't show clicks, according to [Search Engine Land](https://searchengineland.com/bing-webmaster-tools-ai-performance-report-468751). Cross-check it with GA4 for traffic.

## What none of these tools tell you

None of them tells you whether ChatGPT, Perplexity or Gemini recommend your brand when nobody clicks. A citation without a click shows up neither in GA4 nor in Shopify. Only Search Console (for Google) and Bing Webmaster Tools (for Copilot) count displays.

To track what assistants answer on your product queries, you need a prompt-tracking tool: we compare them in our pick of the [best GEO tools for e-commerce](/en/ai-visibility/best-geo-tools-ecommerce/). And first check that you're not blocking AI search crawlers with our [AI crawlers and robots.txt](/en/ai-visibility/ai-crawlers-online-store-gptbot-claudebot-block/) guide.

## How to do it in 20 minutes

1. In GA4, open Traffic acquisition and filter on the AI Assistant channel. Note sessions and revenue over 90 days.
2. Still in GA4, search for Source contains "perplexity" or "claude": that's what the default channel misses.
3. In Shopify, save a Sessions by referrer report filtered on AI domains.
4. In Search Console, open the generative AI report and spot the pages getting clicks.
5. In Bing Webmaster Tools, look at the pages cited by Copilot.
6. Check again every month, and every time an AI ships a new version.

## Related reading

- [AI crawlers and your online store: which ones should robots.txt block?](/en/ai-visibility/ai-crawlers-online-store-gptbot-claudebot-block/)
- [The best GEO tools for e-commerce in 2026](/en/ai-visibility/best-geo-tools-ecommerce/)
- [Selling in ChatGPT, Gemini or Copilot from France: what's open](/en/ai-visibility/sell-in-chatgpt-gemini-copilot-from-france/)
