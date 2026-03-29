# DSGVO-Compliance-Checkliste für deutsche Startups

## 1. Rechtsgrundlage der Datenverarbeitung

- [ ] Rechtsgrundlage für jede Datenverarbeitung identifiziert (Art. 6 DSGVO)
- [ ] Verarbeitung auf Grundlage von Einwilligung (Art. 6(1)(a))
- [ ] Vertragserfüllung (Art. 6(1)(b)) dokumentiert
- [ ] Gesetzliche Verpflichtung (Art. 6(1)(c)) identifiziert
- [ ] Berechtigtes Interesse (Art. 6(1)(f)) - Interessenabwägung durchgeführt
- [ ] Verarbeitung besonderer Kategorien (Art. 9) gesondert geprüft
- [ ] Keine verbotene Datenverarbeitung nach Art. 9(2)

## 2. Einwilligung

- [ ] Einwilligungen sind freiwillig, spezifisch, informiert und eindeutig
- [ ] Keine vorausgefüllten Checkboxen (Art. 7)
- [ ] Einwilligung muss aktiv durch Handlung erteilt werden
- [ ] Zwei-Klick-Lösung oder ähnlich bei E-Mail-Marketing
- [ ] Widerrufsmöglichkeit so einfach wie Erteilung (Art. 7(3))
- [ ] Nachweis der Einwilligung gespeichert (Zeitstempel, IP, Umfang)
- [ ] Einwilligungsbanner rechtskonform implementiert
- [ ] Separate Einwilligung für verschiedene Zwecke

## 3. Datenschutzerklärung (Privacy Policy)

- [ ] Verantwortlicher (Name, Adresse, Kontakt) angegeben
- [ ] Kontaktdaten des Datenschutzbeauftragten (falls vorhanden)
- [ ] Zwecke der Verarbeitung aufgeführt
- [ ] Rechtsgrundlage für jeden Zweck genannt
- [ ] Kategorien verarbeiteter Daten aufgelistet
- [ ] Empfänger oder Empfängerkategorien benannt
- [ ] Drittlandtransfers offengelegt (inkl. Garantien)
- [ ] Speicherdauern definiert
- [ ] Rechte der Betroffenen erklärt (Auskunft, Berichtigung, Löschung, Widerspruch, Datenübertragbarkeit)
- [ ] Beschwerderecht bei Aufsichtsbehörde
- [ ] Automatisierte Entscheidungsfindung/Profiling erläutert
- [ ] Aktuell und leicht verständlich (kein Juristendeutsch)
- [ ] Auf Deutsch verfügbar
- [ ] Von der Startseite aus leicht erreichbar

## 4. Cookie-Compliance

- [ ] Cookie-Consent-Tool implementiert
- [ ] Notwendige Cookies von Analyse/Werbung getrennt
- [ ] Cookies vor Einwilligung nicht gesetzt
- [ ] granularer Opt-in für verschiedene Cookie-Kategorien
- [ ] Widerruf der Einwilligung möglich
- [ ] Cookie-Richtlinie vorhanden
- [ ] Laufende Cookies inventarisiert
- [ ] Cookie-Scan durchgeführt und dokumentiert
- [ ] Opt-out-Mechanismus für Google Analytics
- [ ] Facebook Pixel nur mit Einwilligung (vor Gerichtsurteil beachten)

## 5. Auftragsverarbeitung (DPA)

- [ ] Verträge zur Auftragsverarbeitung (Art. 28 DSGVO) mit allen Auftragsverarbeitern
- [ ] Auftragsverarbeiter-Verzeichnis geführt
- [ ] Weisungsbindung vertraglich geregelt
- [ ] Vertraulichkeitsvereinbarungen vorhanden
- [ ] Unterauftragsverarbeiter genehmigt und dokumentiert
- [ ] Kontroll- und Prüfrechte vertraglich gesichert
- [ ] Datenschutzgarantien bei Drittlandtransfers (SCCs)

### Häufige Auftragsverarbeiter prüfen:
- [ ] Cloud-Hoster (AWS, Hetzner, etc.)
- [ ] E-Mail-Dienste (SendGrid, Mailgun, etc.)
- [ ] CRM-Systeme (HubSpot, Salesforce, etc.)
- [ ] Analytics (Google Analytics, Matomo, etc.)
- [ ] Zahlungsanbieter (Stripe, PayPal, etc.)
- [ ] Newsletter-Tools (Mailchimp, Brevo, etc.)
- [ ] Customer Support (Intercom, Zendesk, etc.)
- [ ]监控-Tools (Sentry, Datadog, etc.)

