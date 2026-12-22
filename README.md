<h1 align="center">SLAM &amp; AutoNav Console Plugins</h1>

<p align="center"><strong>简体中文</strong> · <a href="README.en.md">English</a></p>

<p align="center">
  <a href="#索引格式"><img src="https://img.shields.io/badge/Plugin_API-v1-22314e" alt="Plugin API v1"></a>
  <a href="#插件目录"><img src="https://img.shields.io/badge/Plugins-10-0369a1" alt="10 Plugins"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-f59e0b" alt="MIT License"></a>
</p>

<p align="center"><strong><a href="https://github.com/Leonhart999/slam-autonav-console">SLAM &amp; AutoNav Console</a> 的官方插件市场索引与说明文档库</strong></p>

<p align="center"><a href="#插件目录">插件目录</a> · <a href="#安装与使用">安装方式</a> · <a href="#添加或更新插件">开发与收录</a> · <a href="#友链--相关仓库">控制台本体友链</a></p>

本仓库维护控制台「插件 → 插件市场」读取的 [`index.json`](index.json) 索引、各插件的详细文档以及索引校验工具。索引同时收录两类插件：

- **内置 + 市场（Bundled + Market）**：在控制台 v0.7.0 中，仅 `ai_assistant`（以及未上架市场的示例插件 `hello_console`）列入 `BUNDLED_PLUGIN_IDS` 随控制台本体内置分发；`ai_assistant` 同时以 `bundled-ai_assistant-v<version>` Release 附件上架到本仓库，支持在不重装控制台的情况下独立更新。
- **市场（Market）**：需通过插件市场安装的插件，包括两类来源——源码位于控制台主仓库 `robot_console/plugins/`、通过本仓库 `bundled-<id>-v<version>` Release 附件分发的 4 个插件（`bag_convert`、`dynamic_removal`、`eye_care_ui`、`ground_seg`），以及在各自独立仓库维护、通过 `console-<id>-v<version>` Release 附件分发的外部插件。

![控制台插件市场界面](docs/images/plugins_market.png)

## 插件目录

### 分类速览

- **地图后处理与分析**：[`dynamic_removal`](plugins/dynamic_removal/README.md)（动态物体去除）、[`ground_seg`](plugins/ground_seg/README.md)（地面分割）、[`map_eval`](plugins/map_eval/README.md)（地图质量评估）、[`loop_closures`](plugins/loop_closures/README.md)（回环检查）、[`map_merge`](plugins/map_merge/README.md)（地图拼接配准）
- **数据与工作流工具**：[`bag_convert`](plugins/bag_convert/README.md)（ROS1 到 ROS2 数据包转换）
- **导航扩展**：[`multi_floor_nav`](plugins/multi_floor_nav/README.md)（多楼层导航）
- **智能助手、主题与远程控制**：[`ai_assistant`](plugins/ai_assistant/README.md)（AI 助手）、[`eye_care_ui`](plugins/eye_care_ui/README.md)（护眼防蓝光 UI）、[`remote_control`](plugins/remote_control/README.md)（远程控制）

### 全部插件总表

