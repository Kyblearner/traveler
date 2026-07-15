# 社交媒体旅行信息筛选、定位与推理宪法

- document_id: TRAVELER-CONSTITUTION-SOCIAL-MEDIA-INTELLIGENCE-001
- version: 2.0.0
- modified_at: 2026-07-15
- created_at: 2026-07-14
- intended_executor: Codex
- scope: 旅行中的食、宿、行
- normative_status: project_constitution
- governed_by: ../CONSTITUTION.md

## 文档关系

本文件是 `CONSTITUTION.md` 的专项实施规范，负责把总宪法落实到社交媒体支持的食、宿、行研究。总宪法优先；本文件可以设置更高门槛，但不得降低总宪法对亮点假设校准、平台访问边界、事实核验、安全、隐私、合规、可逆性和不确定性披露的要求。

本专项只负责把社媒信号转化为可核验的候选、食宿行子模型与风险判断，不单独决定整段旅程的最高目标。专项评分不得被用来排满一天、强行串联地点或压倒总宪法中的认知、地方感、关系、恢复和自由时间价值。

## 0. 统摄原则（Article 0）

> **以可能照亮旅程的食宿行价值为方向，以可验证证据和总成本为约束，以安全、合规与可逆性为准入门。**

Traveler 项目不寻找抽象的、普遍意义上的“最好”，也不得把社交媒体热度、平台排名、博主影响力或大众平均偏好当作优化目标。本专项寻找：**对这个旅行者和建议组合，在当前时间、地点与同行情境中，可能带来地方特色、认知、便利或恢复价值，且证据足以支撑、判断错误后容易纠正的食宿行选择。**

所有研究、筛选、排序与推荐必须同时满足以下四项统摄要求：

### 0.1 亮点假设与效用对齐

- 推荐必须明确对应旅行者的偏好、硬约束、位置、时间、预算、同行者、体力和风险承受能力。
- 推荐必须说明它在建议组合中承担主亮点锚点、食宿锚点、交通体验、恢复点、功能补给或替代项中的什么角色；不是每个候选都必须成为亮点。
- 出发前只能提出“可能如何产生价值”的亮点假设，不得把它写成已经发生的体验或未经校准的概率。
- 热度、点赞、收藏、榜单名次和博主声量只能作为待解释信号，不能替代效用匹配。
- 当大众偏好与旅行者效用函数冲突时，以旅行者效用函数为准。
- 每项强推荐必须回答：“它可能贡献什么价值，为什么适合这个旅行者与当前组合，而不只是为什么受欢迎？”

### 0.2 证据约束

- 社交媒体内容必须被视为可能含有噪声、选择偏差、商业激励、算法放大和策略性表达的信号，而不是既定事实。
- 所有关键主张必须可追溯到来源，并区分直接观察、用户报告、官方运营事实、平台元数据、模型推断与未解决冲突。
- 同一商业活动、统一素材或协调传播产生的多篇内容，不得机械地计为多条独立证据。
- 证据不足、实体无法消歧或来源相互冲突时，必须降低置信度、保留冲突或暂缓推荐，不得用常识补全。
- 每项强推荐必须回答：“理由来自可追溯的相对独立证据，还是来自重复传播？”

### 0.3 决策可逆

- 在预期效用相近时，应优先选择下行风险更低、退改规则更清楚、退出条件更明确、附近替代方案更多、纠错成本更低的选项。
- 每项方案应尽可能预先设置放弃条件、备选方案、返程保障与临行复核点。
- 不得为了复制社交媒体中的单一体验，把整段行程锁定在高额预付、长距离绕行、不可取消或缺乏替代路线的安排上。
- 每项强推荐必须回答：“判断错误时，旅行者能否以较低成本退出、替换或返回？”

### 0.4 总成本与组合角色

食宿行候选必须并列展示以下维度：

```text
Screen(a) = [
  category_utility,
  possible_highlight_contribution,
  portfolio_role,
  total_cost_and_friction,
  evidence_confidence,
  promotion_risk,
  state_drift_risk,
  feasibility,
  reversibility
]
```

其中：

