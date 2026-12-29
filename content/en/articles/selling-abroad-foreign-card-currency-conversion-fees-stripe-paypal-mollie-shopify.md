---
title: "Selling to the UK, Switzerland or the US from France: what do foreign cards and currency conversion cost with Stripe, PayPal, Mollie and Shopify Payments? (December 2026)"
description: "Fees on a €100 order paid by a UK, Swiss or US customer to a French store, in euros or in local currency, with Stripe, Mollie, PayPal and Shopify Payments."
category: paiement
type: Comparatif
date: 2026-12-27
updated: 2026-12-27
readTime: 8
tools: ["Stripe", "Mollie", "PayPal", "Shopify Payments"]
cited: [0, 0, 0, 0]
sample: false
answer: "A €100 order paid in euros with a UK card costs a French store €2.75 with **Stripe**, €3.50 with **Mollie** and €4.54 with **PayPal**, versus €1.75 to €3.25 for an EEA customer. If you display and charge the price in pounds or dollars, conversion adds 2% with Stripe, Mollie and **Shopify Payments** (French store) and 3.0% with PayPal, based on rates checked in December 2026."
faq:
  - q: "How much does a UK card cost with Stripe for a French store?"
    a: "Stripe's French pricing page lists 2.5% + €0.25 for UK cards, versus 1.5% + €0.25 for a standard EEA card. Other non-EEA cards (Switzerland, the US…) cost 3.15% + €0.25. Add 2% if currency conversion is required."
  - q: "Does Shopify Payments charge for selling in local currencies?"
    a: "Yes. Shopify's help center lists a 2% currency conversion fee for stores whose primary country is France, when the customer pays in a currency other than your payout currency. For the PayPal wallet through Shopify Payments, it is 3%."
  - q: "Does PayPal charge more for a foreign customer?"
    a: "Yes. On top of the 2.90% + fixed fee of a domestic transaction, PayPal adds 0% for an EEA buyer, 1.29% for the UK and 1.99% for other markets. Converting a payment received in another currency costs 3.0% above the base exchange rate."
  - q: "Should I charge in euros or in local currency?"
    a: "In euros, you pay no conversion fee, but the customer's bank may charge them a foreign transaction fee, as Shopify's help center notes. In local currency, your customer sees a familiar price, and you pay 2% to 3% conversion, unless you keep the funds in that currency."
  - q: "Can I avoid currency conversion fees?"
    a: "Partly. Stripe offers multi-currency settlement (EU accounts included) with a bank account in the currency concerned; its fees vary by country and currency. Mollie replaces its 2% conversion fee with a 1% payout fee when you use multi-currency payouts."
slug: selling-abroad-foreign-card-currency-conversion-fees-stripe-paypal-mollie-shopify
translationOf: vendre-etranger-frais-cartes-conversion-devises-stripe-paypal-mollie-shopify
---

## What does a €100 order from abroad cost?

Calculated for a €100 order charged **in euros** by a French store, with no currency conversion.

| Provider | EEA customer (standard card) | UK customer | Swiss or US customer |
| --- | --- | --- | --- |
| **Stripe** | €1.75 (1.5% + €0.25) | €2.75 (2.5% + €0.25) | €3.40 (3.15% + €0.25) |
| **Mollie** | €2.05 (1.80% + €0.25) | €3.50 (3.25% + €0.25) | €3.50 (3.25% + €0.25) |
| **PayPal** | €3.25 (2.90% + €0.35) | €4.54 (+ 1.29%) | €5.24 (+ 1.99%) |
| **Shopify Payments** | Depends on your plan | Depends on your plan | Depends on your plan |

