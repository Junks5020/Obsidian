---
tags:
  - ng-design
  - udp-ui
  - fileservice
  - 附件
  - 权限
  - 缺陷排查
status: diagnosed-not-fixed
date: 2026-12-01
updated: 2026-12-01
---

# ng-design 非工作流表单附件不受 disabled 控制排查

相关：[[00-版本总览]] · [[ng-design-附件术语表]] · [[ng-design-ADR-0001-附件权限分类块透传]] · [[ng-design-Agent工作流配置]]

## 1. 结论与当前状态

本次排查确认了两项相关问题（均为纯源码排查与诊断归档，未修改业务代码、未提交、未部署）：

1. **核心设计/实现缺陷（待修复）**：在**非工作流场景（URL 无 `wfpiid`）**下，PC 端表单附件（`FormAttachment` / 列附件 `colAttach=1`）**完全不受表单/字段传入的 `disabled` 控制**。前端对 `colAttach=1` 跳过了**本地交互锁**，同时初始化请求 `tableAttachInit` 又只在有 `wfpiid` 时才传 `disable`，造成“前端不锁、后端也不传”的两头落空。
2. **本次现场现象根因（后端旧包所致）**：在 `oType="view"`、`colAttach=1`、未传 `disable`、`billButtonRights.disableBtn` 全禁用的入参下，现场接口返回了 `{add:1, imp:1, edit:0, delete:0, view:1, download:1, visible:1, ownerModify:1}`。逐字段核对确认，现场部署的 `fileservice` 后端早于提交 `9fbcdcd`（2026-11-15，`fix:列附件字段未配置disable时不覆盖按钮权限`）；`6.5.2R_20260703` 最新 HEAD 已修复 `oType != "add"` 分支，但 `oType == "add"` 分支仍残留同类遗漏。

## 2. 核查基线

| 仓库 | Remote | 分支 | HEAD |
| --- | --- | --- | --- |
| `ng-design` | `git@gitlab.newgrand.com:newgrand.techcenter/map/ng-design.git` | `ljx-7.0` | `c0412720dfbf525432a01c7b7268ba3571331030` |
| `fileservice` | `git@gitlab.newgrand.com:newgrand.techcenter/fileservice.git` | `6.5.2R_20260703` | `f383f298be9e09b79caf470ecb9e16e2ed9bb688` |

## 3. 核心问题：非工作流表单附件不受 `disabled` 控制

### 3.1 源码链路（两头落空）

1. **初始化请求在无 `wfpiid` 时省略 `disable` 参数**
   - `packages/@newgrand/udp-ui/src/businessComponent/attachment/api/baseApi.tsx:128,149`：
     ```ts
     const procInstId = udp.getQueryValue('wfpiid');
     // ...
     ...(!procInstId || disabled === undefined ? {} : { disable: disabled }),
     ```
   - 非工作流页面 URL 不含 `wfpiid`，因此 `tableAttachInit` 不携带 `disable`，后端收到 `request.getDisable() == null`，完全感知不到字段级禁用态。

2. **前端本地交互锁显式排除了 `colAttach === 1`**
   - `packages/@newgrand/udp-ui/src/businessComponent/attachment/api/baseApi.tsx:114`：
     ```ts
     const lockByDisabled = downloadOnly || (Number(colAttach) !== 1 && !!disabled);
     ```
   - `packages/@newgrand/udp-ui/src/businessComponent/attachment/NGTableAttachment.tsx:141`：
     ```ts
     const viewLocked = downloadOnly || (colAttach !== 1 && !!disabled);
     ```
   - `packages/@newgrand/udp-ui/src/businessComponent/attachment/formAttachment/index.tsx:106-107` 虽计算了 `const disabled = propDisabled ?? status === 'view';`，但只透传给 `getTableAttachmentApi` 与 `AttachmentToolbar`（再透传给 `openAttachment`）；`AttachmentToolbar`（`formAttachment/components/AttachmentToolbar/index.tsx:65-138`）、`AttachList`、`AttachTags`、`UploadImage`（`formAttachment/UploadImage.tsx:183`）的所有变更入口均只判断后端分类权限块，未对 `disabled` 加锁。

3. **受影响场景**
   - 单据处于 `edit` / `add` 状态，但表单中某个附件字段单独配置或通过规则联动置为 `disabled={true}`：前端不锁且不传 `disable`，后端按单据 `oType` 返回可编辑，**字段禁用完全失效**。
   - 单据处于 `view` 状态，且单据已审批/送审中、系统选项放开了审核后/送审后附件操作：若字段显式传入 `disabled={true}`，同样无法阻止变更操作。
   - 仅当非工作流单据处于 `view` 状态且后端按 `oType="view"` / `billButtonRights` 返回全 0 时，界面才“碰巧”呈只读，并非由表单 `disabled` 驱动。

### 3.2 与已有 ADR 契约的冲突

按 [[ng-design-附件术语表]] 与 [[ng-design-ADR-0001-附件权限分类块透传]] 的既定约定：

- **本地交互锁**：`disabled=true` 应对当前附件组件实例施加本地只读约束，**只收紧**新增、导入、删除、编辑、分类编辑、归档、拖拽和保存等变更操作；不改写分类权限块原值，也不影响由后端权限控制的查看、预览和下载。
- `status` 仅是初始化请求与弹窗生命周期参数，**`status='view'` 不应自动等同于本地交互锁**。

当前 `FormAttachment` 实现同时偏离了上述两条：

- `formAttachment/index.tsx:107` 仍用 `propDisabled ?? status === 'view'` 混合了字段显式禁用与单据查看态；
- `baseApi.tsx:114` 与 `NGTableAttachment.tsx:141` 为配合工作流字段属性覆盖，一刀切排除了所有 `colAttach === 1` 的本地交互锁，误伤了非工作流表单附件。

