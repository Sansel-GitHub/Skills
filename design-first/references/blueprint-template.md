# 设计蓝图模板

**核心标准：多个程序员能看懂、能分工、能并行开发、互不冲突。**

每个程序员拿到蓝图后应该能：
1. 认领一个或多个文件
2. 知道自己的文件依赖什么（可以先 mock）
3. 知道自己的文件被谁依赖（接口不能随便改）
4. 不需要问别人就能写完

---

# 蓝图：[功能名称]

**日期：** YYYY-MM-DD
**状态：** 草案 / 已确认

## 1. 需求摘要

[阶段 1 确认的 3 句话概括]

**用户操作主线：**
1. 用户打开 [页面] → 看到 [什么]
2. 用户点击 [按钮] → 触发 [操作]
3. 操作成功 → 看到 [结果]；操作失败 → 看到 [提示]

**边界条件：**
- [边界 1]
- [边界 2]

**关联的现有功能：**
- [文件/路由/组件] — [如何受影响]

---

## 2. 数据所有权地图

### 全局共享数据（Pinia Store）

| Store 名称 | 数据字段 | 谁读取 | 谁写入 |
|---|---|---|---|
| [storeName] | [field1, field2] | [组件A, 组件B] | [组件C] |

**⚠️ 强制检查：上表中没有同一份数据出现在两行中。如有标红。**

### 页面级数据

| 数据 | 所属页面/组件 | 类型 | 说明 |
|---|---|---|---|
| | | ref/reactive/computed | |

### 组件内部数据

| 组件 | 本地状态 | 为什么不进 Store |
|---|---|---|
| [组件A] | [showDialog, formData] | 只在本组件内使用 |

### Props 流

| 父组件 | 子组件 | Prop 名 | 类型 | 用途 |
|---|---|---|---|---|
| [父组件] | [子组件] | [items] | [Item[]] | 传递列表数据 |

### 双向同步检查

| 检查项 | 结果 |
|---|---|
| 没有父子组件持有同一份数据的副本 | ✅ 通过 / 🔴 [具体说明] |
| 没有同一份数据在 Store 和组件本地各存一份 | ✅ 通过 / 🔴 [具体说明] |

**🔴 标红项必须在进入下一阶段前解决。**

---

## 3. 组件树

```
[页面名] (XxxView.vue, ~N行)
├── [子组件A] (XxxCard.vue, ~N行)      — [一句话职责]  [新建/已有]
│   ├── [孙组件A1] (XxxItem.vue, ~N行) — [一句话职责]  [新建/已有]
│   └── [孙组件A2] (XxxDialog.vue, ~N行) — [一句话职责]  [新建/已有]
├── [子组件B] (XxxPanel.vue, ~N行)     — [一句话职责]  [新建/已有]
└── [子组件C] (XxxToolbar.vue, ~N行)   — [一句话职责]  [新建/已有]
```

**复杂度预算：**
- 每个组件 ≤ 200 行（template + script）
- 超过的必须标注拆分方案

### 每个组件的接口签名

（程序员看到这个就知道怎么写）

**XxxCard.vue**
```
Props:
  - items: Item[]         — 要展示的数据列表
  - loading: boolean      — 加载状态

Events:
  - item-click(item: Item) — 点击某条数据
  - delete(id: number)     — 删除某条数据
```

**XxxDialog.vue**
```
Props:
  - visible: boolean      — 对话框是否显示
  - editData?: Item       — 编辑时传入的数据，新建时不传

Events:
  - close()               — 关闭对话框
  - submit(data: ItemForm) — 提交表单
```

---

## 4. 通信地图

### Events（子 → 父）

| 子组件 | 事件名 | Payload 类型 | 父组件处理 |
|---|---|---|---|
| [子组件A] | [submit] | [FormData] | [onFormSubmit] |

### Store 访问矩阵

| 组件 | Store | 读取字段 | 写入方法 |
|---|---|---|---|
| [组件A] | [leadStore] | leads, total | fetchLeads |
| [组件B] | [leadStore] | leads | — |

**⚠️ 检查：同一个 Store 的同一个写入方法，调用者是否超过一个？如果是，标注调用顺序。**

### API 调用

| API 模块 | 函数 | 端点 | 入参 | 出参 | 调用方 |
|---|---|---|---|---|---|
| [api/leads] | [getList] | [GET /api/leads] | [LeadQueryParams] | [LeadListResult] | [leadStore.fetchLeads] |

