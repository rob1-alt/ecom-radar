---
title: "Email marketing for a French online store: CNIL consent and Gmail, Yahoo, Outlook rules (2026)"
description: "Consent, pre-ticked boxes, existing customers, one-click unsubscribe, DMARC, the 5,000 emails/day threshold: the rules and the Shopify, Klaviyo and Brevo settings. Checked December 11, 2026."
category: emailing
type: Guide
date: 2026-12-11
updated: 2026-12-11
readTime: 8
tools: ["Shopify Messaging", "Klaviyo", "Brevo"]
cited: [0, 0, 0, 0]
sample: false
answer: "In France, a promotional email to a consumer requires **prior consent** (an unticked box), unless they are already a customer and you're offering similar products; every email must offer a simple way to unsubscribe. On the mailbox side, **Gmail** and **Yahoo** require every sender to keep spam rates under 0.3%, and above roughly 5,000 emails a day they require SPF, DKIM, DMARC and one-click unsubscribe. **Outlook** has rejected unauthenticated domains sending more than 5,000 emails a day since May 5, 2025. **Klaviyo**, **Brevo** and **Shopify Messaging** handle part of this, but authenticating your domain is still up to you."
faq:
  - q: "Can I send my newsletter to all my customers without their consent?"
    a: "Only if they actually bought from you and the email is about similar products or services from your own company. The CNIL specifies that this exception does not apply to someone who only created an account without ever buying. Every message must let people object simply to further emails."
  - q: "Is double opt-in mandatory in France?"
    a: "The CNIL page checked on December 11, 2026 doesn't require it: it requires consent that is freely given, specific, informed and unambiguous, given through a positive action. Brevo also writes that the GDPR doesn't require double opt-in, while recommending it. Its main use is proving consent and keeping a clean list."
  - q: "Can I pre-tick the newsletter box at Shopify checkout?"
    a: "Not for consumers in France: the CNIL states that using a pre-ticked box is prohibited. Shopify lets you choose the regions where the box is preselected: make sure France isn't one of them."
  - q: "How long can I keep my prospects' email addresses?"
    a: "According to the CNIL reference framework on commercial management: 3 years from collection or last contact for a prospect, and for a customer, the length of the commercial relationship plus 3 years. Opening an email doesn't count as contact; clicking a link does. At the end you can ask again for consent; without a clear, positive answer, delete or archive."
  - q: "I send fewer than 5,000 emails a day: do Gmail's rules apply to me?"
    a: "Partly. For all senders, Gmail requires SPF or DKIM, valid DNS records, TLS and a spam rate under 0.3%. DMARC, alignment and one-click unsubscribe are required above roughly 5,000 messages a day to personal Gmail accounts, and Gmail says a sender that crosses that threshold once is permanently considered a bulk sender."
---

## The essentials in one table

| Rule | Who it applies to | What to do | Source |
| --- | --- | --- | --- |
| Prior consent | Marketing emails to consumers | Unticked checkbox, separate from terms of sale | CNIL (L34-5 CPCE, GDPR) |
| Customer exception | People who already bought | Similar products from your own company only | CNIL |
| Unsubscribe in every email | All your marketing emails | Identify the sender, simple opt-out link | CNIL |
| Retention period | Prospects and customers | 3 years after collection or last contact (prospect), or after the relationship ends (customer) | CNIL framework |
| SPF or DKIM, spam < 0.3% | All senders to Gmail and Yahoo | Authenticate your domain, watch complaints | Google, Yahoo |
| SPF + DKIM + DMARC, one-click unsubscribe | Over ~5,000 emails/day to Gmail; bulk senders at Yahoo | DMARC at least `p=none`, aligned domain, List-Unsubscribe header | Google, Yahoo |
| SPF + DKIM + DMARC | Over 5,000 emails/day to Outlook, Hotmail, Live | Otherwise rejected (error 550 5.7.515) since May 5, 2025 | Microsoft |

