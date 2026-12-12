# Storage Layer
Relevant source files
- [pipeline/securite.py](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/securite.py)
- [pipeline/stockage/__init__.py](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/stockage/__init__.py)
- [pipeline/stockage/base_donnees.py](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/stockage/base_donnees.py)
- [pipeline/stockage/depot.py](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/stockage/depot.py)
- [tests/test_exportation.py](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/tests/test_exportation.py)

## Purpose and Scope

The storage layer acts as the persistence backbone for ThreatMap, providing a robust SQLite-based pivot store. It manages raw ingested elements, resolved organizational entities, consolidated cyber incidents, vulnerabilities, security advisories, and an append-only audit trail. The storage architecture is encapsulated entirely within the `pipeline/stockage/` package, ensuring clean separation between domain logic and database operations [pipeline/stockage/depot.py1-4](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/stockage/depot.py#L1-L4)

This page provides a high-level overview of the database connection tuning, schema migrations, and repository access patterns. For detailed technical specifications, refer to the child pages:

- [Database Connection and Migrations](/thegrizzlyjs/ThreatMap/3.1-database-connection-and-migrations)
- [Repository (Depot) and Records](/thegrizzlyjs/ThreatMap/3.2-repository-(depot)-and-records)

---

## High-Level Architecture

The storage subsystem initializes through a single entrypoint function, `ouvrir_depot()`, which opens the database connection, executes versioned schema migrations, and instantiates the repository facade [pipeline/stockage/__init__.py27-40](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/stockage/__init__.py#L27-L40)

Diagram: Storage Component Mapping

[Flowchart Diagram]

Sources: `pipeline/stockage/__init__.py:27-40`, `pipeline/stockage/base_donnees.py:17-47`, `pipeline/stockage/depot.py:38-48`

---

## Database Connection and Migrations

SQLite connections are strictly tuned for performance, concurrency, and safety. The `connecter()` function configures Write-Ahead Logging (WAL) mode, sets busy timeouts, enables foreign keys, and tightens memory caches [pipeline/stockage/base_donnees.py17-47](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/stockage/base_donnees.py#L17-L47)

Schema evolution is governed by `MoteurMigration`, which reads numbered SQL scripts from the migrations directory, verifies cryptographic checksums, and applies pending updates sequentially inside immediate transactions [pipeline/stockage/base_donnees.py168-172](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/stockage/base_donnees.py#L168-L172)

For full details on connection PRAGMAs, WAL checkpointing, checksum validation, and lock-retry wrappers, see [Database Connection and Migrations](/thegrizzlyjs/ThreatMap/3.1-database-connection-and-migrations).

Sources: `pipeline/stockage/base_donnees.py:17-47`, `pipeline/stockage/base_donnees.py:168-172`

---

## Repository (Depot) and Records

The `Depot` class is the sole module authorized to execute SQL statements against the database [pipeline/stockage/depot.py1-4](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/stockage/depot.py#L1-L4) It exposes a comprehensive API for persisting organizations, raw elements, incidents, vulnerabilities, and advisories.

Transactions are managed safely via `Depot.transaction()`, which initiates an `BEGIN IMMEDIATE` transaction at the root level or creates nested savepoints to prevent deadlocks under concurrent access [pipeline/stockage/depot.py55-90](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/stockage/depot.py#L55-L90) Additionally, `Depot` records all sensitive or administrative operations into an append-only audit log via `ajouter_evenement_audit()`[pipeline/stockage/depot.py95-125](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/stockage/depot.py#L95-L125)

Diagram: Transaction and Concurrency Flow

[Flowchart Diagram]

Sources: `pipeline/stockage/depot.py:49-90`, `pipeline/stockage/base_donnees.py:16-16`

For detailed information on the repository methods, typed dataclass records, exclusion tables, and audit trail mechanics, see [Repository (Depot) and Records](/thegrizzlyjs/ThreatMap/3.2-repository-(depot)-and-records).

Sources: `pipeline/stockage/depot.py:38-125`