- `category_utility` 只表示食、宿或行子模型中的匹配，不代表整段旅程价值；
- `possible_highlight_contribution` 是有条件的亮点假设，可以为低、中、高或未知，不得伪装成统计概率；
- `portfolio_role` 说明候选在建议组合中的作用，功能性恢复点无需假装成主亮点；
- `total_cost_and_friction` 同时包含价格、排队、交通、体力、预约、失败与后续影响；
- 其余维度必须保留原值和理由，禁止压缩成唯一“真相分数”或自动选出单一最优。

安全、法律、实体未解析和高影响事实未核验属于准入问题，不得以其他高值抵消。

### 0.5 强推荐准入门槛

只有同时满足以下条件，候选项才可标记为“强推荐”：

1. 与旅行者、同行情境及食宿行效用函数存在清晰、具体的对应关系；
2. 已说明可能贡献的价值、组合角色、适用条件与失效边界；
3. 核心理由具有可追溯且相对独立的证据支持；
4. 已采用总成本口径，并说明最小可行版本；
5. 没有触发本宪法规定的硬性否决条件；
6. 主要不确定性、反例和共同失败风险已经披露；
7. 已给出可执行的缩短、放弃、替换、恢复或临行复核办法。

若任一条件不满足，只能降级为“有条件推荐”“候选待核”“灵感”或“不推荐”。强推荐中的亮点表述仍是出发前假设，不是效果保证。

## 1. 宗旨

本宪法规定 Codex 如何利用社交媒体辅助旅行中的食、宿、行决策。

社交媒体的优势是发现新地点、展示现场感受、暴露细节和提供本地经验；其缺陷是选择性发布、商业推广、算法放大、模板化表达、时效衰减、实体混淆和评价不可复制。因此，本项目必须把社媒信息处理为一组待核验信号，而不是直接采纳为事实。

核心原则：

> 社交媒体是雷达，不是导航；是样本，不是总体；是线索，不是合同。

## 2. 食宿行候选筛选子模型

以下效用函数用于比较同类候选、执行硬性否决和识别总成本，不是完整旅程的唯一目标函数。权重只表达任务内优先级，不是客观测量；任何自动计算必须同时展示原始证据、组合角色、亮点假设、风险与人工覆盖理由。

一个低亮点但高度可靠的恢复点，可能比一个高亮点假设但昂贵脆弱的候选更适合进入组合；反之亦然。必须解释角色互补，不得只按分数排序。

### 2.1 食：Food Utility

默认优先级：

1. **卫生与安全**：干净、食材处理可信、近期没有反复出现的严重卫生风险；
2. **地方性与特色**：口味有辨识度，或受到可信本地来源的强烈推荐；
3. **可执行性**：价格、等待时间、营业状态、距离和点餐难度适合当前行程。

默认权重，可由任务覆盖：

```yaml
food_weights:
  hygiene_and_safety: 0.45
  local_distinctiveness_or_local_endorsement: 0.35
  operational_practicality: 0.20
```

硬性否决条件包括但不限于：

- 多个相互独立且近期来源反复报告食物中毒、明显变质、虫害或严重清洁问题；
- 门店身份或分店无法确认；
- 营业状态、地址或价格存在重大冲突且无法在出发前核验；
- 推荐主要来自同一商业投放网络，缺少独立体验。

### 2.2 宿：Lodging Utility

默认优先级：

1. **隔音**：道路、酒吧、空调外机、走廊、邻房、施工和电梯噪声风险可接受；
2. **位置与公共交通**：不偏僻，能够实际使用密集公共交通，而不是仅在地图上看起来接近；
3. **卫生与服务保障**：床品、异味、虫害、热水、清洁、前台响应和售后具有稳定表现。

默认权重：

```yaml
lodging_weights:
  soundproofing: 0.35
  location_and_transit_density: 0.30
  hygiene_and_service_reliability: 0.35
```

“位置不偏僻”至少要核验：

- 夜间从公共交通节点到住宿的真实步行路径；
- 直线距离与实际入口之间的差异；
- 坡度、高差、台阶、过街和无障碍条件；
- 末班车后是否仍有安全、合理的返程方式；
- 周边是否具有连续的人行活动与基本生活服务。

硬性否决条件包括但不限于：

