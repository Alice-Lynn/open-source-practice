# 实践课 4：Pi Agent 的模型调用与运行流程

## 一、源码修改（日志插桩）

在 `packages/agent/src/agent-loop.ts` 中插入两处 `[P4]` 调试日志（以下行号与仓库实际代码一致）：

1. **工具结果加入上下文后**（原第 284 行 `currentContext.messages.push(result);` 下方）：

```ts
for (const result of toolResults) {
	currentContext.messages.push(result);
	console.error("[P4] 工具结果已加入上下文"); // 新增
	newMessages.push(result);
}
```

2. **模型调用前**（原第 412 行 `const response = await streamFunction(...)` 上方）：

```ts
console.error("[P4] Agent 即将请求模型"); // 新增
const response = await streamFunction(config.model, llmContext, {
```

![agent-loop.ts 代码修改差异 S1 & S2](assets/p4-s1-s2-diff.png)

---

## 二、重新编译与启动验证

在仓库根目录执行 `npm run build` 重新编译，退出码为 `0`，成功生成 `packages\coding-agent\dist\bundle (84 files, 9.4 MiB)` 与 `packages\coding-agent\dist\cli.js`。随后通过 `node .\packages\coding-agent\dist\cli.js` 启动本地编译产物。

![重新编译与产物验证 S3](assets/p3-s5-build.png)

---

## 三、两次会话对比实验

在项目根目录创建 `practice4.txt`，写入实验代号 `HUNNU-OSS-2026-ALPHA-04`。使用同一模型（`deepseek/deepseek-flash`）分别运行会话 A 与会话 B：

### 1. 会话 A：直接问答

- **输入指令**：`请直接用一句话解释什么是 Git 分支。`
- **是否调用工具**：否。
- **按顺序出现的 `[P4]` 日志**：
  1. `[P4] Agent 即将请求模型`
- **模型调用轮数**：**1 轮**。
- **最终回复**：
  > Git 分支是指向某次提交的可移动指针，让你能从中分出一条独立的开发线，互不影响地修改代码，之后再合并回来。

![会话 A 运行与日志 S5](assets/p4-s5-session-a.png)

### 2. 会话 B：读取文件

- **输入指令**：`请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。`
- **是否调用工具**：是（调用了 `read` 工具读取 `practice4.txt`）。
- **按顺序出现的 `[P4]` 日志**：
  1. `[P4] Agent 即将请求模型`
  2. `[P4] 工具结果已加入上下文`
  3. `[P4] Agent 即将请求模型`
- **模型调用轮数**：**2 轮**。
- **最终回复**：
  > 文件 `practice4.txt` 内容只有一行，实验代号为：
  > **HUNNU-OSS-2026-ALPHA-04**

![会话 B 运行与日志 S6](assets/p4-s6-session-b.png)

---

## 四、运行流程分析与架构简图

### 1. 结合会话 B 日志回答

- **谁实际读了文件？**
  不是远程大模型直接读取本地磁盘，而是本地 `coding-agent` 中的 **`read` 工具**（由 `agent-loop.ts` 中的 `executeToolCalls` 调度执行 `packages/coding-agent/src/core/tools/read.ts`）实际打开并读取了 `practice4.txt`。
- **下一轮模型请求多带了什么？**
  在第一轮模型返回 `toolCall`（请求调用 `read`）且本地执行完工具后，`agent-loop.ts` 将包含 `HUNNU-OSS-2026-ALPHA-04` 文件内容的 `ToolResultMessage`（以及第一轮模型的 `AssistantMessage`）写入 `currentContext.messages`。因此**第二轮请求模型时，上下文中多带了第一轮的 `toolCall` 助手消息和对应的 `toolResult` 工具执行结果消息**，模型据此得出最终答案。

### 2. 模块协作简图

```mermaid
flowchart LR
    U["用户终端输入/输出"] --> CA["coding-agent<br/>(CLI / AgentSession / read 工具)"]
    CA --> AG["agent<br/>(Agent / agent-loop.ts)"]
    AG --> AI["ai<br/>(streamFunction / 统一模型接口)"]
    AI --> LLM["远程模型服务<br/>(DeepSeek API)"]
    AG -- "本地执行 read 工具" --> CA
```
