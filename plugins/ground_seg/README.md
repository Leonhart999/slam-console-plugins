[← 返回插件目录](../../README.md) · [控制台本体 (slam-autonav-console)](https://github.com/Leonhart999/slam-autonav-console)

# 地面分割（`ground_seg`）

使用 Patchwork++ 将 3D 地图点云分割为地面点与非地面点，并依据各点相对当地地面的高度重新生成 2D 占据栅格地图，保持原地图尺寸、分辨率与原点不变。

| 项目 | 说明 |
| --- | --- |
| 插件 ID | `ground_seg` |
| 当前版本 | `0.1.0`（2026-11-25） |
| 插件接口版本 | `api: 1` |
| 分发方式 | 市场插件（通过 `slam-console-plugins` 市场 `index.json` 与 `bundled-ground_seg-v0.1.0` 分发） |
| 许可证 | MIT（上游 Patchwork++ 为 BSD-2-Clause） |
| 源码仓库 | [Leonhart999/slam-autonav-console (`robot_console/plugins/ground_seg`)](https://github.com/Leonhart999/slam-autonav-console/tree/main/robot_console/plugins/ground_seg) |
| 上游项目 | [url-kaist/patchwork-plusplus](https://github.com/url-kaist/patchwork-plusplus) |
| Python 依赖 | `pypatchworkpp==1.4.1`、`numpy>=1.23,<3`、`pillow>=9`、`pyyaml>=6` |
| 界面入口 | 侧边栏插件页面「地面分割 / Ground segmentation」（`#/ext/ground_seg/main`） |

## 简介与适用场景

常规 2D 栅格投影通常按全局固定高度区间切片，当场景中存在坡道、起伏不平的地面，或建图结果存在整体倾斜与高度漂移时，容易把地面误判为障碍物，或漏检低矮障碍。

`ground_seg` 基于 Patchwork++ 对 3D 地图点云做局部地面分割，再根据每个点相对当地地面的高度重建 2D 占据栅格，同时严格沿用原 `map.yaml` 的宽高、分辨率与原点，确保已有导航目标点与仿真场景配置可直接复用。结果支持三视图预览与点云导出，确认后再以非破坏性方式另存为新版本地图。

适用场景：

- 含坡道、地下车库、室外园区等起伏地形的 2D 导航栅格重建。
- 存在轻微倾斜或 z 轴高度漂移的 3D 点云地图修复。
- 需要在不破坏原地图、不改变地图坐标系和已有目标点的前提下，对比与优化占据栅格质量。

## 实测效果

![地面分割实测效果](../../docs/images/plugin_ground_seg.png)

## 核心功能

- **双数据源地面分割**
  - `auto`（默认）：目标地图带原始扫描记录时优先使用 `scans` 模式，否则自动回退到 `map` 模式。
  - `scans` 模式：在 body 坐标系下逐帧对原始扫描运行 Patchwork++，将分割结果在地图坐标系按体素投票，再把标签映射回 `map.pcd`，从而保留既有动态物体清理结果。
  - `map` 模式：沿建图轨迹每隔 `step` 米截取半径 `radius` 的局部圆盘点云，变换至位姿坐标系分割后逐点投票。
- **传感器高度自动估计**
  - 当 `sensor_height` 设为 `0` 时，自动从最多约 40 个采样帧/位姿中筛选水平距离 `1.0–6.0 m`、`z` 位于 `-5.0` 至 `-0.05 m` 的点，取最密 `2 cm` 高度层的中位数作为传感器离地高度。
- **基于当地地面高度重建 2D 栅格**
  - 保持原 `map.yaml` 的尺寸、分辨率与原点不变。
  - 统计每格地面点的平均高度，并按 4 邻域均值向外扩散至 `fill` 米以覆盖局部无地面点区域。
  - 非地面点相对当地地面高度落在 `[obs_min, obs_max]` 且点数 `>= min_points` 的栅格标记为 `OCCUPIED`（`0`）；存在地面点且非障碍的栅格标记为 `FREE`（`254`）；可选执行 `closing` 次形态学闭运算（膨胀后腐蚀）填补空闲区小空洞；其余栅格标记为 `UNKNOWN`（`205`）。
- **结果统计与三视图预览**
  - 展示估计或指定的传感器高度、地面点与非地面点数、扫描帧数或取样位置数、新增与移除障碍格数、新旧栅格 `free` / `occupied` / `unknown` 占比及总耗时。
  - 支持在「新栅格」（`grid.png`）、「对比」（`diff.png`，红色为新增障碍，绿色为原障碍变空闲）与「分割结果」（`labels.png`，绿色为地面，红色为障碍，灰色为仅高于 `obs_max` 的点）三张预览图间切换。
- **产物导出与非破坏性派生保存**
  - 支持直接下载 `ground.pcd`、`nonground.pcd` 与 `result.json`。
  - 确认预览效果后，通过控制台派生接口将 `grid.bin` 另存为新版本地图，原地图不被修改。
- **独立虚拟环境离线异步执行**
  - 通过控制台通用任务框架在插件独立 Python venv 中运行 `worker.py`，按 `reading` → `segmenting` → `grid` → `writing` 阶段实时上报进度，全程本地离线计算，不发起外部网络请求。

## 前置条件

1. 在控制台「插件」页安装并启用「地面分割」，通过顶部 `PythonGate` 创建独立 Python 虚拟环境并安装依赖（`pypatchworkpp==1.4.1`、`numpy>=1.23,<3`、`pillow>=9`、`pyyaml>=6`）。
2. 目标地图必须为控制台文件夹类型地图（`kind == folder`），且同时包含 3D 点云 `map.pcd` 与 2D 栅格（`map.yaml` 及关联栅格图）。
3. 数据来源至少满足以下条件之一：
   - `scans` 模式：回放建图时已开启「保存原始扫描」，地图附带 `scans.bin`、`index.csv` 及匹配轨迹。
   - `map` 模式：地图附带建图轨迹文件（`data/scan_poses.tum` 或 `data/est.tum`）。

## 安装与使用流程

1. 在控制台「插件」页安装并启用「地面分割」，点击安装 Python 依赖，等待 `PythonGate` 状态变为就绪。
2. 从左侧边栏进入「地面分割」页面（`#/ext/ground_seg/main`）。
3. 在「地图与参数」面板中选择目标地图（下拉列表会标注各地图是否具备原始扫描与轨迹），选择数据来源（`auto` / `scans` / `map`）。
4. 按需调整基础参数（`sensor_height`、`obs_min`、`obs_max`、`min_points`、`closing`、`fill`）；如需细调体素、测距或采样间隔，展开「高级参数」进行配置。
5. 点击「开始分割」提交后台任务，在任务列表中查看 `reading` → `segmenting` → `grid` → `writing` 阶段进度。
6. 任务完成后核对 KPI 指标，并在「新栅格」「对比」「分割结果」三张预览图间切换检查；需要进一步分析时可下载 `ground.pcd`、`nonground.pcd` 或 `result.json`。
7. 在「新版本名称」输入框中确认或修改名称（默认 `<原地图名>_ground`），点击「另存为新地图」生成派生地图版本，完成后可点击「去地图管理页」查看。

## 参数与配置说明

### 插件级设置（`plugin.yaml`）

无。`plugin.yaml` 未定义全局 `settings` 项，所有参数均在页面按次提交。

### 基础参数（UI 表单）

| 参数名 | 类型 | 默认值 | 范围 / 可选值 | 说明 |
| --- | --- | --- | --- | --- |
| `source` | enum | `auto` | `auto` / `scans` / `map` | 数据来源；`auto` 在存在原始扫描时优先走 `scans`，否则走 `map` |
| `sensor_height` | float | `0.0` | `0.0–5.0`（m） | 轨迹位姿（FAST-LIO body 系，通常为 IMU）离地高度；`0` 表示自动估计 |
| `obs_min` | float | `0.1` | `-1.0–3.0`（m） | 障碍物最低高度（相对当地地面），必须小于 `obs_max` |
| `obs_max` | float | `0.7` | `0.0–5.0`（m） | 障碍物最高高度（相对当地地面） |
| `min_points` | int | `2` | `1–100` | 判定为障碍格所需的最少非地面点数 |
| `closing` | int | `2` | `0–5` | 空闲区补洞的形态学闭运算迭代次数 |
| `fill` | float | `2.0` | `0.0–20.0`（m） | 无地面点栅格的当地地面高度 4 邻域外推距离 |

### 高级参数（UI 高级参数区）

| 参数名 | 类型 | 默认值 | 范围 | 说明 |
| --- | --- | --- | --- | --- |
| `voxel` | float | `0.05` | `0.02–0.5`（m） | 体素投票及地图点云去重分辨率 |
| `min_range` | float | `0.3` | `0.0–10.0`（m） | Patchwork++ 最近有效测距 |
| `max_range` | float | `30.0` | `5.0–120.0`（m） | Patchwork++ 最远有效测距 |
| `radius` | float | `20.0` | `5.0–60.0`（m） | `map` 模式下沿轨迹截取局部圆盘的半径 |
| `step` | float | `1.0` | `0.2–10.0`（m） | `map` 模式下沿轨迹取样的间隔距离 |
| `scan_stride` | int | `1` | `1–50` | `scans` 模式下每隔 `n` 帧取一帧原始扫描 |

### 派生保存参数

| 参数名 | 类型 | 默认值 | 校验规则 | 说明 |
| --- | --- | --- | --- | --- |
| `name` | string | `<原地图名前56字符>_ground` | `^[A-Za-z0-9_-]{1,64}$` | 另存为新版本地图的名称 |

## 输入、输出与接口

### 输入

- 控制台文件夹地图中的 `map.pcd`（ASCII 或 binary PCD）、`map.yaml` 及关联 2D 栅格图像。
- `scans` 模式：地图关联的原始扫描记录（`scans.bin` + `index.csv`）及对应轨迹。
- `map` 模式：地图目录中的建图轨迹（`data/scan_poses.tum` 或 `data/est.tum`）。

### 输出产物

任务目录输出文件（均可通过 `GET /api/ext/ground_seg/jobs/{id}/files/{filename}` 下载）：

| 文件名 | 格式 / 说明 |
| --- | --- |
| `grid.bin` | `uint8` 原始栅格数据（值 `0` / `205` / `254`，行序与 `map.pgm` 一致） |
| `grid.png` | 重建后的 2D 占据栅格预览图 |
| `diff.png` | 新旧栅格对比图（红 = 新增障碍，绿 = 原障碍变空闲） |
| `labels.png` | 分割标签俯视图（绿 = 地面，红 = 障碍，灰 = 仅高于 `obs_max` 的点） |
| `ground.pcd` | 地面点云（binary PCD，字段 `x y z`） |
| `nonground.pcd` | 非地面点云（binary PCD，字段 `x y z`） |
| `result.json` | 完整运行摘要（数据来源、传感器高度、点数、新旧栅格统计、变化计数、参数与用时） |

派生地图产物：调用保存接口后，内部通过 `POST /api/maps/{map}/derive`（`grid_mode=replace`）创建新版本地图，原地图保持不变，派生 `note` 中记录 `source`、`sensor_height`、`params`、`cells`、`changes` 与任务 ID。

### HTTP 接口

| 方法与路径 | 说明 |
| --- | --- |
| `GET /api/ext/ground_seg/maps` | 列出同时包含点云与 2D 栅格的文件夹地图及其 `has_scans`、`has_trajectory` 状态 |
| `POST /api/ext/ground_seg/run` | 提交地面分割后台任务，请求体 `{map, source, params}` |
| `POST /api/ext/ground_seg/jobs/{jid}/save` | 将已完成任务的 `grid.bin` 另存为新版本地图，请求体 `{name}` |
| `GET /api/ext/ground_seg/jobs` | 列出后台任务（控制台插件框架提供） |
| `GET /api/ext/ground_seg/jobs/{jid}` | 查询单个任务状态与结果（控制台插件框架提供） |
| `POST /api/ext/ground_seg/jobs/{jid}/cancel` | 取消运行中的任务（控制台插件框架提供） |
| `DELETE /api/ext/ground_seg/jobs/{jid}` | 删除任务记录（控制台插件框架提供） |
| `GET /api/ext/ground_seg/jobs/{jid}/log` | 查看任务运行日志（控制台插件框架提供） |
| `GET /api/ext/ground_seg/jobs/{id}/files/{filename}` | 下载任务目录内的预览图、点云或 `result.json`（控制台插件框架提供） |
| `POST /api/plugins/ground_seg/python/install` | 安装插件独立 Python 虚拟环境依赖 |

## 局限与注意事项

- 2D 栅格总像元数上限为 `25,000,000`，超出时返回 `grid_too_large`。
- PCD 读取仅支持 `DATA ascii` 与 `DATA binary`，不支持 `binary_compressed`。
- Patchwork++ 固定关闭反射噪声滤波（`enable_RNR = False`），以避免不同激光雷达强度标定差异导致误滤。
- `scans` 模式下扫描与轨迹时间戳匹配容差固定为 `max_dt = 0.005 s`；`scans` 模式单帧或 `map` 模式单个局部圆盘的有效点数少于 `100` 时均会跳过；若最终未识别出任何地面点，任务失败并返回 `no_ground`。
- 既无原始扫描又无建图轨迹的地图无法运行分割。
- 派生新版本地图名称仅允许 1–64 位字母、数字、下划线和连字符（`^[A-Za-z0-9_-]{1,64}$`）。
