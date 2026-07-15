# Constitution v2 Alignment Decision Report

## Outcome

The pulled highlight-centered draft is adopted as the project's governing direction, with an epistemic and execution-layer correction. The project now optimizes for a small portfolio of potentially memorable, meaningful, locally embedded, or restorative moments without treating those outcomes as guaranteed.

## Adopted from the Pulled Draft

- highlight anchors instead of itinerary density;
- scene chains and cognition chains with explicit connection logic;
- relationship context, solo time, and tolerance for imperfect days;
- food and lodging as total-experience and recovery infrastructure;
- local experiences with consent, etiquette, reciprocity, and exit boundaries;
- case reasoning that includes failures, substitutions, and day-redeeming moments;
- portfolio-level resistance to common failure.

## Corrections Added

1. A pre-trip highlight is a `highlight_hypothesis`, not an observed outcome.
2. `hit_likelihood` uses `low|medium|high|unknown` unless a real calibration method exists; it is not a statistical probability.
3. Post-trip feedback is stored separately and cannot overwrite the original hypothesis.
4. An avoidable injury, deception, boundary violation, serious mismatch, or high-cost failure cannot be excused merely because the traveler later learned something.
5. A functional meal, hotel, route, or recovery point may enter the portfolio with `possible_highlight: null`; not every useful choice must be romanticized.
6. Food, lodging, and mobility scores remain visible but cannot be collapsed with highlight, evidence, cost, and reversibility into one truth score.

## Execution-Surface Alignment

- General constitution: `2.1.0`.
- Specialized social-media constitution: `2.0.0`.
- Candidate schema: `2.0.0`.
- Research template: `2.0.0`.
- Recommendation states: `strong_recommendation`, `conditional_recommendation`, `candidate_to_verify`, `inspiration`, `rejected`.
- Exit handling: `shorten`, `abandon_if`, `replace_with`, `recover_at`.
- Post-trip result: separate feedback or case object, never a mutation of the pre-trip record.

## Migration Rules

- Do not rewrite historical runs.
- New records must set `schema_version: 2.0.0`.
- Legacy `recommended` records must not be automatically promoted; reassess them against the v2 strong-recommendation gate.
- Legacy `backup` normally maps to portfolio role `alternative`, then receives a new recommendation status after review.
- Legacy `exploratory` normally maps to `candidate_to_verify`.
- Legacy `abandon_if` moves to `exit_plan.abandon_if`; the other exit arrays must be added explicitly.
- Missing highlight evidence does not invalidate a functional candidate; set `possible_highlight: null` and explain its portfolio role.

## Rejected Approach

The branch was not copied verbatim. That would have left the specialized constitution at v1.2, the candidate schema on legacy statuses, and the example surface unable to represent portfolio roles, calibrated hypotheses, minimum viable versions, or recovery paths. Such a merge would be rhetorically v2 but operationally v1.
