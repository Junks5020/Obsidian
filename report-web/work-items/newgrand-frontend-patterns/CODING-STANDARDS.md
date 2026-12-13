---
tags:
  - report-web
  - ng-design
  - frontend
  - coding-standard
  - spec
status: active
date: 2026-12-11
updated: 2026-12-11
---

# Newgrand 前端编码规范

适用于 `ng-design` 移动端附件、Web 端附件和 `report-web`。样本取自 `ng-design` 的 `master`（`83c7cf5af`，源码包 7.0）和 `report-web` 的 `6.5.2-dev`（`b94539af`，本地安装 `@newgrand/udp-ui` 为 `6.520.291`）。下文路径从各仓库根目录算起。在其他分支使用时，以目标分支的公开声明、调用方和回归用例校准示例。

<a id="common"></a>
## 共通写法

| 写代码时的决定 | 项目中的做法 |
| --- | --- |
| 文件放在哪里 | React 视图用 `.tsx`，纯计算、协议转换、类型、service 用 `.ts`，样式放同目录 `.less`。组件及 props 类型用 PascalCase，事件处理沿用 `handle…` / `on…`，请求函数按动作和业务对象命名，如 `getTableList`。已有文件名和接口字段保留原拼写。 |
| 库里怎样公开能力 | 改子包 `src/`，沿组件目录 `index`、模块 `index`、包 `src/index` 查导出，历史名查 `src/export.ts`。公共 props、回调、ref API 有类型。新增开关省略时应得到已有页面的行为。业务代码从对应 `@newgrand` 包根导入。 |
| 状态由谁维护 | 表单持有绑定值，附件容器持有会话和列表，卡片只接收展示数据与操作回调。报表页面持有业务状态，弹窗、当前选区等交互状态归使用它的组件。父层按子组件真实的 `onChange` 签名接收数据。 |
| 接口在哪里适配 | 先看同一接口的 service 和调用点，保留请求方法、字段大小写、成功值类型、失败语义。移动附件 `success === 'true'`、Web 附件 `[success, result]`、报表 `Code` / `Data` 各有实际调用路径。对字符串 `'false'` 做真值判断会误报成功。 |
| 样式和格式 | 服从目标仓库 `.editorconfig` / `.prettierrc`。TS/TSX 用两空格、单引号、分号、无尾逗号，行宽 120。已有附件类名属于样式入口，如 `.ngAttachment-card`、`.ng-table-attachment`。新库样式按子包规范限定作用域。`report-web` 页面常用 `import style from './index.less'` 和 `className={style.container}`，配合 `NGLayout`、`borderStyle`、主题 CSS 变量，并继承仓库 ESLint 配置。 |
| 文案何时翻译 | 翻译用户看到的标题、提示、按钮和占位符，保留协议键、xtype、分类编码、字段名和后端配置匹配值。使用所在模块的语言函数。对有参数的文案同时检查字典命中和中文回退。 |

<a id="mobile"></a>
## 移动端附件

**样本目录** `ng-design/packages/@newgrand/udp-mobile-ui/src/component/Attachment/`。公开入口看 `index.tsx`，受控值看 `types.ts`、`attachment.tsx` 和 `util.ts`。业务接入可从 `docs/mobile/code/attachment/`、`attachmentView/`、`OfflineAttach/` 下的 `index.tsx` 开始。当前包实际导出 `NGAttachment`、`AttachmentView` 和 `OfflineAttach`。

| 入口 | 输入 | 交付给调用方的结果 |
| --- | --- | --- |
| `NGAttachment` 单据附件 | `colAttach="0"`，传 `asrtable`。表单可传 `{ value: 单据主键或已有绑定值, label: 文件列表 }` | `onChange({ value, label })`，`value` 为会话 GUID，`label` 为 `AttachmentData[]`。主键与会话分别传给初始化。 |
| `NGAttachment` 列附件 | `colAttach="1"`，默认表名 `system`，传已有字段值时使用上述对象结构 | `value` 为 `guid@@数量`。同一会话增删时只更新数量，父表单回写同一绑定不应重新初始化。 |
| `AttachmentView` | `asrFids: string[]`，可传水印与业务点参数 | 只读卡片和预览，空数组对应空列表。 |
| `OfflineAttach` | `value` 为原生文件数组，文件含 `name`、`url`、`fileSize`（字节）、`createDate` | 用户上传或移除时回传新数组。外部赋值仅用于回显。联网回补另走 `Attachment` 的 `offline: true` 文件分支。 |

受控字段示例。表单可以直接把字段的 `value` 和 `onChange` 传给这个组件。隐藏上传人时仍显示其他已配置的信息。

