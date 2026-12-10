# 九十刻度4.0 AI运维日报｜2026-12-10 13:50:26 北京时间

**WARN** · 当前故障 无明确故障 · 风险 sources、settlement、self_heal

| 项目 | 状态 | 最新证据时间（北京时间） | 结果 |
| --- | --- | --- | --- |
| 公开主引擎 | PASS | 2026-12-10 13:50:26 | 今日 10 次，成功 10、失败 0、取消 0、运行或排队 0。最近成功结束 2026-12-10T05:31:39Z [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/48480091211) |
| 在售预测刷新 | UNKNOWN | 2026-12-10 13:45:27 | 销售窗口 OPEN，公开 main 快照 2026-12-10T05:21:11Z，最近有证据的生产计划点 2026-12-10T13:12:00+08:00 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/48481939290) |
| 赛事池完整性 | UNKNOWN | 2026-12-10 13:45:27 | 2026-12-10 正式站 10 场，待预测 0 场，已取证在售赛号 10 个，体彩官方名单待确认 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/48481939290) |
| 逐场采集与匹配 | WARN | 2026-12-10 13:21:11 | 统计来自正式快照。HTTP 可达性独立记录，资料时效以采集时间为准。 [证据](https://suolunpro.github.io/data/engine4/latest.json) |
| 独立赛果核验及异常赛事 | WARN | 2026-12-10 13:50:26 | 已核验 20 场；未开赛 10 场；比赛中 0 场；完赛待核验 0 场；确认为完赛且超时 0 场；到期缺少核验 0 场；延期 0 场；取消 0 场；腰斩 0 场；官方作废 0 场；状态待核实 0 场 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/supabase-settlement-publisher.yml) |
| 公开 main 与正式站发布 | PASS | 2026-12-10 13:50:26 | latest 一致；sales/2026-12-10 一致 [证据](https://suolunpro.github.io/data/engine4/latest.json) |
| 公开自检自愈 | WARN | 2026-12-10 13:45:27 | 公开审计回执 1 份，恢复证据 0 项 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/48481939290) |
| 旧独立复核归档 | RETIRED | 未知 | 旧日期文件仅供历史查阅，正式赛果沿用独立结算发布器 |
| 三核及试验引擎 | RETIRED | 未知 | 研究和影子产物不参与正式预测可用性判定 |
| 公开 FotMob 情报影子采集 | SKIP | 2026-12-10 01:53:00 | 影子产物 8 场，逐场状态 {'failed': 8}。 [证据](https://github.com/SuolunPro/suolunpro.github.io/blob/main/data/engine4/intelligence/2026-12-10.json) |
| 双AI工单 | PASS | 2026-12-10 13:50:26 | 待领取 0，处理中 0，累计完成 5。按当前故障建单。 [证据](https://github.com/SuolunPro/90scale-ai-ops-/tree/main/tasks) |
| 私人仓库残留运行与额度 | SKIP | 2026-12-10 13:50:26 | 今日 1 条运行记录，其中跳过 0 条。实际计费分钟待账单核实。 [证据](https://github.com/SuolunPro/90scale-engine/actions) |
| 上游端点可达性 | UNKNOWN | 2026-12-10 13:50:26 | 以下仅为巡检节点的 HTTP 响应，实际采集以逐场正式数据为准。 |

## 逐场覆盖

| 字段 | 可用 / 总数 | 缺失 | 陈旧 | 身份冲突 | 待核验或无效 |
| --- | --- | --- | --- | --- | --- |
| 体彩普通SP | 9/10 (90.0%) | 1 | 0 | 0 | 0 |
| 体彩让球SP | 10/10 (100.0%) | 0 | 0 | 0 | 0 |
| William Hill | 8/10 (80.0%) | 0 | 2 | 0 | 0 |
| 澳门亚盘及水位 | 8/10 (80.0%) | 0 | 2 | 0 | 0 |
| 澳门大小球及水位 | 8/10 (80.0%) | 0 | 2 | 0 | 0 |
| 必发指数 | 5/10 (50.0%) | 5 | 0 | 0 | 0 |
| FotMob赛事匹配 | 0/10 (0.0%) | 10 | 0 | 0 | 0 |
| FotMob xG | 0/10 (0.0%) | 10 | 0 | 0 | 0 |
| 赛事身份核验 | 6/10 (60.0%) | 0 | 0 | 2 | 2 |

必发赛号（销售日 / 编号）

- 缺失 2026-12-10 / 002、2026-12-10 / 004、2026-12-10 / 005、2026-12-10 / 007、2026-12-10 / 009

- 已核实在售待补 · 004、005、007

- 必发补采 2026-12-10:001,003,004,006,007,008 · 派发接受 True · 正式站恢复 无已验证恢复
  - 001 · source_market_missing
  - 003 · source_market_missing
  - 004 · source_market_missing
  - 006 · source_market_missing
  - 007 · source_market_missing
  - 008 · source_market_missing

- 必发补采 2026-12-10:003,004,005,007,008,010 · 派发接受 True · 正式站恢复 003、008、010
  - 003 · verified
  - 004 · identity_or_timestamp_not_verified
  - 005 · identity_or_timestamp_not_verified
  - 007 · identity_or_timestamp_not_verified
  - 008 · verified
  - 010 · verified

- 必发补采 2026-12-10:004,005,007 · 派发接受 True · 正式站恢复 无已验证恢复
  - 004 · fixture_mapping_unavailable
  - 005 · fixture_mapping_unavailable
  - 007 · fixture_mapping_unavailable

- 必发补采 2026-12-10:004,005,007 · 派发接受 True · 正式站恢复 无已验证恢复
  - 004 · identity_or_timestamp_not_verified
  - 005 · identity_or_timestamp_not_verified
  - 007 · identity_or_timestamp_not_verified

## 上游端点探测

- 体彩官方接口 · HTTP 567 · 2870 ms
- 球来了镜像 · HTTP 200 · 1797 ms
- FotMob · HTTP 401 · 275 ms
- 澳客竞彩 · HTTP 200 · 1491 ms

- 赛果身份或比分待复核 · 2026-12-09 / 006、2026-12-09 / 007、2026-12-09 / 008、2026-12-09 / 009、2026-12-09 / 010

- 仍待复验 · 回执 48478110883 · 目前正式站快照 2026-12-10 13:21:11。 [公开审计](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/48478110883)

- 仍待复验 · 回执 48480025549 · 目前正式站快照 2026-12-10 13:21:11。 [公开审计](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/48480025549)

DeepSeek 账本估算 · 当日 ¥0.059582（12 次） · 当月 ¥0.581312（120 次） · 内部预算 ¥10.00。账本记录截至 2026-12-10 11:30:33。
