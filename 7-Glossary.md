# Glossary
Relevant source files
- [README.md](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/README.md?plain=1)
- [pipeline/__main__.py](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/__main__.py)
- [pipeline/rendu_web.py](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/rendu_web.py)
- [schemas/feed.schema.json](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/schemas/feed.schema.json)
- [schemas/incidents.schema.json](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/schemas/incidents.schema.json)
- [schemas/stats.schema.json](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/schemas/stats.schema.json)

## Purpose and Scope

This page provides a comprehensive technical reference for French-language code identifiers, architectural constructs, and domain-specific terminology used throughout the ThreatMap codebase. It bridges natural language concepts with precise code symbols, data structures, and database schemas implemented across the Python backend pipeline and static export engines.

---

## 1. Core Architecture and Storage Terms

### Depot (`Depot`)

The primary data access repository class encapsulating all SQLite database interactions, including insertion of raw payloads, retrieval of records, audit logging, and exclusion management [README.md51](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/README.md?plain=1#L51-L51) It acts as the persistence boundary between raw ingested OSINT feeds and downstream consolidation logic.

### Collecteur (`Collecteur`)

The abstract base class and protocol defining uniform ingestion behavior across all OSINT and institutional security feeds (e.g., CERT-FR, CISA KEV, Ransomware.live) [pipeline/__main__.py18](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/__main__.py#L18-L18) Concrete collectors implement asynchronous fetching, rate-limiting, and normalization into standard internal dataclasses.

### WAL (Write-Ahead Logging)

The SQLite journal mode enabled on database connections (`PRAGMA journal_mode=WAL`) to support high-concurrency read operations during pipeline execution and web server queries while maintaining ACID guarantees [README.md51](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/README.md?plain=1#L51-L51)

[Flowchart Diagram]

*Diagram 1: Bridging storage and ingestion terminology to core Python and database classes.*

Sources: `README.md:44-51`, `pipeline/__main__.py:18`

---

## 2. Data Models and Export Entities

### Flux (`Flux`)

The export data contract representing aggregated threat feeds, security advisories, and active vulnerabilities published as structured static JSON artifacts (`feed.json`) [schemas/feed.schema.json1](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/schemas/feed.schema.json#L1-L1)

### Avis (`Avis` / `AvisSecurite`)

An institutional security bulletin or alert snippet extracted from trusted authorities (such as CERT-FR or ENISA), containing metadata, publication dates, excerpts, and associated CVE identifiers without storing full proprietary text payloads [schemas/feed.schema.json3-56](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/schemas/feed.schema.json#L3-L56)

### Modeles d'Export (`modeles_export`)

The Pydantic v2 validation layer defining strict schema constraints for generated JSON outputs (`incidents.geojson`, `stats.json`, `feed.json`) ensuring downstream deterministic verification [README.md48](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/README.md?plain=1#L48-L48)

[Flowchart Diagram]

*Diagram 2: Mapping export constructs to Pydantic modules.*

Sources: `README.md:48`, `schemas/feed.schema.json:1-56`, `pipeline/modeles_export.py:22-27`

---

## 3. Spatial Resolution and Precision

### Location Precision Levels (`L1` - `L4`)

Granular geospatial classification tags assigned to resolved incidents indicating the exactness of territorial attribution:

- **`L1`**: National or regional level precision.
- **`L2`**: Department-level precision (e.g., département code such as `75` or `2A`) [pipeline/rendu_web.py184](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/rendu_web.py#L184-L184)
- **`L3`**: Commune-level precision (matched against IGN administrative boundaries).
- **`L4`**: Exact point or street-level precision coordinate pairing.

### SIRENE / NAF

Official French national enterprise registries and economic activity classification systems utilized during organization resolution:

- **`SIRENE`**: The official directory of legal entities used to match victim organization names to verified administrative identifiers (`siren` field) [schemas/incidents.schema.json142](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/schemas/incidents.schema.json#L142-L142)
- **`NAF` (Nomenclature d'Activités Française)**: Sector classification codes used to group organizations by industrial or commercial activity sectors (`naf_section`) [schemas/incidents.schema.json131](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/schemas/incidents.schema.json#L131-L131)

Sources: `schemas/incidents.schema.json:131-190`, `pipeline/rendu_web.py:178-186`

---

## 4. Analytical and Threat Indicators

### Tension Index (`index de tension`)

A computed statistical metric evaluating the anomaly score and active threat density within a specific French administrative department, categorizing departmental status into normal, warning, or critical thresholds (`ResumeDepartement`) [schemas/stats.schema.json172-218](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/schemas/stats.schema.json#L172-L218)

### OSINT Sources (`sources_valides`)

A vetted registry of public intelligence feeds defined by editorial policy and validated via gating mechanisms (`SOURCES.md`, `est_source_validee`) that guarantees data provenance before pipeline processing [README.md33-38](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/README.md?plain=1#L33-L38)

Sources: `README.md:33-38`, `schemas/stats.schema.json:172-218`