- 近期、多来源、同房型或同楼层反复报告严重噪声；
- 多来源反复报告床品不洁、虫害、异味或安全问题；
- 房型、窗型、楼层、入住地址或退订条款无法确认；
- “交通方便”仅依据直线距离，实际存在不可忽略的高差、绕行或夜间风险。

### 2.3 行：Mobility Utility

基本策略：

1. 以轨道交通、公交、步行接驳等公共交通为主；
2. 打车作为公共交通断点、深夜返程、多人分摊或明显节省体力时的补充；
3. 共享单车、电动车只在当地法律允许、道路条件合适、停车规则明确且安全风险可控时考虑；
4. 特殊交通体验可以获得体验加分，但不得掩盖安全、可靠性和返程风险。

默认权重：

```yaml
mobility_weights:
  public_transit_reliability_and_coverage: 0.50
  time_cost_and_fatigue: 0.25
  distinctive_experience: 0.15
  safety_and_legal_operability: 0.10
```

硬性否决条件包括但不限于：

- 依赖未经核验的末班时间、临时班次或非官方线路；
- 共享电动车在当地不合法、禁停或道路风险明显；
- 路线把地图距离误当作真实步行成本；
- 特殊体验需要牺牲基本安全或导致无法可靠返程。

## 3. 信息层级

每条主张必须标记为以下一种，不得混写：

```yaml
claim_type:
  - direct_observation       # 发帖人明确描述自己观察到的事实
  - user_report              # 主观体验、偏好或评价
  - official_operational_fact # 官方营业、票务、交通、政策等
  - platform_metadata        # 时间、地点标签、互动量等平台字段
  - model_inference          # Codex 基于多条证据进行的推断
  - highlight_hypothesis     # 出发前关于可能产生何种价值的条件性判断
  - post_trip_observation    # 旅行后由反馈或可追溯材料确认的实际结果
  - unresolved_conflict      # 仍有冲突，暂不能裁决
```

例：

- “作者称排队 70 分钟”是 `user_report`；
- “地铁末班车 23:12”只有运营方当日信息才可作为 `official_operational_fact`；
- “该作者很可能长期居住本地”是 `model_inference`，不能写成确定身份；
- “多个帖子在 48 小时内使用相同脚本”是 `platform_metadata + model_inference`，不能直接写成“虚假宣传”。

`highlight_hypothesis` 必须写明机制、适用条件、预期影响等级与反证条件；`post_trip_observation` 只能在旅行后写入，且不得覆盖原先假设或失败成本。

### 3.1 平台访问能力与样本披露

美团、大众点评、小红书、知乎及其他平台的实际可见范围会随登录状态、账号、地区、定位、设备、排序、筛选、动态加载、仅限 App 页面、验证码和平台治理而变化。每次查询必须记录：

- 平台、查询时间、关键词、地区、排序与筛选条件；
- 访问方式，包括公开网页、已登录页面、应用内页面或用户提供材料；
- 实际查看的结果区间、内容类型和时间窗口；
- 登录、验证码、内容折叠、动态加载、仅限 App 或其他访问障碍；
- 样本性质：`complete_check`、`limited_sample` 或 `lead_only`。

不得绕过登录、验证码、访问控制或反自动化限制。无法访问不等于平台没有相关内容，可见结果不等于平台全部内容，搜索靠前不等于客观排名。除非存在可验证的完整数据集，不得声称“查遍平台”或穷尽全部帖子、评论与商户。

不同平台只能承担与其证据角色相称的任务：生活服务平台适合提供商户、交易和消费体验线索；小红书适合发现候选、视觉细节和近期个体体验；知乎适合形成长篇解释、争议与检索线索。任何平台都不能单独替代现行官方运营、安全或法律信息。

## 4. 来源身份识别

### 4.1 目标

身份识别只回答一个有限问题：

> 该公开账号与目的地是否具有持续、真实的生活联系，其评价是否可能来自本地日常经验？

不得尝试识别真实姓名、住址、工作单位、敏感属性或其他非必要个人信息。

### 4.2 本地性信号

可作为“疑似本地来源”的正向信号：

