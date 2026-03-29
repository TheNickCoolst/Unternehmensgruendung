# Build vs Buy Analyse: Free Tools Website

## Übersicht der Optionen

| Kriterium | Eigenentwicklung | Embed/Iframe | API Calls | Freemium Model |
|-----------|------------------|--------------|-----------|----------------|
| **Einmalige Kosten** | 15.000 - 80.000 € | 0 - 5.000 € | 0 - 2.000 € | 0 - 10.000 € |
| **Laufende Kosten/Monat** | 50 - 500 € | 0 - 200 € | 50 - 2.000 € | 100 - 500 € |
| **Time-to-Market** | 3-6 Monate | 1-4 Wochen | 1-2 Wochen | 2-4 Wochen |
| **Kontrollgrad** | Vollständig | Gering | Mittel | Gering |
| **Skalierbarkeit** | Hoch | Begrenzt | Hoch | Mittel |

---

## 1. Eigenentwicklung (Build)

### Kostenaufstellung

| Kategorie | Low-Cost | Mid-Range | Enterprise |
|-----------|----------|-----------|------------|
| **Entwicklung** | 10.000 € | 35.000 € | 60.000 € |
| **Design/UX** | 2.000 € | 8.000 € | 15.000 € |
| **Infrastructure** | 1.000 € | 5.000 € | 10.000 € |
| **Wartung (Jahr)** | 3.000 € | 12.000 € | 25.000 € |
| **Hosting (Jahr)** | 600 € | 3.600 € | 12.000 € |
| **Support (Jahr)** | 2.000 € | 8.000 € | 20.000 € |
| **Gesamt Jahr 1** | 18.600 € | 71.600 € | 142.000 € |

### Vorteile
- Vollständige Kontrolle über Funktionalität und Design
- Keine Abhängigkeit von Drittanbietern
- Differenzierung durch unique Features
- Langfristig geringere variable Kosten
- Datenhoheit und Datenschutz einfach umsetzbar

### Nachteile
- Hohe Anfangsinvestition
- Lange Entwicklungszeit
- Erfordert technisches Team oder Know-how
- Wartungsaufwand liegt beim eigenen Team
- Risiko bei technischen Problemen

### Wann sinnvoll?
- Bei hoher Differenzierungsnotwendigkeit
- Bei langfristiger Marktpräsenz-Strategie
- Wenn Kernkompetenz im Tool-Bereich liegt
- Bei erwartetem hohem Transaktionsvolumen

---

## 2. Embed/Iframe

### Kostenaufstellung

| Kategorie | Low-Cost | Mid-Range | Premium |
|-----------|----------|-----------|---------|
| **Integration** | 0 € | 2.000 € | 5.000 € |
| **Design-Anpassung** | 0 € | 1.000 € | 3.000 € |
| **Monatliche Gebühren** | 0 - 50 € | 50 - 150 € | 150 - 500 € |
| **Wartung (Jahr)** | 0 € | 1.200 € | 3.600 € |
| **Gesamt Jahr 1** | 0 - 600 € | 4.400 - 8.000 € | 11.600 - 20.600 € |

### Anbieter-Beispiele
- **Calcxml** (Finanzrechner)
- ** calculators.io**
- **Embedery** (verschiedene Widgets)
- **CodePen/JSFiddle** (für Developer-Tools)

### Vorteile
- Schnellste Implementierung
- Minimale technische Anforderungen
- Keine Server-Infrastruktur nötig
- Anbieter kümmert sich um Updates

### Nachteile
- Begrenzte Anpassungsmöglichkeiten
- Branding oft nicht entfernbar
- Abhängigkeit von Drittanbieter
- Performance-Probleme möglich
- SEO-Nachteile (iframe-Inhalte nicht indexiert)
- Support-Qualität variabel

### Wann sinnvoll?
- Für MVP/Proof-of-Concept
- Bei begrenztem Budget
- Für nicht-kritische Zusatztools
- Schnelle Time-to-Market erforderlich

---

## 3. API Calls (Third-Party APIs)

### Kostenaufstellung

