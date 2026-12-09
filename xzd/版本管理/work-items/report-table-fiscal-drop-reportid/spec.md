---
tags:
  - report-table
  - work-item
status: implemented
date: 2026-12-07
updated: 2026-12-07
---

# udp-report-table 财税类型报表接口过滤 reportId

相关：[[00-版本总览]] · [[work-items/report-design-api-executor/spec]] · [[report-table-同步术语表]] · [[report-table-ADR-0012-逐接口配置与流程执行器并存]]

> 分支 `fix/udp-report-table-fiscal-drop-reportId`（基线 `origin/ljx-7.0`），本地提交 `0d6063942`，**未推送、未发包**。宿主（report-web / msgfiweb/frc）未改动。

## 需求

组件发出的**所有报表相关接口**，当报表类型为「财税」时，把 `reportId` 参数过滤掉（不发给后端）；非财税类型行为不变。要求在请求共用的入口做一处集中过滤，覆盖 query 与 POST body 两种参数位置。

## 调研

### 1. 「财税类型」在组件里的表示

| 候选 | 结论 |
| --- | --- |
| `DesignReportTableProps.financeTax: boolean`（默认 `false`） | **唯一判定依据。** 文档站 `docs/excelTable/finance-tax-calculate-save.md` 明确“`financeTax={true}` 启用‘财税’类型……它是组件属性，不是计算响应标志”。组件内用它决定顶部“计算”按钮显隐（`design/index.tsx` `resolveHeaderToolbarCfg`）与右侧“财税”单元格类型（`cellTypeOptions.ts`，仅 `type='table'` 时生效）。 |
| 计算预览响应 `Global.financeTaxReport === 1` | **不是类型判定。** 它只表示“本次计算结果回填设计态”（`topHeaderTitle/index.tsx`），是单次响应的标志位，且在请求发出**之后**才拿到，不能用于决定请求参数。 |
| `reportDetail` 元数据 | 无类型字段。`normalizeFindReportDesignDetail` 保留原对象，包内没有任何读取类型字段的逻辑。 |
| report-web 宿主的 `reportType`（0/1） | 指的是公共/个人报表（`SimpleTableManager/constants/reportType`），与财税无关，且组件不接收该值。 |
| 枚举/编码 | 组件内不存在“财税”的报表类型枚举或编码，类型完全由宿主通过 `financeTax` prop 声明。 |

宿主侧：report-web `TableManager/design` 当前仅传 `id/name/isView`，未传 `financeTax`；frc 宿主不在本机，无法核对它的传参方式。本次改动不要求宿主改传参（`financeTax` prop 既有语义不变，只是多了“请求不带 `reportId`”这一行为）。

### 2. 请求通道

包内**所有** HTTP 请求都经过 `design/apiConfig/index.ts` 的 `prepareDesignReportTableApiRequest`（36 个接口 key，含图片上传 `floatingImage/upload.ts` 也走该入口；`preview/` 预览态不发请求，数据由宿主注入）。这是集中过滤的唯一入口。

例外：`apiExecutor`（`findReportDesignDetail` / `previewReportData` / `saveReportDesign`）在进入该入口**之前**被 `service.ts` 短路，执行器拿到组件构造的原始入参后自行发请求。

### 3. 携带 `reportId` 的接口清单（财税类型下均被过滤）

| key | URL | HTTP | 参数位置 | 来源 |
| --- | --- | --- | --- | --- |
| `findReportDesignDetail` | `/reportcenter/reportDesign/findReportDesignDetail` | GET | query | `design/service.ts`（`buildFindReportDesignDetailRequest` → `{ reportId: id }`） |
| `saveReportDesign` | `/reportcenter/reportDesign/saveReportDesign` | POST body | data | `buildSaveReportDesignPayload` |
| `previewReportData` | `/reportcenter/reportDesign/previewReportData` | POST body | data | `buildPreviewReportDataPayload`（含 save 全部字段） |
| `savePrintDesign` | `/reportcenter/printManage/savePrintDesign` | POST body | data | `buildPrintDesignPayload`（以 `reportId` 作 `printId` 时无 `reportId` 键；服务层不限制） |
| `deleteLayoutById` | `/reportcenter/reportRuntime/deleteLayoutByReportId` | POST | query | `design/service.ts` `query: { reportId: id }` |
| `getSheetInfoList` | `/reportcenter/reportDesign/getSheetInfoList` | GET | query | `rightCellProperties/service.tsx` |
| `listQueryByReportId` | `/reportcenter/reportDesign/listQueryByReportId` | GET | query | 同上 |
| `getQuerySetting` | `/reportcenter/reportDesign/getQuerySetting` | POST body | data | 同上 `{ sheetKey, reportId }` |
| `reportDesignExport` | `/reportcenter/reportExport/designExport` | POST body（blob） | data | `topHeaderTitle` `{ reportId, reportName, exportType }` |

