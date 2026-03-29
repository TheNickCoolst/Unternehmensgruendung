# Cloud Kostenoptimierung für Startups: $0 Cloud-Kosten

## Übersicht

Mit geschickter Nutzung kostenloser Tier-Angebote können Startups ihre Cloud-Kosten auf $0 halten. Nachfolgend ein Vergleich der wichtigsten Plattformen.

---

## 1. Vercel (Frontend/Full-Stack)

### Hobby Plan - Kostenlos (für immer)

| Resource | Limit |
|----------|-------|
| Edge Requests | 1M / Monat |
| Bandwidth | 100 GB / Monat |
| Active CPU | 4 Stunden / Monat |
| Provisioned Memory | 360 GB-hrs / Monat |
| Vercel Functions Invocations | 1M / Monat |
| ISR Reads | 1M / Monat |
| ISR Writes | 200K / Monat |
| Image Transformations | 5K / Monat |
| Edge Config Reads | 100K / Monat |
| Edge Config Writes | 100 / Monat |
| Vercel Sandbox (Active CPU) | 5 Std / Monat |
| Vercel Sandbox (Memory) | 420 GB-hrs / Monat |
| Vercel Sandbox (Creations) | 5K / Monat |
| Vercel Sandbox (Network) | 20 GB / Monat |
| Runtime Logs | 1 Stunde |
| Session Tracing | 1 Stunde |
| Web Analytics | 50K Events / Monat |
| Speed Insights | 10K Events / Monat |
| Custom Domains | 1 |

**Geeignet für**: React/Next.js, Static Sites, Serverless Functions

**Einschränkungen**:
- Keine Builds auf Hobby (nur Deployment)
- 1 Developer Seat
- Kein Support (nur Community)

---

## 2. Supabase (Backend/Datenbank)

### Free Plan - $0/Monat

| Resource | Limit |
|----------|-------|
| Database | 500 MB |
| File Storage | 1 GB |
| Monthly Bandwidth | 50 GB |
| API Requests | 50K / Monat |
| Auth Users | 10K / Monat |
| Realtime Connections | 200 |
| Database Backup | 7 Tage |

**Geeignet für**: PostgreSQL, Auth, Storage, Realtime Subscriptions

**Alternativen für $0**:

#### Option A: Supabase Local Development
- Supabase CLI kostenlos
- Lokale Entwicklung ohne Cloud-Kosten
- Production: Self-Hosting auf eigenem Server oder Docker

#### Option B: Railway (PostgreSQL)
- $1/Monat Minimum (nach 30-day Trial mit $5 Credits)
- Alternativ: 30 Tage kostenlos testen

#### Option C: Render PostgreSQL Free
- 256 MB RAM, 100 Connections
- 30 Tage Limit (danach kostenpflichtig)

#### Option D: Neon (Serverless PostgreSQL)
- 3 GB Storage kostenlos
- Serverless Architecture - zahle nur für tatsächliche Nutzung
- branching-Feature für Entwicklung

---

## 3. Railway (Backend/Full-Stack)

### Free Trial
- $5 Credits (30 Tage)
- Nach Trial: $1/Monat Minimum

| Resource | Limit (Free Trial) |
|----------|---------------------|
| vCPU | 2 |
| RAM | 1 GB |
| Volume Storage | 0.5 GB |
| Projects | 5 |
| Services | 5 |
| Replicas | 2 |
| Domains | 1 Trial + 1 Custom |

### Danach: Hobby Plan
- $5/Monat (inkl. $5 Usage Credit)
- Up to 1 vCPU / 0.5 GB RAM
- 0.5 GB Storage
- $0.50/GHz-sec compute, $0.15/GB egress

**Geeignet für**: Docker-Deployments, Node.js, Python, Go, Ruby

**Trick**: Nach 30-day Trial können Credits aufgebraucht werden und man zahlt erst bei Überschreitung. Kleine Apps bleiben unter $1/Monat.

---

## 4. Render (Full-Stack)

### Hobby Plan - $0/Monat + Compute

| Resource | Limit |
|----------|-------|
| RAM | 512 MB |
| CPU | 0.1 vCPU |
| Bandwidth | 100 GB / Monat |
| Projects | 1 |
| Environments | 2 |
| Build Minutes | 500 / Monat |
| Static Sites | Unbegrenzt |
| PostgreSQL Free | 256 MB, 100 Connections |
| Key/Value Store | 25 MB |
| Custom Domains | 2 |
| SSL | Inklusive |

**Compute Kosten (falls benötigt)**:

| Instance | RAM | CPU | Preis |
|----------|-----|-----|-------|
| Starter | 512 MB | 0.5 | $7/Monat |
| Standard | 2 GB | 1 | $25/Monat |

**Geeignet für**: Static Sites, einfache Web Services, PostgreSQL

**Einschränkungen**: 
- Free instances spin down nach 15 min Inaktivität
- Cold Start möglich

---

## 5. Fly.io (VMs/Containers)

### Status: Kein kostenloses Tier mehr

Fly.io hat 2024 sein kostenloses Tier eingestellt. Aktuelle Mindestkosten:

