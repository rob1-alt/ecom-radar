---
title: "Données structurées sur Shopify : ton thème suffit-il ou faut-il une app de schema ? (prix décembre 2026)"
description: "Ce que le filtre structured_data de Shopify génère déjà, ce qui manque (avis, retours, livraison) et 6 apps JSON-LD comparées, avec le coût sur un an."
category: visibilite-ia
type: Guide
date: 2026-12-30
updated: 2026-12-30
readTime: 8
tools: ["Webrex: SEO Schema", "Schema Plus for SEO", "Ilana's JSON-LD for SEO", "SEO Schema Pro", "autoSchema", "Trusted Schema"]
cited: [0, 0, 0, 0]
sample: false
slug: donnees-structurees-shopify-app-schema-ou-theme-natif
answer: "Un thème Shopify qui utilise le filtre Liquid **structured_data** (c'est le cas de Dawn depuis mai 2024) génère déjà le JSON-LD Product ou ProductGroup avec nom, image, prix, devise et disponibilité, soit les champs requis par Google. Il ne génère pas les notes d'avis, et Google dit que les données structurées ne sont pas requises pour ses fonctions d'IA. Une app n'est utile que pour les avis, les politiques de retour et de livraison ou un thème mal codé : de 0 à 399 $/an selon les fiches Shopify App Store."
faq:
  - q: "Shopify ajoute-t-il des données structurées produit sans app ?"
    a: "Oui si ton thème utilise le filtre Liquid structured_data. D'après la documentation Shopify, il transforme un produit en Product (sans variantes) ou en ProductGroup (avec variantes), avec notamment marque, catégorie, description, image, nom et offres (prix, devise, disponibilité). Dawn l'utilise depuis mai 2024."
  - q: "Le JSON-LD natif de Shopify inclut-il les étoiles des avis ?"
    a: "Non. Sur le forum développeurs Shopify, un membre de l'équipe a confirmé en août 2025 que le filtre ne couvre que Product, ProductGroup et Article, et qu'il faut une app d'avis ou un code JSON-LD personnalisé pour la note moyenne."
  - q: "Faut-il des données structurées pour apparaître dans Google AI Overviews ou AI Mode ?"
    a: "Non selon Google. Son guide d'optimisation pour l'IA (mis à jour le 2 décembre 2026) indique que les données structurées ne sont pas requises pour la recherche générative et qu'aucun balisage schema.org spécial n'est nécessaire. Elles restent utiles pour les résultats enrichis."
  - q: "Où déclarer ma politique de retour pour Google ?"
    a: "Dans Merchant Center ou Search Console si tu peux : d'après la documentation Google mise à jour le 8 septembre 2026, ces réglages passent avant le balisage. Sinon, Google recommande une politique globale MerchantReturnPolicy sous Organization, sur une seule page du site."
  - q: "Quelle est l'app de données structurées la moins chère pour Shopify ?"
    a: "Trusted Schema est gratuite et Webrex: SEO Schema a un plan gratuit avec schema produit illimité. Pour les politiques de retour et de livraison, le plan Growth de Webrex affiche 83,88 $/an, prix relevés sur les fiches Shopify App Store en décembre 2026."
---

## Données structurées Shopify en un tableau

