# 06｜Code Agent 实现：文件读写、Diff/审计、检索、诊断与错误恢复

本章从“能把事做成”的角度解释 Claude Code 的 Code Agent：  
它的强点不是“写代码更像人”，而是把软件工程活动（读、搜、改、验、回滚、复盘）做成**可执行、可审计、可恢复**的工具化闭环。

---

## 1. 模块职责

Code Agent 需要完成的不是生成文本，而是：

- 可靠定位：在大型仓库中找到需要修改的点（证据链：grep/glob/read/diagnostics）
- 安全修改：多文件改动可控，可审计，避免误改
- 快速验证：运行构建/检查/测试，基于失败证据迭代修复
- 失败恢复：工具失败、命令失败、模型输出截断，都能回到 loop 继续推进

关键链路：
- 工具闭环：`src/query.ts:L659-L707`（模型输出）→ `src/query.ts:L1380-L1409`（runTools）→ 回灌继续

---

## 2. 核心抽象

### 2.1 “证据 = tool_result”，而不是模型记忆

Claude Code 通过工具获取事实，并将事实作为 `tool_result` 写入消息轨迹，成为下一轮决策的输入。

这解决了两类典型问题：
- 模型幻觉：事实来自工具输出，而不是模型猜测  
- 长任务遗忘：事实可落盘/压缩/复读，不依赖模型短期记忆  

相关治理：
- tool-result budget：`src/query.ts:L369-L395`
- 落盘：`src/utils/toolResultStorage.ts:L137-L199`

### 2.2 “改代码”不是自由写文件，而是受控的工具动作

写操作必须经过：

- 输入校验（路径、安全、内容约束）
- 权限裁决（plan mode / deny rules / allow list）
- 审计与可视化（diff、文件更新通知）

---

## 3. 关键类/函数（以 FileEditTool 为例）

### 3.1 FileEditTool 的抽象与边界

FileEditTool 将“修改文件”抽象为一个 ToolDef，并构造 Tool：
- buildTool 入口：`src/tools/FileEditTool/FileEditTool.ts:L86-L137`

其设计目的通常包含：
- 把编辑行为做成可审计的操作（输入→变更→结果）
- 把路径处理、权限校验、安全规则集中在工具层

### 3.2 安全细节示例：UNC 路径防 NTLM 泄露

FileEditTool 对 UNC path 做显式处理，避免在 Windows 上触发不必要的网络认证/泄露风险：
- `src/tools/FileEditTool/FileEditTool.ts:L176-L180`

这种细节体现 Claude Code 的工程哲学：**默认不信任外部环境与输入路径**。

### 3.3 权限匹配：preparePermissionMatcher

FileEditTool 会准备权限匹配器，配合 permission context 做裁决：
- `src/tools/FileEditTool/FileEditTool.ts:L122-L124`

---

## 4. 调用链（读-想-改-验的闭环如何落到 runtime）

### 4.1 典型闭环

1) 检索定位（glob/grep/read）  
2) 产生修改（FileEditTool/FileWriteTool 等）  
3) 验证（BashTool 运行构建/测试/诊断）  
4) 失败则继续迭代（新的证据回灌）

### 4.2 统一执行入口：queryLoop 的 tool_use 阶段

- tool_use 执行入口：`src/query.ts:L1380-L1409`
- 工具编排：`src/services/tools/toolOrchestration.ts:L19-L82`

### 4.3 输出治理：避免“证据本身把上下文撑爆”

检索/读取常产出大输出，必须治理：
- tool-result budget：`src/query.ts:L369-L395`
- microcompact：`src/query.ts:L412-L427`
- compactable tools：`src/services/compact/microCompact.ts:L41-L50`

---

## 5. 数据流：从仓库事实到模型决策

### 5.1 事实获取

仓库事实来自工具：
- 文件内容（Read）
- 检索结果（Grep/Glob）
- 诊断（LSP/IDE diagnostics）
- 命令输出（build/test）

### 5.2 事实进入上下文

工具输出会进入 messages，但可能被：
- 落盘替换（大结果）  
- microcompact 清理（低价值、可再生）  
- autocompact 摘要化（历史过长）  

关键定位：
- `src/query.ts:L369-L536`

---

## 6. 设计思想（为什么 Claude Code 比“普通补全”更强）

### 6.1 把软件工程流程做成 runtime，而不是 prompt 里“让模型记住”

许多工具型 Copilot 假设模型会自己执行：
- 先找文件 → 再改 → 再验证  

Claude Code 的策略是：
- 把每一步都变成明确的 tool_use/tool_result，并把控制流写入 runtime（`queryLoop`）。  

这意味着：即使模型短期注意力波动，系统仍能通过证据回灌把它拉回“工程正确性”。

### 6.2 “证据可回放、行为可审计”是工程场景的硬要求

工具输出与变更操作进入 transcript/消息轨迹，使得：
- 调试可复现（知道当时看到了什么证据）
- 责任可追溯（改了哪些文件、在什么权限下）

---

## 7. 优势

- 强证据链：工具输出进入消息轨迹，减少幻觉  
- 强治理：大结果落盘、microcompact、预算控制保证长任务续航  
- 强安全：路径与权限细节防护到位（例如 UNC）  

---

## 8. 局限

- 大规模重构若主要依赖“字符串替换编辑”，在复杂 AST 变更上可能不如 AST-aware patch 稳健  
- 工具输出治理策略需要长期打磨，否则可能清理掉后续需要的关键信息  

---

## 9. 可优化点

1) AST-aware patch 作为可选高阶工具（默认仍使用可审计的字符串编辑）  
2) 对检索/诊断证据引入结构化引用（evidence id + hash + persisted path），降低重复 tokens  
3) 将“验证步骤”结构化：每次修改后自动触发轻量诊断或特定脚本，形成 TDD 风格闭环

---

## Mermaid：Code Agent 闭环（读→改→验→修）

```mermaid
flowchart TB
  U["User goal"] --> Q["queryLoop\nsrc/query.ts:L241"]
  Q --> M["callModel\nL659-L707"]
  M --> TU["tool_use\n(search/read/edit/test)"]
  TU --> RT["runTools\nL1380-L1409"]
  RT --> TR["tool_result\n(evidence/diff/log)"]
  TR --> Gov["Context governance\nL369-L536"]
  Gov --> M
  M --> Done["final answer / patch set"]
```