Sources: [CNIL, commercial prospecting by email](https://www.cnil.fr/fr/la-prospection-commerciale-par-courrier-electronique-sms-mms-et-automate-dappel) (page updated June 10, 2026, in French), [CNIL framework on commercial management](https://Cnil.fr/sites/cnil/files/atoms/files/referentiel_traitements-donnees-caractere-personnel_gestion-activites-commerciales.pdf) (in French), [Google email sender guidelines](https://support.google.com/mail/answer/81126?hl=en) and [FAQ](https://support.google.com/mail/answer/14229414?hl=en), [Yahoo best practices](https://senders.yahooinc.com/best-practices), [Microsoft announcement for Outlook](https://techcommunity.microsoft.com/blog/microsoftdefenderforoffice365blog/strengthening-email-ecosystem/4399730). Pages checked December 11, 2026.

This guide summarizes public texts; it is not legal advice.

## Do you need your customers' consent to send them promotions?

For consumers, the rule is **prior consent**. The CNIL requires it to be freely given, specific, informed and unambiguous, through a positive action. Accepting your terms and conditions isn't enough, and the CNIL states that "using a pre-ticked box is prohibited". Consent can be withdrawn at any time.

There's an exception for **existing customers**: you can email them without prior consent if the email is about similar products or services from your own company. The CNIL specifies it doesn't apply if no sale took place, even if the person created an account. A registered account holder with no order is still a prospect.

In **B2B**, prospecting can rely on legitimate interest if the message relates to the person's profession. In every case, each email must identify the sender and offer a simple way to refuse further emails. Texts cited by the CNIL: articles L32 and L34-5 of the French postal and electronic communications code, and GDPR articles 4.11, 6, 7 and 21.

## Is double opt-in mandatory?

No, according to the pages we checked. The CNIL doesn't require it, and Brevo writes in its help center that the GDPR doesn't require double opt-in, while recommending it. GDPR article 7, cited by the CNIL, does require you to be able to demonstrate consent: a dated confirmation email is simple proof.

The cost of double opt-in: some sign-ups never confirm. In Brevo, a contact who doesn't confirm isn't added to your list.

## How long can you keep an email address?

The [CNIL framework on commercial management](https://Cnil.fr/sites/cnil/files/atoms/files/referentiel_traitements-donnees-caractere-personnel_gestion-activites-commerciales.pdf) sets two periods:

- **Prospect** (never bought): 3 years from collection or last contact.
- **Customer**: during the commercial relationship, then 3 years (from the end of the relationship, a purchase, the end of a warranty or the last contact).

Opening an email doesn't count as contact; clicking a link does. At the end of the period, you can ask the person whether they still want your offers. Without a clear, positive answer, delete or archive. In Klaviyo or Brevo, a "no click or purchase in 3 years" segment does the sorting.

## What do Gmail, Yahoo and Outlook require?

These rules come from mailbox providers, not the law: if you don't follow them, your emails don't get delivered.

### Gmail

For **all senders**: SPF or DKIM, valid forward and reverse DNS, TLS, RFC 5322 formatting and a spam rate under 0.3% in Postmaster Tools. Google advises staying under 0.10%.

Above **roughly 5,000 messages a day** to personal Gmail accounts: SPF **and** DKIM, DMARC (a `p=none` policy is enough), a From: domain aligned with SPF or DKIM, one-click unsubscribe on marketing emails plus a visible link in the body. Google recommends processing unsubscribes within 48 hours. A sender that crosses the threshold once is permanently considered a bulk sender, and Google says it has been ramping up enforcement since November 2025.

Transactional emails (password resets, confirmations) don't need one-click unsubscribe.

### Yahoo

All senders: SPF or DKIM, spam rate under 0.3%. Bulk senders: SPF and DKIM, a passing DMARC policy of at least `p=none`, a working List-Unsubscribe header (RFC 8058 POST method recommended) and unsubscribes honored **within 2 days**.

### Outlook, Hotmail, Live

Microsoft targets domains sending **more than 5,000 emails a day**: SPF, DKIM and an aligned DMARC policy of at least `p=none`. Since May 5, 2025, non-compliant messages are rejected with the error "550; 5.7.515 Access denied". Microsoft also recommends a clearly visible unsubscribe link.

## What Shopify, Klaviyo and Brevo do for you (and what's left)

| Tool | Done automatically | Up to you |
| --- | --- | --- |
| **Shopify Messaging** | SPF and DKIM through Shopify's CNAME records; rewrites the sender to `store+123@shopifyemail.com` if your domain isn't authenticated | Add a DMARC record (automatic setup doesn't); set the checkout marketing box; turn on double opt-in if you want it |
| **Klaviyo** | One-click unsubscribe headers on marketing emails; SPF and DKIM on the shared klaviyomail.com domain | Branded sending domain for high volumes (the shared domain isn't aligned with your address); DMARC on your root domain |
| **Brevo** | List-Unsubscribe header (RFC 8058) and visible link; PTR records; temporarily replaces a free address with a brevosend.com address | Send from your own domain; authenticate it with DKIM and DMARC |

Sources: [Shopify help on the sender email](https://help.shopify.com/en/manual/intro-to-shopify/initial-setup/setup-your-email), [Shopify help on collecting contact information](https://help.shopify.com/en/manual/promoting-marketing/create-marketing/customer-contact-information), [Klaviyo deliverability FAQ](https://help.klaviyo.com/hc/en-us/articles/16425927010075), [Klaviyo double opt-in guide](https://help.klaviyo.com/hc/en-us/articles/115005251108), [Brevo help on Gmail, Yahoo and Microsoft requirements](https://help.brevo.com/hc/en-us/articles/14925263522578), [Brevo help on double opt-in](https://help.brevo.com/hc/en-us/articles/208733449). Checked December 11, 2026.

### Shopify Messaging

At checkout, Shopify lets you choose **in which regions the marketing box is preselected**. For French customers it shouldn't be: if you select no region, it's never preselected. Double opt-in is turned on in **Settings > Notifications > Customer notifications**, "Marketing double opt-in" section, "Customer marketing confirmation" option, and requires the Online Store sales channel. Subscribers who signed up before you turned it on don't have to confirm.

On the domain side, automatic setup (Cloudflare, GoDaddy, IONOS, domains bought from Shopify) doesn't create a DMARC record. Shopify suggests `v=DMARC1; p=none` and notes that a domain must have only one DMARC record. For the tool's price, see our [breakdown of what Shopify Email costs](/en/email-marketing/shopify-email-pricing-limits-vs-klaviyo-brevo/).

### Klaviyo

The opt-in process is set per list: **Audience > Lists & segments**, pick the list, then **Settings > Consent**. SMS lists use double opt-in. Klaviyo adds one-click unsubscribe headers itself; what you need to set up is a branded sending domain once you send more than 5,000 emails a day to Gmail, otherwise the shared domain isn't aligned with your address and can trigger a warning in Gmail.

### Brevo

On a form built in Brevo, tick the "Double confirmation" option. A form built outside Brevo needs a dedicated double opt-in automation. Brevo describes replacing your address with a brevosend.com address as a temporary fix: authenticate your domain. To compare the two tools on price, read our [Klaviyo vs Brevo head-to-head](/en/email-marketing/klaviyo-vs-brevo/).

## Your 6-point checklist

1. **Unticked newsletter box** for France, at checkout and in pop-ups.
2. **Account holders with no order = prospects**: no promo email without consent.
3. **Unsubscribe link** visible in every email, processed within 48 hours.
4. **Authenticated domain**: SPF, DKIM and a single DMARC record (at least `p=none`).
5. **Spam rate under 0.3%** (ideally under 0.1%), tracked in Google Postmaster Tools.
6. **3-year clean-up** of contacts with no click or purchase, after a last request for consent.

SMS has its own constraints (sender ID, unsubscribing): see our guide to [SMS marketing to France](/en/email-marketing/sms-marketing-cost-france-brevo-klaviyo-omnisend/).

## How we checked

The legal rules come from CNIL pages checked on December 11, 2026; we didn't reread the postal code articles on Légifrance. Mailbox requirements come from the official Google, Yahoo and Microsoft pages, and tool settings from their documentation. We didn't audit a store or measure deliverability.

## Related reading

- [Shopify Email (Shopify Messaging): what it really costs vs Brevo, Klaviyo and Omnisend](/en/email-marketing/shopify-email-pricing-limits-vs-klaviyo-brevo/)
- [Klaviyo vs Brevo: which one should you choose for ecommerce?](/en/email-marketing/klaviyo-vs-brevo/)
- [Newsletter pop-up on Shopify: free with Shopify Forms or paid with Privy, Poptin, OptiMonk, Wisepops?](/en/email-marketing/shopify-newsletter-popup-pricing-shopify-forms-privy-poptin-optimonk-wisepops/)
