# SaaS KPI Dashboard Templates for Startups

## Overview

This guide provides free KPI tracking solutions for startups using four tools:
- **Google Looker Studio** (formerly Data Studio) - Free cloud-based
- **Notion** - Free tier available
- **Airtable** - Free tier available
- **Metabase** - Self-hosted open source (free)

---

## Essential SaaS KPIs to Track

| Category | KPI | Formula |
|----------|-----|---------|
| **Revenue** | MRR | Sum of all active subscriptions |
| **Revenue** | ARR | MRR × 12 |
| **Revenue** | ARPU | MRR / Total Customers |
| **Growth** | MoM Growth | (Current MRR - Previous MRR) / Previous MRR × 100 |
| **Retention** | Churn Rate | Lost Customers / Start of Period Customers × 100 |
| **Retention** | Net Revenue Retention | (MRR + Expansion - Contraction - Churn) / Previous MRR × 100 |
| **Unit Economics** | CAC | Total Sales & Marketing Costs / New Customers Acquired |
| **Unit Economics** | LTV | ARPU × Average Customer Lifetime |
| **Efficiency** | LTV:CAC | LTV / CAC |
| **Efficiency** | Payback Period | CAC / ARPU |
| **Usage** | MAU | Unique active users in 30 days |
| **Usage** | DAU/MAU | Daily Active Users / Monthly Active Users |
| **Financial** | Burn Rate | Monthly Cash Spend |
| **Financial** | Runway | Cash Balance / Burn Rate |

---

## 1. Google Looker Studio (Free)

### Features
- Connects to 100+ data sources (Google Analytics, Sheets, databases)
- Customizable charts and visualizations
- Report templates available in gallery
- Scheduled email reports
- Sharing and collaboration

