# 九十刻度4.0 AI运维日报｜2026-12-12 15:47:03 北京时间

**WARN** · 当前故障 无明确故障 · 风险 pool_coverage、settlement

| 项目 | 状态 | 最新证据时间（北京时间） | 结果 |
| --- | --- | --- | --- |
| 公开主引擎 | UNKNOWN | 2026-12-12 15:47:03 | Actions 运行记录不可用 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/build-engine4.yml) |
| 在售预测刷新 | UNKNOWN | 未知 | 销售窗口 UNKNOWN，公开 main 快照 未知，最近有证据的生产计划点 未知 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/public-refresh-audit.yml) |
| 赛事池完整性 | WARN | 未知 | 2026-12-12 正式站 20 场，待预测 1 场，已取证在售赛号 0 个，体彩官方名单待确认 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/public-refresh-audit.yml) |
| 逐场采集与匹配 | PASS | 2026-12-12 14:26:10 | 统计来自正式快照。HTTP 可达性独立记录，资料时效以采集时间为准。 [证据](https://suolunpro.github.io/data/engine4/latest.json) |
| 独立赛果核验及异常赛事 | WARN | 2026-12-12 15:47:03 | 已核验 19 场；未开赛 17 场；比赛中 0 场；完赛待核验 0 场；确认为完赛且超时 0 场；到期缺少核验 0 场；延期 0 场；取消 0 场；腰斩 0 场；官方作废 0 场；状态待核实 2 场 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/supabase-settlement-publisher.yml) |
| 公开 main 与正式站发布 | UNKNOWN | 2026-12-12 15:47:03 | latest 未通过比对；sales/2026-12-12 未通过比对 [证据](https://suolunpro.github.io/data/engine4/latest.json) |
| 公开自检自愈 | UNKNOWN | 未知 | 公开审计回执 0 份，恢复证据 0 项 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/public-refresh-audit.yml) |
| 旧独立复核归档 | RETIRED | 未知 | 旧日期文件仅供历史查阅，正式赛果沿用独立结算发布器 |
| 三核及试验引擎 | RETIRED | 未知 | 研究和影子产物不参与正式预测可用性判定 |
| 公开 FotMob 情报影子采集 | SKIP | 2026-12-12 04:47:16 | 影子产物 17 场，逐场状态 {'failed': 17}。 [证据](https://github.com/SuolunPro/suolunpro.github.io/blob/main/data/engine4/intelligence/2026-12-12.json) |
| 双AI工单 | PASS | 2026-12-12 15:47:03 | 待领取 0，处理中 0，累计完成 5。按当前故障建单。 [证据](https://github.com/SuolunPro/90scale-ai-ops-/tree/main/tasks) |
| 私人仓库残留运行与额度 | SKIP | 2026-12-12 15:47:03 | 今日 1 条运行记录，其中跳过 0 条。实际计费分钟待账单核实。 [证据](https://github.com/SuolunPro/90scale-engine/actions) |
| 上游端点可达性 | UNKNOWN | 2026-12-12 15:47:03 | 以下仅为巡检节点的 HTTP 响应，实际采集以逐场正式数据为准。 |

## 逐场覆盖

| 字段 | 可用 / 总数 | 缺失 | 陈旧 | 身份冲突 | 待核验或无效 |
| --- | --- | --- | --- | --- | --- |
| 体彩普通SP | 39/40 (97.5%) | 1 | 0 | 0 | 0 |
| 体彩让球SP | 39/40 (97.5%) | 1 | 0 | 0 | 0 |
| William Hill | 38/40 (95.0%) | 2 | 0 | 0 | 0 |
| 澳门亚盘及水位 | 38/40 (95.0%) | 2 | 0 | 0 | 0 |
| 澳门大小球及水位 | 38/40 (95.0%) | 2 | 0 | 0 | 0 |
| 必发指数 | 15/40 (37.5%) | 25 | 0 | 0 | 0 |
| FotMob赛事匹配 | 0/40 (0.0%) | 40 | 0 | 0 | 0 |
| FotMob xG | 0/40 (0.0%) | 40 | 0 | 0 | 0 |
| 赛事身份核验 | 0/40 (0.0%) | 0 | 0 | 0 | 40 |

必发赛号（销售日 / 编号）

- 缺失 2026-12-12 / 004、2026-12-12 / 005、2026-12-12 / 009、2026-12-12 / 014、2026-12-12 / 020、2026-12-13 / 001、2026-12-13 / 002、2026-12-13 / 003、2026-12-13 / 004、2026-12-13 / 005、2026-12-13 / 006、2026-12-13 / 007、2026-12-13 / 008、2026-12-13 / 009、2026-12-13 / 010、2026-12-13 / 011、2026-12-13 / 012、2026-12-13 / 013、2026-12-13 / 014、2026-12-13 / 015、2026-12-13 / 016、2026-12-13 / 017、2026-12-13 / 018、2026-12-13 / 019、2026-12-13 / 020

## 上游端点探测

- 体彩官方接口 · HTTP 567 · 1067 ms
- 球来了镜像 · HTTP 200 · 1527 ms
- FotMob · HTTP 401 · 613 ms
- 澳客竞彩 · HTTP 200 · 1659 ms

- 赛果身份或比分待复核 · 2026-12-10 / 001、2026-12-10 / 002、2026-12-10 / 003、2026-12-10 / 004、2026-12-10 / 006、2026-12-10 / 007、2026-12-10 / 008、2026-12-10 / 009

- 赛事状态待核实 · 2026-12-12 / 002、2026-12-12 / 003

DeepSeek 账本估算 · 当日 ¥0.063418（12 次） · 当月 ¥0.702146（144 次） · 内部预算 ¥10.00。账本记录截至 2026-12-12 11:30:27。
