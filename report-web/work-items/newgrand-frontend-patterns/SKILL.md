---
name: newgrand-frontend
description: 开发或评审 ng-design 移动端附件、Web 端附件，以及 report-web 的管理页、报表设计、预览、打印和附件链接时使用。按现有组件入口、表单值、权限、页面模型和接口契约生成与项目一致的代码。
---

# 按 Newgrand 前端项目的写法实现需求

1. **确定代码落点。** 在目标仓库确认当前分支、包版本和调用入口。在 `ng-design` 改库时读根目录及对应子包的 `AGENTS.md`。在 `report-web` 消费组件时核对本项目已安装的 `@newgrand/udp-ui` 导出与声明。两个仓库可以处在不同版本线。
2. **选一个同类实现作样本。** 读下面对应章节，打开章节中的源文件，沿公开入口找到一个实际调用方。用该调用方确定文件布局、导入、参数大小写、值的读写格式、语言入口和成功判据。涉及两端的需求同时核对生产值和消费值的代码。

   | 用户要做的事 | 从这里开始 |
   | --- | --- |
   | 改移动表单附件、卡片、分类、离线上传或宿主预览 | [移动端附件](./CODING-STANDARDS.md#mobile) |
   | 改 Web 表格/表单附件、命令式弹窗、按钮权限或传输 | [Web 端附件](./CODING-STANDARDS.md#web) |
   | 开发管理列表、详情、报表设计、预览或打印 | [report-web 页面与报表](./CODING-STANDARDS.md#report) |
   | 从报表单元格按字段或单据打开附件 | [报表附件链接](./CODING-STANDARDS.md#link)，以及 [Web 端附件](./CODING-STANDARDS.md#web) 的公开入口 |

3. **从真实入口接通一条数据流。** 改动落在样本已有的层次。附件从 props、注册名或命令式函数一路接到实际处理器和回调。报表从路由或属性面板一路接到 model、service、持久化或运行时展示。使用[共通写法](./CODING-STANDARDS.md#common)核对命名、类型和样式。一个展示开关只改它负责的展示路径。
4. **按调用方可观察的结果验收。** 选[验证表](./CODING-STANDARDS.md#verify)中和需求相交的行，用表中的输入走实际入口，核对回传值、界面或发出的请求。交付时列出改动入口、已验证的情形和仍需宿主或后端验证的情形。

调用示例：`使用 newgrand-frontend，在移动端单据附件隐藏上传人，保留原有分类和预览。` 先沿 `Attachment → AttachmentList / AttachmentTypeList → Card` 查已有开关。业务页面能通过 `fileInfoVisible` 完成时，交付的是调用方的 props 修改。