**⚠️ 检查：所有 API 调用走 api/ 模块，没有组件直接用 axios。**

---

## 5. 复用层清单

### Composables

| 名称 | 用途 | 使用者 | 新建/已有 |
|---|---|---|---|
| [useXxx] | [做什么] | [组件A, 组件B] | [新建/已有] |

### 工具函数

| 名称 | 用途 | 使用者 | 新建/已有 |
|---|---|---|---|
| [formatXxx] | [做什么] | [组件A, 组件B] | [新建/已有] |

### API 模块

| 文件 | 函数 | 新建/已有 |
|---|---|---|
| [api/xxx.ts] | [getList, create, update] | [新建/已有] |

**⚠️ 检查：没有两处以上使用相同逻辑但未提取为 composable/工具函数的情况。**

---

## 6. 实现顺序

按依赖关系排列，每个文件只依赖上面的文件。程序员可以按此顺序串行开发，也可以并行开发（先 mock 依赖）。

| # | 文件路径 | 职责 | 依赖 | 可并行？ |
|---|---|---|---|---|
| 1 | [types/xxx.ts] | [类型定义] | — | ✅ |
| 2 | [stores/xxx.ts] | [全局状态] | types/xxx.ts | ✅ (依赖1完成后) |
| 3 | [api/xxx.ts] | [API 函数] | types/xxx.ts | ✅ (与2并行) |
| 4 | [composables/useXxx.ts] | [复用逻辑] | types/xxx.ts | ✅ (与2,3并行) |
| 5 | [components/XxxChild.vue] | [叶子组件] | composables, api | ✅ (依赖2,3,4完成后) |
| 6 | [components/XxxParent.vue] | [父组件] | XxxChild | ❌ (依赖5) |
| 7 | [views/XxxView.vue] | [页面拼装] | XxxParent, stores | ❌ (依赖6) |

---

## 7. 新建文件清单

| 文件路径 | 一句话职责 |
|---|---|
| | |

---

## 8. 修改文件清单

| 文件路径 | 修改内容 |
|---|---|
| | |

---

## 9. 风险自检

| 检查项 | 结果 | 说明 |
|---|---|---|
| 单一数据源 | ✅ / 🔴 | [如有问题，具体说明哪里重复] |
| 无上帝组件（>200行） | ✅ / 🔴 | [如有问题，列出哪个组件] |
| 无裸调 axios | ✅ / 🔴 | [如有问题，列出哪个文件] |
| 无双向状态同步 | ✅ / 🔴 | [如有问题，列出哪对父子组件] |
| 无重复逻辑 | ✅ / 🔴 | [如有问题，列出哪些逻辑重复] |
| Props 下行 Events 上行 | ✅ / 🔴 | [如有问题，列出哪里违反] |

**所有检查必须 ✅ 才能开始实现。🔴 项必须在蓝图中解决。**

---

## 10. 实现自检报告模板

**每个文件写完后必须填写此报告，用户确认后才进入下一个文件。**

```
【实现自检报告】文件：[文件路径]

1. Spec 覆盖：本文件实现了蓝图第6节中的哪些条目？列出序号。
   → 覆盖：[#N, #M]  超出：无 / 有（列出）

2. 蓝图外逻辑：有没有蓝图里没提到、但代码里多出来的逻辑？
   → 无 / 有（列出具体逻辑）

3. 依赖一致性：这个文件依赖了哪些其他模块？和蓝图第6节"依赖"列一致吗？
   → 一致 / 不一致（列出差异）

4. 重复与复用：有没有重复逻辑？有没有应该复用但没复用的代码？
   → 无 / 有（列出具体位置）

自检结论：✅ 通过 / 🔴 不通过（说明原因 + 修正计划）
```

**自检不通过时的处理规则：**

| 不通过原因 | 处理方式 |
|-----------|---------|
| 第2问：有蓝图外逻辑 | 删除多余逻辑，或回蓝图补充该条目后重新确认 |
| 第3问：依赖不一致 | 修正代码依赖，或回蓝图更新依赖关系 |
| 第4问：有重复逻辑 | 立即提取为 composable/工具函数，两个调用方复用 |
| 用户说"不通过" | AI 必须修正后重新输出自检报告 |

