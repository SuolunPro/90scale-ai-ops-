# 九十刻度4.0 AI运维日报｜2026-12-11 15:42:52 北京时间

**WARN** · 当前故障 无明确故障 · 风险 sources、settlement

| 项目 | 状态 | 最新证据时间（北京时间） | 结果 |
| --- | --- | --- | --- |
| 公开主引擎 | PASS | 2026-12-11 15:42:52 | 今日 16 次，成功 13、失败 1、取消 1、运行或排队 1。最近成功结束 2026-12-11T07:36:53Z [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/48734865695) |
| 在售预测刷新 | UNKNOWN | 2026-12-11 15:30:25 | 销售窗口 OPEN，公开 main 快照 2026-12-11T07:36:09Z，最近有证据的生产计划点 2026-12-11T15:12:00+08:00 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/48736838694) |
| 赛事池完整性 | UNKNOWN | 2026-12-11 15:30:25 | 2026-12-11 正式站 8 场，待预测 0 场，已取证在售赛号 8 个，体彩官方名单待确认 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/48736838694) |
| 逐场采集与匹配 | WARN | 2026-12-11 15:36:09 | 统计来自正式快照。HTTP 可达性独立记录，资料时效以采集时间为准。 [证据](https://suolunpro.github.io/data/engine4/latest.json) |
| 独立赛果核验及异常赛事 | WARN | 2026-12-11 15:42:52 | 已核验 20 场；未开赛 8 场；比赛中 0 场；完赛待核验 0 场；确认为完赛且超时 0 场；到期缺少核验 0 场；延期 0 场；取消 0 场；腰斩 0 场；官方作废 0 场；状态待核实 0 场 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/supabase-settlement-publisher.yml) |
| 公开 main 与正式站发布 | PASS | 2026-12-11 15:42:52 | latest 一致；sales/2026-12-11 一致 [证据](https://suolunpro.github.io/data/engine4/latest.json) |
| 公开自检自愈 | UNKNOWN | 2026-12-11 15:30:25 | 公开审计回执 1 份，恢复证据 0 项 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/48736838694) |
| 旧独立复核归档 | RETIRED | 未知 | 旧日期文件仅供历史查阅，正式赛果沿用独立结算发布器 |
| 三核及试验引擎 | RETIRED | 未知 | 研究和影子产物不参与正式预测可用性判定 |
| 公开 FotMob 情报影子采集 | SKIP | 2026-12-11 03:36:46 | 影子产物 8 场，逐场状态 {'failed': 8}。 [证据](https://github.com/SuolunPro/suolunpro.github.io/blob/main/data/engine4/intelligence/2026-12-11.json) |
| 双AI工单 | PASS | 2026-12-11 15:42:52 | 待领取 0，处理中 0，累计完成 5。按当前故障建单。 [证据](https://github.com/SuolunPro/90scale-ai-ops-/tree/main/tasks) |
| 私人仓库残留运行与额度 | SKIP | 2026-12-11 15:42:52 | 今日 3 条运行记录，其中跳过 2 条。实际计费分钟待账单核实。 [证据](https://github.com/SuolunPro/90scale-engine/actions) |
| 上游端点可达性 | UNKNOWN | 2026-12-11 15:42:52 | 以下仅为巡检节点的 HTTP 响应，实际采集以逐场正式数据为准。 |

## 逐场覆盖

| 字段 | 可用 / 总数 | 缺失 | 陈旧 | 身份冲突 | 待核验或无效 |
| --- | --- | --- | --- | --- | --- |
| 体彩普通SP | 25/25 (100.0%) | 0 | 0 | 0 | 0 |
| 体彩让球SP | 25/25 (100.0%) | 0 | 0 | 0 | 0 |
| William Hill | 24/25 (96.0%) | 1 | 0 | 0 | 0 |
| 澳门亚盘及水位 | 24/25 (96.0%) | 1 | 0 | 0 | 0 |
| 澳门大小球及水位 | 24/25 (96.0%) | 1 | 0 | 0 | 0 |
| 必发指数 | 6/25 (24.0%) | 19 | 0 | 0 | 0 |
| FotMob赛事匹配 | 0/25 (0.0%) | 25 | 0 | 0 | 0 |
| FotMob xG | 0/25 (0.0%) | 25 | 0 | 0 | 0 |
| 赛事身份核验 | 8/25 (32.0%) | 0 | 0 | 0 | 17 |

必发赛号（销售日 / 编号）

- 缺失 2026-12-11 / 001、2026-12-11 / 007、2026-12-12 / 001、2026-12-12 / 002、2026-12-12 / 003、2026-12-12 / 004、2026-12-12 / 006、2026-12-12 / 007、2026-12-12 / 008、2026-12-12 / 009、2026-12-12 / 010、2026-12-12 / 011、2026-12-12 / 012、2026-12-12 / 013、2026-12-12 / 015、2026-12-12 / 016、2026-12-12 / 017、2026-12-12 / 018、2026-12-12 / 019

- 已核实在售待补 · 001、007

- 必发补采 2026-12-11:001,002,003,005,007 · 派发接受 True · 正式站恢复 002、003、005
  - 001 · fixture_mapping_unavailable
  - 002 · verified
  - 003 · verified
  - 005 · verified
  - 007 · fixture_mapping_unavailable

- 必发补采 2026-12-11:001,007 · 派发接受 True · 正式站恢复 无已验证恢复
  - 001 · fixture_mapping_unavailable
  - 007 · fixture_mapping_unavailable

- 必发补采 2026-12-11:001,007 · 派发接受 True · 正式站恢复 无已验证恢复
  - 001 · fixture_mapping_unavailable
  - 007 · fixture_mapping_unavailable

- 必发补采 2026-12-11:001,007 · 派发接受 True · 正式站恢复 无已验证恢复
  - 001 · fixture_mapping_unavailable
  - 007 · fixture_mapping_unavailable

- 必发补采 2026-12-11:001,007 · 派发接受 True · 正式站恢复 无已验证恢复
  - 001 · fixture_mapping_unavailable
  - 007 · fixture_mapping_unavailable

## 上游端点探测

- 体彩官方接口 · HTTP 567 · 3290 ms
- 球来了镜像 · HTTP 0 · 0 ms
- FotMob · HTTP 401 · 194 ms
- 澳客竞彩 · HTTP 405 · 988 ms

- 赛果身份或比分待复核 · 2026-12-09 / 006、2026-12-09 / 007、2026-12-09 / 008、2026-12-09 / 009、2026-12-09 / 010、2026-12-10 / 001、2026-12-10 / 002、2026-12-10 / 003、2026-12-10 / 004、2026-12-10 / 006、2026-12-10 / 007、2026-12-10 / 008、2026-12-10 / 009

- 仍待复验 · 回执 48734792605 · 目前正式站快照 2026-12-11 15:36:09。 [公开审计](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/48734792605)

DeepSeek 账本估算 · 当日 ¥0.057416（12 次） · 当月 ¥0.638728（132 次） · 内部预算 ¥10.00。账本记录截至 2026-12-11 10:15:41。
