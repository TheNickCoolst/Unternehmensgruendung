# Kosten einer Free Tools Website

## Übersicht

Eine Free Tools Website bietet Tools kostenlos an, typischerweise um Leads zu generieren, Traffic aufzubauen oder eine Community aufzubauen. Die Kosten variieren stark je nach technischem Ansatz.

---

## 1. Domainkosten

| Anbieter | .com | .io | .de | .app |
|----------|------|-----|-----|------|
| Namecheap | $10-15/Jahr | $20-30/Jahr | $10-15/Jahr | $12-15/Jahr |
| Cloudflare Registrar | ab $7.85/Jahr | ab $7.85/Jahr | - | ab $7.85/Jahr |
| Google Domains | $12/Jahr | $12/Jahr | $11/Jahr | $12/Jahr |

**Empfehlung**: Cloudflare Registrar bietet transparente Preise ohne versteckte Kosten. Für eine Free Tools Website reicht eine .com oder .io Domain aus.

---

## 2. Hosting-Kosten

### Static Site Hosting (Free Tier)

| Anbieter | Free Plan | Bezahlplan ab |
|----------|-----------|---------------|
| **GitHub Pages** | Kostenlos (öffentlich) | - |
| **Netlify** | 300 Credits/Monat (~100GB Bandwidth) | $9/Monat (1.000 Credits) |
| **Vercel** | Hobby: Free (100GB BW, 1M Requests) | $20/Monat (Pro) |
| **Cloudflare Pages** | 500 Builds/Monat, 100GB Bandwidth | $20/Monat (Pro) |

### Dynamic Hosting

| Anbieter | Free Tier | Bezahlplan ab |
|----------|-----------|---------------|
| **Railway** | $5 Free Credits | $2/GB RAM |
| **Render** | Free (sleeps nach 15min) | $7/Monat (Basic) |
| **Fly.io** | 3 Shared VMs free | $2/VM |
| **Heroku** | Free (sleeps) | $7/Dyno |
| **AWS** | 12 Monate Free Tier | Pay-as-you-go |

---

## 3. Development Time

### Static Site Generator (SSG)

| SSG | Lernkurve | Initial Setup | typical Time |
|-----|-----------|---------------|--------------|
| **Astro** | Mittel | Schnell ( islands architecture) | 20-40h |
| **Next.js** | Mittel-Hoch | Mittel | 40-80h |
| **Hugo** | Niedrig | Schnell | 10-20h |
| **Jekyll** | Niedrig | Schnell | 10-20h |
| **Gatsby** | Mittel | Mittel | 30-60h |
| **Eleventy** | Niedrig | Schnell | 15-30h |
| **VitePress** | Niedrig | Schnell | 10-20h |

### Dynamic/CMS-based

| Framework | Lernkurve | Initial Setup | typische Zeit |
|-----------|-----------|---------------|---------------|
| **WordPress** | Niedrig | Schnell (mit Themes) | 5-20h |
| **Strapi** | Mittel | Mittel | 40-80h |
| **Sanity** | Mittel | Mittel | 30-60h |
| **Supabase + Next.js** | Hoch | Mittel | 80-160h |

### Kostenvergleich Development

| Ansatz | DIY (Eigenentwicklung) | Freelancer | Agentur |
|--------|-------------------------|------------|---------|
| Static Site | 20-80h = $0 (Eigenleistung) | $2.000-8.000 | $10.000-30.000 |
| Dynamic Site | 40-160h = $0 (Eigenleistung) | $5.000-20.000 | $25.000-100.000 |

---

## 4. Wartung (Maintenance)

### Static Site

| Aufgabe | Aufwand/Monat | Kosten |
|---------|---------------|--------|
| Content Updates | 2-5h | $0 (DIY) |
| Security Updates | 0.5-1h | $0 |
| Performance Monitoring | 0.5h | $0 |
| Backup | Automatisch | $0 |
| SSL Zertifikate | Automatisch | $0 |
| **Gesamt** | **3-7h** | **$0** |

### Dynamic Site

| Aufgabe | Aufwand/Monat | Kosten |
|---------|---------------|--------|
| Content Updates | 5-20h | $0 (DIY) |
| Security Updates | 2-5h | $0 |
| Database Backups | 1-2h | $0-10 |
| Server Maintenance | 2-5h | $0-50 |
| Dependency Updates | 2-4h | $0 |
| SSL Zertifikate | Automatisch | $0 |
| **Gesamt** | **12-36h** | **$0-60/Monat** |

