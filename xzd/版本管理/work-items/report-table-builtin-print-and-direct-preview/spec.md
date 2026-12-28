---
tags:
  - report-table
  - report-web
  - work-item
  - print
status: implemented-local
date: 2026-12-26
updated: 2026-12-26
---

# udp-report-table 组件库内置打印引擎与设计器预览直打模式

相关：[[00-版本总览]] · [[work-items/report-table-builtin-print-and-direct-preview/plan|实施计划]] · [[report-table-同步术语表]] · [[report-table-ADR-0013-组件库内置打印引擎与预览直打模式]] · [[report-table-ADR-0009-第一阶段只提供打印数据默认pdfmake消费]] · [[report-table-ADR-0003-字体清单与静态资源契约]] · [[report-web/00-report-web索引]]

## 需求背景

1. 目前报表/打印的 PDF 生成、浏览器打印与 PDF 导出核心仅存在于 `report-web/src/components/report/print/`，`@newgrand/udp-report-table` 尚未内置打印能力。
2. 外部业务方独立集成 `DesignReportTable` 且未自建预览页时，点击 Ribbon「打印预览」或顶栏「预览」无法获得可用的预览或打印闭环；同时不能破坏 `report-web` 既有宿主预览页流程。

## 已确认契约（2026-12-26 需求澄清基线）

> 状态说明：双仓本地代码实现、自动化测试与本地联调构建已全部通过（未提交、未推送、未发包）；待人工浏览器目视验收后推进发版与 `report-web` 常规依赖升级。

### 一、架构边界与依赖策略

1. **演进取代 ADR-0009**：将 `report-web` 现有的 `pdfmake` 打印核心（分页、打印设置规范化、按宽自动适配、水印、浮动图、字体准备、隐藏 iframe 调起浏览器打印及 PDF 导出）完整集成至 `@newgrand/udp-report-table`，形成**组件内打印引擎**。
2. **向后兼容**：保留第一阶段已有的 `ReportPrintData` 类型以及 `validatePrintData`、`serializePrintData` 导出不变。
3. **包依赖声明**：
   - 将 `pdfmake`（对齐 `0.3.10` 版本线）、`html2canvas`、`dayjs` 声明为 `@newgrand/udp-report-table` 的直接 `dependencies`，保证外部宿主安装即开箱可打。
   - 组件库内部不引入 `idb`（字体按 ADR-0003 依赖浏览器 HTTP 缓存与内存缓存）；`report-web` 仅在其本地旧宋体兼容注入层按需保留 `idb`。
4. **去宿主耦合**：彻底移除原 `handleRenderPDF` 内 `NG.getPageInstance().umiDispatch({ type: 'updateHotLoading', payload: false })` 等 dva/umi 耦合，由调用方或组件自身状态管理 loading。

### 二、字体资源与 64MB `songti.json` 处理

1. **不打入 npm 包**：严禁将 64MB `songti.json` 打进 `@newgrand/udp-report-table` 发布包。
2. **默认静态字体兜底**：按 [ADR-0003](../../report-table-ADR-0003-字体清单与静态资源契约.md) 默认从 `/NG3Resource/reportcenter/fonts/` 按需 HTTP 加载报表字体（支持调用方配置字体资源根路径）；未注入旧宋体时，默认以已托管的 `SourceHanSansSC`（新报表默认字体）及 `SourceHanSerifSC`（存量宋体回退）兜底中文 PDF 输出。
3. **宿主可选注入旧宋体**：组件库开放可选的 `fallbackFontLoader` / 字体注册配置；`report-web` 侧可继续注入本地 `songti.json` 保持存量老报表宋体像素级一致，外部宿主无需任何字体配置即可正常打印。

### 三、组件库对外打印 API

1. **包级函数导出**（供 `report-web` 预览页收口及自定义宿主使用）：
   - `printReportTable` / `exportReportPdf`（及平滑迁移所需的兼容导出与类型）；
   - `normalizePrintSetting`、`applyLineDistanceSetting`、`preparePdfReportFonts` 及字体配置/注册辅助函数。
2. **组件 `ref` 命令式方法**：
   - `ReportTableAPI` 新增 `print(options?)`、`exportPdf(options?)`；
   - `DesignReportTableAPI` 新增 `print(options?)`（触发当前画布浏览器打印）。

### 四、设计器「预览直打」模式（`previewMode`）

1. **Props 契约**：
   - `DesignReportTableProps` 新增 `previewMode?: 'host' | 'directPrint'`，默认 `'host'`（**宿主预览**）。
   - 未传或为 `'host'` 时完全维持现有行为，保证 `report-web` 零破坏。
   - 明确区别于既有 `directPreviewStatus`（打印预览页打开后自动拉起打印）。
2. **入口覆盖范围**：
   - 当 `previewMode === 'directPrint'` 时，统一接管 `DesignReportTable` 内全部预览入口：Ribbon「打印预览」（`ribbon_preview`）、顶栏 `table_preview` 与 `print_preview`，同时覆盖 `type="table"` 与 `type="print"` 两种设计模式。
   - **顺带修复既有偏差**：在默认 `previewMode === 'host'` 下，`type="print"` 点击 Ribbon `ribbon_preview` 时修正为派发 `print_preview`（原源码写死派发 `table_preview`）。
