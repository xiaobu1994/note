# Google Antigravity (`agy`) 常用命令与使用说明

本文整理了 **Google Antigravity CLI（`agy`）** 的常用终端子命令、启动参数、交互式斜杠命令（Slash Commands）、快捷键及自定义配置路径，便于日常速查。

---

## 一、终端 CLI 命令（在系统终端中执行）

### 1. 基础启动与会话管理

| 命令 | 说明 | 示例 |
| :--- | :--- | :--- |
| `agy` | 在当前目录启动 Antigravity 交互式终端界面（TUI） | `agy` |
| `agy -i "任务"` | 发送初始提示词并进入交互式会话（`--prompt-interactive`） | `agy -i "分析当前仓库结构"` |
| `agy -p "问题"` | 非交互（Print）模式：执行单次查询并输出结果后退出（`--print`） | `agy -p "总结最近一次 git diff"` |
| `agy -c` | 继续最近一次对话（`--continue`） | `agy -c` |
| `agy -r [会话ID]` | 按 ID 恢复指定历史会话（`--resume` / `--conversation`） | `agy -r <conversation-id>` |
| `agy conversations` | 管理已保存的会话（支持 `list`、`clean`、`compact`） | `agy conversations list` |
| `agy agentview` | 以 Agent View 模式打开 CLI，统一查看所有会话及等待确认的任务 | `agy agentview` |

### 2. 账号、模型与版本管理

| 命令 | 说明 | 示例 |
| :--- | :--- | :--- |
| `agy login` | 登录账号（Google 个人/Workspace 账号、企业 SSO 或 Google Cloud 项目） | `agy login` |
| `agy logout` | 登出账号并清除本地凭据 | `agy logout` |
| `agy usage` | 查看当前账号的配额使用情况 | `agy usage` |
| `agy models` | 列出当前可用的模型列表 | `agy models` |
| `agy agents` | 列出可用的 Agent（别名 `agy agent`） | `agy agents` |
| `agy update` | 将 `agy` CLI 更新至最新版本 | `agy update` |
| `agy changelog` | 查看版本更新日志与发行说明 | `agy changelog` |
| `agy install` | 配置环境变量路径与 Shell 集成设置 | `agy install` |
| `agy help [子命令]` | 查看 CLI 或指定子命令的详细帮助 | `agy help mcp` |

### 3. 后台服务、远程控制与扩展管理

| 命令 | 说明 | 示例 |
| :--- | :--- | :--- |
| `agy server <action>` | 管理本地共享后台服务（`start` / `status` / `stop` / `restart` / `run`） | `agy server status` |
| `agy remote-control <action>` | 连接 Web / 移动端远程控制守护进程（`start` / `status` / `stop`） | `agy remote-control start` |
| `agy mcp <action>` | 管理 MCP 服务器（`add` / `remove` / `list` / `enable` / `disable`） | `agy mcp list` |
| `agy plugin <action>` | 管理插件（`install` / `uninstall` / `list` / `enable` / `disable`，别名 `plugins`） | `agy plugin list` |
| `agy acp` | 启动 Agent Client Protocol（ACP）标准输入输出服务 | `agy acp` |
| `agy mic-serve` | 将本机麦克风音频转发给其他主机上的 CLI | `agy mic-serve` |

---

## 二、常用 CLI 启动参数（Flags）

### 1. 模型、模式与安全控制

| 参数 | 说明 | 示例 |
| :--- | :--- | :--- |
| `--model <name>` | 指定本次会话使用的模型 | `agy --model "Gemini 4 Neon"` |
| `--effort <level>` | 设置推理思考强度（`none` \| `low` \| `medium` \| `high` \| `xhigh` \| `max`） | `agy --effort high` |
| `--mode <mode>` | 设置会话执行模式（`accept-edits` \| `auto` \| `plan`） | `agy --mode plan` |
| `--add-dir <path>` | 向当前工作区额外添加可访问目录（可重复传参） | `agy --add-dir ../shared` |
| `--sandbox` | 启用带终端限制的沙箱模式运行 | `agy --sandbox` |
| `--dangerously-skip-permissions` | 自动批准所有工具权限请求（**高风险**，仅建议在隔离环境使用） | `agy --dangerously-skip-permissions` |
| `--settings <json\|path>` | 仅对本次会话生效的临时配置（不会写入 `settings.json`） | `agy --settings ./tmp-settings.json` |

