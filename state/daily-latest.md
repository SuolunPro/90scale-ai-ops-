# 九十刻度4.0 AI运维日报｜2026-12-13 14:00:50 北京时间

**WARN** · 当前故障 无明确故障 · 风险 sources、settlement

| 项目 | 状态 | 最新证据时间（北京时间） | 结果 |
| --- | --- | --- | --- |
| 公开主引擎 | PASS | 2026-12-13 14:00:50 | 今日 10 次，成功 9、失败 0、取消 1、运行或排队 0。最近成功结束 2026-12-13T05:47:55Z [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/49073272042) |
| 在售预测刷新 | PASS | 2026-12-13 14:00:28 | 销售窗口 OPEN，公开 main 快照 2026-12-13T05:33:42Z，最近有证据的生产计划点 2026-12-13T13:12:00+08:00 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/49074397511) |
| 赛事池完整性 | UNKNOWN | 2026-12-13 14:00:28 | 2026-12-13 正式站 20 场，待预测 0 场，已取证在售赛号 17 个，体彩官方名单待确认 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/49074397511) |
| 逐场采集与匹配 | WARN | 2026-12-13 13:33:42 | 统计来自正式快照。HTTP 可达性独立记录，资料时效以采集时间为准。 [证据](https://suolunpro.github.io/data/engine4/latest.json) |
| 独立赛果核验及异常赛事 | WARN | 2026-12-13 14:00:50 | 已核验 28 场；未开赛 17 场；比赛中 0 场；完赛待核验 0 场；确认为完赛且超时 0 场；到期缺少核验 0 场；延期 0 场；取消 0 场；腰斩 0 场；官方作废 0 场；状态待核实 3 场 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/supabase-settlement-publisher.yml) |
| 公开 main 与正式站发布 | PASS | 2026-12-13 14:00:50 | latest 一致；sales/2026-12-13 一致 [证据](https://suolunpro.github.io/data/engine4/latest.json) |
| 公开自检自愈 | RECOVERED | 2026-12-13 14:00:28 | 公开审计回执 1 份，恢复证据 1 项 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/49074397511) |
| 旧独立复核归档 | RETIRED | 未知 | 旧日期文件仅供历史查阅，正式赛果沿用独立结算发布器 |
| 三核及试验引擎 | RETIRED | 未知 | 研究和影子产物不参与正式预测可用性判定 |
| 公开 FotMob 情报影子采集 | SKIP | 2026-12-13 03:34:45 | 影子产物 20 场，逐场状态 {'failed': 20}。 [证据](https://github.com/SuolunPro/suolunpro.github.io/blob/main/data/engine4/intelligence/2026-12-13.json) |
| 双AI工单 | PASS | 2026-12-13 14:00:50 | 待领取 0，处理中 0，累计完成 5。按当前故障建单。 [证据](https://github.com/SuolunPro/90scale-ai-ops-/tree/main/tasks) |
| 私人仓库残留运行与额度 | SKIP | 2026-12-13 14:00:50 | 今日 8 条运行记录，其中跳过 0 条。实际计费分钟待账单核实。 [证据](https://github.com/SuolunPro/90scale-engine/actions) |
| 上游端点可达性 | UNKNOWN | 2026-12-13 14:00:50 | 以下仅为巡检节点的 HTTP 响应，实际采集以逐场正式数据为准。 |

## 逐场覆盖

| 字段 | 可用 / 总数 | 缺失 | 陈旧 | 身份冲突 | 待核验或无效 |
| --- | --- | --- | --- | --- | --- |
| 体彩普通SP | 25/25 (100.0%) | 0 | 0 | 0 | 0 |
| 体彩让球SP | 25/25 (100.0%) | 0 | 0 | 0 | 0 |
| William Hill | 25/25 (100.0%) | 0 | 0 | 0 | 0 |
| 澳门亚盘及水位 | 25/25 (100.0%) | 0 | 0 | 0 | 0 |
| 澳门大小球及水位 | 25/25 (100.0%) | 0 | 0 | 0 | 0 |
| 必发指数 | 15/25 (60.0%) | 10 | 0 | 0 | 0 |
| FotMob赛事匹配 | 0/25 (0.0%) | 25 | 0 | 0 | 0 |
| FotMob xG | 0/25 (0.0%) | 25 | 0 | 0 | 0 |
| 赛事身份核验 | 17/25 (68.0%) | 0 | 0 | 0 | 8 |

必发赛号（销售日 / 编号）

- 缺失 2026-12-13 / 001、2026-12-13 / 002、2026-12-13 / 003、2026-12-13 / 004、2026-12-13 / 013、2026-12-14 / 002、2026-12-14 / 003、2026-12-14 / 004、2026-12-14 / 005、2026-12-14 / 006

- 已核实在售待补 · 004、013

- 必发补采 2026-12-13:001,002,003,004,005,006,007,008,009,010,011,012,013,014,015,016,017,018,019,020 · 派发接受 True · 正式站恢复 无已验证恢复
  - 001 · fixture_mapping_unavailable
  - 002 · fixture_mapping_unavailable
  - 003 · fixture_mapping_unavailable
  - 004 · fixture_mapping_unavailable
  - 005 · fixture_mapping_unavailable
  - 006 · fixture_mapping_unavailable
  - 007 · fixture_mapping_unavailable
  - 008 · fixture_mapping_unavailable
  - 009 · fixture_mapping_unavailable
  - 010 · fixture_mapping_unavailable
  - 011 · fixture_mapping_unavailable
  - 012 · fixture_mapping_unavailable
  - 013 · fixture_mapping_unavailable
  - 014 · fixture_mapping_unavailable
  - 015 · fixture_mapping_unavailable
  - 016 · fixture_mapping_unavailable
  - 017 · fixture_mapping_unavailable
  - 018 · fixture_mapping_unavailable
  - 019 · fixture_mapping_unavailable
  - 020 · collection_failed

- 必发补采 2026-12-13:001,002,003,004,013,019 · 派发接受 True · 正式站恢复 019
  - 001 · source_market_missing
  - 002 · source_market_missing
  - 003 · source_market_missing
  - 004 · fixture_mapping_unavailable
  - 013 · identity_or_timestamp_not_verified
  - 019 · verified

- 必发补采 2026-12-13:001,002,003,004,013 · 派发接受 True · 正式站恢复 无已验证恢复
  - 001 · source_market_missing
  - 002 · collection_failed
  - 003 · source_market_missing
  - 004 · source_market_missing
  - 013 · identity_or_timestamp_not_verified

- 必发补采 2026-12-13:003,004,013 · 派发接受 True · 正式站恢复 无已验证恢复
  - 003 · source_market_missing
  - 004 · source_market_missing
  - 013 · identity_or_timestamp_not_verified

## 上游端点探测

- 体彩官方接口 · HTTP 567 · 1797 ms
- 球来了镜像 · HTTP 0 · 0 ms
- FotMob · HTTP 401 · 209 ms
- 澳客竞彩 · HTTP 200 · 1732 ms

- 赛果身份或比分待复核 · 2026-12-12 / 009、2026-12-12 / 020

- 赛事状态待核实 · 2026-12-13 / 001、2026-12-13 / 002、2026-12-13 / 003

- 已取得发布证据 · 回执 49071256453 · 目前正式站快照 2026-12-13 13:33:42。 [公开审计](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/49071256453)

- 仍待复验 · 回执 49073177637 · 目前正式站快照 2026-12-13 13:33:42。 [公开审计](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/49073177637)

DeepSeek 账本估算 · 当日 ¥0.048870（12 次） · 当月 ¥0.751016（156 次） · 内部预算 ¥10.00。账本记录截至 2026-12-13 08:45:43。
