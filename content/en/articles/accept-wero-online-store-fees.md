---
title: "Accepting Wero on your online store: fees and compatible providers (December 2026)"
description: "Wero for e-commerce: what Stripe, Mollie, PayPlug, Shopify Payments and WooPayments actually offer, fees checked on Dec 2, 2026, and limits."
category: paiement
type: Comparatif
date: 2026-12-02
updated: 2026-12-02
readTime: 8
tools: ["Mollie", "Stripe", "PayPlug", "Shopify Payments", "WooPayments", "Airwallex"]
cited: [0, 0, 0, 0]
sample: false
answer: "As of December 2, 2026, Wero can be enabled online for French shoppers with **Stripe** (in preview) and **PayPlug** (France announced for fall 2026, fees waived until December 31, 2026). **Mollie** is the only one publishing a price for France: 0.90% + €0.25 per payment, with a \"coming soon\" status. On **Shopify Payments**, Wero only exists as \"iDEAL | Wero\", shown to Dutch customers."
faq:
  - q: "How much does a Wero payment cost a merchant?"
    a: "Mollie lists 0.90% + €0.25 per transaction outside the Netherlands and Belgium (€0.32 in the Netherlands, €0.39 in Belgium). Stripe has no separate Wero row on its France pricing page, only \"iDEAL | Wero\" at €0.29. PayPlug says \"Contact us\" for Wero in Europe. Checked on December 2, 2026."
  - q: "Can you accept Wero on Shopify?"
    a: "With Shopify Payments in France, Shopify's help center only lists \"iDEAL | Wero\", shown to customers located in the Netherlands, after at least 100 orders processed with Shopify Payments. PayPlug announces its Shopify module as \"coming soon\". The Airwallex app for Shopify exists, but Airwallex's Wero page lists Germany, Belgium and the Netherlands as shopper countries."
  - q: "Can a customer dispute a Wero payment?"
    a: "Stripe states Wero has no dispute support (\"Dispute support: No\"). Mollie classifies it as a \"non-guaranteed\" payment method with a standard 120-day chargeback period. PayPlug explains the customer cannot reverse a payment on their own: if a claim is raised, the merchant responds with proof of delivery or refunds, and the bank decides if there is no agreement."
  - q: "Does Wero work for subscriptions?"
    a: "No. Stripe and Mollie both state that Wero does not support recurring payments, and Stripe Checkout does not offer it in subscription mode."
  - q: "Can Wero payments be refunded?"
    a: "Yes. Stripe and Mollie support full and partial refunds up to 730 days after the payment. At PayPlug, refunds are issued from the portal without asking for the customer's IBAN."
---

## Wero online: who offers it for French shoppers?

| Provider | Wero for French shoppers | Published Wero fees | Refunds | Disputes |
| --- | --- | --- | --- | --- |
| **Mollie** | France listed (Wero in beta in the docs), sales page says "Coming soon" | 0.90% + €0.25 | Yes, up to 730 days | Chargebacks possible, 120 days standard |
| **Stripe** | France listed among customer locations, Wero in "Preview" | No separate Wero row (iDEAL \| Wero: €0.29) | Yes, up to 730 days | No dispute support |
| **PayPlug** | France announced for fall 2026 (Germany and Belgium already live) | "Contact us"; fees waived until 12/31/2026 | Yes, from the portal | Claim decided by the bank if no agreement |
| **Shopify Payments** | No: only "iDEAL \| Wero" for customers in the Netherlands | Not published in the help center | - | - |
| **WooPayments** | Listed as "iDEAL \| Wero" | €0.29 (France-based store) | - | - |

