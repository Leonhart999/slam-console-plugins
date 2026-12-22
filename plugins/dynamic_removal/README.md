[← 返回插件目录](../../README.md) · [控制台本体 (slam-autonav-console)](https://github.com/Leonhart999/slam-autonav-console)

# 动态物体去除（`dynamic_removal`）

基于 DUFOMap 利用建图时录制的逐帧原始扫描与轨迹推导确定空闲空间，自动识别并剔除 `map.pcd` 中行人、车辆等移动物体留下的「鬼影」点，提供灰/红俯视对比预览，并可将清理后的静态点云另存为新版本地图。

| 项目 | 说明 |
| --- | --- |
| 插件 ID | `dynamic_removal` |
| 当前版本 | `0.1.0` |
| 插件接口版本 | `api: 1` |
| 分发方式 | 插件市场（`bundled-dynamic_removal-v0.1.0`） |
| 许可证 | MIT（上游算法库 DUFOMap 为 BSD-3-Clause） |
| 源码仓库 | [slam-autonav-console / robot_console/plugins/dynamic_removal](https://github.com/Leonhart999/slam-autonav-console/tree/main/robot_console/plugins/dynamic_removal) |
| 上游项目 | [KTH-RPL/dufomap](https://github.com/KTH-RPL/dufomap) |
| Python 依赖 | `dufomap==1.1.1`、`numpy>=1.23,<3`、`pillow>=9`、`pyyaml>=6` |
| 界面入口 | 侧边栏「动态物体去除 / Dynamic removal」（路径 `main`） |

## 简介与适用场景

在动态环境中建图时，走过的行人或移动车辆会在累积 3D 点云地图中留下拖影点，进而污染 2D 占据栅格并干扰后续定位与导航。本插件基于 DUFOMap 的空闲空间判定方法，对照建图过程中每一帧原始扫描观测到的无障碍区域，将落在确定空闲空间内的地图点标记为动态点并剔除。

处理过程采用非破坏性工作流：原始地图保持不变，清理结果可先通过俯视密度对比图核验，再通过控制台派生接口保存为新的地图版本（可选按静态点云重新投影 2D 栅格或保留原栅格）。

## 实测效果

![动态物体去除实测效果](../../docs/images/plugin_dynamic_removal.png)

## 核心功能

- **带原始扫描地图筛选**：通过 `GET /api/maps` 与 `GET /api/maps/{name}` 加载所有包含点云的目录型地图（`kind == 'folder'`），标注是否具备原始扫描数据（`has_scans`），默认选中第一张可用地图；缺少原始扫描的地图会提示并禁用运行。
- **原始扫描与轨迹对齐（`mapio.py` / `ScanRecording`）**：使用 `numpy.memmap` 读取 body 坐标系扫描二进制文件 `scans.bin`（每点 `float32 x y z intensity`）与 `index.csv`，按时间戳与 TUM 轨迹执行最近邻匹配（最大容差 `max_dt = 0.005 s`），自动跳过末尾截断帧并统计未匹配帧数。
- **DUFOMap 空闲空间建模与动态点分割（`worker.py`）**：按 `scan_stride` 与 `[min_range, max_range]` 过滤扫描点（少于 10 点的帧跳过），逐帧送入 `dufomap(resolution, d_s, d_p, num_threads=threads, hit_extension=True, ray_passthrough_hits=False)`，调用 `oncePropagateCluster(if_propagate=True, if_cluster=False)` 传播空闲空间，再对 `map.pcd` 调用 `mapper.segment()` 分离静态点云与动态点云。
- **灰/红俯视密度预览图生成**：输出最长边 `1600 px`（分辨率下限 `0.05 m`）的 `preview.png`，以灰度对数密度绘制保留静态点，以红色（并做 4 邻域膨胀以保证单点可见）标出将被移除的动态点。
- **指标展示、产物下载与无损派生保存**：展示使用帧数/总帧数、地图总点数、动态点数、动态点占比及耗时；支持直接下载 `static.pcd`、`dynamic.pcd`、`result.json`；通过控制台 `POST /api/maps/{map}/derive` 将 `static.pcd` 另存为新版本地图，支持选择按新点云重新投影 2D 栅格（`regrid`）或保留原栅格（`keep`），不修改原地图。

## 前置条件

1. 在插件页面顶部通过 `PythonGate` 为插件创建独立 Python 虚拟环境并安装依赖（`dufomap==1.1.1`、`numpy>=1.23,<3`、`pillow>=9`、`pyyaml>=6`）。
2. 目标地图必须为控制台目录型地图（`kind == 'folder'`），且同时包含 `map.pcd` 与建图时录制的原始扫描数据（`scans.bin`、`index.csv` 及 TUM 格式轨迹文件）。需在回放页建图时开启「保存原始扫描」后再保存地图。

## 安装与使用流程

1. 在控制台「插件」页从插件市场安装并启用「动态物体去除（`dynamic_removal`）」。
2. 从侧边栏打开「动态物体去除」页面；若顶部 `PythonGate` 提示依赖未就绪，点击安装等待环境准备完成。
3. 在「地图与参数」面板中选择一张带有「原始扫描」标记的地图。
4. 按场景调整体素大小（`resolution`）、命中膨胀（`d_s`）、未知膨胀格数（`d_p`）、最近/最远距离（`min_range` / `max_range`）与抽帧步长（`scan_stride`），点击「开始处理」。
5. 在下方任务列表中跟踪 `integrating` → `propagating` → `labelling` → `writing` 四个阶段的执行进度。
6. 任务完成后查看统计指标与灰/红俯视对比图，按需下载 `static.pcd`、`dynamic.pcd` 或 `result.json`。
7. 选择 2D 栅格处理方式（`regrid` 按新点云重新投影，或 `keep` 保留原栅格），填写新版本名称（默认 `<原地图名>_static`），点击「另存为新地图」；保存完成后可点击「去地图管理页」（`#/maps`）查看派生结果。

## 参数与配置说明

### 插件全局设置（`plugin.yaml`）

`plugin.yaml` 未定义插件级全局 `settings` 项，所有参数均按次在运行与保存阶段提交。

### 运行参数（`POST /api/ext/dynamic_removal/run`）

| 参数名 | 类型 | 默认值 | 范围 / 步长 | 说明 |
| --- | --- | --- | --- | --- |
| `resolution` | `float` | `0.1` | `0.05–0.5`（步长 `0.05`，单位 m） | DUFOMap 体素分辨率 |
| `d_s` | `float` | `0.2` | `0.0–1.0`（步长 `0.05`，单位 m） | 命中膨胀距离，扫描点周围该距离内不判为空闲 |
| `d_p` | `int` | `1` | `0–5` | 未知膨胀格数，周围该体素范围内存在未知空间时不视为确定空闲，越大越保守 |
| `min_range` | `float` | `0.3` | `0.0–5.0`（步长 `0.1`，单位 m） | 扫描点最近过滤距离 |
| `max_range` | `float` | `0.0` | `0.0–200.0`（步长 `5`，单位 m） | 扫描点最远过滤距离，`0` 表示不限制 |
| `scan_stride` | `int` | `1` | `1–20` | 抽帧步长，每隔 `n` 帧取 1 帧扫描参与计算 |
| `threads` | `int` | `0` | `0–64`（仅 API 支持，前端表单未暴露） | 传给 `dufomap` 的 `num_threads` 线程数 |

### 派生保存参数（`POST /api/ext/dynamic_removal/jobs/{jid}/save`）

| 参数名 | 类型 | 默认值 | 范围 / 约束 | 说明 |
| --- | --- | --- | --- | --- |
| `name` | `string` | `<原地图前57字符>_static` | 必填，正则 `^[A-Za-z0-9_-]{1,64}$` | 派生新版本地图名称 |
| `grid` | `enum` | `regrid` | `regrid` \| `keep` | `regrid` 按新静态点云重新投影 2D 栅格；`keep` 保留原地图 2D 栅格 |

## 输入、输出与接口

### 输入与输出产物

- **输入**：目标地图目录中的 `map.pcd`（支持 `ascii` 与 `binary` 格式），以及关联的原始扫描目录（`scans.bin`、`index.csv`）与 TUM 格式轨迹文件。
- **任务目录产物**（经 `GET /api/ext/dynamic_removal/jobs/{jid}/files/{name}` 下载）：
  - `static.pcd`：保留静态点云（binary PCD v0.7，字段 `x y z` float32，临时文件原子替换写入）。
  - `dynamic.pcd`：被识别并移除的动态点云（binary PCD v0.7，字段 `x y z` float32）。
  - `preview.png`：灰/红俯视对比密度图（最长边 1600 px）。
  - `result.json`：包含 `map`、`scans`、`scans_total`、`unmatched`、`points`、`static`、`dynamic`、`dynamic_ratio`、`preview` 几何信息、`seconds` 与 `params`。
- **派生地图输出**：调用保存接口后通过控制台 `POST /api/maps/{map}/derive` 在地图库创建新的派生地图版本，并附带工具标识与 JSON 格式处理摘要（`note`）。

### HTTP API 端点

| 方法与路径 | 说明 |
| --- | --- |
| `GET /api/ext/dynamic_removal/maps` | 列出控制台所有带点云的目录型地图及 `has_scans`、`has_grid` 等信息 |
| `POST /api/ext/dynamic_removal/run` | 校验参数并提交 DUFOMap 清理后台任务（请求体 `{map, params}`） |
| `POST /api/ext/dynamic_removal/jobs/{jid}/save` | 将已完成任务的 `static.pcd` 另存为新版本地图（请求体 `{name, grid}`） |
| `GET /api/ext/dynamic_removal/jobs` | 列出后台任务 |
| `GET /api/ext/dynamic_removal/jobs/{jid}` | 查询单个任务状态与结果 |
| `POST /api/ext/dynamic_removal/jobs/{jid}/cancel` | 取消运行中的任务 |
| `DELETE /api/ext/dynamic_removal/jobs/{jid}` | 删除任务记录 |
| `GET /api/ext/dynamic_removal/jobs/{jid}/log` | 查看任务运行日志 |
| `GET /api/ext/dynamic_removal/jobs/{jid}/files/{name}` | 下载任务产物文件（`static.pcd`、`dynamic.pcd`、`preview.png`、`result.json`） |
| `POST /api/plugins/dynamic_removal/python/install` | 安装插件独立 Python 虚拟环境依赖 |

## 局限与注意事项

- **强依赖原始扫描记录**：没有 `scans.bin`、`index.csv` 与轨迹文件的普通点云地图无法运行本插件。
- **时间戳对齐容差**：扫描帧与轨迹按时间戳最近邻对齐，容差固定为 `0.005 s`，超出容差的帧会被跳过；若全部帧均未匹配则任务报错中止。
- **外参平移假设**：射线起点直接使用轨迹位姿原点（如 FAST-LIO body frame），未做 LiDAR 到 body 的外参平移补偿（假定偏移远小于 DUFOMap 膨胀距离）。
- **PCD 格式与字段限制**：`mapio.py` 仅支持读取 `ascii` 与 `binary` 格式的 PCD，不支持 `binary_compressed`；写出的 `static.pcd` 与 `dynamic.pcd` 仅保留 `x y z` 三个 float32 字段，原 PCD 中的 `intensity` 或颜色等附加字段不会保留。
- **性能与平台依赖**：较小的 `resolution` 或大量扫描帧会显著增加内存占用与计算耗时；前端界面未暴露 `threads` 线程数参数。算法库 `dufomap==1.1.1` 为 C++ 扩展 Python 包，主要面向 Linux/WSL 环境。
