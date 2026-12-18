# 实践 06｜Pi Agent 已有功能分析与小组需求设计

> **提案方向**：为课程版 Pi Agent 增加 **会话 Markdown 导出能力**（支持 `/export <path>.md` 与 CLI `--export <session.jsonl> <output>.md`），解决现有 `/export` 仅支持 HTML / JSONL、导出 `.md` 文件时静默写入 HTML 源码的问题。
>
> **所属小组**：第 10 组（`https://github.com/aaa-course-project`）  
> **小组代码仓库**：`https://github.com/aaa-course-project/pi-hunnu-2026`（`main` 分支）  
> **基线提交号（`git rev-parse HEAD`）**：`c3cc91632d0a1950fb122605b190233f2aa0006e`  
> **个人同步与贡献说明**：本人（曾志强，`Alice-Lynn`）负责运行课程版 Pi 基线并实测 `/export` 与 `--export` 现状、核对源码与文档差异、起草小组需求分析文档与三条可操作验收条件，并规划实践 07 的 4 人协作拆分方案。

---

## 一、原版运行与现状分析

### 1. 基线环境与已有能力核对

在小组仓库根目录 `C:\Users\Lenovo\.gemini\antigravity\scratch\pi-hunnu-2026` 中，通过实践 03 的方式构建并运行课程版 Pi（`node .\packages\coding-agent\dist\cli.js`），核对文档与源码后确认现有导出/复制相关能力如下：

- **官方文档**：`packages/coding-agent/docs/slash-commands.md` 第 33–42 行仅列出 `/copy`（复制最后一条助手回复）、`/export [path]`（导出为 HTML 或 JSONL）、`/share`（上传会话并生成查看链接）。
- **CLI 帮助输出**（`node .\packages\coding-agent\dist\cli.js --help`）：
  ```text
  --export <file> [output]       Export session file to HTML and exit
  ```
- **源码实现**：`packages/coding-agent/src/modes/interactive/interactive-mode.ts` 第 6708–6720 行 `handleExportCommand` 仅判断 `outputPath?.endsWith(".jsonl")`，其余所有后缀（包括 `.md`）均直接进入 `this.session.exportToHtml(...)` 分支；`packages/coding-agent/src/main.ts` 第 688–698 行处理 `--export` 时也无条件调用 `exportFromFile(...)` 导出 HTML。

### 2. 现状分析表

围绕 **“使用 Pi 完成课程实验或日常排障后，将完整对话与工具调用记录整理为 Markdown 报告/GitHub Issue”** 这一真实场景，实测原版行为如下：

| 用户想完成什么 | 原版如何操作，实际结果是什么 | 哪些需求还无法完成，遇到了什么问题 |
|---|---|---|
| 将当前或历史会话导出为 `.md` 文件，直接嵌入课程报告、README 或 GitHub Issue | 1. 交互模式执行 `/export report.md`；<br>2. 或 CLI 执行：<br>`node .\packages\coding-agent\dist\cli.js --export <session.jsonl> test-export.md`<br>**实测输出**：命令退出码为 `0`，提示 `Exported to: ...test-export.md`；但打开文件后发现体积达 `332,020` 字节（约 324 KB），开头为 `<!DOCTYPE html><html lang="en">...`，内容实际上是内嵌样式与脚本的完整 HTML 页面。 | 1. 原版不支持导出 Markdown 格式；<br>2. 指定 `.md` 后缀时不会报错也不会转换，而是**静默写入 HTML 源码**，导致文件后缀与实际格式不符，无法作为 Markdown 直接阅读、编辑或粘贴到 GitHub Issue / PR 中。 |
| 导出原始会话数据后再自行整理成文档 | 交互模式执行 `/export session.jsonl`。<br>**实测输出**：导出原始 JSONL 文件，每行是嵌套 JSON（含 `type`、`timestamp`、`content`、`usage`、`toolCall` 等字段）。 | JSONL 面向机器存储与导入（`/import`），人工阅读和二次整理成本高，无法直接作为项目记录或实验报告使用。 |
| 只快速复制对话结果用于文档 | 交互模式执行 `/copy`。<br>**实测输出**：仅将**最后一条**助手回复复制到系统剪贴板。 | 无法保留多轮上下文、用户输入指令以及中间的 `read` / `bash` 等工具调用记录，仍需手动逐条整理。 |
| 分享完整会话给同学或评审人 | 交互模式执行 `/share`。<br>**实测输出**：将 HTML 会话上传到外部托管服务（Radius artifact / GitHub Gist）并返回在线链接。 | 依赖外部网络与账号认证，且生成的是在线页面链接而非本地可版本控制的 `.md` 文件，不适合直接提交到 Git 仓库归档。 |

**结论**：核对命令、文档与源码后，课程版 Pi 尚无“将本地会话导出为结构化 Markdown 文档”的等价能力，且对 `.md` 路径存在静默导出 HTML 的体验缺陷。