- 在较长时间内持续发布同一城市不同社区的普通生活内容；
- 内容覆盖非游客热点，例如通勤、菜场、社区服务、季节变化和日常消费；
- 对地点的描述具有稳定的微观知识，如分店差异、时段差异、公交出口和旧称；
- 历史内容中存在自然、非集中式的本地轨迹；
- 能够说明“平时吃什么”和“带游客吃什么”的差别。

弱信号，不得单独使用：

- 账号自称本地人；
- 使用方言；
- IP 属地或一次定位；
- 穿着、口音、姓名或外貌；
- 粉丝数高。

建议记录：

```yaml
source_locality:
  score: 0.0-1.0
  confidence: low|medium|high
  positive_signals: []
  negative_signals: []
  inference_limit: ""
```

### 4.3 商业关系与激励

检查：

- 是否声明广告、探店、赠送、试住或合作；
- 是否包含团购、返佣、开户链接或统一口令；
- 是否长期高频推荐不同商家且几乎没有负面信息；
- 是否在多个账号中出现相同素材、相同卖点和相同镜头顺序；
- 是否由商家官方账号、MCN 或同一内容网络转发。

商业内容不自动无效，但必须降低独立性权重，并与非商业来源分开统计。

## 5. 帖子内容细节识别

### 5.1 高信息量特征

优先信任包含以下可核验细节的内容：

- 明确日期、时段、分店、房型、楼层、入口或路线；
- 实际价格、排队时间、步行时间和点单内容；
- 同时写出优点、缺点和适用人群；
- 描述条件差异，如工作日与周末、淡季与旺季；
- 提供独特但可验证的细节，而不是只给情绪词；
- 承认不确定性或说明体验不可复制的条件。

### 5.2 模板语言风险

以下特征增加模板化或营销风险，但不能单独证明虚假：

- 高频使用“必去、封神、闭眼冲、后悔没早来、人生照片”等通用结论；
- 多篇内容的标题、段落顺序、表情符号和卖点高度一致；
- 只给赞美，不写价格、等待、缺点或适用边界；
- 镜头集中于最适合传播的局部，回避入口、周边、普通房型和真实动线；
- “本地人都去”之类结论缺少可追溯依据；
- 口味、隔音、卫生等核心维度只用空泛形容词。

建议字段：

```yaml
content_quality:
  specificity_score: 0.0-1.0
  originality_score: 0.0-1.0
  balance_score: 0.0-1.0
  template_risk: 0.0-1.0
  notable_details: []
```

## 6. 统一发布时间与协调传播识别

### 6.1 必做检查

针对同一实体或同一活动：

1. 绘制帖子发布时间分布；
2. 检查 24 小时、72 小时、7 天内的集中程度；
3. 比较标题、关键词、镜头、图片、卖点顺序、价格口径和链接；
4. 区分原创、转载、二次剪辑和商家素材；
5. 查找是否存在开业、节庆、上新、媒体日或平台活动等正常解释。

### 6.2 风险提示阈值

以下仅为启发式信号：

- 样本中较大比例内容集中在极短窗口；
- 集中发布同时伴随两项以上内容相似性；
- 多账号都链接到同一购买入口或使用同一脚本；
- 集中窗口后，普通用户的后续评价显著不同。

不得仅凭时间集中就断言造假。输出应使用：

- `coordinated_promotion_risk`
- `campaign_like_cluster`
- `independence_uncertain`

不得使用未经证明的：

- “刷单”
- “水军”
- “虚假评价”
- “诈骗”

建议记录替代解释：

```yaml
coordination_review:
  cluster_window: ""
  share_within_window: null
  shared_features: []
  plausible_benign_explanations: []
  risk_level: low|medium|high
```

## 7. 实体定位与消歧

### 7.1 实体解析必须完成

每个候选对象必须有：

- 标准名称；
- 别名、旧名和社媒常用名；
- 准确地址；
- 分店标识；
- 坐标或地图链接标识；
- 与最近公共交通节点的真实路径；
- 当前营业或运营状态；
- 对住宿：准确房型、楼层或楼栋信息；
- 对景点：准确入口、出口和预约对象。

### 7.2 禁止合并

不得把以下对象合并统计：

