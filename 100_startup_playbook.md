# Startup Playbook

> **Master reference document for startup decisions. Complete this template once, revisit quarterly.**

---

## Table of Contents

1. [Business Model Canvas](#1-business-model-canvas)
2. [Tech Stack](#2-tech-stack)
3. [Go-to-Market Strategy](#3-go-to-market-strategy)
4. [Key Metrics](#4-key-metrics)
5. [Tools Stack](#5-tools-stack)
6. [Quick Reference](#6-quick-reference)

---

## 1. Business Model Canvas

### 1.1 Value Propositions

| # | Value Proposition | Target Customer Segment |
|---|-------------------|------------------------|
| 1 | _[Primary problem solved]_ | _[Primary segment]_ |
| 2 | _[Secondary value]_ | _[Secondary segment]_ |

**Value Proposition Statement Template:**
> We help [TARGET CUSTOMER] achieve [DESIRED OUTCOME] by [HOW YOU DO IT], unlike [COMPETITORS] who [KEY DIFFERENTIATOR].

### 1.2 Customer Segments

| Segment | Description | Size | Priority |
|---------|-------------|------|----------|
| Primary | _[Detailed ICP]_ | _[TAM/SAM/SOM]_ | P0 |
| Secondary | _[Next segment]_ | _[Size]_ | P1 |
| Tertiary | _[Future segment]_ | _[Size]_ | P2 |

### 1.3 Revenue Model

| Revenue Stream | Type | Price Point | Frequency |
|---------------|------|-------------|-----------|
| _[Product]_ | _[Subscription/One-time/Freemium]_ | €_ | _[Monthly/Annual]_ |
| _[Service]_ | _[Type]_ | €_ | _[One-time/Recurring]_ |

**Target Unit Economics:**
- Target CAC: €_
- Target LTV: €_
- Target LTV:CAC: _:1
- Target Payback Period: _ months

### 1.4 Cost Structure

| Cost Category | Monthly | Notes |
|--------------|---------|-------|
| Personnel | €_ | _FTE |
| Infrastructure | €_ | |
| Marketing | €_ | |
| Legal/Compliance | €_ | |
| Office/Tools | €_ | |
| **Total Burn** | **€_** | |

### 1.5 Key Partnerships

| Partner | Type | Value Delivered |
|---------|------|-----------------|
| _[Supplier/Partner]_ | _[Type]_ | _[What they provide]_ |

### 1.6 Key Resources

| Resource | Type | Criticality |
|----------|------|-------------|
| _[Resource]_ | _[Human/Technology/Intellectual]_ | _[High/Medium/Low]_ |

---

## 2. Tech Stack

### 2.1 Frontend

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Framework | Next.js 15 (App Router) | Server components, Turbopack, Server Actions |
| Language | TypeScript | Type safety |
| Styling | Tailwind CSS + shadcn/ui | Speed, accessible components |
| State | React Context / Zustand | Lightweight, minimal bundle |

### 2.2 Backend

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Database | Supabase (PostgreSQL) | RLS, Auth, Realtime, free tier |
| Auth | Supabase Auth | Email, OAuth, passwordless |
| Storage | Supabase Storage | S3-compatible, RLS policies |
| Edge Functions | Supabase Edge Functions | Deno runtime, global distribution |
| AI/ML | _[OpenAI API / Claude API]_ | _[Use case]_ |

### 2.3 Infrastructure

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Hosting | Vercel | Preview deployments, serverless, CDN |
| Domain | _[Provider]_ | _[Notes]_ |
| SSL | Auto (Vercel) | Included |
| Monitoring | _[Sentry]_ | Error tracking |
| Analytics | _[Google Analytics / Plausible]_ | _[Privacy-focused]_ |

### 2.4 Development Tools

| Tool | Purpose | Cost |
|------|---------|------|
| Cursor / Windsurf | AI coding (autonomous) | $15-20/mo |
| GitHub | Version control | Free |
| Figma | Design | Free tier |
| Notion | Documentation | Free tier |

### 2.5 MVP Architecture

```
┌─────────────────────────────────────┐
│           Next.js 15 App            │
│   (App Router + Server Actions)     │
└─────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────┐
│              Supabase               │
│  Postgres + Auth + Storage +        │
│  Realtime + Edge Functions          │
└─────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────┐
│             Vercel                  │
│   (CDN + Serverless + Edge)         │
└─────────────────────────────────────┘
```

### 2.6 Database Schema (MVP)

```sql
-- Tenants (organizations)
CREATE TABLE tenants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  plan TEXT DEFAULT 'free',
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Users with tenant association
CREATE TABLE users (
  id UUID PRIMARY KEY REFERENCES auth.users(id),
  tenant_id UUID REFERENCES tenants(id),
  email TEXT NOT NULL,
  role TEXT DEFAULT 'member'
);

-- Core entities (extend per feature)
CREATE TABLE projects (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID NOT NULL REFERENCES tenants(id),
  name TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now()
);
```

### 2.7 Security Checklist

- [ ] RLS enabled on all tables
- [ ] Auth email templates configured
- [ ] Environment variables on Vercel
- [ ] Rate limiting on public endpoints
- [ ] Custom domain + SSL
- [ ] Backup strategy configured

---

## 3. Go-to-Market Strategy

### 3.1 Channel Strategy

| Channel | Priority | Target | Monthly Budget |
|---------|----------|--------|----------------|
| Cold Outreach | P0 | _[ICP]_ | €_ |
| LinkedIn Organic | P1 | _[Audience]_ | €0 + _hrs |
| Content/SEO | P2 | _[Keywords]_ | €_ |
| Community | P3 | _[Platform]_ | €0 |

### 3.2 Cold Outreach Sequence

```
Day 0:  Email 1 - Value prop intro
Day 3:  Email 2 - Social proof
Day 7:  Email 3 - Demo offer
Day 14: Email 4 - Breakup email
Day 21: Email 5 - Re-engagement
```

**Outreach Tools:**
| Tool | Use | Free Tier |
|------|-----|-----------|
| Apollo.io | Email finder, sequences | 100 credits |
| Hunter.io | Email discovery | 25 searches/mo |
| Instantly.ai | Email sending | 500 emails/mo |
| LinkedIn Sales Nav | Prospecting | Free trial |

### 3.3 Content Strategy

| Content Type | Frequency | Platform | Goal |
|--------------|------------|----------|------|
| Blog posts | 2x/week | Website + Medium | SEO |
| LinkedIn posts | 3-5x/week | Personal + Company | Awareness |
| Case studies | 1x/month | Website | Social proof |
| Newsletter | 2x/month | _[Substack/Mailchimp]_ | Nurture |

### 3.4 Community Building

| Platform | Action | Time Investment |
|----------|--------|------------------|
| LinkedIn Groups | Engage 30-60 min/day | _hrs/week |
| Slack/Discord | Answer questions | _hrs/week |
| Reddit | Contribute genuinely | _hrs/week |

### 3.5 Pricing Strategy

| Tier | Price | Features | Target Segment |
|------|-------|----------|----------------|
| Free | €0 | _[Limited features]_ | _[Trial/Explorers]_ |
| Pro | €_/mo | _[Core features]_ | _[SMB]_ |
| Enterprise | €_/mo | _[Full features]_ | _[Enterprise]_ |

### 3.6 Launch Checklist

- [ ] Landing page live with waitlist
- [ ] Email infrastructure configured
- [ ] CRM set up (HubSpot free tier)
- [ ] Analytics tracking live
- [ ] First outreach campaign launched
- [ ] Social profiles optimized
- [ ] Case study/testimonial ready

---

## 4. Key Metrics

### 4.1 Revenue Metrics

| Metric | Definition | Target | Current |
|--------|------------|--------|---------|
| MRR | Monthly Recurring Revenue | €_ | €_ |
| ARR | Annual Recurring Revenue (MRR × 12) | €_ | €_ |
| ARPU | Average Revenue Per User (MRR ÷ Customers) | €_ | €_ |
| MoM Growth | Month-over-Month growth % | 10-15% | _% |

### 4.2 Customer Metrics

| Metric | Definition | Target | Current |
|--------|------------|--------|---------|
| Customers | Total active customers | _ | _ |
| New Customers | Acquired this month | _ | _ |
| Churn Rate | Lost customers ÷ Start of period | <7% | _% |
| NRR | Net Revenue Retention | >100% | _% |

### 4.3 Unit Economics

| Metric | Definition | Target | Current |
|--------|------------|--------|---------|
| CAC | Customer Acquisition Cost | €_ | €_ |
| LTV | Customer Lifetime Value | €_ | €_ |
| LTV:CAC | Lifetime Value ÷ CAC | >3:1 | _:1 |
| Payback Period | CAC ÷ Monthly ARPU | <12 mo | _ mo |

### 4.4 Engagement Metrics

| Metric | Definition | Target | Current |
|--------|------------|--------|---------|
| MAU | Monthly Active Users | _ | _ |
| DAU/MAU | Daily ÷ Monthly Active Ratio | >20% | _% |
| Trial Conversion | Trials → Paid % | >5% | _% |
| Feature Adoption | % using key features | >60% | _% |

### 4.5 Financial Metrics

| Metric | Definition | Target | Current |
|--------|------------|--------|---------|
| Burn Rate | Monthly cash spend | €_ | €_ |
| Runway | Cash ÷ Burn Rate | >12 mo | _ mo |
| Cash | Current cash balance | - | €_ |

### 4.6 KPI Dashboard Setup

| Tool | Use Case | Cost |
|------|----------|------|
| Google Looker Studio | Multi-source BI, charts | Free |
| Notion | Operations, lightweight | Free tier |
| Airtable | Flexible databases | Free tier |
| Metabase | SQL, self-hosted | Free |

---

## 5. Tools Stack

### 5.1 Communication

| Category | Tool | Alternative | Cost |
|----------|------|-------------|------|
| Email | _[Gmail/Google Workspace]_ | _ | €_/mo |
| Chat | _[Slack]_ | Discord | €_/mo |
| Video | _[Zoom]_ | Google Meet | €_/mo |
| Async | Loom | Vidyard | Free tier |

### 5.2 Project Management

| Category | Tool | Alternative | Cost |
|----------|------|-------------|------|
| Tasks | Notion | Linear | Free tier |
| Roadmap | _[Productboard]_ | Airtable | €_/mo |
| Docs | Notion | Confluence | Free tier |

### 5.3 Sales & CRM

| Category | Tool | Alternative | Cost |
|----------|------|-------------|------|
| CRM | HubSpot | Pipedrive | Free tier |
| Outreach | Apollo | Instantly | Free tier |
| Scheduling | Calendly | Cal.com | Free tier |

### 5.4 Marketing

| Category | Tool | Alternative | Cost |
|----------|------|-------------|------|
| Email | Mailchimp | ConvertKit | Free tier |
| Analytics | Google Analytics | Plausible | Free |
| SEO | Ubersuggest | Ahrefs | Free tier |
| Social | Buffer | Later | Free tier |
| Forms | Typeform | Tally | Free tier |

### 5.5 Product

| Category | Tool | Alternative | Cost |
|----------|------|-------------|------|
| Analytics | _[Mixpanel]_ | PostHog | Free tier |
| Feedback | Canny | Hellonext | Free tier |
| A/B Testing | _[Optimizely]_ | Google Optimize | Free |
| Support | _[Crisp]_ | Intercom | Free tier |

### 5.6 Finance & Legal

| Category | Tool | Alternative | Cost |
|----------|------|-------------|------|
| Banking | _[N26 / Holvi]_ | _ | €_/mo |
| Accounting | _[Lexoffice]_ | sevDesk | €_/mo |
| Invoicing | _[Stripe]_ | Paddle | 2.9%+ |
| Contract | _[Docracy]_ | PandaDoc | Free |

### 5.7 Security

| Category | Tool | Alternative | Cost |
|----------|------|-------------|------|
| Password | 1Password | Bitwarden | €_/mo |
| 2FA | _[Authy]_ | Google Auth | Free |
| Backup | _[Backblaze]_ | - | €_/mo |

---

## 6. Quick Reference

### 6.1 Key Decisions Matrix

| Decision | Choice | Review Date |
|----------|--------|-------------|
| Frontend Framework | Next.js 15 | _ |
| Database | Supabase | _ |
| Hosting | Vercel | _ |
| AI Coding | Windsurf | _ |
| CRM | HubSpot | _ |
| Email | Mailchimp | _ |
| Payments | Stripe | _ |

### 6.2 OKR Template

**Objective:** _[Company/Product North Star]_

| Key Result | Baseline | Target | Owner | Status |
|------------|----------|--------|-------|--------|
| KR1: _[Metric]_ | _ | _ | @_ | 🟡 |
| KR2: _[Metric]_ | _ | _ | @_ | 🟡 |
| KR3: _[Metric]_ | _ | _ | @_ | 🟡 |

### 6.3 Weekly Routine

| Day | Activity | Duration |
|-----|----------|----------|
| Monday | Metrics review, week planning | 1 hr |
| Tuesday-Thursday | Customer outreach, sales | _ hrs |
| Wednesday | Content creation | _ hrs |
| Friday | Product development | _ hrs |
| Friday | Retrospective, planning | 1 hr |

### 6.4 Monthly Review Checklist

- [ ] MRR, ARR, churn reviewed
- [ ] CAC/LTV calculated
- [ ] Runway projection updated
- [ ] Top 3 wins documented
- [ ] Top 3 challenges identified
- [ ] Next month priorities set
- [ ] Stakeholders updated

### 6.5 Emergency Contacts

| Role | Name | Contact |
|------|------|---------|
| Co-founder | _ | _ |
| Legal | _ | _ |
| Accountant | _ | _ |
| Developer | _ | _ |

---

## Appendix: Resource Links

| Resource | Link |
|----------|------|
| Business Model Canvas Template | https://miro.com/templates/business-model-canvas/ |
| Next.js Documentation | https://nextjs.org/blog/next-15 |
| Supabase Documentation | https://supabase.com/docs |
| Vercel Serverless Docs | https://vercel.com/docs/serverless-functions |
| AI Coding Tools Comparison | ./81_coding_tools.md |
| Customer Acquisition Guide | ./55_customer_acquisition.md |
| KPI Dashboard Guide | ./50_kpi_dashboard.md |
| MVP Technology Stack | ./67_mvp_technologie.md |

---

**Document Status:** Template
**Last Completed:** _
**Next Review:** _
**Version:** 1.0
