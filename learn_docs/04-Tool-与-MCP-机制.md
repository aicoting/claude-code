# 04｜Tool / MCP 机制：工具抽象、注册暴露、执行链、权限与沙箱

本章从“动作系统”的角度拆解 Claude Code：Tool 是 Agent 的肌肉，Tool Runtime 是把肌肉变成“可控可审计动作”的神经系统。  
重点回答：

- Tool 的抽象边界是什么？为什么接口这么大？
- Tool 如何被注册/暴露给模型？tool_use 如何解析？
- tool_use 执行链如何组织并发与权限？
- MCP 如何接入并统一到 Tool Runtime？
- Tool 权限控制与 sandbox 如何协同？

---

## 1. 模块职责

Tool Runtime 负责把模型的 `tool_use` 变成可执行动作，并把结果以 `tool_result` 回灌到下一轮模型输入，同时满足：

- 权限可控（permission mode、allow/deny、hooks）
- 并发安全（默认串行，明确标注才并发）
- 输出可控（落盘、截断、清理、缓存编辑）
- 外部扩展（MCP）

关键入口：
- Tool 抽象：`src/Tool.ts:L158-L695`
- 工具编排：`src/services/tools/toolOrchestration.ts:L19-L82`
- 工具执行：`src/services/tools/toolExecution.ts`（文件内包含 hooks/permission/OTel 核心逻辑）
- MCP：`src/services/mcp/client.ts:L146-L266`

---

## 2. 核心抽象

### 2.1 Tool 接口：把“能力”变成“可治理动作”

Tool 接口不仅包含 `call()`，还包含：

- `name/aliases`：解析 tool_use 的路由键
- `description/prompt`：向模型暴露“如何使用”
- `inputSchema/validateInput`：输入规范化与 fail-fast
- `checkPermissions`：动作前的权限裁决
- `isConcurrencySafe`：并发安全声明
- `renderResult`：UI/SDK 展示层适配
- `needsPermissions`：执行前是否需要 interactive permission flow

关键定位：
- `Tool`：`src/Tool.ts:L362-L695`
- 解析工具：`findToolByName`：`src/Tool.ts:L358-L360`

**形象理解（工程隐喻）**：  
Tool 在这里不是“函数”，而是一个带 ACL、带 schema、带可观测性、带 UI 适配的“系统调用”。

### 2.2 ToolUseContext：工具执行的“操作系统对象”

工具执行需要的环境远比函数参数复杂：

- 权限上下文（模式、deny/allow）
- MCP clients（外部工具面）
- sandbox config（隔离策略）
- hooks（before/after tool, stop hooks）
- UI 回调（progress、status、file updates）
- contentReplacementState（用于 tool-result budget 替换）

关键定位：
- `ToolUseContext`：`src/Tool.ts:L158-L300`

### 2.3 buildTool 默认值：为什么默认“不并发”？

Tool 的默认值是 fail-closed：
- `isConcurrencySafe: false`
- `isReadOnly: false`

关键定位：
- `TOOL_DEFAULTS`：`src/Tool.ts:L743-L752`

**设计思想**：并发写/竞态是最难 debug 的类问题。默认串行，只有工具作者显式声明并发安全才并发，是一个非常工程化的权衡。

---

## 3. Tool 注册与暴露（模型如何“看见工具”）

### 3.1 Tool Registry 的形态

在 Claude Code 中，“注册”不一定是全局单例 registry；更常见形态是：

- Driver（REPL/QueryEngine）构造当前会话允许的 tool 列表
- queryLoop 将 tools schema 传给 `callModel`

关键位置：
- tools schema token 统计与分析：`src/utils/analyzeContext.ts:L234-L258`（显示 tool schema 成本是显式可测的）

### 3.2 Tool 暴露策略：defer / alwaysLoad

Tool 接口提供了“是否延迟加载工具说明”的钩子：
- `shouldDefer/alwaysLoad`：`src/Tool.ts:L439-L449`

**设计思想**：工具说明本身也会消耗 tokens；对很少使用的工具，可以延迟注入，降低常态成本。

---

## 4. tool_use 执行链：从解析到回灌

### 4.1 执行链入口（queryLoop）

模型产出 `tool_use` 后，queryLoop 进入工具执行阶段：
- `src/query.ts:L1380-L1409`

### 4.2 工具编排：并发/串行批处理

`runTools` 会把多个 tool_use 按并发安全切成批次：

- `runTools`：`src/services/tools/toolOrchestration.ts:L19-L82`
- `partitionToolCalls`：`src/services/tools/toolOrchestration.ts:L91-L116`

并发上限可配置：
- `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY`：`src/services/tools/toolOrchestration.ts:L8-L12`

**设计思想**：并发是收益极高的优化点（I/O bound 工具），但必须受“并发安全声明 + 上限”双约束，避免把系统打爆。

### 4.3 工具执行：validate → permission → hooks → call → postprocess

