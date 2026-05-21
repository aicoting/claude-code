# 05｜Prompt Engineering：模块化 System Prompt、缓存边界与行为约束

本章回答：Claude Code 的“强 Prompt”来自哪里？  
结论是：它不是“写得很长很玄学的 system prompt”，而是把 prompt 设计成**可组合、可缓存、与 runtime 机制一致的工程系统**。

---

## 1. 模块职责

Prompt Runtime 负责：

- 构建 system prompt（分段/模块化）
- 划分 prompt cache boundary（稳定前缀 vs 动态后缀）
- 将模式（plan/auto）、工具使用规范、安全约束等注入模型
- 与 runtime 机制对齐：权限/沙箱/工具裁剪不是靠“劝告”，而是硬能力

关键源码位置：
- `SYSTEM_PROMPT_DYNAMIC_BOUNDARY`：`src/constants/prompts.ts:L114-L115`
- 基础 system section：`src/constants/prompts.ts:L186`（`getSimpleSystemSection`）
- system reminders section：`src/constants/prompts.ts:L131-L134`

---

## 2. 核心抽象

### 2.1 “System Prompt = 多段 blocks 的组合”，而非单段字符串

Prompts 的构造不是“一个超长字符串”，而是多个 section/blocks 组合；这直接服务于：

- 缓存：稳定段可复用  
- 调参：不同 section 可独立开关/替换  
- 安全：关键规则可固定在稳定段  

关键定位（边界警告说明其影响面很大）：
- `src/constants/prompts.ts:L111-L113`

### 2.2 动态边界：prompt cache 的工程核心

`SYSTEM_PROMPT_DYNAMIC_BOUNDARY` 的存在意味着：

- boundary 之前：尽量稳定，可被模型侧缓存（prefix cache）
- boundary 之后：随环境变化（cwd、mcp clients、session 状态、policy），不保证命中

关键定位：
- `src/constants/prompts.ts:L114-L115`

**形象理解（工程隐喻）**：  
这类似把“程序的只读段（.text/.rodata）”与“可变堆栈（stack/heap）”分离：稳定段越稳定，缓存命中越高，成本越低。

---

## 3. 关键类/函数与拼装入口

### 3.1 REPL 路径：构建 effective system prompt

REPL 会把基础 system prompt 与模式/上下文信息合并成最终可用的 system prompt：
- `src/screens/REPL.tsx:L2813-L2835`

### 3.2 SDK 路径：system prompt parts + memory mechanics

QueryEngine 在 SDK/headless 路径下会拼装 system prompt parts，并按需注入 memory mechanics prompt：
- `src/QueryEngine.ts:L292-L325`

memory mechanics prompt 来自 memdir：
- `src/memdir/memdir.ts:L121-L147`

---

## 4. Prompt 拼接流程（数据流视角）

### 4.1 输入

- 用户输入（prompt/attachments/commands）
- 环境上下文（OS/cwd、工具列表、权限模式）
- 可选：customSystemPrompt / appendSystemPrompt

### 4.2 输出

`fullSystemPrompt`（用于 `callModel`）：
- 进入模型调用：`src/query.ts:L659-L707`

### Mermaid：Prompt 拼装与调用链

```mermaid
flowchart TB
  A["System sections\n(prompts.ts)"] --> B["Dynamic boundary\nSYSTEM_PROMPT_DYNAMIC_BOUNDARY"]
  B --> C["Effective system prompt\n(REPL/QueryEngine)"]
  C --> D["queryLoop(callModel)\nquery.ts:L659-L707"]
```

---

## 5. Prompt 如何驱动 Agent 行为（不是靠“自觉”，而是配合 runtime）

### 5.1 “规则写进 prompt”只是第一层：runtime 还有硬约束

Claude Code 的策略是“多层防线”：

1) prompt：告诉模型工具使用规范、权限与安全策略（system reminders 等）  
2) runtime：真正 enforce（权限/沙箱/工具裁剪）  

例如规划模式：
- Plan Agent 明确禁用写工具面：`src/tools/AgentTool/built-in/planAgent.ts:L73-L91`
- plan mode 在命令侧切换权限上下文：`src/commands/plan/plan.tsx:L74-L82`

**设计思想**：  
把“行为约束”做成硬机制，prompt 负责对齐模型的意图与系统实际能力，避免“说一套做一套”。

### 5.2 工具描述也是 prompt 的一部分：成本需要治理

工具 schema/description 进入模型输入会消耗 tokens，因此 Tool 接口提供了延迟暴露机制：
- `shouldDefer/alwaysLoad`：`src/Tool.ts:L439-L449`

并且系统可以衡量 tool schema 成本：
- `src/utils/analyzeContext.ts:L234-L258`

---

## 6. Prompt Injection 防护：系统如何“硬化输入边界”

从源码可见的防护思路主要不是“花式拒绝模板”，而是：

- 通过系统段固定规则（system reminders）保持稳定前缀  
- 把敏感动作放到 Tool Runtime，并通过权限/沙箱/deny rules 约束  
- 将“工具输出”作为 observation，受 microcompact/预算治理，避免工具输出反向污染 prompt

关键定位：
- system reminders section：`src/constants/prompts.ts:L131-L134`
- tool 输出治理：`src/query.ts:L369-L427`

---

## 7. 设计思想（为什么 Claude Code 的 Prompt 强）

1) **模块化**：system prompt 不是单块文字，而是可组合 sections  
2) **可缓存**：显式 dynamic boundary，长期会话成本显著下降  
3) **与 runtime 对齐**：permissions/sandbox/工具裁剪是硬能力，prompt 负责解释与驱动  
4) **可调试**：/context 与 context 分析工具提供“模型视图”验证链路  
- `/context`：`src/commands/context/context.tsx:L18-L57`

---

## 8. 优势

- 成本与延迟稳定：cache boundary 提升命中率  
- 易扩展：新增 section 或模式不会破坏整体结构  
- 安全一致：prompt 约束与 runtime 约束互为验证

---

## 9. 局限

- dynamic 段容易被“无意变化”污染，导致 cache miss  
- prompt 复杂度提升，需要配套“快照与回放”机制帮助调试（部分能力已在 state 中体现）

---

## 10. 可优化点

1) 把 system prompt sections 的 hash、启用门控与动态段摘要写入 transcript，便于回放  
2) 将不同模式（plan/auto）拆成不同 cache 前缀，减少模式切换带来的 cache 失效  
3) 工具描述可分级摘要（short/long），并按工具热度渐进加载

