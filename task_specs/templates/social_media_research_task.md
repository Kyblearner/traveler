# Social Media Travel Research Task

- task_id:
- created_at:
- city:
- travel_dates:
- decision_deadline:
- categories:
  - food
  - lodging
  - mobility

## 1. Traveler Profile

```yaml
budget:
companions:
dietary_constraints:
spice_tolerance:
sleep_sensitivity:
mobility_constraints:
luggage:
language_constraints:
risk_tolerance:
```

## 2. Utility Overrides

```yaml
food_weights:
  hygiene_and_safety: 0.45
  local_distinctiveness_or_local_endorsement: 0.35
  operational_practicality: 0.20

lodging_weights:
  soundproofing: 0.35
  location_and_transit_density: 0.30
  hygiene_and_service_reliability: 0.35

mobility_weights:
  public_transit_reliability_and_coverage: 0.50
  time_cost_and_fatigue: 0.25
  distinctive_experience: 0.15
  safety_and_legal_operability: 0.10
```

## 3. Hard Constraints

- Food:
- Lodging:
- Mobility:
- Maximum queue:
- Maximum nightly budget:
- Latest acceptable return:
- Accessibility:

## 4. Search Scope

```yaml
platforms:
languages:
date_window:
neighborhoods:
candidate_limit:
official_sources_required:
access_modes:
logged_in_sessions_allowed:
result_sampling_plan:
```

## 5. Platform Access Disclosure

为每个平台记录：

```yaml
platform_access:
  - platform:
    checked_at:
    keywords: []
    region:
    sort_and_filters: []
    access_mode: public_web|logged_in_web|app_page|user_provided
    logged_in: true|false|null
    visible_result_range:
    content_types: []
    barriers: []
    sample_scope: complete_check|limited_sample|lead_only
```

如任务涉及入场、预约、消费、入座、拍摄、着装、携带物品、排队或空间使用规则，还必须记录：

```yaml
rule_execution_review:
  announced_rule:
  enforcement_observations: []
  behavior_observations: []
  mechanism_inferences: []
  alternative_explanations: []
  traveler_action_basis:
```

## 6. Required Deliverables

- [ ] `RUN_STATE.md`
- [ ] `source_ledger.csv`
- [ ] `candidate_ledger.csv`
- [ ] `entity_resolution.md`
- [ ] `decision_report.md`
- [ ] `uncertainty_and_rechecks.md`

## 7. Special Questions

- Which recommendations come from likely long-term local sources?
- Which candidates show template or coordinated-promotion risk?
- Are multiple posts clustered in the same publication window?
- Which repeated negative details are structurally important?
- Which conclusions are limited by account visibility, ranking, sampling, or access barriers?
- Are announced rules being confused with observed enforcement or inferred motives?
- What needs same-day rechecking?
