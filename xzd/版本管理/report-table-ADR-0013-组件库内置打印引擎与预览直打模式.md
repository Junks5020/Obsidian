---
tags:
  - report-table
  - ADR
status: accepted
date: 2026-12-26
updated: 2026-12-26
---

# ADR-0013：组件库内置打印引擎与预览直打模式

`@newgrand/udp-report-table` 不再维持第一阶段“打印引擎无关”的限制，转为直接内置源自 `report-web` 的 `pdfmake` 表格打印与 PDF 导出核心（**组件内打印引擎**），同时为 `DesignReportTable` 提供按需开启的 **`previewMode="directPrint"`（预览直打）**，让未实现独立预览页的外部宿主直接触发浏览器打印。默认 `previewMode="host"`（**宿主预览**）完整保留 `report-web` 既有行为，第一阶段已有的 `ReportPrintData` 数据契约与校验导出继续兼容保留。

本 ADR 记录 2026-12-26 需求澄清中已确认的架构决策与边界；此确认仅固化需求基线与领域文档，不授权直接修改源码、提交或发包。详细契约与验收清单见规格文档。

相关：[[report-table-同步术语表]] · [[work-items/report-table-builtin-print-and-direct-preview/spec|组件库内置打印与预览直打规格]] · [[report-table-ADR-0009-第一阶段只提供打印数据默认pdfmake消费]] · [[report-table-ADR-0003-字体清单与静态资源契约]] · [[00-版本总览]]

## 与既有 ADR 的关系

- **取代 ADR-0009 的运行边界**：[ADR-0009](report-table-ADR-0009-第一阶段只提供打印数据默认pdfmake消费.md) 在第一阶段因业务模板排版差异，将 `pdfmake` 与浏览器打印完全留在宿主应用。随着报表组件库被外部宿主独立集成且 `report-web` 自身打印核心已稳定，继续把打印引擎留在 `report-web` 会导致外部宿主无法完成打印与预览闭环、且形成能力割裂。本决策演进取代 ADR-0009 的“组件库不内置打印引擎”边界；旧 ADR 保留为历史记录，其第一阶段 `ReportPrintData` / `validatePrintData` / `serializePrintData` 契约仍维持向后兼容。
- **遵循 ADR-0003 的静态字体契约**：打印字体继续复用 `/NG3Resource/reportcenter/fonts/` 静态资源目录与 10 套标准字体清单，不将 64MB 的旧版 `songti.json` 打入 npm 包。

## Considered Options

- **维持打印引擎无关，仅由各宿主自建打印与预览页**：外部业务方（如财税报表等只嵌入 `DesignReportTable` 的场景）点击 Ribbon「打印预览」无响应或跳转空路由，接入成本过高，不采用。
- **组件库内置轻量 DOM/CSS `window.print()`**：无法复用既有分页、页眉页脚、按宽自动适配、水印、浮动图与 PDF 导出能力，且与 `report-web` 产生两套截然不同的打印效果，不采用。
- **将 64MB `songti.json` 一并打入 `@newgrand/udp-report-table` npm 包**：包体积暴涨至 65MB+，影响安装、发包与所有消费方构建，不采用。
- **组件库内置去宿主耦合的 `pdfmake` 引擎 + 静态字体兜底（宿主可选注入旧宋体）+ `previewMode` 枚举切换**：既实现 `report-web` 与外部宿主共用单一打印实现，又保持包体轻量且默认零破坏，本决策采用。

## Consequences

- `pdfmake`、`html2canvas`、`dayjs` 成为 `@newgrand/udp-report-table` 的直接 `dependencies`（外部宿主安装即开箱可打）；组件库内部不引入 `idb`，字体遵循 ADR-0003 依靠浏览器 HTTP 缓存与内存缓存。
- 组件库彻底移除 `NG.getPageInstance().umiDispatch` 等 `report-web` 宿主耦合，由调用方或组件自身 `hotLoading` 控制遮罩生命周期。
- 组件库默认以 ADR-0003 托管的 `SourceHanSansSC` / `SourceHanSerifSC` 作为中文兜底 PDF 字体（支持配置字体根路径与可选旧宋体加载器）；`report-web` 侧可继续注入本地 `songti.json` 保障存量老报表字形零变化。
- `DesignReportTable` 以 `previewMode?: 'host' | 'directPrint'`（默认 `'host'`）隔离两种预览模式，明确区别于既有的 `directPreviewStatus`（打印预览页加载后自动拉起打印）。
- **预览直打**采用当前画布所见直打（计算预览态打 `calculationTable`，设计态按有效内容外接矩形裁剪当前激活 sheet，优雅跳过缺少运行态数据的图表/字段浮动图），不强依赖后端预览接口。
- `report-web` 的报表预览页与打印预览页同步收口为消费 `@newgrand/udp-report-table` 导出的打印/导出引擎，消除双份代码维护；预览页独立的 `printSetting/` 弹窗 UI 保持不动以收敛回归面。
