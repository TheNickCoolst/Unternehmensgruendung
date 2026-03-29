# IT-Sicherheit für Bootstrapped Startups

Bootstrapped Startups arbeiten mit begrenzten Budgets, aber das bedeutet nicht, dass Sicherheit vernachlässigt werden muss. Viele effektive Sicherheitsmaßnahmen sind kostenlos oder sehr kostengünstig umsetzbar.

---

## 1. SSL/TLS-Verschlüsselung

### Warum?
Verschlüsselt die Datenübertragung zwischen Website und Nutzern. Google bestraft nicht-verschlüsselte Seiten in den Suchergebnissen.

### Kostenlose Optionen
- **Let's Encrypt**: Kostenlose SSL-Zertifikate, automatisch erneuerbar
- **Cloudflare**: Gratis-Tier mit SSL-Schutz und DDoS-Abwehr
- **Netlify/Vercel**: Inkludieren SSL bei Deployment

### Empfohlenes Vorgehen
```
1. Cloudflare kostenlos einrichten (DNS-Proxing)
2. Let's Encrypt Zertifikat für eigene Server
3. Automatische Weiterleitung HTTP → HTTPS
4. HSTS-Header aktivieren
```

### Checkliste
- [ ] SSL-Zertifikat aktiv
- [ ] HTTPS erzwungen
- [ ] Mixed Content vermeiden
- [ ] Zertifikat-Ablauf überwachen

---

## 2. Zwei-Faktor-Authentifizierung (2FA)

### Warum?
Kann bis zu 99,9% der Account-Übernahmen verhindern, selbst wenn Passwörter kompromittiert werden.

### Kostenlose 2FA-Tools
- **Authenticator Apps**: Google Authenticator, Authy, Bitwarden Authenticator
- **Hardware Keys**: YubiKey (einmalig ~20-50€), Tartarus
- **Backup Codes**: Immer generieren und sicher speichern

### Was für 2FA nutzen?
| Methode | Sicherheit | Kosten |
|---------|------------|--------|
| TOTP (Authenticator) | Hoch | Kostenlos |
| Hardware Key (YubiKey) | Sehr Hoch | ~20-50€ |
| SMS 2FA | Mittel | Kostenlos |
| Backup Codes | Backup | Kostenlos |

### Kritische Konten für 2FA
- Cloud-Provider (AWS, GCP, Azure)
- GitHub/GitLab/Bitbucket
- Domain-Registrare
- E-Mail-Accounts
- Passwort-Manager
- Bankkonten

---

## 3. Passwort-Manager

### Warum?
Erster Schutz gegen Credential-Stuffing und schwache Passwörter. Ermöglicht einzigartige, komplexe Passwörter für jeden Dienst.

### Kostenlose Optionen
- **Bitwarden**: Open Source, Gratis-Tier für unlimited Passwörter/Geräte
- **LessPass**: Open Source, deterministisch (keine Sync nötig)
- **Browser-integrated**: Firefox/Chrome built-in (weniger sicher als dedizierte Manager)

### Bezahlte Optionen (lohnen sich)
- **1Password**: ~3€/Monat, exzellente UX, Family-Sharing
- **Dashlane**: ~5€/Monat, inkl. VPN
- **Bitwarden Premium**: ~10€/Jahr

### Passwort-Policy durchsetzen
```
Mindestanforderungen:
- Länge: mindestens 16 Zeichen
- Keine Wiederholung alter Passwörter
- Keine gemeinsamen Firmenpasswörter
- Master-Passwort: Memorable but strong (z.B. 4-Wort-Passphrase)
```

### Praxis-Tipps
1. Passwort-Manager für ALLE Team-Mitglieder Pflicht
2. Company Vault für geteilte Credentials anlegen
3. Master-Passwort niemals aufschreiben/teile
4. Regelmäßig Passwort-Audit durchführen

---

## 4. Backup-Strategien

### Die 3-2-1 Regel
- **3** Kopien der Daten
- **2** verschiedene Medientypen (z.B. Cloud + lokal)
- **1** Kopie off-site (geo-redundant)

### Kostenlose/low-cost Backup-Lösungen

#### Für Code
- Git Remote Repository (GitHub/GitLab) - bereits vorhanden
- Off-site Mirror auf zweiter Platform

#### Für Datenbanken
- **Bacula**: Open Source, enterprise-grade
- **restic + S3**: ~5€/Monat für 100GB Backblaze B2
- **Duplicati**: Kostenlos, encryptet, zu Cloud-Diensten