Rates checked on December 27, 2026 on [Stripe's pricing page](https://stripe.com/fr/payments/pricing), [Mollie's pricing page](https://mollie.com/pricing) and [PayPal France's merchant fee schedule](https://www.paypalobjects.com/marketing/ua/pdf/FR/fr/fr-fr-merchant-fees-4-nov-2026.pdf) dated November 4, 2026. Radar Ecom calculations. Mollie: Visa and Mastercard "non-EEA" rate; the UK and Switzerland are not part of the EEA. Stripe and Mollie do not say whether prices include VAT.

So a UK customer costs you €1 more than a German customer with Stripe, and €1.29 more with PayPal, before any conversion.

## What if you sell in pounds, Swiss francs or dollars?

Displaying the price in the customer's currency adds a conversion when the money comes back to your account in euros.

| Provider | Conversion fee | €100 order, UK customer | €100 order, Swiss or US customer |
| --- | --- | --- | --- |
| **Stripe** | + 2% | about €4.75 | about €5.40 |
| **Mollie** | 2% (or a 1% payout fee with multi-currency payouts) | about €5.50 | about €5.50 |
| **Shopify Payments** | 2% for a French store | Plan card rate + €2 | Plan card rate + €2 |
| **PayPal** | 3.0% above the base exchange rate | about €7.54 | about €8.24 |

Conversion fees checked on December 27, 2026 on the pages of [Stripe](https://stripe.com/fr/payments/pricing), [Mollie](https://mollie.com/pricing) and [PayPal](https://www.paypalobjects.com/marketing/ua/pdf/FR/fr/fr-fr-merchant-fees-4-nov-2026.pdf), and on [Shopify's help page on selling in local currencies](https://help.shopify.com/fr/manual/markets/pricing/fees) (version of November 29, 2026). Orders of magnitude for an amount equivalent to €100: the fixed fee is counted in euros, while PayPal charges it in the currency received (£0.30, CHF 0.55 or US$0.30).

## What does it cost per month?

Take 40 orders of €100 per month from the UK.

| Provider | Charged in euros | Charged in pounds, converted to euros | Monthly difference |
| --- | --- | --- | --- |
| **Stripe** | €110.00 | about €190.00 | about €80 |
| **Mollie** | €140.00 | about €220.00 | about €80 |
| **PayPal** | €181.60 | about €301.60 | about €120 |

These amounts only count payment fees. They do not measure the sales a price shown in pounds may bring you: to find out, compare your conversion rate before and after on your own store.

## What each provider says

### Stripe

[Stripe's pricing page for France](https://stripe.com/fr/payments/pricing) lists 1.5% + €0.25 for standard EEA cards, 2.8% + €0.25 for premium EEA cards, 2.5% + €0.25 for UK cards and 3.15% + €0.25 for international cards, "+ 2% if currency conversion is required".

With Adaptive Pricing, Stripe shows the price in the customer's local currency. Its [help center](https://support.stripe.com/questions/adaptive-pricing?locale=fr-FR) says the conversion fees, between 2% and 4%, are paid by the customer. The feature works with Checkout, Payment Links, hosted invoices and Elements with Checkout Sessions. Foreign card fees remain yours to pay.

[Multi-currency settlement](https://docs.stripe.com/payouts/multi-currency-settlement) is available for EU accounts. It keeps a balance in the currency received, avoiding conversion, but requires a bank account in that currency. Stripe's pricing page says its fees vary by country and currency.

### Mollie

[Mollie's pricing page](https://mollie.com/pricing) lists, in euros, 1.80% + €0.25 for an EEA consumer Visa or Mastercard card, 1.20% + €0.25 for a Cartes Bancaires card and 3.25% + €0.25 for a non-EEA card. American Express costs 2.90% + €0.25.

The standard conversion fee is 2%. With multi-currency payouts, Mollie charges a 1% payout fee instead.

### PayPal

According to [PayPal France's merchant fee schedule](https://www.paypalobjects.com/marketing/ua/pdf/FR/fr/fr-fr-merchant-fees-4-nov-2026.pdf) of November 4, 2026, a commercial transaction costs 2.90% plus a fixed fee of €0.35, £0.30, CHF 0.55 or US$0.30 depending on the currency. The international surcharge is 0% within the EEA, 1.29% for the UK and 1.99% for other markets.

Converting a balance, or a transaction received in another currency, costs 3.0% above the base exchange rate. Other PayPal fees are covered in our article on [PayPal fees in 2026](/en/payments/paypal-fees-ecommerce-merchants-2026/).

### Shopify Payments

[Shopify's help center](https://help.shopify.com/fr/manual/markets/pricing/fees) sets the conversion fee by the store's primary country: 2% for France, 1.5% for the United States. It applies when the customer pays in a currency other than your payout currency, whether you use automatic or manual exchange rates.

The rate and fee for each order appear in its timeline. For the PayPal wallet through Shopify Payments, conversion is 3%. On a refund, conversion and card fees are not returned, but no new conversion fee is charged.

We do not quantify the Shopify Payments card rate: the [French pricing page](https://www.shopify.com/fr/tarifs) shows it in dollars. Check yours in your admin.

## Euros or local currency: how to choose?

- **A few orders from outside the eurozone**: charge in euros. You avoid 2% to 3% conversion. The customer's bank may charge them a foreign fee, as Shopify's help center notes.
- **A priority foreign market** (UK, Switzerland): test local-currency pricing and measure the effect on your sales. With Stripe Adaptive Pricing, the customer pays the conversion.
- **High volume in one currency**: open a bank account in that currency and turn on multi-currency settlement (Stripe) or multi-currency payouts (Mollie).
- **Many PayPal buyers outside the EEA**: this is the most expensive case in the table. Check whether a card through Stripe or Mollie would cost less.

Don't forget shipping: for Europe, compare [Colissimo international rates for 2026 and 2027](/en/shipping/colissimo-international-rates-europe-2026-2027/).

## Related reading

- [Selling to the UK and Switzerland from France: VAT, customs and what your customer pays](/en/shipping/shipping-to-uk-switzerland-vat-customs-online-store/)
- [PayPlug, Stripe or Mollie: what fees for a French online store in 2026?](/en/payments/payplug-vs-stripe-vs-mollie-fees/)
- [PayPal fees in 2026 for an online store: what does an order really cost?](/en/payments/paypal-fees-ecommerce-merchants-2026/)
- [Refunding a customer: what fees do you lose with Stripe, PayPal, Mollie, PayPlug, Shopify Payments and Alma?](/en/payments/refund-fees-stripe-paypal-mollie-shopify/)

## Sources

- [Stripe pricing page (France)](https://stripe.com/fr/payments/pricing), checked December 27, 2026.
- [Stripe help on Adaptive Pricing](https://support.stripe.com/questions/adaptive-pricing?locale=fr-FR) and [multi-currency settlement documentation](https://docs.stripe.com/payouts/multi-currency-settlement), checked December 27, 2026.
- [Mollie pricing page](https://mollie.com/pricing), checked December 27, 2026.
- [PayPal France merchant fee schedule](https://www.paypalobjects.com/marketing/ua/pdf/FR/fr/fr-fr-merchant-fees-4-nov-2026.pdf), version of November 4, 2026, checked December 27, 2026.
- [Shopify help: fees for selling in local currencies](https://help.shopify.com/fr/manual/markets/pricing/fees), version of November 29, 2026, checked December 27, 2026.