### Setup Instructions
1. Go to [lookerstudio.google.com](https://lookerstudio.google.com)
2. Create account with Google
3. Use pre-built connectors or Google Sheets as data source
4. Select from chart types: scorecards, time series, pie charts, tables

### Dashboard Template Structure

```
┌─────────────────────────────────────────────────────────────────┐
│  EXECUTIVE SUMMARY                                               │
├─────────────────┬─────────────────┬─────────────────┬───────────┤
│  MRR            │  ARR            │  Churn Rate     │  LTV:CAC  │
│  [Scorecard]    │  [Scorecard]    │  [Scorecard]    │  [Scorecard] │
├─────────────────┴─────────────────┴─────────────────┴───────────┤
│  MRR Trend (12 months)                                          │
│  [Area Chart]                                                    │
├─────────────────────────────────────┬───────────────────────────┤
│  Customer Growth                    │  Revenue Mix              │
│  [Combo Chart]                      │  [Pie Chart]              │
├─────────────────────────────────────┴───────────────────────────┤
│  Cohort Retention Table                                          │
│  [Table with conditional formatting]                            │
└─────────────────────────────────────────────────────────────────┘
```

### Recommended Metrics for Looker Studio
- Time series: MRR, ARR, Churn, MAU
- Scorecards: Current values with % change
- Tables: Cohort data, top customers
- Pie/Donut: Revenue by plan, customer segments

---

## 2. Notion (Free Tier)

### Features
- Flexible database views (table, board, calendar, list)
- Formulas for calculations
- Linked databases
- Templates gallery available
- Cross-functional use

### Setup Instructions
1. Create workspace at [notion.so](https://notion.so)
2. Create database with properties for each KPI
3. Use formula property for calculations
4. Create filtered views for different time periods

### Dashboard Template Structure

```
┌─────────────────────────────────────────────────────────────────┐
│  SaaS KPI Dashboard                                              │
├─────────────────────────────────────────────────────────────────┤
│  FINANCE                                                         │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐            │
│  │ MRR          │ │ ARR          │ │ ARPU         │            │
│  │ €X,XXX       │ │ €XX,XXX     │ │ €XX          │            │
│  │ ▲ X% MoM     │ │ ▲ X% YoY    │ │ ▲ X% MoM     │            │
│  └──────────────┘ └──────────────┘ └──────────────┘            │
│                                                                  │
│  CUSTOMER METRICS                                                │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐            │
│  │ Customers    │ │ Churn Rate   │ │ LTV          │            │
│  │ XXX          │ │ X.X%         │ │ €X,XXX       │            │
│  └──────────────┘ └──────────────┘ └──────────────┘            │
│                                                                  │
│  [Table View: Monthly Metrics - filtered by month]              │
│  [Board View: Growth Initiatives]                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Notion Database Properties
| Property | Type | Description |
|----------|------|-------------|
| Month | Date | Reporting period |
| MRR | Number | Monthly recurring revenue |
| New MRR | Number | Revenue from new customers |
| Expansion MRR | Number | Revenue from upsells |
| Churned MRR | Number | Lost revenue |
| Customers | Number | Total active customers |
| New Customers | Number | Acquired this month |
| Churned Customers | Number | Lost this month |
| CAC | Number | Customer acquisition cost |
| Burn Rate | Number | Monthly cash burn |

### Notion Formulas
```
Net MRR Change: prop["New MRR"] + prop["Expansion MRR"] - prop["Churned MRR"]
Churn Rate: prop["Churned Customers"] / prop["Customers"] * 100
LTV: prop["ARPU"] * 12 * 3 (assuming 3 year avg lifetime)
```

---

## 3. Airtable (Free Tier)

### Features
- Spreadsheet-like interface with database power
- Multiple views: Grid, Calendar, Kanban, Gallery
- Interfaces for dashboards
- Automations (limited on free tier)
- 1,200 records per base on free plan

### Setup Instructions
1. Sign up at [airtable.com](https://airtable.com)
2. Create base from template or blank
3. Configure fields and views
4. Use Interface Designer for dashboard (free)
5. Connect to external data via integrations

### Dashboard Template Structure

```
┌─────────────────────────────────────────────────────────────────┐
│  SaaS KPI Dashboard - Airtable Interface                        │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐    │
│  │   MRR   │ │   ARR   │ │  Churn │ │  LTV    │ │  CAC    │    │
│  │  €X,XXX │ │ €XX,XXX │ │   X.X%  │ │ €X,XXX  │ │  €XXX   │    │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘    │
│                                                                  │
│  ┌───────────────────────────────┐ ┌───────────────────────────┐│
│  │ MRR History                  │ │ Customer Cohort Grid      ││
│  │ [Chart: Bar/Line]             │ │ [Grid: Heatmap]           ││
│  └───────────────────────────────┘ └───────────────────────────┘│
│                                                                  │
│  ┌───────────────────────────────┐ ┌───────────────────────────┐│
│  │ Top Customers                 │ │ Upcoming Renewals         ││
│  │ [Grid View]                   │ │ [Calendar View]           ││
│  └───────────────────────────────┘ └───────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
```

### Airtable Fields for SaaS KPIs
| Field | Type | Description |
|-------|------|-------------|
| Date | Date | Month/Period |
| MRR | Currency | Monthly recurring revenue |
| NewMRR | Currency | New business revenue |
| ExpansionMRR | Currency | Upsell revenue |
| ChurnedMRR | Currency | Lost revenue |
| NetNewMRR | Formula | NewMRR + ExpansionMRR - ChurnedMRR |
| Customers | Number | Total customers |
| ChurnRate | Formula | Churned / Total * 100 |
| ARPU | Currency | MRR / Customers |
| BurnRate | Currency | Monthly expenses |
| Cash | Currency | Cash balance |
| Runway | Formula | Cash / BurnRate |

---

## 4. Metabase (Self-Hosted Free)

### Features
- Open source, self-hosted
- Docker deployment (single command)
- SQL query builder + visual query editor
- Dashboards with filters
- Natural language querying (Metabot AI in paid)
- 15+ database connections

### Setup Instructions
1. Install Docker on your server
2. Run: `docker run -d -p 3000:3000 metabase/metabase`
3. Access via browser at http://localhost:3000
4. Connect to your database (PostgreSQL, MySQL, etc.)
5. Create questions and dashboards

### Dashboard Template Structure

```
┌─────────────────────────────────────────────────────────────────┐
│  SaaS Executive Dashboard                                       │
├─────────────────────────────────────────────────────────────────┤
│  [Header: Company Name | Period: Last 30 Days | Refresh: Daily]  │
├─────────────────────────────────────────────────────────────────┤
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐   │
│  │    MRR     │ │    ARR     │ │   Churn    │ │   LTV:CAC  │   │
│  │  €XXX,XXX  │ │ €X,XXX,XXX │ │    X.X%    │ │    X.X:1   │   │
│  │   ↑ X.X%   │ │    ↑ X.X%  │ │   ↓ X.X%   │ │   ↑ X.X%   │   │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘   │
├─────────────────────────────────────────────────────────────────┤
│  MRR Waterfall Chart                                             │
│  [Starting MRR → +New → +Expansion → -Contraction → -Churn]     │
├─────────────────────────────────────┬───────────────────────────┤
│  Customer Growth Trend              │  Revenue by Plan          │
│  [Line Chart: 12 months]            │  [Donut Chart]            │
├─────────────────────────────────────┴───────────────────────────┤
│  Cohort Retention Matrix                                        │
│  [Table: Month 1-12 retention percentages]                      │
├─────────────────────────────────────────────────────────────────┤
│  Filter: [Date Range ▼] [Plan ▼] [Segment ▼] [Region ▼]        │
└─────────────────────────────────────────────────────────────────┘
```

### Recommended Metabase Questions/SQL

**MRR Over Time:**
```sql
SELECT 
    DATE_TRUNC('month', created_at) AS month,
    SUM(amount) AS mrr
FROM subscriptions
WHERE status = 'active'
GROUP BY 1
ORDER BY 1
```

**Churn Rate Calculation:**
```sql
SELECT 
    DATE_TRUNC('month', cancelled_at) AS month,
    COUNT(*) AS churned_customers,
    LAG(COUNT(*)) OVER (ORDER BY DATE_TRUNC('month', cancelled_at)) AS prev_customers,
    COUNT(*) * 100.0 / LAG(COUNT(*)) OVER (ORDER BY DATE_TRUNC('month', cancelled_at)) AS churn_rate
FROM customers
WHERE cancelled_at IS NOT NULL
GROUP BY 1
```

**LTV:CAC Ratio:**
```sql
SELECT 
    AVG(ltv) AS avg_ltv,
    AVG(cac) AS avg_cac,
    AVG(ltv) / AVG(cac) AS ltv_cac_ratio
FROM (
    SELECT 
        customer_id,
        SUM(amount) * 36 AS ltv,
        (SELECT SUM(cost) FROM marketing_spend WHERE DATE_TRUNC('year', date) = DATE_TRUNC('year', CURRENT_DATE)) / 
        COUNT(DISTINCT customer_id) AS cac
    FROM subscriptions
    GROUP BY customer_id
) sub
```

---

## Quick Comparison

| Feature | Looker Studio | Notion | Airtable | Metabase |
|---------|---------------|--------|----------|----------|
| **Cost** | Free | Free tier | Free tier | Free (self-hosted) |
| **Data Capacity** | Unlimited | Unlimited | 1,200 records | Unlimited |
| **SQL Support** | Via connectors | No | No | Yes |
| **Charts** | Yes (15+) | Limited | Yes | Yes (10+) |
| **Real-time** | Yes | Manual | Limited | Yes |
| **Learning Curve** | Medium | Low | Low | Medium |
| **Best For** | Multi-source BI | Operations | Flexible DB | Technical teams |

---

## Implementation Checklist

### Phase 1: Foundation (Week 1)
- [ ] Choose primary tracking tool
- [ ] Set up data collection (Stripe, payment processor export)
- [ ] Create monthly metrics table

### Phase 2: Dashboard (Week 2)
- [ ] Build revenue metrics
- [ ] Add customer metrics
- [ ] Create churn tracking
- [ ] Set up automated refresh/updates

### Phase 3: Analysis (Week 3)
- [ ] Add cohort analysis
- [ ] Build retention tables
- [ ] Create variance explanations

### Phase 4: Automation (Week 4)
- [ ] Schedule automatic reports
- [ ] Set up alerts for anomalies
- [ ] Create stakeholder views

---

## KPI Targets for Early-Stage SaaS

| Stage | MRR Growth | Churn | LTV:CAC | CAC Payback |
|-------|------------|-------|---------|-------------|
| Seed | 10-15% MoM | <7% | >3:1 | <12 months |
| Series A | 8-12% MoM | <5% | >4:1 | <9 months |
| Series B | 5-8% MoM | <3% | >5:1 | <6 months |

---

## Data Sources to Connect

For accurate tracking, connect to:
1. **Payment processor** (Stripe, Paddle, Chargebee)
2. **CRM** (HubSpot, Salesforce)
3. **Analytics** (Google Analytics, Mixpanel, Amplitude)
4. **Spreadsheet** (Google Sheets, Excel) for financial data

---

*Last Updated: March 2026*
