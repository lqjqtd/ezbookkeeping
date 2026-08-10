# 账户合并/类型转换/拆分功能阶段总结报告

## 1. 本次需求与预期目标

### 1.1 需求背景
ezbookkeeping 桌面端账户模块需要完善账户关系管理功能，支持用户对账户进行合并、类型转换、子账户拆分等操作。

### 1.2 预期目标
- **P0 修复**：修复导入功能中账户类型硬编码错误（`type: 2` → `type: 1`）
- **P1-1**：实现账户合并（Merge Accounts）—— 将多个账户合并到新组
- **P1-2**：实现账户类型转换（Convert Type）—— 单一账户 ↔ 多子账户组双向转换
- **P1-3**：实现子账户拆分（Detach Sub-account）—— 将组中的子账户拆出来成为独立单一账户
- **P1-4**：实现账户移动（Move Accounts）—— 将账户移动到已有组（UI 接入）
- **UI 接入**：在账户列表页添加多选合并入口和类型转换/拆分的 More 菜单
- **UI 接入**：在编辑账户对话框的子账户标签中，删除图标前增加"移出组"图标

---

## 2. 已实现功能与交付成果

### 2.1 后端（Go）

| 文件 | 变更内容 |
|------|---------|
| `pkg/errs/account.go` | 新增 `ErrAccountMustBeSubAccount` 错误码 |
| `pkg/models/account.go` | 新增 `SubAccountDetachRequest` 结构体（`Id string`） |
| `pkg/services/accounts.go` | 新增 `DetachSubAccountFromGroup` 方法（~68 行） |
| `pkg/api/accounts.go` | 新增 `AccountDetachSubAccountHandler` |
| `cmd/webserver.go` | 注册 `POST /api/v1/accounts/detach-sub-account.json` 路由 |

### 2.2 前端（Vue 3 + TypeScript + Vuetify 3）

| 文件 | 变更内容 |
|------|---------|
| `src/locales/zh_Hans.json` | 新增 30 条中文 i18n 词条（Upgrade to Group, Downgrade to Single Account, Merge into New Group, Detach from Group 等） |
| `src/locales/en.json` | 新增对应英文词条 |
| `src/views/desktop/accounts/list/dialogs/ConvertTypeConfirmDialog.vue` | 新建：类型转换确认对话框 |
| `src/views/desktop/accounts/list/dialogs/MergeAccountsDialog.vue` | 新建：合并账户对话框 |
| `src/views/desktop/transactions/import/dialogs/BatchCreateDialog.vue` | P0 修复：`type: 2` → `type: 1` |
| `src/views/desktop/transactions/import/tabs/ImportTransactionCheckDataTab.vue` | 修复 i18n 引用 |
| `src/views/desktop/accounts/list/ListPage.vue` | 添加多选合并模式、More 菜单（类型转换/拆分入口） |
| `src/views/desktop/accounts/list/dialogs/EditDialog.vue` | 子账户标签新增"移出组"按钮 |
| `src/stores/account.ts` | 新增 `detachSubAccount` store action |
| `src/lib/services.ts` | 新增 `detachSubAccount` API 封装 |
| `src/models/account.ts` | 新增 `SubAccountDetachRequest` 接口 |

### 2.3 提交记录
- Commit `905f24b0`：17 files changed, +1976 lines — 主体功能实现
- Commit `99ab8890`：修复 EditDialog.vue 移出组图标渲染问题
- 已推送到 `https://github.com/lqjqtd/ezbookkeeping` 的 main 分支

---

## 3. 核心实现思路与关键配置

### 3.1 账户数据模型
- `type=1` 单一账户：`parent_account_id=0`
- `type=2` 多子账户组：父组 `parent_account_id=0`，子账户 `parent_account_id` 指向父组 ID
- **关键约束**：交易流水表只存叶子账户 ID，所有操作仅修改 `account` 表，流水数据天然安全

### 3.2 子账户拆分（Detach）
- 将子账户的 `parent_account_id` 置为 0，使其成为独立单一账户
- 若原组无其他子账户，则原组软删除
- 子账户 ID 不变，保证历史流水数据完整性

### 3.3 事务安全
- 所有 Service 方法使用 `userDataDb.DoTransaction()` 包裹
- 将查询提到事务外，预计算 `parentWillBeEmpty` 标志，避免事务内读库隔离问题

### 3.4 API Handler 层类型转换
- 后端 `SourceAccountIds` 用 `[]string`（与前端一致）
- API Handler 层通过 `utils.StringArrayToInt64Array()` 转 `[]int64` 传给 Service

### 3.5 前端全局组件注册
- `OneColumnDialogLayout`、`TwoColumnDialogLayout`、`IconSelect`、`ColorSelect`、`ItemIcon` 等已全局注册，模板中直接用 kebab-case，无需局部 import
- 仅 `SnackBar` 和 `ConfirmDialog` 需要 import（用于 `InstanceType<typeof X>` 类型推导）

---

## 4. 开发中遇到问题及解决方案

| 问题 | 解决方案 |
|------|---------|
| Vite 模块解析失败（OneColumnDialogLayout） | 组件已全局注册，移除局部 import |
| SnackBar API 不匹配（`showSuccess()` 不存在） | 替换为 `showMessage()` |
| Store 命名不一致（`useAccountStore` → `useAccountsStore`） | 修正为复数形式 |
| 废弃常量引用（`ACCOUNT_TYPE_MULTI_SUB_ACCOUNTS`） | 替换为 `AccountType.MultiSubAccounts.type` |
| TypeScript 严格空检查（数组取值可能为 undefined） | 引入中间变量做空值守卫 |
| 事务内读库隔离问题 | 将查询提到事务外，预计算标志位 |
| git commit heredoc 在 PowerShell 中失败 | 改用单行 `-m "..."` 方式 |
| docs 目录在仓库外 | 将报告文件复制到仓库内后 commit |
| Push 认证失败 | 需用户手动执行 `git push` 并重新认证 |
| **mdiCallSplit / mdiArrowRight 图标不显示** | `v-btn` 的 `:icon` prop 不能直接传 SVG path 字符串。vuetify 3 的 `useIconProps` 将字符串走 `mdi:` 前缀查找逻辑，找不到则静默不渲染。**正确做法**：使用 `<v-icon :icon="mdiXxx" size="24">` 而非 `:icon="mdiXxx"` |

---

## 5. 当前代码存在短板、未完成事项

| 项目 | 状态 |
|------|------|
| 移动端适配（ListPage 和 EditPage） | 未实现 |
| 移动到已有组的 UI 接入 | 后端已就绪，前端待接入 |
| 单元测试 | 未编写 |
| 多语言补全（除中英文外） | 未补全 |
| 图标显示问题（EditDialog.vue 移出组按钮） | 代码已修复，待用户刷新验证 |

---

## 6. 后续优化/开发计划

1. **移动端适配**：为 ListPage 和 EditPage 添加移动端响应式支持
2. **UI 补全**：完成"移动到已有组"的前端 UI 接入
3. **测试覆盖**：补充后端 Service 层单元测试，覆盖合并/转换/拆分的边界场景
4. **多语言**：补全其他语言文件的 i18n 词条
5. **图标修复**：EditDialog.vue 移出组按钮图标已通过 `<v-icon>` 包装修复（commit `99ab8890`）

---

*报告生成时间：2026-08-08*