### 3.3 为何不能直接去掉 `!procInstId` 透传 `disable`

后端 `ButtonRightsServiceImpl.java:76-83,420-438` 中 `setButtonRightsByColAttachSettings(Boolean disable)` 是**整块覆盖**而非**叠加收紧**语义：

| 传参 | 后端覆盖后的 `unifyButtonRights` | 在非工作流场景的副作用 |
| --- | --- | --- |
| `disable: false` | `{add:1, imp:1, edit:0, delete:0, view:1, download:1, visible:1, ownerModify:1}` | `edit` 态下 `formAttachment/index.tsx:107` 默认算出 `disabled=false`，若传给后端会直接冲掉 `billButtonRights` 按钮禁用和 `DOWNLOAD_ATTACHMENT=2` 禁止下载选项，并把 `edit`/`delete` 写死为 `0`。 |
| `disable: true` | `{add:0, imp:0, edit:0, delete:0, view:1, download:1, visible:1, ownerModify:0}` | 强行把 `view=1, download=1` 放开，会冲掉 `billButtonRights.disableBtn` 对 `attachView`/`attachDownload` 的禁用、冲掉禁止下载选项；若同时由 `status='view'` 推导而来，还会冲掉“审批后允许附件操作”选项。 |

### 3.4 可选修复方向（待决策）

- **方案 A（纯前端收口，与 ADR-0001 对齐）**：
  - **有 `wfpiid`（工作流态）**：维持现状，把 `disable` 传给后端覆盖（允许流程节点字段配置覆盖单据只读态），前端不额外叠加本地交互锁。
  - **无 `wfpiid`（非工作流态）**：继续不向后端传 `disable`（避免触发整块覆盖）；当调用方**显式传入 `propDisabled === true`** 时（拆分显式 `propDisabled` 与 `status === 'view'`），对 `colAttach === 1` 启用**本地交互锁**，仅收紧变更操作（`add / imp / edit / delete / ownerModify / save`），`view / download` 继续完全遵从后端分类权限块。
  - 需同步核对 `FormAttachment`（`AttachmentToolbar`、`AttachList`、`AttachTags`、`UploadImage`）、`NGTableAttachment`（`viewLocked`）和 `baseApi.tsx`（`lockByDisabled`）三条消费链，保证 UI 与 handler 一致。
- **方案 B（前后端协同）**：
  - 后端将“流程节点列附件字段覆盖”与“普通表单字段只读收紧”拆分：非流程场景收到字段禁用标识时，仅做交集收紧（只把 `add/imp/edit/delete/ownerModify` 置 `0`，不动 `view/download`），且未禁用（`false`）时不做任何反向覆盖。

## 4. 关联排查记录：`tableAttachInit` 返回可修改权限的现场定位

### 4.1 现场入参与返回

入参关键字段：
- `busTypeCode: "aone"`，`busPhid: "3080000000000034"`，`asrTable: "system"`，`asrCode: ""`
- `colAttach: 1`，`isWorkFlow: false`，`oType: "view"`，`formAsrOption: null`，未传 `disable`
- `billButtonRights.disableBtn: ["attachView", "attachEdit", "attachAdd", "attachDownload", "attachDelete"]`

现场返回的 `attachTypeRights`：
- `approved: 0`，`controlByType: false`
- `unifyButtonRights` / `billAttachButtonRights` / `approvedAttachButtonRights` 均为：
  `{ add: 1, delete: 0, download: 1, edit: 0, imp: 1, ownerModify: 1, view: 1, visible: 1 }`

### 4.2 根因确认

1. 该返回与 `ButtonRightsServiceImpl.java:420-438` 中 `setButtonRightsByColAttachSettings(null)` 的 8 个字段**完全一致**；整个后端在 `oType="view"` 时只有该方法会同时产出 `add=1, imp=1, edit=0, delete=0, view=1, download=1, ownerModify=1`。
2. `fileservice` 在 `ce2f886`（2026-09-20）~ `9fbcdcd`（2026-11-15）之间的版本，在 `ButtonRightsServiceImpl.java:76-78` 对 `isColAttach` 无条件执行 `setButtonRightsByColAttachSettings(request.getDisable())`，覆盖了前面按 `oType="view"` 与 `billButtonRights` 计算出的全禁用结果。
3. 提交 `9fbcdcd`（`fix:列附件字段未配置disable时不覆盖按钮权限`）已在非 `add` 分支补上 `if (request.getDisable() != null)`；将现场 `fileservice` 升级至包含 `9fbcdcd` 的构建即可解决该现象。
4. **附带发现的后端同类遗漏**：`ButtonRightsServiceImpl.java:55-62` 的 `"add".equals(request.getOType())` 分支内，`if (isColAttach)` 仍未判断 `if (request.getDisable() != null)`，后续在 `oType="add"` + `colAttach=1` + 未传 `disable` 场景下仍会覆盖 `billButtonRights`。

## 5. 下一步待确认

1. 确认非工作流表单附件的 `disabled` 锁定规则：仅按显式 `propDisabled === true` 收紧（推荐，兼容审批后允许上传选项且符合 ADR-0001），还是只要 `disabled === true` 即收紧。
2. 确认采用方案 A（纯前端补齐非工作流本地交互锁）还是方案 B（前后端协同调整协议），确认后再立项修改代码与补充自动化测试。
3. 提醒后端同步核对 `fileservice` 线上部署包是否已含 `9fbcdcd`，以及是否补齐 `oType="add"` 分支的 `request.getDisable() != null` 判空。
