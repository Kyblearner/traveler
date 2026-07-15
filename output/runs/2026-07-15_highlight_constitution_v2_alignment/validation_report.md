# Validation Report

## Scope

Validation covers the constitution v2 revision committed as `0d1df2cd16be3c39ea73d9cbfb775d0103e6e581` on `agent/highlight-centered-constitution`, based on upstream commit `1388eeed9752b7ce1ece1f82f900482b0a44e437`.

## Results

| Check | Result | Evidence |
|---|---|---|
| Git patch whitespace | PASS | `git diff --check` returned no errors |
| JSON syntax | PASS | schema and v2 example parsed successfully |
| Recursive schema checks | PASS | required, type, enum, const, range, array, additional-property, and conditional checks passed |
| Valid v2 example | PASS | `examples/candidate_record_v2_example.json` accepted |
| Missing schema version | PASS | rejected |
| Legacy `recommended` status | PASS | rejected |
| Numeric `hit_likelihood` | PASS | rejected |
| Strong-recommendation gate | PASS | null highlight hypothesis, fewer than three sources, and uncleared veto rejected |
| Schema/template/specialized-card fields | PASS | no unknown top-level fields; every required schema field represented |
| Active legacy terminology scan | PASS | no active v1 status or objective-function remnants found outside historical runs |
| UTF-8 replacement characters | PASS | none found |
| Historical run immutability | PASS | prior run directories unchanged |
| Governance source ledger | PASS | six rows parsed |

## Version Alignment

| Surface | Version |
|---|---|
| General constitution | 2.1.0 |
| Specialized constitution | 2.0.0 |
| Candidate schema | 2.0.0 |
| Research template | 2.0.0 |

All four surfaces share major version 2.

## Validator Boundary

The environment did not include the third-party `jsonschema` Python package. Validation therefore used JSON parsing plus a local, read-only recursive validator covering every keyword currently used by the candidate example and the v2 strong-recommendation conditional gate. This is sufficient for the present schema/example contract, but it is not represented as an independent implementation of the entire Draft 2020-12 meta-schema.

## Publication Evidence

- Content commit: `0d1df2cd16be3c39ea73d9cbfb775d0103e6e581`.
- Remote branch after content push: `origin/agent/highlight-centered-constitution` at the same commit.
- Draft Pull Request: `https://github.com/Kyblearner/traveler/pull/1`.
- Pull Request title and body were refreshed to describe the final v2 scope, impact, and checks.
- This report update is a publication-audit follow-up and does not alter the validated constitution content.
