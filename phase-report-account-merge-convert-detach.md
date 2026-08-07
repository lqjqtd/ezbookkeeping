# 账户合并、类型转换与子账户拆分 — 阶段工作总结报告

## 1. 本次需求与预期目标

### 1.1 问题背景

ezBookkeeping 的账户分为两种类型：

- **单一账户**（`type=1`）：独立叶子账户，`parent_account_id=0`
- **多子账户组**（`type=2`）：父组 `parent_account_id=0`，下属子账户 `parent_account_id` 指向父组

交易流水（transaction 表）始终引用叶子账户 ID。

用户发现导入时"创建不存在的账户"功能硬编码 `type: 2`，导致每个导入账户都是一个仅含 1 个子账户的组，不符合实际使用场景。用户需要以下能力：

1. **P0 修复**：导入时直接创建单一账户（`type=1`）
2. **P1 合并**：将多个账户（不论类型）合并为一个新组
3. **P1 类型转换**：单一账户 ↔ 多子账户组双向转换
4. **子账户拆分**：将组中的某个子账户拆分出来成为独立单一账户

### 1.2 预期目标

- 所有操作仅修改 `account` 表，不触碰 `transaction` 表
- 叶子账户 ID 在操作前后保持不变 → 流水数据一致性天然安全
- 桌面端完整 UI 支持（账户列表页 + 编辑对话框）

---

## 2. 已实现功能与交付成果

### 2.1 P0：导入创建账户类型修复

将 `BatchCreateDialog.vue` 中导入创建账户的 `type: 2` 改为 `type: 1`，移除 `subAccounts` 字段，直接创建单一账户。

### 2.2 P1：账户类型转换（双向）

| 方向 | 条件 | 操作 |
|------|------|------|
| 单一 → 组 | 任意单一账户 | 新建父组，原账户 `parent_account_id` 指向新组，ID 不变 |
| 组 → 单一 | 组恰好含 1 个子账户 | 软删父组，子账户 `parent_account_id` 置 0，ID 不变；可选保留父或子的名称/图标/颜色 |

**API**：`POST /api/v1/accounts/convert-type.json`

### 2.3 P1：账户合并到新组

支持任意混合源（单一账户 + 多个子账户组）合并为新组：

- 所有叶子账户（单一账户或组的子账户）的 `parent_account_id` 指向新组
- 原父组软删除
- 校验：分类必须一致；币种不一致仅警告

**API**：`POST /api/v1/accounts/merge-to-group.json`

### 2.4 子账户拆分（Detach）

将组中的子账户提升为顶层单一账户：

- 子账户 `parent_account_id` 置 0，`display_order` 追加到分类末尾
- 若拆分后原组无子账户，原组软删除
- 子账户 ID 不变

**API**：`POST /api/v1/accounts/detach-sub-account.json`

### 2.5 移动到已有组（预留）

**API**：`POST /api/v1/accounts/move-to-group.json`（Service 已实现 `MoveAccountsToExistingGroup`，前端 store 已封装，UI 入口尚未接入）

### 2.6 交付物清单

#### 后端（Go）— 6 个文件

| 文件 | 改动 |
|------|------|
| `pkg/errs/account.go` | +7 个错误码 |
| `pkg/models/account.go` | +4 个 Request 模型 |
| `pkg/services/accounts.go` | +4 个 Service 方法（~527 行） |
| `pkg/api/accounts.go` | +4 个 Handler |
| `cmd/webserver.go` | +4 条路由注册 |

#### 前端（Vue3 + TS）— 10 个文件

| 文件 | 改动 |
|------|------|
| `src/locales/zh_Hans.json` | +30 条 i18n 词条 |
| `src/locales/en.json` | +30 条 i18n 词条 |
| `src/models/account.ts` | +4 个 Request 接口 |
| `src/lib/services.ts` | +4 个 API 调用 |
| `src/stores/account.ts` | +4 个 store action |
| `src/views/desktop/transactions/import/dialogs/BatchCreateDialog.vue` | P0 修复 |
| `src/views/desktop/accounts/ListPage.vue` | 多选模式 + More 菜单入口 + detachFromGroup |
| `src/views/desktop/accounts/list/dialogs/EditDialog.vue` | 子账户拆分按钮 |
| `src/views/desktop/accounts/list/dialogs/ConvertTypeConfirmDialog.vue` | 新建对话框 |
| `src/views/desktop/accounts/list/dialogs/MergeAccountsDialog.vue` | 新建对话框 |

---

## 3. 核心实现思路与关键配置

### 3.1 数据一致性保证

所有操作遵循一个核心原则：**叶子账户 ID 永不改变**。

- 交易流水表只存叶子账户 ID
- 合并/转换/拆分操作仅修改 `account` 表的 `parent_account_id`、`type`、`display_order`、`deleted` 字段
- 因此无需迁移任何流水数据，天然保证一致性

### 3.2 事务安全

所有 Service 方法使用 `userDataDb.DoTransaction()` 包裹：

```
// 示例：DetachSubAccountFromGroup 的事务流程
1. 事务前查询原父组的子账户列表 → 判断拆分后父组是否为空
2. 事务内：UPDATE 子账户 parent_account_id=0
3. 事务内：若父组将空 → UPDATE 父组 deleted=true
```

