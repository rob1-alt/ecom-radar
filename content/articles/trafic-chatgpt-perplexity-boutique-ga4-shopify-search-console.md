---
title: "Combien de visites ChatGPT, Perplexity ou Gemini envoient à ta boutique ? Les mesurer dans GA4, Shopify, Search Console et Bing (décembre 2026)"
description: "Où voir le trafic IA de ta boutique : canal AI Assistant de GA4, rapport Shopify, clics AI Overviews dans Search Console, citations Copilot dans Bing. Vérifié le 22 décembre 2026."
category: visibilite-ia
type: Guide
date: 2026-12-22
updated: 2026-12-22
readTime: 9
tools: ["Google Analytics", "Shopify", "Google Search Console", "Bing Webmaster Tools", "ChatGPT", "Perplexity", "Gemini", "Microsoft Copilot"]
cited: [0, 0, 0, 0]
sample: false
slug: trafic-chatgpt-perplexity-boutique-ga4-shopify-search-console
answer: "Aucun outil ne voit tout. **Google Analytics** classe ChatGPT, Gemini, DeepSeek, Copilot et Grok dans un canal « AI Assistant », mais Perplexity reste en Referral et les clics sans référent finissent en Direct. **Shopify** les montre dans le rapport « Sessions by referrer ». Pour AI Overviews et AI Mode, **Google Search Console** affiche impressions, clics et CTR depuis le 1er décembre 2026, et **Bing Webmaster Tools** compte tes citations dans Copilot, sans les clics."
faq:
  - q: "Comment voir le trafic de ChatGPT dans Google Analytics 4 ?"
    a: "Regarde le canal « AI Assistant » du groupe de canaux par défaut, puis la dimension Source / support : chatgpt.com / ai-assistant. D'après la documentation Google, GA4 attribue le support ai-assistant quand le référent correspond à un assistant IA reconnu. Vérifie aussi chatgpt.com / referral et chatgpt.com / (not set), qui tombent dans d'autres canaux."
  - q: "Pourquoi Perplexity n'apparaît-il pas dans le canal AI Assistant de GA4 ?"
    a: "La documentation Google consultée le 22 décembre 2026 cite ChatGPT, Gemini, DeepSeek, Copilot et Grok, pas Perplexity. Selon Search Engine Journal, le trafic Perplexity reste dans Referral. Un groupe de canaux personnalisé règle le problème."
  - q: "ChatGPT ajoute-t-il un paramètre UTM à ses liens ?"
    a: "Oui : utm_source=chatgpt.com sur les liens de ses résultats de recherche, d'après la FAQ éditeurs d'OpenAI citée par Leadfeeder. Les balises ont disparu début octobre 2026 avec GPT-6, puis sont revenues le 15 octobre : c'était un bug, selon Search Engine Roundtable."
  - q: "Search Console montre-t-il les clics venant de AI Overviews et AI Mode ?"
    a: "Oui depuis le 1er décembre 2026, selon Search Engine Roundtable : le rapport « Performances de l'IA générative » affiche clics, impressions et CTR pour AI Overviews et AI Mode. Les impressions étaient visibles pour tous les sites depuis le 31 août 2026. Le rapport n'apparaît que si ta propriété a assez d'impressions IA."
  - q: "Le trafic IA est-il compté dans Direct ?"
    a: "En partie. Google indique que le trafic sans en-tête de référent, par exemple depuis une application mobile ou un lien copié, reste dans Direct, selon Search Engine Journal. Aucun outil ne permet de le récupérer après coup."
---

## Où voir le trafic IA de ta boutique, en un tableau

| Outil | Ce qu'il montre | IA couvertes | Clics ? | Limite principale |
| --- | --- | --- | --- | --- |
| **Google Analytics** (GA4) | Sessions, conversions, revenus par source | ChatGPT, Gemini, DeepSeek, Copilot, Grok (canal AI Assistant) | Oui | Perplexity en Referral, visites sans référent en Direct |
| **Shopify** (rapports) | Sessions par référent, ventes attribuées | Tout référent transmis par le navigateur | Oui | Pas de canal IA dédié dans la documentation |
| **Google Search Console** | Impressions, clics, CTR dans AI Overviews et AI Mode | Google uniquement, pas l'app Gemini | Oui depuis le 1er décembre 2026 | Rapport visible seulement avec assez d'impressions IA |
| **Bing Webmaster Tools** | Citations, pages citées, requêtes d'ancrage | Copilot, résumés IA de Bing, certains partenaires | Non | En préversion, pas de trafic |

