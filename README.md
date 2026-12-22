# F1 Analytics: Power BI (PBIP + TMDL)
![Best Practice Analyzer](https://github.com/AkhilMittakola153/f1-powerbi-analytics/actions/workflows/bpa.yml/badge.svg)
A Formula 1 analytics report built in Power BI Desktop and stored as a **Power BI Project (PBIP)**, with the semantic model in **TMDL**. That makes every query, measure and visual diffable in Git. It combines the full race history (1950 onwards) from the Jolpica-F1 CSV dump with the current season pulled live from the Jolpica-F1 API.

> Data: [Jolpica-F1](https://github.com/jolpica/jolpica-f1), licensed **CC BY-NC-SA 4.0**. This project is non-commercial.

---

## Report pages

| Page | What it shows |
|---|---|
| **1. Season Overview** | KPI cards (championship leader + team, leader points + gap to P2, races completed of total, different winners + most wins), driver standings table, constructor points in team colours, cumulative points for the top 5 drivers |
| **2. Quali vs Race** | Average qualifying position vs average finish (scatter, drivers with > 4 races), top 10 by average positions gained from quali to finish, detail table |
| **3. Head to Head** | Pick any two drivers: points, wins, average race and quali position, races together, and how often each finished or qualified ahead |

### Screenshots

| Season Overview | Quali vs Race | Head to Head |
|---|---|---|
| ![Season Overview](docs/img/p1-season.png) | ![Quali vs Race](docs/img/p2-quali-vs-race.png) | ![Head to Head](docs/img/p3-head-to-head.png) |

---

## Design

- **Canvas:** 1920 × 1080, with a left filter panel (logo, Season / Round / Locality / Constructor slicers, Clear button) and the content area to the right.
- **Theme:** `theme/F1Dark.json`, imported via *View > Themes > Browse for themes*.

| Role | Colour |
|---|---|
| Page background | `#15151E` |
| Left panel | `#101018` |
| Visual background | `#1F1F2B` |
| Input / table header | `#2A2A38` |
| Border | `#38384A` |
| Accent | `#E10600` |
| Titles / values | `#FFFFFF` |
| Labels / subtitles | `#9A9AA8` |
| Axis / data labels | `#C8C8D0` |

- **Font:** Bahnschrift throughout.
- **Page title:** a blank button whose text comes from a measure, so it follows the season slicer (for example "SEASON OVERVIEW · 2026").
- **Team colours:** the constructor bar chart is coloured from `dim_Constructor[primary_color]` through a `Team Colour` measure (conditional formatting, Field value), with a grey fallback for historic teams that have no colour. Checked against OpenF1's 2026 `team_colour` values: 9 of 11 teams match exactly; Audi and Cadillac differ slightly.
- **Line palette:** neutral colours that don't copy any team's colour, so a driver's line isn't mistaken for another team.

---

## Data sources

| Source | Used for | Notes |
|---|---|---|
| [Jolpica-F1 API](https://api.jolpi.ca/ergast/f1/) | Current season: races, results, sprints, qualifying | Max 100 rows per page, paginated with `limit`/`offset` |
| [Jolpica-F1 CSV dump](https://api.jolpi.ca/data/dumps/download/delayed/?dump_type=csv) | All seasons before the current one | Free, no auth, published 14 days after upload |

Rows from the history files cover `year < CurrentSeason`; the API supplies `CurrentSeason`, so nothing is counted twice.

The history CSVs are stored in `data/history/` and read at refresh time from this repo's raw GitHub URL. `formula_one_lap.csv` (37 MB) is excluded from Git. See `data/history/README.md` for the licence note.

---

## Data model

Star schema: three fact tables share three dimensions (many-to-one, single direction). `DriverA` / `DriverB` are disconnected picker tables for the head-to-head page.

```mermaid
erDiagram
    dim_Race        ||--o{ fact_Results    : RaceKey
    dim_Race        ||--o{ fact_Sprints    : RaceKey
    dim_Race        ||--o{ fact_Qualifying : RaceKey
    dim_Driver      ||--o{ fact_Results    : driverId
    dim_Driver      ||--o{ fact_Sprints    : driverId
    dim_Driver      ||--o{ fact_Qualifying : driverId
    dim_Constructor ||--o{ fact_Results    : constructorId
    dim_Constructor ||--o{ fact_Sprints    : constructorId
    dim_Constructor ||--o{ fact_Qualifying : constructorId
```

| Item | Detail |
|---|---|
| `RaceKey` | `season * 100 + round` (e.g. `202509`) |
| `StatusText` | Text status from the dump (`detail`), else the API status |
| `StatusGroup` | Finished / Lapped / DNF/Other |
| Qualifying | Final position = position in the deepest session reached (Q3 > Q2 > Q1), 2006 onwards |
| `dim_Race` | Includes circuit columns and a `RaceLabel` ("2025 R09 Name") |

### Power Query

| Group | Queries |
|---|---|
| Parameters | `BaseUrl`, `CurrentSeason`, `HistoryUrl` |
| Staging (load off) | `api_Races`, `api_Results`, `api_Sprints`, `api_Qualifying`, `fnHistCsv`, `hist_Results`, `hist_Sprints`, `hist_Qualifying` |
| Model (loaded) | `fact_*`, `dim_*`, `_Measures`, `DriverA`, `DriverB` |

`Web.Contents` always uses `RelativePath` + `Query` (never string-built URLs), so scheduled refresh works in the Power BI Service.

---

## Measures (`_Measures`)

| Area | Measures |
|---|---|
| Core | Races, Entries, Points, Sprint Points, Total Points, Cumulative Points |
| Results | Wins, Podiums, Front Row Starts, DNFs, DNF %, Win %, Avg Finish (excludes DNFs), Positions Gained |
| Qualifying | Poles, Avg Quali Position, Quali Pos Gained, Avg Quali Pos Gained, Avg Grid Drop |
| KPI cards | Leader, Leader Team, Leader Points, Leader Gap, Leader Gap Text, Race Winners, Top Winner Text, Rounds Total, Races Text |
| Head to head | A/B Points, Wins, Race Pos, Quali Pos, Races Together, A/B Ahead in Race, A/B Ahead in Quali |
| UI | Page Title, Team Colour |

---

## Validation

Every result was checked against the API or against Wikipedia.

| Check | Expected | Model |
|---|---|---|
| Hamilton 2019 points | 413 | 413 ✓ |
| Verstappen 2021 total points | 395.5 | 395.5 ✓ |
| Hamilton 2021 total points | 387.5 | 387.5 ✓ |
| Verstappen 2023 total points | 575 | 575 ✓ |
| 2021 poles (Verstappen / Hamilton) | 8 / 8 | 8 / 8 ✓ |
| 2023 Verstappen poles | 13 | 13 ✓ |
| One pole per race | 1 | 1 ✓ |
| 2019 wins, whole field | 21 | 21 ✓ |
| 2026 wins = races completed | 22 = 22 | ✓ |
| 2026 leader vs official standings | Match | ✓ |
| Head to head: Ahead counts sum to Races Together | Equal | ✓ |

Row counts: `hist_Results` 25,873 · `fact_Sprints` 612 · `api_Races` 23 (2026).

---

## Model quality: Best Practice Analyzer

Every push that touches the model runs Tabular Editor 2's Best Practice Analyzer
against the TMDL in GitHub Actions (`.github/workflows/bpa.yml`), using Microsoft's
standard ruleset (`bpa/BPARules.json`). The run **fails on any error-level rule**.

**Status:** 0 errors. Remaining warnings are deliberate:

| Rule | Why it is accepted |
|---|---|
| Floating point: `dim_Race[lat]`, `[long]` | Map coordinates |
| Model should have a date table | Time axis is season and round, not calendar dates |
| Minimize Power Query transformations | Results are assembled by joining the Jolpica dump tables |
| Reduce calculated tables / ensure relationships (`DriverA`, `DriverB`, `_Measures`) | Disconnected head-to-head pickers and the measures table, by design |
| Remove unnecessary measures (text and colour helpers) | Used by report visuals, which BPA cannot see; hidden from the field list |
| Hide fact table columns: `dim_Race[season]`, `[round]` | Slicer and axis fields |
| Relationship columns should be integer | Source keys are Jolpica text IDs |

**Ruleset change:** `INTEGER_FORMATTING` skips measures with no format string
(text measures). Numeric measures without a format are still caught as errors by
"Provide format string for measures".

## Known limitations

- **Qualifying from 2006 only.** Pre-2006 qualifying sessions in the dump are mostly empty, so race grid is used before then.
- **No lap times in qualifying,** so there is no gap-to-pole measure.
- **Poles follow Jolpica data.** Brazil 2021 gives Hamilton P1 (his Friday time) despite his disqualification; the official pole sitter is Bottas. Other similar cases may exist.
- **Head to head simplification:** when both drivers retire, the one who completed more laps counts as ahead.
- **History lags the API by 14 days** (delayed dump).
- **2025 Round 9 has 19 result rows.** Not yet verified whether that is real or a missing row in the dump.
- **Lap data not included** (37 MB file kept out of Git).

---

## Run it yourself

1. Clone the repo.
2. Open `F1Analytics.pbip` in Power BI Desktop.
3. Check the parameters in *Transform data > Manage parameters*:
   - `BaseUrl` = `https://api.jolpi.ca/ergast/f1/`
   - `CurrentSeason` = `2026`
   - `HistoryUrl` = the raw GitHub URL of `data/history/` (the repo must be public)
4. Set the privacy level to **Public** for `api.jolpi.ca` and `raw.githubusercontent.com`.
5. Click **Refresh**.

---

## Repo layout

```
F1Analytics.pbip
F1Analytics.Report/
F1Analytics.SemanticModel/     # TMDL
data/history/                  # Jolpica CSVs + licence README
docs/img/                      # screenshots
theme/F1Dark.json
```

`.gitignore` excludes `**/.pbi/localSettings.json`, `**/.pbi/cache.abf` and `data/history/formula_one_lap.csv`.

---

## Changelog

| Version | Changes |
|---|---|
| Model | Star schema with history + live API, results, sprints and qualifying facts, core and qualifying measures, head-to-head pickers |
| Validation | Points, wins and poles checked against the API and Wikipedia |
| UI v1 | F1 Dark theme, 3 report pages |
| UI v2 (Dec 2026) | 1920 × 1080 canvas, left filter panel, dynamic page title, 4 KPI cards with context labels, team colours from data, neutral line palette, theme overrides for slicers, tables and shapes |
| CI (Dec 2026) | BPA GitHub Action, error gate and badge; formats, hidden keys, IsAvailableInMdx, primary keys, fixed decimal points |

## Roadmap

- Apply the v2 layout to pages 2 and 3
- GitHub Action running Tabular Editor's Best Practice Analyzer on every push
- Resolve the 2025 Round 9 row count
- Pit stops, lap pace and circuit history pages

---

## Licence

Data © Jolpica-F1 contributors, licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Report and model files in this repo are shared under the same terms. Not affiliated with Formula 1. F1 and Formula 1 are trademarks of Formula One Licensing B.V.
