# Dokumentationssystem für Startups

Gute Dokumentation ist kein Luxus – sie ist Überlebensstrategie. Startups, die frühzeitig dokumentieren, skalieren schneller, machen weniger Fehler und schaffen Wissen, das unabhängig von einzelnen Personen existiert.

---

## 1. Produktdokumentations-Struktur

### Die vier Dokumentationsebenen

| Ebene | Zielgruppe | Inhalt | Format |
|-------|-----------|--------|--------|
| **Interne Wissensbasis** | Team | Architekturentscheidungen, Prozesse, Kontexte | Markdown, Wiki |
| **Produktdokumentation** | Nutzer | Features, Anleitungen, Tutorials | Docs Site |
| **API-Referenz** | Entwickler | Endpunkte, Parameter, Beispiele | OpenAPI/Swagger |
| **Runbooks** | Operations | Fehlerbehebung, Deployment, Monitoring | Checklisten |

### Empfohlene Ordnerstruktur

```
docs/
├── 📁 getting-started/        # Quickstart-Guides
│   ├── quickstart.md
│   ├── installation.md
│   └── first-steps.md
├── 📁 guides/                 # Anleitungen für Nutzer
│   ├── how-to-*.md
│   └── tutorials/
├── 📁 concepts/              # Erklärungen & Konzepte
│   ├── architecture.md
│   ├── data-model.md
│   └── security.md
├── 📁 api/                    # API-Dokumentation
│   ├── openapi.yaml
│   └── examples/
├── 📁 runbooks/               # Operations-Dokumentation
│   ├── incident-response.md
│   ├── deployment.md
│   └── debugging.md
└── 📁 internal/               # Interne Wissensbasis
    ├── decisions/             # Architecture Decision Records
    ├── processes/
    └── onboarding.md
```

### Minimal Viable Documentation (MVD)

Für Startups mit wenig Zeit – diese drei Dokumente sind Pflicht:

1. **README.md** – Was ist das Produkt, wie startet man es
2. **API-Übersicht** – Welche Endpunkte gibt es, Authentifizierung
3. **Runbook für kritische Pfade** – Was tun wenn X passiert

---

## 2. API-Dokumentation mit OpenAPI/Swagger

### OpenAPI 3.0 Grundstruktur

