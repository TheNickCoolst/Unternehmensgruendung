# Tech Stack Decision Framework for Bootstrapped SaaS 2026

## Overview

This framework helps solo founders and small teams choose a production-ready tech stack that balances development speed, scalability, and cost efficiency.

---

## 1. Frontend Framework: Next.js vs Remix vs Astro

### Decision Matrix

| Criteria | Next.js 15 | React Router v7 (Remix) | Astro 5 |
|----------|-----------|------------------------|--------|
| **Best For** | Complex apps, large teams, enterprise features | Data-heavy apps, forms, mutations | Content-driven sites, landing pages, blogs |
| **Learning Curve** | Steeper | Moderate | Gentle |
| **Performance** | Excellent (RSC, Turbopack) | Excellent | Best-in-class ( Islands) |
| **Ecosystem** | Largest | Good | Growing rapidly |
| **Vercel Integration** | Native | Good | Good |
| **Serverless** | Native | Native | With adapter |
| **Starting Cost** | $0 (Vercel hobby) | $0 (Cloudflare Workers) | $0 (Vercel/Cloudflare) |

### Recommendation

**Choose Next.js 15** if:
- Building a complex SaaS with authenticated users, dashboards, settings
- Need the largest ecosystem of libraries and examples
- Plan to scale to multiple developers
- Want to move fast with proven patterns (App Router)

**Choose React Router v7** if:
- You love Remix's data loading patterns (loaders/actions)
- Want React Router's stability with Remix's features merged
- Building forms-heavy applications
- Prefer web platform fundamentals over framework abstractions

**Choose Astro 5** if:
- Primary goal is content/marketing-heavy site with some app features
- Want the fastest possible static pages
- Building a blog/documentation site that happens to have SaaS features
- Prioritize SEO and initial page load above all

### 2026 Reality Check

- Next.js has ~80% market share in React meta-framework space
- Remix merged into React Router - active development continues
- Astro is the performance leader but less suited for complex app logic
- All three can deploy serverless today

---

## 2. Styling: Tailwind CSS vs CSS Modules

### Decision Matrix

| Criteria | Tailwind CSS | CSS Modules |
|----------|-------------|-------------|
| **Development Speed** | Faster (utility-first) | Moderate |
| **Bundle Size** | Configurable (purges unused) | Auto (tree-shakes) |
| **Learning Curve** | Requires learning utilities | Familiar CSS |
| **Consistency** | Enforced design tokens | Flexible |
| **Runtime Overhead** | None (build-time) | None |
| **Design System** | Built-in with config | Roll your own |

### Recommendation

**Choose Tailwind CSS** if:
- You want development velocity above all
- Need to build many UI components quickly
- Want built-in design token system
- Are solo or small team without dedicated designer

**Choose CSS Modules** if:
- You prefer writing "real" CSS
- Team has strong CSS fundamentals
- Building a design system from scratch
- Want to avoid utility-class soup

### 2026 Reality Check

- Tailwind CSS 4.x has improved performance and DX
- Both have zero runtime overhead
- Tailwind's VSCode/IntelliJ support is excellent
- Component libraries (shadcn/ui, Tailwind UI) assume Tailwind

---

## 3. Database: PostgreSQL vs MongoDB

### Decision Matrix

| Criteria | PostgreSQL 18 | MongoDB |
|----------|--------------|---------|
| **Data Model** | Relational | Document |
| **Transactions** | ACID native | ACID (multi-doc) |
| **Joins** | Native SQL joins | Manual denormalization |
| **Schema** | Strongly typed | Schema-less/flexible |
| **Scaling** | Vertical + logical replication | Horizontal sharding |
| **Cost** | Free (self-hosted) or ~$15/mo managed | ~$15/mo Atlas tier |
| **JSON Support** | Excellent (JSONB) | Native documents |
| **Full-Text Search** | Built-in (pg_trgm, tsvector) | Atlas Search |
| **Team Familiarity** | Most devs know SQL | Many NoSQL background |

