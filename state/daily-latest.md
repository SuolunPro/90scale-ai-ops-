# 九十刻度4.0 AI运维日报｜2026-12-07 06:25:07 北京时间

**WARN** · 当前故障 无明确故障 · 风险 settlement

| 项目 | 状态 | 最新证据时间（北京时间） | 结果 |
| --- | --- | --- | --- |
| 公开主引擎 | UNKNOWN | 2026-12-07 06:25:07 | 今日 2 次，成功 2、失败 0、取消 0、运行或排队 0。最近成功结束 2026-12-06T18:43:22Z [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/47686950799) |
| 在售预测刷新 | UNKNOWN | 2026-12-07 01:51:50 | 销售窗口 UNKNOWN，公开 main 快照 2026-12-06T17:51:50Z，最近有证据的生产计划点 未知 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/public-refresh-audit.yml) |
| 赛事池完整性 | UNKNOWN | 未知 | 2026-12-07 正式站 5 场，待预测 0 场，已取证在售赛号 0 个，体彩官方名单待确认 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/public-refresh-audit.yml) |
| 逐场采集与匹配 | PASS | 2026-12-07 01:51:50 | 统计来自正式快照。HTTP 可达性独立记录，资料时效以采集时间为准。 [证据](https://suolunpro.github.io/data/engine4/latest.json) |
| 独立赛果核验及异常赛事 | WARN | 2026-12-07 06:25:07 | 已核验 45 场；未开赛 5 场；比赛中 0 场；完赛待核验 0 场；确认为完赛且超时 0 场；到期缺少核验 0 场；延期 0 场；取消 0 场；腰斩 0 场；官方作废 0 场；状态待核实 0 场 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/supabase-settlement-publisher.yml) |
| 公开 main 与正式站发布 | PASS | 2026-12-07 06:25:07 | latest 一致；sales/2026-12-07 一致 [证据](https://suolunpro.github.io/data/engine4/latest.json) |
| 公开自检自愈 | UNKNOWN | 未知 | 公开审计回执 0 份，恢复证据 0 项 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/public-refresh-audit.yml) |
| 旧独立复核归档 | RETIRED | 未知 | 旧日期文件仅供历史查阅，正式赛果沿用独立结算发布器 |
| 三核及试验引擎 | RETIRED | 未知 | 研究和影子产物不参与正式预测可用性判定 |
| 公开 FotMob 情报影子采集 | SKIP | 未知 | 影子产物 0 场，逐场状态 {}。 [证据](https://github.com/SuolunPro/suolunpro.github.io/blob/main/data/engine4/intelligence/2026-12-07.json) |
| 双AI工单 | PASS | 2026-12-07 06:25:07 | 待领取 0，处理中 0，累计完成 5。按当前故障建单。 [证据](https://github.com/SuolunPro/90scale-ai-ops-/tree/main/tasks) |
| 私人仓库残留运行与额度 | SKIP | 2026-12-07 06:25:07 | 今日 1 条运行记录，其中跳过 0 条。实际计费分钟待账单核实。 [证据](https://github.com/SuolunPro/90scale-engine/actions) |
| 上游端点可达性 | UNKNOWN | 2026-12-07 06:25:07 | 以下仅为巡检节点的 HTTP 响应，实际采集以逐场正式数据为准。 |

## 逐场覆盖

| 字段 | 可用 / 总数 | 缺失 | 陈旧 | 身份冲突 | 待核验或无效 |
| --- | --- | --- | --- | --- | --- |
| 体彩普通SP | 5/5 (100.0%) | 0 | 0 | 0 | 0 |
| 体彩让球SP | 5/5 (100.0%) | 0 | 0 | 0 | 0 |
| William Hill | 0/5 (0.0%) | 1 | 4 | 0 | 0 |
| 澳门亚盘及水位 | 0/5 (0.0%) | 1 | 4 | 0 | 0 |
| 澳门大小球及水位 | 0/5 (0.0%) | 1 | 4 | 0 | 0 |
| 必发指数 | 0/5 (0.0%) | 5 | 0 | 0 | 0 |
| FotMob赛事匹配 | 0/5 (0.0%) | 5 | 0 | 0 | 0 |
| FotMob xG | 0/5 (0.0%) | 5 | 0 | 0 | 0 |
| 赛事身份核验 | 0/5 (0.0%) | 0 | 0 | 0 | 5 |

必发赛号（销售日 / 编号）

- 缺失 2026-12-07 / 001、2026-12-07 / 002、2026-12-07 / 003、2026-12-07 / 004、2026-12-07 / 005

## 上游端点探测

- 体彩官方接口 · HTTP 567 · 1342 ms
- 球来了镜像 · HTTP 200 · 1678 ms
- FotMob · HTTP 401 · 223 ms
- 澳客竞彩 · HTTP 200 · 1035 ms

- 赛果身份或比分待复核 · 2026-12-05 / 004、2026-12-05 / 006、2026-12-05 / 008、2026-12-05 / 009、2026-12-05 / 010、2026-12-05 / 011、2026-12-05 / 013、2026-12-05 / 016、2026-12-05 / 017、2026-12-05 / 018、2026-12-05 / 019、2026-12-05 / 020、2026-12-06 / 001、2026-12-06 / 002、2026-12-06 / 004、2026-12-06 / 006、2026-12-06 / 007、2026-12-06 / 008、2026-12-06 / 009、2026-12-06 / 017、2026-12-06 / 018、2026-12-06 / 019、2026-12-06 / 022

DeepSeek 账本估算 · 当日 ¥0.035044（8 次） · 当月 ¥0.379300（80 次） · 内部预算 ¥10.00。账本记录截至 2026-12-07 05:45:37。
