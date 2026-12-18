[Home](Home) · [Science and Argus](Science-and-Argus) · [Development and Community](Development-and-Community)

## Start here / Einstieg

Try the [interactive online demo](https://voyeger12.github.io/gaia-scanner/demo/) first. The demo contains a selection of real stars; Argus requires the local data package.

### Local installation

Python 3.10+ is required. The frontend is already built.

```bash
git clone https://github.com/Voyeger12/gaia-scanner.git
cd gaia-scanner
```

| Platform | Start |
|---|---|
| Windows | Run `start.bat` |
| Linux / macOS | `bash start.sh` |

Open http://127.0.0.1:8000. In **Galaxy → Data**, select Gaia DR4 and start the catalogue download. It is split into 192 resumable tiles. For Argus, follow the [release instructions](https://github.com/Voyeger12/gaia-scanner/releases/tag/argus-1.0) and extract the application package into `daten/` as described there.

### Exploring the sky

- Search by name or Gaia source ID, select a star, then inspect its measurements and available catalogues.
- Switch on statistical detector layers or Argus rankings. A flagged object is a candidate for investigation, not a confirmed physical discovery.
- Use the timeline, orbit calculations, cluster search and Lasso/HR diagram where applicable.
- Record the catalogue release and source ID when exporting or sharing a result.

### Troubleshooting

| Problem | First check |
|---|---|
| Archive unavailable / HTTP 429 | Wait and resume the download later. |
| No Argus results | Check the release package, local catalogue and assessment eligibility. |
| Name lookup fails | Try the numerical Gaia ID; external archives may be unavailable. |
| Installation fails | Check Python, the platform instructions and the environment. |

Never post passwords or local credential files in support requests.

**Deutsch:** Die vollständige [Installations- und Bedienungsanleitung](https://github.com/Voyeger12/gaia-scanner/blob/main/README.md#quickstart) enthält auch Tastenkürzel, Konfiguration und CLI-Befehle. Fragen auf Deutsch oder Englisch sind willkommen.

[English README](https://github.com/Voyeger12/gaia-scanner/blob/main/docs/README.en.md) · [Ask a question](https://github.com/Voyeger12/gaia-scanner/discussions/categories/q-a)