```yaml
openapi: 3.0.3
info:
  title: Mein Startup API
  version: 1.0.0
  description: |
    Die zentrale API für [Produktname].
    Alle Endpunkte erfordern Bearer-Authentifizierung.
  contact:
    name: API Support
    email: api@startup.de

servers:
  - url: https://api.startup.de/v1
    description: Produktivserver
  - url: https://staging.startup.de/v1
    description: Staging

paths:
  /users:
    get:
      summary: Alle Benutzer auflisten
      description: |
        Gibt eine paginierte Liste aller Benutzer zurück.
        Supports filtering by role and status.
      operationId: listUsers
      tags:
        - Users
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
            minimum: 1
          description: Seitennummer
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
            maximum: 100
          description: Ergebnisse pro Seite
        - name: role
          in: query
          schema:
            type: string
            enum: [admin, user, guest]
          description: Filter nach Rolle
      responses:
        '200':
          description: Erfolgreiche Antwort
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/UserList'
              example:
                data:
                  - id: "usr_abc123"
                    email: "user@example.com"
                    role: "admin"
                    createdAt: "2024-01-15T10:30:00Z"
                pagination:
                  page: 1
                  limit: 20
                  total: 156
        '401':
          $ref: '#/components/responses/Unauthorized'
        '500':
          $ref: '#/components/responses/InternalError'

    post:
      summary: Neuen Benutzer erstellen
      operationId: createUser
      tags:
        - Users
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateUserRequest'
            example:
              email: "newuser@example.com"
              role: "user"
              name: "Max Mustermann"
      responses:
        '201':
          description: Benutzer erfolgreich erstellt
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '400':
          $ref: '#/components/responses/BadRequest'
        '409':
          description: E-Mail bereits vorhanden
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'

  /users/{id}:
    get:
      summary: Einzelnen Benutzer abrufen
      operationId: getUser
      tags:
        - Users
      parameters:
        - $ref: '#/components/parameters/UserId'
      responses:
        '200':
          description: Erfolgreiche Antwort
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '404':
          $ref: '#/components/responses/NotFound'

    patch:
      summary: Benutzer aktualisieren
      operationId: updateUser
      tags:
        - Users
      parameters:
        - $ref: '#/components/parameters/UserId'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateUserRequest'
      responses:
        '200':
          description: Erfolgreich aktualisiert
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '404':
          $ref: '#/components/responses/NotFound'

    delete:
      summary: Benutzer löschen
      operationId: deleteUser
      tags:
        - Users
      parameters:
        - $ref: '#/components/parameters/UserId'
      responses:
        '204':
          description: Erfolgreich gelöscht
        '404':
          $ref: '#/components/responses/NotFound'

components:
  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: JWT-Token aus dem /auth/login-Endpunkt

  parameters:
    UserId:
      name: id
      in: path
      required: true
      description: Eindeutige Benutzer-ID
      schema:
        type: string
        example: "usr_abc123"

  schemas:
    User:
      type: object
      required:
        - id
        - email
        - role
        - createdAt
      properties:
        id:
          type: string
          description: Eindeutige ID
          example: "usr_abc123"
        email:
          type: string
          format: email
          example: "user@example.com"
        name:
          type: string
          example: "Max Mustermann"
        role:
          type: string
          enum: [admin, user, guest]
        createdAt:
          type: string
          format: date-time
        updatedAt:
          type: string
          format: date-time
        metadata:
          $ref: '#/components/schemas/UserMetadata'

    UserMetadata:
      type: object
      properties:
        lastLogin:
          type: string
          format: date-time
        plan:
          type: string
          enum: [free, pro, enterprise]
        preferences:
          type: object
          additionalProperties: true

    CreateUserRequest:
      type: object
      required:
        - email
        - role
      properties:
        email:
          type: string
          format: email
        name:
          type: string
          minLength: 1
          maxLength: 100
        role:
          type: string
          enum: [admin, user, guest]
          default: user
        password:
          type: string
          format: password
          minLength: 8
          description: Mindestens 8 Zeichen, wird serverseitig gehashed

    UpdateUserRequest:
      type: object
      properties:
        email:
          type: string
          format: email
        name:
          type: string
        role:
          type: string
          enum: [admin, user, guest]
        metadata:
          $ref: '#/components/schemas/UserMetadata'

    UserList:
      type: object
      properties:
        data:
          type: array
          items:
            $ref: '#/components/schemas/User'
        pagination:
          $ref: '#/components/schemas/Pagination'

    Pagination:
      type: object
      properties:
        page:
          type: integer
        limit:
          type: integer
        total:
          type: integer
        totalPages:
          type: integer

    Error:
      type: object
      required:
        - error
        - code
      properties:
        error:
          type: string
          description: Lesbarer Fehlertext
          example: "Invalid email format"
        code:
          type: string
          description: Maschinenlesbarer Fehlercode
          example: "VALIDATION_ERROR"
        details:
          type: array
          items:
            type: object
            properties:
              field:
                type: string
              message:
                type: string

  responses:
    BadRequest:
      description: Ungültige Anfrage
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
          example:
            error: "Invalid request parameters"
            code: "VALIDATION_ERROR"
            details:
              - field: "email"
                message: "Must be a valid email address"

    Unauthorized:
      description: Authentifizierung erforderlich
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
          example:
            error: "Invalid or expired token"
            code: "AUTH_ERROR"

    NotFound:
      description: Ressource nicht gefunden
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
          example:
            error: "User not found"
            code: "NOT_FOUND"

    InternalError:
      description: Serverfehler
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
          example:
            error: "Internal server error"
            code: "INTERNAL_ERROR"

security:
  - BearerAuth: []
```