---

## 二、小组需求定义

### 1. 目标用户与使用场景

- **目标用户**：使用 Pi Agent 进行开源课程实验、代码阅读、问题排查或团队协作开发的学生与开发者。
- **核心场景**：用户在终端通过 Pi 完成若干轮提问与工具调用后，需要将本次会话整理为清晰、轻量、可二次编辑的 Markdown 记录，用于：
  - 提交课程实践报告或 GitHub Issue / PR 复现证据；
  - 沉淀项目排障日志、交接记录或技术笔记并随仓库做 Git 版本管理。

### 2. 触发方式与用户可见结果

1. **交互模式触发**：
   - 用户输入 `/export <路径>.md`（例如 `/export notes/debug-session.md` 或 `/export report.md`）。
   - 系统根据 `.md` / `.markdown` 后缀自动选择 Markdown 导出器，在终端状态栏显示：`Session exported to: <绝对路径>`。
2. **命令行非交互触发**：
   - 用户执行 `node .\packages\coding-agent\dist\cli.js --export <session.jsonl> <output>.md`。
   - 系统离线解析指定 `.jsonl` 会话文件并生成 Markdown，退出码 `0`，终端输出：`Exported to: <输出路径>`。
3. **生成的 Markdown 文件结构**：
   - **会话头信息**：会话名称（如有）、会话 ID、工作目录、导出时间、模型与消息统计（用户消息数、助手消息数、工具调用数）。
   - **按时间顺序排列的对话正文**：
     - 用户消息（`## User`）与助手回复（`## Assistant`）清晰分段；
     - 工具调用与结果使用折叠块（`<details><summary>Tool: read (...)</summary>...</details>`）或代码块呈现，避免长输出淹没正文；
     - 正确处理消息中已有的三反引号代码块（使用更长的围栏避免 Markdown 渲染错位）。
   - **安全提示注释**：在文件头部或说明中提醒导出前检查敏感信息（与 `slash-commands.md` 原有安全提示一致）。

### 3. 本次交付范围

- **包含（In Scope）**：
  - 交互模式 `/export <path>.md`（及 `.markdown`）导出当前会话分支为 Markdown；
  - CLI `--export <session.jsonl> <output>.md` 离线导出历史会话为 Markdown；
  - 更新 `/export` 命令描述与 `--help`、`docs/slash-commands.md` 文档；
  - 配套自动化单元测试与手工验收记录。
- **不包含（Out of Scope）**：
  - 不改变现有 `.html`（默认）与 `.jsonl` 导出的格式与行为；
  - 不新增 PDF / Word 导出、云端自动上传或复杂脱敏引擎（后续可作为独立迭代）。

---

## 三、初步实现思路与实践 07 分工规划

### 1. 技术方案选型：扩展接口 vs 小范围修改核心功能

| 方案 | 实现方式 | 优点 | 局限 |
|---|---|---|---|
| 方案 A：Pi 扩展接口 | 通过 `pi.registerCommand("export-md", ...)` 编写独立扩展 | 与核心代码零耦合，适合纯新增命令 | 1. 无法修复 `/export report.md` 静默写出 HTML 的问题；<br>2. CLI 离线 `--export session.jsonl out.md` 无法复用；<br>3. 用户需额外配置加载扩展。 |
| **方案 B：小范围修改现有导出模块（采用）** | 新增独立模块 `packages/coding-agent/src/core/export-markdown/index.ts`，在 `AgentSession`、`interactive-mode.ts`、`main.ts`、`slash-commands.ts` 中增加 `.md` / `.markdown` 分支 | 1. 与现有 `export-html/`、`exportToJsonl()` 架构完全对齐；<br>2. 同时覆盖交互模式 `/export` 与 CLI `--export`；<br>3. 直接消除 `.md` 路径写出 HTML 的隐患；<br>4. 改动集中在少数文件，便于模块拆解与交叉评审。 | 需修改少量核心入口文件，回归测试时需确认 `.html` 与 `.jsonl` 导出不受影响。 |

**采用方案 B**，核心代码布局如下：

1. **新增核心序列化模块** `packages/coding-agent/src/core/export-markdown/index.ts`：
   - 导出 `formatSessionAsMarkdown(entries, metadata)`（纯函数，便于单元测试）与 `exportSessionToMarkdown(sessionManager, outputPath)`、`exportMarkdownFromFile(inputFile, outputPath)`。
2. **会话层接入** `packages/coding-agent/src/core/agent-session.ts`：
   - 在 `exportToHtml` / `exportToJsonl` 附近新增 `exportToMarkdown(outputPath?: string): string`。
