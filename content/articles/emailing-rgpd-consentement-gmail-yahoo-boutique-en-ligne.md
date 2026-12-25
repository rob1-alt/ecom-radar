---
title: "Emailing e-commerce en France : consentement CNIL et règles Gmail, Yahoo, Outlook (2026)"
description: "Consentement, case pré-cochée, clients existants, désinscription en un clic, DMARC, seuil de 5 000 emails/jour : les règles et les réglages Shopify, Klaviyo et Brevo. Vérifié le 11 décembre 2026."
category: emailing
type: Guide
date: 2026-12-11
updated: 2026-12-11
readTime: 8
tools: ["Shopify Messaging", "Klaviyo", "Brevo"]
cited: [0, 0, 0, 0]
sample: false
answer: "En France, un email promotionnel à un particulier exige son **consentement préalable** (case non pré-cochée), sauf s'il est déjà client et que tu lui proposes des produits analogues ; chaque email doit permettre de se désinscrire simplement. Côté messageries, **Gmail** et **Yahoo** demandent à tous un taux de spam sous 0,3 %, et au-delà d'environ 5 000 emails par jour : SPF, DKIM, DMARC et désinscription en un clic. **Outlook** rejette depuis le 5 mai 2025 les domaines de plus de 5 000 emails/jour non authentifiés. **Klaviyo**, **Brevo** et **Shopify Messaging** gèrent une partie de ces règles, mais l'authentification de ton domaine reste à faire."
faq:
  - q: "Ai-je le droit d'envoyer ma newsletter à tous mes clients sans leur consentement ?"
    a: "Seulement s'ils ont réellement acheté chez toi et que l'email porte sur des produits ou services analogues de ta propre entreprise. La CNIL précise que cette exception ne s'applique pas à une personne qui a seulement créé un compte sans jamais acheter. Chaque message doit permettre de s'opposer simplement aux envois suivants."
  - q: "Le double opt-in est-il obligatoire en France ?"
    a: "La page de la CNIL consultée le 11 décembre 2026 ne l'impose pas : elle exige un consentement libre, spécifique, éclairé et univoque, recueilli par un acte positif. Brevo écrit lui aussi que le RGPD n'exige pas le double opt-in, mais le recommande. Il sert surtout à prouver le consentement et à garder une liste propre."
  - q: "Puis-je pré-cocher la case newsletter au checkout Shopify ?"
    a: "Pas pour des particuliers en France : la CNIL écrit que l'utilisation d'une case pré-cochée est interdite. Shopify permet de choisir les régions où la case est pré-cochée : vérifie que la France n'en fait pas partie."
  - q: "Combien de temps garder les emails de mes prospects ?"
    a: "Selon le référentiel CNIL sur la gestion commerciale : 3 ans à compter de la collecte ou du dernier contact pour un prospect, et pour un client, la durée de la relation commerciale puis 3 ans. Ouvrir un email ne compte pas comme un contact, cliquer sur un lien oui. À l'échéance, tu peux redemander l'accord ; sans réponse positive et explicite, supprime ou archive."
  - q: "J'envoie moins de 5 000 emails par jour : les règles Gmail me concernent-elles ?"
    a: "En partie. Pour tous les expéditeurs, Gmail demande SPF ou DKIM, des enregistrements DNS valides, TLS et un taux de spam sous 0,3 %. DMARC, l'alignement et la désinscription en un clic sont exigés au-delà d'environ 5 000 messages par jour vers des comptes Gmail personnels, et Gmail précise qu'un expéditeur qui a franchi ce seuil une fois reste considéré comme expéditeur en masse."
---

## L'essentiel en un tableau

