# Social Media Travel Research Task

- template_version: 2.0.0
- task_id:
- created_at:
- city:
- travel_dates:
- decision_deadline:
- categories:
  - scenery
  - cognition
  - food
  - lodging
  - mobility
  - local_experience

## 1. Traveler and Relationship Context

```yaml
budget:
companions:
relationship_context: solo|trusted_companions|family|mixed_preferences|temporary_group|other
shared_interests: []
decision_style:
need_for_alone_time:
flexibility_preference:
imperfect_day_tolerance:
dietary_constraints:
spice_tolerance:
sleep_sensitivity:
mobility_constraints:
luggage:
language_constraints:
risk_tolerance:
fixed_commitments: []
```

“relationship_context” 只记录旅行者自述的信任、沟通、共同兴趣和决策方式，不把“磁场”伪装成客观人格测量。

## 2. Desired Highlight and Suggestion Portfolio

```yaml
desired_value_types:
  - scenic_or_sensory
  - cognitive
  - insight_or_inspiration
  - local_embeddedness
  - food
  - lodging_or_recovery
  - relationship_or_shared_memory
primary_question_to_understand:
minimum_viable_experience:
preferred_number_of_suggestions: 3-7
free_time_preference:
portfolio_roles:
  - primary_anchor
  - scene_chain
  - cognition_chain
  - food_or_lodging_anchor
  - local_experience
  - recovery_point
  - low_cost_wildcard
  - weather_or_fatigue_alternative
```

建议组合不是完成清单。无需机械凑齐全部角色，也不得为了表面完整强行串联地点。

## 3. Utility Overrides for Candidate Screening

以下权重只用于食、宿、行候选筛选和风险控制，不是完整旅程的唯一目标函数，也不得覆盖亮点、认知、地方感、松弛和可逆性。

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

## 4. Hard Constraints

- Food:
- Lodging:
- Mobility:
- Safety and health:
- Legal or community boundaries:
- Maximum queue:
- Maximum nightly budget:
- Latest acceptable return:
- Accessibility:
- Non-cancellable commitments:

## 5. Case Reasoning Inputs

```yaml
case_search:
  similar_success_cases: []
  redeeming_highlight_cases: []
  failure_or_mismatch_cases: []
  comparable_contexts:
    companions:
    season_and_weather:
    crowd_level:
    energy_and_mood:
    budget:
    mobility:
  transferable_mechanisms: []
  non_transferable_conditions: []
```

优先检索体验机制相似的旅例，而不是只检索同一目的地。必须允许记录“一天大部分不佳，但被一个亮点改变”的案例。

## 6. Search Scope

```yaml
platforms:
languages:
date_window:
neighborhoods:
candidate_limit:
official_sources_required:
professional_or_research_sources_required:
access_modes:
logged_in_sessions_allowed:
result_sampling_plan:
```

## 7. Platform Access Disclosure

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

## 8. Candidate Suggestion Card

每个主要候选至少填写：

```yaml
candidate:
  schema_version: 2.0.0
  category: food|lodging|mobility|attraction|scenery|cognition|local_experience|recovery
  canonical_name:
  branch_or_room_or_route:
  location:
  entity_resolution_status: resolved|needs_entity_resolution|conflicted
  portfolio_role: primary_anchor|scene_chain|cognition_chain|food_or_lodging_anchor|mobility_experience|local_experience|recovery_point|functional_support|wildcard|alternative
  value_types: []
  possible_highlight:
    mechanism:
    fit_conditions: []
    expected_impact: low|medium|high|unknown
    hit_likelihood: low|medium|high|unknown
    falsifiers: []
  why_it_matches_user: []
  relationship_fit: []
  minimum_viable_version:
  optional_extensions: []
  connection_logic: []
  core_cognitive_question:
  local_participation_boundary:
  total_cost_and_friction: []
  source_ids: []
  evidence_state: verified|credible|inference|unknown_or_disputed
  local_source_role:
  supporting_case_ids: []
  repeated_negative_checks: []
  failure_signals: []
  scores:
    utility_score:
    evidence_confidence:
    promotion_risk:
    state_drift_risk:
  hard_veto_status: clear|triggered|uncertain
  main_tradeoffs: []
  exit_plan:
    shorten: []
    abandon_if: []
    replace_with: []
    recover_at: []
  recheck_before_departure: []
  status: strong_recommendation|conditional_recommendation|candidate_to_verify|inspiration|rejected
```

`possible_highlight` 是出发前假设，可以为 `null`；功能性候选无需假装成亮点。“在附近”不是充分的 `connection_logic`；“高分”“便宜”“网红”也不是充分的亮点机制。

## 9. Required Deliverables

- [ ] `RUN_STATE.md`
- [ ] `source_ledger.csv`
- [ ] `candidate_ledger.csv`
- [ ] `entity_resolution.md`
- [ ] `case_notes.md`
- [ ] `suggestion_portfolio.md`
- [ ] `decision_report.md`
- [ ] `uncertainty_and_rechecks.md`
- [ ] `post_trip_feedback.md`（仅在旅行后创建）

## 10. Required Checks

- Which candidate could independently become the day's highlight, and through what mechanism?
- Which suggestion remains worthwhile if every adjacent node is cancelled?
- Does each scene chain have a geographic, temporal, natural, historical, sensory, energy, or transport logic?
- Does each cognition chain answer one clear question through observation, comparison, explanation, and reflection?
- Which food or lodging option has the best total experience value rather than merely the lowest price or highest score?
- Which local experience has clear consent, etiquette, participation, photography, reciprocity, and exit boundaries?
- Which recommendations come from likely long-term local sources?
- Which candidates show template or coordinated-promotion risk?
- Are multiple posts clustered in the same publication window?
- Which repeated negative details are structurally important?
- Which conclusions are limited by account visibility, ranking, sampling, or access barriers?
- Are announced rules being confused with observed enforcement or inferred motives?
- What could fail together because of the same weather, booking, transport, operator, or physical demand?
- What is the minimum viable version, the recovery point, and the first item to abandon?
- What needs same-day rechecking?
- Is a pre-trip highlight hypothesis being mistaken for a probability or guaranteed outcome?
- Has any avoidable harm, deception, boundary violation, or serious mismatch been romanticized as a highlight?
- After the trip: what illuminated the day, why did it work, what cost remained, and which original assumption failed?
