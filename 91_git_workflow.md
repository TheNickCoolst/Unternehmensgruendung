# Git Workflow Guide für kleine Teams

## Inhaltsverzeichnis
1. [Branching Strategy](#1-branching-strategy)
2. [Commit Conventions](#2-commit-conventions)
3. [Code Review Process](#3-code-review-process)
4. [CI/CD mit GitHub Actions (Free Tier)](#4-cicd-mit-github-actions-free-tier)
5. [Deployment Automation](#5-deployment-automation)
6. [Quick Reference](#6-quick-reference)

---

## 1. Branching Strategy

### Übersicht

```
main (production)
  └── develop (integration)
        ├── feature/TICKET-123-short-description
        ├── feature/TICKET-124-another-feature
        ├── bugfix/TICKET-125-fix-login-error
        └── release/v1.2.0 (bei Bedarf)
```

### Branch-Typen

| Prefix | Zweck | Beispiele |
|--------|-------|-----------|
| `feature/` | Neue Features | `feature/user-authentication` |
| `bugfix/` | Bug-Fixes | `bugfix/fix-login-timeout` |
| `hotfix/` | Produktiv-Fixes | `hotfix/critical-payment-bug` |
| `release/` | Release-Vorbereitung | `release/v1.2.0` |
| `refactor/` | Code-Verbesserungen | `refactor/cleanup-api` |

### Naming Convention

```
{type}/{TICKET-NR}-{kurze-beschreibung}
```

**Regeln:**
- Kleinbuchstaben und Bindestriche verwenden
- Maximale Länge: 50 Zeichen
- Ticket-Nummer immer angeben (falls vorhanden)
- Beschreibung: 2-4 Wörter

**Beispiele:**
```
feature/ENG-42-user-dashboard
bugfix/ENG-78-fix-cart-calculation
hotfix/ENG-91-payment-security-patch
```

### Branch Protection Rules

```yaml
# In GitHub Settings -> Branches -> Add rule
- Branch name pattern: main
- Require pull request reviews: 1 approval
- Dismiss stale reviews: enabled
- Require status checks: enabled
- Require branches to be up to date: disabled
- Do not allow bypassing: enabled
```

### Workflow-Ablauf

```
1. Issue erstellen (GitHub Issues / Trello / Linear)
2. Branch vom develop erstellen: git checkout -b feature/ENG-42-user-dashboard
3. Änderungen implementieren
4. Commits erstellen (siehe Commit Conventions)
5. Branch pushen: git push -u origin feature/ENG-42-user-dashboard
6. Pull Request erstellen
7. Code Review durchführen
8. Merge in develop
9. Branch löschen (automatisch nach Merge)
```

---

## 2. Commit Conventions

### Commit Message Format

```
{type}({scope}): {description}

{optional body}

{optional footer}
```

### Commit Types

| Type | Beschreibung | Example |
|------|--------------|---------|
| `feat` | Neue Feature | `feat(auth): add OAuth2 login` |
| `fix` | Bug-Fix | `fix(cart): correct price calculation` |
| `docs` | Dokumentation | `docs(api): update endpoint docs` |
| `style` | Formatierung (kein Code-Änderung) | `style(form): adjust input spacing` |
| `refactor` | Code-Umstrukturierung | `refactor(api): extract validation` |
| `perf` | Performance-Verbesserung | `perf(db): add index to users` |
| `test` | Tests hinzufügen/ändern | `test(auth): add login tests` |
| `chore` | Maintenance | `chore(deps): update dependencies` |
| `ci` | CI/CD Änderungen | `ci(github): add deploy workflow` |
| `build` | Build-System | `build(docker): use multi-stage` |

### Beispiele

**Einfacher Commit:**
```
feat(user): add password reset functionality
```

**Commit mit Scope und Body:**
```
feat(checkout): implement one-click purchase

- Add Stripe PaymentIntent handling
- Store payment method securely
- Send confirmation email on success

Closes #ENG-156
```

**Commit mit Breaking Change:**
```
feat(api)!: change authentication endpoint

BREAKING CHANGE: /api/v1/login is now /api/v2/auth/login
Migration guide: docs/migration-v1-v2.md
```

### Automatisierung

**Commit Message Template (`.gitmessage`):**
```
# <type>(<scope>): <description>
#
# Types: feat, fix, docs, style, refactor, perf, test, chore, ci, build
# Scope: auth, api, db, ui, checkout, etc.
#
# Body (optional):
# - Bullet points for multi-line descriptions
#
# Footer (optional):
# Closes #TICKET-NR

```

**Installieren:**
```bash
git config --global commit.template ~/.gitmessage
```

**Commitlint (CI-Integration):**
```yaml
# .commitlintrc.yml
rules:
  type-enum:
    - 2
    - always
    - [feat, fix, docs, style, refactor, perf, test, chore, ci, build, hotfix]
  subject-empty:
    - 2
    - never
  type-empty:
    - 2
    - never
```

---

## 3. Code Review Process

### Ablauf

```
┌─────────────────────────────────────────────────────────────┐
│  Pull Request erstellen                                      │
│  ├── Title: feat(Scope): kurze Beschreibung                 │
│  ├── Description: Was, Warum, Wie testen                    │
│  ├── Reviewer zuweisen                                      │
│  └── Labels setzen (feature, bugfix, etc.)                   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  Automated Checks (CI)                                      │
│  ├── Linting                                                │
│  ├── Tests                                                  │
│  ├── Build                                                  │
│  └── Security Scan                                          │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  Code Review                                                │
│  ├── Reviewer prüft Code                                    │
│  ├── Kommentare hinterlassen                                │
│  ├── Approved / Changes Requested                          │
│  └── Fragen klären                                          │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  Änderungen einarbeiten                                     │
│  ├── Review-Kommentare beantworten                          │
│  ├── Feedback einarbeiten                                   │
│  └── Erneut pushen                                          │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  Merge                                                       │
│  ├── Squash and Merge (empfohlen für kleine Teams)          │
│  ├── Branch löschen                                         │
│  └── Ticket status aktualisieren                            │
└─────────────────────────────────────────────────────────────┘
```

### Review Checklist

**Funktionalität:**
- [ ] Code erfüllt die Anforderungen
- [ ] Edge Cases sind behandelt
- [ ] Keine unerwarteten Side Effects
- [ ] Error Handling ist vorhanden

**Code Qualität:**
- [ ] Lesbar und verständlich
- [ ] Keine duplicated Code
- [ ]DRY-Prinzip befolgt
- [ ] Konsistente Naming Conventions

**Sicherheit:**
- [ ] Keine hartcodierten Credentials
- [ ] Input Validation vorhanden
- [ ] SQL Injection geschützt
- [ ] XSS geschützt

**Performance:**
- [ ] Keine N+1 Queries
- [ ] Effiziente Algorithmen
- [ ] Caching wo sinnvoll

**Tests:**
- [ ] Unit Tests vorhanden
- [ ] Tests decken wichtige Pfade ab
- [ ] Tests sind maintainable

### Review Guidelines für Reviewer

1. **Zeitrahmen:** Innerhalb von 24 Stunden reviewed haben
2. ** Konstruktive Kritik:** Fragen statt Aussagen
   - ❌ "Das ist falsch"
   - ✅ "Wie wäre es mit X? Hast du考虑 Y?"
3. **Positiv verstärken:** Gute Lösungen loben
4. **Priorisieren:** Blocking vs. Non-blocking Kommentare
5. **Persönlich Preferences vermeiden:** Über Code diskutieren, nicht über Geschmack

### Review Guidelines für Author

1. **Selbst prüfen** vor dem Review
2. **Kontext geben** in der PR Description
3. **Review-Kommentare beantworten**
4. **Nicht persönlich nehmen**
5. **Danke sagen**

---

## 4. CI/CD mit GitHub Actions (Free Tier)

### Free Tier Limits (Stand 2024)

| Feature | Limit |
|---------|-------|
| Minutes pro Monat | 2.000 (macOS: 200) |
| Parallel Jobs | 20 |
| Speicher | 16 GB RAM |
| Artifact Storage | 500 MB |

### Workflow Structure

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm test
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: test-results
          path: coverage/

  build:
    needs: [lint, test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          name: build
          path: dist/
          retention-days: 7
```

### Vollständiger Deployment Workflow

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

env:
  NODE_VERSION: '20'
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  lint-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      
      - run: npm ci
      - run: npm run lint
      - run: npm test -- --coverage

      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: test-results
          path: coverage/

  build-and-push:
    needs: lint-and-test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    
    steps:
      - uses: actions/checkout@v4
      
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
      
      - name: Build
        run: npm ci && npm run build
      
      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=sha,prefix=
            type=raw,value=latest,enable={{is_default_branch}}
      
      - name: Build and push Docker image
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy-staging:
    needs: build-and-push
    runs-on: ubuntu-latest
    environment: staging
    if: github.ref == 'refs/heads/main'
    
    steps:
      - name: Deploy to staging
        run: |
          # Anpassen für各自的 Deployment-Tool
          kubectl config use-context staging
          kubectl rollout restart deployment/app-staging
      
      - name: Health check
        run: |
          sleep 10
          curl -f https://staging.example.com/health || exit 1

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production
    
    steps:
      - name: Manual approval
        run: echo "Production deployment requires manual approval in GitHub Environments"
```

### Secrets Konfiguration

```yaml
# GitHub -> Settings -> Secrets and variables -> Actions
#
# Empfohlene Secrets:
# - PRODUCTION_SSH_KEY
# - PRODUCTION_DEPLOY_HOST
# - DOCKER_REGISTRY_TOKEN
# - SLACK_WEBHOOK
# - RENDER_API_KEY (oder anderer Hosting-Provider)
```

### Caching Strategien

```yaml
# Node.js mit npm
- uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'npm'

# Node.js mit pnpm
- uses: pnpm/action-setup@v2
  with:
    version: 8
- uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'pnpm'

# Docker Layer Caching
- uses: docker/build-push-action@v5
  with:
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

---

## 5. Deployment Automation

### Deployment Umgebungen

| Umgebung | Branch | URL | Zweck |
|----------|--------|-----|-------|
| Local | feature/* | localhost | Entwicklung |
| Preview | PR-Branch | pr-{nr}.preview.example.com | Review |
| Staging | develop | staging.example.com | Integration |
| Production | main | example.com | Live |

### Automatisiertes Deployment

**GitHub Actions + SSH:**
```yaml
# .github/workflows/deploy-ssh.yml
- name: Deploy via SSH
  uses: appleboy/ssh-action@v1
  with:
    host: ${{ secrets.PRODUCTION_HOST }}
    username: ${{ secrets.PRODUCTION_USER }}
    key: ${{ secrets.PRODUCTION_SSH_KEY }}
    script: |
      cd /var/www/app
      git pull origin main
      npm ci --production
      npm run build
      pm2 restart app
```

**GitHub Actions + rsync:**
```yaml
- name: Deploy files
  uses: Pendect/action-rsync@v1
  env:
    CHOWN_DIR: www-data:www-data
    CHOWN_PERMS: 0755
    DELETE_FILES: true
    EXCLUDE: ".git,node_modules,*.log"
    HOST: ${{ secrets.DEPLOY_HOST }}
    USER: ${{ secrets.DEPLOY_USER }}
    KEY: ${{ secrets.DEPLOY_SSH_KEY }}
    SOURCE: dist/
    TARGET: /var/www/app/
```

### Zero-Downtime Deployment

```bash
# Blue-Green Deployment Script
#!/bin/bash
set -e

APP_NAME="myapp"
DEPLOY_DIR="/var/www/$APP_NAME"
CURRENT_DIR="$DEPLOY_DIR/current"
RELEASES_DIR="$DEPLOY_DIR/releases"
NEW_RELEASE="$RELEASES_DIR/$(date +%Y%m%d%H%M%S)"

# Create new release directory
mkdir -p $NEW_RELEASE

# Deploy new version
cp -r $SOURCE/* $NEW_RELEASE/
cd $NEW_RELEASE
npm ci --production
npm run build

# Symlink
ln -sfn $NEW_RELEASE $CURRENT_DIR

# Restart service
pm2 restart $APP_NAME --update-ecosystem

# Health check
sleep 5
curl -f http://localhost:3000/health || {
  pm2 restart $APP_NAME
  exit 1
}

# Cleanup old releases (keep last 5)
cd $RELEASES_DIR
ls -t | tail -n +6 | xargs -r rm -rf
```

### Container Deployment

```yaml
# docker-compose.yml für Produktion
version: '3.8'
services:
  app:
    image: ghcr.io/myorg/myapp:latest
    restart: always
    environment:
      - NODE_ENV=production
      - DATABASE_URL=${DATABASE_URL}
    deploy:
      replicas: 2
      update_config:
        parallelism: 1
        delay: 10s
        order: start-first
      restart_policy:
        condition: on-failure
        max_attempts: 3
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  nginx:
    image: nginx:alpine
    restart: always
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - app
```

### Rollback Strategie

```yaml
# .github/workflows/rollback.yml
name: Rollback

on:
  workflow_dispatch:
    inputs:
      version:
        description: 'Version to rollback to (e.g., 20240115120000)'
        required: true

jobs:
  rollback:
    runs-on: ubuntu-latest
    environment: production
    
    steps:
      - name: Rollback deployment
        run: |
          RELEASES_DIR="/var/www/myapp/releases"
          VERSION="${{ github.event.inputs.version }}"
          
          if [ ! -d "$RELEASES_DIR/$VERSION" ]; then
            echo "Version $VERSION not found"
            exit 1
          fi
          
          ln -sfn $RELEASES_DIR/$VERSION $RELEASES_DIR/current
          pm2 restart myapp
          
      - name: Verify rollback
        run: |
          sleep 10
          curl -f https://example.com/health || exit 1
```

### Monitoring nach Deployment

```yaml
# Deployment mit Health Check und Slack Notification
- name: Deploy and verify
  run: |
    # Deploy
    kubectl set image deployment/app app=${{ env.IMAGE_TAG }}
    kubectl rollout status deployment/app --timeout=300s
    
    # Health Check
    sleep 10
    curl -f https://example.com/health
    
    # Slack Notification
    curl -X POST -H 'Content-type: application/json' \
      --data '{"text":"✅ Deployment erfolgreich: ${{ github.sha }}"}' \
      ${{ secrets.SLACK_WEBHOOK }}
```

---

## 6. Quick Reference

### Git Aliases

```bash
# ~/.gitconfig
[alias]
  co = checkout
  br = branch
  ci = commit
  st = status
  unstage = reset HEAD --
  last = log -1 HEAD
  visual = log --graph --oneline --decorate --all
  amend = commit --amend --no-edit
  
  # Quick feature branch
  feature = "!f() { git checkout -b feature/$1; }; f"
  bugfix = "!f() { git checkout -b bugfix/$1; }; f"
  
  # Cleanup merged branches
  cleanup = "!git branch --merged | grep -v '\\*\\|main\\|develop' | xargs -r git branch -d"
```

### Nützliche Commands

```bash
# Feature Branch erstellen
git checkout -b feature/ENG-42-user-dashboard

# Änderungen committen
git add .
git commit -m "feat(user): add user profile page"

# Rebase auf develop
git fetch origin
git rebase origin/develop

# Squash commits für PR
git rebase -i HEAD~3

# Branch pushen und PR erstellen
git push -u origin feature/ENG-42-user-dashboard

# Lokale Branches aufräumen
git cleanup
```

### PR Template

```markdown
## Beschreibung
<!-- Was macht diese Änderung? -->

## Motivation
<!-- Warum ist diese Änderung notwendig? -->

## Änderungen
<!-- Liste der Änderungen -->

## Testing
<!-- Wie wurde getestet? -->

## Screenshots (falls UI-Änderungen)
<!-- Vorher/Nachher -->

## Checkliste
- [ ] Tests hinzugefügt/aktualisiert
- [ ] Dokumentation aktualisiert
- [ ] Keine hartcodierten Credentials
- [ ] Code folgt den Coding Standards
```

### Emergency Hotfix Prozess

```
1. Hotfix Branch erstellen: git checkout -b hotfix/ENG-91-urgent-fix main
2. Fix implementieren und testen
3. Commit: git commit -m "hotfix(ENG-91): urgent security patch"
4. Direkt in main mergen: git checkout main && git merge hotfix/ENG-91-urgent-fix
5. Tag erstellen: git tag -a v1.2.1 -m "Hotfix: critical security patch"
6. Pushen: git push origin main --tags
7. In develop mergen: git checkout develop && git merge hotfix/ENG-91-urgent-fix
8. Hotfix Branch löschen: git branch -d hotfix/ENG-91-urgent-fix
```

### Datei `.gitignore` Beispiel

```
# Dependencies
node_modules/
vendor/

# Build outputs
dist/
build/
*.jar
*.war

# Environment
.env
.env.local
.env.*.local

# IDE
.idea/
.vscode/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Logs
*.log
npm-debug.log*

# Testing
coverage/
.nyc_output/

# Secrets
*.pem
*.key
credentials.json
```

---

## Weiterführende Ressourcen

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Git Flow](https://nvie.com/posts/a-successful-git-branching-model/)
- [GitHub PR Templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template)

---

*Letztes Update: März 2026*
