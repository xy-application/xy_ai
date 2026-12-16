# 🔌 MCP 工具调用 (McpCallTool)

通过持久化长连接调用外部 MCP (Model Context Protocol) 工具服务，兼容本地 `stdio` 伴生子进程（如无头浏览器 Obscura、Filesystem、Git）与远程 `HTTP/SSE` 端点，并内置多模态 Base64 图像内存解码隔离。

## 权限与平台要求
* **平台要求**：全平台通用 (Windows / macOS / Linux)
* **权限要求**：无需管理员权限（Windows 下自动启用 `CREATE_NO_WINDOW` 隐藏黑框，并自动对 `npx`/`uvx`/`.cmd` 包装 `cmd /c`）

## 会话生命周期与顶部工具条

* **首次懒加载，跨步保活**：按照 `server_name` 维护进程级长连接池，同一服务在连续多步调用（如打开页面 -> 点击 -> 截图）间共享同一个伴生进程与页面/Cookie 状态，不会每次冷启动。仅当配置指纹变化、传输中断/超时或程序退出时才会优雅调用 `cancel()` 关闭并重建。
* **顶部工具条（Header Toolbar）**：
  * **📥 导入 MCP 配置 (`import_mcp_config`)**：弹出文件选择框导入并校验 `mcpServers` JSON 文件，校验失败时安全回滚不破坏已有参数。
  * **🔄 同步工具列表 (`sync_mcp_tools`)**：由用户主动触发连接当前配置的 MCP Server 并拉取 `tools/list`，将外部工具元数据转换为 `ActionDescriptor` 注册到 `ActionCatalog` 与 `ActionRegistry`（启动阶段不静默拉取）。

## 运行参数

| 参数名 | 类型 | 默认值 | 描述 |
| :--- | :--- | :--- | :--- |
| `mcp_config` | Path / String | `""` | Claude Desktop / Cursor 兼容的 `mcpServers` JSON 配置文件路径，或直接填入以 `{` 开头的内联 JSON 字符串 |
| `server_name` | String | `""` | 在 `mcpServers` 中定义的目标 MCP 服务名（如 `obscura`） |
| `tool_name` | String | `""` | 目标 MCP Server 暴露的工具名称（如 `browser_navigate`、`browser_screenshot`） |
| `arguments_json` | String | `"{}"` | 传递给 `tools/call` 的 JSON 对象参数字符串，支持变量插值（如 `{"url": "https://www.baidu.com"}`） |
| `timeout_secs` | Integer | `30` | 单次跨进程或远程 JSON-RPC 调用的最大等待超时秒数 |

## 输出说明

* **主返回值 (`mcp_result`)**：优先输出结构化 JSON 字符串，其次输出纯文本；若返回纯图像则输出不含 Base64 内容的轻量化元数据摘要。
* **`mcp_text`**：全部文本块拼接结果。
* **`mcp_is_error`**：错误状态标记（`0`=成功，`1`=工具返回业务错误）。
* **`last_image` / `mcp_image_bytes` / `mcp_image_mime`**：当工具返回 Base64 图像（如网页截图）时，执行器立即解码为原生内存 `Image` / `Bytes` 领域对象注入上下文，可直接衔接下游 OCR / 目标检测 / 异常检测等视觉算子。
