# 九十刻度4.0 AI运维日报｜2026-12-08 12:30:15 北京时间

**WARN** · 当前故障 无明确故障 · 风险 sources、settlement

| 项目 | 状态 | 最新证据时间（北京时间） | 结果 |
| --- | --- | --- | --- |
| 公开主引擎 | PASS | 2026-12-08 12:30:15 | 今日 7 次，成功 7、失败 0、取消 0、运行或排队 0。最近成功结束 2026-12-08T04:24:09Z [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/47985163625) |
| 在售预测刷新 | UNKNOWN | 2026-12-08 12:15:23 | 销售窗口 OPEN，公开 main 快照 2026-12-08T04:23:33Z，最近有证据的生产计划点 2026-12-08T12:12:00+08:00 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/47985110216) |
| 赛事池完整性 | UNKNOWN | 2026-12-08 12:15:23 | 2026-12-08 正式站 10 场，待预测 0 场，已取证在售赛号 10 个，体彩官方名单待确认 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/47985110216) |
| 逐场采集与匹配 | WARN | 2026-12-08 12:23:33 | 统计来自正式快照。HTTP 可达性独立记录，资料时效以采集时间为准。 [证据](https://suolunpro.github.io/data/engine4/latest.json) |
| 独立赛果核验及异常赛事 | WARN | 2026-12-08 12:30:15 | 已核验 27 场；未开赛 10 场；比赛中 0 场；完赛待核验 0 场；确认为完赛且超时 0 场；到期缺少核验 0 场；延期 0 场；取消 0 场；腰斩 0 场；官方作废 0 场；状态待核实 0 场 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/workflows/supabase-settlement-publisher.yml) |
| 公开 main 与正式站发布 | PASS | 2026-12-08 12:30:15 | latest 一致；sales/2026-12-08 一致 [证据](https://suolunpro.github.io/data/engine4/latest.json) |
| 公开自检自愈 | UNKNOWN | 2026-12-08 12:15:23 | 公开审计回执 1 份，恢复证据 0 项 [证据](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/47985110216) |
| 旧独立复核归档 | RETIRED | 未知 | 旧日期文件仅供历史查阅，正式赛果沿用独立结算发布器 |
| 三核及试验引擎 | RETIRED | 未知 | 研究和影子产物不参与正式预测可用性判定 |
| 公开 FotMob 情报影子采集 | SKIP | 未知 | 影子产物 0 场，逐场状态 {}。 [证据](https://github.com/SuolunPro/suolunpro.github.io/blob/main/data/engine4/intelligence/2026-12-08.json) |
| 双AI工单 | PASS | 2026-12-08 12:30:15 | 待领取 0，处理中 0，累计完成 5。按当前故障建单。 [证据](https://github.com/SuolunPro/90scale-ai-ops-/tree/main/tasks) |
| 私人仓库残留运行与额度 | SKIP | 2026-12-08 12:30:15 | 今日 2 条运行记录，其中跳过 1 条。实际计费分钟待账单核实。 [证据](https://github.com/SuolunPro/90scale-engine/actions) |
| 上游端点可达性 | UNKNOWN | 2026-12-08 12:30:15 | 以下仅为巡检节点的 HTTP 响应，实际采集以逐场正式数据为准。 |

## 逐场覆盖

| 字段 | 可用 / 总数 | 缺失 | 陈旧 | 身份冲突 | 待核验或无效 |
| --- | --- | --- | --- | --- | --- |
| 体彩普通SP | 15/17 (88.2%) | 2 | 0 | 0 | 0 |
| 体彩让球SP | 17/17 (100.0%) | 0 | 0 | 0 | 0 |
| William Hill | 17/17 (100.0%) | 0 | 0 | 0 | 0 |
| 澳门亚盘及水位 | 17/17 (100.0%) | 0 | 0 | 0 | 0 |
| 澳门大小球及水位 | 17/17 (100.0%) | 0 | 0 | 0 | 0 |
| 必发指数 | 7/17 (41.2%) | 10 | 0 | 0 | 0 |
| FotMob赛事匹配 | 0/17 (0.0%) | 17 | 0 | 0 | 0 |
| FotMob xG | 0/17 (0.0%) | 17 | 0 | 0 | 0 |
| 赛事身份核验 | 9/17 (52.9%) | 0 | 0 | 0 | 8 |

必发赛号（销售日 / 编号）

- 缺失 2026-12-08 / 001、2026-12-08 / 005、2026-12-08 / 009、2026-12-09 / 002、2026-12-09 / 004、2026-12-09 / 005、2026-12-09 / 006、2026-12-09 / 007、2026-12-09 / 008、2026-12-09 / 009

- 已核实在售待补 · 001、005、009

- 必发补采 2026-12-08:001,002,004,005,006,007,008,009,010 · 派发接受 True · 正式站恢复 002、004
  - 001 · collection_failed
  - 002 · verified
  - 004 · verified
  - 005 · fixture_mapping_unavailable
  - 006 · collection_failed
  - 007 · source_market_missing
  - 008 · source_market_missing
  - 009 · fixture_mapping_unavailable
  - 010 · source_market_missing

- 必发补采 2026-12-08:001,005,009 · 派发接受 True · 正式站恢复 无已验证恢复
  - 001 · fixture_mapping_unavailable
  - 005 · fixture_mapping_unavailable
  - 009 · fixture_mapping_unavailable

## 上游端点探测

- 体彩官方接口 · HTTP 567 · 2618 ms
- 球来了镜像 · HTTP 200 · 1669 ms
- FotMob · HTTP 401 · 458 ms
- 澳客竞彩 · HTTP 200 · 1392 ms

- 赛果身份或比分待复核 · 2026-12-06 / 001、2026-12-06 / 002、2026-12-06 / 004、2026-12-06 / 006、2026-12-06 / 007、2026-12-06 / 008、2026-12-06 / 009、2026-12-06 / 017、2026-12-06 / 018、2026-12-06 / 019、2026-12-06 / 022

- 仍待复验 · 回执 47985110216 · 目前正式站快照 2026-12-08 12:23:33。 [公开审计](https://github.com/SuolunPro/suolunpro.github.io/actions/runs/47985110216)

DeepSeek 账本估算 · 当日 ¥0.055178（11 次） · 当月 ¥0.460048（95 次） · 内部预算 ¥10.00。账本记录截至 2026-12-08 11:45:47。
