# Pipeline Architecture
Relevant source files
- [pipeline/__main__.py](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/__main__.py)
- [pipeline/lanceur.py](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/lanceur.py)

## Purpose and Scope

This page provides a high-level overview of the ThreatMap data processing pipeline, which is responsible for ingesting threat intelligence feeds, enriching records with French administrative and corporate data, consolidating them into structured domain objects, and exporting validated artifacts.

The pipeline operates via a command-line interface (`python -m pipeline`) orchestrated asynchronously, leveraging an SQLite pivot store for persistence. As a parent page, this document outlines the end-to-end pipeline architecture and links to detailed child pages for each subsystem.

Sources: [`pipeline/__main__.py:1-69`]()

---

## High-Level Pipeline Flow

The ThreatMap processing model follows a four-stage pipeline pattern: **Ingest** (collecting raw OSINT and advisory feeds), **Enrich** (resolving company identities via SIRENE and geocoding via IGN), **Consolidate** (building deduplicated incidents, vulnerabilities, and advisories), and **Export** (validating and writing static GeoJSON/JSON artifacts for the presentation layer).

[Flowchart Diagram]

*Figure 1: End-to-end pipeline architecture showing data flow from ingestion through enrichment and consolidation to export.*

Sources: [`pipeline/__main__.py:73-118]()`, [`pipeline/lanceur.py:25-57`]()

---

## Pipeline Subsystems

### 2.1 CLI Entrypoint and Orchestration

The command-line interface is defined in `pipeline/__main__.py` and orchestrated through `pipeline/lanceur.py`. It exposes subcommands such as `migrer`, `collecter`, `construire-incidents`, `exporter`, and `valider-exportations`. Concurrency is managed via `asyncio.Semaphore` in `executer_collecteurs()`, and real-time Prometheus metrics can be exposed via an optional metrics port.

For details, see [CLI Entrypoint and Orchestration](/thegrizzlyjs/ThreatMap/2.1-cli-entrypoint-and-orchestration).

Sources: [`pipeline/__main__.py:121-171`](), [`pipeline/lanceur.py:25-135`]()

### 2.2 Collectors

The ingestion layer uses a modular collector framework built around the `Collecteur` protocol. It includes robust HTTP retry/backoff mechanisms (`ClientHttp`), local caching, and concrete feed implementations for ransomware claims, vulnerabilities, and advisories.

[Flowchart Diagram]

*Figure 2: Collector framework and concrete feed bindings.*

For details, see [Collectors](/thegrizzlyjs/ThreatMap/2.2-collectors).

Sources: [`pipeline/__main__.py:73-96`]()

### 2.3 Enrichment and Correlation

Raw incident data is normalized and correlated against official French datasets. The `ResouteurOrganisations` combines the `RepertoireEntreprises` (SIRENE/NAF resolution) and `GeocodeurCommunes` (IGN commune geocoding) to assign precise location levels (L1–L4) and compute department tension indices.

For details, see [Enrichment and Correlation](/thegrizzlyjs/ThreatMap/2.3-enrichment-and-correlation).

Sources: [`pipeline/__main__.py:43-51`]()

### 2.4 Incident, Vulnerability and Advisory Building

Consolidation logic groups raw feed items into canonical domain models. Functions such as `construire_incidents`, `construire_vulnerabilites`, and `construire_avis` apply deduplication rules, determine statuses, and map relationships between CVEs, advisories, and victimized organizations.

For details, see [Incident, Vulnerability and Advisory Building](/thegrizzlyjs/ThreatMap/2.4-incident-vulnerability-and-advisory-building).

Sources: [`pipeline/__main__.py:55-57`](), [`pipeline/__main__.py:67-68`]()

### 2.5 Compliance, Security and Observability

To adhere to privacy and operational constraints, the pipeline incorporates GDPR filtering, an exclusion/allowlist engine, HMAC pseudonymization (`SecuriteDonnees`), an audit trail, structured logging, and Prometheus metrics (`METRIQUES`).

For details, see [Compliance, Security and Observability](/thegrizzlyjs/ThreatMap/2.5-compliance-security-and-observability).

Sources: [`pipeline/__main__.py:58-61`]()