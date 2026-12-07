---
status: accepted
date: 2026-11-30
---

# 跨包增量写入与后台串行分片续拉

R-261120-000006 要求大报表预览支持分片加载。决定在 `@newgrand/udp-report-table` 的 `ReportTable` 上暴露增量写入分片单元格与部分加载态感知能力，由 `report-web` 在首片渲染关闭全屏遮罩后后台串行逐片续拉，并在部分加载态下门禁打印、导出 PDF、保存当前、表内筛选与树形折叠，而非通过反复替换 `sheets` 触发整表重载或采用纯视口按需懒加载。

## Considered Options

- **仅改 `report-web` 并反复更新 `sheets`**：`PreviewTableSheets` 只要检测到 `sheets` 引用变化就会整表重跑 `handleLoadGlobalSettings` + `hot.loadData`，20+ 分片反复重载会清空滚动条、选区与运行时布局，且总开销 $O(K^2)$ 反而更卡。
- **仅改 `report-web` 直接操纵 Handsontable 实例**：违背 `report-web` 与组件库的封装边界，且无法复用到内部未导出的 `syncPreviewStyleRules` 动态样式表与筛选/树形状态协调。
- **纯视口滚动按需懒加载**：用户停留首屏时服务端 `cacheKey` 容易过期，且打印、导出 PDF、保存当前、表内筛选与树形拓扑均依赖完整单元格集，复杂度与一致性风险显著更高。
- **前端高并发拉取分片**：不再受服务端响应 `pageIndex` 游标驱动，易增加单 `cacheKey` 瞬时压力与乱序写入复杂度。

## Consequences

- `report-web` 与 `@newgrand/udp-report-table` 需保持跨包契约同步（本地联调走 `LOCAL_REPORT_TABLE=1`，正式发布需同步升级 `@newgrand/udp-report-table` 版本）。
- 分片续拉过程中表格底层数据与 `sheets[sheetKey].cells` 同步累计但保持 `sheets` 引用稳定，避免触发 `PreviewTableSheets` 的整表重载；切走再切回未完成工作表时通过 `分片断点` 继续续拉或自动回退重拉。
- 依赖全量单元格的客户端能力（打印、导出 PDF、保存当前、表内筛选、树形拓扑）在部分加载态下被明确拦截，待全部数据分片完成后一次性完成树拓扑初始化并解锁。
