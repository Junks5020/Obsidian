---
status: implemented-pending-backend-integration
updated: 2026-12-06
branch: jinxu/ljx-7.0
source: http://ngwiki.newgrand.com/mediawiki/index.php/%E6%96%B0%E6%8A%A5%E8%A1%A8%E6%94%AF%E6%8C%81%E6%8A%A5%E8%A1%A8%E8%AE%A2%E9%98%85
---

# 新报表支持报表订阅 — 前端规格

## 范围

- **本次实现（`report-web`，分支 `jinxu/ljx-7.0`）**：
  - 功能点一：报表管理列表操作列「报表订阅」入口、订阅列表抽屉、运行日志抽屉。
  - 功能点二：四步订阅配置向导抽屉（计算计划、计算参数、结果命名、推送对象）。
- **不在本次范围**：
  - 功能点三（PC 端「共享平台 → 我的报表 → 收阅报表」与 APP 端收阅报表），由「我的报表」模块单独承接。
  - 不新增 `route.ts` 路由页签，全部以右侧抽屉承载。

## 入口与权限

- 位置：`src/pages/TableManager/list/components/columnOptions.tsx` 操作列行内，紧跟「复制」后、`...` 下拉前（同步放宽操作列宽）。
- 可见性：`row.status === 1`（已启用）时显示，停用态隐藏。
- 系统内置报表（`sysFlg !== 0`）：普通环境下允许对已启用的系统内置报表点击「报表订阅」（订阅方案不修改内置报表模板本身）。

## 抽屉交互层级

- **一级抽屉**：订阅列表抽屉（点击报表行「报表订阅」打开），展示当前报表的所有订阅方案。
- **二级叠层抽屉**：
  - 点击「+ 新增订阅」或行内「编辑」打开四步向导抽屉；存在未保存改动时关闭弹窗二次确认；保存成功后自动关闭向导并刷新订阅列表。
  - 点击行内「日志」打开运行日志抽屉。

## 功能点一：订阅列表与运行日志

### 订阅列表

- 接口：`POST JSON /reportcenter/reportSubscribe/listSubscribe`（按当前 `reportId` 分页查询）。
- 展示列：`#`、`方案名称`、`频率`（每月/每周/每天）、`状态`（启用/停用标签）、`下次执行`、`操作`。
- **下次执行**：启用态由前端根据 `frequencyType + triggerVal + startDate + endDate` 计算最近一次未来执行时间（`YYYY-MM-DD HH:mm`）；停用或已过结束日期显示 `—`。
- 操作列规则：
  - **编辑**：加载 `GET /reportcenter/reportSubscribe/findSubscribeDetail?phId=...` 回显四步向导。
  - **启用 / 停用**：调用 `POST /reportcenter/reportSubscribe/enableSubscribe` / `disableSubscribe`（form/query `phId`）并刷新列表。
  - **日志**：启用态与停用态均显示，打开运行日志抽屉。
  - **删除**：仅停用态显示；点击后先调 `listSubscribeLog({ subscribeId, pageIndex: 1, pageSize: 1 })`，若 `totalItems > 0` 则拦截提示「该订阅方案已有运行日志，不允许删除」；否则二次确认后调用 `POST /reportcenter/reportSubscribe/deleteSubscribe`。

### 运行日志抽屉

- 副标题展示：`方案名称` + `频率 · 时间点 · 状态`。
- 展示列：`执行时间`（精确到分钟）、`状态`（圆点标识：成功/部分成功/失败/跳过）、`方案名称`、`接收人`、`执行详情`，支持分页。
- 两层兼容（见 [[adr-0001-subscribe-sync-and-log-compat]]）：
  - 若 `SubscribeLogVO.detailList` 非空，则按 `SubscribeLogDetailVO` 平铺为每个接收人一行；
  - 若 `detailList` 为空，则降级渲染执行记录主表行（`接收人` 显示 `—`，`执行详情` 显示 `execDetail` 或状态说明）。

## 功能点二：四步订阅配置向导

- 步骤条：`1 计算计划` → `2 计算参数` → `3 结果命名` → `4 推送对象`。
- 编辑态（存在已保存数据）允许点击任意步骤跳转；新建态允许点回已走过步骤，前进需通过当前步校验。

