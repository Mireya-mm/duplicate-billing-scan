# duplicate-billing-scan · 同票/拆单/跳月重计识别 Skill

重复计费排查 Agent 的个人模块仓库 —— 负责人：**闵敏（[Mireya-mm](https://github.com/Mireya-mm)）**

课程：《开源创新思维》（12428）· 小组第 11 组 · CASE 06 运费对账与争议处理（并行扇出）

## 这个仓库是什么

我在团队项目里负责的 Skill ⑥ 的独立提交仓库，包含完整的判定逻辑、测试与调研文档。
**团队主线仓库**：[DianaCheng817/open-source-final-project](https://github.com/DianaCheng817/open-source-final-project)

- 团队仓库对应 PR：[#3 重复计费排查Skill（四类判定器 D1-D4）](https://github.com/DianaCheng817/open-source-final-project/pull/3)（已合并）
- 本仓库与团队仓库 `agents/duplicate.py` 保持一致，以本仓库为个人证据镜像

## Skill 功能（v2，含第二批增强 E1–E3）

扫描 intake 标准化后的账单单据流，按（票号 + 费用项）分桶，四类判定器命中即停：

| 规则 | 触发条件 | 置信度 | 去向 |
|---|---|---|---|
| D1 纯重复 | 金额与计费日完全一致 | high | 直接进差异清单 |
| D2 改单重计 | 金额不同且计费日相差 ≤3 天；带 parent_id 时引用改单流水号确认 | medium | 转人工 |
| D3 拆单 | 每笔 qty ≈ 台账口径（容差 5%） | medium | 转人工 |
| D4 跨月重计 | 同票跨计费月份且台账仅一次发运 | medium | 转人工 |
| F0 票号错录提示 | 不同票号、同费用项、同金额、同计费日且编辑距离 ≤1 | low | 仅提示，转人工 |
| 兜底 | 证据不足 | low | 转人工 |

每条输出附 `rule_id` + 结构化 `evidence`（判定依据）；D2 单价不一致时自动提示与单价核对路交叉确认。只出疑似清单、不做定性结论、不触碰结算——这是契约红线。

**第二批增强**：E1 改单流水 parent_id 真实接入（D2 证据引用流水号）、E2 票号错录模糊匹配提示 F0、E3 D2 与单价路的交叉佐证，对应团队仓库 PR #13 / #14 / #15。

## 目录

```
skills/duplicate-billing-scan/SKILL.md   Skill 说明（触发时机/输入输出/判定规则/红线/测试）
agents/duplicate.py                      判定逻辑（DuplicateAgent）
core/                                    团队编排底座（依赖，本仓库原样引入保证可独立运行）
data/                                    样例账单/台账/报价表（含三类重复计费案例）
tests/test_duplicate.py                  17 项测试（单元 13 + 集成 4）
docs/方案调研-重复计费排查.md             六类业内方案调研与选型依据
```

## 运行

```bash
python -m unittest tests.test_duplicate -v   # 本模块 27 项测试
python main.py                               # 跑一遍完整管线（演示）
```

无第三方依赖，Python 3.10+。

## 设计取舍

- **可解释优先**：对账结论要用于向承运商追偿，每条疑似重复必须附硬证据，因此选规则引擎而非模糊匹配/模型判定；
- **阈值可配置**：D2 三天窗口、D3 5% 容差均为模块级常量，业务校准后一处修改；
- **升级路径**：已预留改单流水 `parent_id` 关联，真实系统接入后 D2 判定精度提升、接口不变。

详见 [docs/方案调研-重复计费排查.md](docs/方案调研-重复计费排查.md)。
