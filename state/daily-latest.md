# 九十刻度4.0 AI运维日报｜2026-12-09 09:21:43 北京时间

**WARN** · 当前故障 无明确故障 · 风险 engine_fresh、sources

| 项目 | 状态 | 最新证据时间（北京时间） | 结果 |
| --- | --- | --- | --- |
| 公开主引擎 | UNKNOWN | 2026-12-09 09:21:43 | 今日 4 次，成功 0、失败 4、取消 0、运行或排队 0。最近成功结束 未知 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/build-engine4.yml) |
| 在售预测刷新 | WARN | 2026-12-09 09:15:24 | 销售窗口 OPEN，公开 main 快照 2026-12-08T13:57:03Z，最近有证据的生产计划点 2026-12-09T09:12:00+08:00，新销售日已确认开售，今日快照缺失 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/48203211717) |
| 赛事池完整性 | UNKNOWN | 2026-12-09 09:15:24 | 2026-12-08 正式站 10 场，待预测 0 场，已取证在售赛号 0 个，体彩官方名单待确认 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/48203211717) |
| 逐场采集与匹配 | WARN | 2026-12-08 21:57:03 | 统计来自正式快照。HTTP 可达性独立记录，资料时效以采集时间为准。 [证据](https://suolunpro.github.io/data/engine4/latest.json) |
| 独立赛果核验及异常赛事 | PASS | 2026-12-09 09:21:43 | 已核验 15 场；未开赛 7 场；比赛中 0 场；完赛待核验 0 场；确认为完赛且超时 0 场；到期缺少核验 0 场；延期 0 场；取消 0 场；腰斩 0 场；官方作废 0 场；状态待核实 0 场 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/supabase-settlement-publisher.yml) |
| 公开 main 与正式站发布 | PASS | 2026-12-09 09:21:43 | latest 一致；sales/2026-12-08 一致 [证据](https://suolunpro.github.io/data/engine4/latest.json) |
| 公开自检自愈 | SKIP | 2026-12-09 09:15:24 | 公开审计回执 1 份，恢复证据 0 项 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/48203211717) |
| 旧独立复核归档 | RETIRED | 未知 | 旧日期文件仅供历史查阅，正式赛果沿用独立结算发布器 |
| 三核及试验引擎 | RETIRED | 未知 | 研究和影子产物不参与正式预测可用性判定 |
| 公开 FotMob 情报影子采集 | SKIP | 未知 | 影子产物 0 场，逐场状态 {}。 [证据](https://github.com/SuolunPro/suolunpro.github.io/blob/main/data/engine4/intelligence/2026-12-09.json) |
| 双AI工单 | PASS | 2026-12-09 09:21:43 | 待领取 0，处理中 0，累计完成 5。按当前故障建单。 [证据](https://github.com/SuolunPro/90scale-ai-ops-/tree/main/tasks) |
| 私人仓库残留运行与额度 | SKIP | 2026-12-09 09:21:43 | 今日 1 条运行记录，其中跳过 0 条。实际计费分钟待账单核实。 [证据](https://github.com/SuolunPro/90scale-engine/actions) |
| 上游端点可达性 | UNKNOWN | 2026-12-09 09:21:43 | 以下仅为巡检节点的 HTTP 响应，实际采集以逐场正式数据为准。 |

## 逐场覆盖

| 字段 | 可用 / 总数 | 缺失 | 陈旧 | 身份冲突 | 待核验或无效 |
| --- | --- | --- | --- | --- | --- |
| 体彩普通SP | 15/17 (88.2%) | 2 | 0 | 0 | 0 |
| 体彩让球SP | 17/17 (100.0%) | 0 | 0 | 0 | 0 |
| William Hill | 10/17 (58.8%) | 0 | 7 | 0 | 0 |
| 澳门亚盘及水位 | 10/17 (58.8%) | 0 | 7 | 0 | 0 |
| 澳门大小球及水位 | 10/17 (58.8%) | 0 | 7 | 0 | 0 |
| 必发指数 | 7/17 (41.2%) | 10 | 0 | 0 | 0 |
| FotMob赛事匹配 | 0/17 (0.0%) | 17 | 0 | 0 | 0 |
| FotMob xG | 0/17 (0.0%) | 17 | 0 | 0 | 0 |
| 赛事身份核验 | 7/17 (41.2%) | 0 | 0 | 0 | 10 |

必发赛号（销售日 / 编号）

- 缺失 2026-12-08 / 001、2026-12-08 / 005、2026-12-08 / 009、2026-12-09 / 002、2026-12-09 / 004、2026-12-09 / 005、2026-12-09 / 006、2026-12-09 / 007、2026-12-09 / 008、2026-12-09 / 009

- 已核实在售待补 · 002、004、005、006、007、008、009

## 上游端点探测

- 体彩官方接口 · HTTP 567 · 2886 ms
- 球来了镜像 · HTTP 0 · 0 ms
- FotMob · HTTP 401 · 270 ms
- 澳客竞彩 · HTTP 405 · 896 ms

DeepSeek 账本估算 · 当日 ¥0.021724（5 次） · 当月 ¥0.487098（101 次） · 内部预算 ¥10.00。账本记录截至 2026-12-09 07:45:34。
