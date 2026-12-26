---
title: "Changer d'app d'avis sur Shopify sans perdre ses avis : quitter Yotpo, Loox, Okendo ou Avis Vérifiés (décembre 2026)"
description: "Ce qui se transfère vraiment (photos, vidéos, badge vérifié, étoiles Google) quand tu quittes Yotpo, Loox, Okendo, Stamped ou Avis Vérifiés, et le coût après migration. Relevé en décembre 2026."
category: avis-clients
type: Guide
date: 2026-12-19
updated: 2026-12-19
readTime: 8
tools: ["Yotpo", "Judge.me", "Loox", "Okendo", "Stamped", "Avis Vérifiés", "Trusted Shops"]
cited: [0, 0, 0, 0]
sample: false
answer: "Oui, tu peux changer d'app d'avis sans perdre tes avis, mais pas tout se transfère. Vers **Judge.me**, les avis venant de **Yotpo**, **Loox** ou **Stamped** peuvent garder le statut vérifié s'ils ont été synchronisés avec Shopify ; ceux d'**Okendo** ou d'un tableur arrivent non vérifiés et n'alimentent pas Google Shopping. Les vidéos ne suivent pas automatiquement. Exporte tout avant de désinstaller : l'app Yotpo Product Reviews n'était plus installable depuis le Shopify App Store à la mi-décembre 2026."
faq:
  - q: "Peut-on garder le badge « vérifié » en changeant d'app d'avis ?"
    a: "Parfois. Judge.me peut vérifier les avis importés de Loox, Yotpo ou Stamped s'ils sont reliés, dans les métaobjets Shopify, à un client, une commande et un produit. Les avis importés d'Okendo ou d'un tableur restent non vérifiés, d'après son aide consultée le 19 décembre 2026. Loox et Okendo prévoient une colonne « achat vérifié » dans leur modèle de fichier."
  - q: "L'app Yotpo est-elle encore disponible sur Shopify ?"
    a: "La fiche de Yotpo Product Reviews indiquait le 16 décembre 2026 que l'app n'est pas disponible actuellement sur le Shopify App Store. Yotpo écrit que sa plateforme et ses services restent disponibles. Nous n'avons trouvé aucune explication publique de Yotpo ou de Shopify sur ce retrait."
  - q: "Est-ce que je perds mes étoiles Google Shopping en migrant ?"
    a: "C'est possible. Chez Judge.me, seuls les avis vérifiés entrent dans le flux Google Shopping, et Google demande au moins 50 avis produits. Si tes avis arrivent non vérifiés, tu repars de zéro pour ce flux."
  - q: "Peut-on récupérer ses avis en quittant Avis Vérifiés ?"
    a: "Oui. Les conditions de Skeepers (annexe 1, version 6.0 du 1er mai 2025) prévoient que tu peux récupérer tes avis à tout moment dans ton back-office, et demander leur remise après le contrat, pendant cinq ans après le dépôt de chaque avis. Le widget, lui, doit être retiré dès la fin du contrat."
---

## Ce qui se transfère, app par app

Deux questions comptent : ce que ton app actuelle te laisse sortir, et ce que la nouvelle accepte. Voici d'abord la sortie.

