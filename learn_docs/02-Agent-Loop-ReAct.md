# 02｜Agent Loop / ReAct Loop：主循环状态机、工具闭环与终止判定

本章聚焦 Claude Code 作为 Agent 的“发动机”：`query.ts` 的 turn 内多迭代主循环。  
目标是从源码层面回答：

- 主循环在哪里？（不是 REPL）
- Agent 如何决定继续 / 调用工具 / 压缩上下文 / 结束任务？
- tool_use 如何被执行？Observation 如何回流？
- 是否存在 Planner / Executor 分离？

---

## 1. 模块职责

将一次用户输入（user message）扩展为**可持续执行的轨迹**（trajectory）：

1) 生成本轮 API 视图（上下文投影与治理）  
2) 调用模型（流式输出）  
3) 若产生 `tool_use`：执行工具并将 `tool_result` 回灌  
4) 若未产生 `tool_use`：执行 stop hooks / budget 判定并终止或继续  

关键源码位置：
- turn 主循环：`src/query.ts:L241-L307`
- 流式采样：`src/query.ts:L659-L707`
- tool_use 执行入口：`src/query.ts:L1380-L1409`

---

## 2. 核心抽象

### 2.1 `State`：turn 内状态机的“工作寄存器”

`queryLoop` 不是“while(true)+字符串拼 prompt”，而是一个显式状态机，核心状态包含：

- `messages`：本轮累积的消息序列（含 tool_use/tool_result/boundary）
- `tracking`：请求/响应追踪、统计与调试信息
- `turnCount`/`retry`/`recovery`：防止无限循环与恢复策略计数
- `stopHookActive`：stop hooks 的激活与回退路径

关键定位：
- `src/query.ts:L268-L279`

### 2.2 ReAct 语义在 Claude Code 的消息协议中如何体现

传统 ReAct：
- Thought → Action → Observation → Thought …

Claude Code 的映射是“消息块协议化”：

- **Action**：assistant message 内的 `tool_use` block  
- **Observation**：tool 执行产生的 `tool_result`（作为 user message 回灌）  
- **Thought/Plan**：可能以 `thinking` block 流式出现，但系统会通过 prompt 规则约束其出现方式（`query.ts` 顶部注释强调“thinking 规则必须与 system prompt 同步”）  

关键定位（规则提示）：
- `src/query.ts:L151-L163`

### 2.3 Planner / Executor 分离是否存在？

存在两类分离（强弱不同）：

1) **强分离（权限级）**：Plan Agent（只读规划）禁用写工具面  
- `src/tools/AgentTool/built-in/planAgent.ts:L73-L91`

2) **弱分离（结构级）**：`queryLoop` 做决策与调度，`services/tools/*` 做执行  
- 调度：`src/query.ts:L1380-L1409`  
- 执行编排：`src/services/tools/toolOrchestration.ts:L19-L82`

---

## 3. 关键类/函数

- `queryLoop`：`src/query.ts:L241-L307`
- 上下文治理（进入模型前）：
  - tool-result budget：`src/query.ts:L369-L395`
  - microcompact：`src/query.ts:L412-L427`
  - autocompact：`src/query.ts:L453-L536`
- `deps.callModel`（流式采样）：`src/query.ts:L659-L707`
- stop hooks + token budget：`src/query.ts:L1267-L1355`
- tool_use 执行：`src/query.ts:L1380-L1409`

---

## 4. 调用链（从 Driver 到 Loop）

### 4.1 REPL Driver

REPL 的核心职责是“驱动并消费事件流”，它不实现 loop 的策略细节：
- `src/screens/REPL.tsx:L2825`（`for await (const event of query(...))`）

### 4.2 SDK/headless Driver

QueryEngine 在 session 层包裹 queryLoop：
- `src/QueryEngine.ts:L675-L687`（for-await 消费 query）
- `src/QueryEngine.ts:L436-L463`（先写用户消息，保证崩溃可恢复）

---

## 5. 数据流（每一步输入输出）

### 5.1 每次迭代的输入（Input）

一次迭代对模型的输入由三部分组成：

1) `fullSystemPrompt`（Prompt Runtime 输出）  
2) `messagesForQuery`（Context Runtime 输出：投影 + 压缩 + 预算治理）  
3) `tools` schema（Tool Runtime 输出：可调用能力面）  

关键定位：
- `messagesForQuery` 形成：`src/query.ts:L365-L536`
- callModel 使用：`src/query.ts:L659-L707`

### 5.2 每次迭代的输出（Output）

模型输出以 streaming 形式抵达：
- assistant text/thinking（展示给用户/SDK）
- `tool_use` blocks（触发工具执行）

关键定位：
- `src/query.ts:L659-L707`

### 5.3 Observation 回流（tool_result 回灌）

工具执行产出 `tool_result`，会被追加到 messages 中，并用于下一轮模型采样：
- 工具执行入口：`src/query.ts:L1380-L1409`

---

## 6. 主循环的“决策点”：继续 / 工具 / 压缩 / 结束

### 6.1 是否压缩上下文？

`queryLoop` 在调用模型前执行“治理栈”，其设计哲学是“从轻到重、逐级兜底”：

- 先预算与落盘：`src/query.ts:L369-L395`
- 再微压缩：`src/query.ts:L412-L427`
- 再摘要压缩（必要时）：`src/query.ts:L453-L536`

