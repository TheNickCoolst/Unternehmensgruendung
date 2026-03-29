# Onboarding Automation System

## Overview

A complete onboarding automation system covering email drip campaigns, in-app tours, welcome flows, and trial-to-paid conversion strategies.

---

## 1. Email Drip Campaigns

### Campaign Structure

**Phase 1: Welcome (Days 1-3)**
- Day 1: Welcome email with account confirmation
- Day 2: Getting started guide
- Day 3: Feature highlights / "Success Overview"

**Phase 2: Education (Days 4-14)**
- Day 5: Tutorial series - Feature #1
- Day 8: Tutorial series - Feature #2
- Day 12: Best practices / use cases

**Phase 3: Engagement (Days 15-21)**
- Day 15: Case study / social proof
- Day 18: Tips & tricks newsletter
- Day 21: Check-in / satisfaction survey

**Phase 4: Conversion (Days 22-30)**
- Day 22: Trial ending soon warning
- Day 27: Limited-time offer
- Day 30: Final reminder + extension offer

### Email Automation Tools (Free Tier)

| Tool | Daily Limit | Best For |
|------|-------------|----------|
| Mailchimp | 500 contacts / 1000 emails/mo | Beginners |
| Sendinblue | 300 emails/day | Affordable |
| MailerLite | 1000 subscribers | Simple automation |
| HubSpot | 2000 emails/mo | Full CRM |

### Key Metrics to Track

- Open rate (target: 20-30%)
- Click-through rate (target: 2-5%)
- Unsubscribe rate (keep <0.5%)
- Conversion rate (target: 2-5%)

---

## 2. In-App Tours with Appcues (Free Tier)

### Appcues Free Tier Features

- 1 Appcues instance
- 3 Flows
- 500 monthly active users
- Basic targeting
- User segmentation

### Creating Effective In-App Tours

**Tour Structure:**

1. **Welcome Tour (First Login)**
   - Step 1: Highlight profile settings
   - Step 2: Show main dashboard
   - Step 3: Guide to first action
   - Length: 3-4 steps maximum

2. **Feature Discovery Tour (Day 3-5)**
   - Introduce key features one at a time
   - Use tooltips and hotspots
   - Include " dismiss" option

3. **Advanced Features Tour (Day 10+)**
   - For power users
   - Highlight time-saving features

### Best Practices

- Keep tours short (3-5 steps)
- Allow easy skipping
- Celebrate completion with positive feedback
- Track completion rates (target: >60%)

---

## 3. Welcome Flows

### Onboarding Flow Architecture

```
New User Signup
       ↓
   Welcome Email
       ↓
   In-App Tour
       ↓
   Day 3 Check-in
       ↓
   Day 7 Survey
       ↓
   Continue / Re-engage
```

### Welcome Email Template

**Subject:** Welcome to [Product] - Here's How to Get Started

```
Hi [Name],

Welcome to [Product]! We're excited to have you.

GETTING STARTED:
1. Complete your profile → [Link]
2. Try our main feature → [Link]
3. Join our community → [Link]

YOUR FREE TRIAL:
You have [X] days left to explore all features.

Need help? Reply to this email or visit our [Help Center].

Best,
[The Team]
```

### Re-engagement Flow (For Inactive Users)

- Day 2: "Did you complete setup?"
- Day 5: "Top 3 features you might like"
- Day 8: "See how others use [Product]"
- Day 12: Special offer or extension

---

## 4. Trial-to-Paid Conversion

### Conversion Strategy Framework

**Week 1: Value Demonstration**
- Show tangible results quickly
- Highlight ROI metrics
- Connect users with "quick wins"

**Week 2: Feature Unlocking**
- Create urgency with trial-only features
- Show premium capabilities
- Provide comparison tables

**Week 3: Social Proof & Pressure**
- Show team/company usage stats
- Display "popular" integrations
- Use scarcity (limited seats, expiring offers)

**Week 4: Final Conversion**
- Send 7-day warning
- 3-day warning with personal touch
- Day 1 (last day) - final offer
- Post-expiration: Win-back campaign