### OpenAPI Best Practices für Startups

**1. Versionierung**
```yaml
# URL-basiert (empfohlen für Startups)
servers:
  - url: https://api.startup.de/v1
  - url: https://api.startup.de/v2  # Neue Version mit Breaking Changes

# Nie Breaking Changes in derselben Version
```

**2. Authentifizierung dokumentieren**
```yaml
# Im Root-Level für globale Auth
security:
  - BearerAuth: []

# Oder per Endpunkt
paths:
  /public/stats:
    get:
      security: []  # Keine Auth erforderlich
  /admin/users:
    get:
      security:
        - BearerAuth: []
```

**3. Fehlerbehandlung konsistent**
```yaml
# Alle Fehler sollten diesem Schema folgen
Error:
  type: object
  properties:
    error:
      type: string
      description: Lesbarer Fehlertext für Entwickler
    code:
      type: string
      description: Slug für Fehlerbehandlung im Code
      example: RESOURCE_NOT_FOUND
    requestId:
      type: string
      description: Für Support-Tickets
```

### Tools für OpenAPI

| Tool | Kosten | Nutzung |
|------|--------|---------|
| **Swagger Editor** | Kostenlos | YAML bearbeiten, Vorschau |
| **Stoplight** | Kostenlos/Tier | Hosted Docs, Design |
| **Redoc** | Kostenlos | Docs rendern |
| **Postman** | Kostenlos/Tier | Testen + Docs |
| **Docusaurus** | Kostenlos | Komplette Doc-Site |

### OpenAPI generieren

**Aus Code (empfohlen für Startups)**
```bash
# Node.js: tsoa
npm install tsoa --save-dev
npx tsoa spec

# Python: flasgger
pip install flasgger
```

**Code aus OpenAPI generieren**
```bash
# Server-Stub
npx @openapitools/openapi-generator-cli generate \
  -i openapi.yaml \
  -g nodejs-server \
  -o ./generated/server

# Client-SDK
npx @openapitools/openapi-generator-cli generate \
  -i openapi.yaml \
  -g typescript-axios \
  -o ./generated/client
```

---

## 3. Runbooks

### Was macht ein gutes Runbook aus?

- **Kurz und präzise** – Niemand liest Romane im Incident
- **Nummerierte Schritte** – Einer nach dem anderen
- **Kommandos zum Kopieren** – Keine Pseudobefehle
- **Entscheidungspunkte** – Wann escalate?

### Runbook Template

```markdown
# Runbook: [Vorfall/Tätigkeit]

## Symptome
- Liste sichtbarer Probleme
- Monitoring-Alerts die ausgelöst wurden

## Schweregrad
- 🔴 Kritisch (P0): Service komplett down
- 🟠 Hoch (P1): Teilfunktion nicht verfügbar
- 🟡 Mittel (P2): Eingeschränkte Funktionalität
- 🟢 Niedrig (P3): Kosmetische Probleme

## Voraussetzungen
- Zugang zu Production-Console
- SSH-Zugang zu relevanten Servern
- Slack-Kanal #incidents

## Diagnose

### 1. Status prüfen
```bash
# Service-Status
kubectl get pods -n production | grep -E 'NAME|STATUS'

# Logs letzte 100 Zeilen
kubectl logs -f deployment/api -n production --tail=100

# Metriken
kubectl top pods -n production
```

### 2. Ursache eingrenzen
- [ ] Database erreichbar?
  ```bash
  psql $DATABASE_URL -c "SELECT 1"
  ```
- [ ] Redis erreichbar?
  ```bash
  redis-cli ping
  ```
- [ ] Externe APIs funktionieren?
  ```bash
  curl -I https://external-api.example.com/health
  ```

## Behebung

### Fall A: Pods hängen
```bash
# Neustart aller Pods
kubectl rollout restart deployment/api -n production