### 2. 非交互与自动化集成（配合 `-p`）

| 参数 | 说明 | 示例 |
| :--- | :--- | :--- |
| `--output-format <fmt>` | 指定输出格式：`text`（默认）、`json`、`stream-json` | `agy -p "检查代码" --output-format json` |
| `--input-format <fmt>` | 指定输入格式：`text`（默认）或 `stream-json`（按行读取 NDJSON） | `agy -p --input-format stream-json --output-format stream-json` |
| `--json-schema <schema>` | 传入 JSON Schema 字符串或文件路径，强制结构化输出 | `agy -p "提取接口列表" --json-schema ./schema.json` |
| `--print-timeout <dur>` | 设置 `-p` 模式的超时时间（默认 `0s` 不限） | `agy -p "运行测试" --print-timeout 120s` |
| `--disable-slash-commands` | 在 `-p` 模式下禁用斜杠命令与 Skill 展开 | `agy -p "/plan 这段文本" --disable-slash-commands` |

### 3. 服务、Web UI 与远程会话

| 参数 | 说明 | 示例 |
| :--- | :--- | :--- |
| `--hub` / `--hub-port <port>` | 启动本地 Web UI 替代终端界面（`--hub-port` 默认 `4400`） | `agy --hub --hub-port 4400` |
| `--server` / `--no-server` | 强制附加到共享后台服务 / 使用内嵌独立服务运行 | `agy --no-server` |
| `--remote-control` | 启动时自动建立远程控制连接并输出访问链接 | `agy --remote-control` |
| `--remote-agent` | 使用远程 Agent 运行会话（可配合 `--project` / `--new-project`） | `agy --remote-agent --project demo` |

---

## 三、交互式斜杠命令（在 `agy` 会话内输入 `/`）

### 1. 规划、深度推理与多智能体协作

| 命令 | 说明 |
| :--- | :--- |
| `/plan` | 先调研代码并制定分步实现计划，确认后再动手改代码 |
| `/grill-me` | 通过交互式提问追问需求细节，帮你在动手前厘清设计与边界条件 |
| `/goal` | 自主长程执行模式：持续迭代、自动纠错与验证，直到完整达成目标（适合复杂或过夜任务） |
| `/boost` | 开启深度思考、多视角方案评估与严格验证，适合高难度排障或重构 |
| `/teamwork` | 组建多 Agent 协同团队共同推进大型或多模块项目 |
| `/swarm` | 启动共享消息板上的多 Agent 并行蜂群协作（支持独立工作区并行分工） |
| `/browser` | 调用浏览器能力进行网页搜索、页面排查或自动化交互测试 |
| `/schedule` | 设置一次性定时器或基于 Cron 的周期性后台任务 |
| `/learn` | 将纠错经验、项目偏好或复杂配置沉淀为可复用的规则或 Skill |

### 2. 会话、上下文与审阅

| 命令 | 别名 | 说明 |
| :--- | :--- | :--- |
| `/clear` | `/new` | 清空当前对话上下文，重新开始一个干净的新会话 |
| `/compact [附言]` | — | 压缩并总结当前对话历史以释放上下文窗口，可附带下一步指令继续工作 |
| `/resume` | — | 打开历史会话选择器，恢复或切换之前的会话 |
| `/diff` | — | 打开全屏交互式 Diff 与批注视图，审查工作区未提交的改动 |
| `/artifact` | — | 打开 Artifact 审阅面板，查看生成的计划书、报告或结构化产物 |
| `/agents` | — | 查看和管理当前活跃的子代理（Subagents）状态 |
| `/btw <问题>` | — | 在不打断当前主任务的情况下快速提出旁支问题 |
| `/exit` | `/quit` | 退出当前 `agy` 会话 |

