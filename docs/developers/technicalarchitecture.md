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

**Choice randomization must remain disabled** unless scoring is redesigned to use stable choice identifiers rather than displayed positions.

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

Choice scores use the 0–4 rubric.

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

### Why Two JSON Files?

The separation distinguishes **scoring rules** from **presentation content**:

- `scores.json` defines how decisions contribute to the strategic profile.
- `content.json` defines what students read and which content is available.

This allows administrators to revise narrative wording without changing scoring rules, or revise scoring without rewriting narrative content. Separate version identifiers also make changes easier to audit.

Both files are loaded together during configuration refresh, so this separation does not require a network request on every decision page.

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

Subsequent questions read the cached configuration locally rather than repeatedly requesting Google Sheets or downloading the JSON files.

### Temporary Cache Versus Saved Response

Browser storage holds configuration—not the authoritative record of student progress.

Qualtrics responses and embedded data store:

- Selected answers
- Cumulative scores
- Completed-node ledger
- Team ID
- Assigned curveball IDs
- Midpoint and final archetype results

`sessionStorage` may be unavailable after a tab is closed or when participants switch devices. Configuration refresh restores the necessary files before the next level.

Resuming the same response still requires the appropriate Qualtrics resume link and survey settings. A Team ID alone does not retrieve a previous response.

## Update and Version Controls

After a configuration change:

1. Export the relevant source CSV files.
2. Run the appropriate R conversion script.
3. Upload the new JSON file to the Qualtrics Files Library.
4. Update all configuration-loader URLs if the file URL changes.
5. Test using a fresh response.
6. Publish any survey changes.

Keep scoring rules and curveball array order stable during an active assignment. Reordering curveballs changes deterministic team assignments, and changing scores mid-playthrough can combine results calculated under different rules.