3. **交互模式与 CLI 路由接入**：
   - `packages/coding-agent/src/modes/interactive/interactive-mode.ts`（`handleExportCommand`）：当 `outputPath` 以 `.md` 或 `.markdown` 结尾时调用 `this.session.exportToMarkdown(outputPath)`；
   - `packages/coding-agent/src/main.ts`（`parsed.export` 处理处）：当 `outputPath` 以 `.md` 或 `.markdown` 结尾时调用 `exportMarkdownFromFile`；
   - `packages/coding-agent/src/core/slash-commands.ts` 与 `packages/coding-agent/src/cli/args.ts`：补充 `.md` 导出说明。

### 2. 面向实践 07 的小组任务拆分建议

结合实践 07 的 GitHub Projects 看板与“每人至少 1 个可追溯任务 Issue + PR + 组员交叉评审”规则，建议将本需求拆分为 4 个独立任务 Issue：

| 建议任务 Issue 标题 | 负责内容 | 主要交付物 |
|---|---|---|
| `实践课7：[任务] 实现会话转 Markdown 核心格式化模块` | 编写 `export-markdown/index.ts`：解析会话条目、渲染元数据头、用户/助手消息、工具调用折叠块及嵌套代码块转义 | 核心模块代码 PR |
| `实践课7：[任务] 接入 /export 与 CLI --export 的 Markdown 导出路由` | 在 `agent-session.ts`、`interactive-mode.ts`、`main.ts`、`slash-commands.ts`、`args.ts` 中接入 `.md`/`.markdown` 分支与帮助文案 | 路由集成 PR |
| `实践课7：[任务] 补充 Markdown 导出单元测试与边界用例验证` | 编写覆盖正常会话、空会话、含工具调用/嵌套代码块会话及非法输出路径的测试用例，并在本地运行验证 | 测试代码 PR 与测试运行记录 |
| `实践课7：[任务] 更新命令文档并完成功能端到端验收` | 更新 `docs/slash-commands.md`，按本文第四节的三条验收条件执行端到端实测、记录输入输出并参与 PR 交叉评审 | 文档更新 PR 与验收记录 |

---

## 四、可操作的验收条件

以下三条验收条件分别覆盖 **正常使用**、**边界情况** 和 **已有功能回归**，每条均可在本地源码编译后直接复现检查：

### 1. 正常使用（Normal Case）

- **操作 / 输入**：
  1. 启动本地编译后的 Pi（`node .\packages\coding-agent\dist\cli.js`），完成至少 1 轮包含 `read` 工具调用的对话（例如读取 `handoff.txt`）；
  2. 在交互模式输入 `/export demo-report.md`；
  3. 退出后，再对同一份 `.jsonl` 会话文件执行 CLI 命令：`node .\packages\coding-agent\dist\cli.js --export <session.jsonl> demo-cli.md`。
- **预期结果**：
  - 交互模式状态栏提示 `Session exported to: ...demo-report.md`，CLI 退出码为 `0` 并输出 `Exported to: ...demo-cli.md`；
  - 生成的 `demo-report.md` 与 `demo-cli.md` 均为合法 Markdown（开头**不含** `<!DOCTYPE html>`），包含会话元数据、用户输入、助手回复以及 `read` 工具调用与结果块，在 GitHub / Markdown 预览器中可正常渲染。

### 2. 边界情况（Edge Case）

- **操作 / 输入**：
  1. **空会话导出**：启动新会话后不发送任何消息（或执行 `/new` 后），立即输入 `/export empty-session.md`；
  2. **特殊内容与非法路径**：
     - 对包含三反引号代码块（```` ``` ````）的回复执行 `/export fenced.md`；
     - 对不存在父目录或非法路径执行 `/export /nonexistent_dir_xyz/out.md`（Windows 下可用不存在驱动器如 `Z:\nonexistent\out.md`）。
- **预期结果**：
  - 空会话不会崩溃，能正常生成带会话头信息及“暂无消息（0 条）”提示的 `empty-session.md`；
  - 包含三反引号的消息导出后围栏不会提前闭合，Markdown 结构完整；
  - 路径不可写时，程序捕获异常并在交互界面显示清晰错误提示（`Failed to export session: ...`），CLI 返回非 `0` 退出码，不产生未捕获异常堆栈崩溃。

### 3. 相关已有功能的回归（Regression Case）

- **操作 / 输入**：
  1. 在包含多轮对话的会话中执行不带参数的 `/export`；
  2. 执行 `/export regression.html`；
  3. 执行 `/export regression.jsonl`；
  4. 执行 CLI 命令 `node .\packages\coding-agent\dist\cli.js --export <session.jsonl> regression-cli.html`。
- **预期结果**：
  - `/export`（无参数）与 `/export regression.html`、CLI `--export ... regression-cli.html` 仍正常生成完整的 HTML 会话文件（以 `<!DOCTYPE html>` 开头），可在浏览器中正常打开；
  - `/export regression.jsonl` 仍正常生成每行合法的 JSONL 会话文件，且可被 `/import regression.jsonl` 重新导入；
  - 未影响 `/copy`、`/share`、`/session` 等相邻斜杠命令的原有行为。
