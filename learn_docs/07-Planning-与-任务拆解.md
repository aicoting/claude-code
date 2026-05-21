# 07｜Planning 与任务拆解：Plan Mode、只读 Planner、队列化执行

本章聚焦“如何把复杂任务拆开做，并且降低误操作风险”。Claude Code 不是只在 prompt 里说“先规划”，而是提供了**模式级（mode）与工具面（tool surface）**的硬隔离。

---

## 1. 模块职责

Planning Runtime 主要做三件事：

1) 提供 plan mode：切换权限策略与行为约束，让规划阶段“不改仓库”  
2) 提供只读 Planner（Plan Agent）：在强限制下输出可执行计划  
3) 提供队列化调度：支持多轮任务串联（now/next/later），减少交互阻塞

关键源码位置：
- plan 命令与模式切换：`src/commands/plan/plan.tsx:L74-L82`
- Plan Agent 定义与禁用工具面：`src/tools/AgentTool/built-in/planAgent.ts:L73-L91`
- 消息队列：`src/utils/messageQueueManager.ts:L40-L52`、`L123-L193`

---

## 2. 核心抽象

### 2.1 plan mode：权限模式（Policy Mode）

在 plan mode 下，系统将：

- 切换 permission context 的 mode  
- 对写类工具施加更严格限制（甚至完全禁用）  
- 通过 prompt + runtime 双层约束确保“规划阶段不产生副作用”  

关键定位：
- `handlePlanModeTransition`：`src/commands/plan/plan.tsx:L74`
- `applyPermissionUpdate` 设置 mode=plan：`src/commands/plan/plan.tsx:L77-L80`

### 2.2 Plan Agent：只读 Planner（工具面裁剪）

Plan Agent 的关键不在“写 prompt”，而在“禁能力”：

- `disallowedTools` 禁用 edit/write/agent 等写类与高风险工具  
- prompt 进一步强化：只能规划、不能更改文件  

关键定位：
- Plan Agent 的 system prompt 与约束：`src/tools/AgentTool/built-in/planAgent.ts:L21-L71`
- 禁用工具面列表：`src/tools/AgentTool/built-in/planAgent.ts:L73-L91`

**形象理解（工程隐喻）**：  
plan mode 类似“只读挂载（read-only mount）”：你可以查看、分析、生成计划，但不能写入文件系统。

### 2.3 message queue：让多轮任务“排队执行”

长任务中，经常出现：
- 用户下一步指令已确定，但当前一步还在跑  
- 系统提示/权限弹窗/工具结果会抢占交互

队列把输入组织为 now/next/later，避免互相打断：
- 队列概览：`src/utils/messageQueueManager.ts:L40-L52`
- enqueue/dequeue：`src/utils/messageQueueManager.ts:L123-L193`

---

## 3. 关键类/函数

- plan mode 切换：`src/commands/plan/plan.tsx:L74-L82`
- Plan Agent：`src/tools/AgentTool/built-in/planAgent.ts:L21-L91`
- 队列：`src/utils/messageQueueManager.ts:L40-L52`、`L123-L193`

---

## 4. 调用链（规划→执行）

典型流程：

1) 用户输入 `/plan <goal>`  
2) 系统进入 plan mode（权限模式切换）  
3) 调用 Plan Agent 输出计划（只读工具面）  
4) 用户确认后退出 plan mode 或切换回执行模式  
5) 进入正常 `queryLoop` 执行工具闭环

其中 2) 是硬边界，确保 3) 不会改仓库。

---

## 5. 数据流

### 5.1 计划的形态：从“对话内容”到“可持久工件”

在工业级 agent 中，计划应当具备：

- 可审计：后续能追溯为什么这样做  
- 可更新：执行过程中可以标记完成/失败/变更  
- 可在压缩后仍然存在：不被 autocompact 误丢  

Claude Code 的实现路径倾向于把计划写成文件工件（由 plans 工具链支持，命令侧做衔接），同时在 prompt 中也保留摘要式计划。

### 5.2 队列化与多轮：把“下一步”变成系统调度

队列使得：
- 一次复杂会话可以串行执行多个子任务  
- 系统事件与用户输入不会互相饿死  

---

## 6. 设计思想（为什么要做“模式级”规划）

### 6.1 规划阶段的最大风险是“误改”

很多 agent 失败不是因为不会规划，而是因为规划时就开始改代码，造成：
- 误操作不可逆  
- 计划与执行纠缠  
- 安全/合规风险上升

Plan mode 用 runtime 约束直接消除这一类风险。

### 6.2 Planner/Executor 分离提升可控性

- Planner（Plan Agent）擅长：列步骤、明确依赖、定义验收标准  
- Executor（正常模式工具面）擅长：跑命令、改文件、验证修复  

用工具面裁剪把角色区分开，系统可控性显著提升。

---

## 7. 优势

- 规划阶段安全：只读工具面，降低误改概率  
- 计划更可审计：模式切换本身就是一个明确事件  
- 长任务更顺畅：队列化减少交互阻塞  

---

## 8. 局限

- 计划与执行一致性仍可能漂移（执行中情况变化、计划未更新）  
- 多模式切换需要更强的 UI/可观测性支撑，否则用户感知成本上升  

---

## 9. 可优化点

1) 计划结构化（JSON/YAML）+ 工具强制维护执行状态（完成/阻塞/风险）  
2) 引入“计划-执行一致性校验”：每个执行步骤完成后自动对照计划并更新  
3) 支持“分支计划”（Plan A/B）与自动回滚策略（当验证失败时切换路径）

---

## Mermaid：规划与执行的模式隔离

```mermaid
flowchart TB
  U["User"] --> P["/plan command\nplan.tsx:L74-L82"]
  P --> Mode["permission mode = plan"]
  Mode --> Planner["Plan Agent\nplanAgent.ts:L21-L91\n(disallowedTools)"]
  Planner --> PlanOut["Plan artifact\n(text/file)"]
  PlanOut --> ExecMode["switch to execute mode"]
  ExecMode --> Loop["queryLoop\nquery.ts:L241"]
  Loop --> Tools["tool_use -> runTools"]
```

