# Beijing Air-Quality & Field Dispatch Decision Tool

Live decision-support tool for the **Head of Environmental Compliance & Field Operations** to prioritise daily 07:30 CST mobile dust-suppression and inspection dispatches across 12 Beijing districts.

- **Live Tool:** https://alejandraespmed.github.io/beijing-air-decision-tool/
- **Architecture:** Static GitHub Pages frontend (`index.html` + `summary.json`) reading a published Google Sheet CSV and live Open-Meteo feeds at query time, with deterministic policy scoring in JavaScript and a server-side Cloudflare Worker proxy for AI explanations.
- **Security:** No API keys or secrets are stored in this repository or in `index.html`.

## Data Sources & Licences
- **Historical Baseline:** [UCI Beijing Multi-Site Air Quality Data Set](https://archive.ics.uci.edu/dataset/501/beijing+multi+site+air+quality+data) (420,768 raw / 412,029+ cleaned hourly rows, 2013–2017, **CC BY 4.0**).
- **Live Feeds:** [Open-Meteo Air Quality & Weather Forecast APIs](https://open-meteo.com/) (**CC BY 4.0**, updated hourly, no API key required).
- **Operational Constraints:** Google Sheet of district weights, sensitive sites, team limits, and rehearsal overrides (fictional operational figures).
