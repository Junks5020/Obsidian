---
id: FEATURE-20261210-001
type: feature
status: stashed-pending-qa
source_branch:
  - nova:hotfix/6.5.2
  - ng-design:ljx-6.5.2-mobile-attachment-i18n
created: 2026-12-10
updated: 2026-12-10
target_versions:
  - 6.5.2
repositories:
  - nova
  - ng-design
tags:
  - version-change
  - feature
  - nova
  - ng-design
  - udp-mobile-ui
  - attachment
  - image-preview
---

# FEATURE-20261210-001：附件图片预览多图左右滑动（原生 App 改走 `showImage`）

相关：[[00-版本总览]]、[[ng-design-Agent工作流配置]]。

## 当前状态与 Stash 登记

双仓改动已完成本地实现、单元测试、组件构建及 `nova` 双端 `dist` 打包；iOS 实机验证已通过，目前将源码改动暂存到各自仓库的 Git Stash，等待全端测试通过后恢复并正式提交、发包。

| 仓库 | 工作区路径 | 分支 | 基线 HEAD | Stash 引用 / SHA | Stash 说明 |
| --- | --- | --- | --- | --- | --- |
| `nova` | `/Users/jinxu/workspace/nova` | `hotfix/6.5.2` | `7355df6b7` | `stash@{0}` / `ea36812f6bb00100648b11fb3741bf3bb72094a6` | `feat(attachment): 原生App图片预览改用showImage支持多图左右滑动` |
| `ng-design` | `/Users/jinxu/orca/workspaces/ng-design/6.5.2` | `ljx-6.5.2-mobile-attachment-i18n` | `2760b2891` | `stash@{0}` / `ff8341671f14114b0f191f14f11a8085e6b7ebaa` | `feat(udp-mobile-ui): AttachmentPreview支持多图左右滑动与原生showImage` |

> 说明：
> - 两个 stash 均使用 `git stash push -u`（包含新增的未跟踪单测文件），两仓库工作区现已 clean。
> - `nova` 中 `mobile-web/dist`、`react/dist` 以及已同步到 `node_modules/@newgrand/udp-mobile-ui` 的本地构建产物均被 `.gitignore` 忽略，stash 不会清除，可直接用于继续联调和测试。

## 需求与改造内容

原实现中，原生 App（`android` / `harmony` / `ios`）查看图片附件走单文件接口 `PlatformAPI('openFile')`，无法多图左右滑动；表单组件库 `@newgrand/udp-mobile-ui` 的 `AttachmentPreview` 也只接收单个 `previewFile`。本次按「方案一」改造：

### 1. `nova`（3 个文件，+553 / -62）
- `mobile-web/src/pages/appFlow/detail/component/attachmentList/index.tsx`
- `react/src/pages/appFlow/detail/component/attachmentList/index.tsx`
- `mobile-web/test/attachment-list-image-preview.test.cjs`（新增单测）

主要改动：
- 审批详情附件列表在 `platform` 为 `android` / `harmony` / `ios` 且点击图片附件时，批量拉取当前列表全部图片 URL 后调用 `PlatformAPI('showImage', { imageUrls, currentPage })`；非图片附件继续走 `PlatformAPI('openFile')`。
- 微信 / 飞书 / H5 等平台继续走 `antd-mobile` 的 `ImageViewer.Multi.show({ defaultIndex, images })`。
- 分类树展示时按页面实际渲染顺序（`bizTypeTree`）提取 `imageList`；优先按 `asrFid` / `attachPhid` 匹配点击索引，避免同名文件错位；单图拉取失败时过滤无效项重算索引，点击项自身拉取失败时在原生端回退 `runGetPreviewInfo(data)` 单图调起 `showImage`。

### 2. `ng-design` / `@newgrand/udp-mobile-ui`（8 个文件，+545 / -43）
- `packages/@newgrand/udp-mobile-ui/src/component/Attachment/types.ts`
- `packages/@newgrand/udp-mobile-ui/src/component/Attachment/util.ts`
- `packages/@newgrand/udp-mobile-ui/src/component/Attachment/attachment-preview.tsx`
- `packages/@newgrand/udp-mobile-ui/src/component/Attachment/attachment.tsx`
- `packages/@newgrand/udp-mobile-ui/src/component/Attachment/AttachmentView/index.ts`
- `packages/@newgrand/udp-mobile-ui/src/component/Attachment/custom-preview.tsx`
- `packages/@newgrand/udp-mobile-ui/src/component/FlowHistory/component/attachListPopUp/index.tsx`
- `tests/udp-mobile-ui/component/Attachment/attachment-preview.test.cjs`（新增单测）

