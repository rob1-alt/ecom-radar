---
title: "Rembourser un client : combien de frais tu perds chez Stripe, PayPal, Mollie, PayPlug, Shopify Payments et Alma ? (décembre 2026)"
description: "Aucun des six prestataires ne rend ses frais d'origine sur un remboursement. Coût par commande de 60 € remboursée, coût par mois et délais, relevés en décembre 2026."
category: paiement
type: Comparatif
date: 2026-12-20
updated: 2026-12-20
readTime: 7
tools: ["Stripe", "PayPal", "Mollie", "PayPlug", "Shopify Payments", "Alma"]
cited: [0, 0, 0, 0]
sample: false
answer: "Quand tu rembourses un client, **Stripe**, **PayPal**, **Mollie**, **PayPlug**, **Shopify Payments** et **Alma** gardent tous les frais prélevés à l'achat. Sur une commande de 60 € remboursée, tu perds 0,97 € chez Mollie (carte CB), 1,15 € chez Stripe, 2,09 € chez PayPal et 2,28 € HT chez Alma en 3 fois, d'après les grilles relevées en décembre 2026. Chez Stripe, annuler un paiement avant sa capture ne coûte rien."
faq:
  - q: "Stripe rembourse-t-il ses frais quand je rembourse un client ?"
    a: "Non. Stripe indique que les frais de traitement du paiement d'origine ne sont pas rendus. Le remboursement d'une carte ne coûte rien de plus en tarification standard ; des frais peuvent s'ajouter sur un remboursement par virement bancaire ou en tarification IC+."
  - q: "Shopify rend-il les frais de transaction sur une commande remboursée ?"
    a: "Pas pour une boutique française. Avec Shopify Payments, les frais de carte ne sont pas rendus. Avec une passerelle tierce, l'aide Shopify précise que les frais de transaction ne sont pas rendus si Shopify Payments est disponible dans ton pays, ce qui est le cas en France métropolitaine."
  - q: "Puis-je déduire les frais de paiement du remboursement ?"
    a: "Pas lors d'une rétractation. Service-Public indique que le vendeur rembourse la totalité des sommes versées, livraison comprise. Seul le surcoût d'une livraison plus chère que celle proposée reste à la charge du client."
  - q: "Alma rend-il sa commission si le client retourne sa commande ?"
    a: "Non, les frais Alma restent dus pour un remboursement commercial (rétractation, retour). Exception : Alma les rembourse quand c'est elle qui te demande d'annuler l'expédition, par exemple en cas de suspicion de fraude."
  - q: "Comment éviter de perdre les frais sur une commande annulée ?"
    a: "Chez Stripe, sépare l'autorisation et la capture : un paiement annulé avant capture ne coûte rien, selon sa documentation. L'autorisation d'une carte en ligne dure en général 7 jours. Après la capture, les frais sont perdus."
---

## Combien tu perds sur une commande de 60 € remboursée

Calcul pour une commande de 60 € payée par un particulier en France, puis remboursée en totalité.

| Prestataire | Frais payés à l'achat | Rendus si tu rembourses ? | Frais pour rembourser | Perte sur 60 € |
| --- | --- | --- | --- | --- |
| **PayPlug** Pro | 1,1 % + 0,25 € HT | Non | Aucun | 0,91 € HT |
| **Mollie**, carte Cartes Bancaires | 1,20 % + 0,25 € | Non | Non affiché pour les cartes | 0,97 € |
| **Stripe**, carte EEE standard | 1,5 % + 0,25 € | Non | Aucun sur une carte (tarif standard) | 1,15 € |
| **PayPlug** Starter | 1,5 % + 0,25 € HT | Non | Aucun | 1,15 € HT |
| **Mollie**, Visa ou Mastercard EEE | 1,80 % + 0,25 € | Non | Non affiché pour les cartes | 1,33 € |
| **PayPal** | 2,90 % + 0,35 € | Non | Aucun | 2,09 € |
| **Alma** en 3 fois | 3,80 % HT | Non | Non affiché | 2,28 € HT |
| **Alma** en 4 fois | 4,80 % HT | Non | Non affiché | 2,88 € HT |
| **Shopify Payments** | Selon ton forfait | Non | Aucun | Voir plus bas |