```tsx
import { NGAttachment } from '@newgrand/udp-mobile-ui';
import type { AttachmentProps } from '@newgrand/udp-mobile-ui';

type BillFilesProps = Pick<AttachmentProps, 'asrtable' | 'value' | 'onChange'>;

export function BillFiles({ asrtable, value, onChange }: BillFilesProps) {
  return (
    <NGAttachment
      asrtable={asrtable}
      colAttach="0"
      value={value}
      onChange={onChange}
      fileInfoVisible={{ uploader: false }}
    />
  );
}
```

- **改卡片。** `attachment.tsx` 根据初始化结果选 `AttachmentList` 或 `AttachmentTypeList`，两者把 `fileInfoVisible` 传到 `Card.tsx`。每个可见性开关单独给默认值。上传前修改时间还要同时满足后端 `cfgAttach` 的 `show === 1` 和时间有值。大小展示复用 `display.ts` 的 `formatAttachmentFileSize`。纯图片网格有自己的展示分支。
- **改初始化。** 运行时还读取旧字符串、`guid;asrCode`、`guid,asrCode`。新 TS 调用按 `AttachmentProps['value']` 传参。复用 `getGuidInValue`、`getRealCode` 和已有绑定判断。切单时清掉上一单文件、分类和预览，异步返回用当前请求序号核对。保留 `AsrFid/asrFid`、`FilePath/filePath` 等真实响应的兼容读取。
- **改上传或删除。** 先查宿主注册的 `AttachmentUpload`，再按现有平台选择 `upload/` 或 `attachment-upload.tsx`。原生路径沿 `upload/util.ts`、`upload/validateAttachOptions.ts` 校验可用元数据，区分阻断和需要确认的大小提醒。沿现有调用点保留分类、水印、`transferInitParams` / `transferUploadParams`。移动接口在 `api/service.ts` 组装请求并转换对应产品版本的响应。删除成功才通知容器移除。
- **改预览或提示。** `attachment-preview.tsx` 接受宿主同步策略 `shouldUseNativeAttachmentPreview`。返回 `true` 时交给已注册的 `openFileByNative`，其余情形继续走现有平台和文件类型分流。交互优先用已有移动端 `Toast`、`Popup`、`Modal`。附件业务文案走 `lang.ts` 的 `t` 与 `useAttachmentLanguage`，与 Web 端复用 `Attachment` 业务点及 `{{name}}` 一类具名占位符。

<a id="web"></a>
## Web 端附件

**样本目录** `ng-design/packages/@newgrand/udp-ui/src/businessComponent/attachment/`。接入示例见 `docs/business/Attachment.md`。嵌入表格用 `NGTableAttachment`，表单字段用 `FormAttachment`，标签展示看 `NGLabelAttachment`，由按钮唤起用 `openAttachment`。公开类型集中在 `interface.ts`。

```ts
import { openAttachment } from '@newgrand/udp-ui';

export function openBillFiles(asrTable: string, asrCode: string, busTypeCode: string) {
  return openAttachment({ asrTable, asrCode, busTypeCode, status: 'view', control: true });
}
```

- **入口与 API。** `index.tsx` 共享 `getAttach()` 的导入 Promise，加载语言包后用 `compHoc`、`React.lazy`、`Suspense` 暴露组件。沿用 `platform: 'pc'` 的 xtype 注册，保留 `Attachment`、`Image` 和 `openNGAttachment` 等已有名字。弹窗装配在 `api/open.tsx`，操作在 `api/baseApi.tsx`，网络请求在 `service.ts`。改实例操作时沿 `useExtendRef` → `getApi()` / `getResult()` 验证嵌入与弹窗调用方。
- **会话与表单。** `asrTable`、`asrCode` 标识业务记录，`asrSessionGuid` 标识本次附件操作。Web 列附件使用数字 `colAttach: 1` 和表 `system`。`FormAttachment` 从字符串读 GUID 和数量，普通字段变更可发出 `guid@@数量@@时间戳`。让表单接收原值。另一个属性 `attachmentTemplateGuid` 使用 `GUID@@数量`，模板进入独立的 `viewOptions.downloadOnly` 会话。
- **初始化与权限。** 现代入口按 `initState.ts` 处理 `pending`、`ready`、`failed`。切会话先清旧权限和旧列表，空列表可初始化成功。`permission.ts` 的 `normalizeAttachmentPermission` 按分类和 `typeId` 选后端权限块，行操作用 `resolveRecordPermission`。`0` 置灰、`1` 可用、`2` 隐藏；缺块时受控操作默认拒绝。按钮、行点击、公开 handler 和确认保存共用当前权限上下文。`control` 管临时附件何时提交，授权来自权限块。
- **传输与关闭。** 文件上传复用 `components/Upload.tsx` 和 `createUploadTask`。一次任务对应一个文件，每批最多准备 10 个分片、最多 4 个并行上传；按批计算分片哈希、查重、登记或发送。取消后清理，清理失败可重试。刷新列表用 `mergeUploadRows` 保留进行中的本地行。普通弹窗 await 结果后区分 `closeStatus: 'ok' | 'cancel'` 与 `asrModify`。模板下载关闭时应直接结束，不提交、撤销业务附件或触发业务变更通知。
- **文案。** `i18n.ts` 维护 `attachment.*` 的默认文案，组件复用 `language.ts` 的 `getAttachmentMessage`，例如 `t('attachment.common.attachmentCount', { count })`（本地将该函数导入为 `t`）。