### Trial Extension Strategies

| Scenario | Extension Offer |
|----------|-----------------|
| High engagement, no purchase | +7 days free |
| Technical issue during trial | +14 days |
| Demo requested | +14 days with demo |
| Competitive switcher | +30 days |

### Pricing Page Optimization

- Show 3 tiers clearly (recommended tier highlighted)
- Annual vs monthly toggle (show annual savings)
- Include social proof near pricing
- Add FAQ section below pricing
- A/B test CTA wording

### Conversion Rate Benchmarks

| Metric | B2B SaaS | B2C |
|--------|----------|-----|
| Trial-to-paid | 10-15% | 2-5% |
| Free-to-paid | 2-5% | 1-2% |
| Trial completion | 40-60% | 20-30% |

---

## 5. Automation Implementation Checklist

### Setup Order

1. [ ] Define user personas and segments
2. [ ] Create email template library
3. [ ] Set up Appcues account and first tour
4. [ ] Configure CRM integration
5. [ ] Build trigger-based automation
6. [ ] Test all flows thoroughly
7. [ ] Monitor and optimize metrics

### Essential Integrations

- CRM (HubSpot, Salesforce)
- Analytics (Mixpanel, Amplitude)
- Email (Mailchimp, SendGrid)
- Support (Zendesk, Intercom)
- Billing (Stripe, Paddle)

---

## 6. Key Performance Indicators

### Onboarding Metrics

| KPI | Target | Measurement |
|-----|--------|-------------|
| Time to value (TTV) | < 5 min | First meaningful action |
| Activation rate | > 50% | Complete key action |
| Tour completion | > 60% | Appcues analytics |
| Email engagement | > 25% open rate | Email platform |
| Trial conversion | > 10% | Billing system |
| NPS at Day 30 | > 40 | Survey |

### Weekly Review Points

1. Trial start rate
2. Activation milestone completion
3. Tour completion rates
4. Email engagement
5. Conversion rate by cohort
6. Churn reasons

---

## 7. Tools Summary

### Free Tier Options

| Category | Tool | Limits |
|----------|------|--------|
| Email | Mailchimp | 500 contacts |
| Email | Sendinblue | 300/day |
| In-App | Appcues | 500 MAU, 3 flows |
| In-App | WalkMe | Free tier limited |
| Automation | HubSpot | 2000 emails/mo |
| Analytics | Mixpanel | 100K events/mo |
| Analytics | Amplitude | 10M events/mo |

---

## 8. Example Timeline

**Day 0:** User signs up
- Trigger: `user.signup` event
- Action: Send welcome email, trigger in-app tour

**Day 1:** Profile completion check
- Trigger: `profile_complete` = false after 24h
- Action: Send "complete your profile" email

**Day 3:** Engagement check
- Trigger: `last_active` > 48h
- Action: Send re-engagement email, show tooltip

**Day 7:** Trial midpoint survey
- Trigger: Time-based (Day 7)
- Action: Send NPS survey, segment by response

**Day 14:** Feature education
- Trigger: `used_feature_x` = false
- Action: Send targeted tutorial email

**Day 25:** Conversion push
- Trigger: `days_remaining` = 5
- Action: Send urgency email with offer

**Day 30:** Final conversion
- Trigger: `trial_end` date
- Action: Send last-day reminder, show conversion modal in-app

---

## 9. Common Mistakes to Avoid

1. **Too many emails** - Max 2-3 per week during trial
2. **Long tours** - Break into 3-step chunks
3. **No personalization** - Use name, company, use case
4. **Ignoring analytics** - Review weekly metrics
5. **No clear CTA** - Every email should have one action
6. **Poor timing** - Send emails during business hours
7. **Mobile neglect** - Test on all devices

---

## 10. Resources

- Appcues Academy: https://www.appcues.com/academy
- HubSpot Academy: https://academy.hubspot.com/
- Intercom Onboarding Playbook
- Refinder's Trial Tactics