### Recommendation

**Choose PostgreSQL** if:
- You model entities with relationships (users, subscriptions, invoices)
- Need reliable transactions for financial data
- Team knows SQL
- Want to use Prisma, Drizzle, or SQL-based ORMs
- Building anything that involves reporting/analytics

**Choose MongoDB** if:
- Data is document-shaped naturally (content, logs, nested structures)
- Schema changes frequently during early development
- You need flexible "schemaless" during prototyping
- Atlas ecosystem (Atlas AI, Charts) adds value

### 2026 Reality Check

- PostgreSQL has become the default for 90% of SaaS applications
- MongoDB's "flexibility" often creates migration pain later
- Modern ORMs (Prisma, Drizzle) make PostgreSQL as developer-friendly as MongoDB
- Managed PostgreSQL (Neon, Supabase, Railway, PlanetScale) costs ~$10-20/mo
- Serverless PostgreSQL (Neon, Supabase) has generous free tiers

---

## 4. Deployment: Traditional Hosted vs Serverless

### Decision Matrix

| Criteria | Traditional (VPS/Docker) | Serverless (Vercel/Fly.io) |
|----------|------------------------|---------------------------|
| **Cold Starts** | None (always on) | Potential (mitigated) |
| **Cost Model** | Fixed monthly | Usage-based |
| **Scaling** | Manual/config | Automatic |
| **Complexity** | Higher (infra) | Lower (managed) |
| **Vendor Lock-in** | Low | Medium-High |
| **Free Tier** | None | Generous (Vercel hobby) |
| **Max Cost** | Predictable | Variable |
| **Database Connection** | Direct | Connection pooling required |

### Recommendation

**Choose Serverless (Vercel/Cloudflare)** if:
- Solo founder or small team without DevOps capacity
- Traffic is variable/unpredictable
- Want to move fast without infrastructure management
- Building on Next.js (Vercel) or Astro (Cloudflare/Vercel)

**Choose Traditional (Fly.io/Railway/self-hosted)** if:
- Need predictable monthly costs
- Traffic is relatively constant
- Want more control over the environment
- Running workloads not suited for serverless (WebSockets, long-running)

### 2026 Reality Check

- Vercel Hobby: Unlimited personal projects, $20/mo for teams
- Cloudflare Workers: 100k requests/day free, Workers AI available
- Fly.io: $1.67/mo per VM, SQLite support, ближе к metal
- Railway: Usage-based, ~$5/mo for light usage
- Neon (Serverless Postgres): 0.5GB storage free, branching feature excellent

---

## 5. The Bootstrapped SaaS Stack (2026 Recommended)

### Minimum Viable Stack

```
Frontend:    Next.js 15 (App Router) + Tailwind CSS
Database:    PostgreSQL (Neon serverless or Supabase)
Auth:        Clerk or NextAuth.js (Auth.js v5)
Payments:    Stripe
Deployment:  Vercel
Monitoring:  Sentry + Vercel Analytics
```

### Cost at Launch (Monthly)

| Service | Cost |
|---------|------|
| Vercel Hobby | $0 |
| Neon Serverless PostgreSQL | $0 (free tier) |
| Clerk (up to 10k monthly active users) | $0 |
| Stripe | 2.9% + 30¢ per transaction |
| Domain | ~$10-15/year |

**Total: ~$0-25/mo at MVP stage**

### Full-Stack Stack (When Revenue Starts)

```
Frontend:    Next.js 15 + Tailwind CSS + shadcn/ui
Backend:     Next.js API Routes + Server Actions
Database:    Neon (serverless PostgreSQL)
ORM:         Prisma or Drizzle
Auth:        Clerk (or self-hosted Lucia)
Payments:    Stripe + Billing
Email:       Resend
Storage:     Cloudflare R2 or AWS S3
Hosting:     Vercel
CDN:         Vercel Edge (built-in)
Monitoring:  Sentry + Highlight or Posthog
```

