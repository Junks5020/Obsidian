---
tags:
  - report-web
  - agent-workflow
status: active
date: 2026-12-07
updated: 2026-12-07
---

# report-web Agent 工作流配置

相关：[[00-report-web索引]]

## 仓库定位

- GitLab 仓库：`gitlab.newgrand.com/newgrand.techcenter/map/report-web`
- Obsidian 归档根目录：`report-web/`（更早期的历史记录位于 `xzd/版本管理/`，仅作只读参考，新文档统一落点到 `report-web/`）

## 工程过程文档落点

本项目的工程过程文档以 Obsidian Vault 为唯一权威来源，不在代码仓库中创建副本。

| 文档类型 | Vault 路径约定 |
| --- | --- |
| 项目索引 | `report-web/00-report-web索引.md` |
| 项目术语表 | `report-web/report-web-术语表.md`、`report-web/report-web-术语表-打印.md` |
| 工作项规格 / 计划 / 调研 / ADR / 验收报告 | `report-web/work-items/<work-item>/`（如 `spec.md`、`plan.md`、`adr-NNNN-<topic>.md`、`self-test-report.md`） |

## 领域文档规则

探索与实现前：

1. 阅读 [[00-report-web索引]]。
2. 阅读 [[report-web-术语表]] 与相关专项术语表（如 [[report-web-术语表-打印]]）。
3. 阅读相关工作项的规格与 ADR。

在规格、方案、测试与说明中统一使用术语表词汇；如发现与既有 ADR 冲突，应明确提出而非静默覆盖。新增工作项文档或 ADR 时，同步在 [[00-report-web索引]] 补充链接。

禁止在代码仓库中创建 `GLOSSARY.md`、`CONTEXT.md`、`CONTEXT-MAP.md`、`docs/adr/`、`docs/plans/`、`docs/agents/`、`.scratch/*.md` 等工程过程文档副本。若 Vault 不可用或归属不明，应停止并回报阻塞，不回退到仓库写入。