| Kategorie | Low-Volume | Mid-Volume | High-Volume |
|-----------|------------|------------|-------------|
| **Integration** | 500 € | 2.000 € | 5.000 € |
| **API-Nutzung (Monat)** | 0 - 50 € | 50 - 500 € | 500 - 2.000 € |
| **Backend-Entwicklung** | 1.000 € | 3.000 € | 8.000 € |
| **Wartung (Jahr)** | 1.000 € | 4.000 € | 12.000 € |
| **Gesamt Jahr 1** | 2.500 - 2.600 € | 9.000 - 14.000 € | 25.000 - 39.000 € |

### Populäre kostenlose/gratis-Tier APIs
- **OpenAI API** (mit kostenlosem Tier: $5 Credits)
- **Mapbox** (50.000 Requests/Monat gratis)
- **Stripe** (keine Einrichtungsgebühren)
- **SendGrid** (100 Emails/Tag gratis)
- **Twilio** (kleines Kontingent gratis)
- **RapidAPI** (verschiedene kostenlose Tiers)

### Vorteile
- Zugriff auf professionelle, ausgereifte Dienste
- Skaliert automatisch mit Anbieter
- Keine eigene Algorithmus-Entwicklung nötig
- Kurze Integrationszeit
- Professioneller Support bei Premium-Anbietern

### Nachteile
- Laufende Kosten bei steigender Nutzung
- Rate-Limits können einschränkend sein
- Anbieter-Abhängigkeit (vendor lock-in)
- Latenzzeiten abhängig von externem Service
- Datenschutzbedenken bei sensiblen Daten
- API-Änderungen können Breaks verursachen

### Wann sinnvoll?
- Für spezialisierte Funktionen (Payments, Maps, AI)
- Bei schnellem MVP-Build
- Wenn Kernkompetenz woanders liegt
- Für Funktionen mit variablem Volumen

---

## 4. Freemium Model (Eigenes Tool + Freemium)

### Kostenaufstellung

| Kategorie | Low-Cost | Mid-Range |
|-----------|----------|-----------|
| **Entwicklung MVP** | 8.000 € | 25.000 € |
| **Design/Branding** | 1.500 € | 5.000 € |
| **Hosting (Jahr)** | 600 € | 3.600 € |
| **Marketing (Jahr)** | 3.000 € | 12.000 € |
| **Support (Jahr)** | 2.000 € | 8.000 € |
| **Gesamt Jahr 1** | 15.100 € | 53.600 € |

### Umsatzmodell
| Stufe | Preis | Features |
|-------|-------|----------|
| Free | 0 € | Basis-Funktionen, Limits |
| Pro | 9-29 €/Monat | Mehr Nutzung, keine Limits |
| Team | 49-149 €/Monat | Team-Features, Admin |
| Enterprise | Custom | SLA, Custom-Integration |

### Vorteile
- Eigene Nutzerbasis und Daten
- Wiederkehrende Einnahmen (MRR)
- Volle Kontrolle über User Experience
- Langfristig skalierbares Geschäftsmodell
- Community-Aufbau möglich

### Nachteile
- Höhere Komplexität (Billing, Auth, etc.)
- Support-Aufwand steigt mit Nutzern
- Marketingkosten für Nutzerakquise
- Conversion-Rate von Free zu Paid oft niedrig (2-5%)
- Serverkosten steigen mit Nutzern

### Wann sinnvoll?
- Bei langfristiger SaaS-Strategie
- Für Tools mit natürlicher Paywall-Motivation
- Bei fokus auf wiederkehrende Einnahmen
- Wenn Community/Ökosystem aufgebaut werden soll

---

## Kostenvergleich über 3 Jahre

| Ansatz | Jahr 1 | Jahr 2 | Jahr 3 | Gesamt 3 Jahre |
|--------|--------|--------|--------|----------------|
| **Eigenentwicklung** | 18.600 € | 8.000 € | 10.000 € | 36.600 € |
| **Embed/Iframe** | 600 € | 2.400 € | 3.000 € | 6.000 € |
| **API Calls** | 3.000 € | 8.000 € | 15.000 € | 26.000 € |
| **Freemium (eigen)** | 15.100 € | 20.000 € | 30.000 € | 65.100 € |