**禁止跳过自检、禁止批量写多个文件后再自检。一个文件一份报告，逐文件确认推进。**

---

## 示例：线索详情页蓝图

### 1. 需求摘要

展示线索完整信息和跟进历史，支持状态更新、添加跟进、转移操作。不同角色看到不同操作按钮。跟进人和主管只能操作自己负责的线索。

**用户操作主线：**
1. 用户从线索列表点击某条线索 → 进入详情页，看到线索信息和跟进历史
2. 用户点击"添加跟进" → 弹出表单 → 填写跟进内容 → 提交 → 时间线刷新
3. 用户点击"更新状态" → 弹出选择框 → 选择新状态 → 提交 → 状态卡片刷新

**边界条件：**
- 线索不存在时显示 404 提示
- 关闭线索必须填写关闭原因
- 非负责人的销售只能查看不能操作

**关联的现有功能：**
- `views/LeadsView.vue` — 从列表点击进入详情
- `api/index.ts` — 已有 leadApi 的部分方法
- `stores/user.ts` — 权限判断

### 2. 数据所有权地图

#### 全局共享数据

| Store | 数据字段 | 谁读取 | 谁写入 |
|---|---|---|---|
| useLeadStore | currentLead, followRecords | LeadInfoCard, FollowUpTimeline | fetchLeadDetail, updateStatus, createFollowUp, transferLead |
| useUserStore | currentUser | LeadDetail (权限判断) | 登录时写入 |

#### 页面级数据

| 数据 | 所属 | 类型 | 说明 |
|---|---|---|---|
| 线索详情 | useLeadStore.currentLead | ref | 从列表带 ID 进入 |

#### 组件内部数据

| 组件 | 本地状态 | 说明 |
|---|---|---|
| StatusDialog | form.status, form.reason, loading | 弹窗关闭时清除 |
| TransferDialog | form.userId, loading, targetUsers | 弹窗关闭时清除 |
| FollowUpDialog | form.contactType, form.content, loading | 弹窗关闭时清除 |

#### Props 流

| 父组件 | 子组件 | Prop | 类型 | 用途 |
|---|---|---|---|---|
| LeadDetail | LeadInfoCard | lead | Lead | 展示线索信息 |
| LeadDetail | FollowUpTimeline | records | FollowRecord[] | 展示跟进历史 |

#### 双向同步检查

| 检查项 | 结果 |
|---|---|
| 没有父子组件持有同一份数据的副本 | ✅ 通过 |
| 没有同一份数据在 Store 和组件本地各存一份 | ✅ 通过 |

### 3. 组件树

```
线索详情页 (LeadDetail.vue, ~80行)          — 页面拼装+权限控制  [已有需修改]
├── 基本信息卡片 (LeadInfoCard.vue, ~80行)  — 展示线索字段  [新建]
├── 跟进时间线 (FollowUpTimeline.vue, ~100行) — 展示跟进记录列表  [新建]
├── 状态更新弹窗 (StatusDialog.vue, ~120行)  — 独立弹窗组件  [新建]
├── 转移弹窗 (TransferDialog.vue, ~100行)   — 独立弹窗组件  [新建]
└── 添加跟进弹窗 (FollowUpDialog.vue, ~120行) — 独立弹窗组件  [新建]
```

### 接口签名

**LeadInfoCard.vue**
```
Props:
  - lead: Lead             — 线索数据

Events: 无（纯展示）
```

**FollowUpTimeline.vue**
```
Props:
  - records: FollowRecord[] — 跟进记录列表

Events:
  - add-click()            — 用户点击"添加跟进"按钮
```

**StatusDialog.vue**
```
Props:
  - visible: boolean       — 是否显示
  - currentStatus: string  — 当前状态（用于预选）

Events:
  - close()                — 关闭
  - submit(status: string, reason?: string) — 提交新状态
```

**TransferDialog.vue**
```
Props:
  - visible: boolean       — 是否显示
  - currentUserId: number  — 当前负责人ID

Events:
  - close()                — 关闭
  - submit(userId: number) — 提交转移
```

**FollowUpDialog.vue**
```
Props:
  - visible: boolean       — 是否显示

Events:
  - close()                — 关闭
  - submit(data: { contactType: string, content: string }) — 提交跟进
```

### 4. 通信地图

#### Events

