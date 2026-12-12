# Development, Testing and CI
Relevant source files
- [.github/workflows/ci.yml](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/.github/workflows/ci.yml)
- [.github/workflows/codeql.yml](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/.github/workflows/codeql.yml)
- [.gitignore](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/.gitignore)
- [CONTRIBUTING.md](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/CONTRIBUTING.md?plain=1)

The purpose of this page is to provide a high-level overview of the quality gates, test suites, and repository tooling implemented for ThreatMap. Ensuring code quality, strict typing, and high test coverage is mandatory given the OSINT nature of the project and its adherence to strict validation policies.

For detailed information on specific sub-topics, please refer to the child pages:

- [Test Suite Organization](/thegrizzlyjs/ThreatMap/6.1-test-suite-organization)
- [CI/CD Pipelines and Security Scanning](/thegrizzlyjs/ThreatMap/6.2-cicd-pipelines-and-security-scanning)
- [Tooling, Dependencies and IDE Config](/thegrizzlyjs/ThreatMap/6.3-tooling-dependencies-and-ide-config)

---

## 6.1 Test Suite Organization

The test suite of ThreatMap is structured to validate all functional modules—ranging from collectors and enrichment to export contracts and web rendering—without ever executing real network requests during standard test runs. Fixture JSON payloads simulate live feeds locally, ensuring deterministic and isolated test execution.

For details on test layout, conftest fixtures, key test modules per subsystem, and coverage thresholds, see [Test Suite Organization](/thegrizzlyjs/ThreatMap/6.1-test-suite-organization).

Sources:

- [.github/workflows/ci.yml43-44](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/.github/workflows/ci.yml#L43-L44)
- [CONTRIBUTING.md14](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/CONTRIBUTING.md?plain=1#L14-L14)

---

## 6.2 CI/CD Pipelines and Security Scanning

Continuous integration is enforced via GitHub Actions workflows. The main quality gate (`validation-qualite`) runs environment setup, dependency synchronization, static analysis, strict type checking, and test coverage verification (`--cov-fail-under=85`). Additional workflows handle security analysis such as CodeQL.

[Flowchart Diagram]

*Figure 1: CI Pipeline and Quality Gates execution flow.*

For details on the CI jobs, security scanning configuration, dependabot, and repository policies, see [CI/CD Pipelines and Security Scanning](/thegrizzlyjs/ThreatMap/6.2-cicd-pipelines-and-security-scanning).

Sources:

- [.github/workflows/ci.yml1-44](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/.github/workflows/ci.yml#L1-L44)
- [.github/workflows/codeql.yml1-42](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/.github/workflows/codeql.yml#L1-L42)

---

## 6.3 Tooling, Dependencies and IDE Config

ThreatMap relies on modern Python packaging and tooling standards managed via `uv`, with dependencies strictly locked in `uv.lock`. Development tasks are streamlined through a `Makefile`, while tool configurations (Ruff, Mypy, Pytest) are consolidated within `pyproject.toml`. IDE configurations and contributor guidelines (`AGENTS.md`, `CONTRIBUTING.md`) maintain uniformity across contributor environments.

[Flowchart Diagram]

*Figure 2: Development tooling and configuration stack.*

For details on tool configurations, dependency pinning strategies, and IDE setups, see [Tooling, Dependencies and IDE Config](/thegrizzlyjs/ThreatMap/6.3-tooling-dependencies-and-ide-config).

Sources:

- [CONTRIBUTING.md25-29](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/CONTRIBUTING.md?plain=1#L25-L29)
- [.github/workflows/ci.yml31-41](https://github.com/thegrizzlyjs/ThreatMap/blob/cd058842/.github/workflows/ci.yml#L31-L41)