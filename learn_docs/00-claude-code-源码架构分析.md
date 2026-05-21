# Claude Code（src/）工业级源码架构分析（索引与拆分版）

本文基于本仓库 `src/` 目录源码进行“架构设计思想 + 调用链 + 数据流 + 工程权衡”的系统化拆解。为便于深度学习，已将内容按主题拆分为多份文档（每份都包含**相对路径 + 行号**的源码定位）。

- 仓库：`d:\AI_Programs\claude-code`
- 生成日期：2026-05-21
- 目标读者：希望从源码层面复刻/实现 AI Coding Agent Runtime 的工程师

---

## 0. 阅读路线（建议顺序）

1. 主循环（Agent Runtime）→ 2. 上下文治理（Context Runtime）→ 3. Tool/MCP（Tool Runtime）  
4. Prompt 工程（Prompt Runtime）→ 5. Code Agent（工程动作）→ 6. Planning（Planner/Executor）  
7. 工程化设计（可靠性/遥测/会话）→ 8. 性能优化（缓存/并发/预算）→ 9. 对比

---

## 1. 文档拆分目录

- [01-整体架构.md](./01-整体架构.md)
- [02-Agent-Loop-ReAct.md](./02-Agent-Loop-ReAct.md)
- [03-上下文管理机制.md](./03-上下文管理机制.md)
- [04-Tool-与-MCP-机制.md](./04-Tool-与-MCP-机制.md)
- [05-Prompt-Engineering.md](./05-Prompt-Engineering.md)
- [06-Code-Agent-实现.md](./06-Code-Agent-实现.md)
- [07-Planning-与-任务拆解.md](./07-Planning-与-任务拆解.md)
- [08-工程化设计.md](./08-工程化设计.md)
- [09-性能优化.md](./09-性能优化.md)
- [10-对比分析.md](./10-对比分析.md)
- [90-附录（关键流程与速查）.md](./90-附录（关键流程与速查）.md)

---

## 2. 一句话结论（Claude Code 为什么更像 Agent）

Claude Code 的核心差异来自 runtime，而不是“更会聊天”：

- 统一的 **Agent 主循环**（可流式 + 可多迭代）把一次采样扩展为可持续执行 trajectory  
- 工业级 **Tool Runtime** 统一权限、hooks、并发、落盘、UI 渲染与遥测  
- **上下文治理栈**（tool-result budget → microcompact → snip → autocompact）把上下文爆炸转为可控资源管理  
- **会话持久化与恢复**（transcript/flush/boundary/tombstone）支撑长任务跨时间续航  

---

## 3. 核心源码速查（全章通用）

| 主题 | 核心文件（相对路径） | 关键行号（示例） |
|---|---|---|
| 主循环（Agent Loop） | `src/query.ts` | `L241`（`queryLoop`）`L379`（tool-result budget）`L414`（microcompact）`L454`（autocompact）`L659`（callModel）`L1382`（runTools） |
| 会话/回合状态所有者（SDK/headless） | `src/QueryEngine.ts` | `L184`（class）`L209`（submitMessage）`L292`（system prompt parts）`L675`（进入 query） |
| Tool 抽象与上下文对象 | `src/Tool.ts` | `L158`（ToolUseContext）`L362`（Tool）`L757`（TOOL_DEFAULTS） |
| 工具编排（并发/串行批处理） | `src/services/tools/toolOrchestration.ts` | `L19`（runTools）`L91`（partitionToolCalls） |
| 微压缩（microcompact / cache editing） | `src/services/compact/microCompact.ts` | `L41`（COMPACTABLE_TOOLS）`L253`（microcompactMessages） |
| 自动摘要压缩（autocompact） | `src/services/compact/autoCompact.ts` | `L33`（effective window）`L93`（warning state）`L241`（autoCompactIfNeeded） |
| 工具结果落盘/裁剪 | `src/utils/toolResultStorage.ts` | `L55`（threshold）`L137`（persistToolResult）`L189`（buildLargeToolResultMessage） |
| Prompt 工程（缓存边界/模块化） | `src/constants/prompts.ts` | `L114`（SYSTEM_PROMPT_DYNAMIC_BOUNDARY）`L186`（System section）`L573`（插入 boundary） |
| REPL 驱动（interactive） | `src/screens/REPL.tsx` | `L2813`（buildEffectiveSystemPrompt）`L2825`（for await query）`L2901`（QueryGuard） |
| MCP Client（连接/鉴权/截断） | `src/services/mcp/client.ts` | `L152`（McpAuthError）`L193`（session expired）`L218`（desc cap） |
| Sandbox 适配（settings → sandbox runtime） | `src/utils/sandbox/sandbox-adapter.ts` | `L99`（path 规则）`L172`（convert config） |