工具执行的工程要点是：  
工具失败不等于 turn 失败，需要把错误语义作为 observation 回灌给模型，触发自我修正路径。

关键实现集中在：
- `src/services/tools/toolExecution.ts`（runToolUse + hooks + permission + telemetry）

（该文件属于 Tool Runtime 的核心“执行内核”，建议通读。）

### 4.4 回灌：tool_result 进入 messages，触发下一轮采样

这就是 ReAct 的 Observation 回流：
- 回灌点在 `queryLoop`：`src/query.ts:L1380-L1409`

---

## 5. Tool 输出治理：截断、落盘、清理与 cache editing

工具输出治理不是“锦上添花”，而是 Agent 可持续运行的必要条件：

- tool_result budget：`src/query.ts:L369-L395`
- 落盘：`src/utils/toolResultStorage.ts:L137-L184`
- 大结果替代消息：`src/utils/toolResultStorage.ts:L189-L199`
- microcompact（清理特定工具输出）：`src/query.ts:L412-L427`
- compactable tools：`src/services/compact/microCompact.ts:L41-L50`

---

## 6. MCP：为什么适合 Agent？如何统一到 Tool Runtime？

### 6.1 MCP 的价值：把“工具面”协议化外置

对 Agent 来说，工具不是“函数”，而是“能力面生态”。MCP 让第三方能力可通过协议接入，而 Claude Code 只需维护一个 Tool Runtime 来治理。

### 6.2 MCP Client：连接、鉴权、错误语义

关键定位：
- `McpAuthError`：`src/services/mcp/client.ts:L152-L159`
- session expired 判定：`src/services/mcp/client.ts:L193-L206`
- description 长度上限：`src/services/mcp/client.ts:L218-L220`（避免 tool 描述本身膨胀）

**设计思想**：  
对 agent 而言，“鉴权/会话过期”不只是异常，更是需要显式反馈给模型的 observation；否则模型会把失败误判为“工具本身坏了”而非“需要登录/刷新”。

---

## 7. Sandbox：权限控制的“最后一道硬边界”

Tool permission 决策属于“策略层”，sandbox 属于“隔离层”。策略层再正确，也不能完全信任；隔离层提供不可绕过的限制。

关键定位：
- sandbox config 生成：`convertToSandboxRuntimeConfig`：`src/utils/sandbox/sandbox-adapter.ts:L172-L256`

---

## 8. 设计思想（为什么 Tool Runtime 要做得这么重）

### 8.1 Agent 的成功率来自“闭环质量”

工具调用不是一次性的函数调用，而是：

- 模型提出动作（tool_use）
- 系统执行并治理输出（tool_result）
- 模型基于 observation 修正策略

闭环中任何一环不稳定，都会导致长任务失败率飙升。

### 8.2 “能力扩展”必须不破坏治理层

MCP/Skills/内置 Tools 都应当在 Tool Runtime 里统一：
- 权限一致
- 截断/落盘一致
- 并发一致
- 遥测一致

否则系统会变成“多套工具系统拼接”，长期不可维护。

---

## 9. 优势

- 工具抽象工业化：schema/permissions/hooks/telemetry/UI 全部可插拔  
- 默认安全：并发默认关闭、写操作默认高风险  
- 外部扩展强：MCP 接入不破坏内部治理语义  

---

## 10. 局限

- Tool 接口面大：新工具开发需要理解多维约束  
- 不同 tool 的输出治理策略差异大：需要持续打磨“哪些输出应被清理/落盘”的 policy  

---

## 11. 可优化点

1) 引入“副作用类型”统一模型（read/write/network/process），自动生成权限策略与并发策略  
2) 对 MCP tool 描述引入 server-side summarization（进一步降低 schema tokens）  
3) 为 tool_result 引入结构化引用（tool_use_id → persisted path/hash），减少误读与重复读取  

---

## Mermaid：tool_use → tool_result 执行链

```mermaid
flowchart TB
  M["Model output\n(tool_use blocks)"] --> Q["queryLoop\nsrc/query.ts:L1380-L1409"]
  Q --> O["runTools\n(toolOrchestration.ts:L19-L82)"]
  O --> P["partition by concurrency safe\nL91-L116"]
  P --> E["runToolUse\n(toolExecution.ts)"]
  E --> L["Local tools\n(fs/git/bash/lsp/...)"]
  E --> C["MCP tools\n(mcp/client.ts)"]
  L --> R["tool_result"]
  C --> R
  R --> A["append to messages\n(next iteration)"]
```

---

## Mermaid：权限与沙箱协作模型

```mermaid
flowchart LR
  U["User/Policy settings"] --> Perm["Permission context\n(ToolUseContext)"]
  Perm --> Decide["checkPermissions\n(Tool)"]
  Decide -->|allow| Exec["execute tool"]
  Decide -->|deny| Deny["tool_result: denied"]
  Exec --> Sandbox["sandbox runtime\n(sandbox-adapter.ts)"]
  Sandbox --> Result["tool_result"]
```

