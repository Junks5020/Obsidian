---
status: frontend-verified-backend-blocked
updated: 2026-12-06
branch: jinxu/ljx-7.0
commit: 91c6d834
source: http://localhost:8472/#/tableDesign/TableManager/list
---

# 新报表支持报表订阅 — 浏览器实时自测验收报告

## 测试概览

- **测试时间**：2026-12-06 19:00–19:16
- **代码分支 / 提交**：`jinxu/ljx-7.0`（`91c6d834`）
- **页面地址**：`http://localhost:8472/#/tableDesign/TableManager/list`（桌面端视口 `1440×900`）
- **后端代理环境**：`http://localhost:8472/proxy/...` → `http://localhost:9888` → `192.168.8.192:30072`
- **测试工具**：`ego-browser` v2.2.1（真实浏览器操作 + 网络/控制台监听 + 全程截图）
- **总体结论**：
  - **前端功能与交互验证全部通过**：报表列表入口可见性控制、订阅列表抽屉、四步配置向导（计算计划频率联动、计算参数元数据适配与去重、结果命名片段拼接与实时预览、推送对象通用帮助选人/选角色及通道批量勾选）、直达步骤跳转、`saveSubscribe` 请求 Payload 序列化、以及未保存关闭二次确认均表现正常。
  - **后端 CRUD 联调受阻（环境未部署接口）**：目标后端 `192.168.8.192:30072` 当前未部署 `/reportcenter/reportSubscribe/*` 接口（`listSubscribe`、`saveSubscribe` 均返回 HTTP `404`），因此保存后的列表回显、编辑回填、运行日志抽屉、停用与删除清理等依赖后端持久化的链路暂无法实测，需待后端发布后复测。

---

## 验收项汇总表

| 步骤 | 验证点 | 结果 | 备注 / 截图 |
| --- | --- | --- | --- |
| 步骤 1 | 报表列表「报表订阅」入口（启用显示、停用隐藏） | ✅ 通过 | [01-report-list-entry.png](./screenshots/01-report-list-entry.png) |
| 步骤 2 | 订阅列表抽屉结构、`+ 新增订阅` 按钮与空态、`listSubscribe` 请求 | ✅ 前端通过 / ⚠️ 接口 404 | `listSubscribe` 返回 404；[02-subscribe-list-drawer.png](./screenshots/02-subscribe-list-drawer.png) |
| 步骤 3a | Step 1 默认态与切换「每天」隐藏指定月份/指定日期行 | ✅ 通过 | [03a-step1-daily-hidden.png](./screenshots/03a-step1-daily-hidden.png) |
| 步骤 3b | Step 1 切换「每周」显示周一～周日芯片 | ✅ 通过 | [03b-step1-weekly.png](./screenshots/03b-step1-weekly.png) |
| 步骤 3c | Step 1 切换回「每月」、填写名称、选月/选日、添加 2 个计算时间点、开关「无结束日期」 | ✅ 通过 | [03c-step1-monthly-filled.png](./screenshots/03c-step1-monthly-filled.png) |
| 步骤 4 | Step 2 查询条件加载、值控件适配、行间去重与必填校验 | ✅ 通过 | `stat`/`cur_orgid` 正常配置，空选项条件拦截清晰；[04-step2-param-mapping.png](./screenshots/04-step2-param-mapping.png) |
| 步骤 5 | Step 3 结果命名片段拼接（报表名称 + 固定文本 + 计算时间年月日）与实时预览/字数统计 | ✅ 通过 | 预览 `数据集类型查询 - 2026-12-06`（`20 / 120`）；[05-step3-result-naming.png](./screenshots/05-step3-result-naming.png) |
| 步骤 6a | Step 4 双层表头与 `+ 添加操作员` 弹出 `UserHelp` 穿梭框 | ✅ 通过 | [06a-step4-operator-help.png](./screenshots/06a-step4-operator-help.png) |
| 步骤 6b | Step 4 `+ 添加角色` 弹出 `RoleHelp` 选择角色 | ✅ 通过 | [06b-step4-role-help.png](./screenshots/06b-step4-role-help.png) |
| 步骤 6c | Step 4 接收方去重、表头复选框批量勾选（邮件）与单行独立控制 | ✅ 通过 | 重复选择 `cess` 保持 3 行；[06c-step4-receivers-configured.png](./screenshots/06c-step4-receivers-configured.png) |
| 步骤 7a | 点击「保存」发送 `saveSubscribe` 请求并校验 Payload 与错误态现场保留 | ⚠️ 阻塞（后端 404） | Payload 结构完整，后端 404；[07-save-result.png](./screenshots/07-save-result.png) |
| 步骤 7b | 向导步骤条直达跳转（Step 4 → Step 1）与未保存关闭二次确认弹窗 | ✅ 通过 | 弹窗提示 `有修改内容未保存，确定要关闭吗?`；[08-unsaved-close-confirm.png](./screenshots/08-unsaved-close-confirm.png) |
| 步骤 7c | 保存后列表回显、编辑回填、运行日志抽屉、停用与删除清理 | ⚠️ 阻塞 | 依赖后端 `saveSubscribe` / `listSubscribe` / `listSubscribeLog` 就绪后验证 |