---

## 6. Decision Framework Flowchart

```
Is it a content-heavy site with minimal user accounts?
├── YES → Astro 5 + Tailwind
└── NO ↓

Is it a complex SaaS with dashboards/settings/workflows?
├── YES → Next.js 15 + Tailwind
└── NO ↓

Is it a data-heavy app with lots of forms/CRUD?
├── YES → React Router v7 (Remix)
└── NO ↓

Do you need relational data with transactions?
├── YES → PostgreSQL
└── NO ↓

Do you have variable traffic?
├── YES → Serverless (Vercel + Neon)
└── NO ↓

Do you have DevOps capacity?
├── YES → Fly.io + managed PostgreSQL
└── Use serverless
```

---

## 7. Common Mistakes to Avoid

### Framework Mistakes
- **Choosing "bleeding edge" over "proven"**: Next.js 15 is stable. Remix is now React Router v7 - still stable but smaller community.
- **Over-engineering with micro-frontends**: Ship a monolith first.
- **Astro for a complex app**: Astro's islands architecture adds complexity for app-like features.

### Database Mistakes
- **Choosing MongoDB "for flexibility"**: PostgreSQL with JSONB gives flexibility + relational integrity.
- **Starting without an ORM**: Prisma/Drizzle prevent "schema drift" and speed up development.
- **Connection pool neglect**: Serverless + PostgreSQL = use Neon/Prisma connection pooling.

### Deployment Mistakes
- **Premature optimization**: Start serverless, migrate if costs spike.
- **Ignoring cold starts**: If they matter, test early. Most SaaS doesn't need sub-100ms cold starts.
- **DIY infrastructure**: Use managed services until you have the team to manage it.

---

## 8. Stack Switching Costs

Before committing, understand the switching costs:

| Decision | Reversibility | Effort to Change |
|----------|---------------|-------------------|
| Next.js ↔ Remix | Low (both React) | 2-4 weeks |
| Astro ↔ Next.js | Medium | 4-8 weeks |
| Tailwind ↔ CSS | Low | 2-4 weeks (mechanical) |
| PostgreSQL ↔ MongoDB | High | 8-16 weeks |
| Serverless ↔ VPS | Medium | 2-4 weeks |

**Key insight**: Database choice is hardest to reverse. Framework choice matters less with modern React.

---

## 9. Resources for Each Stack

### Next.js + PostgreSQL
- [Next.js Docs](https://nextjs.org/docs)
- [Prisma Docs](https://prisma.io/docs)
- [Vercel Deployment](https://vercel.com/docs)
- [Supabase/Neon for PostgreSQL](https://neon.tech/docs)

### React Router v7
- [React Router v7 Docs](https://reactrouter.com/start/home)
- [Remix RSC Preview](https://remix.run/blog/rsc-preview)

### Astro
- [Astro Docs](https://docs.astro.build/)
- [Astro 5 Content Layer](https://astro.build/blog/astro-5/)

### Database
- [PostgreSQL 18 Docs](https://www.postgresql.org/docs/18/)
- [Neon Serverless](https://neon.tech)
- [Supabase](https://supabase.com/docs)

---

## 10. Final Recommendation

For a bootstrapped SaaS in 2026:

**Default choice: Next.js 15 + Tailwind CSS + PostgreSQL + Vercel**

This stack gives you:
1. Fastest development velocity (proven patterns, largest ecosystem)
2. Lowest time to production (everything integrates)
3. Lowest cost at MVP ($0 hosting, $0 database)
4. Easiest hiring (most React devs know Next.js)
5. Clearest upgrade path (Vercel scales with you)

Reserve alternative choices for specific requirements:
- Astro only if content-first is genuinely your priority
- React Router only if you're coming from Remix
- MongoDB only if you have a specific document-shaped data problem

---

*Last updated: March 2026*
