[← 返回插件目录](../../README.md) · [控制台本体 (slam-autonav-console)](https://github.com/Leonhart999/slam-autonav-console)

# 地图质量评估（`map_eval`）

使用 `small_gicp` 将估计地图点云与参考点云（另一张控制台地图或上传的 PCD/PLY 文件）进行 6-DoF 刚体配准，并按 MapEval（Hu et al., IEEE RA-L 2025）定义计算地图精度、完整度、准确率、F 值与双向截断倒角距离。

| 项目 | 说明 |
| --- | --- |
| 插件 ID | `map_eval` |
| 当前版本 | `0.1.0`（2026-11-21） |
| 插件接口版本 | `api: 1` |
| 分发方式 | 市场插件（通过 `slam-console-plugins` 市场 `index.json` 与 `console-map_eval-v0.1.0` 分发） |
| 许可证 | MIT（上游 `small_gicp` 为 MIT；指标定义参考 MapEval，独立实现未复用其代码） |
| 源码仓库 | [Leonhart999/small_gicp (`robot_console_plugin/map_eval`)](https://github.com/Leonhart999/small_gicp/tree/master/robot_console_plugin/map_eval) |
| 上游项目 | [koide3/small_gicp](https://github.com/koide3/small_gicp) |
| Python 依赖 | `small_gicp==1.0.1`、`numpy>=1.23,<3`、`pillow>=9`、`pyyaml>=6` |
| 界面入口 | 侧边栏插件页面「地图质量评估 / Map evaluation」（`#/ext/map_eval/main`） |

## 简介与适用场景

仅靠轨迹误差（ATE/RPE）无法完整反映 3D 建图结果的几何保真度与覆盖范围。`map_eval` 直接在点云层面将待评估地图与参考真值点云或基准地图配准对齐，输出一套可复现的几何质量指标、多阈值对比表、距离分布直方图与俯视误差热力图。

适用场景：

- 将不同 SLAM 算法或不同参数生成的地图与真值点云（扫描仪参考 PCD/PLY）做定量精度与完整度评测。
- 对比同一场景下两张控制台地图的几何一致性，定位局部漂移或漏建区域。
- 导出带逐点距离标量场的对齐点云 `aligned.pcd`，在外部点云工具中进一步检查误差分布。

## 实测效果

![地图质量评估实测效果](../../docs/images/plugin_map_eval.png)

## 核心功能

- **参考点云流式上传与管理**
  - 支持前端 `multipart/form-data`（`XMLHttpRequest` 实时显示上传进度百分比）与原始二进制请求体（如 `curl --data-binary`）直接流式写入 `<data_dir>/references/`，避免双份拷贝。
  - 后端使用纯 Python 校验 PCD/PLY 文件头与文件截断完整性，支持参考文件列表查看与删除（被活跃任务使用的文件禁止删除）。
- **大点云分块读取与统一体素降采样**
  - 二进制 PCD/PLY 通过 `np.memmap` 按 `4,000,000` 点/块流式读取，并由 `small_gicp.voxelgrid_sampling` 统一降采样至 `eval_voxel`，消除点云密度差异带来的统计偏差并控制峰值内存。
- **多模式配准初值与 GICP / VGICP 精配准**
  - `identity`：两张点云已在同一坐标系下，直接以单位阵作为初值。
  - `manual`：手动输入初始平移 `x`、`y`、`z` 与偏航角 `yaw`。
  - `search`：在粗体素 `max(1.0, 2 * reg_voxel)` 下按 `yaw_step` 遍历 `0–360°`，每个偏航角分别尝试质心对齐与原点不动两种平移，执行两轮收缩对应距离（`max(5, 4 * max_corr)` 与 `max(2, 2 * max_corr)`）的粗配准，按内点率最高且 `0.01` 容差内 RMSE 最小择优。
  - 精配准阶段可通过 `refine` 开关选择是否执行 `GICP` 或 `VGICP`（10 邻域协方差）；关闭 `refine` 时直接按初值位姿评估。
- **MapEval 风格地图指标与重叠区裁剪**
  - 基于 `small_gicp.KdTree` 分批（`1,000,000` 点/批）计算双向最近邻距离 `d(est->ref)` 与 `d(ref->est)`。
  - 计算精度统计（`mean`、`median`、`RMSE`、`p95` 与超出 `max_dist` 的 `beyond` 计数）、`Precision(τ)`、`Completeness(τ)`、`F-score(τ)`、双向截断 `Chamfer distance`，以及多阈值对比表（`τ ∈ {0.05, 0.1, 0.2, 0.5} m` 合并当前所选 `τ`，含 `inlier_rmse`）。
  - 支持开启 `crop_overlap`，仅在双向水平重叠网格（步长 `max(1.0, max_dist)` 各膨胀 1 格取交）内统计指标。
- **异常质量诊断告警**
  - 自动检测并提示 4 类异常：`low_inliers`（配准内点率 `< 50%`）、`not_converged`（精配准达到最大迭代次数仍未收敛）、`tau_small`（`τ < 2 * eval_voxel`）、`partial_overlap`（超过 `30%` 估计点距离大于 `max_dist`）。
- **可视化报告与离线性能**
  - 页面展示 8 项 KPI 卡片、6-DoF 配准位姿（`x` / `y` / `z` / `roll` / `pitch` / `yaw`）与 4×4 变换矩阵、多阈值对比表、50-bin SVG 误差直方图（标出 `τ` 阈值线与溢出点数），以及 Turbo 色阶 3×3 邻域平滑的俯视误差图 `error_top.png`（参考点浅灰，底部带色标）。
  - 支持下载 `result.json`、`error_top.png` 与 `aligned.pcd`。
  - 后端主进程不依赖 `numpy` 或 `small_gicp`，全部计算在插件独立 venv 中本地离线完成。在 WSL2 12 线程实测中，`33.3M -> 11.0M` 点云（评估降采样后 `7.3M / 11.0M`）耗时 `13 s`（`identity`）/ `34 s`（`search`），峰值内存约 `1.7 GB`。

## 前置条件

1. 在控制台「插件」页安装并启用「地图质量评估」，通过 `PythonGate` 创建独立 Python 虚拟环境并安装依赖（`small_gicp==1.0.1`、`numpy>=1.23,<3`、`pillow>=9`、`pyyaml>=6`）。
2. 估计地图必须为控制台内包含点云（优先读取 `map.pcd`，缺失时回退 `map_voxel.pcd`）的文件夹地图。
3. 参考点云必须为另一张不同的带点云控制台地图，或已上传至 `<data_dir>/references/` 的有效 PCD（`ascii` / `binary`）或 PLY（`ascii` / `binary_little_endian` / `binary_big_endian`）文件。
4. 上传参考点云时，文件大小不得超过插件设置的 `max_upload_mb`，且上传完成后磁盘剩余空间不得低于 `512 MiB`。

## 安装与使用流程

1. 在控制台「插件」页安装并启用「地图质量评估」，按需在「插件 → 设置」中调整 `threads` 与 `max_upload_mb`，并完成 `PythonGate` 依赖安装。
2. 从左侧边栏进入「地图质量评估」页面（`#/ext/map_eval/main`）。
3. 选择「估计地图」，并在「参考」栏选择「另一张地图」，或切换至「上传的点云」上传并选中 PCD/PLY 参考文件。
4. 配置「配准」参数（`init` 模式、必要时填写手动位姿或 `yaw_step`、`method` 选 `GICP` 或 `VGICP`、`refine`、`reg_voxel`、`max_corr`、`max_iterations`）。
5. 配置「指标」参数（`eval_voxel`、`tau`、`max_dist`、`color_max`、`crop_overlap`）。
6. 点击「开始评估」提交后台任务，在任务列表中跟踪执行阶段（`loading_estimate` → `loading_reference` → `searching`（可选）→ `registering` → `evaluating` → `rendering` → `writing`）。
7. 任务完成后查看告警提示、KPI 卡片、配准位姿与 4×4 变换矩阵、多阈值对比表、距离直方图和误差俯视图，按需下载 `result.json`、`error_top.png` 或 `aligned.pcd`。

## 参数与配置说明

### 插件级设置（`plugin.yaml`，在「插件 → 设置」配置）

| 参数名 | 类型 | 默认值 | 范围与步长 | 说明 |
| --- | --- | --- | --- | --- |
| `threads` | int | `0` | `0–64`，步长 `1` | 配准与最近邻搜索线程数，`0` 表示使用全部 CPU 核心 |
| `max_upload_mb` | int | `2048` | `10–20480`，步长 `10` | 上传参考点云（PCD/PLY）的单文件大小上限（MB） |

### 配准参数（UI 表单）

| 参数名 | 类型 | 默认值 | 范围 / 可选值 | 说明 |
| --- | --- | --- | --- | --- |
| `init` | enum | `identity` | `identity` / `manual` / `search` | 配准初值模式 |
| `x`, `y`, `z` | float | `0.0` | `-10000.0–10000.0`（m） | 估计到参考的初始平移，仅 `init=manual` 时显示 |
| `yaw` | float | `0.0` | `-180.0–180.0`（°） | 初始偏航角，仅 `init=manual` 时显示 |
| `yaw_step` | int | `30` | `5–90`（°） | 粗搜索偏航角步长，仅 `init=search` 时显示 |
| `method` | enum | `GICP` | `GICP` / `VGICP` | 精配准算法 |
| `refine` | bool | `true` | `true` / `false` | 是否执行精配准；关闭时直接以初值位姿计算指标 |
| `reg_voxel` | float | `0.25` | `0.05–2.0`（m） | 配准前点云降采样体素大小 |
| `max_corr` | float | `1.0` | `0.05–10.0`（m） | 配准最大对应距离及内点判定距离 |
| `max_iterations` | int | `50` | `5–200` | 配准最大迭代次数 |

### 指标与可视化参数（UI 表单）

| 参数名 | 类型 | 默认值 | 范围 | 说明 |
| --- | --- | --- | --- | --- |
| `eval_voxel` | float | `0.05` | `0.01–0.5`（m） | 指标计算前的统一评估体素大小，需满足 `eval_voxel <= tau` |
| `tau` | float | `0.1` | `0.01–2.0`（m） | 准确率、完整度与 F 值的匹配距离阈值 `τ`，需满足 `eval_voxel <= tau <= max_dist` |
| `max_dist` | float | `1.0` | `0.05–10.0`（m） | 截断距离 `D`，超出此距离的点不计入精度统计且在倒角距离中按 `D` 截断 |
| `color_max` | float | `0.0` | `0.0–10.0`（m） | 误差俯视图色标上限；`0` 表示自动取 `min(max_dist, max(2 * tau, p95))` |
| `crop_overlap` | bool | `false` | `true` / `false` | 是否仅在双向水平重叠区域内计算指标 |

## 输入、输出与接口

### 输入

- **估计地图点云**：控制台文件夹地图中的 `map.pcd`（不存在时回退 `map_voxel.pcd`）。
- **参考点云**：控制台内另一张不同地图的点云，或上传至 `<data_dir>/references/` 的 `.pcd` / `.ply` 文件。

### 输出产物

本插件为只读评估工具，**不修改现有地图，也不生成新的控制台派生地图**。任务目录输出文件（经 `GET /api/ext/map_eval/jobs/{id}/files/{filename}` 获取）：

| 文件名 | 格式 / 说明 |
| --- | --- |
| `result.json` | 完整评估数据（点云信息、参数、初值与最终 4×4 变换矩阵、6-DoF 位姿、内点率与 RMSE、搜索 Top-8 候选、完整指标与多阈值表、50-bin 直方图、误差图色标与几何信息、告警及分阶段耗时） |
| `error_top.png` | 俯视误差热力图（浅灰参考点 + Turbo 色阶估计点 + 底部色标） |
| `aligned.pcd` | 参考坐标系下的对齐估计评估点云（binary PCD，字段 `x y z intensity`，其中 `intensity` 为 `est->ref` 最近邻距离，上限 `1e6`） |

### HTTP 接口

| 方法与路径 | 说明 |
| --- | --- |
| `GET /api/ext/map_eval/maps` | 列出带点云的控制台文件夹地图 |
| `GET /api/ext/map_eval/references` | 列出已上传参考点云元数据（大小、格式、点数、错误）、磁盘剩余空间及上传上限 |
| `POST /api/ext/map_eval/references` | 流式上传参考点云（`multipart/form-data` 字段 `file`，或原始二进制请求体配查询参数 `?name=<file>.pcd\|.ply`） |
| `DELETE /api/ext/map_eval/references/{name}` | 删除指定已上传参考点云（被活跃任务使用时返回 `409`） |
| `POST /api/ext/map_eval/run` | 提交地图评估任务，请求体 `{estimate, reference: {kind: "map"\|"file", name}, params}` |
| `GET /api/ext/map_eval/jobs` | 通用任务列表路由（控制台插件框架提供） |
| `GET /api/ext/map_eval/jobs/{id}` | 查询单个任务状态与结果（控制台插件框架提供） |
| `POST /api/ext/map_eval/jobs/{id}/cancel` | 取消运行中的任务（控制台插件框架提供） |
| `GET /api/ext/map_eval/jobs/{id}/log` | 查看任务运行日志（控制台插件框架提供） |
| `GET /api/ext/map_eval/jobs/{id}/files/{filename}` | 下载任务目录内的 `result.json`、`error_top.png` 或 `aligned.pcd`（控制台插件框架提供） |

## 局限与注意事项

- **点云格式限制**：PCD 仅支持 `DATA ascii` 与 `DATA binary`（不支持 `binary_compressed`）；PLY 支持 `ascii`、`binary_little_endian` 与 `binary_big_endian`，要求 `vertex` 包含 `x y z` 且 `vertex` 及之前的 `element` 不含 `list` 属性；文件头须在 `64 KiB` 以内。
- **点数限制**：降采样至 `eval_voxel` 后，估计与参考点云每侧有效点数均须在 `100` 至 `25,000,000` 之间（过少报 `empty_cloud`，过多报 `too_many_points`）。
- **指标范围**：未实现 MapEval 论文中的结构类指标（MME、AWD、SCS）。
- **刚体配准假设**：仅执行 6-DoF 刚体配准，对存在明显全局漂移或非刚性形变的地图只能得到局部最优拟合，不同配准方法或初值可能导致指标结果存在差异。
- **参考文件命名与冲突**：上传参考文件名须满足 `^[A-Za-z0-9][A-Za-z0-9_.-]{0,79}\.(pcd|ply)$`，不支持覆盖同名文件（冲突返回 `409`）。
- **同路径校验**：估计点云与参考点云不能指向同一真实文件路径（报 `same_cloud`）。