| App que tu quittes | Comment exporter | Photos et vidéos | Ce qui manque |
| --- | --- | --- | --- |
| **Yotpo** | Manage > Reviews > Export, CSV reçu par email (jusqu'à 1 h), y compris sur le plan Free | Liens vers les photos et vidéos | Questions-réponses ; parfois les avis des dernières 24 h |
| **Loox** | Manage Reviews, CSV séparés pour avis produits et avis boutique | Non précisé dans l'aide | Non précisé dans l'aide |
| **Okendo** | Settings > Import/Export, lien reçu par email | Liens vers les photos et vidéos | Questions-réponses : export à partir du plan Growth |
| **Judge.me** | Reviews > Export, dès le plan gratuit, 100 000 avis par fichier | Photos oui, vidéos non | Statut vérifié, SKU, commande, tags |
| **Stamped** | Fichier du tableau de bord | Photos absentes du fichier : demander un export complet au support | Non vérifié par nous |
| **Avis Vérifiés** | Récupération depuis le back-office | Non précisé dans les conditions | Le widget s'arrête avec le contrat |

Sources consultées le 19 décembre 2026 : aides de [Yotpo](https://support.yotpo.com/docs/exporting-reviews-from-yotpo), [Loox](https://help.loox.io/article/21-how-do-i-export-my-reviews), [Okendo](https://support.okendo.io/en/articles/13909417-exporting-data-from-okendo) et [Judge.me](https://judge.me/help/en/articles/8236266-exporting-reviews) ; pour Stamped, [guide de migration de Judge.me](https://judge.me/help/en/articles/10837266-migrating-reviews-from-stamped-to-judge-me) ; pour Avis Vérifiés, [annexe 1 des conditions Skeepers](https://skeepers.io/app/uploads/2025/09/20250501-Annexe-1-Description-des-solutions-V6.0.pdf).

## Que se passe-t-il avec Yotpo en décembre 2026 ?

Si tu es chez Yotpo, la question est devenue urgente. Les faits établis :

- **Incident de sécurité.** Dans son [avis officiel](https://www.yotpo.com/blog/notice-of-security-incident.md), mis à jour le 14 décembre 2026, Yotpo confirme un accès non autorisé à des données, dont celles de certaines boutiques clientes : noms, emails, téléphones, détails de commandes et de produits, selon les cas. L'accès est décrit comme contenu.
- **Boutiques concernées.** Elles ont reçu une notification avec un rapport le 12 décembre. Yotpo recommande à tous ses clients de renouveler leurs clés API.
- **App indisponible.** La [fiche Shopify de Yotpo Product Reviews](https://apps.shopify.com/yotpo-social-reviews) indiquait le 16 décembre que l'app n'est pas disponible sur l'App Store. [ProveSource](https://provesrc.com/blog/yotpo-data-breach/) faisait le même constat le 17 décembre. Aucune raison officielle n'a été donnée : ne relie pas les deux faits comme une certitude.

Yotpo écrit que ses services restent disponibles. Si tu l'utilises, **ne désinstalle pas l'app avant d'avoir exporté tes avis** : tu pourrais ne pas pouvoir la réinstaller.

### Et côté RGPD ?

Si Yotpo t'a signalé que des données de tes clients sont concernées, c'est ta boutique, en tant que responsable de traitement, qui doit évaluer le risque. La [CNIL](https://www.cnil.fr/fr/violations-de-donnees-personnelles-les-regles-suivre) demande une notification dans un délai maximal de 72 h en cas de risque pour les personnes, une information des clients en cas de risque élevé, et une trace dans ton registre dans tous les cas. Changer d'app ne t'en dispense pas. Ceci n'est pas un conseil juridique.

## Quelle app accepte quoi à l'import ?

| App d'arrivée | Statut « vérifié » des avis importés | Photos et vidéos | Limites |
| --- | --- | --- | --- |
| **Judge.me** | Possible depuis Loox, Yotpo et Stamped (via Shopify). Non depuis Okendo ou un tableur | Photos oui (Yotpo, tableur) ; vidéos à ajouter à la main | 10 Mo par fichier et plafond quotidien (guides Yotpo et Stamped) |
| **Loox** (fichier personnalisé) | Colonne `verified_purchase` | 5 photos par avis ; pas de vidéos | 100 000 avis par boutique, 15 Mo ; pas d'avis boutique |
| **Okendo** (modèle d'import) | Colonne `isVerifiedBuyer`, « false » par défaut | Photos et vidéos par lien | Non précisées |
| **Yotpo** | Premium et Enterprise ; importés en « Anonymous » sur les autres plans | À partir du plan Pro | 100 000 avis par import |
| **Trusted Shops** | Non : marqués « importés » et exclus de la note moyenne | Non précisé | Affichés sur le profil s'ils ont 12 mois maximum |

Sources consultées le 19 décembre 2026 : [avis vérifiés chez Judge.me](https://judge.me/help/en/articles/8376284-verified-reviews), [import Yotpo vers Judge.me](https://judge.me/help/en/articles/10826029-importing-reviews-from-yotpo), [import Okendo vers Judge.me](https://judge.me/help/en/articles/11697859-migrating-reviews-from-okendo-to-judge-me), [fichier personnalisé Loox](https://help.loox.io/article/60-how-do-i-import-reviews-custom-file), [modèle Okendo](https://support.okendo.io/en/articles/2057320-importing-reviews-using-the-okendo-import-template), [import Yotpo](https://support.yotpo.com/v1/docs/importing-reviews-to-yotpo), [import Trusted Shops](https://help.etrusted.com/hc/en-gb/articles/23970884732434-How-can-I-import-reviews-I-have-collected-from-other-providers-into-eTrusted).

Ne coche « achat vérifié » que pour les avis dont tu peux prouver l'achat. Présenter un avis comme contrôlé sans l'avoir vérifié t'expose : voir [ce que la loi impose sur les avis clients](/avis-clients/avis-clients-obligations-legales-boutique-en-ligne/).

## Pourquoi certains avis restent vérifiés et d'autres non ?

Shopify a un format d'avis commun, le [métaobjet « product review »](https://shopify.dev/docs/apps/build/metaobjects/standard-review-metaobject), réservé aux apps approuvées. Quand ton ancienne app y a synchronisé un avis, la nouvelle peut le retrouver avec son statut.

Chez Judge.me, l'avis doit être relié à un client, une commande et un produit. Depuis Yotpo, c'est la colonne « Metaobject handle » du CSV qui sert de clé : sans elle, tout arrive non vérifié. **N'ouvre pas et ne nettoie pas ce fichier à la légère**, et garde une copie intacte.

Autre piège : l'export de Judge.me ne contient pas le statut vérifié. Le jour où tu quittes Judge.me, ce fichier seul ne suffira pas à le prouver.

## Et les étoiles Google Shopping ?

Dans Judge.me, seuls les avis vérifiés entrent dans le flux Google Shopping, et le compteur se met à jour chaque semaine. Google demande [au moins 50 avis produits](/avis-clients/etoiles-google-shopping-avis-produits/).

Exemple : tu importes 300 avis, dont 40 retrouvés comme vérifiés. Tes 300 avis peuvent s'afficher sur ta boutique, mais seulement 40 comptent pour le flux : il t'en manque 10. Regarde ce chiffre **avant** de couper l'ancienne app.

## Combien ça coûte après la migration ?

Prix mensuels à 1 000 commandes par mois, avec le premier plan payant qui couvre ce volume (Judge.me a aussi un plan gratuit, sans Google Shopping) :

| App | Plan | Prix par mois |
| --- | --- | --- |
| **Judge.me** | Awesome (Google Shopping inclus) | 15 $ |
| **Okendo** | Growth, jusqu'à 1 500 commandes | 119 $ |
| **Yotpo** | Starter, prix à 1 000 commandes | 129 $ |
| **Loox** | Convert : 49,99 $ + 3 tranches de 50 $ (Google inclus) | 199,99 $ |

Tarifs en dollars américains, relevés entre le 17 et le 19 décembre 2026 sur la [page tarifs de Judge.me](https://judge.me/pricing), les fiches Shopify d'[Okendo](https://apps.shopify.com/okendo-reviews) et de [Loox](https://apps.shopify.com/loox), et la [page tarifs de Yotpo](https://www.yotpo.com/pricing/reviews/). Calcul Radar Ecom pour Loox, en tranches entières de 300 commandes.

Une incohérence à connaître : les guides de migration de Judge.me indiquent que l'import est disponible sur le plan gratuit, alors que sa page tarifs range « Import & Sync Reviews » dans Awesome. Vérifie dans l'app avant de choisir ton plan. Prévois aussi de payer les deux apps pendant le recouvrement.

## Quitter Avis Vérifiés : lis ton contrat d'abord

Trois clauses des documents publics de Skeepers changent le calendrier :

- **Préavis.** Les [conditions générales](https://skeepers.io/app/uploads/2025/09/20250915-CG-Skeepers-VF-V-7.0-du-20250915.pdf) (version 7.0 du 15 septembre 2025) prévoient une reconduction tacite d'un an, sauf dénonciation par lettre recommandée au moins trois mois avant. Ton devis signé prévaut.
- **Widget.** Il est interdit dès la fin du contrat, sous astreinte de 100 € par jour et par URL, d'après l'[annexe 1](https://skeepers.io/app/uploads/2025/09/20250501-Annexe-1-Description-des-solutions-V6.0.pdf). Retire le code de ton thème le jour même.
- **Avis.** Ils restent récupérables, mais Judge.me ne liste pas de guide de migration dédié à Avis Vérifiés : par tableur, ils arrivent non vérifiés.

Pour choisir la suite, vois les [alternatives à Avis Vérifiés](/avis-clients/alternatives-avis-verifies-shopify-prix/).

## La migration en 7 étapes

1. Note tes chiffres de départ : nombre d'avis, note moyenne, nombre d'avis avec photo.
2. Exporte tout, sans filtre, et garde une copie intacte du fichier.
3. Copie à la main ce qui ne sort pas (questions-réponses Yotpo, par exemple) et télécharge les vidéos.
4. Installe la nouvelle app et importe, avec l'option de vérification activée si elle existe.
5. Compare avec tes chiffres de départ et compte les avis **vérifiés**.
6. Refais un dernier export juste avant la coupure, pour les avis arrivés entre-temps. Chez Judge.me, réimporter le même fichier Yotpo crée des doublons : n'importe que les nouveaux.
7. Retire les anciens widgets, puis désinstalle et résilie en dernier.

## À lire aussi

- [3 alternatives à Yotpo : prix et plans comparés](/avis-clients/alternatives-yotpo/)
- [Judge.me vs Loox](/avis-clients/judge-me-vs-loox/)
- [Alternatives à Avis Vérifiés sur Shopify](/avis-clients/alternatives-avis-verifies-shopify-prix/)
- [Avis clients sur WooCommerce : natif, CusRev, Avis Garantis ou Trustpilot ?](/avis-clients/avis-clients-woocommerce-plugin-gratuit-cusrev-avis-garantis-trustpilot/)
