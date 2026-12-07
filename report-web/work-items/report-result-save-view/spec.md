# R-261120-000005 报表结果保存与查看

范围：report-web `jinxu/ljx-7.0`。不改组件库、保存弹窗或审批人入口；不合并 6.5.2、不提交或发布。

来源：[需求 Wiki](http://ngwiki.newgrand.com/mediawiki/index.php?oldid=227295)、会话内的四个 reportRuntime 接口。见 [[report-web/report-web-术语表]]。

- 「保存与查看」保留「保存当前」；「查看结果」打开系统页签「报表结果」，优先选中来源报表，否则取后端排序首项。
- 左侧显示本人有结果的报表与数量，按名称本地过滤；后端按本人最近保存时间倒序。右侧按创建时间倒序读取，拉取全部元信息（每批最多 1000），本地搜索主题/说明、本地每页 20 条；不传 userId、keyword，不为列表加载明细。
- 只读查看：按结果 phId 加载多 sheet 快照，元信息 + 报表，支持最大化/关闭，不保存布局、不加打印导出。保存信息 creatorName/createDate 缺失显示 —，不借用审核字段。
- wfFlag 为零表示未送审，可送审/删除；非零已送审，可看工作流；状态未知禁用变更。复用 RwReportResult；成功后重读服务端，不乐观改状态；删除须含主题的不可恢复确认。
- 使用 QC_Report_ReportManagement 多语言键；登记表不等同后端已注册。服务端须校验本人/状态，联调确认字段、枚举和排序。

## 执行
- [[01-入口与清单]]
- [[02-操作与验证]]

## 本地验收
- report-web `jinxu/ljx-7.0` 已实现；无提交、推送、部署或跨版本同步。
- Node 18.20.8：`node --test tests/report-result-list.test.cjs` 9/9，覆盖入口、来源定位、跨服务端分页搜索、取消与错误、四个接口、只读多 sheet 配置、送审/删除门控与成功刷新。
- `npm run build` 成功；`npm run test:architecture` 共 229 项，通过 228 项，`DataSetManager/detailApi: save includes product object; detail preserves it` 的测试替身缺 `@/constants/apiConfig`，使用未修改 HEAD 单独执行也失败。
- 新增模块与共用搜索组件 ESLint、定向 TypeScript 语义检查通过；完整 `tsc --noEmit --skipLibCheck` 被现有 TS 4.9.5 与 `@types/d3-dispatch` 声明语法不兼容阻塞。
- 未做真实登录态/浏览器联调。待核验服务端本人隔离、createDate/creatorName、两列表默认倒序、wfFlag 各状态、审批流路由、后端多语言注册，以及多 sheet 快照与平台页签实际表现。
