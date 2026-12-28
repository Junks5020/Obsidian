---
tags:
  - report-table
  - report-web
  - plan
  - print
status: implemented-local
date: 2026-12-26
updated: 2026-12-26
---

# udp-report-table 组件库内置打印引擎与设计器预览直打模式 — 实施计划

相关：[[work-items/report-table-builtin-print-and-direct-preview/spec|需求规格]] · [[report-table-ADR-0013-组件库内置打印引擎与预览直打模式|ADR-0013]] · [[report-table-同步术语表]] · [[00-版本总览]] · [[report-web/00-report-web索引]]

## 实施目标

依据 [[work-items/report-table-builtin-print-and-direct-preview/spec]] 与 [[report-table-ADR-0013-组件库内置打印引擎与预览直打模式]]，分四个组件落地双仓改造：

1. **`@newgrand/udp-report-table` 打印引擎本体与字体管理**（`ng-design`）：完整迁入无宿主耦合的 `pdfmake` 打印与导出核心；默认按 ADR-0003 从 `/NG3Resource/reportcenter/fonts/` 静态目录按需加载字体，不打入 64MB `songti.json`；开放可选旧宋体宿主注入；修复 `.udp-report-table` 样式边界下离屏斜线截图与多实例字体注册冲突。
2. **`ReportTable` 与 `DesignReportTable` 接入与文档**（`ng-design`）：新增 `previewMode?: 'host' | 'directPrint'`（默认 `'host'`），实现非破坏式设计画布直打适配器（有效内容外接矩形裁剪、空表阻断、`borders -> cellBorders`、`formatData ?? 单元格显示值`、固定图/浮图解析、无数据图表/字段浮图优雅降级、计算预览态解锁），顺带修正默认 `'host'` 下 `type="print"` 时 `ribbon_preview` 错发 `table_preview`；补充包级函数与组件 `ref.print` / `ref.exportPdf` 公开导出与文档站演示。
3. **打印引擎与预览直打单元测试**（`ng-design`）：迁移 `report-web` 既有三组打印引擎单测，并新增 `design-direct-print-preview.test.cjs` 覆盖全部新契约。
4. **`report-web` 双仓收口**：`TableManager/preview`、`PrintManager/preview` 与 `printSettingOps.ts` 切换消费 `@newgrand/udp-report-table` 导出，本地仅保留 `songtiFallback.ts` + `songti.json` 兼容注入，不动 `printSetting/` 弹窗；保留宿主集成测试。

## 需用户确认的前置风险点与边界

1. **第三方依赖现状与锁文件更新授权**：
   - `report-web/ljx/package.json` 已有 `pdfmake@0.3.10`、`html2canvas@^1.4.1`、`dayjs@^1.11.13` 三个直接依赖。
   - `ng-design/ljx-7.0` 中 `packages/@newgrand/udp-report-table/package.json` 未声明这三项；根 `package-lock.json` / `node_modules` 仅间接可见 `html2canvas@1.4.1` 与 `dayjs@1.11.20`，**`pdfmake` 尚未出现在锁文件中**。
   - 必须将三项显式声明为报表包直接 `dependencies`（不能以传递依赖替代直接声明），并经批准后在 `ng-design/ljx-7.0` 执行安装（更新根 `package-lock.json`；不引入 `idb`，不打入 `songti.json`）。
2. **`ng-design/AGENTS.md` 红线与必要非 `src/` 改动清单确认**：
   - 严格遵守不手改 `es/`、`lib/`、`docs-dist/` 产物目录；同时明确申请批准以下必要非 `src/` 改动：`packages/@newgrand/udp-report-table/package.json` 与根 `package-lock.json`、`packages/@newgrand/udp-report-table/tests/*.test.cjs`、`docs/excelTable/excel.md`、`docs/excelTable/code/design.tsx`，以及子包 `packages/@newgrand/udp-report-table/AGENTS.md`（若需跳过可明确告知）。