| VM Type | RAM | Preis/Monat |
|---------|-----|-------------|
| shared-cpu-1x | 256 MB | ~$2.02 |
| shared-cpu-1x | 512 MB | ~$3.32 |
| shared-cpu-1x | 1 GB | ~$5.92 |

**Features**:
- Global Anycast Network
- Managed Postgres ab ~$2/Monat
- Volumes: $0.15/GB/Monat
- Egress: $0.02-0.12/GB (je nach Region)

**Geeignet für**: Low-latency Apps, Global Deployment

---

## Optimale $0 Startup Stack

### Stack Option A: Komplett kostenlos (mit Einschränkungen)

| Komponente | Dienst | Kosten |
|------------|--------|--------|
| Frontend | Vercel Hobby | $0 |
| Database | Neon Free | $0 |
| Auth | Supabase Free | $0 |
| Storage | Supabase Free (1GB) | $0 |
| Hosting | Vercel/Netlify | $0 |

**Limits**: 
- Supabase Free: 50K API Requests, 500MB DB
- Neon Free: 3 GB Storage
- Vercel: 100 GB Bandwidth, 1M Functions

### Stack Option B: Minimaler Cash ($1-5/Monat)

| Komponente | Dienst | Kosten |
|------------|--------|--------|
| Frontend | Vercel Hobby | $0 |
| Database | Railway Hobby | $5 |
| Auth | Supabase Free | $0 |
| Storage | Supabase Free | $0 |
| Alternative DB | Neon | $0-5 |

### Stack Option C: Max Power (Production-ready)

| Komponente | Dienst | Kosten |
|------------|--------|--------|
| Frontend | Vercel Pro | $20/Monat |
| Database | Supabase Pro | $25/Monat |
| Hosting | Railway Pro | $20/Monat |
| Monitoring | Datadog | $0-15 |

---

## Spar-Tipps für $0 Cloud

### 1. Vercel Optimierung
- **ISR nutzen**: Cached pages zählen nicht als Serverless-Invocations
- **Edge Functions**: Schneller und günstiger als Serverless
- **Analytics begrenzen**: 50K Events reichen für kleine Apps

### 2. Supabase Optimierung
- **RLS (Row Level Security)**: Client-seitige Filterung reduziert API Calls
- **Caching**: Supabase hat eingebautes Caching
- **Self-Hosting**: Falls EC2/Railway bereits genutzt wird, Supabase selbst hosten

### 3. Datenbank-Alternativen
- **Neon**: Serverless PostgreSQL, 3 GB gratis
- **Planetscale**: MySQL-kompatibel, kostenloser Tier (500MB Storage)
- **CockroachDB Serverless**: 10 GB gratis
- **Turso**: SQLite-Edge, 9 GB gratis
- **MongoDB Atlas**: 512 MB gratis

### 4. Speicher-Alternativen
- **Cloudflare R2**: $0 für 10M Class A + 50M Class B Operations, $0.015/GB/Monat Storage
- **Backblaze B2**: $0.006/GB/Monat (mit Cloudflare Free Egress)
- **GitHub Packages**: 500 MB gratis für npm/Docker Images

### 5. Monitoring/Kostenkontrolle
- **Vercel Analytics**: 50K Events inklusive
- **Sentry**: 5K Errors/Monat gratis
- **Datadog**: 1 Host kostenlos
- **Betterstack/UptimeRobot**: Free Tier verfügbar

---

## Vergleichsmatrix

| Plattform | Free Tier | Paid ab | Best for |
|-----------|-----------|---------|----------|
| **Vercel** | Unbegrenzt | $20 | Next.js, Static Sites |
| **Supabase** | $0 (begrenzt) | $25 | PostgreSQL, Auth |
| **Railway** | $5 Trial/30 Tage | $5 | Docker, Any Stack |
| **Render** | $0 + Compute | $19/user | Ruby, Python |
| **Fly.io** | $0 (kein Tier) | ~$2 | Low-latency |
| **Netlify** | Unbegrenzt | $19 | JAMstack, Static |
| **Neon** | 3 GB | $0- | Serverless Postgres |

---

## Empfehlung für Startup MVP

1. **Frontend**: Vercel Hobby (kostenlos, CI/CD inklusive)
2. **Database**: Neon Free (3 GB PostgreSQL, serverless)
3. **Auth**: Supabase Free (10K User, oder Firebase Alternative)
4. **Storage**: Cloudflare R2 ($0 Operations, günstiger Storage)
5. **Analytics**: Vercel Analytics (50K Events inklusive)

**Gesamtkosten: $0/Monat** (bis ~10K MAU)

---

## Wann auf Paid umsteigen?

| Signal | Aktion |
|--------|--------|
| >100K API Requests/Monat | Supabase Pro ($25) |
| >100 GB Bandwidth | Vercel Pro ($20) |
| >50K Unique Visitors | Vercel Pro + Analytics |
| Production mit SLA | Railway Pro ($20) + Managed DB |
| Team >3 Developer | Entsprechender Team-Plan |

---

## Fazit

Mit der richtigen Kombination von Diensten ist ein $0 MVP möglich. Vercel + Neon + Supabase Free reicht für viele Anwendungsfälle. Sobald das Startup wächst, sind die monatlichen Kosten gut skalierbar und betragen typischerweise $20-50/Monat für ein Production-Startup mit moderatem Traffic.
