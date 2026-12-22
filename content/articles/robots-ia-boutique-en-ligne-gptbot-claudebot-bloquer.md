---
title: "Robots IA et boutique en ligne : GPTBot, ClaudeBot, PerplexityBot… lesquels bloquer dans ton robots.txt ? (2026)"
description: "Quel robot IA sert à quoi, ce que tu perds en le bloquant, ce que Shopify et Cloudflare font par défaut, et le robots.txt conseillé pour une boutique. Docs vérifiées le 8 décembre 2026."
category: visibilite-ia
type: Guide
date: 2026-12-08
updated: 2026-12-08
readTime: 9
tools: ["Shopify", "Cloudflare", "Google Search Console"]
cited: [0, 0, 0, 0]
sample: false
slug: robots-ia-boutique-en-ligne-gptbot-claudebot-bloquer
answer: "Pour qu'une boutique reste visible dans les IA, laisse passer les robots de recherche : **OAI-SearchBot** (ChatGPT), **Claude-SearchBot** et **Claude-User** (Claude), **PerplexityBot** (Perplexity). Les robots d'entraînement (**GPTBot**, **ClaudeBot**, le jeton **Google-Extended**) se bloquent séparément sans effet sur la recherche, d'après la documentation des éditeurs. Pour Google AI Overviews et AI Mode, ce n'est pas robots.txt qui décide, mais un réglage de **Google Search Console**."
faq:
  - q: "Si je bloque GPTBot, ma boutique disparaît-elle de ChatGPT ?"
    a: "Non selon OpenAI : GPTBot sert à l'entraînement des modèles, OAI-SearchBot à la recherche de ChatGPT, et chaque réglage est indépendant. En revanche, un site qui bloque OAI-SearchBot n'est pas affiché dans les réponses de recherche de ChatGPT (il peut encore apparaître en lien de navigation)."
  - q: "Bloquer Google-Extended retire-t-il ma boutique des AI Overviews ?"
    a: "Non. Google indique que Google-Extended n'a pas d'effet sur l'inclusion dans Google Search et n'est pas un signal de classement. Pour AI Overviews et AI Mode, Google renvoie au réglage « Search generative AI control » de Search Console."
  - q: "Shopify bloque-t-il les robots IA par défaut ?"
    a: "La documentation Shopify sur robots.txt ne mentionne pas les robots IA. D'après un signalement publié sur le forum développeurs Shopify le 6 octobre 2026, le fichier servi par défaut ne contient pas de groupe dédié à un robot IA, mais interdit le passage en caisse aux agents (« Checkouts are for humans »). Vérifie toi-même sur ton-domaine.com/robots.txt."
  - q: "robots.txt empêche-t-il ChatGPT ou Perplexity de lire une page quand un client la leur donne ?"
    a: "Pas forcément. OpenAI écrit que les règles robots.txt peuvent ne pas s'appliquer à ChatGPT-User, car la visite est demandée par un utilisateur, et Perplexity indique que Perplexity-User ignore en général robots.txt pour la même raison."
  - q: "Combien de temps pour qu'un changement de robots.txt soit pris en compte par ChatGPT ?"
    a: "OpenAI indique qu'il peut falloir environ 24 heures après une mise à jour de robots.txt pour que ses systèmes de recherche s'ajustent."
---

## Les robots IA en un tableau

| Robot (user-agent) | Éditeur | À quoi il sert | Si tu le bloques |
| --- | --- | --- | --- |
| **OAI-SearchBot** | OpenAI | Faire apparaître des sites dans la recherche de ChatGPT | Ton site n'est pas affiché dans les réponses de recherche de ChatGPT |
| **GPTBot** | OpenAI | Collecter du contenu pouvant servir à entraîner les modèles | Ton contenu ne doit pas servir à l'entraînement ; pas d'effet annoncé sur la recherche |
| **ChatGPT-User** | OpenAI | Visiter une page quand un utilisateur le demande à ChatGPT | robots.txt « peut ne pas s'appliquer » |
| **OAI-AdsBot** | OpenAI | Vérifier les pages de destination des annonces ChatGPT | Comportement robots.txt non précisé |
| **Claude-SearchBot** | Anthropic | Indexer le web pour les réponses de recherche de Claude | Ton contenu n'est plus indexé pour la recherche, visibilité réduite |
| **Claude-User** | Anthropic | Lire une page quand un utilisateur pose une question à Claude | Claude ne peut plus récupérer ta page pour répondre |
| **ClaudeBot** | Anthropic | Collecter du contenu pouvant servir à l'entraînement | Tes futurs contenus sont exclus de l'entraînement |
| **PerplexityBot** | Perplexity | Faire apparaître et lier des sites dans les résultats de Perplexity | Perplexity recommande de l'autoriser ; il ne sert pas à l'entraînement |
| **Perplexity-User** | Perplexity | Actions demandées par un utilisateur | Ignore en général robots.txt |
| **Google-Extended** (jeton, pas un robot) | Google | Entraînement et ancrage des IA génératives de Google hors Search | Aucun effet sur Google Search ni sur le classement |

