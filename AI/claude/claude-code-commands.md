# Claude Code 常用命令与使用说明

本文整理了 Anthropic 官方终端编程助手 **Claude Code** 的常用 CLI 启动命令、交互式斜杠命令（Slash Commands）、输入前缀、快捷键以及自定义命令用法，便于日常速查。

---

## 一、终端 CLI 命令（在系统终端中执行）

### 1. 基础启动与会话恢复

| 命令 | 说明 | 示例 |
| :--- | :--- | :--- |
| `claude` | 在当前目录启动交互式会话 | `claude` |
| `claude "问题或任务"` | 启动交互式会话并直接发送初始提示词 | `claude "解释一下这个项目的目录结构"` |
| `claude -p "问题"` | 非交互（Headless / Print）模式：执行单次查询并输出结果后直接退出，适合脚本和 CI | `claude -p "总结最近一次 git diff"` |
| `claude -c` | 继续当前目录最近一次会话（`--continue`） | `claude -c` |
| `claude -r [会话ID/名称]` | 恢复指定的历史会话，不传参数时弹出选择列表（`--resume`） | `claude -r` |
| `claude update` | 将 Claude Code 更新至最新版本 | `claude update` |
| `claude doctor` | 检查安装状态、认证配置、依赖环境与潜在问题 | `claude doctor` |
| `claude auth` | 管理账号登录、登出与认证状态 | `claude auth login` |
| `claude mcp` | 通过命令行添加、查看或移除 MCP（Model Context Protocol）服务器 | `claude mcp list` |

### 2. 常用 CLI 启动参数

| 参数 | 说明 | 示例 |
| :--- | :--- | :--- |
| `--model <name>` | 指定本次会话使用的模型（如 `sonnet`、`opus` 等） | `claude --model opus` |
| `--permission-mode <mode>` | 指定工具执行权限模式（如 `plan`、`acceptEdits`、`default` 等） | `claude --permission-mode plan` |
| `--add-dir <path>` | 启动时额外授权访问其他工作目录 | `claude --add-dir ../shared-lib` |
| `--output-format <fmt>` | 配合 `-p` 使用，指定输出格式（`text`、`json`、`stream-json`） | `claude -p "检查语法" --output-format json` |
| `--dangerously-skip-permissions` | 跳过所有工具权限确认（**高风险**，仅建议在隔离容器/沙箱中使用） | `claude --dangerously-skip-permissions` |

> **提示**：Claude Code 也支持管道输入，例如：
>
> ```bash
> git diff | claude -p "帮我做一次 Code Review，重点关注潜在 Bug"
> ```

---

## 二、交互式斜杠命令（在 Claude Code 会话内输入 `/`）

### 1. 会话与上下文管理

| 命令 | 别名 | 说明 |
| :--- | :--- | :--- |
| `/clear` | `/reset`、`/new` | 清空当前对话历史与上下文，彻底开启新任务（切换不相关需求时推荐使用） |
| `/compact [关注重点]` | — | 压缩并总结当前对话历史以释放上下文窗口；可附加保留重点，例如 `/compact 保留鉴权排查结论` |
| `/context [all]` | — | 可视化查看当前上下文窗口的 Token 占用分布 |
| `/resume` | — | 打开历史会话列表，快速切换或恢复之前的会话 |
| `/branch` | `/fork` | 从当前对话节点分叉出一个独立的新会话分支，方便尝试不同方案 |
| `/rewind` | — | 回滚代码修改和/或对话记录到先前的检查点 |
| `/btw <问题>` | — | 临时提出一个旁支问题，不污染主对话历史上下文 |
| `/exit` | `/quit` | 退出当前 Claude Code 交互式会话 |

### 2. 项目记忆、权限与环境配置

| 命令 | 别名 | 说明 |
| :--- | :--- | :--- |
| `/init` | — | 扫描当前仓库结构，自动生成项目级 `CLAUDE.md` 说明文件 |
| `/memory` | — | 查看或编辑项目记忆（`CLAUDE.md`）与自动记忆配置 |
| `/add-dir <path>` | — | 在当前会话中动态追加可访问的外部目录 |
| `/permissions` | `/allowed-tools` | 查看、添加或修改工具执行权限规则（如白名单命令、文件编辑权限） |
| `/mcp` | — | 管理与查看已连接的 MCP 服务器及其提供的工具 |
| `/config` | `/settings` | 打开交互式设置面板（主题、默认行为、通知等） |
| `/hooks` | — | 查看与管理生命周期钩子（Hooks）配置 |
| `/status` | — | 查看当前会话状态、模型、账号与版本信息 |
| `/doctor` | — | 在会话内运行环境与配置诊断 |