### Step 1：计算计划

- 基础信息：`方案名称`（必填，最大 50 字符）、`关联报表`（只读）、`周期频率`（每月 `0` / 每周 `1` / 每天 `2`）、`状态`（Switch，新建默认启用 `1`）。UI 不展示 `billNo` 输入框（新建不传交后端生成，编辑原样透传）。
- 执行时间：
  - `每月`：`指定月份`（1-12 月多选，至少 1 项）+ `指定日期`（1-31 日 + `最后一天` 多选，至少 1 项）。「最后一天」编码集中定义为常量 `LAST_DAY_OF_MONTH = -1`。
  - `每周`：`指定日期` 切换为周一至周日多选（`daysOfWeek` 编码 `0-周日` 至 `6-周六`，至少 1 项）。
  - `每天`：隐藏 `指定日期` 整行（含 label）。
  - `计算时间`：默认空，inline chip 排列，`+ 添加` 新增 `HH:mm` 时间点，禁止重复，至少 1 个。
- 生命周期（三字段同一行）：
  - `计划开始日期`：必填；新建或编辑时修改过该字段才校验不允许小于今天，编辑未改动则放行。提交补 `00:00:00`。
  - `计划结束日期` + `无结束日期` 独立开关：开启时日期框灰底留空（`endDateStatus = 1, endDate = null`）；关闭时显示日期选择器并校验 `>= 开始日期`（`endDateStatus = 0`，提交补 `23:59:59`）。
  - `日志保留天数`：数字输入 `1-365`，默认 `90`，标签旁带 `ⓘ` hover 提示「超过保留天数的运行日志自动清理」。
- 保存时前端拼装可读 `triggerText` 并提交。

### Step 2：计算参数

- 数据源：`GET /reportcenter/reportDesign/findReportDesignDetail?reportId=...` 解析 `schema`（工作表列表）与 `querySetting`（各工作表查询条件）。
- 交互：初始为空，允许 0 行；点「+ 添加参数映射」增行；新增行须选完工作表、查询条件并填好参数值（自动系统参数除外）才能下一步。
- 聚合与去重：
  - 同 Sheet 下 `paramName` 相同的多数据集绑定在 UI 聚合为单选项，保存时按原始绑定展开为多条 `SubscribeParamDTO`（各自带 `dataSetId`、`paramKey`），编辑回显再按 `(sheetKey, paramName)` 聚合。
  - `shareType === true` 的共享条件跨所有 Sheet 仅能选一次；非共享条件在同一 Sheet 内排除已选条件。
- 控件渲染链路：
  1. `paramValueSource === 'system_param'`：
     - `current_date` / `current_month` / `current_year` → 绿色只读文字「系统参数：当前日期/当前月份/当前年度」，提交 `paramValueSource='system_param'`、`paramValue=<系统参数名>`。
     - `current_creator_id` / `current_creator_code` → 降级为 `UserHelp`（标注取操作员 ID / 编码）。
     - `current_org_id` / `current_org_code` → 降级为 `OrgHelp`（标注取组织 ID / 编码）。
     - `current_project_id` → 降级为 `ProjectInfoHelp`（标注取项目 ID）。
     - 降级后的选择器提交 `paramValueSource='user_input'`，值为所选 ID 或编码。
  2. `paramValueSource === 'user_input'`：
     - `Input` → 文本输入（空，不带默认值）。
     - `Number` → 数值输入；`operator === 'bw'` 时渲染双数值区间，提交 `"min,max"`。
     - `Select` → 下拉选择（来源 `options`）；多选（字段 `in` 或 `@参数` `multiSelectStatus === 1`）逗号拼接。
     - `richHelp` → `SingleHelp` / `MultipleHelp`（`helpId = helpIdentifier`）。
     - `busHelp` → 复用预览页组件帮助映射（含项目类型/合同转通用帮助、`UserHelp`/`DeptHelp`/`OrgHelp`/`ProjectInfoHelp` 等单/多选映射）。
     - `DateSet` → 调 `listDataSetData` 拉选项渲染下拉/多选。
     - `DatePicker` → 动态日期下拉：
       - `operator === 'bw'`：`week_to_today`、`last_7_days`、`month_to_today`、`last_30_days`、`last_3_months`、`quarter_to_today`、`last_quarter`、`year_to_today`。
       - `operator !== 'bw'`：`current_time`、`first_day_of_month`、`first_day_of_year`。
