# Free Tools Website MVP Plan

## Overview
A curated collection of free browser-based tools for developers and creators, built with Next.js 14, Tailwind CSS, and deployed on Vercel.

---

## Tech Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| Framework | Next.js 14 (App Router) | SSR, API routes, optimal performance |
| Styling | Tailwind CSS + shadcn/ui | Rapid development, consistent design |
| Deployment | Vercel | Native Next.js support, edge network |
| Icons | Lucide React | Lightweight, consistent |
| Fonts | next/font (Inter) | Zero layout shift |

**Monthly Cost:** $0 (Hobby tier sufficient for MVP)

---

## MVP Tools Selection (15 Tools)

### Text & Writing (4)
1. **JSON Prettifier** - Format/minify JSON
2. **Regex Tester** - Test regex patterns in real-time
3. **Slug Generator** - URL-friendly string converter
4. **Lorem Ipsum Generator** - Placeholder text generator

### Dev Tools (5)
5. **Base64 Encoder/Decoder** - Encode/decode Base64 strings
6. **URL Encoder/Decoder** - Encode/decode URL components
7. **Hash Generator** - MD5, SHA-1, SHA-256, SHA-512
8. **UUID Generator** - Generate UUIDs v4
9. **Color Converter** - HEX ↔ RGB ↔ HSL

### Data & Numbers (3)
10. **Cron Expression Generator** - Visual cron scheduler builder
11. **Unit Converter** - Common unit conversions
12. **Epoch Converter** - Unix timestamp ↔ human-readable dates

### Utilities (3)
13. **QR Code Generator** - Generate QR codes
14. **Password Generator** - Secure random passwords
15. **JWT Decoder** - Decode and verify JWT tokens

---

## Development Timeline (with AI Agents)

| Phase | Task | Time | Agent |
|-------|------|------|-------|
| 1 | Project setup, shadcn/ui, Tailwind config | 15 min | Agent A |
| 2 | Landing page + navigation layout | 20 min | Agent B |
| 3 | Tool components (5 tools) | 30 min | Agent A |
| 4 | Tool components (5 tools) | 30 min | Agent B |
| 5 | Tool components (5 tools) | 30 min | Agent A |
| 6 | SEO, metadata, favicon | 15 min | Agent B |
| 7 | Vercel deployment + testing | 20 min | Agent A |

**Total Development Time:** ~2.5-3 hours (parallel agents)

---

## File Structure

```
/app
  /page.tsx              # Landing page
  /tools/[slug]/page.tsx # Dynamic tool pages
  /layout.tsx            # Root layout with nav
/components
  /ui/                   # shadcn components
  /tool-card.tsx         # Tool preview card
  /tools/                # Individual tool components
/lib
  /tools.ts              # Tool definitions metadata
```

---

## Launch Strategy

### Week 1: Development
- Day 1: Setup + landing page + first 5 tools
- Day 2-3: Remaining 10 tools
- Day 4: Polish, SEO, testing
- Day 5: Vercel deployment

### Week 2: Launch Channels
1. **Product Hunt** - Submit on Monday (highest traffic)
2. **Hacker News** - "Show HN" post (driveby traffic)
3. **Reddit** - r/webdev, r/webtools, r/selfhosted
4. **Twitter/X** - Share tool demos, engage with responses

### Week 3-4: Iteration
- Add tools based on feedback
- Monitor Vercel analytics (free tier)
- Collect email signups for newsletter
- Implement top-requested features

---

## Monetization Options (Post-MVP)

1. **Affiliate links** - Tool-specific product recommendations
2. **Sponsored tools** - Brand-sponsored specialized tools
3. **Premium features** - Advanced options (e.g., bigger QR codes)
4. **Tool requests** - Paid custom tool development

---

## Success Metrics (Month 1)

| Metric | Target |
|--------|--------|
| Unique visitors | 500-1,000 |
| Tools used | 2,000+ |
| Bounce rate | <60% |
| Top tool | (measure which) |