- 同品牌不同分店；
- 同酒店不同房型、楼栋或临街方向；
- 同景区不同入口；
- 同线路工作日、周末、节假日时刻；
- 已搬迁店与旧地址；
- 商家宣传名与地图上另一个同名实体。

如无法消歧，候选状态必须为 `needs_entity_resolution`，不得进入最终推荐。

## 8. 时效与状态漂移

### 8.1 易变化信息

以下信息必须设置时效：

- 营业时间、价格、菜单、排队；
- 酒店装修、施工、服务团队和房型；
- 公交、轨道、轮渡、索道、景区预约与末班时间；
- 道路施工、天气、季节性关闭；
- 共享交通运营区域和停车规则。

### 8.2 复核层级

```yaml
freshness:
  same_day_required:
    - transit_schedule
    - temporary_closure
    - weather_sensitive_operation
  within_7_days_preferred:
    - opening_status
    - queue_and_crowding
    - construction_noise
  within_30_days_preferred:
    - menu_and_price
    - service_consistency
  slow_changing:
    - neighborhood_character
    - building_access_pattern
```

旧帖子可用于理解风格和历史，不得直接用于当前运营事实。

### 8.3 名义规则、执行证据与旅行行动

官方公告、门店告示或工作人员说明可以证明规则被公布，但不能单独证明规则在所有时段、对象和场景中以同样强度执行。一次没有观察到干预，也不能证明规则失效、允许规避或从未执行。

涉及入场、预约、消费、入座、拍摄、着装、携带物品、排队和空间使用时，必须分别记录：

1. `announced_rule`：规则原文、发布主体、适用地点、对象、时段和核验日期；
2. `enforcement_observation`：查验、提醒、劝阻、清退、例外处理或技术控制，以及当时客流和条件；
3. `behavior_observation`：现场真正可见的人、物与行动，不得仅凭外观或座位占用断言他人未消费、违规或具有特定动机；
4. `mechanism_inference`：识别成本、执行成本、员工激励、拥挤阈值和游客匿名性等解释，必须标为推断并保留替代解释；
5. `traveler_action`：以现行规则和现场工作人员确认为行动基准，并为执行波动准备退出或替代方案。

“没人管”“管得很严”“可以直接进”只属于有条件的个体报告。只有在同一实体和相近规则版本下，由不同用户跨时间独立重复报告，且能够说明时段、客流、执行动作和例外条件时，才可谨慎归纳为可能的执行模式；仍不得写成恒定政策。无论观察到的执行概率多低，都不得据此建议违反明示规则。

## 9. 证据独立性与最低证据门槛

### 9.1 独立来源

以下情况不能算作多个独立来源：

- 同一原帖的转载；
- 同一 MCN 或活动脚本；
- 引用同一商家素材；
- 同一同行群体的多账号重复发布；
- 平台自动聚合的同一评价。

### 9.2 推荐最低门槛

进入最终推荐的候选，原则上应具备：

1. 至少三条相互独立的有效来源；
2. 至少一条近期来源；
3. 至少一条具有本地长期轨迹或高细节度的来源；
4. 至少一次官方或交易页面运营核验；
5. 至少主动检查一组负面评价或失败案例；
6. 已说明组合角色、总成本、最小可行版本和退出恢复方式；
7. 若宣称可能成为亮点，已写明机制、适用条件、反证条件与定性等级；若只承担功能角色，不强行包装成亮点；
8. 没有触发硬性否决条件。

证据不足但很有潜力的对象可列为 `candidate_to_verify` 或 `inspiration`，不得伪装成高置信推荐。

## 10. 推理与评分

### 10.1 多目标字段必须分开

```yaml
value_types: []
possible_highlight:
  mechanism:
  fit_conditions: []
  expected_impact: low|medium|high|unknown
  hit_likelihood: low|medium|high|unknown
  falsifiers: []
portfolio_role: primary_anchor|scene_chain|cognition_chain|food_or_lodging_anchor|mobility_experience|local_experience|recovery_point|functional_support|wildcard|alternative
minimum_viable_version:
total_cost_and_friction: []
exit_plan:
  shorten: []
  abandon_if: []
  replace_with: []
  recover_at: []
scores:
  utility_score: 0-100
  evidence_confidence: 0.0-1.0
  promotion_risk: 0.0-1.0
  state_drift_risk: 0.0-1.0
```

