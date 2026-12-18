[Home](Home) · [Getting Started](Getting-Started) · [Science and Argus](Science-and-Argus)

## Engineering / Entwicklung

| Area | Entry point |
|---|---|
| Data processing and astronomy | [scanner/](https://github.com/Voyeger12/gaia-scanner/tree/main/scanner) |
| Transformer training and inference | [argus/](https://github.com/Voyeger12/gaia-scanner/tree/main/argus) |
| FastAPI and frontend | [webapp/](https://github.com/Voyeger12/gaia-scanner/tree/main/webapp) |
| Configuration | [konfiguration/](https://github.com/Voyeger12/gaia-scanner/tree/main/konfiguration) |
| Tests and verification | [tests/](https://github.com/Voyeger12/gaia-scanner/tree/main/tests) |

The versioned [technical documentation](https://github.com/Voyeger12/gaia-scanner/blob/main/docs/technik.md) is the authoritative reference. The Wiki is a navigation and onboarding layer, not a second implementation specification.

### Contribution workflow

1. Discuss exploratory ideas in Discussions first; use Issues for reproducible bugs or actionable work.
2. Follow [CONTRIBUTING.md](https://github.com/Voyeger12/gaia-scanner/blob/main/CONTRIBUTING.md) and use a separate branch and pull request. The main branch is protected.
3. Run relevant automated tests. For scientific changes, keep the baseline, data selection, uncertainty and evaluation procedure explicit. Test failures should be diagnosed rather than hidden by relaxed assertions.
4. Check the user interface for visual or interaction changes and document measured performance on the stated hardware.

### Research and citation

For research discussion, include release/commit, catalogue, source IDs, selection criteria, comparison baseline, uncertainty and alternative explanations. Do not treat exploratory observations as confirmed discoveries. Cite the software version and the relevant underlying catalogues; see the [citation information](https://github.com/Voyeger12/gaia-scanner/blob/main/CITATION.cff) and [data-source references](https://github.com/Voyeger12/gaia-scanner/blob/main/README.md#datenquellen).

### Community

- [Discussions](https://github.com/Voyeger12/gaia-scanner/discussions): questions, ideas and reproducible observations.
- [Issues](https://github.com/Voyeger12/gaia-scanner/issues/new/choose): actionable bug reports and requests.
- [Code of Conduct](https://github.com/Voyeger12/gaia-scanner/blob/main/CODE_OF_CONDUCT.md): respectful, constructive collaboration.
- [Security policy](https://github.com/Voyeger12/gaia-scanner/blob/main/SECURITY.md): report suspected vulnerabilities privately through the repository's security reporting feature, not in public discussions.

**Deutsch:** Beiträge sind auf Deutsch und Englisch willkommen. Bitte konkrete Schritte, Versionen und Messwerte nennen, aber keine Zugangsdaten, privaten Daten oder ungeprüften Sicherheitsdetails veröffentlichen.