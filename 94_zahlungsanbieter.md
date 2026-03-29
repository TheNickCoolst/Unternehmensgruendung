# European Payment Provider Comparison

## Overview

This comparison evaluates **Stripe**, **Paddle**, **Lemon Squeezy**, and **PayPal** for European businesses, focusing on transaction fees, payout times, tax handling, and checkout friction.

---

## Stripe

**Best for:** Developers, platforms, marketplaces, businesses needing full control

### Fees
| Category | Rate |
|----------|------|
| EEA Cards (Standard) | 1.5% + €0.25 |
| UK Cards | 2.5% + €0.25 |
| International Cards | 3.25% + €0.25 |
| Currency Conversion | +2% |
| SEPA Direct Debit | €0.35 |
| Instant Payouts | 1% (min €0.50) |
| Disputes | €20.00 per dispute |

**Additional Services (optional):**
- **Stripe Tax Basic:** 0.5% per transaction
- **Stripe Tax Complete:** €80/month
- **Stripe Billing:** 0.7% of billing volume (pay-as-you-go)
- **Managed Payments (MoR):** +3.5% on top of payment fees
- **Radar (Fraud):** Included with standard pricing
- **Stripe Sigma:** €9-13/month

### Payout Times
- **Standard:** 2 business days (free)
- **Instant:** Minutes via debit card or bank account (1% fee, min €0.50)

### Tax Handling
- **DIY:** Stripe Tax calculates and collects, you file and remit
- **Managed Payments:** Paddle acts as Merchant of Record, handles all tax compliance
- Supports 100+ countries for tax calculation

### Friction
- **Setup:** Medium (requires API integration)
- **Checkout:** Very low (pre-built components, Link for加速 checkout)
- **Customer experience:** Excellent, 100+ payment methods

---

## Paddle

**Best for:** SaaS companies, software vendors, businesses selling globally

### Fees
| Category | Rate |
|----------|------|
| All-in (Checkout) | **5% + 50¢** |

**Includes at no extra cost:**
- Global tax compliance (VAT, sales tax in 100+ jurisdictions)
- Fraud protection
- Customer support (24/7)
- Billing support
- Migration service
- Revenue recovery

**Custom pricing available for:**
- High volume (>€1M/month)
- Products under $10
- Invoicing requirements

### Payout Times
- **Automatic:** Twice monthly (no setup required)
- **Custom:** Available for enterprise

### Tax Handling
- **Merchant of Record:** Paddle handles everything
- Tax calculation, filing, and remittance included
- No additional compliance work required

### Friction
- **Setup:** Low (sandbox environment, comprehensive docs)
- **Checkout:** Very low (hosted overlay checkout)
- **Customer support:** Included for both merchant and customers

---

## Lemon Squeezy

**Best for:** Digital product creators, indie hackers, solo developers

### Fees
| Category | Rate |
|----------|------|
| Ecommerce | **5% + 50¢** |
| Email Marketing | Free (up to 500 subscribers) |

**Includes at no extra cost:**
- Global VAT & sales tax compliance (Merchant of Record)
- A.I. fraud protection
- License key management
- 21 payment methods (including PayPal)
- Abandoned cart recovery
- Failed payment recovery

### Payout Times
- **Automatic:** Twice monthly
- **Methods:** Bank wire or PayPal
- **Countries supported:** 200+

### Tax Handling
- **Merchant of Record:** Lemon Squeezy handles all tax liability
- Automatic VAT/sales tax collection and remittance
- No tax registration required in customer jurisdictions

### Friction
- **Setup:** Very low (no code required)
- **Checkout:** Low (hosted checkouts, overlay checkout, embeds)
- **Ideal for:** Digital products, software, courses, memberships

---

## PayPal

**Best for:** Businesses wanting brand recognition, simple needs

### Fees (EU/Domestic)
| Category | Rate |
|----------|------|
| PayPal Checkout | 3.49% + €0.39 |
| Guest Checkout | 3.49% + €0.39 |
| International | +1.5% additional |
| QR Code Transactions | 2.29% + €0.07 |
| Alternative Payment Methods | 2.89-5.49% |

### Payout Times
- **Standard:** 2-3 business days
- **Instant:** Available with PayPal Balance

### Tax Handling
- **NOT a Merchant of Record**
- You are responsible for VAT/GST compliance
- No tax filing service included
- May need third-party tools (Avalara, TaxJar)

### Friction
- **Setup:** Low (standard buttons/links)
- **Checkout:** Medium (redirects to PayPal, extra clicks)
- **Brand trust:** High (customers know PayPal)

---

## Quick Comparison Table

| Feature | Stripe | Paddle | Lemon Squeezy | PayPal |
|---------|--------|--------|---------------|--------|
| **EEA Fee** | 1.5% + €0.25 | 5% + 50¢ | 5% + 50¢ | 3.49% + €0.39 |
| **MoR Available** | Yes (+3.5%) | Yes (included) | Yes (included) | No |
| **Tax Handling** | DIY or +3.5% | Included | Included | DIY |
| **Payout Frequency** | On-demand | Twice/month | Twice/month | 2-3 days |
| **Developer Experience** | Excellent | Good | Good | Basic |
| **Setup Complexity** | Medium | Low | Very Low | Low |
| **SaaS Focus** | General | Yes | Digital Products | General |
| **Support Included** | No | Yes (24/7) | Yes | No |

---

## When to Choose What

### Choose **Stripe** if:
- You need maximum flexibility and control
- You have development resources
- You want lower fees with a standard account
- You sell physical goods or have complex business models

### Choose **Paddle** if:
- You're a SaaS company or software vendor
- You want zero tax compliance headaches
- You need automated billing and subscriptions
- You prefer "it just works" with premium support

### Choose **Lemon Squeezy** if:
- You sell digital products (courses, ebooks, software)
- You want license key management built-in
- You're a solo creator or small team
- You want the simplest setup possible

### Choose **PayPal** if:
- Brand recognition matters for conversion
- You have a simple product catalog
- You're okay handling tax compliance yourself
- You want the lowest barrier to entry

---

## European Market Notes

1. **VAT/MOSS Registration:** All four require understanding EU VAT rules for digital services
2. **PSD2 Compliance:** Stripe and Paddle handle SCA requirements automatically
3. **Currency Support:** All support EUR; Stripe offers best multi-currency features
4. **Consumer Protection:** PayPal offers strong buyer protection (can increase disputes)
5. **SEPA Payments:** Stripe and PayPal support SEPA direct debit for EUR transactions

---

## Sources

- [Stripe Pricing](https://stripe.com/pricing)
- [Paddle Pricing](https://www.paddle.com/pricing)
- [Lemon Squeezy Pricing](https://www.lemonsqueezy.com/pricing)
- [PayPal Merchant Fees](https://www.paypal.com/us/business/fees)