Tarifs relevés les 19 et 20 décembre 2026 sur la [page tarifs de Stripe](https://stripe.com/fr/payments/pricing), la [page tarifs de Mollie](https://www.mollie.com/pricing), la [page tarifs de PayPlug](https://www.payplug.com/pricing/), la [page des frais PayPal](https://www.paypal.com/fr/business/paypal-business-fees) (mise à jour le 4 novembre 2026) et la [page tarifs d'Alma](https://almapay.com/pricing). Calculs Radar Ecom, hors abonnement PayPlug (10 € ou 30 € HT par mois). Stripe et Mollie ne précisent pas HT ou TTC. Pour Alma, le taux est le total, si tu ne partages pas les frais avec le client.

Les règles de remboursement viennent des pages d'aide et des conditions de chaque prestataire, citées plus bas.

## Combien ça coûte par mois ?

Prenons 300 commandes de 60 € par mois, toutes payées avec le même moyen, et des remboursements intégraux.

| Prestataire | 5 % remboursées (15) | 10 % remboursées (30) | 25 % remboursées (75) |
| --- | --- | --- | --- |
| **PayPlug** Pro (HT) | 13,65 € | 27,30 € | 68,25 € |
| **Mollie**, Cartes Bancaires | 14,55 € | 29,10 € | 72,75 € |
| **Stripe**, carte EEE standard | 17,25 € | 34,50 € | 86,25 € |
| **PayPal** | 31,35 € | 62,70 € | 156,75 € |
| **Alma** en 3 fois (HT) | 34,20 € | 68,40 € | 171,00 € |

À 10 % de remboursements, l'écart entre Stripe et PayPal est de 28,20 € par mois. Ces montants ne comptent que les frais de paiement. L'étiquette de retour pèse souvent plus lourd : vois le [coût d'un retour Colissimo ou Mondial Relay](/retours-sav/cout-retour-client-colissimo-mondial-relay-qui-paie/).

## Ce que dit chaque prestataire

### Stripe

**Stripe** ne rend ni les frais de traitement, ni les frais de conversion de devises du paiement d'origine. Sa [page d'aide](https://support.stripe.com/questions/stripe-fees-not-returned-when-refunding-customer) l'explique par les coûts que gardent les banques et les réseaux de cartes.

Rembourser une carte ne coûte rien de plus en tarification standard. Des frais peuvent s'appliquer aux remboursements par virement bancaire et aux comptes en tarification IC+.

### PayPal

**PayPal** ne prend pas de commission sur le remboursement, partiel ou total, mais garde les frais payés à la réception. C'est écrit sur sa [page des frais](https://www.paypal.com/fr/business/paypal-business-fees). Pour le détail des taux, lis notre article sur les [frais PayPal en 2026](/paiement/frais-paypal-ecommercant-2026/).

### Mollie

Les [conditions d'utilisation de Mollie](https://www.mollie.com/legal/user-agreement) (article 5.7.4) disent que les frais d'une transaction remboursée ne sont pas rendus, sauf accord contraire. Si tu négocies un contrat, c'est une clause à demander.

Attention aux paiements PayPal encaissés via **Mollie** : la [page d'aide](https://help.mollie.com/hc/en-gb/articles/115000014489) mentionne 0,25 € par remboursement dans sa section PayPal. Elle n'affiche pas de frais équivalent pour les cartes.

### PayPlug

La [page d'aide de PayPlug](https://support.payplug.com/hc/en-gb/articles/360021318292-How-to-cancel-or-refund-a-transaction) est claire : les frais de transaction ne sont pas rendus, et le remboursement n'entraîne aucun frais supplémentaire. Un remboursement traité ne peut plus être annulé.

### Shopify Payments

Avec **Shopify Payments**, les frais de carte ne sont pas rendus, et rembourser n'ajoute pas de frais, selon l'[aide Shopify](https://help.shopify.com/en/manual/payments/shopify-payments/payouts/refunds). Nous ne chiffrons pas la perte : la [page tarifs française](https://www.shopify.com/fr/tarifs) affiche ses taux en dollars, et le tien dépend de ton forfait. Regarde-le dans ton interface administrateur.

Avec un autre prestataire sur Shopify, tu perds deux fois. Les [frais de transaction tiers](https://help.shopify.com/en/manual/fulfillment/managing-orders/refunding-orders) (2 % sur Basic, 1 % sur Grow, 0,6 % sur Advanced) ne sont pas rendus non plus quand Shopify Payments est disponible dans ton pays. Sur Basic avec Mollie en Cartes Bancaires, une commande de 60 € remboursée coûte donc 0,97 € + 1,20 € = 2,17 €.

### Alma

Pour un retour ou une rétractation, les frais **Alma** restent dus : l'entreprise explique avoir déjà engagé les coûts de paiement et d'assurance ([aide Alma](https://help.almapay.com/hc/fr/articles/360006778139-Comment-fonctionne-le-remboursement-des-paiements-Alma)). Ils te sont rendus si Alma te demande d'annuler une expédition, par exemple pour suspicion de fraude.

Côté client, sa [documentation](https://docs.almapay.com/reference/refund) précise qu'Alma gère elle-même le remboursement des frais payés par le consommateur.

## Délais et limites à connaître

| Prestataire | Jusqu'à quand rembourser | Si ton solde est insuffisant | Annuler un remboursement lancé |
| --- | --- | --- | --- |
| **Stripe** | Non relevé | En attente pour les cartes, échec après 45 jours | Certaines cartes, sous 30 minutes |
| **Mollie** | Carte : 1 an ; PayPal : 180 jours | Mis en file d'attente | Sous 2 heures |
| **PayPlug** | 365 jours, 0,10 € minimum | Solde suffisant exigé | Impossible une fois traité |
| **Shopify Payments** | En général 120 jours | En attente si le solde négatif dépasse le seuil de ta boutique | Impossible |
| **Alma** | Non relevé | Remboursement bloqué possible, virements suspendus | Impossible |

Informations lues en décembre 2026 sur les pages d'aide citées plus haut et la [documentation Stripe sur les remboursements](https://docs.stripe.com/refunds).

## Peux-tu faire payer ces frais au client ?

Pas pour une rétractation. D'après [Service-Public](https://www.service-public.gouv.fr/particuliers/vosdroits/F10485), tu rembourses la totalité des sommes versées, frais de livraison compris, au plus tard 14 jours après avoir été informé de la rétractation. Tu peux attendre d'avoir récupéré le bien ou reçu une preuve d'expédition.

Tu dois aussi utiliser le même moyen de paiement que le client, sauf s'il en accepte un autre sans frais pour lui. Un avoir à la place du remboursement demande son accord exprès.

## Comment réduire ces pertes ?

- **Annule avant de capturer.** Chez Stripe, [annuler un paiement non capturé](https://docs.stripe.com/refunds) est gratuit. C'est utile pour les ruptures de stock et les commandes suspectes. Une autorisation en ligne Visa, Mastercard ou American Express dure [7 jours](https://docs.stripe.com/payments/place-a-hold-on-a-payment-method) quand le client paie lui-même.
- **Sur Shopify, capture à la main si tu vérifies la fraude.** La [période d'autorisation standard](https://help.shopify.com/en/manual/payments/payment-authorization) de Shopify Payments est de 7 jours. La page ne dit pas si une commande annulée avant capture échappe aux frais de carte : demande-le au support.
- **Propose un échange ou un avoir, sans l'imposer.** Les frais d'origine restent payés, mais tu gardes la vente. Plusieurs [apps de retours Shopify](/retours-sav/meilleurs-outils-retours-shopify/) mettent l'échange en avant.
- **Rembourse avant le litige.** Un remboursement te coûte 1,15 € de frais chez Stripe sur 60 €, un litige reçu 20 €. Le détail est dans notre article sur le [coût d'un litige carte](/paiement/cout-litige-carte-stripe-shopify-paypal-mollie/).
- **Agis sur les causes.** Photos, guide des tailles, délais annoncés : voir [comment réduire ton taux de retour](/retours-sav/reduire-taux-de-retour/).

## Comment choisir si tu as beaucoup de retours

- **Mode, chaussures, forte part de retours** : le taux carte compte double, car tu le paies aussi sur les ventes annulées. Compare d'abord [PayPlug, Stripe et Mollie](/paiement/payplug-vs-stripe-vs-mollie-frais/).
- **Boutique Shopify** : Shopify Payments évite d'ajouter des frais de transaction tiers non rendus.
- **Paiement en plusieurs fois** : la perte par retour est la plus élevée du tableau. Réserve-le aux produits chers ou peu retournés.
- **Gros volume** : demande par écrit la restitution des frais sur remboursement. Les conditions de Mollie prévoient qu'un accord différent est possible.

## À lire aussi

- [Litige carte (chargeback) : combien ça coûte avec Stripe, Shopify Payments, PayPal et Mollie ?](/paiement/cout-litige-carte-stripe-shopify-paypal-mollie/)
- [PayPlug, Stripe ou Mollie : quels frais pour une boutique française en 2026 ?](/paiement/payplug-vs-stripe-vs-mollie-frais/)
- [Alma vs Klarna : quel paiement en plusieurs fois choisir ?](/paiement/alma-vs-klarna/)
