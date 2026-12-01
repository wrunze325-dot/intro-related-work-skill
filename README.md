# intro-related-work v1.9.0 — 提交包说明

公开仓库：https://github.com/wrunze325-dot/intro-related-work-skill （发布提交 `39c9895`；后续提交以 Git 历史为准）。

本目录是参赛 Skill 本体，不是固定案例的预制答案。平台将本目录安装为 `/skills/weekly-skill`，读取实际 `/input/case.json`、`task.md` 与论文材料，产物写 `/app/output/result.json`。

## 目录

| 路径 | 内容 |
|---|---|
| `SKILL.md` | Skill 入口：触发条件、两遍制工作流、硬门、失败模式与结果合同 |
| `answer.md` | 按评分维度给出的核验入口、实测结果与边界 |
| `scripts/` | 5 个入口脚本、版面内核、双栏参考文献重抽、共用库与自测 |
| `resources/` | 字段字典、引用风格、四部分骨架、分组维度与反模式词表 |
| `examples/` | 明确标注的合成论文、事实底稿、Tier-B 草稿、译文与反例 |
| `docs/` | USAGE / METHOD / QA / LIMITS / SELFTEST / GAIN |
| `tests/selftest_report.json` | 54 项机器自测的原始报告 |

## 主流程与可选增强

```bash
python3 /skills/weekly-skill/scripts/run_all.py \
  --input /input --work /app/work --out /app/output \
  --case /input/case.json --budget-s 780
```

该命令完成解析、论断准入、成稿、导出与核验，恢复有效最高分 v1.5.0 的一键调用形态。模型可用时，Agent 可阅读 `/app/work/evidence_pack.md`，写一次 `/app/work/agent_draft.md`，再运行 compose、export、gate 完成 Tier-B 增强；不得为形式上的两遍制反复整篇重生。

解析、准入、导出与核验均为确定性本地脚本，不调用模型；防御性类型检查、合同字段冲突处理和失败落盘保持启用。

## 自测证据（不是平台案例成绩）

- 完整回归 **54/54**：37 项正向 + 17 项缺陷注入，10.18 s；干净合成稿 H0 / R1 / S0。
- 独立红队脚本对 v1.7.0 找到 5 个可复现突破；修复后以同一脚本复测 v1.8.0，**9/9 防线通过**。
- 每次 `result.json` 含五维 16 点 `rubric_selfcheck`；未做基础 Agent 对照的质量增益明确标为 `not_measured`。
- 新增错误 JSON 类型、合同名冲突、子步骤失败与陈旧结果隔离测试。
- 六种 `output_contract` 写法均通过：字段识别数与 satisfied 数一致，`case_status=complete`。
- 覆盖 Tier-B 标记解析、引用顺序、贡献指针、合同刷新、陈旧源稿清理、英文逐句切分，以及中文事实底稿的结果归责和限制保留。
- 真实公开 Attention 论文：Tier-A 2.12 s，H0；真实 Tier-B 读回 18 句，H0。
- 真实公开 ResNet 双栏论文：3.82 s，H0；参考文献 26→50，dangling 109→1，剩余项如实列出。

复跑：`python3 scripts/selftest.py --out /tmp/selftest`。测试证明已编码规则会触发，不证明转述、分组和空白在语义上必然正确。

## 边界

本 Skill 不联网，也不把参考文献条目当作已读原文。每条被引工作标为 `primary` / `secondary` / `bibliography_only`；只有书目信息时只能列出，只有目标论文转述时保留转述归属。材料不足、缺译、未解析引用、合同未满足和 Tier-B 未完成均须显式记录。`status=success` 只表示机械硬门通过，不表示高质量判定或平台增益。