### 3. 模型、模式、配额与配置

| 命令 | 别名 | 说明 |
| :--- | :--- | :--- |
| `/model` | — | 查看或切换当前会话使用的模型 |
| `/mode` | — | 切换执行模式（如 `default`、`accept-edits`、`auto`、`plan`） |
| `/usage` | — | 查看当前账号的配额统计（如 5 小时/周限额及用量概览） |
| `/credits` | — | 查看个人 Google One AI Credits 余额与计费入口（Workspace 账号由管理员在 Gemini Admin Console 管理） |
| `/mcp` | — | 查看与管理当前工作区连接的 MCP 服务器 |
| `/skills` | — | 列出当前已发现和加载的 Skills 与规则 |
| `/config` | `/settings` | 打开设置面板调整 CLI 偏好配置 |
| `/help` | — | 显示所有可用的内置斜杠命令与快捷键说明 |

---

## 四、常用快捷键（CLI / TUI）

| 快捷键 | 功能说明 |
| :--- | :--- |
| `Shift + Tab` | 循环切换执行模式（`default` → `accept-edits` → `auto` → `plan`） |
| `Enter` | 提交提示词 / 发送消息 |
| `Shift + Enter` / `Alt + Enter` / `Ctrl + J` | 输入框内换行而不提交 |
| `Esc` | 中断当前正在执行的轮次，或关闭当前弹窗浮层 |
| `Esc` `Esc`（空闲连按） | 有草稿时清空输入；输入框为空时打开对话记录/回溯选择器 |
| `Ctrl + C` | 取消当前运行中的生成或命令 |
| `Ctrl + D` `Ctrl + D` | 退出 `agy` CLI 会话 |
| `Ctrl + G` | 在外部默认编辑器（`$EDITOR`）中编辑当前提示词 |
| `Ctrl + K` | 快速批准状态栏中待确认的子代理操作 |
| `Ctrl + L` | 清空并刷新终端屏幕（保留对话上下文） |
| `Ctrl + O` | 展开或折叠工具调用详情与推理轨迹 |
| `Ctrl + R` | 打开 Artifact 审阅面板 |

---

## 五、常用配置与自定义扩展路径

Antigravity 支持通过项目级与全局文件定制 Agent 行为：

| 类型 | 常见位置 | 说明 |
| :--- | :--- | :--- |
| **CLI 全局设置** | `~/.gemini/antigravity-cli/settings.json` | 保存 CLI 默认模型、界面与行为偏好 |
| **规则（Rules）** | `AGENTS.md`、`GEMINI.md`、`.agents/rules/*.md` | 定义项目规范、代码风格与协作约束 |
| **技能（Skills）** | `.agents/skills/<name>/SKILL.md`、`~/.gemini/config/skills/` | 按需加载的多步骤操作手册与自定义工作流 |
| **插件（Plugins）** | `plugins/<name>/plugin.json` | 将 Skills、Rules 与 MCP 配置打包分发 |
| **钩子（Hooks）** | `hooks.json` | 在 Agent 生命周期节点自动触发自定义脚本 |
| **MCP 配置** | `mcp_config.json`（或 `agy mcp add`） | 接入外部数据源、工具与服务 |

---

## 六、高频实战工作流速查

1. **复杂功能先对齐再开发**：
   `agy` → `/grill-me`（理清模糊需求）→ `/plan`（输出实现方案并审阅）→ 确认后自动落地代码。
2. **高难度排障或深度重构**：
   直接使用 `/boost` 触发深度推理与多角度验证；大型独立任务可用 `/goal` 自主跑通全流程。
3. **长对话控制上下文**：
   上下文变长时运行 `/compact` 压缩历史；切换完全无关的新任务时运行 `/clear`。
4. **本地审阅与远程跟进**：
   本地用 `/diff` 与 `/artifact`（`Ctrl + R`）审阅变更；离开工位时可用 `agy --remote-control` 或 `agy remote-control start` 在手机/浏览器继续跟进。
