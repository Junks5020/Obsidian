---
tags:
  - report-web
  - work-item
  - spec
status: active
date: 2026-11-30
updated: 2026-11-30
---

# R-261120-000006 报表前端加载优化（大数据分片加载）

相关：[[00-report-web索引]] · [[report-web-术语表]] · [[adr-0001-incremental-slice-loading|ADR-0001 跨包增量写入与后台串行分片续拉]]

## 背景与目标

大数据量报表首次预览或查询时，全量单元格一次性返回并渲染会导致长时间白屏/loading 阻塞。后端已改造 `previewReportData` / `getReportData` 支持按行区间返回**数据分片**，并新增 `getReportDataByRowRange` 续拉剩余单元格。前端需联动 `@newgrand/udp-report-table` 与 `report-web`，实现**首片**秒开与后台**分片续拉**，同时在**部分加载态**下保证交互与业务正确性。

## 范围

- **启用分片**：仅 `TableManager/preview` 的全部 `previewReportData` 与 `getReportData` 请求（首次打开、切换工作表、点击查询、恢复默认布局；覆盖 PC、移动端 iframe 与门户）携带 `enableSlice: "1"`。
- **不启用分片**：`TableManager/chartPreview`（`showChartOnly: true`）及设计器顶栏“计算（`table_calculate`）”保持原有全量取数。
- **跨仓协同**：
  - `@newgrand/udp-report-table`（`ng-design`）：新增增量写入数据分片与部分加载态感知能力；
  - `report-web`：负责分片续拉调度、会话取消、切页**分片断点**缓存、进度/异常状态条与门禁控制。

## 后端契约

1. **首包取数**：`POST /reportcenter/reportDesign/previewReportData` 与 `POST /reportcenter/reportDesign/getReportData`
   - 入参新增 `"enableSlice": "1"`。
   - 响应 `Data[i]` 包含首片 `cells`、完整 `globalSettings` 及可选 `sliceSetting: { cacheKey, sheetKey, pageSize, pageIndex, totalItems }`。
   - `pageSize` 为每片行数；`totalItems` 为总分片数（前端用 `Number(totalItems)` 兼容数字与字符串）；`sliceSetting.pageIndex` 为下一次续拉应传的序号。
   - 无 `sliceSetting`、无 `cacheKey`、`Number(totalItems) <= 1` 或 `pageIndex >= Number(totalItems)` 时按全量单包处理。
2. **分片续拉**：`POST /reportcenter/reportDesign/getReportDataByRowRange`
   - 入参：`{ cacheKey, sheetKey, pageSize, pageIndex, totalItems }`。
   - 响应：`Data: { totalItems, pageSize, pageIndex, results: CellVO[] }`。
   - 使用响应返回的下一个 `pageIndex` 推进（附单调递增保护），当 `nextPageIndex >= Number(totalItems)` 或 `results` 为空时终止。

## 核心行为规格

### 1. 首片渲染与后台串行续拉
- 首包返回后立即渲染首片并关闭全屏 `hotLoading`（移动端 iframe 同步通知父 APP `loading: false`）。
- 后台串行逐片拉取剩余数据分片，每片通过 `ReportTable` 增量写入表格并在写入后让出一帧，保证滚动与页面操作流畅。
- 增量写入需同步处理：单元格值与 `cellMeta`、字体加载（`ensureReportFontsByCells`）、动态 CSS 规则累加（不清空已有规则）、单元格级合并区域合并与被覆盖单元格过滤、`rowHidden` 行隐藏与 `forcePageBreak` 强制分页标记，且不得重置用户滚动位置、选区及运行时布局（行高列宽、冻结、隐藏行列）。
- 全部数据分片拉完后，若存在树形配置则一次性重建完整 `treeTopology` 并应用 `showLevel` 初始折叠态。

### 2. 会话取消与切页分片断点
- **作废旧任务**：重新查询（`onSearch` / `start_query`）、恢复默认布局（`restore_layout`）、设计态重新推送（`previewReportSchema`）、组件卸载均立即递增会话版本并中止在途续拉，迟到响应一律丢弃。
- **切换工作表**：切走时暂停当前工作表续拉，将已拉单元格与**分片断点**保留在缓存并标记为**部分加载态**；切回时立即渲染已拉部分并从断点继续续拉；若断点因服务端缓存过期失败，自动回退重新调用首包接口重拉；若共享查询条件发生变化则按原逻辑清空缓存重拉。

### 3. 进度提示与失败恢复
- 处于续拉中时，页面展示轻量非阻塞进度提示（显示已完成片数 / 总片数），拉完自动隐藏。
- 单片请求失败先自动重试最多 2 次（短暂退避）；仍失败时保留已展示数据不清空，将状态条切换为错误态，提供**“继续重试”**（从断点续拉）和**“重新加载”**（重新请求首包）两个入口，工作表保持部分加载态。

### 4. 部分加载态的门禁与表内交互
- **工具栏与移动端门禁**（仅校验当前激活工作表）：
  - 部分加载态（续拉中或失败未完成）下，禁用并兜底拦截**打印（`start_print`）**、**导出 PDF（`table_export_pdf`）**、**保存当前（`save_result` 及移动端 `postMessage type === 'result'`）**。
  - **导出 Excel（`table_export_excel`）**走服务端，不阻塞；同时修正空表判断，仅当首片无单元格且无待续拉分片时才禁用导出。
- **表内交互**：
  - 部分加载态下拦截表头**筛选（`filterRender`）**并提示加载完成后再操作；全部拉完后解锁且始终读取完整累计 `cells`。
  - 部分加载态下禁用顶栏**全部展开 / 全部收起**与树节点折叠；全部拉完重建树拓扑后解锁。

## 验收标准

1. 小报表或后端不返回 `sliceSetting` 时，与原有全量行为完全一致。
2. 大报表启用 `enableSlice: "1"` 后首片即显并解除全屏遮罩，后台逐片补齐剩余行，过程中滚动/选区/行高列宽/冻结不被重置。
3. 切页、重查、重置布局、卸载不会出现旧分片串入新表；切回未拉完的工作表能从分片断点续拉，断点失效时自动回退重拉。
4. 续拉失败自动重试 2 次后保留已加载内容，支持“继续重试”和“重新加载”。
5. 部分加载态下打印、导出 PDF、保存当前（含移动端）、表内筛选、树形展开/收起均受保护，导出 Excel 可用；全部拉完后自动解锁并正确重建树拓扑与筛选数据源。
6. `report-web` 架构测试（含 Handsontable 边界与白名单）与新增单测全部通过；`@newgrand/udp-report-table` 新增测试全部通过。