3. **双仓版本差与本地/常规构建前置条件**：
   - `report-web/package.json` 依赖 `@newgrand/udp-report-table: ~7.0.42`，组件库当前源码版本为 `7.0.41`。
   - 本地阶段通过 `ng-design` 单包测试 + `father build` 与 `report-web` 的 `LOCAL_REPORT_TABLE=1`（`.umirc.local.ts` 直连 `ng-design` 源码）完成联调与构建验收；`report-web` 常规非本地构建（`LOCAL_REPORT_TABLE=0`）须待 `ng-design` 发版兼容版本并升级 `report-web/package.json` 后执行。
4. **双仓既有未提交 / 未跟踪文件只读保护范围**：
   - `ng-design/ljx-7.0` 现有 3 个修改文件：`simpleToolbarStorage.ts`、`store.tsx`（仅含 `simpleToolbar: getCachedSimpleToolbar(true)` 1 行既有改动，叠加 `previewMode` 时必须保留）、`simple-toolbar-toggle.test.cjs`。
   - `report-web/ljx` 现有 2 个未跟踪路径：`.idea/` 与 `patches/@newgrand+udp-report-table+7.0.42.patch`（全程只读保留，不清理、不覆盖，且不在 `report-web` 执行触发 `patch-package` 的安装命令）。

## 分模块改动清单

### 1. `@newgrand/udp-report-table` 打印核心（`ng-design`）

- `packages/@newgrand/udp-report-table/package.json`：增加 `pdfmake`、`html2canvas`、`dayjs` 至 `dependencies`。
- `packages/@newgrand/udp-report-table/src/shared/lineDistance.ts`：合入 `applyLineDistanceSetting`。
- `packages/@newgrand/udp-report-table/src/print/types.ts`：保留第一阶段 `ReportPrintData` 等全部导出，补充 `ReportPrintFontConfig`、`ReportPrintOptions`、`ReportExportPdfOptions`。
- `packages/@newgrand/udp-report-table/src/print/fontConfig.ts`（新增）：维护 `fontResourceRoot`（默认 `/NG3Resource/reportcenter/fonts`）与可选 `legacySongTiLoader`、`registerReportPrintFontVfs`、`resolveActiveFallbackPdfFont`（宿主注入 `SongTi` 优先，否则按 ADR-0003 静态目录加载 `SourceHanSansSC` / `SourceHanSerifSC`）。
- `packages/@newgrand/udp-report-table/src/print/constants/*`、`pdfmake.d.ts`、`utils/*`、`imageRender/*`（新增）：迁入 `report-web` 打印引擎全部文件，移除 `umiDispatch` 与硬编码 `'SongTi'`，接入 `getAppUser` / `getReportText`，并在 `ImageURL.ts` 离屏截图容器中补充 `.udp-report-table` 类名以匹配 ADR-0010 样式边界。
- `packages/@newgrand/udp-report-table/src/print/engine.ts`（新增）：导出 `printReportTable`、`exportReportPdf` 及兼容别名 `handleRenderPDF`、`handleExportPDF`。
- `packages/@newgrand/udp-report-table/src/print/designAdapter.ts`（新增）：只读快照式 `createDesignPrintSnapshot`，实现有效内容外接矩形裁剪、空表判定、`borders -> cellBorders`、`formatData ?? getDataAtCell`、隐藏行列/合并单元格同步、斜线/固定图片/固定浮动图 URL 解析，以及无数据图表与字段浮动图的优雅降级。

### 2. 组件接入、公开导出与文档（`ng-design`）

- `packages/@newgrand/udp-report-table/src/preview/table/index.tsx`：`ReportTableAPI` 新增 `print(options?)`、`exportPdf(options?)`。
- `packages/@newgrand/udp-report-table/src/design/types.ts`：新增 `ReportDesignPreviewMode`、`DesignReportTableProps.previewMode`、`DesignReportTableAPI.print`。
- `packages/@newgrand/udp-report-table/src/store.tsx`：增量维护 `previewMode`（默认 `'host'`）。
- `packages/@newgrand/udp-report-table/src/design/index.tsx`：接入 `previewMode`，给 `calculationTable` 绑定 `calculationTableRef`，实现 `directPrintCurrentCanvas`（覆盖计算态与设计态、`hotLoading` 全程闭环）并挂到 `ref.print`。
- `packages/@newgrand/udp-report-table/src/design/TableDesign/components/cusToolbar/index.tsx`：修正 `ribbon_preview` 按 `businessType === 'print'` 派发 `print_preview` 或 `table_preview`。
- `packages/@newgrand/udp-report-table/src/design/components/topHeaderTitle/index.tsx`：`previewMode === 'directPrint'` 时统一接管 `table_preview` / `print_preview`（跳过 `handleUpdateDataSetList`），并在计算预览态仅在 `directPrint` 下放开顶栏 `table_preview`。
- `packages/@newgrand/udp-report-table/src/index.tsx`：从包根汇聚导出所有打印函数、字体配置工具与类型。
- `packages/@newgrand/udp-report-table/AGENTS.md`、`docs/excelTable/excel.md`、`docs/excelTable/code/design.tsx`：同步文档、依赖边界与交互示例。

