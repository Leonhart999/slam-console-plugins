[← 返回插件目录](../../README.md) · [控制台本体 (slam-autonav-console)](https://github.com/Leonhart999/slam-autonav-console)

# AI 助手（`ai_assistant`）

在控制台页头提供可拖动、可缩放的浮动 AI 聊天面板与多模型服务管理页，支持只读查询地图、运行记录、评估指标、SLAM 参数、日志与传感器配置，并在用户授权后启动或取消批量实验与计算评估。

| 属性 | 说明 |
| --- | --- |
| 插件 ID | `ai_assistant` |
| 当前版本 | `0.6.0`（市场发布日期：`2026-11-28`） |
| 插件接口版本 | `api: 1` |
| 分发方式 | 内置 + 插件市场（`index.json`） |
| 许可证 | `MIT` |
| 源码仓库 | [Leonhart999/slam-autonav-console (`robot_console/plugins/ai_assistant`)](https://github.com/Leonhart999/slam-autonav-console/tree/main/robot_console/plugins/ai_assistant) |
| 上游项目 | 原创开发；可选内置 OAuth 代理引擎引用 `router-for-me/CLIProxyAPI` `v8.1.2`，公开定价表数据源为 `models.dev` |
| Python 依赖 | 市场清单 `requirements: []`（依赖控制台内置 FastAPI 与标准库 `sqlite3`、`urllib`、`threading`；使用 Anthropic Messages API 时需安装 `anthropic` 包） |
| 界面入口 | 页头聊天抽屉按钮（默认快捷键 `Ctrl + /`）+ 侧边栏「AI 模型服务」（`#/ext/ai_assistant/providers`，含模型服务、OAuth 登录、用量统计 3 个标签页）+ 面板内外观与快捷键设置页 |

## 简介与适用场景

`ai_assistant` 将大语言模型直接接入 SLAM & AutoNav Console 的运行上下文，适合以下场景：

- 在控制台内直接检索并解读地图、运行记录、轨迹漂移、evo ATE/RPE 评估结果、SLAM 参数配置、进程日志尾部与传感器配置。
- 并排对比 2–8 次实验运行（`compare_runs`），快速提取 SLAM 参数差异与指标变化。
- 在明确授权下通过对话发起或取消建图/导航批量实验，或触发/重算运行评估。
- 统一管理多个 OpenAI 兼容或 Anthropic 模型服务配置档，或通过内置 `CLIProxyAPI` 使用订阅账号 OAuth 登录，并在控制台内统计 token 用量与估算费用。

## 界面预览

<p>
  <img src="../../docs/images/plugin_ai_assistant.png" width="36%" alt="AI 助手浮动液态玻璃聊天面板">
  <img src="../../docs/images/plugin_ai_assistant_providers.png" width="62%" alt="AI 模型服务配置页面">
</p>

## 核心功能

### 页头浮动聊天面板（`Assistant.vue`）

- 非模态悬浮于页头时钟与急停栏之间，支持拖动、四边/四角缩放，切换控制台页面时保持打开，并在提问时自动附带当前页面路径（`page`）。
- 支持 Markdown 渲染、一键复制、点赞、打字机渐显（`reveal`）、6 个快捷提问建议与自定义全局快捷键（默认 `Ctrl + /` 开关面板、`Alt + H` 开关历史、`Alt + N` 新建对话）。

### 控制台工具集（14 个只读工具 + 4 个受控运行工具）

- **14 个只读工具（`tools.py`，仅通过 `ctx.api` 调用控制台 GET 接口）**：
  - 地图与运行：`list_maps`、`get_map`、`list_runs`、`get_run`、`get_trajectory`、`compare_runs`（支持 2–8 次运行并排对比及 SLAM 参数差异提取）。
  - 批量任务与系统状态：`list_batches`、`get_batch`、`get_slam_config`、`get_stack_log`、`get_console_status`、`list_sensor_profiles`、`list_bags`、`get_experiment_options`。
  - 内置轨迹摘要统计：计算总里程、起终点闭合误差、里程检查点高程 `z`、每 100 m 高程漂移以及 2 m 窗口最大高程变化。
- **4 个受控运行工具（`actions.py`，调用控制台 POST 接口）**：
  - `evaluate_run`：计算或强制重算 evo ATE/RPE。
  - `start_mapping_batch`：启动仿真建图批量实验。
  - `start_nav_batch`：启动 Nav2 导航批量实验（未提供目标点时自动读取地图已保存目标点）。
  - `cancel_batch`：取消运行中的建图或导航批量实验。

### 四级工具权限控制（`agent.py` / `AccessMenu.vue`）

| 权限级别 | 行为说明 |
| --- | --- |
| `chat`（仅对话） | 禁用全部工具，仅与模型进行纯文本对话 |
| `read`（只读，默认） | 允许调用 14 个只读工具，拒绝所有运行工具 |
| `ask`（运行前询问） | 允许只读工具；每次调用运行工具均在界面弹窗等待用户批准或拒绝，超时 `900 s` 自动拒绝 |
| `auto`（自动运行） | 自动执行只读与运行工具；仍不提供删除控制台数据或修改系统设置的工具 |

### 多模型服务配置档管理（`profiles.py` / `providers.py` / `ProvidersPage.vue`）

- 类似 `cc-switch` 管理最多 50 个配置档（单档最多 300 个模型、10 个候选测速端点），支持拖拽排序。
- 内置 10 个预设：Custom、OpenAI、Claude、DeepSeek、Qwen、Kimi、Zhipu GLM、SiliconFlow、OpenRouter、Ollama。
- 支持 OpenAI Chat Completions 与 Anthropic Messages API；支持拉取远端模型列表、多端点并发延迟探测、连通性测试、推理强度设置（`reasoning_effort` / `output_config.effort`）以及自定义 `User-Agent`、请求头与请求体字段。
- 自动保留厂商原生推理上下文（Claude thinking blocks、DeepSeek `reasoning_content`）及 Anthropic ephemeral prompt caching。
- 支持从 `0.1` 版单服务设置自动迁移至 `providers.json`。

### 内置 CPA 引擎与 OAuth 登录（`cpa.py` / `cpa_api.py` / `OAuthPage.vue`）

- 管理仅监听 `127.0.0.1` 的 `CLIProxyAPI v8.1.2` 子进程，支持在线下载或本地压缩包安装、强制 SHA-256 校验、启停/重启、脱敏日志查看与代理设置。
- 支持设备码登录（Kimi `kimi.com` / `kimi.ai`、GitHub Copilot、Muse/Meta、xAI）、浏览器回调登录（Codex 端口 `1455`、Claude `54545`、Antigravity `51121`、Devin，支持粘贴回调 URL 与 SIWC 绑定）以及 Vertex AI Service Account JSON 导入。
- 支持凭证启停、刷新、验证、删除，并可一键同步/激活受管配置档 `CPA (OAuth)`。

### 历史对话索引与导出（`sessions.py` / `store.py` / `HistoryPane.vue`）

- 每段对话以厂商无关 JSON 持久化并维护 SQLite WAL 检索索引（`assistant.db`），保留最多 500 条未置顶对话。
- 按置顶 / 今日 / 近 7 天 / 更早分组，支持全文关键词检索与命中片段高亮、置顶、就地重命名、删除、导出 Markdown 或 JSON；面板宽度 `>= 720 px` 时支持左侧常驻停靠。

### 用量统计与定价同步（`usage.py` / `pricing.py` / `UsagePage.vue` / `PricingDialog.vue`）

- 记录每次 `chat` / `test` 调用的 `input`、`output`、`cache_read`、`cache_write`、`reasoning` token、耗时（均值与 P90）与错误数。
- 提供今日 / 7 天 / 30 天 / 全部范围及按服务/模型筛选的汇总指标、按小时或按天堆叠柱状图、占比分布条及按模型/服务/会话分组明细；支持导出防公式注入的 CSV 与按保留天数清理旧记录。
- 支持每 24 小时自动同步 `models.dev` 公开单价表、按需单项导入或手动维护 USD/CNY 单价，新增单价后自动回填历史未定价记录；支持从 `0.5` 版内联模型单价自动迁移至 `pricing.json`。

### 双皮肤与面板内外观设置（`SettingsView.vue` / `prefs.ts`）

- 提供液态玻璃（`glass`，默认）与经典（`classic`）两种皮肤。
- 玻璃模式支持调节窗口白点、黑点、背景模糊、饱和度、边缘高光、文字光晕以及液态折射模式（`standard` / `polar` / `prominent` / `shader`），浅色与深色主题独立保存调优参数。

## 前置条件

- 在「AI 模型服务 → 模型服务」页至少配置并激活一个模型服务（OpenAI 兼容接口或 Anthropic Messages API），或在「OAuth」页安装并启动内置 CPA 引擎（`CLIProxyAPI v8.1.2`）完成账号授权。
- 选择 Anthropic 格式时，控制台后端 Python 环境需已安装官方 `anthropic` 包（OpenAI 兼容接口仅使用标准库 `urllib`，无需额外依赖）。
- 开启 `models.dev` 公开单价同步或在线下载 CPA 引擎二进制时，控制台宿主机需可访问外网或配置可用代理。
- 通过助手启动或取消批量实验、计算评估前，需在聊天输入框下方将权限切换为「运行前询问」（`ask`）或「自动运行」（`auto`），且对应仿真/批量任务处于空闲状态。

## 安装与使用流程

1. 本插件默认随控制台内置，也可通过控制台「插件」页从插件市场更新或安装；启用后重启或刷新控制台即可在页头和侧边栏看到入口。
2. 进入侧边栏「AI 模型服务」（`#/ext/ai_assistant/providers`）：
   - 在「模型服务」标签页通过预设或自定义表单填写 API 地址、API Key（可选代理与自定义请求头/请求体），拉取模型列表后点击测试并启用；
   - 或切至「OAuth」标签页安装并启动内置 CPA 引擎，完成订阅账号登录或 Vertex 凭证导入后点击启用 `CPA (OAuth)` 配置档。
3. 点击控制台页头「AI 助手」按钮或按 `Ctrl + /` 打开浮动聊天面板，在输入框下方选择当前模型、推理强度（模型支持时）与工具权限级别（默认只读 `read`）。
4. 输入关于地图、运行记录、轨迹漂移、评估结果、SLAM 参数、传感器配置或日志的问题（或点击快捷提问建议），助手将按需多轮调用只读工具并以流式状态反馈进度与结果。
5. 需要助手计算评估或启动/取消批量实验时，将权限切换为 `ask` 或 `auto`；在 `ask` 模式下核对弹出的工具调用参数并确认后执行，随后可在评估页或通过 `get_batch` 跟踪进度。
6. 在面板左侧/弹层历史栏检索、置顶、重命名或导出 Markdown/JSON 对话；在「AI 模型服务 → 用量统计」页查看 token 消耗与估算费用、同步或维护 `models.dev` 单价表、导出 CSV 或清理旧记录。

## 参数与配置说明

### 插件设置（`plugin.yaml`，「插件 → 设置」）

| 参数 | 类型 | 默认值 | 范围 / 约束 | 说明 |
| --- | --- | --- | --- | --- |
| `timeout` | integer | `180` | `10`–`900` | 单次模型请求超时秒数 |
| `max_tool_rounds` | integer | `12` | `1`–`30` | 单个问题最多允许调用工具的轮数 |
| `instructions` | text | 空 | 最大长度 `4000` | 附加给模型系统提示词的补充说明 |

### 聊天面板运行时参数

| 参数 | 类型 | 默认值 | 可选值 | 说明 |
| --- | --- | --- | --- | --- |
| `access` | enum | `read` | `chat` / `read` / `ask` / `auto` | 工具调用权限级别，保存在 `localStorage` |
| `effort` | enum | 空 | 空 / `none` / `minimal` / `low` / `medium` / `high` / `xhigh` / `max` / `ultra` | 模型推理强度（由所选模型配置决定是否可用） |

### 模型服务配置档表单（`ProvidersPage` / `ProviderEditor`）

| 字段 | 约束 / 可选值 | 说明 |
| --- | --- | --- |
| `name` | `<= 60` 字符 | 配置档名称 |
| `note` | `<= 200` 字符 | 备注说明 |
| `website` | URL 字符串 | 服务商主页 |
| `color` | 11 色预设 | 配置档标签颜色 |
| `format` | `openai` / `anthropic` | 接口协议格式 |
| `base_url` | URL 字符串 | API 基础地址 |
| `full_url` | boolean（仅 OpenAI） | 是否将 `base_url` 作为完整请求地址使用 |
| `endpoints` | 最多 `10` 项 | 候选测速端点列表 |
| `api_key` | `<= 1000` 字符 | 访问密钥（仅落盘后端 `providers.json`） |
| `models` | 最多 `300` 项 | 模型列表（含 `id`、`label`、`effort`、`efforts`） |
| `proxy` | 代理 URL | 该配置档专用代理 |
| `user_agent` | Chrome / Firefox / curl 预设或自定义 | 自定义 `User-Agent` |
| `headers` | 最多 `50` 项 | 附加 HTTP 请求头 |
| `body` | JSON 字符串，`<= 20000` 字符 | 附加请求体字段；禁止覆盖保留键 `model`、`messages`、`tools`、`tool_choice`、`system`、`stream` |

### CPA 引擎与定价同步设置

| 分组 | 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| CPA 引擎（`OAuthPage`） | `autostart` | boolean | `true` | 控制台启动时是否自动拉起 CPA 引擎 |
| CPA 引擎（`OAuthPage`） | `proxy_url` | string | 空 | 引擎代理地址，支持 `http` / `https` / `socks5` / `socks5h` |
| 定价同步（`PricingDialog`） | `sync.enabled` | boolean | `true` | 是否每 `86400` 秒自动同步 `models.dev` 公开单价表 |
| 定价同步（`PricingDialog`） | `sync.providers` | string[] | `anthropic`、`openai`、`google`、`deepseek`、`xai`、`moonshotai`、`zhipuai`、`alibaba`、`mistral`、`minimax` | 参与同步的模型提供商列表 |
| 单价表条目 | `input` / `output` / `cache_read` / `cache_write` | number | — | 每 1M token 单价，范围 `0`–`1e6`，币种支持 `USD` / `CNY` |

### 面板内偏好设置（`SettingsView`，保存于 `localStorage`）

| 参数 | 默认值 | 范围 / 可选值 | 说明 |
| --- | --- | --- | --- |
| `skin` | `glass` | `glass` / `classic` | 聊天面板外观皮肤 |
| `sendKey` | `enter` | `enter` / `ctrlEnter` | 发送消息按键方式 |
| `reveal` | `true` | boolean | 是否启用回答打字机渐显 |
| `shortcuts` | `togglePanel`: `Ctrl + /`、`toggleHistory`: `Alt + H`、`newChat`: `Alt + N` | 自定义快捷键 | 全局快捷键绑定 |
| `cornerRadius` | `24` | `8`–`40 px` | 面板圆角半径 |
| `animations` | `true` | boolean | 是否启用面板过渡动画 |
| 窗口玻璃参数 | 浅色/深色独立保存 | `whitePoint` `4`–`255`、`blackPoint` `0`–`251`、`backdropBlur` `0`–`20 px`、`backdropSaturation` `50`–`250%`、`rimLight` `0`–`100%`、`edgeHighlight` `0`–`100%`、`textTone` `auto`/`light`/`dark`、`textHalo` `0`–`100%`、`secondaryTextOpacity` `30`–`100%` | 玻璃背景与文字可读性调优 |
| 液态玻璃参数 | `liquidEnabled`: `true`、`displacementScale`: `70`、`elasticity`: `0.15`、`frost`: `0.25`、`liquidSaturation`: `140%`、`liquidShade`: `0%`、`aberrationIntensity`: `2` | `liquidMode` `standard`/`polar`/`prominent`/`shader`、`displacementScale` `0`–`150`、`elasticity` `0`–`0.5`、`frost` `0`–`1`、`liquidSaturation` `50`–`250%`、`liquidShade` `0`–`50%`、`aberrationIntensity` `0`–`10`（当前界面锁定为禁用状态） | 液态折射与磨砂效果调优 |

## 输入、输出与接口

### 输入与持久化产物

- **输入**：用户提问文本（上限 `8000` 字符）、当前控制台页面路径 `page`、工具权限级别 `access`、模型服务配置，以及 OAuth 授权凭证或 Vertex Service Account JSON（`< 64 KB`）。
- **持久化数据（位于插件 `data_dir`）**：
  - `providers.json`（权限 `0600`）：保存模型服务配置档与 API Key。
  - `assistant.db`（SQLite WAL）：包含 `sessions_index` 与 `usage` 表。
  - `sessions/<32位hex>.json`：单段对话的完整轮次记录。
  - `pricing.json`、`models_dev.json`：本地单价表与 `models.dev` 目录缓存。
  - `cpa/`：包含 `bin/cli-proxy-api`、`config.yaml`、`auths/`、`engine.json`、`logs/engine.log`。
- **用户导出产物**：单段对话 Markdown（`<title>-YYYYMMDD.md`）或 JSON 结构化文件；用量账本 CSV（`usage.csv`，文本列自动做电子表格公式转义）。
- **间接控制台产物**：授权执行 `evaluate_run`、`start_mapping_batch`、`start_nav_batch` 时，由控制台本体生成对应评估结果或批量实验记录。

### HTTP API 端点（`/api/ext/ai_assistant/...`）

| 分类 | 端点 |
| --- | --- |
| 状态与模型服务 | `GET /api/ext/ai_assistant/status`、`GET /api/ext/ai_assistant/providers`、`POST /api/ext/ai_assistant/providers`、`PUT /api/ext/ai_assistant/providers/{pid}`、`DELETE /api/ext/ai_assistant/providers/{pid}`、`POST /api/ext/ai_assistant/providers/order`、`POST /api/ext/ai_assistant/providers/{pid}/activate`、`POST /api/ext/ai_assistant/probe/models`、`POST /api/ext/ai_assistant/probe/latency`、`POST /api/ext/ai_assistant/test` |
| 对话与历史会话 | `POST /api/ext/ai_assistant/chat`（NDJSON 流式事件响应）、`POST /api/ext/ai_assistant/chat/confirm`、`GET /api/ext/ai_assistant/session/{sid}`、`GET /api/ext/ai_assistant/sessions`、`PATCH /api/ext/ai_assistant/sessions/{sid}`、`DELETE /api/ext/ai_assistant/sessions/{sid}`、`GET /api/ext/ai_assistant/sessions/{sid}/export` |
| 用量统计 | `GET /api/ext/ai_assistant/usage/summary`、`GET /api/ext/ai_assistant/usage/series`、`GET /api/ext/ai_assistant/usage/breakdown`、`GET /api/ext/ai_assistant/usage/filters`、`GET /api/ext/ai_assistant/usage/export`、`GET /api/ext/ai_assistant/usage/prune/preview`、`POST /api/ext/ai_assistant/usage/prune` |
| 单价与定价同步 | `GET /api/ext/ai_assistant/pricing`、`POST /api/ext/ai_assistant/pricing/entries`、`POST /api/ext/ai_assistant/pricing/entries/delete`、`PATCH /api/ext/ai_assistant/pricing/sync`、`POST /api/ext/ai_assistant/pricing/sync`、`GET /api/ext/ai_assistant/pricing/catalog`、`POST /api/ext/ai_assistant/pricing/import` |
| CPA 引擎与 OAuth | `GET /api/ext/ai_assistant/cpa/status`、`POST /api/ext/ai_assistant/cpa/install`、`POST /api/ext/ai_assistant/cpa/start`、`POST /api/ext/ai_assistant/cpa/stop`、`POST /api/ext/ai_assistant/cpa/restart`、`GET /api/ext/ai_assistant/cpa/logs`、`PUT /api/ext/ai_assistant/cpa/settings`、`POST /api/ext/ai_assistant/cpa/oauth/start`、`GET /api/ext/ai_assistant/cpa/oauth/status`、`DELETE /api/ext/ai_assistant/cpa/oauth/session`、`POST /api/ext/ai_assistant/cpa/oauth/callback`、`POST /api/ext/ai_assistant/cpa/oauth/siwc`、`POST /api/ext/ai_assistant/cpa/vertex`、`GET /api/ext/ai_assistant/cpa/credentials`、`PATCH /api/ext/ai_assistant/cpa/credentials/status`、`POST /api/ext/ai_assistant/cpa/credentials/refresh`、`POST /api/ext/ai_assistant/cpa/credentials/verify`、`DELETE /api/ext/ai_assistant/cpa/credentials`、`GET /api/ext/ai_assistant/cpa/models`、`POST /api/ext/ai_assistant/cpa/use` |

## 局限与注意事项

- **隐私与数据外发**：对话内容及工具读取的控制台数据（地图元数据、运行记录、评估指标、SLAM 参数、进程日志尾部等）会发送给用户选择的外部或本地模型服务；开启定价同步时会向 `https://models.dev/api.json` 请求公开单价表。
- **安全边界**：API Key 仅存储在后端 `providers.json`（`0600`），接口响应与错误信息自动脱敏；内置 CPA 引擎仅绑定 `127.0.0.1`、禁用控制面板与远程管理且日志经白名单投影脱敏，可通过环境变量 `ROBOT_CONSOLE_NO_CPA=1` 禁用；助手不提供删除数据或修改控制台/SLAM 设置的工具。
- **平台与条款限制**：内置 CPA 引擎（`CLIProxyAPI v8.1.2`）仅支持 Linux `x86_64` 与 `aarch64`，不支持 Windows/macOS 原生运行；部分订阅服务的 OAuth 第三方工具登录（GitHub Copilot、Claude、Antigravity）可能受服务商条款限制。
- **运行时与配额限制**：单条提问上限 `8000` 字符；单次工具调用超时 `120` 秒、返回文本上限 `14000` 字符（超出截断）；`ask` 模式下确认等待 `900` 秒超时视为拒绝；后端对模型采用整轮阻塞 HTTP 请求（非 token 级流式输出，前端通过 NDJSON 接收每轮状态与结果）；未置顶历史会话最多保留 `500` 条；费用为写入时的估算快照，后续修改单价不会回溯已计费记录。