<a id="report"></a>
## report-web 页面与报表

**选样本时先看页面类型。** 常规管理页面沿 `route.ts` → `src/pages/<模块>/<页面>/index.tsx` → `store.ts` 或 `store/index.ts` → `service.ts` 追踪。`src/app.tsx` 的 `patchClientRoutes` 装配路由。业务页面从 `@newgrand/udp-ui` 显式导入 `NG` 和组件，调用当前安装版本支持的接口。

| 任务 | 仓库中的样本 | 按样本落代码 |
| --- | --- | --- |
| 管理列表、行操作 | `src/pages/TableManager/list/`、`src/pages/DataSourceManager/list/` | `index.tsx` 组合 `NGLayout`、`HeaderSearch`、`MainTableView`。`store.ts` 持有 `namespace`、`listTableCfg`、`toolbarCfg` 等实际配置和 reducers，列/行操作在 `components/columnOptions.tsx`，请求在 `service.ts`。列表 `id` 同刷新键、`getCmpApi` 对齐。 |
| 数据源、数据集详情 | `src/pages/DataSourceManager/detail/`、`src/pages/DataSetManager/detailNormal/` | `PageLayout` 组织 `FormSteps`、`FormMain`、`FormFooterBar`，通过表单 ref 提交或校验。表单/步骤配置跟随 `store/`，复用 `xtype`、组件 ID、`nameField`、`valueField` 等元数据。 |
| 报表设计、打印设计 | `src/pages/TableManager/design/index1.tsx`、`src/pages/PrintManager/design/index.tsx` | 报表设计的 `index.tsx` 实际转出 `index1`。两页复用 `src/components/report/design/` 和 `rightCellProperties/`，页面负责数据集、标题与请求。读取旧 schema 可用 `design/utils/schema.ts` 的解析与默认 sheet 工具。打印入口把 `printSchema` 映射为设计器读取的 `schema`。 |
| 报表查询、预览、打印输出 | `src/pages/TableManager/preview/`、`src/components/report/preview/`、`src/components/report/print/`、`src/pages/PrintManager/preview/service.ts` | 页面组装请求；按 `sheetKey` 保留各 sheet 查询值与原始配置。表格用 `PreviewTable`、`tableSheets` 以及现有 Handsontable 插件。布局保存用 `buildSaveLayout`，区分设计态和运行时隐藏。改动影响导出时沿实际打印/PDF 路径验收。 |
| 简易报表 | `src/pages/SimpleTableManager/design/index.tsx`、`src/pages/SimpleTableManager/PageLayout.tsx` | 页面接入自己的 model，复用分类树、图表配置表单、`PreviewChart`。按该页面的数据结构扩展图表。 |

**页面骨架。** 以下为报表管理列表的接线示例，可放在该模块的 `list/index.tsx`。`MainTableView` 从页面 model 取 `listTableCfg`，调用方在同目录 `store.ts` 提供它。其他业务点使用各自的 `busType` 和权限名。

```tsx
import { MainTableView } from '@/components/report/listTableView';
import { BaseComponent, definePage, NGLayout } from '@newgrand/udp-ui';
import style from './index.less';
import model from './store';

const { Flex } = NGLayout;

function PageLayout() {
  return (
    <NGLayout className={style.dataSetList}>
      <Flex direction="column">
        <MainTableView className={style.tableGrid} />
      </Flex>
    </NGLayout>
  );
}

export default definePage({
  model,
  busType: 'QC_Report_ReportManagement',
  initLoad: { buttonRights: 'TableManager', language: true, script: false, ui: false, floatMenu: false, reportTabs: false },
  component: class extends BaseComponent {
    render() {
      return <PageLayout />;
    }
  }
});
```

