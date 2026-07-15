# 示例：重庆解放碑周边食宿行研究

此文件只演示任务结构，不提供现实中的即时推荐。

```yaml
task_id: TRAVEL-CHONGQING-JFB-EXAMPLE
city: 重庆
travel_dates: 2026-07-14/2026-07-16
categories: [food, lodging, mobility]
relationship_context:
  mode: trusted_companions
  need_for_alone_time: low
  imperfect_day_tolerance: medium
desired_value_types:
  - local_food
  - cognitive
  - lodging_or_recovery
primary_question_to_understand: 山城地形如何塑造交通、商业与日常生活？
traveler_profile:
  food:
    priorities:
      - 干净卫生
      - 有地方特色或获得可信本地来源强烈推荐
  lodging:
    priorities:
      - 隔音
      - 轨道交通和公交密集
      - 卫生与服务稳定
  mobility:
    default: 公共交通
    optional_experiences:
      - 跨江索道
      - 山城垂直交通
      - 在合法安全条件下的短途共享交通
hard_constraints:
  - 不以直线距离代替真实步行高差
  - 不接受近期多来源重复出现的严重卫生问题
  - 不接受房型不明的隔音结论
portfolio_policy:
  preferred_number_of_suggestions: 3-7
  free_time_required: true
  minimum_viable_version_required: true
  common_failure_check_required: true
  highlight_hypothesis_separate_from_result: true
social_media_review:
  local_source_priority: true
  template_language_review: required
  publication_time_cluster_review: required
  platform_access_disclosure: required
  rule_execution_layering: required_when_applicable
same_day_rechecks:
  - 轨道与索道运营状态
  - 临时交通管制
  - 极端天气
```

示例研究问题：

1. 同一餐厅的推荐是否来自不同分店？
2. “本地人推荐”是否有长期本地内容轨迹支持？
3. 集中发布是否由新店开业或平台活动解释？
4. 酒店隔音评价是否对应同一房型、楼层与朝向？
5. 从住宿到轨道站的路径是否包含大坡、长台阶或夜间不便？
6. 哪个候选可能成为亮点，机制和反证条件是什么？
7. 哪个候选只承担恢复或功能角色，不必包装成亮点？
8. 雨天、索道停运或同行者疲劳时，哪些候选会一起失效？
9. 最小可行版本和第一放弃项分别是什么？
10. 旅行后的实际结果如何单独记录，而不覆盖出发前假设？

结构化候选示例见 `candidate_record_v2_example.json`；其中所有内容均为 schema 演示，不构成现实推荐。