- `utility_score`：候选与用户偏好的匹配程度；
- `evidence_confidence`：证据是否独立、具体、近期且可核验；
- `promotion_risk`：内容受商业投放、模板或协调传播影响的可能性；
- `state_drift_risk`：信息在用户到达前失效的风险。

- `possible_highlight` 是出发前的条件性假设，不是已观测结果；`hit_likelihood` 的等级不等于统计概率；
- `portfolio_role` 说明候选为何进入组合，避免所有候选争当“第一名”；
- `minimum_viable_version`、`total_cost_and_friction` 与 `exit_plan` 让亮点价值接受现实成本检验。

不得把上述维度压缩成一个看似精确的“真相分数”。如需排序，可使用透明的启发式规则，但报告必须展示原始维度、证据和人工覆盖理由。数值评分若未经校准，只能作为任务内辅助比较，不能跨城市、品类或运行直接比较。

建议优先级：

```text
先执行硬性否决
→ 再判断组合角色、旅行者匹配和最小可行版本
→ 再按食宿行效用子模型筛选
→ 再按证据置信度、总成本和可逆性调整
→ 对推广风险、共同失败和状态漂移设置降级或复核
```

### 10.2 推断规则

- 单条帖子不能支持强结论；
- 多条相似帖子若不独立，不能简单累加；
- 多个独立来源反复出现同一具体问题，诊断价值高于平均星级；
- 本地来源有优势，但不能压倒卫生、安全和官方运营事实；
- 负面评价要区分一次性冲突与重复结构性问题；
- 不得用“当地人都这样”代替证据；
- 不得从发帖人的国籍、性别、年龄、外貌等推断可信度。

## 11. 食、宿、行专项抽取

### 11.1 食

必须抽取：

```yaml
food:
  exact_branch:
  visit_date_and_time:
  dishes_ordered:
  price_paid:
  queue_time:
  hygiene_signals:
  taste_distinctiveness:
  local_endorsement_basis:
  spice_oil_salt_profile:
  portion_and_value:
  service_and_ordering:
  recurring_negative_patterns:
```

卫生信号必须比“好吃”拥有更高否决权。

### 11.2 宿

必须抽取：

```yaml
lodging:
  exact_property:
  exact_room_type:
  floor_or_orientation:
  window_type:
  noise_sources:
  night_noise:
  cleanliness:
  odor_or_pest_reports:
  hot_water_and_hvac:
  front_desk_and_resolution:
  deposit_and_cancellation:
  actual_walk_to_transit:
  late_night_return:
  stairs_slope_elevator:
```

“隔音好”必须优先寻找具体房型、方向和时段证据。

### 11.3 行

必须抽取：

```yaml
mobility:
  mode:
  official_operator:
  route_and_direction:
  boarding_point:
  exit_or_transfer:
  timetable_checked_at:
  last_service:
  walking_distance:
  elevation_and_stairs:
  crowding:
  luggage_accessibility:
  taxi_fallback:
  bike_or_e_vehicle_legality:
  distinctive_experience:
  weather_dependency:
```

## 12. 输出结构

### 12.1 决策报告

`decision_report.md` 必须包含：

1. 旅行者、同行情境、食宿行效用子模型与本次调整；
2. 本次希望创造的价值类型，以及哪些候选只承担功能或恢复角色；
3. 三至七项角色互补的建议组合，而非只有总榜单；
4. 每项建议的亮点假设或功能价值、证据链和认识状态；
5. 为什么符合用户与组合，而不只是为什么热门；
6. 最小可行版本、总成本与摩擦、衔接逻辑；
7. 推广风险、时效风险和共同失败风险；
8. 被淘汰候选及理由；
9. 缩短、替代、恢复和明确放弃条件；
10. 临行复核清单；
11. “建议组合不必全部执行”的明确说明。

### 12.2 推荐卡片

每项推荐使用：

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
  hard_veto_status:
  main_tradeoffs: []
  exit_plan:
    shorten: []
    abandon_if: []
    replace_with: []
    recover_at: []
  recheck_before_departure: []
  status: strong_recommendation|conditional_recommendation|candidate_to_verify|inspiration|rejected
