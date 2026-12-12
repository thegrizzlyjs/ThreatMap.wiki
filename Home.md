# Overview
Relevant source files
- [README.md](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/README.md?plain=1)
- [SOURCES.md](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/SOURCES.md?plain=1)
- [pyproject.toml](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pyproject.toml)

ThreatMap is an open-source intelligence (OSINT) platform designed for the geospatial and sector-based visualization of claimed cyber incidents, actively exploited vulnerabilities, and institutional security advisories targeting organizations in France [README.md1-3](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/README.md?plain=1#L1-L3) It addresses the fragmentation of threat intelligence by offering transparent territorial and sector-specific visibility for researchers, journalists, and defenders without financial or registration barriers [README.md9-11](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/README.md?plain=1#L9-L11)

---

## High-Level Architecture

The platform operates on a robust, asynchronous Python pipeline that ingests, enriches, and consolidates multi-source feeds into a local SQLite pivot database, subsequently rendered into a static and dynamic server-rendered interface [README.md44-57](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/README.md?plain=1#L44-L57)

[Flowchart Diagram]

*Figure 1: High-level data flow from OSINT ingestion to server-rendered presentation.*

Sources: `README.md:44-57`, `pyproject.toml:1-16`

---

## Core Principles and Technology Stack

ThreatMap relies on a modern, typed Python stack emphasizing defensive utility, privacy, and performance [README.md15-20](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/README.md?plain=1#L15-L20) Key architectural choices include:

- **Zero Client-Side JavaScript:** The user interface is built entirely with semantic HTML5 and CSS3, relying on server-side rendering and URL query parameters for multi-criteria filtering [README.md29](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/README.md?plain=1#L29-L29)
- **Strict Typing and Quality Gates:** Developed under strict type checking (`mypy --strict`) and linting rules (`ruff`), backed by a comprehensive test suite (`pytest`) enforcing strict coverage thresholds [README.md48-68](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/README.md?plain=1#L48-L68)[pyproject.toml27-52](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/pyproject.toml#L27-L52).
- **Privacy by Design:** No personal or leaked data is collected or indexed [README.md17](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/README.md?plain=1#L17-L17) The platform strictly distinguishes between verified institutional advisories and unverified extortion claims [README.md35-37](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/README.md?plain=1#L35-L37)

Sources: `README.md:15-30`, `pyproject.toml:1-56`

---

## Child Pages and Documentation Structure

This documentation is organized into child pages covering specific subsystems in detail:

- **[Getting Started & Configuration](/thegrizzlyjs/ThreatMap/1.1-getting-started-and-configuration)** — Covers installation using `uv`, `Makefile` targets, environment configuration (`.env.example`), setting parameters, running the pipeline locally (including offline demo mode), and launching the web application.
- **[Data Sources and Editorial Policy](/thegrizzlyjs/ThreatMap/1.2-data-sources-and-editorial-policy)** — Covers the validated source registry (`SOURCES.md`), code-level source gating (`pipeline/sources.py`), institutional disclaimers, the claimed-versus-confirmed editorial policy, and the right-of-reply/exclusion process.

Sources: `README.md:59-68`, `SOURCES.md:1-57`