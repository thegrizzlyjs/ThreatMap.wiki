# Export Contracts and Data Models
Relevant source files
- [pipeline/exportation.py](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/exportation.py)
- [schemas/feed.schema.json](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/schemas/feed.schema.json)
- [schemas/incidents.schema.json](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/schemas/incidents.schema.json)
- [schemas/stats.schema.json](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/schemas/stats.schema.json)

## Purpose and Scope

The export contract layer is responsible for translating the internal, normalized SQLite pivot store records into standardized, public-facing JSON artifacts. These static files—specifically `incidents.geojson`, `stats.json`, and `feed.json`—serve as the public API and data distribution mechanism for ThreatMap [pipeline/exportation.py1-5](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/exportation.py#L1-L5)

To ensure strict compliance with privacy regulations, editorial policy, and defensive data practices, the export subsystem applies strict filtering: it strips raw source text, redacts personal data, and caps geographic precision at the commune level (`L1`/`L2`) [pipeline/exportation.py3-5](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/exportation.py#L3-L5)

[Flowchart Diagram]

Sources: `pipeline/exportation.py:1-180`, `schemas/incidents.schema.json:257-275`, `schemas/stats.schema.json:221-228`, `schemas/feed.schema.json:1-50`

---

## 4.1. JSON Schemas

The structural contracts for all public exports are formally defined as standalone JSON Schema files located in the `schemas/` directory. These schemas govern data consumers and provide the validation baseline against which generated files are tested.

- **`incidents.schema.json`**: Defines the `CollectionIncidents` FeatureCollection structure, requiring GeoJSON `Feature` objects with `GeometriePoint` coordinates and `ProprietesIncident` metadata attributes [schemas/incidents.schema.json1-275](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/schemas/incidents.schema.json#L1-L275)
- **`stats.schema.json`**: Defines the `Statistiques` aggregate structure, including departmental tension metrics (`ResumeDepartement`), threat actor trends (`ActeurMenaceExport`), critical alerts, and source freshness indicators (`FraicheurSource`) [schemas/stats.schema.json1-228](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/schemas/stats.schema.json#L1-L228)
- **`feed.schema.json`**: Defines the `Flux` composite model combining recent incident properties, actively exploited vulnerabilities (`Vulnerabilite`), and security advisories (`AvisSecurite`) [schemas/feed.schema.json1-269](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/schemas/feed.schema.json#L1-L269)

For deep technical details on schema definitions, field enums, precision levels, and validation rules, see the child page [JSON Schemas](/thegrizzlyjs/ThreatMap/4.1-json-schemas).

Sources: `schemas/incidents.schema.json:1-275`, `schemas/stats.schema.json:1-228`, `schemas/feed.schema.json:1-269`

---

## 4.2. Pydantic Export Models and Validation

The programmatic representation of export contracts is implemented using Pydantic models in `pipeline/modeles_export.py`, which mirror and generate the JSON schemas. The `construire_exports()` function orchestrates the aggregation of database entities into these Pydantic structures [pipeline/exportation.py121-180](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/exportation.py#L121-L180)

[Flowchart Diagram]

Following model instantiation, the export validation pipeline (`valider_exports`) guarantees deterministic serialization, strict adherence to field constraints, and complete absence of unauthorized telemetry or raw text fields before writing output files to disk [pipeline/exportation.py121-180](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pipeline/exportation.py#L121-L180)

For detailed information regarding model classes, validation logic, and determinism guarantees, see the child page [Pydantic Export Models and Validation](/thegrizzlyjs/ThreatMap/4.2-pydantic-export-models-and-validation).

Sources: `pipeline/exportation.py:121-180`, `schemas/incidents.schema.json:1-275`, `schemas/stats.schema.json:1-228`, `schemas/feed.schema.json:1-269`