Sources consultées le 22 décembre 2026 : [dimensions de source de trafic GA4](https://support.google.com/analytics/answer/9756891?hl=en), [rapports d'acquisition Shopify](https://help.shopify.com/en/manual/reports-and-analytics/shopify-reports/report-types/default-reports/acquisition-reports), [aide Search Console sur le rapport IA générative](https://support.google.com/webmasters/answer/16984139?hl=en), [Search Engine Roundtable du 1er décembre 2026](https://seroundtable.com/google-search-console-generative-ai-data-42650.html) et [annonce Bing du 10 février 2026](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview).

## Pourquoi ton trafic IA est-il sous-compté ?

Un assistant IA n'envoie pas toujours de référent. Quand un client clique dans une application mobile ou copie un lien, ton outil d'analyse ne sait pas d'où il vient. Google l'admet : ce trafic reste dans Direct, d'après [Search Engine Journal](https://www.searchenginejournal.com/google-analytics-adds-ai-assistant-as-default-channel-group/574974/).

ChatGPT compense avec une balise. Selon la FAQ éditeurs d'OpenAI, citée par [Leadfeeder](https://www.leadfeeder.com/blog/marketing-analytics/utm-source-chatgpt/), il ajoute `utm_source=chatgpt.com` aux liens de ses résultats de recherche. Les liens donnés hors recherche n'en ont souvent pas.

Cette balise reste fragile. Début octobre 2026, avec GPT-6, elle a disparu et les visites sont passées en Direct. [Search Engine Roundtable](https://seroundtable.com/utm-parameters-missing-chatgpt-42299.html) rapporte qu'elle est revenue le 15 octobre, après un bug. Un creux de trafic ChatGPT sur une semaine peut donc venir du suivi, pas de ta visibilité.

## Comment lire le canal « AI Assistant » de GA4 ?

GA4 a ajouté ce canal au groupe de canaux par défaut le 13 mai 2026, selon [Search Engine Journal](https://searchenginejournal.com/ga4s-ai-assistant-channel-undercounts-your-ai-traffic-how-to-build-one-that-doesnt/580133). La règle est simple : le support vaut exactement `ai-assistant`. GA4 le pose lui-même quand le référent figure dans sa liste d'assistants IA.

La [documentation Google](https://support.google.com/analytics/answer/9756891?hl=en) cite ChatGPT, Gemini, DeepSeek, Copilot et Grok. Perplexity n'y est pas. Claude figurait dans l'annonce de mai, mais plus dans la liste actuelle.

Trois pièges à connaître :

- `chatgpt.com / referral` part dans Referral, pas dans AI Assistant. C'est le cas de sessions antérieures au canal.
- `chatgpt.com / (not set)` part dans Unassigned.
- Le trafic de AI Overviews et AI Mode est compté dans **Organic Search**, comme l'indique la documentation Google. Ne le cherche pas dans AI Assistant.

## Faut-il créer un groupe de canaux personnalisé ?

Oui, si Perplexity ou Claude comptent pour toi. Dans GA4, va dans Admin > Affichage des données > Groupes de canaux, crée un groupe et ajoute un canal « IA » placé avant Referral. Condition : Source correspond à l'expression régulière suivante (notre proposition, à adapter) :

```
(chatgpt\.com|openai\.com|perplexity|gemini\.google\.com|copilot\.microsoft\.com|claude\.ai|deepseek\.com|grok\.com)
```

Search Engine Journal publie une version plus longue et conseille de ne jamais utiliser un mot nu comme `gpt`, qui attraperait n'importe quelle source. L'auteur recommande aussi de revoir la liste chaque trimestre. Un groupe personnalisé corrige le classement, pas la collecte : le trafic sans référent reste invisible.

## Où voir le trafic IA dans Shopify ?

Dans les rapports Shopify (Analytics > Reports), ouvre **Sessions by referrer** (sessions par référent). La [documentation Shopify](https://help.shopify.com/en/manual/reports-and-analytics/shopify-reports/report-types/default-reports/acquisition-reports) décrit les dimensions Referring channel, Referring medium et des dimensions UTM qui affichent les données brutes de la session.

Ajoute le site référent et la source UTM, puis filtre sur chatgpt.com, perplexity.ai, gemini.google.com ou copilot.microsoft.com. La documentation Shopify ne mentionne aucun canal IA dédié. Pour les ventes, le [rapport Sales attributed to marketing](https://help.shopify.com/en/manual/reports-and-analytics/shopify-reports/report-types/default-reports/marketing-reports) utilise par défaut le dernier clic non direct.

Les ventes passées dans le chat sont un cas à part. Pour Gemini et Copilot, Shopify précise que Google Analytics et les pixels ne se déclenchent pas ; on détaille ces canaux dans notre guide [vendre dans ChatGPT, Gemini ou Copilot depuis la France](/visibilite-ia/vendre-dans-chatgpt-gemini-copilot-depuis-la-france/).

## Comment voir tes clics depuis AI Overviews et AI Mode ?

Dans **Google Search Console**, ouvre le rapport « Performances de l'IA générative ». D'après l'[aide Google](https://support.google.com/webmasters/answer/16984139?hl=en), il couvre AI Overviews et AI Mode, pas l'application Gemini. Il se découpe par page, pays, date et appareil.

Google compte une impression quand un lien vers ton site s'affiche dans une fonction d'IA générative. Deux liens vers ton site dans la même réponse comptent pour une seule impression.

Le rapport a été ouvert à tous les sites le 31 août 2026 avec les impressions. Les clics et le CTR sont arrivés le 1er décembre 2026, avec des groupes de requêtes et une part d'impressions IA en cours de déploiement, selon [Search Engine Roundtable](https://seroundtable.com/google-search-console-generative-ai-data-42650.html). Si tu ne vois pas le rapport, c'est que ta propriété n'a pas encore assez d'impressions IA.

## Et Copilot ?

**Bing Webmaster Tools** a un rapport **AI Performance**, en préversion depuis le [10 février 2026](https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview). Il compte tes citations dans Microsoft Copilot, les résumés IA de Bing et certains partenaires. Il liste les pages citées et un échantillon des requêtes d'ancrage.

Depuis le [16 juin 2026](https://blogs.bing.com/search/June-2026/New-AI-Visibility-Insights-in-Bing-Webmaster-Tools-Intents-Topics-Citation-Share-Compare), il classe aussi ces requêtes par intention et par thème, et donne ta part de citations sur une requête. Il ne montre pas les clics, d'après [Search Engine Land](https://searchengineland.com/bing-webmaster-tools-ai-performance-report-468751). Croise-le avec GA4 pour le trafic.

## Ce qu'aucun de ces outils ne te dit

Aucun ne te dit si ChatGPT, Perplexity ou Gemini recommandent ta marque quand personne ne clique. Une citation sans clic n'apparaît ni dans GA4 ni dans Shopify. Seules la Search Console (pour Google) et Bing Webmaster Tools (pour Copilot) comptent les affichages.

Pour suivre ce que les assistants répondent sur tes requêtes produits, il faut un outil de suivi de prompts : on les compare dans notre sélection des [meilleurs outils GEO pour l'e-commerce](/visibilite-ia/meilleurs-outils-geo-ecommerce/). Et vérifie d'abord que tu ne bloques pas les robots de recherche IA avec notre guide [robots IA et robots.txt](/visibilite-ia/robots-ia-boutique-en-ligne-gptbot-claudebot-bloquer/).

## Comment s'y prendre en 20 minutes ?

1. Dans GA4, ouvre Acquisition de trafic et filtre le canal AI Assistant. Note sessions et revenus sur 90 jours.
2. Toujours dans GA4, cherche Source contient « perplexity » ou « claude » : c'est ce que le canal par défaut rate.
3. Dans Shopify, enregistre un rapport Sessions by referrer filtré sur les domaines IA.
4. Dans Search Console, ouvre le rapport IA générative et repère les pages qui prennent des clics.
5. Dans Bing Webmaster Tools, regarde les pages citées par Copilot.
6. Refais le point chaque mois, et chaque fois qu'une IA change de version.

## À lire aussi

- [Robots IA et boutique en ligne : lesquels bloquer dans ton robots.txt ?](/visibilite-ia/robots-ia-boutique-en-ligne-gptbot-claudebot-bloquer/)
- [Les meilleurs outils GEO pour l'e-commerce en 2026](/visibilite-ia/meilleurs-outils-geo-ecommerce/)
- [Vendre dans ChatGPT, Gemini ou Copilot depuis la France : ce qui est ouvert](/visibilite-ia/vendre-dans-chatgpt-gemini-copilot-depuis-la-france/)