如果触发 autocompact，会插入 compact boundary，并只保留 boundary 之后的消息继续执行：
- `src/query.ts:L528-L536`

### 6.2 是否调用工具？

判定非常直接：本次采样是否产出 `tool_use` blocks。  
若有，则进入 `runTools` 执行并回灌；否则进入 stop 阶段。

关键定位：
- `src/query.ts:L1380-L1409`

### 6.3 是否继续执行？

“继续”有多种原因：

1) tool_use 触发 → 执行工具 → 回灌后继续下一轮采样  
2) token budget continuation 触发 → 系统注入 “Keep working — do not summarize.” 的 user message → 继续下一轮采样  
3) stop hooks 要求继续（例如 hook 要求再问一句、或做一次修复）  

关键定位：
- stop hooks + token budget：`src/query.ts:L1267-L1355`

### 6.4 如何结束任务？

结束来自多类终止条件（不同 result subtype）：

- 模型未请求 tool_use 且 stop hooks/budget 都不要求继续
- 达到 turn/预算上限（hard limit）
- 发生无法恢复的错误（classified failure）

QueryEngine 在 session 层会把终止原因映射为结构化结果：
- `src/QueryEngine.ts:L94-L132`（result subtypes 定义）

---

## 7. 设计思想（为什么 loop 要写成 generator）

### 7.1 同时满足 streaming 与多迭代

如果把 loop 写成：
- 外层 while 循环 + 内层 callModel + tool exec + 再 callModel  
UI/SDK 就需要同时理解“什么时候是本轮输出、什么时候又开启下一轮”。

generator 让上层只有一种消费方式：**不断消费事件**，直到终止。

关键定位：
- REPL 消费：`src/screens/REPL.tsx:L2825`
- QueryEngine 消费：`src/QueryEngine.ts:L675-L687`

### 7.2 易于插入恢复与治理（而不污染 Driver）

压缩、预算、落盘、恢复都在 loop 内部完成，上层无需知道“发生了什么复杂处理”，只需要渲染事件/更新状态。

---

## 8. 优势

- turn 内多迭代让复杂任务在一次输入中完成多个工具步骤  
- 执行链可审计：tool_use/tool_result 作为消息写入轨迹  
- 上下文治理内建：对长任务更稳、更可控  

---

## 9. 局限

- loop 内分支较多（预算、压缩、恢复、hook），对可观测性要求很高  
- “策略正确性”依赖大量边界条件（例如某些工具结果是否应被 microcompact 清理）

---

## 10. 可优化点（面向实现者）

1) **结构化 continue reason**：为每次 continue 统一输出原因与效果（释放 tokens、追加消息、触发 hooks 等）  
2) **可回放调试视图**：将每次迭代的 `messagesForQuery` 摘要（hash + token 统计）写入 transcript，便于复现  
3) **Planner/Executor 更强隔离**：让“规划阶段”与“执行阶段”不仅工具面不同，连 prompt cache 前缀也不同，以避免模式混淆

---

## Mermaid：状态机（turn 内）

```mermaid
stateDiagram-v2
  [*] --> Prepare
  Prepare --> ContextGovern: budget/microcompact/autocompact
  ContextGovern --> Sample: callModel(stream)
  Sample --> ToolExec: tool_use present
  ToolExec --> Sample: append tool_result, next iteration
  Sample --> StopPhase: no tool_use
  StopPhase --> BudgetContinue: token budget says continue
  BudgetContinue --> Sample
  StopPhase --> Done: stop hooks + budgets satisfied
  Done --> [*]
```

---

## Mermaid：核心流程图（“一次输入如何变成多步执行”）

```mermaid
flowchart TB
  A["User input"] --> B["queryLoop\nsrc/query.ts:L241"]
  B --> C["Context governance\nL369-L536"]
  C --> D["callModel streaming\nL659-L707"]
  D --> E{"tool_use?"}
  E -->|yes| F["runTools\nL1380-L1409"]
  F --> G["tool_result appended\n(next iteration)"]
  G --> C
  E -->|no| H["stop hooks + token budget\nL1267-L1355"]
  H --> I{"continue?"}
  I -->|yes| C
  I -->|no| J["terminal result"]
```

---

## 伪代码：贴近源码的 turn 内循环

```text
async generator queryLoop(messages, deps, toolUseContext):
  state = init(...)
  while true:
    messagesAfterBoundary = getMessagesAfterCompactBoundary(state.messages)

    # Context governance (light -> heavy)
    messagesAfterBoundary = applyToolResultBudget(messagesAfterBoundary)      # L369-L395
    messagesAfterBoundary = maybeSnip(messagesAfterBoundary)                   # L396-L410
    messagesAfterBoundary = microcompact(messagesAfterBoundary)               # L412-L427
    (messagesAfterBoundary, boundary?) = autocompactIfNeeded(messagesAfterBoundary)  # L453-L536

    # Model sampling (stream)
    assistantMessages, toolUseBlocks = await callModelStream(messagesAfterBoundary)  # L659-L707
    yield assistant stream events

    if toolUseBlocks not empty:
      toolResults = await runTools(toolUseBlocks)                            # L1380-L1409
      state.messages.append(toolResults)
      continue

    if stopHooksOrTokenBudgetWantsContinue(state):                            # L1267-L1355
      state.messages.append(continuationMessage)
      continue

    return terminal
```

