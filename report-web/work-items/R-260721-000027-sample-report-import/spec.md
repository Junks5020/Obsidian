# R-260721-000027 报表支持引入样表

范围：report-web `jinxu/ljx-7.0`。仅改前端报表管理、数据集管理、分类树与三类数据集复制流程；不改组件库，不新增「报表订阅」，不提交、推送或部署。

来源：[需求 Wiki](http://ngwiki.newgrand.com/mediawiki/index.php/%E6%8A%A5%E8%A1%A8%E6%94%AF%E6%8C%81%E5%BC%95%E5%85%A5%E6%A0%B7%E8%A1%A8)、会话内后端接口文档（4.1-4.4）。领域术语见 [[report-web/report-web-术语表]]。

## 已确认设计决策

1. **系统内置判定与环境规则**：
   - `Number(sysFlg ?? 0) !== 0`（含 `1` 系统内置、`2` iup）统一判定为系统内置资源。
   - 普通业务环境（`!isIUP && !isSDP`）对系统内置资源启用只读锁定；IUP（`isIUP`）与 SDP（`isSDP`）环境放开锁定（与打印模板一致）。
   - `userModFlg` 本期前端暂不消费，树节点与列表行不额外叠加系统角标。
2. **分类树分组、角色与过滤矩阵**：
   - 左侧导航树（`type: 0`）结构（「全部」+「系统内置」）及 `rw_admin` / `ds_admin` 角色可见性由后端控制，前端直接渲染。
   - 详情只读查看（`OType.View` / 抽屉只读）任何环境下都不过滤系统内置分类（使用 `type: 0` 未过滤树确保内置分类名称正常回显）。
   - 普通业务环境下，分类维护弹窗与全部可编辑/复制表单的「分类 / 数据集分类」下拉前端兜底过滤掉 `sysFlg !== 0` 的节点；且左侧选中系统内置分类时点击顶部新增不自动带入该分类。
   - IUP / SDP 环境下，分类维护弹窗与表单分类下拉均不按 `sysFlg` 屏蔽。
3. **列表操作列顺序与权限**：
   - 报表列表：保留本分支既有「生成菜单」，不凭空加「报表订阅」；行内 `启用/停用、设计、编辑、复制`，`...` 下拉 `生成菜单、删除、详情`。普通环境下系统内置报表仅 `复制`、`详情` 可用，其余全部置灰；双击行只读查看保持可用。
   - 数据集列表：保持现有表格列不变；新增「复制」（支持普通、复杂、API 三类数据集）；行内 `启用/停用、编辑、复制、物化`，`...` 下拉 `删除、详情`。普通环境下系统内置数据集仅 `复制`、`详情` 可用，其余全部置灰。
4. **数据集复制（4.3）**：
   - 以编辑模式数据加载链路打开对应类型页签（`oType: OType.Edit, isCopy: '1'`），页签标题为「数据集-复制」。
   - 加载源详情后清空顶层 `phId`、`billNo`、`sysFlg`、`userModFlg`、`materializedEnableStatus`、`creator`、`ngInsertDt`、`ngUpdateDt`、`categoryId` 及嵌套 `queryDefinition` / `fieldInfos` 中的源主键字段；编码框复用 `isAutoGenerateBillNo` 重新决定自动生成或手工必填。
   - 名称保留原名称不追加后缀；创建人重置为当前登录人；启用状态沿用新增默认 `status: 1`；普通环境下源分类为系统内置分类（或不在可选用户分类树中）时清空 `fullCategoryIdPath` 强制用户重选，用户分类则保留回显。
   - 后续步骤与「保存前需先数据预览」门禁沿用现有编辑逻辑；普通/复杂数据集当步骤 1 缺必填项时同步禁用下一步/保存；修复 API 数据集复制时支持正常「上一步/下一步」切换。
5. **报表复制抽屉（4.4）**：
   - 抽屉标题显示「复制报表」；清空 `phId`、`billNo`、`sysFlg`、`userModFlg`（修复手工编码时编码框仍被禁用问题）；名称保留原名称；`所属组织`、`创建人`、`创建日期` 重置为当前登录用户默认值；普通环境下源分类为系统内置分类时清空 `fullCategoryIdPath` 强制重选。
   - 仅复制模式（`refPhId` 存在）展示：`同步复制数据集`（`copyDataSet`，Switch，默认关闭，带问号提示）与 `数据集分类`（`dataSetFullCategoryIdPath`，开启 `copyDataSet` 时展示且必填，树形单选用户数据集分类，带问号提示）。
   - 调用 `reportcenter/reportManage/saveReport` 时：`refPhId` 必传，`copyDataSet` 与 `showTerminal` 规范为 `0 | 1`；`copyDataSet=1` 时传 `dataSetFullCategoryIdPath` 与 `dataSetCategoryId`（路径末段），`copyDataSet=0` 时不传；复制入口维持无许可额度校验；保存后清理 `formValueId`/`refPhId`。

## 本地验收
- report-web `jinxu/ljx-7.0` 已实现、本地提交（`aec8fd5e`）并推送至 `origin/jinxu/ljx-7.0`；未部署。
- `node --test tests/sample-report-import.test.cjs`：**9/9** 通过，覆盖 `sysFlg` 普通/IUP/SDP 判定、分类树过滤矩阵（含详情只读 `type: 0` 回显与维护弹窗过滤）、报表/数据集列表按钮顺序与置灰、报表复制抽屉 `copyDataSet` / `dataSetFullCategoryIdPath` 显隐与 Proxy 依赖追踪、保存入参规范化、三类数据集复制路由与详情清洗。
- `npm run test:architecture`：**265/265** 全部通过（已接入 `tests/sample-report-import.test.cjs` 并同步更新受影响的既有测试替身与按钮位次断言）。
- `npx eslint` 对本次新增及改动行 **0 error**（`detailComplex/components/formMain/index.tsx:353,360` 与 `DataSetManager/list/store.ts:140` 存在 3 处历史既有 lint 告警，未触碰）；本次改动文件 Prettier 校验通过。
- `npx tsc --noEmit`：改动源码 **0 类型错误**（仅存既有 TS 4.9.5 与 `node_modules/@types/d3-dispatch/index.d.ts` 的 9 条声明兼容错误）。
- `NODE_OPTIONS=--max-old-space-size=4096 npx max build`：生产构建通过（`event - Build index.html`）。
- 验证边界：尚未在真实登录态/浏览器下联调后端接口，联调时重点核验：`listCategoryTree`（`type=0/1`）在普通角色与 `rw_admin`/`ds_admin` 角色下返回的 `sysFlg` 与节点结构、`saveReport` 传 `refPhId + copyDataSet=0/1 + dataSetCategoryId + dataSetFullCategoryIdPath` 后的数据集同步复制与重绑、以及三类数据集复制提交 `saveDataSet`（无 `phId`）后自动/手工编码生成及多语言键注册。