关键点：将"判断父组是否为空"的逻辑提前到事务外查询，避免事务内读库看不到未提交的写入。

### 3.3 前后端 ID 类型约定

后端 Request 模型中 `SourceAccountIds` 使用 `[]string`（与前端 ID 字符串约定一致），在 API Handler 层通过 `utils.StringArrayToInt64Array()` 转换为 `[]int64` 传入 Service 层。

### 3.4 全局组件 vs 局部 import

项目中 `OneColumnDialogLayout`、`TwoColumnDialogLayout`、`IconSelect`、`ColorSelect`、`ItemIcon` 等组件在 `desktop-main.ts` 中通过 `app.component()` 全局注册，模板中直接使用 kebab-case 标签即可，**不需要局部 import**。仅 `SnackBar` 和 `ConfirmDialog` 需要 import，因为代码中使用了 `InstanceType<typeof X>` 做类型推导。

---

## 4. 开发中遇到问题及解决方案

### 4.1 Vite 模块解析失败

**问题**：Dialog 组件中 `import OneColumnDialogLayout from '@/components/desktop/layouts/OneColumnDialogLayout.vue'` 报错 `Failed to resolve import`。

**原因**：`layouts/` 子目录不存在，这些组件是全局注册的，不需要局部 import。

**解决**：移除 `OneColumnDialogLayout`、`IconSelect`、`ColorSelect` 的局部 import，仅保留 `SnackBar`（用于类型推导）。

### 4.2 SnackBar API 不匹配

**问题**：代码中调用 `snackbar.value?.showSuccess()`，但 SnackBar 组件只有 `showMessage()` 和 `showError()`。

**解决**：将 `showSuccess()` 替换为 `showMessage()`。

### 4.3 Store 命名不一致

**问题**：Dialog 中使用 `useAccountStore()`（单数），实际 store 导出为 `useAccountsStore`（复数）。

**解决**：统一使用 `useAccountsStore`。

### 4.4 已废弃常量引用

**问题**：Dialog 中使用 `ACCOUNT_TYPE_MULTI_SUB_ACCOUNTS` 等已废弃常量，项目已迁移到 `AccountType` 枚举类。

**解决**：替换为 `AccountType.MultiSubAccounts.type` / `AccountType.SingleAccount.type`；`AccountCategory.AllCategories` 替换为 `AccountCategory.values()`。

### 4.5 TypeScript 严格空检查

**问题**：`vue-tsc` 报 `Object is possibly 'undefined'`，因为数组取值 `accounts[0]` 在 TS 严格模式下可能为 undefined。

**解决**：引入中间变量 `const firstAccount = accounts[0]; if (!firstAccount) return Promise.reject(...)` 做空值守卫。

### 4.6 事务内读库隔离问题

**问题**：`DetachSubAccountFromGroup` 原在事务内调用 `GetSubAccountsByAccountId()` 查询剩余子账户，但该方法走独立 session 读库，看不到事务内未提交的 UPDATE。

**解决**：将查询提前到进入事务之前，预计算 `parentWillBeEmpty` 标志，事务内仅依赖该标志判断。

---

## 5. 当前代码存在短板、未完成事项

### 5.1 后端 Go 编译未验证

开发环境未安装 Go 编译器，后端代码仅通过静态审查，未执行 `go build ./...` 验证。需要在有 Go 环境的机器上验证编译。

### 5.2 移动端未适配

所有 UI 改动仅覆盖桌面端（`views/desktop/`）。移动端（`views/mobile/`）的账户列表页和编辑页尚未接入合并/转换/拆分功能。

### 5.3 移动到已有组 UI 未接入

`MoveAccountsToExistingGroup` Service 和 store action 已实现，但列表页未提供选择目标组的 UI 入口。

### 5.4 单元测试缺失

新增的 4 个 Service 方法均未编写单元测试。

### 5.5 多语言覆盖不全

仅添加了 `zh_Hans` 和 `en` 两个语言的词条，项目支持的其他语言（德语、法语、日语等）未覆盖。

---

## 6. 后续优化/开发计划

| 优先级 | 事项 | 说明 |
|--------|------|------|
| P0 | Go 后端编译验证 | 在有 Go 环境的机器上执行 `go build ./...` 和 `go test ./...` |
| P0 | 端到端功能测试 | 启动完整应用，手动验证合并/转换/拆分的各种组合场景 |
| P1 | 移动端适配 | 在 `views/mobile/accounts/ListPage.vue` 和 `EditPage.vue` 中接入相同功能 |
| P1 | 移动到已有组 UI | 在列表页多选模式中增加"移到已有组"按钮和目标组选择器 |
| P2 | 单元测试 | 为 `ConvertSingleAccountToGroup`、`ConvertGroupWithOneSubToSingleAccount`、`MergeAccountsToNewGroup`、`DetachSubAccountFromGroup` 编写测试 |
| P2 | 多语言补全 | 补充德语、法语、日语等其他语言的 i18n 词条 |
| P3 | 批量拆分 | 支持在多选模式下批量将多个子账户一次性拆分出组 |
| P3 | 操作历史 | 记录账户结构变更操作日志，便于审计和回溯 |

---

*报告生成时间：2026-08-07*
*涉及 Git 仓库：ezbookkeeping/src*
*基线 commit：7445163d*
