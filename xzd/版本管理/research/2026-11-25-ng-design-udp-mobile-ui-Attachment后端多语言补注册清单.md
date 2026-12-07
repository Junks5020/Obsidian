---
tags:
  - ng-design
  - udp-mobile-ui
  - attachment
  - i18n
  - 后端注册
status: 待后端核对
date: 2026-11-25
busType: Attachment
locales:
  - zh-CN
  - en-US
format: simple-v1
---

# 移动端附件后端多语言补注册清单

相关：[[00-版本总览]] · [[ng-design-ADR-0003-Attachment中文消息具名占位符协议|具名占位符协议]] · [[research/2026-08-21-ng-design-Attachment后端多语言注册清单|历史移动端清单]]

## 登记范围

- **业务类型**：`Attachment`。移动端与 Web 共用 `GET SUP/GetLanguageInfoByBusType?busType=Attachment`。按当前代码登记，不使用历史草案中的 `UDP_MOBILE_ATTACHMENT` 或 `UDP_UI_ATTACHMENT`。
- **核对结果**：当前移动端有 51 个 `attachment.*` 词条，19 个与现有 Web 词典同名复用，另 **32 个是本次新增、待后端核对的词条**。这是源码差集，未拿到目标环境的语言配置或接口响应，不能据此断言 32 个均未注册；历史清单出现过的同名 key 也不代表当前 `Attachment` 已注册。
- **不重复登记**：已有 Web 词条，以及 `attachment`、`btnCancel`、`uploading`、`previewFile`、`searchPlaceholder`、`noMore`、`noData`、`filter`、`sum` 等沿用通用查找链的 key，不在本表重复添加。
- **来源**：移动端 `packages/@newgrand/udp-mobile-ui/src/component/Attachment/lang.ts` 的 `defaultMessages`，对照 Web `packages/@newgrand/udp-ui/src/businessComponent/attachment/i18n.ts`。

## 待核对词条（32 条）

简体中文与当前源码一致；英文为 `en-US` 建议译文。模板中的 `{{name}}` 必须原样保留变量名称和双花括号，可调整位置；`—` 表示没有占位符。以下所有 key 均归到 `Attachment`，不要另建业务类型。

| Key | 简体中文（`zh-CN`） | English（`en-US`） | 占位符 |
| --- | --- | --- | --- |
| `attachment.error.infoLoadFailed` | 附件信息获取失败 | Could not load attachment information. | — |
| `attachment.error.notFound` | 附件不存在 | Attachment not found. | — |
| `attachment.message.deleteFailed` | 删除失败 | Could not delete the attachment. | — |
| `attachment.offline.defaultDataName` | 离线数据{{index}} | Offline record {{index}} | `index` |
| `attachment.offline.importData` | 引用离线数据 | Use offline data | — |
| `attachment.offline.noMatchingOptions` | 无匹配选项 | No matching options | — |
| `attachment.offline.upload` | 上传附件(离线) | Upload attachment (offline) | — |
| `attachment.offline.missingDeletePath` | 文件路径为空，无法删除 | Cannot delete the file because its path is missing. | — |
| `attachment.preview.firstPage` | 已是第一页 | You are already on the first page. | — |
| `attachment.preview.lastPage` | 已是最后一页 | You are already on the last page. | — |
| `attachment.preview.urlFetchFailed` | 附件预览地址获取失败 | Could not get the attachment preview URL. | — |
| `attachment.preview.urlMissing` | 附件预览地址不存在 | The attachment preview URL is missing. | — |
| `attachment.preview.missingFilePath` | 文件路径为空，无法预览 | Cannot preview the file because its path is missing. | — |
| `attachment.preview.failed` | 预览失败，请重试 | Could not preview the file. Please try again. | — |
| `attachment.source.photo` | 拍照 | Take photo | — |
| `attachment.source.burstPhoto` | 连拍 | Burst photos | — |
| `attachment.source.album` | 相册 | Photo library | — |
| `attachment.source.video` | 录像 | Record video | — |
| `attachment.source.file` | 文件 | Files | — |
| `attachment.source.signature` | 签名 | Signature | — |
| `attachment.upload.selectSource` | 请选择来源 | Select an upload source | — |
| `attachment.upload.limitReached` | 附件上传数量已达上限 | Attachment upload limit reached | — |
| `attachment.upload.initializing` | 上传初始化中 | Preparing to upload… | — |
| `attachment.upload.uploadedCount` | 已上传{{count}}文件 | Files uploaded: {{count}} | `count` |
| `attachment.upload.totalCount` | 共{{count}}文件 | Total files: {{count}} | `count` |
| `attachment.upload.successLabel` | 成功 | Succeeded | — |
| `attachment.upload.failureLabel` | 失败 | Failed | — |
| `attachment.upload.locationFailed` | 获取位置失败 | Could not get your location. | — |
| `attachment.upload.fileNameFormatInvalid` | 文件名格式不符合要求 | The file name does not match the required format. | — |
| `attachment.upload.fileNameContainsSensitiveWords` | 文件名包含敏感词，请修改后重试 | The file name contains restricted words. Rename it and try again. | — |
| `attachment.upload.maxSizeWithoutName` | 文件大小不能超过 {{maxSize}}MB! | The file must not exceed {{maxSize}} MB. | `maxSize` |
| `attachment.upload.warnSizeWithoutName` | 文件大小已超过 {{warnSize}}MB, 是否继续上传! | The file exceeds {{warnSize}} MB. Continue uploading? | `warnSize` |

## 后端核对与回验

1. 在目标环境按语言导出 `Attachment` 配置，或用已登录的对应语言会话读取上述接口，按完整 key 精确比对。缺 key 才新增；已有 key 仅补缺少的译文或修正无效占位符，保留有效配置。
2. 回验接口数据是扁平字典，例如 `"attachment.upload.totalCount": "Total files: {{count}}"`。切换到目标语言后重新打开页面，验证上传来源、离线数据默认名称，以及文件数量、大小阈值是否正确插值。

本清单未修改或提交任何后端配置。
