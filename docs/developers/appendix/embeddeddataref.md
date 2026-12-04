# Qualtrics Embedded Data Reference

Embedded data stores simulation state, cumulative scores, curveball assignments, recap content, and calculated strategic profiles within a Qualtrics response. For more info, see information from [Qualtrics](https://www.qualtrics.com/support/survey-platform/survey-module/survey-flow/standard-elements/embedded-data/).

JavaScript-managed fields use the `__js_` prefix in Survey Flow.

For example:

- Survey Flow field: `__js_EnterpriseImpactScore`
- JavaScript setter: `setJSEmbeddedData("EnterpriseImpactScore", value)`
- Piped-text reference: `${e://Field/__js_EnterpriseImpactScore}`

The prefix is omitted only in the `setJSEmbeddedData()` call.

## Field Status

| Status | Meaning |
|---|---|
| Required | Used by the current simulation logic |
| Conditional | Required only if the associated feature or script uses it |
| Optional audit | Useful for troubleshooting or version tracking |
| Redundant | Duplicates information already available elsewhere |

Initialize cumulative scores and binary flags to `0`. Leave IDs, text, versions, and JSON-result fields blank unless otherwise specified.

---

## Scoring and Development Mode

| Embedded variable | Initial value | Purpose | Status |
|---|---|---|---|
| `__js_EnterpriseImpactScore` | `0` | Cumulative evidence for enterprise impact; used in profile normalization and archetype classification | Required |
| `__js_CriticalRigorScore` | `0` | Cumulative evidence for analytical rigor; used in normalization and classification | Required |
| `__js_StrategicDecisivenessScore` | `0` | Cumulative evidence for clear commitments and action; used in normalization and classification | Required |
| `__js_StakeholderTrustScore` | `0` | Cumulative evidence for stakeholder alignment and confidence; used in normalization and classification | Required |
| `__js_ResourcefulnessScore` | `0` | Cumulative evidence for effective support-asset use; used in normalization and classification | Required |
| `__js_ScoredNodes` | Blank | Ledger of scored NodeKeys, such as `\|1.1\|\|1.2\|`; prevents duplicate scoring and identifies completed nodes for normalization | Required |
| `__js_DevelopmentMode` | `0` | Controls development diagnostics and the release-checkpoint testing bypass; `1` means enabled | Required |
| `__js_SettingsLoaded` | `0` | Records whether the settings contained in `content.json` loaded successfully | Optional audit |

---

## Participation and Curveball Assignment

| Embedded variable | Initial value | Purpose | Status |
|---|---|---|---|
| `__js_GroupMode` | Blank | Identifies participation mode: `0` = solo/sandbox; `1` = group | Required |
| `__js_TeamID` | Blank | Stores the group number used for deterministic curveball assignment; solo mode may store `SOLO` | Required |
| `__js_TeamSeed` | Blank | Records the assignment seed or audit value; the current group rule derives assignments from Team ID | Optional audit |
| `__js_CurveballID` | Blank | Stores the assigned event ID used to retrieve its title and body from `content.json` | Required for the current single-assigned-event design |
| `__js_CurveballCategory` | Blank | Stores the assigned event category for reporting, piped text, or diagnostics | Conditional |
| `__js_CurveballStatus` | Blank | Records assignment state and may be used to preserve an existing solo assignment | Required if the mode script reads it |

Typical curveball status values include:

- `AssignedSolo`
- `AssignedGroup`
- `AwaitingTeamID`
- `AssignmentError`

The fixed passenger rail announcement does not need an assignment variable unless the display implementation explicitly uses one.

## Recap Content

| Embedded variable or family | Initial value | Purpose | Status |
|---|---|---|---|
| `__js_Recap_QID24_Body` and equivalent fields for other QIDs | Blank | Stores recap text associated with a decision question, according to the recap-generation script | Conditional |
| `__js_Recap_QID24_Choice` and equivalent fields for other QIDs | Blank | Stores selected-choice text or a recap label for later piped-text display | Conditional |

---

## Configuration Loading and Version Tracking

| Embedded variable | Initial value | Purpose | Status |
|---|---|---|---|
| `__js_ScoringConfigLoaded` | `0` | Records whether `scores.json` loaded successfully | Optional audit unless read by another script |
| `__js_ScoringConfigVersion` | Blank | Records the scoring version delivered to the response | Recommended audit |
| `__js_ContentConfigLoaded` | `0` | Records whether `content.json` loaded successfully | Optional audit unless read by another script |
| `__js_ContentConfigVersion` | Blank | Records the content version delivered to the response | Recommended audit |

These fields record loading status and versions; they do not contain the full configuration.

The actual JSON configuration is temporarily cached in browser `sessionStorage`. Configuration-refresh pages restore that cache before each level.

Refresh does not reset cumulative scores, the scoring ledger, Team ID, or curveball assignments.

---

## Release Checkpoints

| Embedded variable | Initial value | Purpose | Status |
|---|---|---|---|
| `__js_Level2Unlocked` | `0` | Records whether progression into Level 2 was permitted | Conditional / audit |
| `__js_Level3Unlocked` | `0` | Records whether progression into Level 3 was permitted | Conditional / audit |
| `__js_Level4Unlocked` | `0` | Records whether progression into Level 4 was permitted | Conditional / audit |
| `__js_Level2UnlockTimestamp` | Blank | Records the release timestamp returned for Level 2 | Optional audit |
| `__js_Level3UnlockTimestamp` | Blank | Records the release timestamp returned for Level 3 | Optional audit |
| `__js_Level4UnlockTimestamp` | Blank | Records the release timestamp returned for Level 4 | Optional audit |

The checkpoint JavaScript controls the Next button using the release response.

In development mode, an unlocked flag may reflect a testing bypass rather than the scheduled release having occurred.

---

## Midpoint Archetype Results

The midpoint diagnostic is calculated after Level 2 and before the assigned Level 3 development.

| Embedded variable | Initial value | Purpose | Status |
|---|---|---|---|
| `__js_MidpointArchetype` | Blank | Primary archetype ID; blank when the result has joint leaders | Required if used by displays or reports |
| `__js_MidpointSecondaryArchetype` | Blank | Secondary archetype ID for a blended result with one secondary leader | Conditional / reporting |
| `__js_MidpointArchetypeType` | Blank | Classification type: `clear`, `blended`, `joint`, or `unaligned` | Required if used by displays or reports |
| `__js_MidpointJointArchetypes` | Blank | JSON array containing all joint-leading archetype IDs | Conditional / reporting |
| `__js_MidpointArchetypeLeadMargin` | Blank | Difference between the highest and second-highest pair strengths, in percentage points | Optional audit |
| `__js_MidpointArchetypeResults` | Blank | Complete result as JSON, including normalized dimensions, ranked strengths, IDs, and included nodes | Recommended result record |
| `__js_MidpointArchetypeCalculated` | `0` | Records whether midpoint calculation succeeded | Conditional / audit |

Midpoint results are stored separately from final results so changes in the team's strategic pattern can be reviewed.

---

## Final Archetype Results

| Embedded variable | Initial value | Purpose | Status |
|---|---|---|---|
| `__js_FinalArchetype` | Blank | Primary final archetype ID; blank when the result has joint leaders | Required if used by the final display or reports |
| `__js_FinalSecondaryArchetype` | Blank | Secondary archetype ID for a blended result | Conditional / reporting |
| `__js_FinalArchetypeType` | Blank | Classification type: `clear`, `blended`, `joint`, or `unaligned` | Required for displays that distinguish result types |
| `__js_FinalJointArchetypes` | Blank | JSON array containing all joint-leading archetype IDs | Conditional / reporting |
| `__js_FinalArchetypeLeadMargin` | Blank | Difference between the highest and second-highest pair strengths, in percentage points | Optional audit |
| `__js_FinalArchetypeResults` | Blank | Complete final classification result as JSON | Recommended result record |
| `__js_ArchetypeCalculated` | `0` | Records whether final calculation succeeded | Conditional / audit |