---

## 逐步骤操作说明与实测截图

### 步骤 1：进入报表管理列表 & 验证「报表订阅」入口

- **操作**：打开 `http://localhost:8472/#/tableDesign/TableManager/list`，翻页至第 2 页（第 11–20 条），同屏可见状态为「启用」与「停用」的报表。
- **实测结果**：
  - 启用态报表（第 17 行 `test111`、第 18 行 `数据集类型查询`、第 19 行 `图表报表`）操作列行内紧跟「复制」显示「报表订阅」按钮，且位于 `...` 更多菜单前。
  - 停用态报表（如第 11–16 行、第 20 行）不显示「报表订阅」入口。

![报表管理列表「报表订阅」入口](./screenshots/01-report-list-entry.png)

---

### 步骤 2：打开订阅列表抽屉

- **操作**：点击第 18 行启用报表 `数据集类型查询`（`reportId: 7980000000000012`）操作列的「报表订阅」。
- **实测结果**：
  - 右侧一级抽屉正常打开，标题为 `报表订阅`，副标题为 `数据集类型查询`，顶部展示 `+ 新增订阅` 按钮，表格列头为 `#`、`方案名称`、`频率`、`状态`、`下次执行`、`操作`。
  - 浏览器发出请求 `POST /proxy/reportcenter/reportSubscribe/listSubscribe`，请求体 `{"reportId":"7980000000000012","pageIndex":1,"pageSize":10}`，后端返回 **HTTP 404**：
    `{"Status":"error","Code":404,"Msg":"No static resource reportcenter/reportSubscribe/listSubscribe for request '/reportcenter/reportSubscribe/listSubscribe'.","Success":false}`。
  - 列表降级展示空态 `暂无订阅方案`。

![订阅列表抽屉](./screenshots/02-subscribe-list-drawer.png)

---

### 步骤 3：新建订阅 — Step 1 计算计划

- **操作**：点击 `+ 新增订阅` 打开二级向导抽屉 `新建报表订阅`（副标题 `配置报表的自动计算与结果推送`）。
- **默认状态核验**：
  - `关联报表` 自动填入 `数据集类型查询`（禁用只读），`周期频率` 默认 `每月`，`状态` 开关默认开启（`启用`），`计算时间` 默认为空，`计划开始日期` 默认为当天 `2026/12/06`，`无结束日期` 开关默认开启，`日志保留天数` 默认 `90`。
- **频率切换测试**：
  1. 切换 `周期频率` 为 **每天**：`指定月份` 与 `指定日期` 两行整体隐藏，仅保留 `计算时间`。

![Step 1 周期频率切换为每天](./screenshots/03a-step1-daily-hidden.png)

  2. 切换 `周期频率` 为 **每周**：`指定月份` 保持隐藏，`指定日期` 区域渲染 `周一` 至 `周日` 7 个多选芯片。

