# Eagle Forecast Studio

![0xaperture — Curiosity. Engineered.](assets/brand.png)

**A research-driven decision-support system for bald eagle photography along the Mississippi River.**

![Status](https://img.shields.io/badge/status-experimental-91AA90) ![Baseline](https://img.shields.io/badge/baseline-v1.1.6-343D38) ![Platform](https://img.shields.io/badge/platform-Windows-343D38)

## Why I built it

I wanted a better way to decide when and where to go for eagle photography. Rather than rely solely on seasonal expectations or scattered sighting reports, I built a tool that brings historical surveys, recent activity, environmental research and photography planning into one workflow.

The goal is not to predict nature perfectly. It is to make better-informed decisions about where to spend my time in the field.

## Implemented in v1.1.6

- Ranks likely eagle activity across Mississippi River Locks and Dams 11–22.
- Compares seasonal, persistence, momentum and adaptive ensemble forecasts.
- Evaluates weather, river flow, upstream freezing and climate indicators as research predictors.
- Supports historical backtesting, empirical uncertainty intervals and photography planning.
- Separates official survey counts, supplemental sightings and forecast estimates.
- Tracks data freshness and source failures, retaining available cached evidence.
- Provides local-first answers, independent intelligence collection, optional AI interpretation and branded report exports.

## Example output

<img src="assets/forecast-example.png" alt="Example branded forecast export with approximate eagle counts" width="480">

Archived export preview from an earlier build in the current release lineage; not a live forecast or verified sightings. The current application retains this graphic design.

## How it works

```mermaid
flowchart LR
    A[Public data sources] --> B[Independent collector]
    B --> C[(Local data and cache)]
    C --> D[Forecast and research engine]
    D --> E[Photography decision support]
    E --> F[Reports and social graphics]
    D --> G[Optional AI interpretation]
```

The interactive Home workflow uses local evidence and does not wait for provider requests. Collection runs separately; the user recalculates after updates. Local answers are preliminary and defer calibrated confidence. AI interpretation is optional and does not change the statistical forecast.

## Research highlights

An earlier expanded historical evaluation found a one-week top-three hotspot overlap of **59.18%** for persistence versus **48.07%** for the seasonal baseline. These are retrospective research results, not a guarantee of future accuracy or a new v1.1.6 benchmark. See [validation](research/VALIDATION.md) for definitions and limitations.

## Explore the project

| Document | Contents |
|---|---|
| [Architecture](architecture/OVERVIEW.md) | Local-first design, collection and trust boundaries |
| [Workflow](docs/WORKFLOW.md) | From a question to a photography decision |
| [Data sources](docs/DATA_SOURCES.md) | Providers and evidence limitations |
| [Methodology](research/METHODOLOGY.md) | Research design and evaluation metrics |
| [Validation](research/VALIDATION.md) | Earlier historical evaluation snapshot |
| [Sample reports](sample-reports/README.md) | Five synthetic reports covering forecasts, validation, sightings and trip planning |
| [Example report](sample-reports/EXAMPLE.md) | Synthetic decision brief |
| [Release history](docs/RELEASES.md) | Current release lineage |
| [Roadmap](docs/ROADMAP.md) | Planned stability and usability improvements |

## Project status

The current working baseline is v1.1.6 of the Eagle Intelligence Studio release lineage. Eagle Forecast Studio is the public-facing project name; the installed application rename is planned for v1.1.7. The original Eagle Forecast Studio v2.x and the newer intelligence lineage use separate version numbering.

This is a personal research project, not a commercial forecasting service. This public repository contains documentation and selected outputs only; the application remains private. No software download or open-source license is provided. See [copyright](COPYRIGHT.md).

Forecasts are experimental. Verify recent sightings, weather and public access before traveling. No affiliation with data providers is implied.

I use AI to assist with development and analysis. I remain responsible for interpreting results and deciding what to publish.

**Sonny Ayran · 0xaperture · Curiosity. Engineered.**