| Règle | Qui est concerné | Ce que tu dois faire | Source |
| --- | --- | --- | --- |
| Consentement préalable | Emails commerciaux à des particuliers | Case à cocher non pré-cochée, distincte des CGV | CNIL (L34-5 CPCE, RGPD) |
| Exception clients | Personnes qui ont déjà acheté | Produits analogues de ta propre entreprise uniquement | CNIL |
| Désinscription dans chaque email | Tous tes emails commerciaux | Identifier l'expéditeur, lien d'opposition simple | CNIL |
| Durée de conservation | Prospects et clients | 3 ans après la collecte ou le dernier contact (prospect), ou après la fin de la relation (client) | Référentiel CNIL |
| SPF ou DKIM, spam < 0,3 % | Tous les expéditeurs vers Gmail et Yahoo | Authentifier ton domaine, surveiller les plaintes | Google, Yahoo |
| SPF + DKIM + DMARC, désinscription en un clic | Plus de ~5 000 emails/jour vers Gmail ; expéditeurs en masse chez Yahoo | DMARC au moins `p=none`, domaine aligné, en-tête List-Unsubscribe | Google, Yahoo |
| SPF + DKIM + DMARC | Plus de 5 000 emails/jour vers Outlook, Hotmail, Live | Sinon rejet (erreur 550 5.7.515) depuis le 5 mai 2025 | Microsoft |