# Status prüfen
kubectl rollout status deployment/api -n production
```

### Fall B: Database-Verbindungsproblem
```bash
# Connection Pool prüfen
kubectl exec -it deploy/api -n production -- node -e "
  const { Pool } = require('pg');
  const pool = new Pool({ connectionString: process.env.DATABASE_URL });
  pool.query('SELECT count(*) FROM users').then(r => console.log(r.rows));
"
```

### Fall C: Memory-Problem (OOM)
```bash
# Pod-Nutzung
kubectl top pods -n production

# Limiting erhöhen
kubectl patch deployment api -n production -p '{
  "spec": {
    "template": {
      "spec": {
        "containers": [{
          "name": "api",
          "resources": {
            "limits": { "memory": "2Gi" }
          }
        }]
      }
    }
  }
}'
```

## Eskalation

| Problem | Kontakt | SLA |
|---------|---------|-----|
| Datenbank down | DBA Team | 15 min |
| Externe API down | API Provider | 30 min |
| Security Incident | CISO | Sofort |

## Nachbereitung

- [ ] Postmortem innerhalb 48h
- [ ] Runbook aktualisiert falls nötig
- [ ] Betroffene Kunden benachrichtigt
- [ ] Monitoring-Regeln angepasst

## Prävention
- Health Checks in CI/CD
- Automatische Skalierung bei >70% CPU
- Wöchentliche Log-Reviews
```

### Prioritäts-Runbooks für Startups

Erstelle zuerst Runbooks für diese Szenarien:

1. **Service startet nicht** – Deployment-Probleme
2. **Datenbank nicht erreichbar** – Connection-Probleme
3. **Hohe Latenz** – Performance-Probleme
4. **Authentifizierung fehlgeschlagen** – Token/Session-Probleme
5. **Payment-Probleme** – Stripe/Webhook-Fehler

### Runbook-Automatisierung

```bash
#!/bin/bash
# runbook-diagnostics.sh - Automatische Diagnose

echo "=== System Status ==="
kubectl get pods -n production
echo ""
echo "=== Letzte Errors ==="
kubectl logs -l app=api -n production --tail=50 | grep -i error
echo ""
echo "=== Resource Usage ==="
kubectl top nodes
echo ""
echo "=== Datenbank Connection ==="
kubectl exec -it deploy/api -n production -- node -e "
  const { Pool } = require('pg');
  const pool = new Pool({ connectionString: process.env.DATABASE_URL });
  pool.query('SELECT 1').then(() => console.log('DB: OK')).catch(e => console.log('DB: ERROR', e.message));
"
```

---

## 4. Effektive Dokumentation mit wenig Zeit

### Das 80/20 Prinzip für Docs

**20% der Dokumentation decken 80% der Nutzung ab:**

1. **Quickstart-Guide** (2 Seiten) – Wird am meisten gelesen
2. **API-Referenz mit Examples** – Kopierbar für sofortige Nutzung
3. **Troubleshooting-Guide** – Löst die häufigsten Probleme

### Zeit sparen: Docs as Code

**Automatisierte Dokumentationspipeline:**

```yaml
# .github/workflows/docs.yml
name: Documentation

on:
  push:
    paths:
      - 'docs/**'
      - 'openapi.yaml'
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          
      - name: Install dependencies
        run: npm install
        working-directory: docs-site
      
      - name: Build documentation
        run: npm run build
        working-directory: docs-site
      
      - name: Validate OpenAPI
        run: npx @redocly/cli lint openapi.yaml
        continue-on-error: true
      
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./docs-site/build
```

### Templates für schnelles Schreiben