![Step 1 周期频率切换为每周](./screenshots/03b-step1-weekly.png)

  3. 切换回 **每月**：填写 `方案名称` = `自测订阅方案-自动化验证`，选中月份 `1月`、`6月`，选中日期 `1日`、`最后一天`；点击两次 `+ 添加` 自动生成 `08:00` 与 `09:00` 两个计算时间点；关闭 `无结束日期` 开关后出现可编辑日期选择器（placeholder `请选择结束日期`），重新开启后恢复灰色禁用占位框。

![Step 1 每月配置完成](./screenshots/03c-step1-monthly-filled.png)

---

### 步骤 4：Step 2 计算参数

- **操作**：点击「下一步」进入 `2 计算参数`。
- **实测结果**：
  - 成功读取 `数据集类型查询` 的查询条件元数据（工作表 `报表1`，条件列表：`stat`、`cur_orgid`、`bill_name`）。
  - 添加第 1 行选中 `stat`：参数值列自动适配为下拉选择器并加载枚举选项 `new(new)`、`con(con)`，选择 `new(new)`。
  - 添加第 2 行时，`查询条件` 下拉已自动过滤 `stat`（仅余 `cur_orgid`、`bill_name`），选中 `cur_orgid` 后自动加载组织选项（共 5 项），选择 `3970000000000004(3970000000000004)`。
  - 额外测试第 3 行选中 `bill_name`（下拉去重后仅余 `bill_name`）：该条件对应数据集返回空选项（`暂无数据`），直接点击「下一步」触发前置校验提示 `第 3 行「bill_name」请设置参数值，或删除该行`；删除第 3 行后顺利通过校验。

![Step 2 参数映射配置](./screenshots/04-step2-param-mapping.png)

---

### 步骤 5：Step 3 结果命名

- **操作**：进入 `3 结果命名`，默认存在片段 1（`报表名称`：`数据集类型查询`，初始预览 `数据集类型查询`，字数 `7 / 120`）。点击 `+ 添加命名片段` 两次，将片段 2 设为 `固定文本`（内容 ` - `），将片段 3 设为 `计算时间`（格式选项包含 `年月日`、`年月`、`年`、`月日`，选中 `年月日`）。
- **实测结果**：
  - 底部实时预览框显示 `数据集类型查询 - 2026-12-06`，字符计数器同步更新为 `20 / 120`。

![Step 3 结果命名预览](./screenshots/05-step3-result-naming.png)

---

### 步骤 6：Step 4 推送对象

- **操作**：点击「下一步」进入 `4 推送对象`，验证双层表头（`类型 | 接收方 | 推送方式（待办事宜 / 消息自由呼 / 邮件 / 短信）| 删除`）。
  1. 点击 `+ 添加操作员`，弹出通用帮助 `操作员帮助` 穿梭框，选中 `cess` 与 `ff` 穿梭至右侧并确认添加。

![Step 4 操作员帮助弹窗](./screenshots/06a-step4-operator-help.png)

  2. 点击 `+ 添加角色`，弹出 `角色帮助` 弹窗，展开 `集团共享 → 业务`，选中 `项目采购负责人[xmcg]` 穿梭至右侧并确认添加。

![Step 4 角色帮助弹窗](./screenshots/06b-step4-role-help.png)

  3. 列表添加操作员后默认勾选 `待办事宜`；点击表头 `邮件` 复选框成功将 3 行的 `邮件` 全部勾选；随后手动取消第 1 行 `cess` 的 `待办事宜` 并勾选第 2 行 `ff` 的 `消息自由呼`，表头复选框准确同步为半选态（indeterminate）。
  4. 再次打开 `操作员帮助` 重复选择 `cess` 并确认，列表仍保持 3 行，接收方去重逻辑生效。

![Step 4 推送对象配置完成](./screenshots/06c-step4-receivers-configured.png)

---

### 步骤 7：保存提交、直接跳步与未保存关闭确认