### 3. 组件库单元测试（`ng-design`）

- 新增 `packages/@newgrand/udp-report-table/tests/print-engine-runtime.test.cjs`（迁移自 `report-web` + 字体兜底与去宿主耦合验证）。
- 新增 `packages/@newgrand/udp-report-table/tests/print-virtualized-row-heights.test.cjs`（迁移自 `report-web`）。
- 新增 `packages/@newgrand/udp-report-table/tests/print-auto-fit-width.test.cjs`（迁移自 `report-web`）。
- 新增 `packages/@newgrand/udp-report-table/tests/design-direct-print-preview.test.cjs`（覆盖 `previewMode` 双模式、入口全覆盖、裁剪与空表拦截、财税回填、计算态解锁、优雅降级、权限门禁与命令式 `ref.print` / `ref.exportPdf`）。

### 4. `report-web` 收口改造

- 新增 `src/components/report/print/songtiFallback.ts`：保留旧宋体 `songti.json` + `idb` 兼容加载，经组件库字体注册入口注入 `SongTi`。
- 修改 `src/pages/TableManager/preview/index.tsx`、`src/pages/PrintManager/preview/index.tsx`、`src/pages/PrintManager/preview/printSettingOps.ts`：切换打印/导出与设置规范化导入至 `@newgrand/udp-report-table`，保留 `openPrintSetting` 与两处设计页默认 `previewMode="host"` 不变。
- 删除 `src/components/report/print/` 下重复引擎文件（仅留 `songtiFallback.ts`、`vfsFonts/songti.json`、`fonts/maps.ts`、`loadIntoCSS/index.ts`）。
- 删除已迁入 `ng-design` 的三份引擎单测，新增 `tests/print-host-integration.test.cjs`，并更新 `package.json` `test:architecture` 及 `print-setting-preview.test.cjs` / `line-distance.test.cjs`。

## 验证策略

1. `ng-design`：`node --test` 执行 13 组共 164 项单测全部通过；`packages/@newgrand/udp-report-table` 执行 `npm run build`（`father build`）通过；核验 `es/`、`lib/` 产物无 `songti.json` 且类型声明完整；`./node_modules/.bin/prettier` 格式化检查通过（`ng-design` 无 ESLint）。
2. `report-web`：`npm run test:architecture` 297 项全部通过（含 3 项 patched `pdfmake@0.3.10` 边框样式矢量集成测试）；`cross-env UMI_ENV=local LOCAL_REPORT_TABLE=1 npm run build` 20.74s 编译通过（因 Umi 4 仅在 `UMI_ENV=local` 或 `max dev` 下加载 `.umirc.local.ts`；常规 `LOCAL_REPORT_TABLE=0` 构建待组件库发版并升级 `report-web/package.json` 后执行）；`./node_modules/.bin/eslint` 0 错，`songtiFallback.ts`、`PrintManager/preview/index.tsx`、`printSettingOps.ts` Prettier 通过（`TableManager/preview/index.tsx` 仅改动 import 行，未对 1922 行旧文件全量格式化）。
3. 人工浏览器验收（待执行）：文档站 `excelTable` demo 验证 `previewMode="directPrint"` / `'host'` 及 `ref.print()`；`report-web`（`npm run start:local`）验证报表与打印的「设计 → 预览 → 打印 / 导出 PDF」全链路回归。
