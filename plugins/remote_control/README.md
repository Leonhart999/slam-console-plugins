[← 返回插件目录](../../README.md) · [控制台本体 (slam-autonav-console)](https://github.com/Leonhart999/slam-autonav-console)

# 远程控制（`remote_control`）

在 WSL 运行的控制台中安装并管理 Windows 10/11 宿主机的 `remote-control.exe`（P2P 远程桌面），将原生大厅完整复刻到控制台网页中。

| 项目 | 说明 |
|---|---|
| 插件 ID | `remote_control` |
| 当前版本 | `0.3.0`（2026-11-28，市场 `index.json` 发布包 `remote_control-0.3.0.zip`） |
| 插件接口版本 | `api: 1` |
| 分发方式 | 插件市场（`index.json` 发布包 `remote_control-0.3.0.zip`，标签 `console-remote_control-v0.3.0`） |
| 许可证 | `Apache-2.0` |
| 源码仓库 | [Leonhart999/remote-control-ios (`robot_console_plugin/remote_control`)](https://github.com/Leonhart999/remote-control-ios/tree/main/robot_console_plugin/remote_control) |
| 上游项目 | [Peteroooooooo/remote-control](https://github.com/Peteroooooooo/remote-control)（`Apache-2.0`） |
| Python 依赖 | 无额外第三方 Python 依赖（`requirements: []`，仅使用 Python 标准库与 FastAPI） |
| 界面入口 | 侧边栏插件页「远程控制」（`path: 'main'`，未安装时显示环境检测与一键安装面板；就绪后呈现复刻原生大厅的双栏界面） |

## 简介与适用场景

`remote_control` 让运行在 Windows 10/11 WSL 内的 SLAM & AutoNav Console 可以直接安装、配置并操作宿主机上的单文件 P2P 远程桌面程序 `remote-control.exe`。无需切回 Windows 桌面单独打开程序窗口，即可在控制台网页内完成扫码/连接码配对、设备信任管理、发起远程桌面或远程终端、网络诊断与一键修复、自建中转配置、Windows 后台服务管理以及更新维护。

适用场景包括：

- **远程值守与移动端接入**：通过连接码或二维码将运行控制台的 Windows 电脑与手机、平板或另一台 Windows 电脑配对。
- **多机协同与排障**：从控制台大厅查看在线设备列表，一键在 Windows 桌面拉起远程控制窗口或远程 PowerShell 终端。
- **一站式网络与服务维护**：运行 `doctor` 诊断校园网、NAT 与防火墙问题，一键修复并管理 Windows 后台服务。

## 界面预览

![远程控制插件设备列表界面](../../docs/images/plugin_remote_control.png)

## 核心功能

### 1. 自动查找、验签安装与更新
- 按顺序自动定位 `remote-control.exe`：`exe_path` 设置 → `install_dir` → `PATH` → 运行中进程。
- 未安装时通过后台作业拉取上游发布清单 `latest.json`（优先 `cnb.cool` 镜像，回退 GitHub Releases 与 GitHub API），使用纯 Python Ed25519（RFC 8032）验签并校验下载文件 SHA-256（大小上限 `200 MB`），再以硬链接原子落盘防覆盖。
- 支持检查更新与调用 `remote-control.exe update -y`。

### 2. 复刻原生大厅与二维码 / 连接码配对
- 轮询 `ctl snapshot <window>` 实时同步本机状态与设备列表，按「我的电脑」「信任设备」「临时设备」三组展示；若无节点运行，自动以后台托盘方式（`lobby --hidden`）拉起。
- 支持签发、复制与吊销 1 小时有效一次性连接码，并在配对面板（`PairPanel.vue`）内渲染二维码供扫码配对。
- 支持在输入框或页面任意位置按 `Ctrl+V` 粘贴对端连接码快速发起配对。

### 3. 设备信任管理、远程桌面与远程终端
- 支持同意、拒绝、发起或取消记住设备，重命名设备，在「我的电脑（自动同意）」与「信任设备（需询问）」间切换，以及移除设备。
- 对在线桌面设备（自动排除手机/平板及本机 `host_only` 模式），通过 `dial` 与临时 Ed25519 会话密钥 `proof` 启动 `remote-control.exe view --proof-stdin` 远程桌面会话，实时显示连接阶段，并支持取消连接中的会话。
- 支持在 Windows 桌面通过 Windows Terminal（`wt.exe`，失败时回退默认控制台）打开 `remote-control.exe shell <id>` 远程终端。

### 4. 本机设置与自建中转管理
- 支持修改设备名（最长 40 字符）、界面语言（`auto` / `zh` / `en`）与常规开关：`public`（公网辅助）、`lan`（局域网发现）；安装 Windows 后台服务后解锁 `boot`（开机自启）、`lock`（锁屏/登录界面支持）与 `awake`（保持唤醒）。
- 支持通过中转码认领添加自建中转（`relay-claim`）、设为主中转、移除（支持撤回），以及在 Windows 侧通过 PowerShell 进行 TCP 延迟探测。

### 5. 网络诊断与一键修复
- 运行 `remote-control.exe doctor` 并将文本报告解析为结构化诊断卡片，覆盖校园网认证、NAT 类型、IPv6、Windows 防火墙、公用网络、自建/公网中转与 MTU。
- 提供复制完整报告、复制 Clash 直连规则、打开网络适配器（`ncpa.cpl`）/ 系统网络设置（`ms-settings:network-status`）/ 路由器后台、切换配置，以及通过 UAC 提权执行 `fix-net`（`allow-firewall`、`set-private-network`、`enable-ipv6`）并自动复测。

### 6. Windows 后台服务与 AI Skill 集成
- 通过 UAC 提权后台作业安装或卸载 Windows 后台服务：安装前温和关闭现有大厅以避免设备密钥冲突，完成后自动恢复托盘大厅；可识别指向其他路径或文件缺失的服务并一键切换为当前程序。
- 内置面向 Claude Code 与 Codex 的 `remote-control` AI Skill 模板（`backend/skill.md`），支持一键检测、安装、更新或卸载至 Windows 用户目录 `~\.claude\skills\remote-control\SKILL.md` 与 `~\.agents\skills\remote-control\SKILL.md`。

## 前置条件

1. **WSL + Windows 10/11 宿主机**：控制台必须运行在启用了 WSL Interop（存在 `/proc/sys/fs/binfmt_misc/WSLInterop` 或 `WSLInterop-late`）的 WSL 环境中，且宿主机可调用 `powershell.exe`；在纯 Linux 或关闭 Interop 的 WSL 中会自动提示不支持。
2. **本机回环访问（默认安全策略）**：由于控制台无登录认证，默认所有接口（含只读状态查询）仅接受来自本机回环地址（`127.0.0.1` / `::1` / `localhost`）、回环 `Host` 头且同源 `Origin` 的请求，除非在插件设置中显式开启 `allow_non_local`。
3. **网络与代理**：首次安装和检查更新需联网访问上游发布清单；网络受限时需在插件设置中配置 `proxy`。
4. **UAC 人工确认**：安装/卸载 Windows 后台服务以及部分网络一键修复项（防火墙放行、切换专用网络、开启 IPv6）会在 Windows 宿主机桌面弹出 UAC 管理员提权窗口，需在宿主机桌面确认。

## 安装与使用流程

1. **安装并启用**：在运行于 WSL 的控制台「插件 → 插件市场」安装「远程控制」，启用后重启控制台，从侧边栏打开「远程控制」页面。
2. **安装或定位 `remote-control.exe`**：若 Windows 宿主机尚未安装，点击页面「安装」按钮自动下载、验签并安装至 `%LOCALAPPDATA%\Programs\remote-control`（或设置中指定的 `install_dir`）；若已有程序，可在「插件 → 设置」填写 `exe_path`。
3. **配对与管理设备**：进入大厅「设备」页，点击「复制连接码」或在配对面板中展示二维码供手机或另一台电脑配对，或在输入框/页面中粘贴对端连接码添加设备；按需同意请求、记住设备、重命名或设为「我的电脑」。
4. **发起控制与终端**：对在线桌面设备双击或点击「控制」在 Windows 桌面打开原生远程控制窗口，或在设备行「⋯」菜单中点击「终端」打开远程 PowerShell 窗口。
5. **配置、诊断与服务**：切至「设置」页调整设备名与开关、添加并测速自建中转、运行「网络诊断」并一键修复网络问题、安装 Windows 后台服务以解锁 `boot` / `lock` / `awake`，或按需安装 AI Skill 与检查更新。

## 参数与配置说明

### 插件设置（`plugin.yaml`，在「插件 → 设置」中配置）

| 参数键 | 类型 | 默认值 | 约束 | 说明 |
|---|---|---|---|---|
| `exe_path` | `string` | `""` | 最大长度 `400` | `remote-control.exe` 的 Windows 路径（如 `D:\Tools\remote-control.exe`）或 WSL 路径；留空时按安装目录、`PATH` 与运行中进程自动查找（仅接受文件名为 `remote-control.exe` 的文件）。 |
| `install_dir` | `string` | `""` | 最大长度 `400` | 新安装时存放 `remote-control.exe` 的 Windows 文件夹；留空时默认 `%LOCALAPPDATA%\Programs\remote-control`。 |
| `proxy` | `string` | `""` | 最大长度 `400` | 下载安装包和检查更新使用的 HTTP 代理（如 `http://127.0.0.1:7890`）；留空时使用环境变量代理。 |
| `allow_non_local` | `boolean` | `false` | `true` / `false` | 是否允许非本机回环地址的浏览器访问插件接口；控制台对局域网开放且无登录保护时不要开启。 |

### 大厅设置页节点参数

| 参数 / 指令 | 取值与约束 | 说明 |
|---|---|---|
| `set-name` | 字符串，最长 `40` 字符 | 修改本机在大厅中显示的设备名称。 |
| `set-language` | `auto` / `zh` / `en` | 切换 Remote Control 节点语言。 |
| `public` / `lan` | 布尔开关 | 分别控制公网辅助与局域网发现。 |
| `boot` / `lock` / `awake` | 布尔开关（需安装后台服务） | 分别控制开机自启、锁屏/登录界面支持与保持唤醒。 |

## 输入、输出与接口

### 输入与文件产物
- **输入**：插件设置项、连接码/中转码文本、设备与设置管理指令，以及上游发布清单 `latest.json`（含 Ed25519 签名与 SHA-256）。
- **宿主机与插件目录产物**：
  - 在 Windows 宿主机安装/更新 `remote-control.exe`、注册/卸载 Windows 后台服务，以及在桌面打开原生远程桌面窗口（`view`）或终端窗口（`shell`）。
  - 插件数据目录保存 `latest.json`（最近更新检查结果）与会话日志 `session-<id[:10]>.log`。
  - 安装 AI Skill 时向 Windows 用户目录写入 `~\.claude\skills\remote-control\SKILL.md` 与 `~\.agents\skills\remote-control\SKILL.md`。

### HTTP API 端点

| 方法与路径 | 说明 |
|---|---|
| `GET /api/ext/remote_control/status?refresh=1` | 查询宿主机 Interop、`exe` 信息、后台服务状态、运行中节点快照、设备列表、更新检查结果与活动作业 |
| `POST /api/ext/remote_control/check_update` | 拉取并验签上游 `latest.json`，比对当前版本 |
| `POST /api/ext/remote_control/install` | 提交后台下载、验签、SHA-256 校验并安装 `remote-control.exe` 的作业 |
| `POST /api/ext/remote_control/update` | 提交 `remote-control.exe update -y` 更新作业 |
| `POST /api/ext/remote_control/service` | 提交 UAC 提权安装或卸载 Windows 后台服务的作业（`{action: "install" \| "uninstall"}`） |
| `POST /api/ext/remote_control/launch` | 在 Windows 桌面打开或唤起原生 Remote Control 窗口 |
| `POST /api/ext/remote_control/code` | 唤起大厅并签发 1 小时有效连接码 |
| `POST /api/ext/remote_control/code/revoke` | 吊销指定 16 位十六进制 `token` 的连接码 |
| `PUT /api/ext/remote_control/config` | 通过 `remote-control.exe set` 修改设备名与开关配置 |
| `POST /api/ext/remote_control/devices/{id}/{agree\|refuse\|remember\|cancel_remember}` | 处理设备记住与授权请求 |
| `PUT / DELETE /api/ext/remote_control/devices/{id}` | 重命名已列设备、切换 `my_computer` 自动同意或移除设备 |
| `GET /api/ext/remote_control/lobby?window=&since=` | 获取大厅完整快照（`ctl snapshot`）、服务状态、控制会话与提示消息 |
| `POST /api/ext/remote_control/lobby/window`、`POST /api/ext/remote_control/lobby/closed` | 分配与注销插件大厅窗口 ID |
| `POST /api/ext/remote_control/node` | 向节点发送白名单 `ctl` 请求（连接码、粘贴配对、自建中转、设备操作、开关与语言设置、断开被控等） |
| `POST /api/ext/remote_control/control/{id}`、`POST /api/ext/remote_control/control/{id}/cancel` | 启动或取消对指定桌面设备的远程桌面控制会话 |
| `POST /api/ext/remote_control/terminal/{id}` | 在 Windows 桌面打开到指定设备的远程终端窗口 |
| `POST /api/ext/remote_control/open` | 在 Windows 桌面打开白名单目标（`ncpa.cpl`、`ms-settings:network-status` 或 `http(s)` URL） |
| `GET / POST /api/ext/remote_control/doctor`、`POST /api/ext/remote_control/doctor/fix` | 查询/启动网络诊断报告，以及 UAC 提权执行 `fix-net` 修复项 |
| `GET /api/ext/remote_control/relays/probe` | 在 Windows 侧通过 PowerShell TCP 探测自建中转延迟 |
| `GET / POST /api/ext/remote_control/skill` | 查询、安装或卸载 Claude Code / Codex 的 `remote-control` AI Skill |

## 局限与注意事项

- **仅限 Windows 10/11 WSL**：依赖 WSL Interop 与宿主机 `powershell.exe`，纯 Linux 宿主机或禁用 Interop 的 WSL 环境无法使用。
- **默认禁止非本机与跨站访问**：无登录认证场景下强制校验回环客户端、回环 `Host` 头与同源 `Origin` 头；在局域网开放控制台时请勿开启 `allow_non_local`。
- **控制对象与窗口形式限制**：远程桌面（`view`）与远程终端（`shell`）仅支持控制桌面端对端，无法控制手机/平板或在本机处于 `host_only` 模式时发起控制；远程控制界面在 Windows 宿主机桌面原生窗口中打开，而非嵌入网页画布。
- **UAC 与后台服务前提**：后台服务安装/卸载及 `fix-net` 网络修复需要 Windows 宿主机桌面人工确认 UAC；`boot`、`lock`、`awake` 开关需先安装后台服务方可使用。
- **更新与服务作业互斥**：更新作业或服务安装/卸载作业运行期间会阻塞其他修改操作与状态探测，避免干扰更新器暂存文件。

## 开发版本预告（未上架 1.3.6）

以下能力仅存在于本地开发中的 `1.3.6` 源码，尚未发布至插件市场 `index.json`（当前市场版本为 `0.3.0`）：

- **被控隐私遮罩开关（`privacy-overlay`）**：在常规开关中新增 `privacy-overlay`（`0.3.0` 的 `SWITCHES` 仅包含 `public`、`lan`、`boot`、`lock`、`awake`）。
- **弹窗 `uqr` SVG 二维码与自动关闭**：新增 `PairCode.vue` 弹窗组件渲染 `uqr` SVG 二维码，并在连接码被使用或过期后自动关闭（`0.3.0` 仅在 `PairPanel.vue` 面板内渲染二维码）。
- **实时媒体路由与延迟展示**：远程桌面会话接口返回 `route`（`direct` / `relay` / `public`）与实时延迟（`0.3.0` 不返回 `route`）。
- **自建中转控制与原生测速**：`POST /api/ext/remote_control/node` 新增 `relay-no-primary`（取消主中转）与 `relay-probe`（原生延迟探测）。
- **活动会话与文件传输更新保护**：执行 `POST /api/ext/remote_control/update` 前自动校验当前无活动控制会话与文件传输。
- **网络诊断扩展**：`doctor` 诊断卡片新增 DNS 劫持与代理 TUN / Fake-IP 检测项。