不带 `reportId`、行为不变的接口：`getRemainSheetCount`（参数是 **`excludeReportId`**，另一个参数，刻意不过滤）、`getPrintDesignDetail`（`printId`）、`getReportTree`（`excludeReportId`）及数据集/菜单/表达式/图片类接口。

## 实现

- **一处集中过滤**：`prepareDesignReportTableApiRequest` 在解析 `config` 的同一步解析 `financeTax`（显式选项优先，否则读活动实例），随后调用新增纯函数 `omitReportIdForFiscalReport(financeTax, { query, data })`，在**未配置 / 已配置两条路径**以及宿主 `transformRequest` **之前**移除 `reportId`：query 对象与 data 普通对象各删同名键（`mixed` 通道两路同时覆盖），copy-on-write 不改调用方对象；FormData / 数组载荷原样透传。非财税时返回原引用，请求字节不变。
- **类型来源**：`financeTax` 与 `apiConfig` 同构地绑定到设计实例——`DesignReportTableApiConfigProvider` 新增 `financeTax` 入参并随 `apiConfig` 注册到实例注册表（`register/activateDesignReportTableApiConfigInstance` 第三个参数），新增 `getActiveDesignReportTableFinanceTax()` 与 `apiConfigOption` 对 `financeTax` 的透传；`DesignReportTable` 的 `loadDesignDetail` 像传 `apiConfig` 一样显式透传 `financeTax`。五个 aux service 的 `AuxQueryOptions` 统一改为 `DesignReportTableApiInstanceOptions` 别名（`service.ts` 改为 re-export 共享类型，旧导入路径不变）。
- **导出**：包根新增 `omitReportIdForFiscalReport`、`getActiveDesignReportTableFinanceTax` 与类型 `DesignReportTableApiInstanceOptions`；既有导出未改动、无 breaking。
- **文档**：`docs/excelTable/excel.md` 的 `financeTax` 说明补充请求行为（含执行器边界与 `excludeReportId` 不受影响）。包内无 README。

## 验证

- 单测（`node --test`，仓库现有 `tests/*.test.cjs` 风格）：
  - 新增 `tests/api-config-fiscal-report-id.test.cjs`（9 项）：纯函数 copy-on-write；query / data / mixed 三通道财税过滤；非财税（显式 `false` 与省略）保留 `reportId`；无 `reportId` 的接口不变且不报错；已配置路径与宿主 `transformRequest` 看不到 `reportId`；显式选项优先于活动实例。
  - `tests/api-config-instance-binding.test.cjs` 追加 5 项（真实 `DesignReportTable` 实例）：`financeTax` prop 端到端生效且设计仍能加载；默认/显式 `false` 保留；与 `apiConfig` URL 叠加；财税与非财税两实例共挂各发各的请求；prop 开关切换后下一次请求随之变化。
- 包全量：624 通过 / 89 失败，失败集与基线（609 / 91）**完全一致**，均为既有环境问题（Node 26 + jsdom 11 的 `navigator` 只读、`rc-util` `instanceof`、handsontable `queueMicrotask`），与请求层无关；多出的 1 项通过是依赖 `es/` 产物的边界测试。
- 构建：`@newgrand/udp-report-table` `npm run build`（father + 声明）通过；`tsc --noEmit` 的 `src/` 零错误（仅 `node_modules/@types/d3-dispatch` 与 TS 4.9 不兼容，任务已说明不以其为准）。根 `tests/docs-navigation` 1 项失败为既有问题（stash 后基线同样失败）。
- 未做真实后端联调（本机无 frc / reportcenter 后端）。

## 待 owner 决定

1. **`apiExecutor` 是否也去 `reportId`**：当前**不改**执行器入参——契约是“执行器 1:1 替换服务层、入参修改在执行器内完成”，文档示例依赖 `request.reportId` 拼 URL，静默改入参会破坏宿主。若 owner 希望“财税报表下宿主也拿不到 `reportId`”，需另行决定（并同步 ADR-0011/0012 契约）。
2. **宿主自定义 URL 中的 `reportId`**：`apiConfig.<key>.url` 若宿主自己写了 `?reportId=…`，视为宿主显式意图，不过滤。如需连自定义 URL 也剥离，请确认。
3. **`excludeReportId`**：按任务字面只过滤 `reportId` 键；若财税场景下 `getRemainSheetCount` / `getReportTree` 的 `excludeReportId` 也不应发送，需确认。
4. frc 宿主实际如何传 `financeTax`（本机无该仓库）。

## Comments

- 2026-12-07：实施完成并本地提交 `0d6063942`（`fix/udp-report-table-fiscal-drop-reportId`，基于 `origin/ljx-7.0`）。改动 13 个文件：`src/design/apiConfig/{index.ts,context.tsx}`、`src/design/{index.tsx,service.ts}`、5 个 aux service、`src/index.tsx`、2 个测试文件、`docs/excelTable/excel.md`。未推送、未发包。