## 6. Technische und organisatorische Maßnahmen (TOMs)

- [ ] Verschlüsselung im Ruhezustand (at rest)
- [ ] Verschlüsselung bei Übertragung (in transit) - TLS 1.2+
- [ ] Starke Passwortrichtlinien implementiert
- [ ] Zwei-Faktor-Authentifizierung aktiviert
- [ ] Zugriffskontrollen implementiert (Need-to-know-Prinzip)
- [ ] Regelmäßige Backups durchgeführt
- [ ] Firewall-Konfiguration dokumentiert
- [ ] Software-Updates und Patches zeitnah eingespielt
- [ ] Security-Updates-Policy vorhanden
- [ ] Pseudonymisierung wo möglich
- [ ] Datenschutz durch Technik (Privacy by Design) umgesetzt
- [ ] Datenschutz-freundliche Voreinstellungen (Privacy by Default)
- [ ] VPN oder Zero-Trust-Netzwerkzugang
- [ ] Mobile Device Management (MDM) bei Mobilgeräten
- [ ] Bildschirmsperren konfiguriert
- [ ] Phishing-Schulungen durchgeführt

## 7. Datenschutzbeauftragter (DSB)

- [ ] Prüfung, ob DSB gesetzlich erforderlich (ab 20 Personen mit regelmäßiger Datenverarbeitung)
- [ ] Interne oder externe DSB-Bestellung
- [ ] Kontaktdaten veröffentlicht (Art. 37(7))
- [ ] DSB bei Aufsichtsbehörde gemeldet
- [ ] Unabhängigkeit des DSB sichergestellt

## 8. Datenschutz-Folgenabschätzung (DSFA)

- [ ] Prüfung, ob DSFA erforderlich (Art. 35)
- [ ] Bei risikoreicher Verarbeitung DSFA durchgeführt
- [ ] Konsultation der Aufsichtsbehörde bei hohem Risiko
- [ ] Dokumentation der DSFA

## 9. Verzeichnis der Verarbeitungstätigkeiten

- [ ] Verarbeitungsverzeichnis erstellt (Art. 30)
- [ ] Für jeden Verarbeitungszweck dokumentiert:
  - Name und Kontakt des Verantwortlichen
  - Zwecke der Verarbeitung
  - Kategorien betroffener Personen
  - Kategorien verarbeiteter Daten
  - Empfänger (inkl. Drittland)
  - Speicherdauer
  - TOMs Beschreibung
- [ ] Verzeichnis aktuell gehalten
- [ ] Auf Anfrage der Aufsichtsbehörde verfügbar

## 10. Meldung und Benachrichtigung bei Datenschutzverletzungen

- [ ] Prozess zur Erkennung von Datenschutzverletzungen
- [ ] Interner Eskalationsprozess definiert
- [ ] 72-Stunden-Frist zur Meldung an Aufsichtsbehörde dokumentiert
- [ ] Formular/Prozess zur Meldung an Behörde vorhanden
- [ ] Betroffenenbenachrichtigung bei hohem Risiko (Art. 34)
- [ ] Dokumentation aller Verletzungen (auch nicht gemeldener)
- [ ] Meldeweg zum Bundesland (LfDI, ULD, etc.) bekannt

## 11. Betroffenenrechte

- [ ] Auskunftsersuchen bearbeitbar (Art. 15) - Frist: 30 Tage
- [ ] Berichtigungsprozess vorhanden (Art. 16)
- [ ] Löschungsprozess ("Recht auf Vergessenwerden") (Art. 17)
- [ ] Einschränkungsprozess (Art. 18)
- [ ] Datenübertragbarkeitsprozess (Art. 20)
- [ ] Widerspruchsprozess (Art. 21)
- [ ] Antworten kostenlos (Ausnahme: übermäßige Anfragen)
- [ ] Identitätsprüfung bei Anfragen

## 12. Drittlandtransfer