---

## 5. Static vs. Dynamic - Vergleich

| Kriterium | Static Site | Dynamic Site |
|-----------|-------------|--------------|
| **Hosting Kosten** | $0 (GitHub Pages) | $0-50/Monat |
| **Domain** | $10-15/Jahr | $10-15/Jahr |
| **Initial Development** | 20-80h | 40-160h |
| **Skalierbarkeit** | Excellent (CDN) | Mittel (Server-basiert) |
| **Sicherheit** | Sehr Hoch | Mittel-Hoch |
| **Wartung** | Minimal | Regelmäßig |
| **Offline-Fähigkeit** | Ja (PWA) | Nein |
| **Interaktivität** | Eingeschränkt (JS) | Voll |
| **Datenbank** | Nicht nativ | Optional |
| **SEO** | Exzellent | Gut |
| **Time-to-First-Byte** | <50ms | 200-500ms |
| **Kosten bei Traffic-Wachstum** | $0 (bis 100k/Monat) | Steigend |

### Für Free Tools Website ideal:

**Static mit Client-Side Interaktivität**:
- Astro + React/Vue Islands
- Next.js (Static Export)
- VitePress + Web Components

**Kostenrahmen für 100.000 Pageviews/Monat**:

| Setup | Hosting | Domain | Entwicklung | Jahr 1 Total |
|-------|---------|--------|-------------|--------------|
| Minimal (GitHub Pages) | $0 | $15 | 40h DIY | ~$15 |
| Standard (Netlify) | $0-9/Monat | $15 | 40h DIY | ~$123 |
| Professional (Vercel Pro) | $20/Monat | $15 | 40h DIY | ~$255 |

---

## 6. Additional Kosten die zu beachten sind

### Optional aber empfohlen:

| Service | Kosten | Nutzen |
|---------|--------|--------|
| Analytics (Plausible/Fathom) | $9-19/Monat | GDPR-konform |
| Error Monitoring (Sentry) | $0-26/Monat | Debugging |
| Uptime Monitoring | $0-10/Monat | Verfügbarkeit |
| Email Service | $0-20/Monat | Newsletter |
| Forms (Netlify Forms) | $0 (Free Tier) | Lead Capture |
| CDN (Cloudflare) | $0-20/Monat | Performance |

---

## 7. Empfohlener Tech Stack für Free Tools

### Minimal Budget (~$0/Jahr)
- **Hosting**: GitHub Pages oder Cloudflare Pages
- **Domain**: Cloudflare Registrar ($7.85/Jahr)
- **SSG**: Astro oder Hugo
- **Analytics**: Plausible ($9/Monat) oder Umami
- **Forms**: Netlify Forms (free)

### Standard Budget (~$100-300/Jahr)
- **Hosting**: Netlify Pro ($9/Monat)
- **Domain**: .io ($25/Jahr)
- **SSG**: Astro
- **Analytics**: Plausible ($19/Monat)
- **Error Monitoring**: Sentry ($0 Tier)

### Professional Budget (~$500+/Jahr)
- **Hosting**: Vercel Pro ($20/Monat)
- **Domain**: .com + .io
- **SSG**: Next.js
- **Analytics**: Plausible + Amplitude
- **Support**: Error Monitoring + Uptime

---

## 8. Fazit

Für eine Free Tools Website sind die laufenden Kosten minimal bis null möglich:

| Szenario | Monatlich | Jährlich |
|----------|-----------|----------|
| **GitHub Pages + Cloudflare** | $0.65 | ~$8 |
| **Netlify Free + Cloudflare** | $0.65 | ~$8 |
| **Netlify Personal + Analytics** | $9.65 | ~$116 |
| **Vercel Pro + Analytics** | $20.65 | ~$248 |

**Key Insight**: 90% der Kosten sind Development Time. Mit Astro, GitHub Pages und Cloudflare kann man eine performante Free Tools Website für unter $10/Jahr betreiben.

Die Wartungskosten für Static Sites sind ca. 5x geringer als für Dynamic Sites, da es keine Server, Datenbanken oder komplexen Abhängigkeiten gibt.

---

*Letzte Aktualisierung: März 2026*
