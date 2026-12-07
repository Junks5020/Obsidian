---
status: accepted
date: 2026-12-06
---

# 前端编排订阅调度同步与运行日志两层兼容

Wiki 要求「开启状态保存即自动启用」且「运行日志按接收人逐条展示」，但当前后端 `saveSubscribe` 文档明确仅落库不同步调度任务、`listSubscribeLog` 分页返回执行主表且 `detailList` 为空。为避免页面出现「界面显示已启用但调度平台未注册/未更新」以及「日志接口缺明细导致空白」两类静默故障，决定：（1）前端在 `saveSubscribe` 成功后按前后状态差联动调用 `enableSubscribe`/`disableSubscribe`（编辑已启用方案时先停再启刷新调度）；（2）运行日志视图在存在 `detailList` 时按接收人平铺，否则降级展示执行记录主表行。待后端接口补齐后，只需在 service 与日志适配层单点收口即可，无需改向导与抽屉组件。
