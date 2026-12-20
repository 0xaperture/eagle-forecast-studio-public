# Architecture — v1.1.6 baseline

Windows-hosted Python/Streamlit application with local CSV and JSON persistence, pandas statistical processing, Plotly visualizations and Pillow social graphics. This is a conceptual architecture derived from the current package, not a deployment specification.

```mermaid
flowchart TB
    subgraph Local workstation
      UI[Streamlit Home and research workspaces]
      E[Forecast and photography engine]
      S[(Local historical data and cached evidence)]
      C[Independent collection process]
      P[Report and graphic export]
      UI --> E
      S --> E
      C --> S
      E --> P
    end
    X[External public data providers] --> C
    E -. optional selected report context .-> AI[External AI service]
    AI -. interpretation .-> UI
    P --> H[Human review before sharing]
```

## Design decisions

- Local question submission does not launch a collector or require saving preferences or reports.
- Independent manual or scheduled collection uses freshness policies and retry cooldowns; cached evidence can survive provider failures.
- Statistical caches are keyed by input fingerprints. A cold adaptive cache can cause a labeled persistence fallback in local mode.
- Calibrated confidence and paid AI research are deferred in local mode. The independent collector does not issue AI reports or automatically refine the visible result.
- Source details and graphic generation are on demand. Local diagnostics record timing on a best-effort basis.

## Boundaries and limitations

External observations are untrusted evidence, not instructions. Supplemental sightings do not automatically modify statistical forecasts. AI output requires human review. Optional API credentials should remain private. Local data migration is still manual; concurrent manual imports and collection should be avoided. File-lock handling is not a comprehensive transaction system. Live provider availability and Windows end-to-end latency vary; no production SLA is claimed.