**Annahme: Steigende Nutzung führt zu steigenden Kosten**

---

## Entscheidungsmatrix

### Trage deine Gewichtung ein (1-10):

| Kriterium | Gewicht | Eigenentwicklung | Embed/Iframe | API Calls | Freemium |
|-----------|---------|------------------|--------------|-----------|----------|
| Geschwindigkeit | __ | ○ | ● | ● | ● |
| Kosten initial | __ | ○ | ● | ● | ○ |
| Kosten langfristig | __ | ● | ○ | ○ | ● |
| Kontrolle | __ | ● | ○ | ○ | ● |
| Skalierbarkeit | __ | ● | ○ | ● | ● |
| Wartung | __ | ○ | ● | ● | ○ |
| Differenzierung | __ | ● | ○ | ○ | ● |
| **Gesamt** | | | | | |

● = gut geeignet (3) | ○ = weniger geeignet (1)

---

## Empfehlungen nach Szenario

### Szenario A: Solo-Founder, Budget < 5.000 €, schneller Launch
**Empfehlung: API Calls + Embeds kombinieren**
- Nutze kostenlose API-Tiers für Kernfunktionen
- Ergänze durch Embeds für sekundäre Tools
- Backend: Low-Code/No-Code (Bubble, Webflow)
- Zeit bis Launch: 2-4 Wochen

### Szenario B: Kleines Team (2-3), Budget 10.000-20.000 €, Qualität wichtig
**Empfehlung: Hybrid (Eigenentwicklung + strategische APIs)**
- Eigene Entwicklung für Haupt-Use-Case
- APIs für komplexe Nebenfunktionen
- Zeit bis Launch: 2-3 Monate

### Szenario C: Startup mit Investition, langfristige Vision
**Empfehlung: Freemium Model mit Eigenentwicklung**
- Volle Kontrolle für langfristige Skalierung
- Von Beginn an auf SaaS-Modell auslegen
- Monetarisierung von Tag 1 einplanen
- Zeit bis Launch: 3-4 Monate

### Szenario D: Content-Site mit Tools als Add-on
**Empfehlung: Embeds/Iframes**
- Primärer Fokus auf Content
- Tools als Ergänzung ohne großen Aufwand
- Schnellste Lösung
- Zeit bis Launch: 1-2 Wochen

---

## Risiko-Analyse

| Risiko | Eigenentwicklung | Embed/Iframe | API Calls | Freemium |
|--------|------------------|--------------|-----------|----------|
| Anbieter geht pleite | ●●●●● | ●●●●● | ●●● | ●●● |
| Kosten explodieren | ●●● | ●●● | ●●●●● | ●●●● |
| Technische Schulden | ●●● | ●●●●● | ●● | ●● |
| Sicherheitsvorfall | ●●● | ●●● | ●●● | ●●● |
| Skalierungsprobleme | ● | ●●●●● | ●● | ●●● |
| Rechtliche Probleme | ●● | ●●● | ●●● | ●●● |

● = geringes Risiko | ●●●●● = hohes Risiko

---

## Checkliste für die Entscheidung

- [ ] Was ist dein Hauptziel mit den Tools?
- [ ] Wie hoch ist dein verfügbares Budget?
- [ ] Wie schnell musst du live gehen?
- [ ] Verfügst du über technische Ressourcen?
- [ ] Wie wichtig ist die Nutzerbindung?
- [ ] Planst du langfristig eigene Einnahmen?
- [ ] Wie viel Traffic erwartest du?
- [ ] Welche Daten verarbeitest du (sensibel)?

---

## Fazit

Für die meisten Free-Tools-Websites empfehle ich einen **hybriden Ansatz**:

1. **Phase 1 (Launch):** Embeds + kostenlose APIs für schnellen Start
2. **Phase 2 (Growth):** Ersetze kritische Embeds durch eigene Entwicklung
3. **Phase 3 (Scale):** Monetarisierung durch Freemium-Modell

Dies minimiert initiale Kosten und Risiken bei gleichzeitiger Bewahrung langfristiger Optionen.