3. **直打内容来源与打印范围**：
   - 采用**当前画布所见内容直打**，不额外请求后端预览取数接口：
     - 若处于计算预览态（`calculationMode === true`），直接打印内置只读 `calculationTable` 当前激活工作表；
     - 若处于设计态（`calculationMode === false`），直接打印当前激活设计工作表（兼容适配设计态 `borders` / `mergeCells` / 隐藏行列，文本读取 `formatData ?? 单元格显示值`，并套用当前 sheet 的 `printSetting`、`bg`、浮动图与 `lineDistance`）。
   - **范围裁剪**：设计态按有效内容外接矩形（覆盖非空单元格、边框/背景样式、合并单元格与浮动图锚点）裁剪尾部空白网格，避免打出多余空白页；空表时提示并阻止打印。
   - **多工作表**：仅打印当前激活工作表（与 `report-web` 预览页保持一致）。
4. **特殊元素优雅降级**：
   - 文本、财税计算回填值（`formatData`）、合并单元格、边框/背景、斜线单元格、固定图片、固定浮动图（`sourceType === 'image'`，缺 URL 时经组件现有 `getUploadedPreviewUrl` 解析）均按所见输出；字段绑定单元格输出当前单元格展示文本。
   - 无运行态数据的设计占位元素（未计算图表、字段绑定浮动图 `sourceType === 'field'`）安全跳过并保留单元格框线/空位，不阻断整张表打印。
5. **交互与校验门禁**：
   - 保留原按钮文案（Ribbon「打印预览」、顶栏「预览」），直打期间自动驱动设计器 `hotLoading` 遮罩并在完成/异常时关闭。
   - 计算预览态（`calculationMode === true`）下，仅在 `previewMode === 'directPrint'` 时放开顶栏 `table_preview` 以便直打计算结果；`'host'` 模式维持原禁用逻辑不变。
   - 直打前保留强制分页冲突校验、按宽自动适配可打印宽度校验与浮动图校验，跳过后端数据集刷新（`handleUpdateDataSetList`）；只读态（`isView === true`）允许直打；异常绑定（`validCoordMap` 非空）时仍禁用。

### 五、`report-web` 双仓收口范围

1. `report-web` 的 `TableManager/preview` 与 `PrintManager/preview` 切换为消费 `@newgrand/udp-report-table` 导出的打印/导出能力，仅保留本地 `songti.json` 兼容注入适配，移除重复打印引擎实现。
2. 原 `report-web` 下 `tests/print-*.test.cjs` 打印引擎单元测试迁移至 `ng-design`（`@newgrand/udp-report-table`），`report-web` 保留宿主集成回归测试。
3. **明确不做**：本次不改动 `report-web/src/components/report/printSetting/` 预览页打印设置弹窗 UI，收敛无关回归面。

## 验证清单

- [x] `@newgrand/udp-report-table` 内置打印引擎单测覆盖分页、自动适配宽度、虚拟化行高、边框样式、水印、浮动图、强制分页、静态字体加载与旧宋体注入
- [x] `DesignReportTable` `previewMode="host"`（默认）回归：不破坏 `report-web` 预览派发，且修正 `type="print"` 下 `ribbon_preview -> print_preview`
- [x] `DesignReportTable` `previewMode="directPrint"` 覆盖：`table` / `print` 两种类型、Ribbon 与顶栏入口、设计态有效区域裁剪与空表拦截、财税 `formatData` 回填直打、计算预览态解锁直打、无数据图表/字段浮图优雅降级、`hotLoading` 收尾
- [x] `ReportTableAPI.print` / `exportPdf` 与 `DesignReportTableAPI.print` 命令式调用验证
- [x] `ng-design` 包构建通过且发包产物不含 64MB `songti.json`
- [x] `report-web` 报表预览页与打印预览页切至组件库打印导出后，既有架构回归与本地联调构建（`UMI_ENV=local LOCAL_REPORT_TABLE=1 npm run build`）通过（常规非本地构建 `LOCAL_REPORT_TABLE=0` 待组件库发版兼容版本并升级 `report-web/package.json` 后执行）

## Comments

- 2026-12-26：完成三轮 `/grill-with-docs` 需求澄清（Q1–Q12），术语已更新至 [[report-table-同步术语表]]，决策已归档至 [[report-table-ADR-0013-组件库内置打印引擎与预览直打模式]]。
- 2026-12-26：完成双仓实施与验证：`ng-design` 13 组 164 项单测 + `father build` + Prettier 通过（`es/`/`lib/` 确认不含 `songti.json`）；`report-web` `npm run test:architecture` 297 项全过（含 3 项 patched `pdfmake@0.3.10` 边框矢量线集成验证）、ESLint 0 错、`UMI_ENV=local LOCAL_REPORT_TABLE=1 npm run build` 构建通过。均未提交、未推送、未发包，保留既有未提交/未跟踪文件，待浏览器手工验收。
