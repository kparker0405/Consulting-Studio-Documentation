# Technical Architecture

The simulation uses Qualtrics for delivery and response storage, with spreadsheet-authored JSON files supplying scoring rules and narrative content.

Static configuration is downloaded before each level and cached in the browser. The release schedule remains a live Google Sheets service.

## Platform Components

| Component | Function |
|---|---|
| Qualtrics | Delivers the simulation, records responses, stores embedded data, and manages the daily flow |
| Qualtrics Files Library | Hosts the static `scores.json` and `content.json` files |
| Browser session storage | Temporarily caches configuration for fast access on subsequent pages |
| JavaScript | Scores choices, assigns curveballs, calculates strategic profiles and archetypes, and inserts dynamic content |
| Google Sheets | Provides the editable source for simulation configuration and the live release schedule |
| R conversion scripts | Validate CSV exports and convert them into JSON |
| Google Apps Script | Retrieves release settings and evaluates availability using Google server time |

## Choice Order

Each scored Qualtrics question contains five choices corresponding to positions `1–5`.

The displayed order must match the scoring configuration:

| Displayed choice | Configuration position |
|---|---:|
| First | 1 |
| Second | 2 |
| Third | 3 |
| Fourth | 4 |
| Fifth | 5 |

**Choice randomization must remain disabled**.

Each scored `NodeKey` must map to one QID. The scoring ledger and dimension normalization depend on this mapping.

## Configuration Files

### `scores.json`

**Source:** `scores.csv`

Contains:

- QID mappings
- NodeKey mappings
- Choice positions
- Scores across the five strategic dimensions
- Version metadata

The scoring dimensions are:

- Enterprise Impact
- Critical Rigor
- Strategic Decisiveness
- Stakeholder Trust
- Resourcefulness


### `content.json`

**Sources:**

- `archetypes.csv`
- `curveballs.csv`
- `settings.csv`
- `nodetitle_body.csv`

Contains:

| JSON section | Content |
|---|---|
| `settings` | Development-mode setting |
| `curveballs` | Event IDs, categories, titles, descriptions, and active status |
| `archetypes` | Archetype titles, philosophies, strengths, tradeoffs, midpoint diagnostics, and final debriefs |
| `nodesByQID` | Node titles and body text |
| Version metadata | File version and generation timestamp |

Node titles and body text belong in `content.json`, not `scores.json`.

## Release Schedule

Release times are stored in the [Release Schedule Google Sheet](https://docs.google.com/spreadsheets/d/1OtIUH017O9_c3Iu6NgrQPSEVaZbZBHqCsXRnLo81jzY/edit?usp=sharing).

The sheet contains:

| Field | Purpose |
|---|---|
| `Level` | Level being opened: 2, 3, or 4 |
| `UnlockAt` | Release date and time in `YYYY-MM-DD HH:MM:SS` format |
| `Timezone` | Time zone used to interpret the release time |
| `Active` | Whether the release record is enabled |

Qualtrics checkpoint JavaScript requests the appropriate release record through Apps Script. Apps Script returns the release timestamp and availability based on Google server time.

The schedule remains live rather than bundled into JSON so administrators can change release times without regenerating configuration files or republishing the survey.

Development mode bypasses the checkpoint lock for testing.

## Configuration Refresh and Browser Storage

Configuration-refresh pages download `scores.json` and `content.json` before each daily level.

The browser caches data using `sessionStorage`, including:

- `migsScoreConfig`
- `migsScoreConfigVersion`
- `migsCurveballConfig`
- `migsArchetypeConfig`
- `migsContentVersion`
- `migsDevelopmentMode`

The node-display code or shared configuration loader must also make `nodesByQID` available to questions that display node titles and body text.

