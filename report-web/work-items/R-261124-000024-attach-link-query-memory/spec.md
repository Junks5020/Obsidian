---
tags:
  - report-web
  - udp-report-table
  - spec
  - R-261124-000024
status: active
date: 2026-12-09
updated: 2026-12-09
---

# R-261124-000024 报表链接支持附件类型、下拉默认值与查询条件记忆

相关：[[00-report-web索引]]、[[report-web-术语表]]

需求来源：[报表链接支持附件类型需求文档](http://ngwiki.newgrand.com/mediawiki/index.php/%E6%8A%A5%E8%A1%A8%E9%93%BE%E6%8E%A5%E6%94%AF%E6%8C%81%E9%99%84%E4%BB%B6%E7%B1%BB%E5%9E%8B%E9%9C%80%E6%B1%82%E6%96%87%E6%A1%A3)

## 1. 范围与跨仓库落点

本次仅在 7.0 工作树同步落地，暂不自动同步 6.5.2 分支：

- **`ng-design`（`packages/@newgrand/udp-report-table`）**：
  - 单元格属性 → 交互 → 链接设置新增「附件」类型（字段附件 / 单据附件）与保存校验、单元格类型收敛。
  - 报表预览端 `linkRender` 插件支持「附件」类型点击打开 `@newgrand/udp-ui` 的 `openAttachment`。
  - 查询设置弹窗 `querySetModal` 下拉控件的「选项值」表格新增「默认」列，并与 `widgetSetting.defaultValue` 双向同步；设计预览 `getQueryParamListBeforePreview` 补齐 `Select` 默认值带入。
- **`report-web`**：
  - 报表预览页（`TableManager/preview`）消费下拉 `Select` 的单选/多选设计默认值。
  - 报表预览页实现查询条件记忆（「记忆」复选框、读取/保存/清空记忆、优先级合并、重置不覆写、隐藏条件记忆保留、「布局 → 恢复默认」清空当前工作表记忆并还原设计默认值）。

## 2. 功能点一～三：附件链接

### 2.1 数据契约（`cellMeta.interaction.link[]`）

- `linkType`: `'attach'`
- `openType`: 复用该字段存储附件子类型：`'field'`（字段附件）| `'bill'`（单据附件）
- `linkName`: 默认 `'附件'`，可修改，沿用同单元格内链接名称不重复校验
- `linkParams`:
  - `openType === 'field'`：固定 1 行，`paramKey: 'asrGuid'`（展示名 `附件 guid`）
  - `openType === 'bill'`：固定 3 行：
    1. `paramKey: 'busCode'`（展示名 `业务类型编码`）
    2. `paramKey: 'asrTable'`（展示名 `单据表名`）
    3. `paramKey: 'asrCode'`（展示名 `单据主键`）
  - 每行参数包含 `paramKey`、`paramKey_EXName`（兼容 `paramName`）、`paramType`（`'fixed_value'` 常量 | `'field'` 字段）、`paramValue`、`paramValue_EXName`、`valueDataSetId`（当 `paramType === 'field'` 时为当前单元格所属数据集 ID）。
- 条件配置 `linkConditions` 沿用现有链接框架能力。

### 2.2 设计端交互与校验

- 链接设置弹窗顶部类型单选顺序：`报表`、`单据`、`菜单`、`附件`、`第三方页面`。
- 选中「附件」时不展示左侧树、不展示「打开方式」表单项。
- 新增或切换为「附件」时：
  - `linkName` 默认填入 `'附件'`（如为空或切换类型触发）；
  - 附件子类型单选顺序：`字段附件`（默认选中）、`单据附件`，必填；
  - 参数表固定行数，不允许增删行，参数列只读；取值方式默认「常量」（`fixed_value`）；切换子类型时重置为目标子类型的固定参数行。
- 取值方式与单元格类型约束：
  - 仅单元格类型 = 字段（`allowField === true`）且已绑定数据集时允许选择「字段」，下拉选项为当前单元格绑定字段所属数据集的全部字段，不自动默认选中字段；
  - 非字段单元格仅允许「常量」；
  - 若已保存的附件链接中存在 `paramType === 'field'`，当单元格改为非字段类型后重新打开配置弹窗时，该行自动收敛为 `paramType: 'fixed_value'` 并清空 `paramValue` / `paramValue_EXName` / `valueDataSetId`。
- 保存校验：
  - 子类型（`openType`）为空时阻断保存并提示；
  - 链接名称为空或重名时阻断保存并提示；
  - 任一参数行 `paramValue` 为空（常量空文本或字段未选）时阻断保存并提示。

### 2.3 运行时行为（`preview/plugins/linkRender`）

- 附件链接不做 `checkLinkJump` 权限校验，也不走 URL 判空校验与 `encodeURI`。
- 参数解析复用 `handleParamValue`（`noEncoded = true`），支持常量及按行解析数据集字段（优先消费服务端返回的 `valueData`，兜底从 `getFieldColumn` 取当前行 `formatData`）。
- 任一必填附件参数解析为空字符串 / `null` / `undefined` 时，轻提示拦截，不弹出空附件窗口。
- 打开方式统一调用 `@newgrand/udp-ui` 的 `openAttachment`（只读查看态 `status: 'view'`，`control: true`，并通过 `customButtonRights: { add: 0, delete: 0 }` 禁止新增和删除）：
  - **字段附件（`openType === 'field'`）**：`openAttachment({ colAttach: 1, asrTable: 'system', asrCode: '', asrSessionGuid: asrGuid, status: 'view', control: true, extraParams: { busTypeCode: '' }, customButtonRights: { add: 0, delete: 0 } })`（通过 `extraParams.busTypeCode = ''` 避免 `NGTableAttachment` 兜底报表页 `busType` 导致 `tableAttachInit` 报 500）
  - **单据附件（`openType === 'bill'`）**：`openAttachment({ busTypeCode: busCode, asrTable, asrCode, status: 'view', control: true, customButtonRights: { add: 0, delete: 0 } })`
- 同单元格混配多种链接时，纳入现有 `visibleLinks` 与 `LinkModal` 列表展示机制。

## 3. 功能点四：下拉值配置「默认」列

### 3.1 设计端（`querySetModal` + `topHeaderTitle`）

- 仅适用于 `控件类型 = Select`（手工维护选项值）。
- 以 `widgetSetting.defaultValue` 作为唯一持久化字段（单选存 `"v"`，多选存 `"v1,v2"`），不新增后端字段。
- 在「选项值」表格右侧新增「默认」勾选列：
  - 单/多选判定：`paramType === 1 ? Number(multiSelectStatus) === 1 : operator === 'in'`；
  - 单选模式勾选互斥（点选新行自动取消旧行，再次点击已勾选行可取消）；多选模式可勾选多项；
  - 选项行 `value` 为空时禁用「默认」勾选框且不写入 `defaultValue`；
  - 修改已勾选行的 `value` 或删除该行时，实时重算并同步 `widgetSetting.defaultValue`；
  - 查询方式从多选切回单选时，若已存在多个默认项，自动仅保留第一个有效默认项并同步 `defaultValue`。
- 设计端预览 `getQueryParamListBeforePreview` 补齐 `Select` 类型的 `defaultValue` 带入。

### 3.2 运行端（`TableManager/preview`）

- 统一 `Select` 多选判定与 `mutiple` 逻辑一致（动态参数 `paramType === 1 && multiSelectStatus === 0` 时即使 `operator === 'in'` 仍按单选处理）。
- 当 `Select` 为多选模式（`mode: 'tags'`）且初始值为逗号分隔字符串时，拆分为非空字符串数组回显；单选模式保持单值字符串。

## 4. 功能点五：查询条件记忆

### 4.1 后端接口契约

- 读取：`GET SUP/QueryPanel/GetQueryPanelData?PageId=Report:{reportId}:{sheetKey}`
  - 响应：`Data.Data[0].rememberStr`（JSON 字符串）
- 保存/清空：`POST SUP/QueryPanel/SetQueryPanelData`（form 表单：`NG.request.post`）
  - 参数：`PageId`（`Report:{reportId}:{sheetKey}`）、`ClientJsonString`（JSON 字符串，清空时传 `"{}"`）
- 仅运行态报表（`reportId` 存在）读写记忆接口；设计端预览不调用。

### 4.2 记忆格式与匹配规则

- 仅值来源为手动输入（非 `system_param`）的条件参与记忆；系统参数不参与。
- `ClientJsonString` JSON 对象的 key 为条件 `id`（若条件无 `id`，兜底用 `${paramKey}^${dataSetId}`）。
- 值为空（`undefined` / `null` / `""` / 空数组）时不写入 `ClientJsonString`；非空值保存完整控件回显结构（普通值、多选数组、日期区间数组、帮助 `{ value, label }` 或数组）。
- 已删除的条件 ID 在加载时自动忽略；新增的条件无记忆值按设计默认值带入；修改条件名称/控件类型因 ID 不变仍按 ID 匹配（带基本的类型/结构兼容防护）。

### 4.3 初始值优先级与多页签共享条件

- 单个条件的初始值优先级：**外部钻取传参（`linkParams`） > 查询条件记忆 > 设计默认值**。
- 跨工作表「共享条件（`shareType`）」：当前会话中用户在源工作表已生效的共享条件值优先于目标工作表的历史记忆值（保持现有 `applySharedValuesToQueryInfo` 顺序）。
- 首次加载某工作表若记忆接口失败，静默降级按设计默认值渲染，报表正常打开。
- 钻取打开时的自动查数不覆盖后端已存记忆。

### 4.4 UI 与按钮交互

- 在查询区「查询」按钮前增加「记忆」复选框（仅运行态且存在手动输入条件时展示）。
- 首次加载某工作表时：若 `GetQueryPanelData` 返回的记忆 JSON 解析后包含至少一个有效键值，则默认勾选「记忆」，否则默认不勾选；每个工作表独立维护勾选态。
- 用户点击「查询」按钮（非移动端消息自动查询、非「重置」触发）：
  - 若「记忆」已勾选：合并当前展示的手动条件非空值与当前被齿轮隐藏的手动条件既有记忆值，调用 `SetQueryPanelData` 保存；保存失败时轻提示“保存失败”，不阻断本次查询；
  - 若「记忆」未勾选：调用 `SetQueryPanelData` 传入 `ClientJsonString: "{}"` 清空当前工作表记忆（失败提示但不阻断查询）。
- 用户点击「重置」按钮：仅清空当前查询表单并重新查数，**不覆盖**后端已存查询条件记忆。
- 用户点击工具栏「布局 → 恢复默认（`restore_layout`）」：在删除当前工作表布局的同时，调用 `SetQueryPanelData` 传入 `"{}"` 清空当前工作表记忆、取消勾选「记忆」、清掉当前工作表查询缓存与隐藏值缓存，恢复为设计默认值后重新查数。