**Quickstart Template (30 Minuten):**
```markdown
# [Produktname] Quickstart

## Voraussetzungen (2 min)
- Node.js 18+
- API-Key (erhalten Sie einen bei [link])

## Installation (3 min)
\`\`\`bash
npm install @startup/sdk
\`\`\`

## Erster Aufruf (10 min)
\`\`\`javascript
import { Client } from '@startup/sdk';

const client = new Client({
  apiKey: process.env.STARTUP_API_KEY
});

// Ersten User erstellen
const user = await client.users.create({
  email: 'test@example.com',
  name: 'Test User'
});

console.log('Created:', user.id);
\`\`\`

## Nächste Schritte
- [API-Referenz lesen](./api.md)
- [Beispiele ansehen](./examples/)
- [Discord beitreten](https://discord.gg/startup)

## Häufige Probleme
| Problem | Lösung |
|---------|--------|
| 401 Unauthorized | API-Key prüfen |
| Rate Limit | Exponentieller Backoff |
```

**Feature-Doc Template (20 Minuten):**
```markdown
# [Feature-Name]

## Überblick
Ein Satz: Was macht dieses Feature und warum sollte ich es nutzen?

## Nutzung

### Grundlegend
\`\`\`javascript
// Kurzer, kopierbarer Code
\`\`\`

### Fortgeschritten
\`\`\`javascript
// Optionaler fortgeschrittener Use-Case
\`\`\`

## Parameter
| Name | Typ | Standard | Beschreibung |
|------|-----|---------|--------------|
| param1 | string | - | Was tut param1 |

## Beispiele
### Beispiel 1: [Beschreibung]
\`\`\`javascript
// Code
\`\`\`

## Limits
- Max 1000 Requests pro Minute
- Payload max 1MB

## Fehlerbehandlung
\`\`\`javascript
try {
  await client.feature.doSomething();
} catch (error) {
  if (error.code === 'VALIDATION_ERROR') {
    // Handlung
  }
}
\`\`\`
```

### AI-gestütztes Dokumentieren

```bash
# Docstrings aus Code generieren
npx jsdoc-to-md ./src/api.js > api-documentation.md

# OpenAPI aus Code generieren
npx @fastify/swaggeragger routes/*.js > openapi.yaml

# README aus Package.json generieren
npx package-readme-md-generator package.json
```

### Wartung: Docs nie verfallen lassen

**Doc-Staleness verhindern:**
```yaml
# In CI/CD: Prüfe ob Docs aktuell sind
- name: Check for outdated docs
  run: |
    LAST_API_CHANGE=$(git log -1 --format=%ci -- docs/api/)
    LAST_API_CODE_CHANGE=$(git log -1 --format=%ci -- src/api/)
    if [ "$LAST_API_CHANGE" < "$LAST_API_CODE_CHANGE" ]; then
      echo "⚠️ API docs may be outdated!"
      exit 1
    fi
```

**Review-Protokoll:**
- README bei jedem Release aktualisieren
- API-Docs bei Endpoint-Änderungen sofort aktualisieren
- Runbooks nach jedem Incident überprüfen
- Quartalsweise komplette Doc-Review

### Werkzeuge für kleine Teams

| Werkzeug | Kosten | Nutzung |
|----------|--------|---------|
| **GitHub Wiki** | Kostenlos | Schnell, 版本kontrolle |
| **Notion** | Kostenlos/Tier | Kollaborativ, Templates |
| **Docusaurus** | Kostenlos | Statische Sites, MDX |
| **Mintlify** | Kostenlos/Tier | Schöne API-Docs aus MD |
| **Readme.so** | Kostenlos | README-Templates |

---

## 5. Dokumentations-Workflow

