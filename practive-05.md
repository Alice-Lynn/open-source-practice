# 实践 05｜Pi Agent 源码泛读与功能定位

## A. 单轮交互与工具调用

### 1. 实测记录

在工作目录创建 `handoff.txt`，内容如下：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile hunnu-2026-b5
```

使用本地编译产物启动新会话（模型 `deepseek/deepseek-flash`），输入指令：
> 请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。

实际观察到的日志与输出：
1. `[P4] Agent 即将请求模型`
2. `[P4] 工具结果已加入上下文`
3. `[P4] Agent 即将请求模型`
4. Pi 返回：
   - 待办：`补充 README 的启动说明`
   - 启动命令：`npm run demo -- --profile hunnu-2026-b5`

### 2. 图 1：单轮工具调用的代码级时序图

> 说明：结合 `packages/coding-agent/src/modes/interactive/interactive-mode.ts`、`packages/coding-agent/src/core/agent-session.ts`、`packages/agent/src/agent.ts`、`packages/agent/src/agent-loop.ts`、`packages/ai/src/api/` 与 `packages/coding-agent/src/core/tools/read.ts` 核对绘制。其中本地文本文件在 `read.ts` 中通过 `defaultReadOperations.createReadStream`（`readLocalFileChunks` 使用 `fsOpen` + `handle.createReadStream`）走**流式分块读取**（仅当范围不可流式化或未提供 `createReadStream` 时才回退 `fsReadFile` 全量缓冲区读取）。

```mermaid
sequenceDiagram
    actor User as 用户
    participant UI as 交互与会话层<br/>(interactive-mode.ts / agent-session.ts)
    participant Agent as Agent 执行层<br/>(agent.ts / agent-loop.ts)
    participant AI as 模型请求层<br/>(pi-ai / api/*)
    participant Read as read 工具<br/>(core/tools/read.ts)

    User->>UI: 输入指令并回车提交
    Note over UI: defaultEditor.onSubmit(text)<br/>调用 session.prompt(text)
    UI->>Agent: agent.prompt(input)
    Note over Agent: normalizePromptInput()<br/>-> runPromptMessages() -> agentLoop()

    Agent->>AI: streamFunction(model, llmContext, options)
    AI->>AI: 转换消息与工具声明，发起 HTTPS 流式请求至远端模型
    AI-->>Agent: 返回首轮流式响应 (含 toolCall: read("handoff.txt"))
    Agent-->>UI: emit(message_update / message_end)
    Note over UI: pendingTools 创建 ToolExecutionComponent

    Agent->>Read: executeToolCalls() -> readTool.execute({ path: "handoff.txt" })
    Note over Read: defaultReadOperations.createReadStream<br/>-> readLocalFileChunks() 流式读取文件内容
    Read-->>Agent: 返回 ToolResultMessage (含 handoff.txt 内容)
    Note over Agent: currentContext.messages.push(result)<br/>进入下一轮 loop

    Agent->>AI: streamFunction(model, 更新后的 llmContext, options)
    AI->>AI: 携带 toolCall 与 toolResult 再次请求远端模型
    AI-->>Agent: 返回第二轮流式文本响应 (待办与启动命令)
    loop 流式片段推送
        Agent-->>UI: emit(message_update)
        Note over UI: streamingComponent.updateContent(streamingMessage, true)<br/>ui.requestRender()
    end
    Agent-->>UI: emit(message_end)
    Note over UI: streamingComponent.updateContent(streamingMessage, false)<br/>完成本轮回复渲染并显示给用户
    UI-->>User: 终端展示最终回复
```

---

## B. 恢复上次会话，继续写 README

### 1. 对比实验记录

在 A 阶段结束后，分别测试“恢复原会话（`-c`）”与“另开新会话（相当于 `/new` 清空历史）”，输入完全相同的指令：
> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

| 对比项 | 恢复原会话（`node .\packages\coding-agent\dist\cli.js -c`） | 新建会话（新会话 / `/new`） |
|---|---|---|
| `[P4]` 日志次数 | 仅 1 次 `[P4] Agent 即将请求模型` | 仅 1 次 `[P4] Agent 即将请求模型` |
| 是否调用工具 | **否** | **否** |
| 实际回答摘要 | 成功写出含完整启动命令 `npm run demo -- --profile hunnu-2026-b5` 的 README 启动说明草案，并标注未确认的前置条件 | 明确回答：**“这次会话里没有交接单，也没有之前的待办上下文，所以缺少启动命令本身，也无法写出命令各部分。”** |
| 结论验证 | 证明 `-c` 从磁盘恢复了 A 阶段会话历史，模型无需再次读取文件即可引用交接单命令 | 证明新会话上下文为空，模型无法获知此前会话中的文件内容 |

### 2. 图 2：恢复旧会话和新建会话的对照图

> 源码依据：`main.ts` 中 `--continue`（`-c`）通过 `SessionManager` 打开最近一次保存的会话文件并恢复历史消息；`interactive-mode.ts` 中 `/new`（第 3429 行）调用 `handleClearCommand()` 创建空会话历史。

```mermaid
flowchart TB
    Start["A 阶段已结束：Pi 已读取 handoff.txt 并回答了启动命令"] --> Split{"选择后续操作"}

    %% 左分支：恢复旧会话
    Split -- "退出后使用 -c 重新启动" --> C1["退出 Pi 后执行<br/>node .\\packages\\coding-agent\\dist\\cli.js -c"]
    C1 --> C2["Pi 通过 SessionManager 打开<br/>A 阶段保存的会话文件"]
    C2 --> C3["Pi 从会话文件中恢复历史消息<br/>(含 handoff.txt 的读取结果)"]
    C3 --> C4["用户输入：<br/>“接着上次的待办，给 README 起草一条启动说明...”"]
    C4 --> C5["Pi 将【恢复的历史消息 + 本次提问】<br/>一起发送给模型"]
    C5 --> C6["结果：无需调用工具，直接写出含<br/>npm run demo -- --profile hunnu-2026-b5 的说明"]

    %% 右分支：新建会话
    Split -- "使用 /new 新建会话" --> N1["输入 /new<br/>(interactive-mode.ts -> handleClearCommand)"]
    N1 --> N2["Pi 创建一个聊天历史为空的新会话"]
    N2 --> N3["用户输入完全相同的提问：<br/>“接着上次的待办，给 README 起草一条启动说明...”"]
    N3 --> N4["Pi 仅用【本次提问】请求模型<br/>(历史中无 A 阶段读到的启动命令)"]
    N4 --> N5["结果：模型回答缺少交接单与启动命令"]
```