#### Für ganze Systeme
- **Timeshift** (Linux): Snapshots lokal
- **Veeam Free**: VM-Backup
- **Duplicati**: Datei-Backup zu Cloud

### Was muss gesichert werden?
```
Prio 1 (Kritisch):
- Code Repositorys
- Kundendatenbanken
- Finanzdaten

Prio 2 (Wichtig):
- Konfigurationsdateien
- E-Mail-Daten
- Dokumentation

Prio 3 (Nice-to-have):
- Entwicklungsumgebungen
- Testdaten
- Media-Dateien
```

### Backup-Tests
- **Regelmäßigkeit**: Automatisieren, nicht manuell
- **Verifizierung**: Restore-Prozess regelmäßig testen
- **Dokumentation**: RTO (Recovery Time Objective) und RPO (Recovery Point Objective) festlegen

---

## 5. Monitoring & Logging

### Kostenlose Monitoring-Tools

#### Infrastruktur-Monitoring
- **UptimeRobot** (Free-Tier): Heartbeat-Monitoring, Benachrichtigungen
- **Grafana + Prometheus**: Open Source Dashboard und Metriken
- **CloudWatch/GCP Monitoring**: Inkludiert bei Cloud-Diensten
- **Better Uptime**: 1 Monitor gratis

#### Log-Management
- **ELK Stack** (Elasticsearch, Logstash, Kibana): Open Source
- **Graylog**: Open Source Log-Management
- **Logflare**: Gratis bis 5GB/Monat
- **CloudWatch Logs**: Bei AWS inkludiert

#### Error Tracking
- **Sentry**: Open Source, Gratis-Tier für kleine Projekte
- **GlitchTip**: Open Source Alternative zu Sentry
- **Raygun**: 100 Errors/Monat gratis

### Security-Monitoring

#### Vulnerability Scanning
- **OWASP ZAP**: Kostenloser Web-Scanner
- **Nuclei**: Open Source Vulnerability Scanner
- **Snyk**: Gratis für Open Source Projekte
- **Qualys Free Scan**: SSL/Legacy-Protocol-Check

#### Log-Analyse
```
Was sollte überwacht werden:
- Fehlgeschlagene Login-Versuche
- Ungewöhnliche API-Aufrufe
- Neue Admin-Accounts
- Änderungen an kritischen Config-Dateien
- Traffic-Anomalien
```

### Alerting
- **PagerDuty**: 1 Service kostenlos
- **Opsgenie**: 5 Benutzer gratis
- **Slack Notifications**: Kostenlos, in Kanäle integrierbar
- **n8n + Mattermost**: Open Source Alerting-Kette

---

## 6. Low-Cost Security Tools (Übersicht)

###身份与访问管理 (IAM)
| Tool | Kosten | Funktion |
|------|--------|----------|
| Google Workspace | ab 6€/User/Monat | SSO, 2FA, Admin |
| Okta Starter | Gratis | SSO für bis zu 5 Apps |
| Zoho IAM | Gratis | Identity Management |
| Auth0 | 25k Grants/Monat gratis | Authentifizierung API |

### VPN & Netzwerk
| Tool | Kosten | Funktion |
|------|--------|----------|
| Tailscale | Gratis für 100 Geräte | WireGuard-VPN |
| Cloudflare Tunnel | Kostenlos | Bisher kein Remote-Zugang |
| WireGuard | Open Source | Self-hosted VPN |
| ProtonVPN | Kostenlos-Tier | Schweiz-basierend |

### Endpoint Security
| Tool | Kosten | Funktion |
|------|--------|----------|
| CrowdStrike | - | - |
| SentinelOne | - | - |
| Bitdefender | ab 2€/Monat | Antivirus |
| ClamAV | Open Source | Open Source Antivirus |
| Malwarebytes | Kostenlos-Tier | Malware-Scanner |

### Secrets Management
| Tool | Kosten | Funktion |
|------|--------|----------|
| HashiCorp Vault | Open Source | Secrets Management |
| AWS Secrets Manager | Nur Nutzung | AWS-nativ |
| Doppler | Gratis-Tier | Team Secrets |
| GitGuardian | 90 Days History | Git-Scanning |

### Security Awareness Training
| Tool | Kosten | Funktion |
|------|--------|----------|
| Kaspersky Endpoint | - | - |
| PhishTitan | - | - |
| KnowBe4 | 30 Tage Trial | Security Training |
| Gophish | Open Source | Phishing-Simulation |

---

## 7. Quick Wins mit minimalem Aufwand