主要改动：
- `AttachmentPreviewProps` 新增可选 `previewFiles?: AttachmentData[]`（向后兼容，不传退化为单图）。
- `AttachmentPreview` 在 `android` / `harmony` / `ios` 下对图片改走 `showImageByNative()`，优先调用 `core.external.PlatformAPI('showImage', ...)` 并兼容仅注册 `appPlatformAPI` 的 `nova/react` 宿主，未注册时回退 `openFileByNative()`；非图片保持 `openFileByNative()`。
- 微信 / 钉钉 / 飞书 / H5 下图片多图使用 `AMImageViewer.Multi`（带 `swipeTo(currentPage, true)` 重定位），单图保持 `AMImageViewer`。
- 统一大小写不敏感后缀识别（支持 `.JPG` / `.PNG` 及 `CustomPreview` 通过 `FilePath` 识别后缀）；`getAttachUrl` 避免重复拼接 `token=`。
- `Attachment`（按当前分类 Tab 可见列表）、`AttachmentView`、`CustomPreview`、`FlowHistory/attachListPopUp` 4 处入口均透传 `previewFiles`。

## 已完成验证与待测关注点

- 自动化验证：
  - `node --test /Users/jinxu/orca/workspaces/ng-design/6.5.2/tests/udp-mobile-ui/component/Attachment/attachment-preview.test.cjs` → **21/21 通过**
  - `node --test /Users/jinxu/workspace/nova/mobile-web/test/attachment-list-image-preview.test.cjs` → **22/22 通过**
  - TypeScript 检查（`nova/mobile-web`、`nova/react`、`ng-design` TS5）无报错
  - `@newgrand/udp-mobile-ui` `father build`（567 files）、`nova/mobile-web` 与 `nova/react` `max build` 均成功
- 实机测试进展：
  - **iOS**：已验证通过。
  - **Android**：待实机重点验证含中文文件名图片（确认原生 `ShowImagePlugin.kt` 的 `URLEncoder.encode` 不会造成二次编码 404）。
  - **H5 / 企微 / 钉钉**：
    - `util.ts` 的 `getAttachUrl` 目前对 `data:` / `blob:` 本地图片地址也会拼接 `?token=`，若提交前需覆盖本地未上传预览图，建议补上 `if (/^(data:|blob:)/i.test(filepath)) return filepath;`。
    - 表单附件 H5 连续关闭再点另一张图片时，`useEffect` 内 `swipeTo` 可能存在 1 帧轻微闪烁，必要时可改 `useLayoutEffect`。
    - 微信 / 钉钉表单附件图片现由 WebView `<img>` 直接加载，需确认目标环境无防盗链/鉴权拦截。

## 测试通过后的恢复与提交流程

按 **先发组件库，再更新 `nova` 依赖并提交** 的顺序操作：

### 1. 恢复并提交 `ng-design`
```bash
cd /Users/jinxu/orca/workspaces/ng-design/6.5.2
# 使用固定 SHA 避免后续 stash 位移
git stash apply ff8341671f14114b0f191f14f11a8085e6b7ebaa
# （可选）按需补上 data:/blob: 跳过 token 拼接与 useLayoutEffect
node --test tests/udp-mobile-ui/component/Attachment/attachment-preview.test.cjs
npm --prefix packages/@newgrand/udp-mobile-ui run build
git status
# 确认无误后提交、发布 @newgrand/udp-mobile-ui 新版本，再按需 git stash drop
```

### 2. 恢复并提交 `nova`
```bash
cd /Users/jinxu/workspace/nova
# 使用固定 SHA 避免后续 stash 位移
git stash apply ea36812f6bb00100648b11fb3741bf3bb72094a6
# 升级 mobile-web/package.json 与 react/package.json 中的 @newgrand/udp-mobile-ui 版本号
node --test mobile-web/test/attachment-list-image-preview.test.cjs
git status
# 确认无误后提交，再按需 git stash drop
```