| 插件 | 版本 | 分发方式 | 上游 / 许可证 | 简介 | 文档 |
|---|---|---|---|---|---|
| `ai_assistant` AI 助手 | `0.6.0` | 内置 + 市场 | 原创 / MIT（可选内置 CLIProxyAPI v8.1.2） | 页头浮动聊天面板，接入自配 OpenAI/Anthropic 模型服务或内置 CPA OAuth 账号，支持 14 个只读工具、4 个受控运行工具、历史检索与用量统计。 | [详细文档](plugins/ai_assistant/README.md) |
| `bag_convert` 数据包转换 | `0.1.0` | 市场 | [ternaris/rosbags](https://gitlab.com/ternaris/rosbags) (Apache-2.0) / MIT | 将 ROS1 `.bag`（含 Livox `CustomMsg`）转换为 ROS2 sqlite3 或 MCAP 数据包，直接输出到控制台回放页。 | [详细文档](plugins/bag_convert/README.md) |
| `dynamic_removal` 动态物体去除 | `0.1.0` | 市场 | [KTH-RPL/dufomap](https://github.com/KTH-RPL/dufomap) (BSD-3) / MIT | 基于 DUFOMap 利用建图原始扫描剔除行人、车辆等移动物体残影，并另存为清理后的派生地图版本。 | [详细文档](plugins/dynamic_removal/README.md) |
| `eye_care_ui` 护眼防蓝光 UI | `0.1.0` | 市场 | 原创 / MIT | 为控制台新增暖琥珀低蓝光主题与可调全屏光学滤镜层，支持 5 档暖度基底、滤光强度与对比度柔化。 | [详细文档](plugins/eye_care_ui/README.md) |
| `ground_seg` 地面分割 | `0.1.0` | 市场 | [url-kaist/patchwork-plusplus](https://github.com/url-kaist/patchwork-plusplus) (BSD-2) / MIT | 使用 Patchwork++ 分割地面与非地面点云，并按相对当地地面高度重建 2D 占据栅格，适合坡道与不平地面。 | [详细文档](plugins/ground_seg/README.md) |
| `loop_closures` 回环检查 | `0.1.0` | 市场 | [PRBonn/MapClosures](https://github.com/PRBonn/MapClosures) (MIT) / MIT | 在带原始扫描的地图中检测建图重访回环并可选 KISS-ICP 细配准，无真值即可量化里程计平面、高度与航向漂移。 | [详细文档](plugins/loop_closures/README.md) |
| `map_eval` 地图质量评估 | `0.1.0` | 市场 | [koide3/small_gicp](https://github.com/koide3/small_gicp) (MIT) / MIT | 使用 small_gicp 将估计地图与参考点云配准，计算精度、完整度、准确率、F 值与倒角距离并输出误差俯视图。 | [详细文档](plugins/map_eval/README.md) |
| `map_merge` 地图拼接配准 | `0.1.0` | 市场 | [MIT-SPARK/KISS-Matcher](https://github.com/MIT-SPARK/KISS-Matcher) (MIT) / MIT | 无需初始位姿用 KISS-Matcher 全局配准两张不同会话 3D 地图并用 small_gicp 精配准，预览重叠后合并派生新版本。 | [详细文档](plugins/map_merge/README.md) |
| `multi_floor_nav` 多楼层导航 | `0.4.0` | 市场 | 原创 / MIT | 标定楼层地图、电梯交接点与目的地，支持人工转运或 Open-RMF 自动乘梯（轮式里程计对接、扇区避障、AMCL 收敛与断电恢复）。 | [详细文档](plugins/multi_floor_nav/README.md) |
| `remote_control` 远程控制 | `0.3.0` | 市场 | [Peteroooooooo/remote-control](https://github.com/Peteroooooooo/remote-control) (Apache-2.0) / Apache-2.0 | 在 WSL 控制台对应的 Windows 10/11 宿主机上安装并管理 Remote Control P2P 远程桌面，复刻原生大厅、二维码配对、网络诊断与后台服务。 | [详细文档](plugins/remote_control/README.md) |

## 安装与使用

在已部署的控制台网页中按以下步骤安装和更新插件：

1. **浏览与安装**：打开侧边栏 **插件 → 插件市场**，控制台拉取本仓库的 `index.json`。点击安装后，控制台下载对应插件 zip，校验文件大小与 SHA-256 哈希，并解压至本地插件目录。
2. **启用与重启**：新安装的插件默认处于禁用状态；在已安装列表中启用插件，然后重启控制台使后端路由与前端页面生效。
3. **安装独立 Python 依赖**：包含第三方算法包的插件（如 `bag_convert`、`dynamic_removal`、`ground_seg`、`loop_closures`、`map_eval`、`map_merge`）会在插件页顶部提示创建独立 Python 虚拟环境（`PythonGate`），点击安装即可将 `requirements` 隔离安装到该插件专属 venv，不污染控制台与 ROS 2 环境。
4. **独立更新**：市场出现新版本时，可直接在 **插件 → 插件市场** 覆盖更新，重启控制台后生效；内置插件也可以通过市场单独升级而无需重装控制台本体。

## 相关仓库

- **[SLAM and AutoNav Console（控制台本体仓库）](https://github.com/Leonhart999/slam-autonav-console)**：基于 ROS 2 Humble 与 Gazebo Fortress 的激光雷达 SLAM 建图、Nav2 导航与 `evo` 轨迹评估 Web 控制台。
- **[控制台在线只读预览](https://leonhart999.github.io/slam-autonav-console/console/)**：无需本地 ROS 2 后端，直接在浏览器中体验控制台页面、已保存地图、评估图表与插件市场目录。
- **[控制台最新版下载](https://github.com/Leonhart999/slam-autonav-console/releases/latest)**：获取最新的控制台发布版本与更新说明。

## 仓库结构

```text
slam-console-plugins/
├── index.json               # 控制台插件市场读取的主索引文件（format: 1）
├── plugins/
│   └── <id>/
│       └── README.md        # 各插件的功能、参数、API 与使用说明
├── docs/
│   └── images/              # 插件预览与效果截图
├── tools/
│   └── add_entry.py         # 校验并写入/更新 index.json 的命令行脚本
├── CONTRIBUTING.md          # 插件开发规范、UI 设计要求与提交流程
├── README.md                # 简体中文说明（本文件）
├── README.en.md             # 英文说明
└── LICENSE                  # MIT 许可证
```

## 索引格式

`index.json` 为每个插件保留一条最新版本记录：

```json
{
  "format": 1,
  "name": "SLAM & AutoNav console plugins",
  "updated": "2026-12-02",
  "plugins": [
    {
      "id": "map_eval",
      "version": "0.1.0",
      "api": 1,
      "name": { "zh": "地图质量评估", "en": "Map quality evaluation" },
      "description": { "zh": "...", "en": "..." },
      "author": "Leonhart999",
      "license": "MIT",
      "homepage": "https://...",
      "source": "https://...",
      "upstream": "https://...",
      "requirements": ["small_gicp==1.0.1", "numpy>=1.23,<3"],
      "url": "https://github.com/<owner>/<repo>/releases/download/console-map_eval-v0.1.0/map_eval-0.1.0.zip",
      "sha256": "<64 hex digits>",
      "size": 79707,
      "published": "2026-11-21"
    }
  ]
}
```

- `api`：插件所需的控制台插件接口版本号（当前为 `1`）；控制台不支持时会标记为不兼容。
- `requirements`：安装前展示给用户的 PEP 508 依赖列表，确认后安装到该插件的独立 Python venv。
- `sha256` / `size`：下载插件 zip 后由控制台强制校验的完整性信息。

## 添加或更新插件

1. **打包插件**：先构建插件前端页面（生成 `ui/plugin.js` 与 `ui/plugin.css`），再按插件源码位置执行对应打包脚本：
   - **独立插件仓库**：
     ```bash
     python3 robot_console_plugin/package.py <id>
     ```
     生成可复现的 `dist/<id>-<version>.zip` 与 `dist/<id>-<version>.entry.json`。
   - **控制台主仓库内插件**（`slam-autonav-console/robot_console/plugins/`）：在 `robot_console/` 目录下执行
     ```bash
     python3 tools/package_shipped_plugins.py [id ...]
     ```
     生成 `dist/shipped_plugins/<id>-<version>.zip` 与对应的 `.entry.json`（默认使用 `bundled-` 标签前缀）。
2. **发布 GitHub Release**：
   - 独立插件仓库：在插件所在仓库创建标签为 `console-<id>-v<version>` 的 Release，并上传 `dist/<id>-<version>.zip`。
   - 控制台主仓库内插件：在本仓库（`slam-console-plugins`）创建标签为 `bundled-<id>-v<version>` 的 Release，并上传对应的 `<id>-<version>.zip`。
3. **更新市场索引**：在本仓库执行校验并写入脚本，提交并推送 `index.json`：
   ```bash
   python3 tools/add_entry.py path/to/<id>-<version>.entry.json --check-url
   ```
   `--check-url` 会实际下载对应 Release 附件并核对文件大小与 SHA-256。

完整的插件接口规范见控制台仓库的 `docs/plugins.md`；开发约束、隔离规则、UI 设计规范与提交检查清单见 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

## 许可证

本仓库中的索引文件、文档与工具脚本采用 [MIT 许可证](LICENSE)。每个插件遵循其自身声明的许可证（见 `index.json` 对应条目与插件文档），插件封装的各上游开源项目保留各自原有许可证。
