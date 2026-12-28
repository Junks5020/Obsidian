---
tags:
  - report-table
  - work-item
status: implemented
date: 2026-12-25
updated: 2026-12-25
---

# udp-report-table 设计器左右侧栏显隐控制与简约工具栏反转修复

相关：[[00-版本总览]] · [[report-table-同步术语表]] · [[report-table-ADR-0010-样式边界与自动加载]]

## 需求背景

1. **左右侧栏显隐控制**：为 `DesignReportTable` 增加两个布尔属性，支持宿主分别控制左侧「数据集面板」和右侧「属性面板」的显隐；默认均显示，设为 `false` 时直接隐藏对应面板，只保留中间工作区。
2. **简约工具栏反转修复**：当前设计器顶部「简约工具栏」开关正反语义颠倒（开启时展示三标签 Ribbon 工具栏、关闭时展示单行简约工具栏），需修复为语义一致并同步处理关联入口与本地缓存。

## 已确认契约（需求澄清结论）

### 一、数据集面板与属性面板显隐

1. **控制范围与术语**：
   - 仅控制三栏主体中的左侧「数据集面板」（`LeftDataSetList`）与右侧「属性面板」（`CellProperties`）；顶部标题操作栏（`TopHeaderTitle`）与中间工作区（工具栏、公式栏、表格、工作表标签）均不受影响。
   - 规范术语已写入 [[report-table-同步术语表]]：**数据集面板**、**属性面板**、**简约工具栏**、**Ribbon 工具栏**。
2. **对外 Props**：
   - 在 `DesignReportTableProps` 新增：
     - `showDataSetPanel?: boolean`（默认 `true`）
     - `showPropertyPanel?: boolean`（默认 `true`）
   - 对 `type="table"`（报表设计）和 `type="print"`（打印设计）统一生效；为实例级 props，不写入共享 store。
3. **隐藏语义与数据集加载解耦**：
   - 设为 `false` 时直接卸载对应面板 UI（0px 占位、不留 `56px` 折叠条、不留展开按钮和侧边分隔边框），中间工作区自动占满剩余宽度。
   - 数据集字段加载与 `dataSetListReady` / `hotLoading` 生命周期从左侧面板 UI 抽离：即使 `showDataSetPanel={false}`，含数据集的报表与打印设计仍正常加载字段、渲染/校验单元格并结束 loading，不卡遮罩。
4. **运行时动态切换**：
   - 宿主不重新挂载即可动态切换 `true ↔ false`。
   - 从 `false` 切回 `true` 时，面板以展开态重新挂载，数据集面板直接展示已加载的 `dataSetSelectedList`，属性面板同步当前选中的单元格/选区（`notifyCellCoords` 同步使用 `prevNotify` 维护最新选区快照）。
   - 任一侧显隐变化后，在下一帧触发 `hot.refreshDimensions()` 与 `hot.render()`，保证中间表格视口立即适配新宽度。

### 二、简约工具栏反转修复

1. **开关语义**：
   - `simpleToolbar === true`（开关开启）→ `flat` 单行简约工具栏；
   - `simpleToolbar === false`（开关关闭）→ `ribbon` 三标签 Ribbon 工具栏。
2. **默认值与缓存升级**：
   - 首次打开（无本地缓存）默认展示 **Ribbon 工具栏**，即 `simpleToolbar` 默认值为 `false`。
   - `simpleToolbarStorage` 缓存键由 `report.simpleToolbar.v2` 升级为 `report.simpleToolbar.v3`，`parseSimpleToolbarStorageValue` 与 `getCachedSimpleToolbar` 默认参数同步改为 `false`，避免存量浏览器中的旧反转缓存导致升级后模式错乱。
3. **顶部「导入导出」联动与多语言**：
   - `TopHeaderTitle` 中的 `export_drop` 显隐判断同步反转：仅在 Ribbon 模式（`!simpleToolbar`）隐藏顶部「导入导出」（由 Ribbon「开始」标签承载），简约工具栏模式（`simpleToolbar === true`）保留顶部「导入导出」。
   - 顶部标签文案改走 `getReportText('simpleToolbar', '简约工具栏')`，保留中文兜底。
