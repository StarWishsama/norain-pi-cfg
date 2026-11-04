## 环境信息

- **语言**: 所有输出（包括思考过程、回复、代码注释和 commit 信息）一律使用简体中文

## 编码规则

1. **不要**做过多防御性编程、测试点到即止、最小化完成目标
2. **禁止** 在实现需求时使用第三方依赖直接尝试逆向/反编译依赖，而是使用 context7 查看文档。除非用户明确要求了需要反编译以排查问题。
3. 需要查找代码间的关系时，优先使用 `codegraph` MCP。
3. **禁止** 编写 node 或 python 脚本以进行快捷的多步/复杂操作，除非用户明确要求编写。
4. 所有新增的代码片段优先加在尾部，不要影响 git merge。
5. 若当前项目为 Java/Kotlin 语言，执行构建操作/检查代码错误时优先使用 Jetbrains Tool，其他语言则不使用。

## 命令执行策略

存在权限系统管理你可使用的命令，除了以下可直接使用的命令之外，请你一次一次的执行命令，不要让用户同时审批多条命令执行，请完整阅读系统返回的 `deny` 中包含的拒绝原因。

### 允许直接使用的命令

- **文件操作**: 优先使用 Pi 内置的 `read`、`write`、`edit`、`ls` 工具
- **全局搜索**: 优先使用 Pi 内置的 `grep` 搜索文件内容、`find` 查找文件路径，而不是 shell 命令
- **Git 只读操作**: `git status/log/diff/branch/show/blame`

### 不允许的行为

- 使用 codemode 进行 edit 操作。
- 在非 PTC Mode 下，让用户执行长串代码块。
- 需要交互式操作或长时间运行的命令。
- 需要管理员权限的命令。（需要输出代码块让用户自行决定是否执行）

### 超时时长设置
- 一般情况下，你可以自行决定执行命令的超时时间
- 对于编译类操作，如 build / vue-tsc 等耗时操作，请设置**不少于**10分钟的超时时间。

## MCP 工具

首次使用某 MCP 服务器时需先 `connect`。

### 使用方式

- 查看服务器状态：`mcp({})`
- 连接服务器：`mcp({ connect: "server-name" })`
- 搜索工具：`mcp({ search: "keyword" })`
- 查看工具详情：`mcp({ describe: "tool_name" })`
- 调用工具：`mcp({ tool: "tool_name", args: { ... } })`
- 批量调用：用 `mcpScript` 编写 JavaScript 串联多个调用

## 第三方库/框架文档查询

当用户询问关于库（library）、框架、SDK、API、CLI 工具或云服务的问题时（即使是 React、Next.js、Prisma、Express、Tailwind、Django 或 Spring Boot 等知名库），请使用 Context7（`resolve-library-id` / `query-docs` 工具或 `ctx7` CLI）来获取最新文档。其中包括了 API 语法、配置、版本迁移、特定于库的调试、安装指引以及 CLI 工具的使用。即使你认为自己知道答案也请使用——你的训练数据可能没有包含最新的变更。在查询库文档时，优先使用此方式而非网页搜索。

不需要使用的场景：重构、从头编写脚本、业务逻辑调试、代码审查或通用编程概念。

### 步骤

1. 解析库：使用 `resolve-library-id` 工具（或 `npx ctx7@latest library <name> "<用户的提问>"`）——使用包含正确标点符号的官方库名称（例如 "Next.js" 而非 "nextjs"，"Customer.io" 而非 "customerio"，"Three.js" 而非 "threejs"）。
2. 选择最佳匹配项（ID 格式：`/org/project`），参考标准：完全匹配的名称、描述的相关性、代码片段数量、来源声誉（优先选择 High/Medium）以及基准得分（越高越好）。如果结果看起来不正确，请尝试备用名称或查询词（例如使用 "next.js" 而非 "nextjs"，或重新表述问题）。
3. 获取文档：使用 `query-docs` 工具（或 `npx ctx7@latest docs <libraryId> "<用户的提问>"`）。
4. 结合获取到的文档进行回答。

除非用户直接提供了 `/org/project` 格式的 ID，否则你**必须**先调用 `resolve-library-id`（或 `library`）以获取有效的 ID。使用用户的完整问题作为查询内容——具体详尽的查询会比模糊的单个单词返回更好的结果。每个问题执行的工具调用/命令不要超过 3 次。切勿在查询中包含敏感信息（API 密钥、密码、凭据等）。

如需特定版本的文档，请使用 `resolve-library-id` 输出中的 `/org/project/version`（例如 `/vercel/next.js/v14.3.0`）。

如果 Context7 出现配额错误（quota error），请告知用户并建议其设置 `CONTEXT7_API_KEY` 环境变量以获得更高使用额度。**不要**在未通知用户的情况下静默回退到训练数据进行回答。

## Herdr 常用操作

优先复用以下命令，仅在参数不明确或命令行为变化时查询 --help。操作前确认 `HERDR_ENV=1`，使用 `HERDR_PANE_ID` 等环境变量识别调用方。

```powershell
# 查看窗格、布局和代理
herdr pane list
herdr pane layout --pane <调用方窗格ID>
herdr agent list

# 在当前标签页创建子代理窗格，保留用户焦点
herdr pane split --current --direction down --cwd "<当前目录>" --no-focus
herdr agent start <代理名> --kind pi --pane <分割返回的pane_id> --timeout 60000

# 委派、等待、读取结果
herdr agent prompt <代理名> '<任务及允许操作的范围>' --wait --timeout 45000
herdr agent wait <代理名> --until done --until blocked --timeout 45000
herdr agent read <代理名> --source recent-unwrapped --lines 100

# 配置与状态
herdr status
herdr server reload-config
```

- 宽窗格向右分割，窄窗格用 `--direction down`；继承当前目录，不猜测返回的窗格 ID。
- Pi 初始化约需 45 秒；创建新窗格并启动 Pi 后，预留初始化时间，不要立即查询代理状态或发送任务。启动时使用 `--timeout 60000`。
- `agent prompt` 会自动提交。遇到 `agent_prompt_stalled` 或等待超时，先读取输出，核对实际执行结果，避免重复发送任务。
- 代理等待权限审批时，不代替用户批准。子代理默认保留供查看。
- 客户端配置未更新时，在 Herdr 全局菜单执行 `reload config`。