| Question | Réponse vérifiée | Source |
| --- | --- | --- |
| Shopify génère-t-il le JSON-LD produit ? | Oui, via le filtre Liquid `structured_data`, si ton thème l'utilise | [Documentation Shopify](https://shopify.dev/docs/api/liquid/filters/structured_data) |
| Quel type pour un produit avec variantes ? | ProductGroup (depuis juillet 2024), Product sans variantes | [Changelog Shopify](https://shopify.dev/changelog/liquid-structured_data-filter-supports-productgroup.md) |
| Dawn l'utilise-t-il ? | Oui, depuis la PR #3380 fusionnée le 30 mai 2024 | [GitHub Shopify/dawn](https://www.github.com/Shopify/dawn/pull/3380) |
| Les notes d'avis sont-elles incluses ? | Non | [Forum développeurs Shopify](https://community.shopify.dev/t/structured-data-should-add-support-for-rating/21484) |
| Faut-il du schema pour AI Overviews et AI Mode ? | Non, pas requis selon Google | [Guide Google](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide), mis à jour le 2 décembre 2026 |
| Combien coûte une app ? | De 0 à 399 $/an | Fiches Shopify App Store, décembre 2026 |

Pages consultées le 30 décembre 2026.

## Que génère Shopify sans app ?

Shopify fournit aux thèmes un filtre Liquid, `structured_data`, qui produit le JSON-LD d'un produit ou d'un article de blog. D'après la [documentation Shopify](https://shopify.dev/docs/api/liquid/filters/structured_data), un produit sans variantes sort en `Product`, un produit avec variantes en `ProductGroup`. L'exemple de la documentation contient la marque, la catégorie, la description, l'image, le nom, l'URL et les offres (prix, devise, disponibilité).

Le filtre n'accepte aucun paramètre : pour changer ce qu'il affiche, tu modifies la fiche produit dans l'admin Shopify. Le passage à `ProductGroup` date du [16 juillet 2024](https://shopify.dev/changelog/liquid-structured_data-filter-supports-productgroup.md), pour suivre les recommandations de Google.

Le thème Dawn utilise ce filtre depuis la [PR #3380](https://www.github.com/Shopify/dawn/pull/3380), fusionnée le 30 mai 2024. Pour un autre thème, ne suppose rien : teste une fiche produit dans l'outil de test des résultats enrichis de Google.

## Est-ce suffisant pour Google ?

Pour les champs obligatoires, oui. La [documentation Google sur les fiches marchands](https://developers.google.com/search/docs/appearance/structured-data/merchant-listing) exige `name`, `image` et `offers`, avec un prix et une devise dans l'offre. Le JSON-LD natif les contient.

Il manque surtout des champs recommandés. La documentation Shopify ne mentionne ni `sku`, ni `gtin`, ni note d'avis. Pour les avis, c'est confirmé : sur le [forum développeurs Shopify](https://community.shopify.dev/t/structured-data-should-add-support-for-rating/21484), un membre de l'équipe a répondu en août 2025 que le filtre ne couvre que Product, ProductGroup et Article. Il fallait alors une app d'avis ou un JSON-LD personnalisé. Une demande de fonctionnalité a été ouverte en septembre 2025, sans date de sortie annoncée dans le fil.

Pour les étoiles dans Google Shopping, c'est un autre circuit (flux d'avis via un partenaire agréé) : on l'a détaillé dans [Étoiles Google Shopping : comment les obtenir](/avis-clients/etoiles-google-shopping-avis-produits/).

## Les données structurées aident-elles à être cité par les IA ?

Google répond non pour ses propres fonctions d'IA. Son [guide d'optimisation pour l'IA](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide), mis à jour le 2 décembre 2026, indique : « Structured data isn't required for generative AI search, and there's no special schema.org markup you need to add. » Google conseille de les garder pour les résultats enrichis. Le même guide dit que les flux Merchant Center peuvent aider tes produits à apparaître dans les réponses d'IA.

Lors du Search Central Live de Zurich, une diapositive de Google a présenté comme un mythe l'idée qu'AI Mode lirait le JSON-LD brut de la page au moment de la requête, selon [Search Engine Journal](https://searchenginejournal.com/google-shows-how-structured-data-reaches-ai-mode-answers/600308) (4 décembre 2026). Le balisage est nettoyé et transformé en entités indexées, que AI Overviews et AI Mode utilisent ensuite.

Pour ChatGPT ou Perplexity, aucun éditeur n'a publié de règle équivalente dans les sources consultées. Nous n'avons pas de mesure Refine sur l'effet d'une app de schema : nous n'en affichons aucune. Pour mesurer ce que les IA t'envoient vraiment, voir [suivre le trafic ChatGPT et Perplexity dans GA4](/visibilite-ia/trafic-chatgpt-perplexity-boutique-ga4-shopify-search-console/).

## Retours et livraison : le balisage n'est pas le seul moyen

Les apps vendent souvent le balisage des politiques de retour et de livraison. Or la [documentation Google sur les politiques de retour](https://developers.google.com/search/docs/appearance/structured-data/return-policy), mise à jour le 8 septembre 2026, donne un ordre de priorité : l'API Content for Shopping, puis les réglages Merchant Center ou Search Console, puis le balisage au niveau produit, puis le balisage `Organization`. Si tu remplis Search Console et le balisage, Google n'utilise que Search Console.

Si tu n'utilises pas ces réglages, Google recommande une politique globale sous `Organization`, sur une seule page du site, plutôt qu'un bloc sur chaque produit. La fiche marchand de Google dit la même chose pour la livraison.

## Les 6 apps de données structurées comparées

| App | Éditeur | Plan gratuit | Plans payants | Retours et livraison | Avis sur la fiche | Relevé |
| --- | --- | --- | --- | --- | --- | --- |
| **Webrex: SEO Schema** | Webrex | Oui : schema produit illimité, variantes, Organization, Breadcrumb, Article | Growth 9,99 $/mois ou 83,88 $/an ; Pro 29,99 $/mois ou 251,88 $/an | Oui dès Growth (2 pays), 5 pays en Pro | 4,9 (834 avis), Built for Shopify | 13 déc. |
| **Schema Plus for SEO** | SchemaPlus Inc. | Non (essai 14 jours) | Lite 10,99 $/mois (5 produits) ; Essential 17,99 $/mois (250 produits) ; Premium 28,99 $/mois ou 278,30 $/an (illimité) | Premium seulement | 4,9 (594 avis) | 7 déc. |
| **Ilana's JSON-LD for SEO** | Ilana Davis LLC | Non (essai 7 jours) | Annual Pro 399 $/an | Non mentionné dans la liste des fonctions | 4,9 (441 avis) | 10 déc. |
| **SEO Schema Pro** | KBiz | Oui : 10 produits, 5 collections, Organization, Breadcrumb | Pro 7,99 $/mois ou 86,29 $/an (illimité) | Non mentionné | 5,0 (2 avis) | 28 nov. |
| **autoSchema** | Ollie | Non (essai 14 jours) | 4,99 $/mois ou 48 $/an | Non mentionné | 5,0 (26 avis), Built for Shopify | 11 déc. |
| **Trusted Schema** | Trusted apps | Oui, app gratuite | Aucun | Non mentionné | 5,0 (1 avis) | 23 nov. |

Tarifs lus sur les fiches Shopify App Store de [Webrex](https://apps.shopify.com/webrex-seo-schema), [Schema Plus](https://apps.shopify.com/schema-plus), [Ilana's JSON-LD for SEO](https://apps.shopify.com/json-ld-for-seo), [SEO Schema Pro](https://apps.shopify.com/seo-schema-pro), [autoSchema](https://apps.shopify.com/autoschema-google-structures) et [Trusted Schema](https://apps.shopify.com/trusted-schema), consultées le 30 décembre 2026 ; la colonne « Relevé » donne la date de la version de la fiche lue (2026). Les prix sont affichés en dollars, pas en euros.

### Webrex: SEO Schema

Le plan gratuit couvre le schema produit illimité, y compris chaque variante, plus Organization, LocalBusiness, Breadcrumb et Article. Le schema des avis (Judge.me, Loox et 35 apps selon la fiche) et les politiques de retour et de livraison commencent au plan Growth. La fiche est traduite en français.

### Schema Plus for SEO

Le nombre de produits balisés dépend du plan : 5 en Lite, 250 en Essential, illimité en Premium. Organization arrive en Essential, les politiques de retour et de livraison en Premium. La fiche liste Growave, Judge.me, Okendo, Stamped.io et Yotpo parmi les apps d'avis compatibles. Interface disponible en français.

### Ilana's JSON-LD for SEO

Un seul plan annuel à 399 $, avec un audit des données structurées et la compatibilité Merchant Center, avec ou sans flux. La fiche annonce plus de 20 apps d'avis compatibles, dont Judge.me, Klaviyo Reviews et Stamped.io. Interface en anglais.

### SEO Schema Pro, autoSchema et Trusted Schema

Trois options légères. SEO Schema Pro est gratuite jusqu'à 10 produits. autoSchema coûte 48 $/an avec un essai de 14 jours. Trusted Schema est gratuite et annonce la compatibilité avec Judge.me, Loox, Okendo, Stamped et Yotpo. Aucune des trois fiches ne mentionne les politiques de retour et de livraison, et les deux dernières n'ont que peu d'avis.

## Combien ça coûte sur un an pour un catalogue illimité ?

| Besoin | App | Coût annuel affiché |
| --- | --- | --- |
| Schema produit seulement | Webrex (Free) ou Trusted Schema | 0 $ |
| Produit + avis, sans retours | autoSchema | 48 $ |
| Produit + avis + retours et livraison | Webrex Growth | 83,88 $ |
| Produit + avis + retours et livraison | Schema Plus Premium | 278,30 $ |
| Audit et compatibilité Merchant Center | Ilana's JSON-LD for SEO | 399 $ |

Calcul à partir des prix annuels des fiches ci-dessus. Pour autoSchema, la fiche promet « review stars » sans lister les apps d'avis prises en charge : vérifie la tienne pendant l'essai.

## Attention aux doublons

Une app ajoute son propre JSON-LD. Si ton thème garde le sien, la page porte deux blocs Product. Schema Plus, Webrex (Pro) et Trusted Schema annoncent la suppression des balisages en double sur leurs fiches. Avec une autre app, ou si tu codes ton propre bloc, retire celui du thème. Teste ensuite une fiche produit dans l'outil de test des résultats enrichis.

## Comment choisir

- **Ton thème utilise `structured_data` et tu n'as pas d'avis** : pas d'app. Déclare tes retours et ta livraison dans Merchant Center ou Search Console.
- **Tu veux les étoiles dans les résultats Google** : vérifie d'abord si ton app d'avis ajoute déjà la note au JSON-LD. Sinon, Webrex Growth ou autoSchema sont les moins chers du tableau.
- **Ton thème ne génère rien, ou mal** : Webrex Free ou Trusted Schema pour commencer à 0 $.
- **Tu veux un audit et un suivi** : Schema Plus Premium ou Ilana's JSON-LD for SEO, les plus chers du comparatif.
- **Tu vises les réponses d'IA** : une app de schema n'est pas la priorité selon Google. Regarde plutôt ton flux Merchant Center et ton [fichier llms.txt](/visibilite-ia/llms-txt-shopify-app-ou-natif/).

## À lire aussi

- [llms.txt sur Shopify : ta boutique en a déjà un, faut-il payer une app ?](/visibilite-ia/llms-txt-shopify-app-ou-natif/)
- [Étoiles Google Shopping : comment les obtenir et combien ça coûte](/avis-clients/etoiles-google-shopping-avis-produits/)
- [Combien de visites ChatGPT, Perplexity ou Gemini envoient à ta boutique ?](/visibilite-ia/trafic-chatgpt-perplexity-boutique-ga4-shopify-search-console/)