Sources : [CNIL, prospection commerciale par courrier électronique](https://www.cnil.fr/fr/la-prospection-commerciale-par-courrier-electronique-sms-mms-et-automate-dappel) (page mise à jour le 10 juin 2026), [référentiel CNIL sur la gestion commerciale](https://Cnil.fr/sites/cnil/files/atoms/files/referentiel_traitements-donnees-caractere-personnel_gestion-activites-commerciales.pdf), [consignes Google pour les expéditeurs](https://support.google.com/mail/answer/81126?hl=en) et [FAQ](https://support.google.com/mail/answer/14229414?hl=en), [bonnes pratiques Yahoo](https://senders.yahooinc.com/best-practices), [annonce Microsoft pour Outlook](https://techcommunity.microsoft.com/blog/microsoftdefenderforoffice365blog/strengthening-email-ecosystem/4399730). Pages consultées le 11 décembre 2026.

Ce guide résume des textes publics, il ne remplace pas l'avis d'un juriste.

## Faut-il le consentement de tes clients pour leur envoyer des promos ?

Pour un particulier, la règle est le **consentement préalable**. La CNIL le veut libre, spécifique, éclairé et univoque, donné par un acte positif. Accepter tes conditions générales ne suffit pas, et la CNIL écrit que « l'utilisation d'une case pré-cochée est interdite ». Le consentement se retire à tout moment.

Il existe une exception pour tes **clients existants** : tu peux leur écrire sans consentement préalable si l'email porte sur des produits ou services analogues de ta propre entreprise. La CNIL précise qu'elle ne joue pas si aucune vente n'a eu lieu, même si la personne a créé un compte. Un inscrit au compte client sans commande reste donc un prospect.

En **B2B**, la prospection peut reposer sur l'intérêt légitime si le message est en rapport avec la profession de la personne. Dans tous les cas, chaque email doit identifier l'expéditeur et offrir un moyen simple de refuser les envois suivants. Textes cités par la CNIL : articles L32 et L34-5 du code des postes et des communications électroniques, articles 4.11, 6, 7 et 21 du RGPD.

## Le double opt-in est-il obligatoire ?

Non, d'après les pages consultées. La CNIL ne l'impose pas, et Brevo écrit dans son aide que le RGPD n'exige pas le double opt-in tout en le recommandant. L'article 7 du RGPD, cité par la CNIL, t'oblige en revanche à pouvoir démontrer le consentement : un email de confirmation daté est une preuve simple.

Le coût du double opt-in : une partie des inscrits ne confirme jamais. Chez Brevo, un contact qui ne confirme pas n'est pas ajouté à ta liste.

## Combien de temps garder une adresse email ?

Le [référentiel CNIL sur la gestion commerciale](https://Cnil.fr/sites/cnil/files/atoms/files/referentiel_traitements-donnees-caractere-personnel_gestion-activites-commerciales.pdf) donne deux durées :

- **Prospect** (jamais acheté) : 3 ans à compter de la collecte ou du dernier contact.
- **Client** : pendant la relation commerciale, puis 3 ans (à partir de la fin de la relation, d'un achat, de la fin d'une garantie ou du dernier contact).

Ouvrir un email ne compte pas comme un contact ; cliquer sur un lien, si. À l'échéance, tu peux redemander à la personne si elle veut encore recevoir tes offres. Sans réponse positive et explicite, supprime ou archive. Dans Klaviyo ou Brevo, un segment « aucun clic ni achat depuis 3 ans » fait le tri.

## Quelles règles imposent Gmail, Yahoo et Outlook ?

Ces règles ne viennent pas de la loi mais des messageries : si tu ne les respectes pas, tes emails n'arrivent pas.

### Gmail

Pour **tous les expéditeurs** : SPF ou DKIM, DNS direct et inverse valides, TLS, format RFC 5322 et un taux de spam sous 0,3 % dans Postmaster Tools. Google conseille de rester sous 0,10 %.

Au-delà d'**environ 5 000 messages par jour** vers des comptes Gmail personnels : SPF **et** DKIM, DMARC (la politique `p=none` suffit), domaine du « De : » aligné sur SPF ou DKIM, désinscription en un clic pour les emails marketing plus un lien visible dans le corps. Google recommande de traiter les désinscriptions sous 48 heures. Un expéditeur qui a franchi le seuil une fois reste considéré comme expéditeur en masse, et Google indique durcir l'application des règles depuis novembre 2025.

Les emails transactionnels (réinitialisation de mot de passe, confirmation) n'ont pas besoin de la désinscription en un clic.

### Yahoo

Tous les expéditeurs : SPF ou DKIM, taux de spam sous 0,3 %. Expéditeurs en masse : SPF et DKIM, DMARC au moins `p=none` qui passe, en-tête List-Unsubscribe fonctionnel (méthode POST RFC 8058 recommandée) et désinscriptions honorées **sous 2 jours**.

### Outlook, Hotmail, Live

Microsoft vise les domaines qui envoient **plus de 5 000 emails par jour** : SPF, DKIM et DMARC au moins `p=none` aligné. Depuis le 5 mai 2025, les messages non conformes sont rejetés avec l'erreur « 550; 5.7.515 Access denied ». Microsoft recommande aussi un lien de désinscription bien visible.

## Ce que Shopify, Klaviyo et Brevo font pour toi (et ce qui reste à faire)

| Outil | Fait automatiquement | À faire toi-même |
| --- | --- | --- |
| **Shopify Messaging** | SPF et DKIM via les enregistrements CNAME de Shopify ; réécrit l'expéditeur en `store+123@shopifyemail.com` si ton domaine n'est pas authentifié | Ajouter un enregistrement DMARC (la configuration automatique ne le fait pas) ; régler la case marketing du checkout ; activer le double opt-in si tu le veux |
| **Klaviyo** | En-têtes de désinscription en un clic sur les emails marketing ; SPF et DKIM sur le domaine partagé klaviyomail.com | Domaine d'envoi personnalisé pour les gros volumes (le domaine partagé n'est pas aligné sur ton adresse) ; DMARC sur ton domaine racine |
| **Brevo** | En-tête List-Unsubscribe (RFC 8058) et lien visible ; enregistrements PTR ; remplace temporairement une adresse gratuite par une adresse brevosend.com | Envoyer depuis ton propre domaine ; l'authentifier avec DKIM et DMARC |

Sources : [aide Shopify sur l'adresse d'expéditeur](https://help.shopify.com/en/manual/intro-to-shopify/initial-setup/setup-your-email), [aide Shopify sur la collecte des contacts](https://help.shopify.com/en/manual/promoting-marketing/create-marketing/customer-contact-information), [FAQ délivrabilité Klaviyo](https://help.klaviyo.com/hc/en-us/articles/16425927010075), [guide double opt-in Klaviyo](https://help.klaviyo.com/hc/en-us/articles/115005251108), [aide Brevo sur les exigences Gmail, Yahoo et Microsoft](https://help.brevo.com/hc/en-us/articles/14925263522578), [aide Brevo sur le double opt-in](https://help.brevo.com/hc/en-us/articles/208733449). Consultées le 11 décembre 2026.

### Shopify Messaging

Sur le checkout, Shopify te laisse choisir **dans quelles régions la case marketing est pré-cochée**. Pour des clients français, elle ne doit pas l'être : si tu ne sélectionnes aucune région, elle n'est jamais pré-cochée. Le double opt-in s'active dans **Settings > Notifications > Customer notifications**, section « Marketing double opt-in », option « Customer marketing confirmation » (libellés de l'aide Shopify en anglais), et nécessite le canal Boutique en ligne. Les abonnés inscrits avant l'activation n'ont pas à confirmer.

Côté domaine, la configuration automatique (Cloudflare, GoDaddy, IONOS, domaines achetés chez Shopify) ne crée pas d'enregistrement DMARC. Shopify propose `v=DMARC1; p=none` et rappelle qu'un domaine ne doit avoir qu'un seul enregistrement DMARC. Pour le prix de l'outil, vois notre [analyse du coût de Shopify Email](/emailing/shopify-email-prix-limites-vs-klaviyo-brevo/).

### Klaviyo

Le mode d'inscription se règle par liste : **Audience > Lists & segments**, choisis la liste, puis **Settings > Consent** (libellés de l'aide Klaviyo). Les listes SMS utilisent le double opt-in. Klaviyo ajoute seul les en-têtes de désinscription en un clic ; c'est le domaine d'envoi personnalisé qu'il te faut configurer dès que tu dépasses 5 000 emails par jour vers Gmail, sinon le domaine partagé n'est pas aligné sur ton adresse et peut déclencher un avertissement dans Gmail.

