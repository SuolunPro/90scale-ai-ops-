# 九十刻度4.0 AI运维日报｜2026-12-27 03:30:39 北京时间

**FAIL** · 当前故障 sources、settlement · 风险 无

| 项目 | 状态 | 最新证据时间（北京时间） | 结果 |
| --- | --- | --- | --- |
| 公开主引擎 | UNKNOWN | 2026-12-27 03:30:39 | 今日 3 次，成功 3、失败 0、取消 0、运行或排队 0。最近成功结束 2026-12-26T19:10:39Z [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/51994842882) |
| 在售预测刷新 | UNKNOWN | 2026-12-27 03:10:59 | 销售窗口 OPEN，公开 main 快照 2026-12-26T16:27:22Z，最近有证据的生产计划点 未知 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/51995013025) |
| 赛事池完整性 | UNKNOWN | 2026-12-27 03:10:59 | 2026-12-27 正式站 6 场，待预测 0 场，已取证在售赛号 6 个，体彩官方名单待确认 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/51995013025) |
| 逐场采集与匹配 | FAIL | 2026-12-27 00:27:22 | 统计来自正式快照。HTTP 可达性独立记录，资料时效以采集时间为准。 [证据](https://suolunpro.github.io/data/engine4/latest.json) |
| 独立赛果核验及异常赛事 | FAIL | 2026-12-27 03:30:39 | 已核验 15 场；未开赛 7 场；比赛中 0 场；完赛待核验 0 场；确认为完赛且超时 0 场；到期缺少核验 1 场；延期 0 场；取消 0 场；腰斩 0 场；官方作废 0 场；状态待核实 0 场 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/supabase-settlement-publisher.yml) |
| 公开 main 与正式站发布 | PASS | 2026-12-27 03:30:39 | latest 一致；sales/2026-12-27 一致 [证据](https://suolunpro.github.io/data/engine4/latest.json) |
| 公开自检自愈 | SKIP | 2026-12-27 03:10:59 | 公开审计回执 1 份，恢复证据 0 项 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/51995013025) |
| 旧独立复核归档 | RETIRED | 未知 | 旧日期文件仅供历史查阅，正式赛果沿用独立结算发布器 |
| 三核及试验引擎 | RETIRED | 未知 | 研究和影子产物不参与正式预测可用性判定 |
| 公开 FotMob 情报影子采集 | SKIP | 2026-12-27 00:50:23 | 影子产物 6 场，逐场状态 {'failed': 6}。 [证据](https://github.com/SuolunPro/suolunpro.github.io/blob/main/data/engine4/intelligence/2026-12-27.json) |
| 双AI工单 | PASS | 2026-12-27 03:30:39 | 待领取 0，处理中 0，累计完成 5。按当前故障建单。 [证据](https://github.com/SuolunPro/90scale-ai-ops-/tree/main/tasks) |
| 私人仓库残留运行与额度 | SKIP | 2026-12-27 03:30:39 | 今日 2 条运行记录，其中跳过 0 条。实际计费分钟待账单核实。 [证据](https://github.com/SuolunPro/90scale-engine/actions) |
| 上游端点可达性 | UNKNOWN | 2026-12-27 03:30:39 | 以下仅为巡检节点的 HTTP 响应，实际采集以逐场正式数据为准。 |

## 逐场覆盖

| 字段 | 可用 / 总数 | 缺失 | 陈旧 | 身份冲突 | 待核验或无效 |
| --- | --- | --- | --- | --- | --- |
| 体彩普通SP | 9/10 (90.0%) | 1 | 0 | 0 | 0 |
| 体彩让球SP | 10/10 (100.0%) | 0 | 0 | 0 | 0 |
| William Hill | 0/10 (0.0%) | 0 | 10 | 0 | 0 |
| 澳门亚盘及水位 | 0/10 (0.0%) | 0 | 10 | 0 | 0 |
| 澳门大小球及水位 | 0/10 (0.0%) | 0 | 10 | 0 | 0 |
| 必发指数 | 0/10 (0.0%) | 10 | 0 | 0 | 0 |
| FotMob赛事匹配 | 0/10 (0.0%) | 10 | 0 | 0 | 0 |
| FotMob xG | 0/10 (0.0%) | 10 | 0 | 0 | 0 |
| 赛事身份核验 | 6/10 (60.0%) | 0 | 0 | 0 | 4 |

必发赛号（销售日 / 编号）

- 缺失 2026-12-27 / 001、2026-12-27 / 002、2026-12-27 / 003、2026-12-27 / 004、2026-12-27 / 005、2026-12-27 / 006、2026-12-28 / 001、2026-12-28 / 002、2026-12-28 / 003、2026-12-28 / 004

- 已核实在售待补 · 001、002、003、004、005、006

## 上游端点探测

- 体彩官方接口 · HTTP 567 · 1493 ms
- 球来了镜像 · HTTP 0 · 0 ms
- FotMob · HTTP 403 · 161 ms
- 澳客竞彩 · HTTP 405 · 881 ms

DeepSeek 账本估算 · 当日 ¥0.000000（0 次） · 当月 ¥1.150164（240 次） · 内部预算 ¥10.00。账本记录截至 2026-12-20 07:30:50。