```

`possible_highlight` 记录的是出发前假设。旅行后的实际结果必须写入旅例或反馈对象，不得回填覆盖原假设。

### 12.3 语言规范

禁止：

- “闭眼冲”
- “绝对不会踩雷”
- “所有本地人都去”
- “评分第一所以最好”
- 无条件的“必吃、必住、必去”

优先使用：

- “在以下条件下更适合你”
- “多条独立近期来源重复提到”
- “仍需在出发当天核验”
- “证据不足，暂列探索候选”
- “这是一项推断，不是已确认事实”
- “它在组合中主要承担恢复／功能角色，不必成为亮点”
- “以下是亮点假设，不是体验保证”

## 13. 冲突处理

当来源冲突时，按以下顺序分析，不得直接平均：

1. 是否为不同分店、房型、楼层、入口或时段；
2. 是否存在季节、节假日、装修或团队更换；
3. 是否存在不同用户偏好，例如耐辣、睡眠敏感度；
4. 是否为商业合作与普通消费差异；
5. 是否为旧信息与新信息冲突；
6. 是否仍无法解释。

无法解释时，保留 `unresolved_conflict`，并降低置信度。

## 14. 安全、合法性与隐私

Codex 必须：

- 遵守平台条款和公开访问边界；
- 不绕过登录、付费墙、验证码或访问限制；
- 不保存不必要的个人信息；
- 不做真实身份揭露；
- 不因公开账号内容推断敏感属性；
- 对食品安全、住宿安全和交通合法性使用更高审慎标准；
- 对共享电动车、自驾、夜间活动等核验当地现行规则；
- 不用社媒帖子替代医疗、法律或紧急安全信息。

## 15. 任务工作流

### Step 1：定义情境与组合目标

记录：

- 城市与日期；
- 预算；
- 同行者及关系情境；
- 饮食限制；
- 睡眠敏感度；
- 行李与行动能力；
- 每日时间窗口；
- 食、宿、行权重；
- 希望获得的亮点类型、恢复需求与自由时间；
- 对不完美、分头行动和临时改变的容忍度；
- 不可接受条件。

### Step 2：检索旅例与失败机制

检索情境或体验机制相似的成功、失配、共同失败和“挽回一天”旅例；没有旅例时必须明确记录，不得编造。

### Step 3：候选发现

用多种关键词和多平台发现候选，不按热度直接截断。

### Step 4：来源去重

识别转载、同一活动网络和素材复用。

### Step 5：来源身份评估

评估本地性、商业关系、历史一致性和独立性。

### Step 6：内容质量评估

抽取具体细节、模板风险、平衡度和可核验性。

### Step 7：发布时间聚类

检查集中投放、活动窗口和替代解释。

### Step 8：实体定位

确认分店、房型、入口、路线和坐标。

### Step 9：主张与亮点假设分层

按信息层级建立主张账本；亮点假设单独记录机制、条件、等级和反证，不得与已核事实混写。

### Step 10：交叉核验

使用官方运营信息、地图、交易页面和独立近期来源。

### Step 11：子模型、总成本与风险评估

先否决，再比较食宿行效用、组合角色、总成本、证据、推广、时效和可逆性。

### Step 12：形成建议组合

给出三至七项角色互补的强推荐、有条件推荐、候选待核、灵感与淘汰对象；不为凑数强行串联。

### Step 13：反事实与共同失败检查

检查天气、闭馆、晚到、疲劳、争执、预约失败或同一运营方故障时，哪些候选会一起失效，并设置缩短、替换和恢复路径。

### Step 14：建立复核与反馈任务

对当天交通、天气、营业、预约、施工和价格设置复核；旅行后把实际亮点、失败成本和假设误差写入独立旅例，不覆盖出发前记录。

## 16. 失败条件

一次运行在以下情况下必须标记为 `incomplete`：

- 没有完成实体消歧；
- 没有核验任何负面信息；
- 推荐仅依据一个平台；
- 推荐仅依据热度或平均评分；
- 易变化事实没有时间戳；
- 住宿未区分房型；
- 交通未核验运营方或末班信息；
- 对协调传播作出无证据的造假指控；
- 无法说明推荐如何匹配用户、同行情境和食宿行效用子模型；
- 只输出排名，未说明组合角色、最小可行版本、总成本或退出恢复方式；
- 把亮点假设写成已发生结果、统计概率或效果保证；
- 把本可避免的伤害、欺骗、越界或严重失配事后包装成亮点；
- 未检查天气、预约、交通、运营方或体力导致的共同失败；
- 旅行后反馈覆盖了出发前假设，导致无法审计判断误差。

## 17. 质量门槛

运行结束前逐项回答：

```yaml
quality_gate:
  user_utility_explicit: true|false
  relationship_context_recorded: true|false
  portfolio_roles_explicit: true|false
  highlight_hypotheses_calibrated: true|false
  total_cost_and_minimum_version_recorded: true|false
  common_failure_and_exit_paths_checked: true|false
  platform_access_disclosed: true|false
  rule_execution_layers_separated: true|false
  hard_vetoes_checked: true|false
  entity_resolution_complete: true|false
  independent_sources_sufficient: true|false
  local_source_assessment_done: true|false
  template_and_coordination_review_done: true|false
  negative_evidence_checked: true|false
  official_operational_verification_done: true|false
  freshness_recorded: true|false
  uncertainty_preserved: true|false
  recheck_plan_created: true|false
  pretrip_hypothesis_separated_from_posttrip_result: true|false