Fees checked on December 2, 2026 on [Mollie's Wero page](https://www.mollie.com/payments/wero), [Stripe's local payment methods pricing page (France)](https://stripe.com/en-fr/pricing/local-payment-methods), [PayPlug's pricing page](https://www.payplug.com/pricing/) and [WooPayments' fees page](https://woocommerce.com/document/woopayments/fees-and-debits/fees/). Mollie, Stripe and WooPayments show fees in euros without stating whether VAT is included; PayPlug states prices excluding tax.

Wero is the European banks' wallet that replaced Paylib in France in fall 2024, first for person-to-person transfers. According to [Stripe's Wero guide](https://stripe.com/resources/more/wero-guide-france) (updated April 6, 2026), it has about 16 million active users in France, and in-store payments are planned for 2027. For e-commerce, the French rollout is happening in 2026, provider by provider.

## How much does a Wero payment cost compared with a card?

Only Mollie publishes a Wero price that applies to France. On a €60 order, using Mollie's public rates:

| Payment method at **Mollie** | Rate | Cost on €60 | Cost on €150 |
| --- | --- | --- | --- |
| Wero (outside the Netherlands and Belgium) | 0.90% + €0.25 | €0.79 | €1.60 |
| Cartes Bancaires card (consumer) | 1.20% + €0.25 | €0.97 | €2.05 |
| EEA consumer Visa/Mastercard | 1.80% + €0.25 | €1.33 | €2.95 |

Rates checked on [Mollie's pricing page](https://www.mollie.com/pricing) and [Mollie's Wero page](https://www.mollie.com/payments/wero) on December 2, 2026. Radar Ecom calculations.

On €60, Wero saves €0.18 per order compared with a CB card at Mollie, and €0.54 compared with an EEA Visa or Mastercard. The gap grows with basket size, since the percentage part is lower.

At Stripe, a standard European card costs 1.5% + €0.25, or €1.15 on €60. Stripe publishes no separate Wero price for French customers: check the rate in your dashboard before enabling it.

## What each provider offers

### Mollie

**Mollie** lists Wero at 0.90% + €0.25 per transaction, €0.32 for a domestic payment in the Netherlands and €0.39 in Belgium. Its sales page says "Coming soon" and an e-commerce launch in France in the second half of 2026; its [Wero documentation](https://docs.mollie.com/docs/wero) lists France among the countries available in beta.

Limits to know, according to the docs: euros only, €0.01 to €10,000 per payment (€5,000 by default at some Belgian banks), no recurring payments, payout to your account within 5 business days. Wero is classified as "non-guaranteed": a customer can dispute for 120 days (540 days for some delayed-delivery businesses).

### Stripe

**Stripe** lists France among Wero's customer locations in its [documentation](https://docs.stripe.com/payments/wero), and its product page presents Wero as a "Preview". A French business can enable it from the payment methods settings in the dashboard.

Practical points: €0.50 minimum payment, euros only, full or partial refunds up to 730 days. Wero works with Checkout, Payment Links and Elements, but not with the Express Checkout Element or with Checkout in subscription mode. Stripe also states there is no dispute support for Wero, and excludes some businesses (adult content, weapons, cannabis other than CBD, donation-based crowdfunding, among others).

### PayPlug

**PayPlug**, BPCE Merchant Services' platform, processed the first Wero e-commerce payment in France in April 2026, according to its [Wero article](https://www.payplug.com/blog/payment-wero/). Its [Wero help page](https://support.payplug.com/hc/en-gb/articles/28352207216924-Wero-account-to-account-payments-with-Payplug) (updated November 24, 2026) lists Germany and Belgium as live, France for fall 2026 and the Netherlands for 2027.

Activation goes through your account manager or a form. Available modules: PrestaShop, WooCommerce and Magento; Shopify and Sylius are announced as "coming soon". PayPlug notably excludes dropshipping, event ticketing, gambling and regulated products.

On pricing, PayPlug's pricing page points to a contact form for Wero in Europe. A [press release dated November 26, 2026](https://news.europawire.eu/bpce-merchant-services-waives-wero-transaction-fees-to-accelerate-french-e-commerce-adoption/eu-press-release/2026/11/26/12/07/04/189673/) announces that BPCE Merchant Services waives Wero transaction fees for French consumers processed through PayPlug until December 31, 2026. The text refers to "eligible" merchants in one place and "all" merchants in another: ask PayPlug to confirm.

### Shopify Payments

In France, [Shopify's help center](https://help.shopify.com/en/manual/payments/shopify-payments/supported-countries/france/accepting-payments) only lists Wero as "iDEAL | Wero", shown to customers located in the Netherlands. You need to have processed at least 100 orders with Shopify Payments to enable it.

So for a French customer who wants to pay with Wero, Shopify Payments offers nothing as of December 2, 2026. The **Airwallex** Wero app for Shopify exists, but [Airwallex's Wero page](https://www.airwallex.com/docs/payments/payment-methods/emea/wero) lists Germany, Belgium and the Netherlands as shopper countries, with more European markets announced for 2027.

### WooPayments

**WooPayments** lists "iDEAL | Wero" at €0.29 per transaction for a France-based store, with no international or currency conversion fee. The page does not say whether this rate covers French Wero shoppers. On WooCommerce, the other route is the PayPlug module, already Wero-compatible.

## Should you enable Wero now?

- **You sell to Belgian or German customers**: yes, it is already live at PayPlug, and listed at Stripe and Mollie.
- **You run PrestaShop, WooCommerce or Magento and target France**: PayPlug is the most direct route, with fees waived until December 31, 2026 according to BPCE's press release.
- **You run a custom site**: Stripe (preview) or Mollie (beta), keeping cards alongside.
- **You are on Shopify**: no Wero for French shoppers through Shopify Payments for now. Watch for the Shopify module announced by PayPlug.
- **You sell subscriptions**: Wero does not support recurring payments at Stripe or Mollie.

Wero does not replace cards: keep cards as the first option and add Wero alongside. To compare card fees, read our [PayPlug, Stripe or Mollie](/en/payments/payplug-vs-stripe-vs-mollie-fees/) comparison and our guide to the [cost of a card chargeback](/en/payments/chargeback-fees-stripe-shopify-paypal-mollie/).

## Related reading

- [PayPlug, Stripe or Mollie: what fees for a French online store in 2026?](/en/payments/payplug-vs-stripe-vs-mollie-fees/)
- [The 5 best ecommerce payment solutions in 2026](/en/payments/best-ecommerce-payment-solutions/)
- [Card chargebacks: how much do they cost with Stripe, Shopify Payments, PayPal and Mollie?](/en/payments/chargeback-fees-stripe-shopify-paypal-mollie/)