- 失效行回显：已保存参数对应的 Sheet 或条件在最新设计中不存在时，标记「Sheet已不存在」或「条件已不存在」、禁用编辑并支持点 `×` 删除；保存时自动过滤失效行。

### Step 3：结果命名

- 拖拽排序列表，每行含：拖拽手柄、序号、`类型`（计算时间 `0` / 报表名称 `1` / 固定文本 `2`）、`内容/格式`、删除 `×`。
- 类型规则：
  - `计算时间`：下拉选格式（`yyyy-MM-dd` 年月日、`yyyy-MM` 年月、`yyyy` 年、`MM-dd` 月日）。
  - `报表名称`：只读展示当前报表名称。
  - `固定文本`：输入框，最多 20 字符。
- 校验与预览：至少 1 个片段；按顺序**直接拼接**（不自动加 `_`）实时预览示例文件名；总长度（计算时间按对应格式长度估算）不超过 120 字符。

### Step 4：推送对象

- 通过 `UserHelp`（`helpId='fg3_user'`, `multiple: true`, `buttonMode`）与 `RoleHelp`（`helpId='fg_actor'`, `multiple: true`, `buttonMode`）弹出标准穿梭框选择操作员/角色。
- 确定后按 `(receiverType, receiverId)` 自动去重，每人/每角色独立一行（`receiverType`: `'0'` 操作员 / `'1'` 角色；`receiverId` 传主键 `PhId` / `id`）。
- 推送配置表采用两层表头：第一层「推送方式」跨 4 列，第二层为 `待办事宜 / 消息自由呼 / 邮件 / 短信` 四个复选框，支持全选/半选同步批量控制所有行；行内只渲染复选框。
- 校验：至少 1 个接收方，且每行至少勾选 1 种推送方式。
- 编辑回显：若 `SubscribeReceiverVO` 不含 `receiverName`，前端通过 `GetAllNames`（`fg3_user` / `fg_actor`）批量反查名称，失败时回退展示 `receiverId`。

### 保存与调度同步（见 [[adr-0001-subscribe-sync-and-log-compat]]）

- `saveSubscribe` 落库成功后，前端按目标 `enableStatus` 与变更前状态自动编排 `enableSubscribe` / `disableSubscribe` 同步调度任务。

## 后端联调待确认清单

| # | 联调项 | 前端当前约定 | 需与后端核对 |
|---|---|---|---|
| 1 | `daysOfMonth`「最后一天」 | 常量 `LAST_DAY_OF_MONTH = -1` | 后端实际识别值（`-1` / `0` / `32` / `"L"`） |
| 2 | `saveSubscribe` 与调度刷新 | 保存后由前端补调 `enableSubscribe`/`disableSubscribe`（编辑启用态先停再启） | 后端是否确认 `enableSubscribe` 幂等或已改为保存自动同步 |
| 3 | `deleteSubscribe` 有日志校验 | 前端删前查 `listSubscribeLog(pageSize=1)` 拦截 | 后端是否补服务端校验并保留日志 |
| 4 | `listSubscribeLog` 推送明细 | 优先平铺 `detailList`，为空降级主表行 | 后端是否直接返回 `detailList` 或新增明细查询接口 |
| 5 | `SubscribeParamDTO` 系统参数降级 | 降级选择器提交 `paramValueSource='user_input'`；多选/区间逗号拼接 | 后端执行引擎解析 `paramValueSource` 与逗号分隔值的格式 |
| 6 | `SubscribeNameRuleDTO` 日期格式与拼接 | `segmentValue` 传 `yyyy-MM-dd` / `yyyy-MM` / `yyyy` / `MM-dd`，按序直接拼接 | 后端实际日期格式串及是否隐式加 `_` |
| 7 | `SubscribeReceiverDTO.receiverId` | 传操作员 `PhId` / 角色 `id`，回显用 `GetAllNames` 反查 | 后端推送与日志匹配是否按主键 `PhId`/`id`（或需切 `UserNo`/编码） |
