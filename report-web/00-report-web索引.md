---
updated: 2026-12-26
---

# report-web 索引

- [[report-web-Agent工作流配置]]：工程过程文档归档约定与工作项落点说明。

## 领域

- [[report-web-术语表]]：报表订阅、参数映射、共享条件、动态日期、接收方、执行记录、推送明细、命名片段、订阅结果、报表结果、系统内置与复制引入、大数据分片加载、报表设计与条件属性（单元格选区、混合值、批量修改、当前值、字段左值）。
- [[report-web-术语表-打印]]：有模板打印、无模板打印、打印设置、个人打印设置、默认打印设置和列宽行高格式。

## 工作项

- [[xzd/版本管理/work-items/report-table-builtin-print-and-direct-preview/spec|udp-report-table 内置打印引擎与设计器预览直打（双仓收口，本地已实现待验收）]]：已将 `report-web` 的 `src/components/report/print/` 引擎收口至 `@newgrand/udp-report-table`（`report-web` 保留 `songtiFallback.ts` + `songti.json` 兼容注入，不动 `printSetting/` 弹窗），297 项架构测试与 `UMI_ENV=local LOCAL_REPORT_TABLE=1 npm run build` 通过；详见 [[xzd/版本管理/report-table-ADR-0013-组件库内置打印引擎与预览直打模式|ADR-0013]]。

- [[report-web/work-items/R-261124-000024-attach-link-query-memory/spec|R-261124-000024 报表链接支持附件类型、下拉默认值与查询条件记忆]]：单元格附件链接（字段附件/单据附件）、下拉值配置「默认」列与预览页查询条件记忆。

- [[report-web/work-items/R-261111-000002-condition-left-value/adr-0001-condition-left-value-compatibility|R-261111-000002 条件属性字段左值兼容 ADR]]：沿用 `type: "current_value"` 与 `type: "1"` + `fieldId` 契约并保持历史数据兼容。

- [[report-web/work-items/report-subscribe/spec|新报表支持报表订阅]]：报表列表入口、订阅列表抽屉、四步订阅配置向导（计算计划/计算参数/结果命名/推送对象）与运行日志抽屉（含 [[report-web/work-items/report-subscribe/adr-0001-subscribe-sync-and-log-compat|ADR]]、[[report-web/work-items/report-subscribe/self-test-report|浏览器自测验收报告]]）。

- [[report-web/work-items/R-261120-000006-slice-loading/spec|R-261120-000006 报表前端加载优化]]：预览页大数据分片加载、`ReportTable` 增量写入、后台串行续拉、切页分片断点与部分加载态门禁（含 [[report-web/work-items/R-261120-000006-slice-loading/adr-0001-incremental-slice-loading|ADR]]）。

- [[report-web/work-items/R-260721-000027-sample-report-import/spec|R-260721-000027 报表支持引入样表]]：系统内置分类/报表/数据集锁定、分类过滤、数据集复制与报表同步复制数据集。

- [[report-web/work-items/my-reports/spec|我的报表]]：PC 五类报表目录、Mock 清单/结果交互与本地持久化范围。

- [[report-web/work-items/report-result-save-view/spec|R-261120-000005 报表结果保存与查看]]：报表查看页入口、本人结果清单与工作流操作。

- [[report-web/work-items/R-260702-000015-print-settings/spec|R-260702-000015 打印设置支持自定义设置]]：仅打印预览页；保存/恢复、userConfigFlag 标识及竞态修复已完成，本地测试与构建通过，待真实后端联调。

- [[report-web/work-items/newgrand-frontend-patterns/spec|Newgrand 前端附件与报表编码规范]]：移动附件、Web 附件和 report-web 的页面样例、接口契约及验收入口；配套 [[report-web/work-items/newgrand-frontend-patterns/SKILL|newgrand-frontend skill]]。

## 需求来源

- [R-260721-000027 报表支持引入样表](http://ngwiki.newgrand.com/mediawiki/index.php/%E6%8A%A5%E8%A1%A8%E6%94%AF%E6%8C%81%E5%BC%95%E5%85%A5%E6%A0%B7%E8%A1%A8)

- [R-260702-000015 打印设置支持自定义设置](http://ngwiki.newgrand.com/mediawiki/index.php?title=用户的打印时进行打印设置，保存后，打印设置可以按照用户设置记忆&oldid=217850)

- [新报表支持报表订阅](http://ngwiki.newgrand.com/mediawiki/index.php/%E6%96%B0%E6%8A%A5%E8%A1%A8%E6%94%AF%E6%8C%81%E6%8A%A5%E8%A1%A8%E8%AE%A2%E9%98%85)