### Writing → Review → Publish

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Schreiben │ ──▶ │   Review    │ ──▶ │  Veröffentlichen │
│             │     │             │     │             │
│ - Draft in  │     │ - Tech Lead │     │ - Merge to  │
│   Markdown  │     │   prüft     │     │   main      │
│ - Version   │     │ - Format    │     │ - Auto-     │
│   Control   │     │   prüfen    │     │   deploy    │
└─────────────┘     └─────────────┘     └─────────────┘
```

### Verantwortlichkeiten

| Rolle | Aufgaben |
|-------|----------|
| **Developer** | Erstellt initiale Docs bei Feature-Entwicklung |
| **Tech Lead** | Reviewt Architektur- und API-Dokumentation |
| **DevOps** | Pflegt Runbooks und Operations-Docs |
| **PM** | Reviewt Produktdokumentation auf Klarheit |

### Documentation Definition of Done

Ein Feature gilt erst als "done", wenn dokumentiert:
- [ ] README mit Quickstart aktualisiert
- [ ] API-Endpunkte in OpenAPI definiert
- [ ] Runbook für kritische Pfade existiert
- [ ] Changelog-Eintrag geschrieben

---

## 6. Praktische Beispiele

### README.md Minimal

```markdown
# MeinStartup API

Die REST API für MeinStartup – deci erstellt und verwaltet
Startup-Unternehmensdaten.

## Quickstart

\`\`\`bash
curl -X POST https://api.meinstartup.de/v1/companies \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Test GmbH", "founded": 2024}'
\`\`\`

## Dokumentation

- [📖 Vollständige Docs](https://docs.meinstartup.de)
- [🔧 API-Referenz](https://docs.meinstartup.de/api)
- [🐛 Status](https://status.meinstartup.de)

## Support

- 💬 [Discord](https://discord.gg/meinstartup)
- 📧 api@meinstartup.de
```

### OpenAPI für Payment-Endpunkt

```yaml
/payments:
  post:
    summary: Zahlung erstellen
    description: Erstellt eine neue Zahlung und gibt Payment Intent zurück
    tags:
      - Payments
    requestBody:
      required: true
      content:
        application/json:
          schema:
            type: object
            required:
              - amount
              - currency
              - customerId
            properties:
              amount:
                type: integer
                description: Betrag in Cent
                example: 2999
              currency:
                type: string
                enum: [EUR, USD]
                default: EUR
              customerId:
                type: string
                description: Customer ID aus /customers
              metadata:
                type: object
                description: Frei definierbare Key-Value-Pairs
    responses:
      '201':
        description: Payment erstellt
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Payment'
            example:
              id: "pay_xyz789"
              amount: 2999
              currency: "EUR"
              status: "pending"
              clientSecret: "pi_xxx_secret_yyy"
      '400':
        $ref: '#/components/responses/BadRequest'
      '402':
        description: Payment failed (z.B. insufficient funds)
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Error'
```

---

## Checkliste: Dokumentation starten

### Diese Woche erledigen:
- [ ] Projekt-README mit Quickstart erstellen
- [ ] OpenAPI-Spezifikation für核心-APIs definieren
- [ ] 3 kritische Runbooks schreiben (Deployment, Incident, Debug)
- [ ] Docs-Folderstruktur anlegen

### Nächste Woche:
- [ ] Alle Endpunkte in OpenAPI dokumentieren
- [ ] CI/CD für automatischen Doc-Deploy einrichten
- [ ] Troubleshooting-Guide erstellen
- [ ] Onboarding-Doc für neue Teammitglieder

### Monatlich:
- [ ] Doc-Staleness-Check in CI
- [ ] Nutzer-Feedback zu Docs sammeln
- [ ] Runbooks nach Incidents aktualisieren
- [ ] Vollständige Doc-Review

---

## Fazit

Dokumentation muss nicht perfekt sein – sie muss existieren. Starte mit dem Minimum: README, API-Übersicht, drei Runbooks. Verbessere iterativ, sobald Zeit verfügbar. Der größte Fehler ist, gar nicht erst anzufangen.

**Regeln für Startups:**
1. docs-as-code: Docs gehören ins Git-Repo
2. Automatisiere wo möglich (OpenAPI generieren, deployen)
3. Schreibe für Entwickler, die es eilig haben
4. Weniger Worte, mehr Beispiele
5. Wartung ist wichtiger als Erstellung
