---
date: 2026-12-07
updated: 2026-12-07
status: fixed-and-verified
test_env: http://192.168.8.192:30072/
browser_tool: ego-browser v2.2.1 (TaskSpace 6) + Antigravity Gemini 4 Hydrogen (High)
---

# i6s 缺陷修复记录（2026-12-07，原归属推测 report-web）

> [!IMPORTANT] 仓库归属修正说明
> 本批 4 张缺陷单在监控巡检阶段按启发式规则初步推测归属 `report-web`（文件名沿用约定 `修复记录-2026-12-07-report-web.md`）。经 2026-12-07 在测试环境 `http://192.168.8.192:30072/` 实测复现与源码交叉核对，**4 张单的实际根因均不在 `report-web` 仓库代码内**：
> - `B-261204-000080`：**根因在 `ng-design`（`packages/@newgrand/udp-report-table`）（置信高，已复现验证）**。
> - `B-261204-000069`：**根因在 `ng-design`（`packages/@newgrand/udp-report-table`）（置信高，已复现验证）**。
> - `B-261204-000068`：**根因在 `msgfiweb/frc` 宿主未订阅预览事件（置信高，已复现验证）**——owner 已决定不在 `udp-report-table` 补兜底，单子直接转交 `msgfiweb/frc` 负责人。
> - `B-261203-000078`：**问题一（筛选结果渲染很慢/不自动重绘）根因在 `ng-design`（`packages/@newgrand/udp-report-table`）（置信高，已复现验证）；问题二（结果不符）单条件在当前测试环境已修复，但发现 `msgfiweb/frc` 多条件筛选仍存在逻辑缺陷（置信高，已复现验证，仅记录归属 `msgfiweb/frc` 不修）**。
>
> 经 owner 拍板确认：已在 `ng-design` 新建独立子工作树 `/Users/jinxu/orca/workspaces/ng-design/fix-i6s-3bugs`（分支 `fix/i6s-261204-000080-000069-000078`，基于 `origin/ljx-7.0`）完成 3 处组件层修复并独立提交（未 push / 未发包 / 未建 MR），并在 `report-web` 通过 `LOCAL_REPORT_TABLE=1` + Antigravity `Gemini 4 Hydrogen (High)` 驱动 `ego-browser` 完成回归验证；`report-web` 工作树保持干净无改动。

## 总览表