- **接列表请求。** `MainTableView` 把分页、`fullCategoryIdPath` 和 `[searchKey]: keywords` 传给 `listTableCfg.request`。例如 `TableManager/list/service.ts` 的 `getTableList` 用 `NG.request.body` 发送 `pageIndex/pageSize/fullCategoryIdPath/keyword`。在列表 model 将 `Data.totalItems`、`Data.results` 映射为 `{ total, record }`。启停等操作沿现有 `NG.request.post` 和 `{ Success, Msg }` 处理，成功后 `table.refreshData()`。
- **接状态与权限。** `definePage` 将 model 绑定到当前页面，组件通过 `page.getDvaState()` 或 `NG.getPageInstance()` 取当前实例。更新使用已有 `umiDispatch` action 或 `NG.updateState`，reducers 保留同级配置。`NGToolBar` 的 `rightName` 对应页面 `buttonRights`。报表管理用 `QC_Report_ReportManagement`，打印用 `PrintSetV2`，数据集用 `QC_Report_DatasetManagement`。
- **接语言与弹窗。** 页面打开 `initLoad.language`，按钮/字段配置沿用 `langKey` 和中文回退，普通标签用 `NG.getLang(key) || '中文'`。具名插值复用 `src/components/report/language.ts` 的 `getReportText(keys, fallback, values)`。报表弹层复用 `dialog.ts` 的 `showReportModal`、`reportConfirm`，在打开时取得当前业务点的按钮文案。
- **改单元格或预览。** 先找到保存 schema 的位置和预览读取的位置。纯转换写入相邻 `utils/` 并测试空数据、旧格式和多个 sheet。DOM、虚拟化、选区操作放相应 renderer/plugin；表实例注册、切换和释放沿 `preview/table/index.tsx`。如需缓存动态样式，沿 `tableSheets/styleSheetRegistry.ts` 按拥有者释放。查询参数可对照 `pages/TableManager/preview/utils/reportDataRequest.ts` 的查询与切 sheet 两条路径。

<a id="link"></a>
## 报表附件链接

设计端在 `src/components/report/rightCellProperties/xtypes/CellLinkSettings/index.tsx`，运行端在 `src/components/report/preview/plugins/linkRender/utils.ts`。两端复用 `src/components/report/linkAttachCore.ts` 的定义、归一化、校验和 payload 构造，分别检查保存时的配置与点击时当前行的实际值。

| `openType` | 设计器的参数键 | `openAttachment` 所需值 |
| --- | --- | --- |
| `field` | `asrGuid` | `colAttach: 1`、`asrTable: 'system'`、`asrCode: ''`、`asrSessionGuid: asrGuid`、`extraParams: { busTypeCode: '' }`。显式空业务点防止带入报表页的业务点。 |
| `bill` | `busCode`、`asrTable`、`asrCode` | `busTypeCode: busCode`，表名及单据主键原样传入。 |

两类均带 `status: 'view'`、`control: true`、`customButtonRights: { add: 0, delete: 0 }`。字段取值依赖当前单元格允许字段且已绑定数据集；失去绑定时归一化为 `fixed_value` 并清空原字段。预览点击时交给 `buildAttachOpenPayload`，`ok` 为 `true` 才把 `payload` 交给附件组件，失败展示返回的 `message`。附件参数按原值传递；URL 编码及菜单跳转校验属于其他链接类型。

<a id="verify"></a>
## 验证

选与需求相关的行。在已装好各项目依赖的仓库根目录运行对应命令。

| 改动 | 输入与可观察结果 | 验证入口 |
| --- | --- | --- |
| 移动附件展示、会话 | 同一表单增删并回写，GUID 稳定、末项删除后数量为 0；切到另一单后旧请求不能填回。`fileInfoVisible={{ uploader: false }}` 在普通/分类卡片均隐藏上传人，其他信息按配置展示。 | `ng-design` 执行 `npm start` 打开 `docs/mobile/NGAttachment.md` 对应 demo。只读和离线走 `NGAttachmentView.md`、`NGOfflineAttachment.md` 对应 demo；宿主接管预览在目标宿主复验。库编译用 `npm run build`。 |
| Web 附件 | 分别检查初始化失败、成功但无文件、有文件且选中无权限行；表单模板可下载，关闭后业务会话无修改。 | `ng-design` 执行 `node --test packages/@newgrand/udp-ui/src/businessComponent/attachment/template.behavior.test.cjs` 验模板；普通单据及权限在 `docs/business/Attachment.md` 对应 demo 配后端核对。 |
| 报表页面、设计与预览 | 核对分页 `{ total, record }`、成功刷新与失败提示。设计保存并重开，切两张 sheet 分别查询，核对参数、展示及受影响的打印输出。 | `report-web` 按变动执行 `node --test tests/report-result-list.test.cjs`、`node --test tests/print-schema-empty-array.test.cjs`、`npx --no-install tsx tests/report-data-request.test.ts` 或 `npx --no-install tsx tests/preview-resource-lifecycle.test.ts`。页面集成用 `npm start`，应用构建用 `npm run build`。 |
| 报表打开附件 | `field` 按 GUID 打开，`bill` 保留业务点/表/主键；空参数只提示，切回无数据集的单元格清空字段选项。 | `report-web` 执行 `node --test tests/attach-link.test.cjs`，核对设计配置和运行时打开参数。 |