- [ ] Prüfung, ob Daten außerhalb EU/EWR übertragen werden
- [ ] Angemessenheitsbeschluss des Landes vorhanden
- [ ] Standardvertragsklauseln (SCCs) implementiert
- [ ] Binding Corporate Rules bei Konzernintern
- [ ] Transfer Impact Assessment durchgeführt
- [ ] Bei US-Übertragungen: Data Privacy Framework Nutzung
- [ ] Dokumentation aller Transfers

## 13. Kinder

- [ ] Altersprüfung bei Angeboten für unter 16-Jährige
- [ ] Einwilligung der Erziehungsberechtigten bei Kindern unter 16 (in DE)
- [ ] Keine verhaltensbasierte Werbung bei Minderjährigen

## 14. E-Mail-Marketing

- [ ] Double-Opt-in Verfahren
- [ ] Abmeldelink in jeder E-Mail
- [ ] Abmeldeprozess reibungslos
- [ ] Empfängerliste aktuell bereinigt
- [ ] Protokollierung der Einwilligungen

## 15. Dokumentation und Rechenschaftspflicht

- [ ] Alle Maßnahmen dokumentiert (Art. 5(2))
- [ ] Datenschutzrichtlinie schriftlich fixiert
- [ ] Mitarbeiterschulungen durchgeführt
- [ ] Privacy-Awareness-Training
- [ ] Sanktionen bei Verstößen definiert
- [ ] Regelmäßige Audits geplant
- [ ] Compliance-Team oder -Person zugewiesen

## 16. Betroffene Personen

- [ ] Informationen bei Erhebung bereitgestellt
- [ ] Transparenz über Datenverarbeitung
- [ ] Proaktive Kommunikation bei Änderungen
- [ ] Kontaktmöglichkeit für Datenschutzanfragen

## 17. Arbeitsrechtliche Compliance

- [ ] Betriebsvereinbarung bei Mitarbeiterdaten
- [ ] Bewerberdatenschutz geregelt
- [ ] Zeiterfassung datenschutzkonform
- [ ] Videoüberwachung rechtlich geprüft
- [ ] Bring Your Own Device (BYOD) Policy

## 18. Websites und Apps

- [ ] SSL-Zertifikat aktiv
- [ ] Kontaktformulare DSGVO-konform
- [ ] Opt-in für Newsletter
- [ ] Social-Media-Plugins mit Consent
- [ ] Google Fonts lokal oder mit Consent
- [ ] Embeds (YouTube, etc.) mit Consent
- [ ] Formular-Builder DSGVO-konform
- [ ] Buchungssystem/ Terminplaner rechtskonform
- [ ] Nutzung von reCAPTCHA geprüft

## 19. Wichtige Fristen

| Anforderung | Frist |
|-------------|-------|
| Auskunft an Betroffene | 30 Tage |
| Meldung an Aufsichtsbehörde | 72 Stunden |
| Betroffenenbenachrichtigung | Unverzüglich (bei hohem Risiko) |
| Speicherdauer | So kurz wie möglich, dokumentiert |
| DSB-Bestellung | Vor Beginn der Verarbeitung |

## 20. Checkliste interner Review

- [ ] Jährliche Überprüfung der DSGVO-Compliance
- [ ] Aktualisierung des Verarbeitungsverzeichnisses
- [ ] Überprüfung der Einwilligungen
- [ ] Aktualisierung der Privacy Policy
- [ ] Technische Sicherheitsüberprüfung
- [ ] Schulung neuer Mitarbeiter
- [ ] Auftragsverarbeiter-Review
- [ ] Dokumentation der Änderungen

## Ressourcen

- **LfDI Baden-Württemberg**: https://www.baden-wuerttemberg.datenschutz.de
- **BfDI (Bundesbeauftragter)**: https://www.bfdi.bund.de
- **DSK (Datenschutzkonferenz)**: https://www.datenschutzkonferenz-online.de
- **EDSA (E European Data Protection Board)**: https://edpb.europa.eu

## Checkliste abschließen

- [ ] Alle Punkte umgesetzt
- [ ] Rechtsberatung eingeholt (empfohlen)
- [ ] Regelmäßige Überprüfung geplant
- [ ] Notfallplan für Datenschutzverletzungen

---

*Hinweis: Diese Checkliste ist keine Rechtsberatung und erhebt keinen Anspruch auf Vollständigkeit. Konsultieren Sie einen Rechtsanwalt oder Datenschutzbeauftragten für Ihre spezifische Situation.*