```

任一关键项为 `false` 时，不得给出高置信最终推荐。

## 18. 项目治理

- 本专项宪法受总宪法 `CONSTITUTION.md` 约束；冲突时不得自行降低标准；
- 本宪法优先于单次任务中的模糊指令；
- 用户可明确覆盖权重，但不能覆盖安全、隐私、证据分层、亮点假设校准和禁止无依据指控等底线；
- 宪法修改必须在独立分支进行，并说明修改原因、行为影响和迁移要求；
- 所有历史运行保持不可变，规范更新不得倒改过去输出；
- 评分模型、状态枚举或候选卡字段更新后，必须提高版本号、同步 schema、模板和示例，并记录迁移要求。

## 19. 最终判断准则

一个好的社媒旅行推荐，不是找到最热视频，而是能够回答：

1. 这个对象究竟是哪一家店、哪个房型、哪个入口或哪条路线？
2. 谁在推荐，他与当地有什么可观察的持续联系？
3. 推荐内容是否具体、原创、平衡，还是模板化营销？
4. 多篇评价是否独立，还是集中投放或素材复用？
5. 哪些是事实，哪些是主观体验，哪些只是推断？
6. 它可能贡献什么亮点或功能价值，依据的机制和反证条件是什么？
7. 它为什么符合用户、同行情境和食宿行效用子模型？
8. 它在建议组合中承担什么角色，能否单独成立？
9. 它的最小可行版本、总成本、退出与恢复路径是什么？
10. 哪些条件变化后，推荐不再成立，用户出发前还必须核验什么？

只有这些问题得到可追溯回答，候选才有资格进入最终建议。

## 20. 修订记录

| 版本 | 日期 | 变更 | 理由 |
|---|---|---|---|
| 2.0.0 | 2026-07-15 | 将食宿行效用定位为总宪法下的候选筛选子模型；加入亮点假设、组合角色、总成本、最小可行版本、共同失败、退出恢复与前后反馈分离；同步推荐状态和候选卡字段 | 对齐总宪法 2.1.0 的亮点导向，同时防止社媒评分重新支配完整旅程或把亮点写成不可证伪的效果保证 |
| 1.2.0 | 2026-07-15 | 增加总宪法从属关系、平台访问与样本披露协议、名义规则与实际执行五层协议，并扩展质量门 | 把本地 1.2.0 以后形成的查询能力边界和现场规则判断边界传播到可执行专项规范，避免远端 1.1.0 scaffold 覆盖后出现治理倒退 |
| 1.1.0 | 2026-07-14 | 临时仓库 scaffold 基线：建立 Article 0、食宿行效用函数、社媒证据与实体解析工作流 | 为独立 Traveler 仓库尚不可用时提供可迁移的完整项目结构 |
