# Eagle Forecast Studio architecture · v2.0.2

The Windows application runs a local Python and Streamlit workspace. Users review historical inputs, choose a target week and compare model outputs before planning a trip.

```mermaid
flowchart TD
 A[USACE reports and CSV files] --> B[Preview counts and resolve conflicts]
 B --> C[(Local survey history)]
 C --> D[Forecast models]
 C --> E[Historical evaluation]
 E --> F[Empirical intervals]
 D --> G[Target outlook]
 F --> G
 G --> H[Photography planning]
 I[Weather and travel preferences] --> H
 H --> J[Trip analysis and saved snapshots]
 G --> K[Optional AI interpretation]
```

## Import and recovery

The importer compares records by dam and survey date. The user reviews the preview and chooses whether to replace conflicting reported counts. Confirmed imports retain backups and source reports locally. A missing value cannot replace a reported count.

## Analysis and external services

The seasonal and recent-activity models use survey history. Environmental experiments draw on separate weather, river and climate records. The photography workspace can request daylight weather for nearby dates. An unavailable forecast leaves a gap in the evidence.

Optional AI interpretation sends a summary and question to an external service when requested. The statistical forecast is computed separately. Review exported material before sharing, especially location fields and travel plans.

See [methodology](../research/METHODOLOGY.md) and [data limitations](../docs/DATA_SOURCES.md).