### 3. 模型、模式与开发工作流

| 命令 | 说明 |
| :--- | :--- |
| `/model [model]` | 会话中途切换底层模型（不丢失上下文），也可设为默认模型 |
| `/effort [level]` | 调整模型推理深度/思考强度（如低/中/高/最大或自动） |
| `/plan [描述]` | 进入 **Plan Mode（规划模式）**：先只读分析代码并给出方案，不直接改文件 |
| `/review` / `/code-review` | 对当前 Git 变更或 PR 进行代码审查，排查 Bug、风格与安全问题 |
| `/diff` | 打开交互式 Diff 视图，检查当前未提交的修改 |
| `/batch <任务>` | 将大型任务拆分为多个独立子单元，在隔离的 git worktree 中并行处理 |
| `/loop [间隔] [提示词]` | 按设定时间间隔定时重复触发提示词（例如轮询部署状态或测试结果） |
| `/cost` | 查看当前会话的 Token 消耗与费用统计 |
| `/help` | 查看内置帮助文档与所有可用斜杠命令列表 |

---

## 三、常用输入前缀

在 Claude Code 输入框中，以特定符号开头可触发快捷能力：

| 前缀 | 名称 | 说明与示例 |
| :--- | :--- | :--- |
| `/` | 斜杠命令 | 触发内置命令或自定义 Skill，如 `/compact`、`/model` |
| `!` | Bash 直连模式 | 直接执行本地终端命令并将输出结果注入当前上下文，如 `!git status`、`!pytest` |
| `@` | 文件/目录引用 | 触发路径自动补全，精准把指定文件或目录内容引入提示词，如 `重构 @src/auth.py` |

---

## 四、常用快捷键

| 快捷键 | 功能说明 |
| :--- | :--- |
| `Shift + Tab` | 循环切换权限/工作模式（如普通模式、自动接受编辑、Plan Mode 规划模式） |
| `Esc` | 中断当前模型生成或工具执行 |
| `Esc` `Esc`（连按两次） | 打开回滚（Rewind）菜单，回退之前的对话或代码更改 |
| `Ctrl + C` | 取消当前输入，或强制中止正在执行的响应/命令 |
| `Ctrl + R` | 反向搜索历史输入记录 |
| `Ctrl + G` | 在默认外部文本编辑器中打开并编辑当前多行提示词 |
| `Ctrl + L` | 清空终端屏幕显示（不会清除会话上下文历史） |
| `Ctrl + B` | 将当前正在运行的耗时任务转入后台执行 |
| `Ctrl + S` | 暂存（Stash）当前正在输入的草稿 |
| `Ctrl + D` | 退出当前会话 |

---

## 五、自定义命令（Skills）

除了内置命令，Claude Code 支持通过 Markdown 文件自定义专属斜杠命令：

- **项目级目录**：`.claude/skills/<命令名>/SKILL.md`（仅当前仓库生效，可随 Git 分享给团队）
- **用户级目录**：`~/.claude/skills/<命令名>/SKILL.md`（对当前机器所有项目生效）

创建后，在会话中输入 `/<命令名>` 即可调用，并可在模板中使用 `$ARGUMENTS` 接收传入的参数。

---

## 六、高频实战工作流速查

1. **新接手一个项目**：
   `claude` → `/init`（生成 `CLAUDE.md`）→ 开始提问或拆解需求。
2. **复杂需求先设计再动手**：
   按 `Shift + Tab` 切到 **Plan Mode**（或输入 `/plan`）→ 确认方案 → 切回执行模式自动改代码。
3. **长会话降本增效**：
   上下文快满时用 `/compact 保留当前排查结论`；完全切换新任务时用 `/clear` 清空历史。
4. **提交前自查**：
   使用 `/diff` 预览变更 → 使用 `/review` 检查潜在风险 → 满意后再提交 Git。