4. **公共面边界**：
   - 不新增 `simpleToolbar` prop；`storeState.simpleToolbar` 直接使用修正后的正语义，不保留反向镜像字段。

## 文档与演示

- 更新 `docs/excelTable/excel.md` 的属性表与接入说明。
- 在 `docs/excelTable/code/design.tsx` 增加「数据集面板」「属性面板」两个演示开关。
- 无不可逆架构权衡，不新增 ADR。

## 验证清单

- [x] `simpleToolbarStorage`（v3 键、默认 `false`、解析逻辑）单测通过
- [x] `CusToolBar`（`true -> flat`、`false -> ribbon`）与 `TopHeaderTitle`（开关、文案、`export_drop` 联动）单测通过
- [x] `DesignReportTable` `showDataSetPanel` / `showPropertyPanel`（默认、隐藏、双隐、隐藏时数据集加载完成、动态切换同步数据/选区、触发 `refreshDimensions`）单测通过
- [x] `@newgrand/udp-report-table` 既有测试与包构建通过
- [ ] 根目录文档导航检查 `node --test tests/*.test.cjs`（11/12 通过；`docs-navigation` 缺失 `demoLinks.tsx` 为既有基线问题，真实浏览器交互仍待验收）

## Comments

- 2026-12-25：完成两轮需求澄清，术语已更新至 [[report-table-同步术语表]]，规格已归档，进入实施阶段。
- 2026-12-25：本地实现与验证完成（未提交、未推送、未发包）：
  - 源码改动 9 个文件：`src/simpleToolbarStorage.ts`、`src/store.tsx`、`src/design/types.ts`、`src/design/index.tsx`、`src/design/components/leftAddDataSet/index.tsx`、`src/design/components/topHeaderTitle/index.tsx`、`src/design/TableDesign/components/cusToolbar/index.tsx`、`src/design/TableDesign/components/cusToolbar/rightCellProperties/index.tsx`、`src/design/TableDesign/components/customTable/utils/notify.ts`。
  - 文档与演示更新：`docs/excelTable/excel.md`、`docs/excelTable/code/design.tsx`。
  - 单测：`tests/simple-toolbar-toggle.test.cjs`、`tests/design-panel-visibility.test.cjs` 及 `tests/design-print-setting.test.cjs`，联合 14 组专项/边界回归共 140 项全部通过；Prettier 格式化与 `@newgrand/udp-report-table` `npm run build`（`es/`、`lib/` 及 `.d.ts`）通过。
  - 待办：文档站（`npm start`）真实浏览器中目视确认左右侧栏隐藏后的宽度适配与简约工具栏切换，以及后续按需提交/发包。
- 2026-12-25：完成双轴 `/code-review` 并修复全部确认项：
  - Spec 轴：在 `src/design/TableDesign/components/tableSheets/index.tsx` 的路由切换 `useLayoutEffect` 与 `handleInitData` 中清理 `hotTableNotifyKey.selectedCoords` 的 `prevNotify` 快照并在初始化空白设计后 `selectCell(0, 0)`，防止原地切至空白/空设计后再展开属性面板时回放旧报表选区；补充原地切表回归测试并更新 `tests/design-detail-wait-state.test.cjs` 依赖桩。
  - Standards 轴：在 `src/design/index.tsx` 抽出 `scheduleHotRefresh` 消除两处 rAF 重复；在 `src/design/TableDesign/components/cusToolbar/rightCellProperties/index.tsx` 抽出 `resolveLiveCellMeta` 复用实时元数据读取（保留 `e` 变量名以满足 `udp-report-table-boundaries` 约束）；在 `src/design/components/leftAddDataSet/index.tsx` 去掉无调用方的 `listRef.setDataSetSelectedList` 并抽出 `getLatestDataSetList`；清理 `tests/simple-toolbar-toggle.test.cjs` 中冗余的 `contextMod`。
  - 复验：Prettier、`@newgrand/udp-report-table` `npm run build` 及 15 组共 **147 / 147 项**测试全部通过（仍未提交/未发包）。