- **保存请求实测**：
  - 点击「保 存」，前端发起 `POST /proxy/reportcenter/reportSubscribe/saveSubscribe`，Payload 字段完整且与四步配置完全一致：
    - `billName`: `"自测订阅方案-自动化验证"`
    - `enableStatus`: `1`, `frequencyType`: `0`
    - `triggerVal`: `"{\"month\":[1,6],\"daysOfMonth\":[1,-1],\"timeOfDay\":[\"08:00\",\"09:00\"]}"`
    - `triggerText`: `"1月、6月 1日、最后一天 08:00、09:00"`
    - `startDate`: `"2026-12-06 00:00:00"`, `endDate`: `null`, `endDateStatus`: `1`, `logRetentionDays`: `90`
    - `reportId`: `"7980000000000012"`
    - `paramList`: 2 条（`stat="new"`, `cur_orgid="3970000000000004"`）
    - `nameRuleList`: 3 条（`segmentType: 1/2/0`, `sortOrder: 1/2/3`）
    - `receiverList`: 3 条（2 名操作员 + 1 个角色，各通道 `0/1` 标志与页面勾选一致）
  - 后端返回 **HTTP 404**：`No static resource reportcenter/reportSubscribe/saveSubscribe for request '/reportcenter/reportSubscribe/saveSubscribe'.`。向导抽屉保持打开且未丢失表单状态。

![Step 4 保存接口 404 错误反馈](./screenshots/07-save-result.png)

- **步骤条直达跳转 & 未保存关闭确认**：
  - 点击步骤条 `1 计算计划` 成功直达返回 Step 1，且之前填写的 `方案名称` 等数据完整保留。
  - 点击向导右上角关闭按钮 `×`，弹出二次确认框 `提示：有修改内容未保存，确定要关闭吗?`；点击 `确定` 后向导抽屉关闭并返回一级抽屉。

![未保存关闭二次确认弹窗](./screenshots/08-unsaved-close-confirm.png)

- **未完成项（受后端 404 阻塞）**：
  - 保存成功后刷新订阅列表与 `下次执行` 计算展示；
  - 点击行内「编辑」验证 Steps 1–4 数据回填；
  - 点击行内「日志」验证运行日志抽屉；
  - 点击「停用」验证状态切换与「删除」按钮出现，以及删除前 `listSubscribeLog` 预检与清理。

---

## 发现的问题与联调观察

1. **【环境阻塞】后端订阅接口尚未部署（404）**
   - 代理指向的 `192.168.8.192:30072` 环境缺少 `/reportcenter/reportSubscribe/listSubscribe` 与 `/reportcenter/reportSubscribe/saveSubscribe` 等控制器映射，需后端部署后补测完整 CRUD 与日志链路。
2. **【前端细节 — 已优化】接口报错时存在双重错误提示 & Antd 静态方法警告**
   - 原现象：保存失败（404）时全局拦截器弹 `notification` 且组件内重复弹 `message.error`，同时静态 `message` 产生 1 条 antd 主题上下文 warning。
   - 已修复：新增 `isHttpNotifiedError()` 识别已由 `@newgrand/udp-core` 全局通知的 HTTP/网络异常，组件 `catch` 不再重复弹窗；并将订阅模块全部 `message` 切换为 `@newgrand/udp-ui` 导出的上下文实例。
3. **【UI 细节 — 已优化】Step 4 推送方式表头换行 & 向导底部栏贴底**
   - 原现象：`待办事宜`、`消息自由呼` 在固定 `106px` 列宽下折为两行；向导抽屉内 `<Spin>` 嵌套容器未撑满高度导致底部按钮悬在中部。
   - 已修复：移除固定窄列宽并为 `.receiverTable th` 添加 `white-space: nowrap`；为向导抽屉 `Spin` 容器补齐 `height: 100%; display: flex; flex-direction: column` 使底部操作栏固定贴底。
4. **【交互观察】Step 2 空选项下拉条件**
   - 当报表中某查询条件元数据映射为下拉选择器但关联数据集返回空选项（如本例 `bill_name` 显示 `暂无数据`）时，若用户添加了该行则无法选值，点击下一步会被校验拦住；用户可通过右侧删除按钮移除该行（未配置的查询条件执行时按空值处理），提示文案清晰准确。