### Brevo

Sur un formulaire créé dans Brevo, coche l'option « Double confirmation ». Pour un formulaire externe, il faut une automatisation de double opt-in dédiée. Brevo présente le remplacement de ton adresse par une adresse brevosend.com comme une solution temporaire : authentifie ton domaine. Pour comparer les deux outils sur le prix, lis notre [face-à-face Klaviyo vs Brevo](/emailing/klaviyo-vs-brevo/).

## Ta checklist en 6 points

1. **Case newsletter non pré-cochée** pour la France, sur le checkout comme sur les pop-ups.
2. **Clients sans achat = prospects** : pas d'email promo sans consentement.
3. **Lien de désinscription** visible dans chaque email, traité sous 48 heures.
4. **Domaine authentifié** : SPF, DKIM et un seul enregistrement DMARC (au moins `p=none`).
5. **Taux de spam sous 0,3 %** (idéalement sous 0,1 %), suivi dans Google Postmaster Tools.
6. **Nettoyage à 3 ans** des contacts sans clic ni achat, après une dernière demande d'accord.

Le SMS a ses propres contraintes (identifiant d'expéditeur, désabonnement) : vois notre guide [SMS marketing en France](/emailing/prix-sms-marketing-france-brevo-klaviyo-omnisend/).

## Comment on a vérifié

Les règles juridiques viennent des pages de la CNIL, consultées le 11 décembre 2026 ; nous n'avons pas relu les articles du code des postes sur Légifrance. Les exigences des messageries viennent des pages officielles de Google, Yahoo et Microsoft, et les réglages des outils de leur documentation. Nous n'avons pas audité de boutique ni mesuré de délivrabilité.

## À lire aussi

- [Shopify Email (Shopify Messaging) : combien ça coûte vraiment face à Brevo, Klaviyo et Omnisend ?](/emailing/shopify-email-prix-limites-vs-klaviyo-brevo/)
- [Klaviyo vs Brevo : lequel choisir pour un e-commerce ?](/emailing/klaviyo-vs-brevo/)
- [Pop-up newsletter sur Shopify : gratuit avec Shopify Forms ou payant avec Privy, Poptin, OptiMonk, Wisepops ?](/emailing/popup-newsletter-shopify-prix-shopify-forms-privy-poptin-optimonk-wisepops/)