Sources : [documentation des robots OpenAI](https://developers.openai.com/api/docs/bots), [article d'aide Anthropic sur ses robots](https://support.claude.com/en/articles/8896518) (daté du 4 novembre 2026), [documentation des robots Perplexity](https://docs.perplexity.ai/docs/resources/perplexity-crawlers.md) et [page Google-Extended](https://developers.google.com/crawling/docs/google-extended) (mise à jour le 24 novembre 2026), consultées le 8 décembre 2026.

## Pourquoi une boutique ne doit pas tout bloquer ?

Chaque grand éditeur d'IA sépare désormais le robot qui **entraîne** ses modèles de celui qui **cherche** des pages pour répondre. Le premier ne t'apporte pas de visite. Le second décide si ta boutique peut être citée quand un acheteur demande « quelle marque de bougies naturelles acheter ? ».

Un `Disallow: /` sur tous les robots IA coupe donc les deux. OpenAI le dit clairement : un site qui refuse OAI-SearchBot n'est pas affiché dans les réponses de recherche de ChatGPT. Anthropic prévient aussi que bloquer Claude-SearchBot ou Claude-User peut réduire ta visibilité dans les réponses de Claude.

À l'inverse, bloquer GPTBot ou ClaudeBot n'a pas d'effet annoncé sur la recherche. OpenAI écrit que « chaque réglage est indépendant des autres », et donne l'exemple d'un site qui autorise OAI-SearchBot tout en refusant GPTBot.

## Et Google AI Overviews, ça passe par robots.txt ?

Non, et c'est le piège le plus courant. Le jeton **Google-Extended** contrôle l'usage de ton contenu pour l'entraînement et pour l'ancrage des produits d'IA générative de Google autres que Search. Google précise qu'il n'a pas d'effet sur l'inclusion dans Google Search et qu'il n'est pas un signal de classement.

Pour AI Overviews et AI Mode, la [page Google-Extended](https://developers.google.com/crawling/docs/google-extended) renvoie au réglage « Search generative AI control » de **Google Search Console**. D'après [Search Engine Journal](https://www.searchenginejournal.com/google-search-console-ai-reports-rolled-out-worldwide/587836/), Google l'a déployé avec des rapports de performance IA, pour tous les sites depuis le 31 août 2026 selon une note de Google. Ce réglage exclut le site d'AI Overviews, d'AI Mode et des fonctions d'IA générative de Discover.

Pour une boutique, désactiver ce réglage revient à renoncer à ces surfaces. Ne le touche que si tu as une raison précise.

## Que fait Shopify par défaut ?

**Shopify** génère un robots.txt par défaut qui « convient à la plupart des boutiques », selon sa [documentation développeurs](https://shopify.dev/docs/storefronts/themes/seo/robots-txt.md). Tu peux le remplacer en ajoutant un modèle `robots.txt.liquid` à ton thème. Cette documentation ne parle pas des robots IA.

D'après un [signalement publié le 6 octobre 2026 sur le forum développeurs Shopify](https://community.shopify.dev/t/robots-default-groups-returns-an-older-rule-set-than-the-robots-txt-shopify-serves-by-default/38352), le fichier servi par défaut commence par des instructions pour les agents (renvoi vers `/agents.md`, points d'accès UCP et MCP) et la règle « Checkouts are for humans ». Il ne contient pas de groupe dédié à un robot IA. [Digiday](https://digiday.com/marketing/shopify-has-quietly-set-boundaries-for-buy-for-me-ai-bots-on-merchant-sites/) avait relevé dès le 15 juillet 2025 une ligne qui n'autorise pas les agents « buy-for-me » à finaliser un paiement sans étape de vérification.

En clair : sur Shopify, les robots de recherche IA ne sont pas bloqués par le fichier par défaut décrit dans ce signalement, mais les agents ne doivent pas passer commande seuls. Ouvre `ton-domaine.com/robots.txt` pour vérifier ta propre boutique.

## Attention si tu modifies robots.txt.liquid

Le même signalement montre un piège : l'objet Liquid `robots.default_groups`, que les modèles utilisent pour reprendre les règles par défaut, renvoie un ancien jeu de règles, différent du fichier servi. Par exemple, `/search` est autorisé dans le fichier servi mais interdit dès que ton modèle boucle sur `default_groups`. Une personne de l'équipe Shopify a répondu le 7 octobre 2026 que l'équipe regardait pour mettre à jour l'objet et la documentation.

La documentation Shopify le reconnaît : le rendu du modèle « ne correspond pas toujours exactement » au fichier généré. Elle conseille de sauvegarder ton `/robots.txt` actuel et de comparer avant de publier.

Pour bloquer un seul robot, Shopify montre d'ajouter un groupe à la main, après les règles par défaut. Exemple pour refuser l'entraînement d'OpenAI et d'Anthropic sans toucher à la recherche :

```text
User-agent: GPTBot
Disallow: /

User-agent: ClaudeBot
Disallow: /
```

Anthropic indique aussi respecter l'extension non standard `Crawl-delay` si tu veux seulement ralentir ClaudeBot plutôt que le bloquer.

## Et sur WooCommerce ou PrestaShop derrière Cloudflare ?

Si ta boutique passe par ton propre compte **Cloudflare**, regarde ses réglages. Dans son [communiqué du 1er juillet 2025](https://www.cloudflare.com/en-ca/press/press-releases/2025/cloudflare-just-changed-how-ai-crawlers-scrape-the-internet-at-large/), Cloudflare annonce bloquer par défaut les robots IA sans permission, et demander à chaque nouveau domaine s'il veut les autoriser. Le communiqué ne précise pas si les domaines existants ont changé de réglage, mais indique que chaque client peut vérifier ses paramètres et réautoriser l'accès.

Un robots.txt qui autorise OAI-SearchBot ne sert à rien si Cloudflare le bloque en amont. Sur le [forum Shopify](https://community.shopify.com/t/cloudflare-s-new-default-ai-crawler-blocking-policy/554723), la question de l'effet sur les boutiques Shopify n'a pas reçu de réponse de l'équipe Shopify.

## Le robots.txt conseillé pour une boutique

| Robot | Ta boutique veut être recommandée par les IA | Tu refuses aussi l'entraînement |
| --- | --- | --- |
| OAI-SearchBot, Claude-SearchBot, Claude-User, PerplexityBot | Autoriser | Autoriser |
| GPTBot, ClaudeBot | Autoriser | Bloquer |
| Google-Extended | Autoriser | Bloquer |
| ChatGPT-User, Perplexity-User | robots.txt peut ne pas s'appliquer | robots.txt peut ne pas s'appliquer |
| Réglage IA de Search Console | Laisser activé | Laisser activé (il ne gère pas l'entraînement) |

## Comment choisir

- **Tu vends et tu veux être cité :** ne bloque aucun robot de recherche, vérifie ton `/robots.txt` et, si tu es sur Cloudflare, ses réglages robots IA.
- **Tu ne veux pas nourrir l'entraînement :** bloque GPTBot et ClaudeBot seulement ; d'après OpenAI et Anthropic, ta visibilité en recherche n'est pas touchée. Google-Extended couvre aussi l'ancrage dans les produits d'IA générative de Google autres que Search : le bloquer peut aussi te retirer de leurs réponses, sans effet sur Google Search.
- **Tu modifies robots.txt.liquid sur Shopify :** compare le résultat avec ton fichier actuel, notamment `/search`.
- **Tu veux savoir si ça change quelque chose :** autoriser les robots ne garantit pas d'être recommandé. Mesure ta présence réelle dans les réponses avec un [outil de visibilité IA](/visibilite-ia/meilleurs-outils-geo-ecommerce/).

Pour le fichier voisin, lis notre guide [llms.txt sur Shopify](/visibilite-ia/llms-txt-shopify-app-ou-natif/). Pour voir comment un concurrent est configuré, ouvre son `/robots.txt` en suivant notre méthode pour [analyser une boutique Shopify concurrente](/veille/analyser-boutique-shopify-concurrente/).

## À lire aussi

- [llms.txt sur Shopify : ta boutique en a déjà un, faut-il payer une app ?](/visibilite-ia/llms-txt-shopify-app-ou-natif/)
- [Les meilleurs outils GEO pour l'e-commerce en 2026](/visibilite-ia/meilleurs-outils-geo-ecommerce/)
- [Vendre dans ChatGPT, Gemini ou Copilot depuis la France : ce qui est ouvert](/visibilite-ia/vendre-dans-chatgpt-gemini-copilot-depuis-la-france/)
- [Combien de visites ChatGPT, Perplexity ou Gemini envoient à ta boutique ? Les mesurer dans GA4, Shopify et Search Console](/visibilite-ia/trafic-chatgpt-perplexity-boutique-ga4-shopify-search-console/)