### Sofort umsetzbar (heute)
```
[ ] Let's Encrypt für Website aktivieren
[ ] 2FA auf wichtigsten Accounts aktivieren
[ ] Bitwarden für Team einführen
[ ] Backup-Strategie dokumentieren
[ ] Wöchentliche Security-Briefings einführen
```

### Diese Woche
```
[ ] Passwort-Richtlinie erstellen
[ ] Backup-Automatisierung einrichten
[ ] Uptime-Monitoring konfigurieren
[ ] Error-Tracking integrieren
[ ] Zugriff auf sensible Systeme dokumentieren
```

### Dieser Monat
```
[ ] Security-Audit durchführen
[ ] Incident-Response-Plan erstellen
[ ] Alle Team-Mitglieder in Security trainieren
[ ] Firewall-Regeln überprüfen
[ ] Software-Updates automatisieren
```

---

## 8. Kostenlose Security-Ressourcen

### Lern-Plattformen
- **OWASP Top 10**: owasp.org/Top10
- **PortSwigger Web Academy**: Kostenlos
- **SANS Cyber Aces**: Kostenlose Kurse
- **LetsDefend**: Kostenloses SOC-Training

### Tools & Scanner
- **Qualys SSL Labs**: ssllabs.com/ssltest
- **Mozilla SSL Config Generator**: ssl-config.mozilla.org
- **Hardenize**: security Headers check
- **ImmuniWeb**: Kostenlose Website-Scans

### Communities
- **r/netsec**: Reddit Security Community
- **Hacker News**: Aktuelle Security-News
- **OWASP Chapter**: Lokale Meetups
- **CCC**: Chaos Computer Club

---

## 9. Security Stack für Startup-Teams

### Minimal Stack (< 100€/Jahr)
```
1. Bitwarden (Team): ~40€/Jahr
2. Cloudflare Pro: ~15€/Monat
3. GitHub Advanced Security: Gratis für Open Source
4. Sentry (Free-Tier): Kostenlos
5. UptimeRobot (Free-Tier): Kostenlos
```

### Standard Stack (~500€/Jahr)
```
1. 1Password Teams: ~60€/Jahr
2. Cloudflare Pro: ~180€/Jahr
3. Sentry (Pay-as-you-go): ~100€/Jahr
4. Grafana Cloud: ~75€/Jahr
5. Better Uptime: ~50€/Jahr
6. Hardware Keys (2x YubiKey): ~60€
```

### Budget-Planung
```
Monatliches Security-Budget:
- Bootstrapped Phase: 0-50€/Monat (Tools mit Free-Tiers)
- Early Traction: 50-200€/Monat
- Product-Market-Fit: 200-500€/Monat
- Scaling: 500€+/Monat
```

---

## 10. Incident Response Plan

### Bei Sicherheitsvorfall
```
Phase 1: Eindämmung (0-30 Minuten)
- Betroffene Systeme isolieren
- Nicht betroffene Systeme schützen
- Sofortige Benachrichtigung Team

Phase 2: Analyse (30 Minuten - 2 Stunden)
- Art des Vorfalls identifizieren
- Ausmaß des Schadens feststellen
- betroffene Daten klassifizieren

Phase 3: Behebung (2-24 Stunden)
- Schadsoftware entfernen
- Passwörter ändern
- Patches anwenden

Phase 4: Nachbereitung (24 Stunden - 1 Woche)
- Post-Mortem erstellen
- Lessons Learned dokumentieren
- Präventivmaßnahmen implementieren
```

### Kontakte für Ernstfall
```
- BSI (Bundesamt für Sicherheit): bsi.bund.de
- Datenschutzbeauftragter (falls vorhanden)
- Anwalt für IT-Recht
- Versicherung (falls vorhanden)
```

---

## Zusammenfassung: Security-Grundlagen für jeden Startup

1. **SSL ist Pflicht** - Let's Encrypt + Cloudflare
2. **2FA überall** - Authy oder YubiKey
3. **Passwort-Manager** - Bitwarden oder 1Password
4. **Backups automatisieren** - 3-2-1 Regel
5. **Monitoring einrichten** - Uptime + Error Tracking
6. **Updates automatisieren** - Nie wieder veraltete Software
7. **Least Privilege** - Nur notwendige Zugriffe gewähren
8. **Dokumentieren** - Sicherheitsrichtlinien schriftlich festhalten

> **Wichtig**: Security ist kein Produkt, sondern ein Prozess. Beginne klein, automatisiere, und verbessere kontinuierlich.

---

*Letzte Aktualisierung: 2026*
