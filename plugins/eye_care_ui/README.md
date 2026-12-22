[← 返回插件目录](../../README.md) · [控制台本体 (slam-autonav-console)](https://github.com/Leonhart999/slam-autonav-console)

# 护眼防蓝光 UI（`eye_care_ui`）

为控制台提供「护眼防蓝光」低色温暖琥珀纸感外观主题与全屏光学防蓝光滤镜层，支持页头一键切换及暖度、滤光强度与对比度柔化的实时调节。

| 属性 | 说明 |
| --- | --- |
| 插件 ID | `eye_care_ui` |
| 当前版本 | `0.1.0`（市场发布日期：`2026-11-25`） |
| 插件接口版本 | `api: 1` |
| 分发方式 | 插件市场（`bundled-eye_care_ui-v0.1.0`） |
| 许可证 | `MIT` |
| 源码仓库 | [Leonhart999/slam-autonav-console (`robot_console/plugins/eye_care_ui`)](https://github.com/Leonhart999/slam-autonav-console/tree/main/robot_console/plugins/eye_care_ui) |
| 上游项目 | 无（由 Leonhart999 为 SLAM & AutoNav Console 原创开发） |
| Python 依赖 | 无（`requirements: []`，后端仅依赖控制台内置 FastAPI 路由注册） |
| 界面入口 | 控制台外观切换器「护眼防蓝光」（`eye_care`）主题 + 页头一键开关按钮（`HeaderToggle.vue`）+ 侧边栏「护眼防蓝光」（`#/ext/eye_care_ui/main`） |

## 简介与适用场景

`eye_care_ui` 面向长时间运行 SLAM 建图、参数调试与导航监控的场景，将控制台默认的冷青蓝界面配色替换为低色温暖琥珀纸感底色与深棕文字，并叠加可独立关闭的全屏防蓝光滤镜层，在减轻视觉疲劳的同时保持 2D/3D 场景与图表辨识度。

## 核心功能

### 低蓝光暖色主题（`eye_care`）

- 注册浅色系主题 `eye_care`（`base: 'light'`，默认底色 `#efe6d1`）。
- 完整覆写控制台语义 CSS 变量（`EYE_CARE_TOKENS`）、Element Plus 主色系（`#9a5b13`）、2D/3D 场景配色（`EYE_CARE_SCENE`，含高度色带、网格、轨迹线、扫描点与底板色调）以及图表配色（`EYE_CARE_CHARTS` 8 组暖色/森林绿序列与坐标轴样式）。

### 页头一键开关（`HeaderToggle.vue`）

- 在控制台页头提供带状态圆点指示器与提示气泡的快捷按钮，点击时以按钮中心为动画原点，在护眼模式（`eye_care`）与默认浅色主题（`light`）间快速切换。

### 5 档校准暖琥珀纸感基底（`LEVELS` 1–5）

代码按 WCAG `>= 4.5:1` 文字对比度校准并实时写入 16 个根 CSS 变量：

| 档位 | 名称 | 底色 | 基准等效色温倾向 |
| --- | --- | --- | --- |
| `1` | 微暖纸白 | `#f7f3ea` | `5200 K` |
| `2` | 柔米护眼 | `#f4eedf` | `4600 K` |
| `3`（默认） | 经典琥珀 | `#efe6d1` | `4100 K` |
| `4` | 夜间暖黄 | `#eae0c8` | `3600 K` |
| `5` | 深度护眼 | `#e5d8bc` | `3200 K` |

### 全屏光学防蓝光滤镜层（`#eye-care-blue-filter-overlay`）

- 固定全屏挂载，`z-index: 99999`，设置 `pointer-events: none`（不拦截鼠标交互与急停按钮），采用 `mix-blend-mode: multiply`。
- 按滤光强度动态叠加暖琥珀遮罩 `rgba(255, 198, 92, alpha)`（`alpha` 上限 `0.28`）与 `backdrop-filter: sepia(...) contrast(...)`。
- 支持独立关闭，在需要准确辨别点云或图像颜色时仅保留暖色主题。

### 高对比炫光柔化（`softContrast`）

- 降低纯黑白反差（滤镜层开启时应用 `contrast(0.95)`，仅开启柔光时应用 `contrast(0.96)`）并柔化舞台高光背景，减轻夜间视觉疲劳。

### 控制与预览页（`Page.vue`）

- 实时展示 3 项估算 KPI：蓝光衰减估算（`12%`–`82%`）、等效色温倾向（`2700`–`5200 K`）、对比度策略（`95/100`）。
- 提供主题切换（开启护眼 / 恢复默认浅色 / 切换至深色）、恢复默认参数按钮，以及 6 块实时色卡与示例状态标签预览。

### 启动默认值与自动切换（`backend.py` / `applyBackendDefaults`）

- 首次打开且当前浏览器无本地偏好记录时，自动读取后端配置的默认暖度与滤光强度。
- 开启 `auto_apply_on_load` 后，控制台启动时若当前非护眼主题将自动切换至 `eye_care`。

## 前置条件

- 在控制台「插件」页从插件市场安装并启用 `eye_care_ui` 插件即可使用，无需外部网络或额外 Python 依赖。
- 浏览器需支持 CSS 自定义属性、`mix-blend-mode: multiply` 与 `backdrop-filter`。

## 安装与使用流程

1. 在控制台「插件」页从插件市场安装并启用「护眼防蓝光 UI」，刷新或重启控制台。
2. 直接点击控制台页头「护眼模式」按钮，或在外观切换器中选择「护眼防蓝光」立即开启护眼主题。
3. 从侧边栏进入「护眼防蓝光」页面（`#/ext/eye_care_ui/main`），在「防蓝光参数调节」面板选择 1–5 档暖琥珀基底，并拖动滑块调节 `0`–`80%` 蓝光过滤强度。
4. 按使用场景开关「启用全屏防蓝光滤镜层」（需要精确辨别点云或图像颜色时可关闭）与「柔化高对比炫光」，通过页面下方的 KPI 卡片与 6 块实时色卡核对观感。
5. 如需调整初始默认值或每次打开控制台自动启用，可在「插件 → 设置」中修改 `default_filter_strength`、`default_warmth` 与 `auto_apply_on_load`。

## 参数与配置说明

### 插件设置（`plugin.yaml`，「插件 → 设置」）

| 参数 | 类型 | 默认值 | 范围 / 步长 | 说明 |
| --- | --- | --- | --- | --- |
| `default_filter_strength` | integer | `40` | `0`–`80`，步长 `5` | 默认防蓝光过滤强度（%） |
| `default_warmth` | integer | `3` | `1`–`5`，步长 `1` | 默认色温暖度档位（`1` 微暖纸白，`5` 深琥珀） |
| `auto_apply_on_load` | boolean | `false` | `true` / `false` | 控制台启动时若当前非护眼主题，是否自动切换至护眼主题 |

### 页面实时参数（保存于 `localStorage['robot_console.eye_care_ui.prefs']`）

| 参数 | 类型 | 默认值 | 范围 / 约束 | 说明 |
| --- | --- | --- | --- | --- |
| `warmth` | integer | `3` | `1`–`5` | 暖琥珀纸感基底档位 |
| `strength` | integer | `40` | `0`–`80%`，步长 `5%` | 防蓝光滤镜层强度（仅 `overlayEnabled` 为 `true` 时可调） |
| `overlayEnabled` | boolean | `true` | `true` / `false` | 是否启用全屏防蓝光滤镜层 |
| `softContrast` | boolean | `true` | `true` / `false` | 是否启用高对比炫光柔化 |

## 输入、输出与接口

### 输入与产物

- **输入**：后端插件设置项（`default_filter_strength`、`default_warmth`、`auto_apply_on_load`）与用户在插件页/页头按钮的交互操作。
- **运行时输出**：动态覆写 `document.documentElement` 的 16 项 CSS 变量、挂载/更新全屏非交互滤镜层 DOM 节点 `#eye-care-blue-filter-overlay`，并将页面偏好写入浏览器 `localStorage['robot_console.eye_care_ui.prefs']`。
- **磁盘产物**：无新增本地数据文件或派生地图产物（纯前端渲染 + 轻量配置读取接口，前端构建产物为 `ui/plugin.js` 与 `ui/plugin.css`）。

### HTTP API 端点（`/api/ext/eye_care_ui/...`）

| 方法与路径 | 说明 |
| --- | --- |
| `GET /api/ext/eye_care_ui/config` | 返回插件设置的默认防蓝光强度、默认暖度档位与启动自动切换开关 |

## 局限与注意事项

- **本地偏好优先级**：页面实时调节参数仅保存在当前浏览器的 `localStorage`，不跨浏览器或设备同步；一旦本浏览器存在本地偏好记录，后续修改「插件 → 设置」中的默认暖度或强度不会覆盖本地偏好。
- **估算值说明**：页面显示的「蓝光衰减估算」与「等效色温倾向」为基于档位与强度的软件经验估算值，非物理光谱测量结果，不能替代硬件级护眼或专业校色。
- **主题变体限制**：仅提供浅色基底护眼主题（`base: 'light'`），不包含深色护眼变体；页头快捷按钮关闭护眼模式时固定切回默认浅色（`light`），切换深色主题需在插件页或控制台外观切换器中操作。
- **滤镜层与色彩精度**：全屏滤镜层依赖浏览器 `mix-blend-mode: multiply` 与 `backdrop-filter` 渲染，对颜色精度要求高的 3D 点云或地图视觉检查场景建议关闭滤镜层。
- **隐私与网络**：插件完全在本地运行，不采集用户数据，也不发起任何外部网络请求。
