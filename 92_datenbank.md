# Database Design Patterns for SaaS

## Inhaltsverzeichnis

1. [Multi-Tenant Architektur](#1-multi-tenant-architektur)
2. [Schema Design](#2-schema-design)
3. [Indexing-Strategien](#3-indexing-strategien)
4. [Backup-Strategien](#4-backup-strategien)
5. [PostgreSQL vs MySQL für Startups](#5-postgresql-vs-mysql-fuer-startups)

---

## 1. Multi-Tenant Architektur

Multi-Tenant-Architektur ist das Kerndesignmuster für SaaS-Anwendungen, bei dem mehrere Mandanten (Tenants) eine einzige Datenbankinstanz teilen.

### Die drei Hauptansätze

| Ansatz | Beschreibung | Vorteile | Nachteile |
|--------|-------------|----------|-----------|
| **Shared Database, Shared Schema** | Alle Tenants teilen dieselben Tabellen mit einem `tenant_id` Fremdschlüssel | Kosteneffizient, einfache Wartung | Isolation-Probleme, Performance bei hoher Last |
| **Shared Database, Separate Schemas** | Jeder Tenant erhält sein eigenes Schema in einer gemeinsamen Datenbank | Bessere Isolation, einfachere Backups pro Tenant | Höherer Speicherverbrauch, komplexere Migration |
| **Separate Databases** | Jeder Tenant hat seine eigene Datenbankinstanz | Maximale Isolation, unabhängige Skalierung | Höchste Kosten, aufwendigste Verwaltung |

### Shared Schema (Empfohlen für Startups)

```sql
-- Zentrales Kundentable mit Tenant-Identifikation
CREATE TABLE customers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Index auf tenant_id für performante Mandantentrennung
CREATE INDEX idx_customers_tenant_id ON customers(tenant_id);

-- Row-Level Security in PostgreSQL
CREATE POLICY tenant_isolation ON customers
    USING (tenant_id = current_setting('app.tenant_id')::UUID);
```

### Best Practices

- **Immer auf `tenant_id` indizieren**: Jede Tabelle mit Mandantendaten benötigt einen Index auf dem Tenant-Fremdschlüssel
- **Row-Level Security (RLS)**: PostgreSQL unterstützt RLS für zusätzliche Sicherheit
- **Query-Filtering**: Automatische Filterung auf Tenant-Ebene in der Application-Layer

---

## 2. Schema Design

### Normalisierung vs. Denormalisierung

Für SaaS-Anwendungen empfiehlt sich ein hybrid Ansatz:

| Aspekt | Empfehlung |
|--------|------------|
| **Core Entities** | Stark normalisierte Tabellen (Kunden, Benutzer, Abonnements) |
| **Audit Logs** | Denormalisiert für schnelle Abfragen |
| **Reporting** | Aggregierte Views oder separate Reporting-Datenbank |

### Schema-Design Prinzipien

```sql
-- Beispiel: Normalisiertes Core-Schema
CREATE TABLE tenants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    plan VARCHAR(50) DEFAULT 'free',
    storage_quota_gb INTEGER DEFAULT 5,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id),
    email VARCHAR(255) NOT NULL,
    role VARCHAR(50) DEFAULT 'member',
    created_at TIMESTAMP DEFAULT NOW(),
    UNIQUE(tenant_id, email)
);

CREATE TABLE subscriptions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id),
    plan VARCHAR(50) NOT NULL,
    status VARCHAR(50) DEFAULT 'active',
    current_period_start DATE,
    current_period_end DATE
);
```

### PostgreSQL Schemas für Multi-Tenancy

PostgreSQL bietet hervorragende Schema-Unterstützung:

```sql
-- Per-Tenant Schema-Ansatz (für Separate-Schema-Ansatz)
CREATE SCHEMA tenant_abc;
SET search_path TO tenant_abc, public;

-- Sichere Schema-Nutzung
-- Konfiguriere search_path so, dass nur autorisierte Schemas zugänglich sind
ALTER ROLE app_user SET search_path = "$user", public;
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
```

### Partitionierung

Für große Datenmengen pro Tenant:

```sql
-- Range-Partitionierung nach Zeit
CREATE TABLE events (
    id UUID NOT NULL,
    tenant_id UUID NOT NULL,
    event_type VARCHAR(100),
    created_at TIMESTAMP NOT NULL
) PARTITION BY RANGE (created_at);

CREATE TABLE events_2024_q1 PARTITION OF events
    FOR VALUES FROM ('2024-01-01') TO ('2024-04-01');
```

---

## 3. Indexing-Strategien

### Index-Typen in PostgreSQL

| Index-Typ | Anwendungsfall |
|-----------|----------------|
| **B-Tree** (Standard) | Gleichheitsabfragen, Bereichsabfragen (`=`, `<`, `>`, `BETWEEN`) |
| **Hash** | Schnelle Gleichheitsprüfungen bei großen Datenmengen |
| **GiST** | Geospatial Daten, Full-Text Search |
| **GIN** | Array- und JSONB-Spalten, invertierte Indizes |
| **BRIN** | Sequentielle Daten mit natürlicher Ordnung (Logs, Zeitreihen) |

### Index-Empfehlungen für SaaS

```sql
-- Multi-Column Index für häufige kombinierte Abfragen
CREATE INDEX idx_orders_tenant_status 
    ON orders(tenant_id, status, created_at DESC);

-- Partial Index für spezifische Abfragen
CREATE INDEX idx_active_subscriptions 
    ON subscriptions(tenant_id) 
    WHERE status = 'active';

-- Expression Index für berechnete Abfragen
CREATE INDEX idx_users_email_lower 
    ON users(tenant_id, lower(email));

-- Covering Index für Index-Only Scans
CREATE INDEX idx_orders_covering 
    ON orders(tenant_id, created_at DESC) 
    INCLUDE (total_amount, status);
```

### Best Practices

1. **Jeder Foreign Key sollte indiziert sein** – besonders `tenant_id`
2. **Partial Indexes verwenden** wenn nur eine Teilmenge abgefragt wird
3. **Index auf dominante WHERE-Klauseln** erstellen
4. **Nicht zu viele Indizes** – jeder Index verlangsamt INSERT/UPDATE
5. **Regelmäßig mit `EXPLAIN ANALYZE` überprüfen**

```sql
-- Analyse der Indexnutzung
SELECT 
    schemaname,
    tablename,
    indexname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
WHERE schemaname = 'public'
ORDER BY idx_scan ASC;

-- Ungenutzte Indizes identifizieren
SELECT 
    indexrelname,
    idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0
  AND indexrelname NOT LIKE '%pkey%';
```

---

## 4. Backup-Strategien

### PostgreSQL Backup-Methoden

#### 4.1 SQL Dump (pg_dump)

```bash
# Einfacher Dump
pg_dump mydb > backup.sql

# Komprimierter Dump
pg_dump mydb | gzip > backup.sql.gz

# Custom Format (parallel restore-fähig)
pg_dump -Fc mydb > backup.dump

# Parallel Backup (für große Datenbanken)
pg_dump -j 4 -F d -f backup.dir mydb
```

#### 4.2 File System Level Backup

```bash
# Annahme: Datenbank ist gestoppt oder mit pg_start_backup
tar -cf backup.tar /var/lib/postgresql/data

# Mit laufender Datenbank (mit WAL archiving aktiviert)
pg_start_backup('label')
tar -cf backup.tar /var/lib/postgresql/data
pg_stop_backup()
```

#### 4.3 Continuous Archiving (PITR) - Empfohlen für Produktion

```bash
# postgresql.conf Einstellungen
wal_level = replica
archive_mode = on
archive_command = 'test ! -f /mnt/backup/%f && cp %p /mnt/backup/%f'
archive_timeout = 300  # 5 Minuten
```

**Point-in-Time Recovery (PITR):**

```bash
# Basis-Backup erstellen
pg_basebackup -h localhost -D /backup/base -P -U replication

# Wiederherstellung zu einem bestimmten Zeitpunkt
# recovery.conf konfigurieren:
restore_command = 'cp /archive/%f %p'
recovery_target_time = '2024-01-15 10:00:00'
```

### Backup-Strategie für SaaS

| Backup-Typ | Häufigkeit | Retention | Zweck |
|------------|------------|-----------|-------|
| **SQL Dump (pg_dump)** | Täglich | 7 Tage | Schnelle Wiederherstellung |
| **WAL Archiving** | Kontinuierlich | 30 Tage | Point-in-Time Recovery |
| **Base Backup** | Wöchentlich | 4 Wochen | Disaster Recovery |
| **Offsite Backup** | Täglich | 90 Tage | Schutz vor Standortverlust |

### MySQL Backup-Strategien

```bash
# MySQL Dump
mysqldump --single-transaction --routines --triggers dbname > backup.sql

# Mit Komprimierung
mysqldump --single-transaction dbname | gzip > backup.sql.gz

# Incremental Backup mit binlog
mysqlbinlog --stop-datetime='2024-01-15 10:00:00' binlog.000001 > increment.sql
```

---

## 5. PostgreSQL vs MySQL für Startups

### Vergleich

| Kriterium | PostgreSQL | MySQL |
|-----------|-----------|-------|
| **ACID-Compliance** | Vollständig | Mit InnoDB |
| **JSON-Support** | Hervorragend (JSONB mit Indexen) | Moderat (JSON-Datentyp) |
| **Full-Text Search** | Integriert (tsvector) | Vorhanden, aber einfacher |
| **Geospatial** | PostGIS Extension | MySQL Spatial Extensions |
| **Concurrency** | MVCC ohne Read Locks | Row-level locking |
| **Extensibility** | Stark (Extensions, eigene Typen) | Begrenzt |
| **Lernkurve** | Steiler | Flacher |
| **Performance bei Read-Heavy** | Gut | Sehr gut (MyISAM Option) |
| **Complex Queries** | Hervorragend (Window Functions, CTEs) | Eingeschränkt (ältere Versionen) |

### PostgreSQL - Vorteile für SaaS

1. **Row-Level Security (RLS)** – Eingebaute Multi-Tenant-Isolation
2. **JSONB** – Flexible Datenstrukturen ohne Schema-Änderungen
3. **PostGIS** – Für standortbasierte Services
4. **Konsistente API** – Window Functions, Common Table Expressions (CTEs)
5. **Bessere Typ-Sicherheit** – Domains, Range Types, Arrays

```sql
-- PostgreSQL JSONB Example
CREATE TABLE events (
    id UUID PRIMARY KEY,
    tenant_id UUID NOT NULL,
    payload JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);

-- GIN Index auf JSONB für schnelle Abfragen
CREATE INDEX idx_events_payload ON events USING GIN (payload);

-- Abfrage mit JSONB
SELECT * FROM events 
WHERE payload @> '{"action": "signup"}'::jsonb
  AND tenant_id = 'specific-tenant';
```

### MySQL - Vorteile für SaaS

1. **Breitere Hosting-Unterstützung** – Fast jeder Hoster bietet MySQL
2. **Einfachere Administration** – Weniger Know-how erforderlich
3. **MySQL HeatWave** – Oracle's cloud-optimized Version mit Analytics
4. **WordPress/LAMP Stack** – Beste Integration
5. **Performance bei einfachen CRUD-Operationen** – Schnell bei einfachen Queries

### Empfehlungen nach Startup-Phase

| Phase | Empfehlung | Begründung |
|-------|-----------|------------|
| **Early Stage** | MySQL | Einfacher, mehr Hosting-Optionen, günstiger |
| **Growth** | PostgreSQL | Bessere Skalierung, komplexere Features |
| **Scale** | PostgreSQL mit Read Replicas | Für Multi-Tenant Reporting |
| **Enterprise** | PostgreSQL mit Partitionierung | Für große Datenmengen pro Tenant |

### Migrationspfad

```bash
# MySQL zu PostgreSQL mit pgloader
pgloader mysql://user:pass@localhost/mydb postgresql://user:pass@localhost/mydb
```

---

## Zusammenfassung

### Für die meisten SaaS-Startups empfohlen:

1. **Datenbank**: PostgreSQL (wegen RLS, JSONB, besseren Features)
2. **Multi-Tenancy**: Shared Schema mit `tenant_id` und Row-Level Security
3. **Indexing**: B-Tree für Standardabfragen, Partial Indexes für spezifische Fälle
4. **Backup**: Kombination aus pg_dump (täglich) + WAL Archiving (kontinuierlich)
5. **Monitoring**: Regelmäßige Index-Analysen mit `pg_stat_user_indexes`

### Ressourcen

- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [PostgreSQL Schema Design](https://www.postgresql.org/docs/current/ddl-schemas.html)
- [PostgreSQL Indexes](https://www.postgresql.org/docs/current/indexes.html)
- [PostgreSQL Backup](https://www.postgresql.org/docs/current/backup.html)
- [MySQL Documentation](https://dev.mysql.com/doc/)
