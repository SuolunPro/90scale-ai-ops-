# 九十刻度4.0 AI运维日报｜2027-01-01 05:27:32 北京时间

**WARN** · 当前故障 无明确故障 · 风险 settlement

| 项目 | 状态 | 最新证据时间（北京时间） | 结果 |
| --- | --- | --- | --- |
| 公开主引擎 | UNKNOWN | 2027-01-01 05:27:32 | 今日 2 次，成功 2、失败 0、取消 0、运行或排队 0。最近成功结束 2026-12-31T17:53:13Z [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/53011844114) |
| 在售预测刷新 | UNKNOWN | 2026-12-31 21:51:06 | 销售窗口 UNKNOWN，公开 main 快照 2026-12-31T13:51:06Z，最近有证据的生产计划点 未知 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/public-refresh-audit.yml) |
| 赛事池完整性 | UNKNOWN | 未知 | 2027-01-01 正式站 9 场，待预测 0 场，已取证在售赛号 0 个，体彩官方名单待确认 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/public-refresh-audit.yml) |
| 逐场采集与匹配 | PASS | 2026-12-31 21:51:06 | 统计来自正式快照。HTTP 可达性独立记录，资料时效以采集时间为准。 [证据](https://suolunpro.github.io/data/engine4/latest.json) |
| 独立赛果核验及异常赛事 | WARN | 2027-01-01 05:27:32 | 已核验 10 场；未开赛 9 场；比赛中 0 场；完赛待核验 0 场；确认为完赛且超时 0 场；到期缺少核验 0 场；延期 0 场；取消 0 场；腰斩 0 场；官方作废 0 场；状态待核实 0 场 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/supabase-settlement-publisher.yml) |
| 公开 main 与正式站发布 | PASS | 2027-01-01 05:27:32 | latest 一致；sales/2027-01-01 一致 [证据](https://suolunpro.github.io/data/engine4/latest.json) |
| 公开自检自愈 | UNKNOWN | 未知 | 公开审计回执 0 份，恢复证据 0 项 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/public-refresh-audit.yml) |
| 旧独立复核归档 | RETIRED | 未知 | 旧日期文件仅供历史查阅，正式赛果沿用独立结算发布器 |
| 三核及试验引擎 | RETIRED | 未知 | 研究和影子产物不参与正式预测可用性判定 |
| 公开 FotMob 情报影子采集 | SKIP | 2027-01-01 03:53:25 | 影子产物 9 场，逐场状态 {'failed': 9}。 [证据](https://github.com/SuolunPro/suolunpro.github.io/blob/main/data/engine4/intelligence/2027-01-01.json) |
| 双AI工单 | PASS | 2027-01-01 05:27:32 | 待领取 0，处理中 0，累计完成 5。按当前故障建单。 [证据](https://github.com/SuolunPro/90scale-ai-ops-/tree/main/tasks) |
| 私人仓库残留运行与额度 | SKIP | 2027-01-01 05:27:32 | 今日 2 条运行记录，其中跳过 0 条。实际计费分钟待账单核实。 [证据](https://github.com/SuolunPro/90scale-engine/actions) |
| 上游端点可达性 | UNKNOWN | 2027-01-01 05:27:32 | 以下仅为巡检节点的 HTTP 响应，实际采集以逐场正式数据为准。 |

## 逐场覆盖

| 字段 | 可用 / 总数 | 缺失 | 陈旧 | 身份冲突 | 待核验或无效 |
| --- | --- | --- | --- | --- | --- |
| 体彩普通SP | 9/9 (100.0%) | 0 | 0 | 0 | 0 |
| 体彩让球SP | 9/9 (100.0%) | 0 | 0 | 0 | 0 |
| William Hill | 0/9 (0.0%) | 0 | 9 | 0 | 0 |
| 澳门亚盘及水位 | 0/9 (0.0%) | 0 | 9 | 0 | 0 |
| 澳门大小球及水位 | 0/9 (0.0%) | 0 | 9 | 0 | 0 |
| 必发指数 | 0/9 (0.0%) | 9 | 0 | 0 | 0 |
| FotMob赛事匹配 | 0/9 (0.0%) | 9 | 0 | 0 | 0 |
| FotMob xG | 0/9 (0.0%) | 9 | 0 | 0 | 0 |
| 赛事身份核验 | 0/9 (0.0%) | 0 | 0 | 0 | 9 |

必发赛号（销售日 / 编号）

- 缺失 2027-01-01 / 001、2027-01-01 / 002、2027-01-01 / 003、2027-01-01 / 004、2027-01-01 / 005、2027-01-01 / 006、2027-01-01 / 007、2027-01-01 / 008、2027-01-01 / 009

## 上游端点探测

- 体彩官方接口 · HTTP 567 · 1888 ms
- 球来了镜像 · HTTP 200 · 1783 ms
- FotMob · HTTP 403 · 83 ms
- 澳客竞彩 · HTTP 405 · 992 ms

- 赛果身份或比分待复核 · 2026-12-30 / 007

DeepSeek 账本估算 · 当日 ¥0.000000（0 次） · 当月 ¥0.000000（0 次） · 内部预算 ¥10.00。账本记录截至 未知。
