# Scoring and Archetype Methodology

The scoring model describes the strategic behaviors demonstrated by participants’ choices. It supports reflection and debrief.

## Normalization and Classification

Each dimension is normalized separately:

**Dimension percentage = earned points ÷ maximum available points
across completed nodes × 100**

The maximum is calculated by summing the highest available score for
that dimension at each completed node.

The simulation compares four composites:

| Approach | Composite |
|---|---|
| Enterprise Growth | IMP% + DEC% |
| Community Anchor | RIG% + TRU% |
| Phased Innovation | RIG% + RES% |
| Yield & Value Maximization | IMP% + RIG% |

Each composite is divided by two to produce a strength on a 0–100 scale.

If the highest strength is below 70, the result is The Unaligned Agency.
Otherwise, the highest strength determines the leading approach.

- A lead of at least five percentage points produces a clear approach.
- A smaller positive lead produces a blended approach.
- An exact leading tie produces joint approaches.

Classification uses unrounded values. These are configured
interpretation rules, not statistical significance tests.


## Midpoint and Final Results

The midpoint diagnostic appears after Level 2 and before the assigned
Level 3 development. The final classification follows the final
recommendation.

Both use the same classification rules and the nodes recorded as
completed in `ScoredNodes`. Results are stored separately.

The midpoint and final narratives are retrieved from
`content.json`. The final results page displays the strategic
continuums and applicable archetype narratives together.