| 子组件 | 事件名 | Payload | 父组件处理 |
|---|---|---|---|
| FollowUpTimeline | add-click | 无 | 打开 FollowUpDialog |
| StatusDialog | submit | { status, reason? } | 调用 leadStore.updateStatus → 重新加载 |
| TransferDialog | submit | { userId } | 调用 leadStore.transferLead → 重新加载 |
| FollowUpDialog | submit | { contactType, content } | 调用 leadStore.createFollowUp → 重新加载 |

#### Store 访问矩阵

| 组件 | Store | 读取 | 写入 |
|---|---|---|---|
| LeadDetail | useLeadStore | currentLead | fetchLeadDetail |
| LeadInfoCard | useLeadStore | currentLead | — |
| FollowUpTimeline | useLeadStore | currentLead.followRecords | — |
| StatusDialog | useLeadStore | — | updateStatus |
| FollowUpDialog | useLeadStore | — | createFollowUp |
| TransferDialog | useLeadStore | — | transferLead |
| LeadDetail | useUserStore | currentUser | — |

#### API 调用

| API 模块 | 函数 | 端点 | 入参 | 出参 | 调用方 |
|---|---|---|---|---|---|
| api/leads | getDetail | GET /api/leads/:id | id: number | Lead | useLeadStore.fetchLeadDetail |
| api/leads | updateStatus | PUT /api/leads/:id/status | { status, reason? } | Lead | useLeadStore.updateStatus |
| api/leads | createFollowUp | POST /api/leads/:id/follow-records | FollowRecordInput | FollowRecord | useLeadStore.createFollowUp |
| api/leads | transfer | POST /api/leads/:id/assign | { userId } | Lead | useLeadStore.transferLead |

### 5. 复用层清单

#### Composables

| 名称 | 用途 | 使用者 | 新建/已有 |
|---|---|---|---|
| useEnumLabels | 状态/平台/意向标签映射 | LeadInfoCard, StatusDialog | 已有 |

#### 工具函数

| 名称 | 用途 | 使用者 | 新建/已有 |
|---|---|---|---|
| formatDateTime | 日期格式化 | FollowUpTimeline, LeadInfoCard | 已有（需确认是否已收敛到 utils/） |

#### API 模块

| 文件 | 函数 | 新建/已有 |
|---|---|---|
| api/leads | getDetail, updateStatus, createFollowUp, transfer | 已有（需确认是否完整） |

### 6. 实现顺序

| # | 文件路径 | 职责 | 依赖 | 可并行？ |
|---|---|---|---|---|
| 1 | types/index.ts | 确认 FollowRecord 类型完整 | — | ✅ |
| 2 | api/leads.ts | 补全 getDetail 等4个函数 | types | ✅ |
| 3 | stores/lead.ts | 新增 fetchLeadDetail 等4个 action | types, api/leads | ✅ (依赖2) |
| 4 | components/leads/LeadInfoCard.vue | 纯展示组件 | types, useEnumLabels | ✅ (与3并行) |
| 5 | components/leads/FollowUpTimeline.vue | 纯展示+1个按钮 | types | ✅ (与3并行) |
| 6 | components/leads/StatusDialog.vue | 独立弹窗 | types, useEnumLabels | ✅ (与3并行) |
| 7 | components/leads/TransferDialog.vue | 独立弹窗 | types, api/users | ✅ (与3并行) |
| 8 | components/leads/FollowUpDialog.vue | 独立弹窗 | types | ✅ (与3并行) |
| 9 | views/LeadDetailView.vue | 页面拼装 | 全部子组件, stores | ❌ (最后) |

**并行方案：** 程序员A做 2+3（API+Store），程序员B做 4+5（展示组件），程序员C做 6+7+8（弹窗组件），最后程序员A做 9（页面拼装）。

### 9. 风险自检

| 检查项 | 结果 | 说明 |
|---|---|---|
| 单一数据源 | ✅ | 线索数据统一在 useLeadStore |
| 无上帝组件 | ✅ | 最大组件 120 行 |
| 无裸调 axios | ✅ | 全部走 api/leads.ts |
| 无双向状态同步 | ✅ | Dialog 通过 emit 通知，Store 单向持有 |
| 无重复逻辑 | ✅ | 标签映射用 useEnumLabels，日期用 formatDateTime |
| Props 下行 Events 上行 | ✅ | 所有 Dialog 通过 visible prop + emit 通信 |