| 单号 | 简述 | 复现结论 | 归属修正 | 改动状态 / Commit | 回归验证 |
|---|---|---|---|---|---|
| [[#B-261204-000080]] | 6.5.2报表设计，单元格条件属性设置，选择字体颜色时，无法点击 | 7.0 环境已复现（6.5.2-dev 源码无此问题） | 根因在 `ng-design`（`@newgrand/udp-report-table`）（置信高，已复现验证） | 已修复（`ng-design` `22aa7f049`） | 已回归通过（Gemini 4 Hydrogen + ego-browser） |
| [[#B-261204-000069]] | 【7.0】集团报表表样，报表格式设计时设置强制分页后，右键取消时样式展示有问题 | 已复现 | 根因在 `ng-design`（`@newgrand/udp-report-table`）（置信高，已复现验证） | 已修复（`ng-design` `41ccd21f0`） | 已回归通过（Gemini 4 Hydrogen + ego-browser） |
| [[#B-261204-000068]] | 【7.0】集团报表表样，打印预览没有效果，未请求接口 | 已复现 | 根因在 `msgfiweb/frc` 宿主未订阅预览事件（置信高，已复现验证） | 已转交 `msgfiweb/frc`（owner 决定，不在 `udp-report-table` 补兜底） | 转交 `msgfiweb/frc` 验收 |
| [[#B-261203-000078]] | 【7.0】集团报表表样，使用工具-筛选进行数据过滤，筛选结果与实际筛选条件不符，且筛选结果渲染很慢 | 问题一已复现；问题二单条件已正常，另发现多条件逻辑缺陷 | 问题一根因在 `ng-design`（`@newgrand/udp-report-table`）；问题二根因在 `msgfiweb/frc`（置信高，已复现验证） | 问题一已修复（`ng-design` `b4e1f0b59`）；问题二仅记录归属 `msgfiweb/frc` 不修 | 问题一已回归通过（Gemini 4 Hydrogen + ego-browser）；问题二转交 `msgfiweb/frc` |

### 测试环境与会话说明

- **测试地址**：`http://192.168.8.192:30072/`（7.0 主产品）。
- **登录会话**：由 owner 在 `ego-browser`（TaskSpace 6）手动登录完成（实测在线会话用户为 `ljx` / 账套 `000`/`0010`）。
- **入口说明**：
  - `B-261204-000080`：经门户顶部「报表设计」入口打开 `yqq常用报表-菜单`（`id=3080000000000009`，`/ngweb/report/index.html#/tableDesign/TableManager/design`），与原单缺陷截图完全一致（该环境无独立 6.5.2 入口，且原单元数据与截图本身即 7.0 环境）。
  - `B-261204-000069` / `B-261204-000068` / `B-261203-000078`：门户菜单点击「集团报表表样」时 `/Portal.mvc/CheckUrlForPortal` 返回 `当前操作员未分配模块(报表中心)`，通过同登录态直接打开菜单对应的业务路由 `/msgfiweb/frc/#/frc/reportTemplate/group/list?HideMenu=true&multiCooperate=0&busCode=GfiGroupReportStyle`，选中 `10003 现金流量表(简表)` 点击「格式设计」进入 `/msgfiweb/frc/#/frc/reportForm/form?id=5&otype=ReportTemplateEdit&isTemplate=1&fromBusType=GfiGroupReportStyle`（与 3 张单缺陷截图中的 `000杭州新中大科技00现金流量表(简表)` 完全一致）。

---

## B-261204-000080

- **简述**：6.5.2报表设计，单元格条件属性设置，选择字体颜色时，无法点击
- **原归属推测**：`report-web`（`6.5.2-dev`，置信高）
- **归属修正**：**根因在 `ng-design`（`packages/@newgrand/udp-report-table`）（置信高，已复现验证）**
- **复现结论**：**已复现（7.0 环境 100% 复现，与缺陷截图完全一致；核查 `report-web` `origin/6.5.2-dev` 源码不存在该问题）**

### 复现步骤与现象

1. 在 `http://192.168.8.192:30072/` 门户点击顶部「报表设计」，在列表中找到原单截图对应的报表 `yqq常用报表-菜单`（`id=3080000000000009`），点击「设计」。
2. 选中单元格后切换到右侧属性面板「交互」页签，点击「单元格条件属性」→「设置」，弹出「条件设置」对话框。
3. 在「那么修改下列交互样式」区域点击「添加」→ 选择「颜色」，点击新增行中的颜色选择按钮。
4. **实际现象**：弹出的颜色选择 Popover 宽度仅 `80px`，仅显示「无填充 / 标准颜色 / 最近使用 / 更多颜色 ▶」四段文字，所有色块不可见、无法点击。

### 关键 DOM / CSS 证据

- 弹出层节点：`<div class="ant-popover css-1a39f68 ant-popover-placement-right">`（直接挂载在 `document.body` 下，**不在 `.udp-report-table` 容器内**），尺寸 `width: 80px, height: 183px`。
- 色块节点：`<div id="#FFFFFF" class="color-item " style="background-color: rgb(255, 255, 255);"></div>` 的计算样式为 `width: 0px; height: 0px; display: block`，其父 `<td>` 仅 `2px × 2px`。
- 页面样式表 `http://192.168.8.192:30072/ngweb/report/6079.7ff3e5db.chunk.css` 中的色块尺寸规则被严格限定在 `.udp-report-table` 作用域下：
  ```css
  .udp-report-table .color-table td .color-item {
    width: 20px;
    height: 20px;
    border: 1px solid rgba(204, 203, 203, 0.43);
  }
  ```

### 根因定位

1. **单据版本与截图核对**：原单元数据为 `项目/产品/版本：i8 7.0 / i8 / 7.0`，缺陷截图左上角为 `i8 pro 新中大科技 AI` + 右上角 `AI助手` + 报表 `yqq常用报表-菜单` / 数据集 `yqq查打印模板-30条数据`，实为 **7.0 环境**（可能系测试 6.5.2 同步到 7.0 的条件属性功能时提单）。
2. **`ng-design`（`@newgrand/udp-report-table`）缺陷位置**：
   - `packages/@newgrand/udp-report-table/src/style.less`（L4–L19）将 `colorPicker/style.less` 整体包在 `.udp-report-table { ... }` 作用域下。
   - 工具栏色块按钮 `packages/@newgrand/udp-report-table/src/design/TableDesign/components/cusToolbar/components/cellColorBtn/index.tsx`（L5、L54–L56）正确传入了 `getPopupContainer={getUdpReportTablePopupContainer}`，因此工具栏字体色/填充色正常。
   - 条件属性样式渲染器 `packages/@newgrand/udp-report-table/src/design/TableDesign/components/cusToolbar/rightCellProperties/xtypes/CellLinkConditionProps/InteractionTable/styleRender.tsx`（L50–L69）中的 `<Popover trigger={'click'} placement="right" content={<CustomColorPicker ... />}>` **漏传了 `getPopupContainer={getUdpReportTablePopupContainer}`**（同时影响 `color` 字体颜色与 `bg` 背景色两类）。由于「条件设置」弹窗本身挂载在 `document.body`，Popover 默认挂到 `body` 后脱离 `.udp-report-table` 作用域，导致 `.color-table` / `.color-item` / `.none-bg` / `.more-color` 样式全部失效，色块宽高为 `0×0` 无法点击。
   - 顺带发现：`styleRender.tsx`（L13–L26）中 `color` / `bg` 未同步 `6.5.2-dev` 提交 `3fc57087` 的透明值转换（`bgClassSuffixToPickerValue` / `pickerValueToBgClassSuffix` 及字体色 `noFillValue` 处理），点击「无填充」后会出现原单截图中的 `#transparent` 显示问题。
3. **为何不在 `report-web` `6.5.2-dev`**：核查 `origin/6.5.2-dev` 的 `src/components/report/design/components/cusToolbar/components/colorPicker/style.less`（L1–L52）与 `.umirc.ts`，其 `.color-table td .color-item` 为全局样式、无 `.udp-report-table` 作用域限制，不存在色块 `0×0` 无法点击的问题。

### 修复前截图

![[attachments/2026-12-07/B-261204-000080-fix-before.png]]

### 改动文件 / Commit / 分支

- **仓库与工作树**：`ng-design`（独立子工作树 `/Users/jinxu/orca/workspaces/ng-design/fix-i6s-3bugs`，基线 `origin/ljx-7.0`；`report-web` 未改动）
- **分支**：`fix/i6s-261204-000080-000069-000078`
- **Commit**：`22aa7f049`（`fix(report-table): B-261204-000080 条件属性颜色选择器弹层挂载到组件样式作用域`）
- **改动文件**：
  1. `packages/@newgrand/udp-report-table/src/design/TableDesign/components/cusToolbar/rightCellProperties/xtypes/CellLinkConditionProps/InteractionTable/styleRender.tsx`（引入 `getUdpReportTablePopupContainer`，为 `ColorRender` 的 `<Popover>` 传入 `getPopupContainer={getUdpReportTablePopupContainer}`）
  2. `packages/@newgrand/udp-report-table/tests/condition-color-picker.test.cjs`（新增回归单测）
- **构建与单测**：
  - `npm run build`（`father build`，含 esm / cjs / `.d.ts` 类型声明编译）：**通过**（注：根目录 `typescript@4.4.2` 直接运行 `tsc --noEmit` 在第三方 `node_modules/@types/d3-dispatch/index.d.ts:91` 报 TS 5 `const` 类型参数语法错误，组件源码零错误）。
  - `npx prettier --check`（本单修改的 2 个文件）：**通过**。
  - 相关回归单测（含 `condition-color-picker.test.cjs`、`condition-field-left-value.test.cjs`、`udp-report-table-boundaries.test.cjs`）：**57/57 通过**。

### 回归验证步骤与结果（Hydrogen 模型驱动）

- **驱动模型**：**Antigravity `Gemini 4 Hydrogen (High)`（`agy --model gemini-4-hydrogen-high`）实际驱动 `ego-browser`**。
- **验证环境**：本地 `report-web`（`LOCAL_REPORT_TABLE=1 NG_DESIGN_ROOT=/Users/jinxu/orca/workspaces/ng-design/fix-i6s-3bugs PORT=8473`）通过独立 `ngproxy`（`localhost:9889` → `192.168.8.192:30072`）加载 `http://localhost:8473/#/tableDesign/TableManager/design?id=3080000000000009&name=yqq%E5%B8%B8%E7%94%A8%E6%8A%A5%E8%A1%A8-%E8%8F%9C%E5%8D%95`。
- **操作与实测指标**：
  1. 选中单元格 `C3` → 右侧「交互」页签 → 点击「单元格条件属性」→「设置」打开「条件设置」弹窗。
  2. 在「那么修改下列交互样式」点击「添加」→ 选择「颜色」，点击颜色选择按钮。
  3. DOM 核验：`inStyleHost: true`（色块挂载在 `.udp-report-table` 容器内）、`colorItemSize: "20px x 20px"`、`popoverWidth: 260.76px`（修复前 `80px` / 色块 `0px x 0px`）。
  4. 真实点击 `#ED7D31` 色块，按钮回显变为 `#ED7D31` 且写入「最近使用」，色块矩阵清晰可点。
- **验证结论**：**通过**。

![[attachments/2026-12-07/B-261204-000080-fix-after.png]]

### 待人工确认项

- 合并 `fix/i6s-261204-000080-000069-000078` 并发布新版 `@newgrand/udp-report-table` 后，`report-web` 与 `msgfiweb/frc` 升级依赖即可生效（本次未 push / 未发包 / 未建 MR）。
- 顺带记录：`styleRender.tsx` 选择「无填充」时可能回显 `#transparent`（非本次阻断点击缺陷，如需对齐 `6.5.2-dev` 提交 `3fc57087` 可后续单独处理）。

---

## B-261204-000069

- **简述**：【7.0】集团报表表样，报表格式设计时设置强制分页后，右键取消时样式展示有问题
- **原归属推测**：`report-web`（`jinxu/ljx-7.0`，置信中）
- **归属修正**：**根因在 `ng-design`（`packages/@newgrand/udp-report-table`）（置信高，已复现验证）**
- **复现结论**：**已复现（在 `msgfiweb/frc` 集团报表表样 `10003 现金流量表(简表)` 报表格式设计页 100% 复现，且 `report-web` 7.0 页面样式表亦存在同名全局 `.selected` 冲突）**

### 复现步骤与现象

1. 打开 `http://192.168.8.192:30072/msgfiweb/frc/#/frc/reportForm/form?id=5&otype=ReportTemplateEdit&isTemplate=1&fromBusType=GfiGroupReportStyle`（`10003 现金流量表(简表)` 格式设计页）。
2. 在第 5 行（`D5`「报表项2」）右键，点击「强制分页（打印时）」，行上方出现红色分页虚线。
3. 再次在第 5 行右键准备取消强制分页。
4. **实际现象**：右键菜单中「强制分页（打印时）」整行被一条纯蓝色矩形盖住，仅在最左侧可见白色勾选符 `✓`，文字「强制分页（打印时）」被完全遮挡。

### 关键 DOM / CSS 证据

- 菜单项 HTML：
  ```html
  <div class="htItemWrapper"><span class="selected">✓</span>强制分页（打印时）</div>
  ```
- `span.selected` 实测盒模型与计算样式：`width: 211px; height: 21px; position: absolute; top: 4px; left: 4px; right: 0px; bottom: 7px; margin: -2px 0px 0px; background-color: rgb(56, 119, 252); color: rgb(255, 255, 255);`。
- 冲突的两条样式来源：
  1. `http://192.168.8.192:30072/msgfiweb/frc/shared.6cb9e9dc.chunk.css`（来自 `@newgrand/udp-report-table`）：
     ```css
     .udp-report-table .htContextMenu table tbody tr td div span.selected {
       position: absolute;
       right: 0px;
       left: 4px;
       margin-top: -2px;
     }
     ```
  2. `http://192.168.8.192:30072/msgfiweb/frc/vendor-newgrand.ee256802.css`（宿主基础依赖全局样式；实测 `report-web` 7.0 的 `/ngweb/report/umi.9cc42a9f.css` 同样包含该条规则）：
     ```css
     .selected {
       color: rgb(255, 255, 255);
       background-color: var(--primary-color, #1890ff);
     }
     ```

### 根因定位

- **`ng-design`（`@newgrand/udp-report-table`）缺陷位置**：
  - `packages/@newgrand/udp-report-table/src/design/TableDesign/components/customTable/menu/contextMenu.ts`（L488–L495）：仍输出 `<span class="selected">✓</span>`。
  - `packages/@newgrand/udp-report-table/src/design/TableDesign/components/customTable/cus-theme.less`（L356–L361、L388–L391）：仍为 `div span.selected { position: absolute; right: 0; left: 4px; margin-top: -2px; }`。
- **历史对比证据**：`report-web` 的 `6.5.2-dev` 分支在提交 `6034b003`（`2026-09-20`，`fix: 修复强制分页的样式问题。`）中已经将 `span.selected` 改名为 `span.htForcePageBreakSelected` 来规避全局 `.selected` 冲突；但组件拆包至 `ng-design` 的 `@newgrand/udp-report-table` 后，7.0 版本尚未同步此改动。
- 另外 `handsontable.full.min.css` 内部本身仍有一条 `.htContextMenu table tbody tr td div span.selected`，建议在 `ng-design` 修复时：1）同步将 `force_page_break` 改用 `span.htForcePageBreakSelected`（且 `right: auto` 避免横向铺满遮挡）；2）同时在 `cus-theme.less` 为 `.htContextMenu table tbody tr td div span.selected` 显式重置 `background-color: transparent; color: inherit; right: auto;` 兜底其它 Handsontable 内置勾选项。

### 修复前截图

![[attachments/2026-12-07/B-261204-000069-fix-before.png]]

### 改动文件 / Commit / 分支

- **仓库与工作树**：`ng-design`（独立子工作树 `/Users/jinxu/orca/workspaces/ng-design/fix-i6s-3bugs`，基线 `origin/ljx-7.0`；`report-web` 未改动）
- **分支**：`fix/i6s-261204-000080-000069-000078`
- **Commit**：`41ccd21f0`（`fix(report-table): B-261204-000069 强制分页右键勾选改用独立类名避免被全局样式覆盖`）
- **改动文件**：
  1. `packages/@newgrand/udp-report-table/src/design/TableDesign/components/customTable/menu/contextMenu.ts`（L493：将 `<span class="selected">✓</span>` 改为 `<span class="htForcePageBreakSelected">✓</span>`，与 `report-web` 提交 `6034b003` 对齐）
  2. `packages/@newgrand/udp-report-table/src/design/TableDesign/components/customTable/cus-theme.less`（L356–L363、L391–L395：为 `htForcePageBreakSelected` 及 `selected` 勾选符显式设置 `right: auto; color: inherit; background-color: transparent;` 及对应 RTL 规则）
  3. `packages/@newgrand/udp-report-table/tests/force-page-break-menu-style.test.cjs`（新增回归单测）
- **构建与单测**：`father build` 通过，`force-page-break-menu-style.test.cjs` 及关联 57/57 单测全部通过（`cus-theme.less` 与新单测 `prettier --check` 通过；`contextMenu.ts` 存在历史非本次改动行的既有格式告警，保持最小改动未格式化无关代码）。

### 回归验证步骤与结果（Hydrogen 模型驱动）

- **驱动模型**：**Antigravity `Gemini 4 Hydrogen (High)`（`agy --model gemini-4-hydrogen-high`）实际驱动 `ego-browser`**。
- **验证环境**：本地 `report-web`（`LOCAL_REPORT_TABLE=1`，端口 `8473`）加载 `yqq常用报表-菜单` 设计页；先确认页面样式表包含与 `msgfiweb/frc` 同款的全局 `.selected` 蓝底规则（`hasGlobalSelectedRule: true`）。
- **操作与实测指标**：
  1. 右键数据行点击「强制分页（打印时）」，分页红线正常出现。
  2. 再次右键该行并悬停「强制分页（打印时）」，DOM 与计算样式核验：`spanClass: "htForcePageBreakSelected"`、`spanBg: "rgba(0, 0, 0, 0)"`（透明）、`spanWidth: 10.57px`（修复前 `211px` 实心蓝条遮挡文字），菜单文字 `✓ 强制分页（打印时）` 清晰完整。
  3. 点击「强制分页（打印时）」完成取消，`canceledCleanly: true`。
- **验证结论**：**通过**。

![[attachments/2026-12-07/B-261204-000069-fix-after.png]]

### 待人工确认项

- 待 `ng-design` 合并发包后，`msgfiweb/frc` 与 `report-web` 升级 `@newgrand/udp-report-table` 即可全量消除冲突（本次未 push / 未发包 / 未建 MR）。

---

## B-261204-000068

- **简述**：【7.0】集团报表表样，打印预览没有效果，未请求接口
- **原归属推测**：`report-web`（`jinxu/ljx-7.0 / 6.5.1 / 6.5.2 / 6.5.2-dev`，置信中）
- **归属修正**：**根因在 `msgfiweb/frc` 宿主未订阅 `previewReportSchema-${reportId}` 预览事件（置信高，已复现验证）**（owner 决定不在 `@newgrand/udp-report-table` 补兜底，转交 `msgfiweb/frc` 负责人）
- **复现结论**：**已复现（在 `msgfiweb/frc` 集团报表表样页 100% 复现；对照验证 `report-web` 自身的报表设计页点击「打印预览」可正常跳转「报表预览」）**

### 复现步骤与现象

1. 打开 `http://192.168.8.192:30072/msgfiweb/frc/#/frc/reportForm/form?id=5&otype=ReportTemplateEdit&isTemplate=1&fromBusType=GfiGroupReportStyle`。
2. 钩住 `console.log` / `console.error` / `window.fetch` / `XMLHttpRequest.prototype.open` / `window.open`，点击「开始」工具栏中的「打印预览」按钮。
3. **实际现象**：界面无任何反应、无弹窗、无跳转、无报错；`fetch` 与 `XHR` 请求数为 `0`；仅控制台输出 1 条日志：
   ```text
   预览数据: {"reportId":"5","dataSetIds":[],"globalProperty":"{...}","sheetProperty":...} 5
   ```
4. 追加对照验证：
   - 点击同页面右上角「预览」按钮，现象完全一致（同样仅输出 `预览数据: [object Object] 5`，无弹窗无请求）。
   - 在 `report-web` 自身的报表设计页（`/ngweb/report/index.html#/tableDesign/TableManager/design?id=3080000000000009`）点击同一工具栏「打印预览」按钮，**正常打开**新页签「报表预览」（`/tableDesign/TableManager/preview`）。

### 关键代码与事件链路证据

1. **`ng-design`（`@newgrand/udp-report-table`）组件层链路**：
   - `packages/@newgrand/udp-report-table/src/design/TableDesign/components/cusToolbar/buttons.tsx`（L335）：工具栏按钮 `{ id: 'ribbon_preview', text: '打印预览' }`。
   - `packages/@newgrand/udp-report-table/src/design/TableDesign/components/cusToolbar/index.tsx`（L173–L175）：点击 `ribbon_preview` 触发 `NG.getPageObserver().notify('table_preview', hotTableNotifyKey.headerAction)`（与右上角「预览」按钮 `table_preview` 走同一事件）。
   - `packages/@newgrand/udp-report-table/src/design/components/topHeaderTitle/index.tsx`（L503–L507）→ `utils.ts`（L9–L14）：
     ```ts
     export async function handlePreviewReportData(savedPayload, reportId) {
       console.log('预览数据: ', savedPayload, reportId);
       NG.getObserver().prevNotify(savedPayload, `previewReportSchema-${reportId}`);
       Promise.resolve();
     }
     ```
   - 可见组件库本身**只负责发布 `previewReportSchema-${reportId}` 事件，不发请求也不打开预览页**，完全依赖宿主订阅处理。
2. **`report-web` 宿主（已正常接入）**：
   - `src/pages/TableManager/design/index.tsx`（L13–L32）订阅了 `previewReportSchema-${reportId}`，并调用 `NG.open('/tableDesign/TableManager/preview', ...)` 打开报表预览。
3. **`msgfiweb/frc` 宿主（缺失订阅）**：
   - 检视测试环境线上脚本 `http://192.168.8.192:30072/msgfiweb/frc/shared.a171bb3d.async.js`：`msgfiweb/frc` 封装了 `<DesignReportTable financeTax={true} autoLoad={false} apiExecutor={...} headerToolbarCfg={...} />`，但整个前端包中 `previewReportSchema-` 仅出现 `1` 次（即组件库内部 `prevNotify` 发布处），**没有任何订阅方**。
   - 同时 `msgfiweb/frc` 内部已有用于报表列表/批量打印的 `useReportPrint()`（含 `printReports` 与 `report-print-preview-modal` PDF 预览弹窗），但未接到 `/frc/reportForm/form` 格式设计页的「打印预览」事件上。

### 修复前截图

![[attachments/2026-12-07/B-261204-000068-fix-before.png]]

### 改动文件 / Commit / 分支

- **改动状态**：**转交 `msgfiweb/frc`（owner 决定，不在 `udp-report-table` 补兜底）**
- **改动文件**：无（`report-web` 与 `ng-design` 均不改动；转交材料见文末 [[#给 msgfiweb/frc 团队的排查与改动说明]]）。
- **分支 / Commit**：无。
- **回归验证**：待 `msgfiweb/frc` 负责人接入 `previewReportSchema-${reportId}` 订阅后验收。

### 待人工确认项

- 无（owner 已拍板：不在 `@newgrand/udp-report-table` 补兜底，仅记录归属 `msgfiweb/frc` 并转交 `msgfiweb/frc` 负责人处理）。

---

## B-261203-000078

- **简述**：【7.0】集团报表表样，使用工具-筛选进行数据过滤，筛选结果与实际筛选条件不符，且筛选结果渲染很慢
- **原归属推测**：`report-web`（`jinxu/ljx-7.0`，置信中）
- **归属修正**：
  - **问题一（筛选结果渲染很慢 / 不自动重绘）**：**根因在 `ng-design`（`packages/@newgrand/udp-report-table`）（置信高，已复现验证）**。
  - **问题二（筛选结果与实际筛选条件不符）**：**根因在 `msgfiweb/frc`（置信高，已复现验证；当前环境单条件已修复，但多条件筛选仍存在逻辑缺陷）**。
- **复现结论**：
  - **问题一：100% 复现**——点击「T.工具」→「筛选」后，`POST /msgfi/frc/FrFilter/getList` 仅耗时 `193ms`，但表格在长达 **23 秒**内完全未刷新（仍显示 21 行）；随后手动点击表格任意单元格，视图**瞬间**刷新为筛选后的 1 行。
  - **问题二：单条件未复现（已修复），但源码实锤多条件逻辑缺陷**——当前测试环境该表样（`id=5`）筛选条件于 `2026-12-04 14:21:42` 被更新为 `C > 6000`；实测筛选后仅保留第 4 行 `7792.010000`，第 7 行 `99.9999999993231312312312` 已被正确过滤。但检视 `msgfiweb/frc` 筛选求值模块（webpack module `44284`）发现多条件 `reduce` 丢弃了累加器，存在明确逻辑 bug。

### 复现步骤与关键网络/渲染证据

1. 打开 `http://192.168.8.192:30072/msgfiweb/frc/#/frc/reportForm/form?id=5&otype=ReportTemplateEdit&isTemplate=1&fromBusType=GfiGroupReportStyle`。
2. 点击「T.工具」→「设置筛选条件」，查看当前已保存条件为 `C > 6000`，关闭弹窗。
3. 钩住 `fetch`/`XHR` 与 `performance.now()`，点击「T.工具」→「筛选」：
   - 请求 `POST /msgfi/frc/FrFilter/getList`（`data: { phidReport: "5" }`）状态 `200`，耗时 **`193ms`**，返回：
     ```json
     {"Data":[{"phId":"3080000000000003","ngUpdateDt":"2026-12-04 14:21:42","columnName":"C","operator":3,"filterValue":"6000","phidReport":"5"}]}
     ```
   - 接口返回后持续轮询观察表格 DOM 23 秒，可见行数始终维持 `21` 行（第 1–15 行全部可见），**没有任何重绘发生**。
4. 手动点击表格区域触发 Handsontable 交互，表格立即刷新为 `1` 行：仅保留第 4 行 `报表项1 | C=7792.010000`。

### 根因定位

1. **问题一（筛选后不刷新 / 感知为“渲染很慢”）——`ng-design`（`@newgrand/udp-report-table`）**：
   - `msgfiweb/frc` 工具菜单 `8005`（筛选）在获取到条件后，逐行调用组件库暴露的命令式 API `je.showRow(row)` / `je.hideRow(row)`。
   - `ng-design` 中 `packages/@newgrand/udp-report-table/src/api/reportTableApi.ts`（L357–L375，同类问题亦见 L385–L403 的 `hideCol`/`showCol`）：
     ```ts
     const hideRow = (row: number) => {
       const hot = runtime.getHot();
       if (!hot || !inRows(hot, row)) return false;
       if (!runtime.canMutate()) return false;
       const plugin = hot.getPlugin?.('hiddenRows');
       if (!plugin?.hideRow) return false;
       plugin.hideRow(row);
       return true;
     };
     ```
   - Handsontable 的 `hiddenRows.hideRow(row)` / `showRow(row)` 与 `hiddenColumns.hideColumns` / `showColumns` **仅修改内部索引映射，不会主动调用 `hot.render()`**。因此宿主循环调用完所有行的 `hideRow`/`showRow` 后画面停滞不动，直到用户再次点击表格或打开弹窗触发重绘才突然显示结果，被测试人员直观感知为“接口快但渲染极慢”。
   - **修复方向（组件层）**：在 `reportTableApi.ts` 的 `hideRow` / `showRow` / `hideCol` / `showCol` 成功变更后，通过微任务/帧合并（如 `queueMicrotask` 或 `requestAnimationFrame` 按 `hot` 实例去重，避免 `for` 循环 N 行触发 N 次全量 `render()`）自动触发一次 `hot.render()`（并做好销毁态 `hot.isDestroyed` 保护）。
2. **问题二（筛选条件判断逻辑）——`msgfiweb/frc`**：
   - 线上包 `shared.a171bb3d.async.js` 中模块 `44284` 的数值比较函数 `C` 已将字符串去逗号并 `Number()` 解析后再比较（因此单条件 `C > 6000` 能正确排除 `99.9999999...`，说明单条件字符串字典序比较问题已在 `2026-12-03` 提单后被修正）。
   - **但模块 `44284` 导出的多条件聚合函数 `M`（即 `Nn`）仍存在明显 bug**：
     ```js
     M = function (H, P) {
       return H.reduce(function (_, y) {
         return C(P(y), y.filterValue, y.operator); // 漏写 `_ &&`！累加器 `_` 被完全丢弃
       }, !0);
     };
     ```
     当用户配置 ≥2 条筛选条件时，前面所有条件的判定结果都会被覆盖，最终仅最后一条条件生效（且未提前短路）。

### 修复前截图

![[attachments/2026-12-07/B-261203-000078-fix-before.png]]

> 说明：截图为点击「筛选」后 23 秒仍未重绘、随后点击表格触发重绘后瞬间呈现的 1 行结果（第 4 行 `C=7792.010000`）。

### 改动文件 / Commit / 分支

- **改动状态**：**问题一已修复（`ng-design`）**；**问题二（`msgfiweb/frc` 多条件 `reduce` 逻辑缺陷）仅记录归属 `msgfiweb/frc`，不修**（转交材料见文末 [[#给 msgfiweb/frc 团队的排查与改动说明]]）。
- **仓库与工作树**：`ng-design`（独立子工作树 `/Users/jinxu/orca/workspaces/ng-design/fix-i6s-3bugs`，基线 `origin/ljx-7.0`；`report-web` 未改动）
- **分支**：`fix/i6s-261204-000080-000069-000078`
- **Commit**：`b4e1f0b59`（`fix(report-table): B-261203-000078 hideRow/showRow 变更后微任务合并触发重绘`）
- **改动文件**：
  1. `packages/@newgrand/udp-report-table/src/api/reportTableApi.ts`（扩展 `ReportTableHotLike` 的 `render?()` / `isDestroyed?`；新增基于 `WeakSet` + `queueMicrotask` 的合批重绘调度 `scheduleHotRender(hot)`，在 `hideRow` / `showRow` / `hideCol` / `showCol` 变更成功后自动合并触发一次 `hot.render()`）
  2. `packages/@newgrand/udp-report-table/tests/report-table-api.test.cjs`（新增批量隐藏/显示微任务合批重绘及 `isDestroyed` 保护单测）
- **构建与单测**：`father build` 通过，`prettier --check` 通过，`report-table-api.test.cjs` 12/12 与关联 57/57 单测全部通过（全量跑 `tests/*.test.cjs` 时有 2 项既有无关 `row-col-headers-*` 用例在当前 Node 26/jsdom 桩下原有报错，与本次改动无关）。

### 回归验证步骤与结果（Hydrogen 模型驱动）

- **驱动模型**：**Antigravity `Gemini 4 Hydrogen (High)`（`agy --model gemini-4-hydrogen-high`）实际驱动 `ego-browser`**。
- **验证环境**：本地 `report-web`（`LOCAL_REPORT_TABLE=1`，端口 `8473`）加载 `yqq常用报表-菜单` 设计页，从 `.udp-report-table` React Fiber 取得实时 `DesignReportTable` 的 `reportApi` 实例（`createReportTableApi` 返回对象）及 Handsontable `hot` 实例，对 `hot.render` 计数插桩。
- **操作与实测指标**：
  1. 初始行头：`rowsBefore: ["1","2","3","4","5","6","7","8"]`。
  2. 同步批量调用 `reportApi.hideRow(2); reportApi.hideRow(3); reportApi.hideRow(4);` 后**不做任何鼠标点击或交互**，等待 300ms：
     - `hideBatchRenderCalls: 1`（3 次连续隐藏合并为 1 次重绘）；
     - 行头立即自动刷新为 `rowsAfterHideNoClick: ["1","2","6","7","8","9","10","11"]`（且左侧第 6 行上方显示隐藏行三角标记 `▾`）。
  3. 同步批量调用 `reportApi.showRow(2); reportApi.showRow(3); reportApi.showRow(4);` 后**不做任何交互**，等待 300ms：
     - `showBatchRenderCalls: 1`；
     - 行头立即自动恢复为 `rowsAfterShowNoClick: ["1","2","3","4","5","6","7","8"]`。
- **验证结论**：**问题一组件层回归通过**。

![[attachments/2026-12-07/B-261203-000078-fix-after.png]]

### 待人工确认项

- 问题一需待 `ng-design` 合并发包、`msgfiweb/frc` 升级 `@newgrand/udp-report-table` 后在集团报表表样端到端复验（本次未 push / 未发包 / 未建 MR）。
- 问题二（`msgfiweb/frc` 模块 `44284` 多条件 `reduce` 丢弃累加器）按 owner 决定仅记录归属并随文末转交说明交由 `msgfiweb/frc` 团队处理。

---

## 给 msgfiweb/frc 团队的排查与改动说明

> 以下两项问题经实测位于 `msgfiweb/frc` 前端仓库（本次测试环境产物位于 `/msgfiweb/frc/shared.a171bb3d.async.js`，本地无 `msgfiweb/frc` 源码仓库，列出对应页面路由、事件名、回调名及线上代码特征以便快速定位）。

### 1. B-261204-000068：集团报表表样格式设计页「打印预览」无效果、未请求接口

- **页面路由**：`/frc/reportForm/form`（`otype=ReportTemplateEdit` / `fromBusType=GfiGroupReportStyle`）
- **现状链路**：
  - 该页通过封装组件渲染 `<DesignReportTable financeTax={true} autoLoad={false} apiExecutor={...} headerToolbarCfg={...} />`。
  - 点击顶部工具栏「开始 → 打印预览」（`id: 'ribbon_preview'`）或右上角「预览」（`id: 'table_preview'`）时，`@newgrand/udp-report-table` 仅会执行：
    ```ts
    NG.getObserver().prevNotify(savedPayload, `previewReportSchema-${reportId}`);
    ```
  - 检索整个 `msgfiweb/frc` 构建产物，`previewReportSchema-` 没有任何 `subscribe` 订阅方，导致点击后既不请求接口也不弹出预览。
- **建议改动点**：
  1. 在 `/frc/reportForm/form` 承载 `DesignReportTable` 的宿主组件中（可对照 `report-web` 的 `src/pages/TableManager/design/index.tsx` L11–L38），使用 `NG.getObserver()` 订阅事件：
     - **事件名**：`previewReportSchema-${reportId}`（挂载前建议 `observer.clearPrevNotify?.(key)` 避免重放历史点击，卸载时执行 `unsubscribe()`）。
  2. 收到 `savedPayload` 后按财税报表业务预期接入预览实现：
     - 若走 PDF 打印预览弹窗，可直接复用 `msgfiweb/frc` 现有 `useReportPrint()`（`printReports` + `previewModal` / `.report-print-preview-modal`）；
     - 若走报表预览页，可参照 `report-web` 转发至预览页路由并传递 `savedPayload`。
  3. 注意确认右上角「预览」（`table_preview`）与功能区「打印预览」（`ribbon_preview`）是否需要区分行为；若需要区分，需与 `@newgrand/udp-report-table` 协同拆分回调/事件。

### 2. B-261203-000078：工具-筛选多条件失效与批量隐藏行配合

- **对应代码位置（线上 bundle 定位特征）**：
  - **工具栏菜单动作 `8005`（`筛选`）**：调用 `POST /msgfi/frc/FrFilter/getList` 获取条件列表，再用 `columnName → columnIndex` 转换并遍历行 `0 .. je.getRows() - 1` 调用 `je.getCellProp(row, col, 'formatData') ?? je.getCellText(row, col)` 与 `je.hideRow(row)` / `je.showRow(row)`。
  - **筛选求值工具模块（webpack module `44284`，导出列名转换与条件评估函数）**：
    ```js
    // 当前实现（多条件时丢弃累加器 _，仅最后一条生效）：
    const matchAll = (conditions, getCellValue) =>
      conditions.reduce((_, cond) => evalSingle(getCellValue(cond), cond.filterValue, cond.operator), true);
    ```
- **建议改动点**：
  1. **改用组件库内置 `applyRowFilter` / `clearRowFilter`（替代宿主自研求值与循环 hideRow）**：`@newgrand/udp-report-table` 已新增行筛选命令式 API（`ng-design` 分支 `feat/udp-report-table-row-filter`，commit `253773a08（已 rebase 到含 b4e1f0b59 的本地 ljx-7.0）`，基线 `origin/ljx-7.0`），内置「且（AND）」语义 `every` 短路求值、数值千分位归一化（非数值不退化为字典序）、批量显隐行与单次微任务合并重绘。**条件持久化仍由宿主负责**；升级新版 `@newgrand/udp-report-table` 后，`msgfiweb/frc` 仅需保留 `FrFilter/getList` 接口读取并将原求值与循环 `hideRow`/`showRow` 替换为如下调用（约 2~3 行）：
     ```ts
     const { Data: list = [] } = await request('/msgfi/frc/FrFilter/getList', {
       method: 'POST',
       data: { phidReport }
     });
     const reportApi = reportRef.current?.reportApi;
     reportApi?.applyRowFilter(
       list.map((c) => ({ columnName: c.columnName, operator: c.operator, filterValue: c.filterValue })),
       {
         startRow: 3, // 按表样实际标题行数设置，跳过表头避免一并隐藏
         getCellValue: (row, col) =>
           reportApi.getCellProp(row, col, 'formatData') ?? reportApi.getCellText(row, col),
         // 注意：组件内置默认数字枚举（已知 3 -> '>'）需与 frc 后端枚举核对，如有差异用 operatorMap 覆盖
         operatorMap: {
           // 3: '>', 4: '<', ...
         }
       }
     );
     // 清除筛选：reportApi?.clearRowFilter({ startRow: 3 });
     ```
  2. **确认标题行/固定表头处理（建议核查）**：当前循环从 `row = 0` 开始遍历全表，第 1–3 行表头也会被 `C > 6000` 隐藏（实测筛选后仅剩第 4 行）；接入 `applyRowFilter` 时传入 `startRow`（如 `startRow: 3`）即可跳过前 N 行标题行，具体表头行数建议与产品确认。
  3. **渲染卡顿/不刷新问题**：`applyRowFilter` / `clearRowFilter` 内部已做批量 plugin 显隐 + 单次 `scheduleHotRender` 重绘；同时 `hideRow`/`showRow` 亦已由 commit `b4e1f0b59` 合并调度 `hot.render()`。`msgfiweb/frc` 升级新版 `@newgrand/udp-report-table` 即可立即生效。
