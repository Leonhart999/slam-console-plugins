[← 返回插件目录](../../README.md) · [控制台本体 (slam-autonav-console)](https://github.com/Leonhart999/slam-autonav-console)

# 地图拼接配准（`map_merge`）

无需初始位姿猜测，使用 KISS-Matcher 与 small_gicp 对两张不同会话或坐标系的 3D 点云地图执行全局 6-DoF 配准、精配准、重叠可视化与体素去重合并，并另存为控制台新导航地图版本。

| 项目 | 说明 |
|---|---|
| 插件 ID | `map_merge` |
| 当前版本 | `0.1.0` |
| 插件接口版本 | `api: 1` |
| 分发方式 | 插件市场（`index.json` 发布包 `map_merge-0.1.0.zip`） |
| 许可证 | `MIT`（上游 KISS-Matcher 与 small_gicp 均为 `MIT`） |
| 源码仓库 | [Leonhart999/KISS-Matcher (`robot_console_plugin/map_merge`)](https://github.com/Leonhart999/KISS-Matcher/tree/main/robot_console_plugin/map_merge) |
| 上游项目 | [MIT-SPARK/KISS-Matcher](https://github.com/MIT-SPARK/KISS-Matcher)、[koide3/small_gicp](https://github.com/koide3/small_gicp) |
| Python 依赖 | `kiss-matcher==1.0.2`、`small_gicp==1.0.1`、`numpy>=1.23,<3`、`pillow>=9`、`pyyaml>=6` |
| 界面入口 | 侧边栏插件页面「地图拼接配准 / Map alignment」（`#/ext/map_merge/main`） |

## 简介与适用场景

`map_merge` 用于将两次独立建图会话或不同起始坐标系下的 3D LiDAR 点云地图拼接为统一地图，典型场景包括：

- 分段采集大场景后，在无人工初值条件下将子地图拼合为完整导航地图。
- 机器人从不同出生点、存在大平移或 180° 任意偏航角差异的两次建图结果对齐合并。
- 合并前通过配准前后重叠俯视图与双向重叠率指标核验对齐质量，确认无误后再非破坏性地派生为新地图版本。

## 实测效果

![地图拼接配准实测效果](../../docs/images/plugin_map_merge.png)

## 核心功能

### 1. 无初值全局 6-DoF 配准（KISS-Matcher）
- 使用 `kiss-matcher==1.0.2` 执行 Faster-PFH 特征提取、ROBIN 异常值剔除与 GNC / Quatro 求解器估计刚体变换 `T_target_source`，并对旋转矩阵执行 SVD 正交化防护。
- 支持大平移、任意 180° 偏航角差异及部分重叠场景；当 `merge_voxel < 0.45 * voxel_size` 时自动预降采样至 `0.5 * voxel_size` 以加速特征提取。
- 对地面机器人（主要差异在平面偏航角）可开启 `use_quatro` 求解器；3D 任意姿态场景保持关闭以使用完整 6-DoF 求解。

### 2. small_gicp 精配准
- 默认以 KISS-Matcher 全局位姿为初值，使用 `small_gicp==1.0.1` 运行 `GICP` 或 `VGICP`（构建分辨率为 `max(1.0, 4.0 * refine_voxel)` 的 `GaussianVoxelMap`），将残余配准误差进一步收敛至厘米级。

### 3. 双向重叠率诊断与自动告警
- 在距离阈值 `overlap_tau` 下分别计算配准前（单位阵）、全局配准后与精配准后的双向重叠率（`source_overlap` / `target_overlap`）、内点数，以及源点到目标内点的 `inlier_rmse`、`inlier_median`、`inlier_p95`。
- 自动检测并展示 4 类异常告警：
  - `low_global_inliers`：全局配准内点数 `< 15`。
  - `refine_not_converged`：精配准达到最大迭代次数仍未收敛。
  - `low_overlap`：最终重叠率 `< 20%`。
  - `refine_reduced_overlap`：精配准后重叠率较全局配准下降超过 `5%`。

### 4. 大点云流式降采样与体素去重合并
- 底层 `mapio.py` 采用 memory-mapped 分块读取（每块 `4,000,000` 点）并实时调用 `small_gicp.voxelgrid_sampling` 降采样，控制大点云处理的峰值内存。
- 将变换后的源点云与目标点云按 `merge_voxel` 体素去重合并，原子写入 `merged.pcd` 与 `source_aligned.pcd`，防止任务取消时遗留损坏文件。

### 5. 可视化对比与非破坏性派生保存
- 页面展示 4 项 KPI 卡片、全局/最终 6-DoF 位姿（`x`/`y`/`z`/`roll`/`pitch`/`yaw`）与 4×4 变换矩阵，以及 KISS-Matcher 五阶段耗时条形图（体素化 / 特征提取 / 特征匹配 / ROBIN 剔除 / GNC 求解）。
- 渲染配准前（`before_top.png`）与配准后（`merged_top.png`）XY 俯视重叠对比图（目标青色 `#38bdf8`、源橙色 `#fb923c`、重叠区域绿色 `#34d399`，附带比例尺）。
- 确认对齐结果后，直接调用控制台 `POST /api/maps/{target}/derive` 将 `merged.pcd` 派生保存为目标地图的新导航地图版本（支持按合并点云重投影 2D 栅格或保留目标原栅格），不覆盖原有地图。

## 前置条件

1. **插件独立 Python 虚拟环境**：在控制台「插件」页或本插件页面顶部的 PythonGate 提示栏安装 `kiss-matcher==1.0.2`、`small_gicp==1.0.1`、`numpy>=1.23,<3`、`pillow>=9`、`pyyaml>=6`，状态为 `ready` 后方可运行。
2. **至少两张带点云的文件夹地图**：控制台地图库中需至少存在两张不同的文件夹格式地图（`kind == 'folder'` 且 `has_cloud` 为 `true`，目录内含 `map.pcd` 或 `map_voxel.pcd`）。
3. **物理重叠与点数范围**：两张地图在物理空间上须存在足够几何结构重叠；单张地图按 `merge_voxel` 降采样后有效点数须位于 `100` 至 `20,000,000` 之间。

## 安装与使用流程

1. 在控制台「插件」页从市场安装并启用「地图拼接配准（`map_merge`）」，按需在「插件 → 设置」中调整 `threads`。
2. 从侧边栏进入「地图拼接配准」页面（`#/ext/map_merge/main`）；若顶部 PythonGate 提示依赖未安装，点击「安装」等待独立 venv 就绪。
3. 在「地图与参数」面板分别选择「目标地图（固定坐标系）」与「源地图（待变换并拼入）」（界面自动禁用与目标相同的源地图选项）。
4. 按场景配置全局配准参数（室内建议 `voxel_size` 设为 `0.25–0.5 m`，大场景 `0.5–1.0 m`；地面机器人可开启 `use_quatro`）及精配准/合并参数（`refine`、`refine_method`、`merge_voxel` 等），点击「开始全局配准与合并」。
5. 在任务列表中监控各阶段进度（读取目标/源地图 -> KISS-Matcher 全局配准 -> small_gicp 精配准 -> 重叠评估 -> 合并写出 PCD -> 渲染俯视图）。
6. 任务完成后检查告警提示、KPI 指标、6-DoF 位姿与 4×4 矩阵、五阶段耗时图，以及 `before_top.png` 与 `merged_top.png` 俯视对比图。
7. 确认对齐无误后，在「另存为新地图版本」区域填写或采用建议名称（默认 `{target}_m_{source}`），选择 2D 栅格模式（「按合并点云重投影」或「保留目标原栅格」），点击「保存为新地图」；也可点击底部下载链接导出全部产物文件。

## 参数与配置说明

### 插件级设置（`plugin.yaml`）

在控制台「插件 → 设置」中配置：

| 参数 | 类型 | 默认值 | 范围 / 步长 | 说明 |
|---|---|---|---|---|
| `threads` | `int` | `0` | `0–64`（步长 `1`） | `small_gicp` 降采样、精配准与重叠统计线程数；`0` 表示使用全部 CPU 核心 |

### 页面表单参数

| 参数 | 类型 | 默认值 | 范围 / 步长 | 说明 |
|---|---|---|---|---|
| `voxel_size` | `float` | `0.5` m | `0.05–3.0`（步长 `0.05`） | KISS-Matcher 特征提取与对应求解的基础体素大小（室内建议 `0.25–0.5 m`，大场景 `0.5–1.0 m`） |
| `use_quatro` | `bool` | `false` | `true / false` | 启用 Quatro 旋转求解器（适合主要差异在平面偏航角的地面机器人；3D 任意姿态保持关闭） |
| `num_max_corr` | `int` | `5000` | `200–30000`（步长 `500`） | 传给 ROBIN 异常值剔除的初始特征对应上限 |
| `thr_linearity` | `float` | `1.0` | `0.1–1.0`（步长 `0.05`） | Faster-PFH 过滤退化线状特征的阈值，`1.0` 表示不额外剔除 |
| `refine` | `bool` | `true` | `true / false` | 是否使用 `small_gicp` 对全局位姿进行精配准 |
| `refine_method` | `enum` | `GICP` | `GICP \| VGICP` | 精配准算法选择（关闭 `refine` 时隐藏） |
| `refine_voxel` | `float` | `0.25` m | `0.05–2.0`（步长 `0.05`） | `small_gicp` 内部预处理降采样体素（关闭 `refine` 时隐藏） |
| `max_corr` | `float` | `1.5` m | `0.1–10.0`（步长 `0.25`） | 精配准接受的最大点对距离（关闭 `refine` 时隐藏） |
| `max_iterations` | `int` | `50` | `5–200`（步长 `5`） | 精配准最大迭代次数（关闭 `refine` 时隐藏） |
| `merge_voxel` | `float` | `0.10` m | `0.02–1.0`（步长 `0.02`） | 最终合并点云的体素去重分辨率 |
| `overlap_tau` | `float` | `0.50` m | `0.05–5.0`（步长 `0.1`） | 计算双向重叠率与内点 RMSE 的最近邻距离阈值 `τ` |

### 仅 API 支持的高级参数与保存参数

| 参数 | 类型 | 默认值 | 范围 / 约束 | 说明 |
|---|---|---|---|---|
| `normal_r_gain` | `float` | `3.0` | `1.5–8.0` | KISS-Matcher 法向估计半径倍率 |
| `fpfh_r_gain` | `float` | `5.0` | `2.0–12.0`（须严格大于 `normal_r_gain`） | KISS-Matcher FPFH 特征半径倍率 |
| `robin_noise_bound_gain` | `float` | `1.0` | `0.2–5.0` | ROBIN 噪声界倍率 |
| `solver_noise_bound_gain` | `float` | `0.75` | `0.2–5.0` | GNC / Quatro 求解器噪声界倍率 |
| `name`（保存接口） | `string` | `{target}_m_{source}` | 必填，匹配 `^[A-Za-z0-9_-]{1,64}$` | 派生保存的新地图版本名称 |
| `grid`（保存接口） | `enum` | `regrid` | `regrid \| keep` | 控制 2D 占据栅格按合并点云重投影（`regrid`）或保留目标原栅格（`keep`） |

## 输入、输出与接口

### 输入
- 两张不同的控制台文件夹地图：后端优先读取目录内 `map.pcd`，不存在时回退读取 `map_voxel.pcd`（底层 `mapio.py` 支持 `binary` / `ascii` 格式 PCD 及 PLY）。

### 输出文件与派生地图

| 产物 | 内容说明 |
|---|---|
| `result.json` | 目标/源地图点数统计、运行参数、线程数、KISS-Matcher 全局结果与五阶段耗时、`small_gicp` 精配准统计、最终 6-DoF 位姿与 4×4 矩阵、`before`/`global`/`after` 三阶段双向重叠指标、合并点云信息与建议名称、图像尺寸与分辨率、告警列表及各阶段耗时 |
| `merged.pcd` | 按 `merge_voxel` 去重合并后的目标 + 对齐源点云（`float32 x y z` binary PCD v0.7，目标地图坐标系） |
| `source_aligned.pcd` | 经最终 4×4 变换对齐到目标坐标系的源点云（`float32 x y z` binary PCD v0.7） |
| `before_top.png` / `merged_top.png` | 配准前（原始坐标系）与配准后（目标坐标系）的 XY 俯视重叠对比图（最大边 `1400 px`，含比例尺） |
| 控制台派生地图版本 | 调用 `POST /api/ext/map_merge/jobs/{id}/save` 后，通过控制台 `POST /api/maps/{target}/derive` 上传 `merged.pcd` 并记录配准元数据 `note`，生成新的导航地图版本 |

### HTTP 接口

| 方法与路径 | 说明 |
|---|---|
| `GET /api/ext/map_merge/maps` | 列出控制台带点云的文件夹地图（返回 `name`、`created`、`algorithm`、`points`、`bag`、`has_grid`、`extent`） |
| `POST /api/ext/map_merge/run` | 启动全局配准与合并后台任务（请求体 `{target, source, params}`） |
| `POST /api/ext/map_merge/jobs/{id}/save` | 将已完成任务的 `merged.pcd` 派生保存为目标地图的新版本（请求体 `{name, grid}`，内部调用 `POST /api/maps/{target}/derive`） |
| `GET /api/ext/map_merge/jobs` | 通用任务路由（插件接口 v1）：列出任务 |
| `GET /api/ext/map_merge/jobs/{id}` | 查询单个任务状态与结果 |
| `POST /api/ext/map_merge/jobs/{id}/cancel` | 取消运行中的任务 |
| `GET /api/ext/map_merge/jobs/{id}/log` | 查看任务运行日志 |
| `GET /api/ext/map_merge/jobs/{id}/files/{name}` | 下载任务目录中的产物文件（`result.json`、`merged.pcd`、`source_aligned.pcd`、`before_top.png`、`merged_top.png`） |

## 局限与注意事项

- **两两配准与命名校验**：每次仅支持两张不同地图配准合并（通过 `os.path.realpath` 禁止同一地图自配准）；地图名与派生新地图名均须满足 `^[A-Za-z0-9_-]{1,64}$`。
- **点数上限与 PCD 格式**：单张点云按 `merge_voxel` 降采样后有效点数须在 `100` 至 `20,000,000` 之间，超出上限需增大 `merge_voxel`；PCD 仅支持 `binary` 与 `ascii` 格式，不支持 `binary_compressed`。
- **点云字段裁剪**：输出的 `merged.pcd` 与 `source_aligned.pcd` 仅保留 `float32 x y z` 坐标字段，原文件中的 `intensity`、RGB 等附加属性不会保留。
- **重叠与人工复核**：全局配准依赖两张地图存在足够的几何结构重叠；若 KISS-Matcher 返回 `valid=false` 任务会直接失败。若出现内点数偏少或重叠率偏低告警，保存新地图前应先核对俯视对比图避免错配。
- **离线运行与进程隔离**：控制台主进程仅依赖 Python 标准库、FastAPI 与 `ctx.api`，不导入 `kiss_matcher` 或 `small_gicp`；全部计算在插件独立 venv 子进程本地离线完成，采用原子写入保护，无外部网络请求。
