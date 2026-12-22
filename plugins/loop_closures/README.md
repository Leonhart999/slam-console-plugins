[← 返回插件目录](../../README.md) · [控制台本体 (slam-autonav-console)](https://github.com/Leonhart999/slam-autonav-console)

# 回环检查（`loop_closures`）

离线检查单次 SLAM 建图质量：无需真值，在地图的原始扫描记录中检测回环并对比实测相对位姿与 SLAM 轨迹位姿，量化里程计的平面、高度、航向漂移及每 100 m 漂移率。

| 项目 | 说明 |
|---|---|
| 插件 ID | `loop_closures` |
| 当前版本 | `0.1.0` |
| 插件接口版本 | `api: 1` |
| 分发方式 | 插件市场（`index.json` 发布包 `loop_closures-0.1.0.zip`） |
| 许可证 | `MIT`（上游 MapClosures 与 KISS-ICP 均为 `MIT`） |
| 源码仓库 | [Leonhart999/MapClosures (`robot_console_plugin/loop_closures`)](https://github.com/Leonhart999/MapClosures/tree/main/robot_console_plugin/loop_closures) |
| 上游项目 | [PRBonn/MapClosures](https://github.com/PRBonn/MapClosures)、[PRBonn/kiss-icp](https://github.com/PRBonn/kiss-icp) |
| Python 依赖 | `map_closures==2.2.0`、`kiss-icp==1.3.0`、`numpy>=2.1,<2.3`、`pillow>=9`、`pyyaml>=6` |
| 界面入口 | 侧边栏插件页面「回环检查 / Loop closures」（`#/ext/loop_closures/main`） |

## 简介与适用场景

`loop_closures` 面向缺少外部真值（如动捕、RTK-GNSS 或已知高精度参考地图）的 SLAM 建图结果评估，也可作为对 SLAM 回环后端的独立交叉验证工具。

插件直接读取控制台保存地图时附带的原始激光扫描与建图轨迹，按距离切分局部地图，通过 MapClosures 的 2D 密度图与 ORB/HBST/RANSAC 特征检索找出机器人重复经过的区域（回环），并默认叠加轨迹邻近候选与 KISS-ICP 三阶段细配准及几何验证。将回环实测相对位姿与 SLAM 轨迹给出的相对位姿在查询局部地图的地面法向对齐坐标系下对比，即可输出各回环处的平面误差、高度误差、航向误差与每 100 m 漂移率，帮助快速定位长距离建图中的漂移段。

## 实测效果

![回环检查实测效果](../../docs/images/plugin_loop_closures.png)

## 核心功能

### 1. 局部地图切分与 MapClosures 回环检测
- 按 SLAM 轨迹将 body 坐标系下的原始扫描（经 `[min_range, max_range]` 裁剪，支持 `scan_stride` 抽帧）累积进 MapClosures `VoxelMap`。
- 当扫描位姿距当前局部地图起点超过 `local_map_size`（或到达最后一帧）时结束当前局部地图并开启下一段，调用 `MapClosures.get_closures` 执行地面法向对齐、2D 密度图投影、ORB 特征提取、HBST 检索与 2D RANSAC。
- MapClosures 自动跳过查询局部地图紧邻的前 3 段局部地图，仅保留内点数严格大于 `inliers_threshold` 的候选。

### 2. 轨迹邻近候选补充（`nearby`）
- 默认开启（依赖 `icp` 开启）：对每段局部地图查找 SLAM 轨迹上水平距离不超过 `nearby_radius`（默认 `local_map_size / 2`）且至少早 4 段的最近局部地图。
- 以地面法向对齐后的 SLAM 平面相对位姿（仅保留 `x`、`y`、`yaw`，并对齐两段地面以消除数米级高度漂移与倾斜干扰）作为初值送入 ICP 检查，来源标记为 `nearby`，弥补纹理单一场景下纯外观检索的漏检。

### 3. 三阶段 KISS-ICP 细配准与几何验证（`icp`）
- 默认开启：对所有候选使用 KISS-ICP 点到点配准配合鲁棒核执行三阶段细配准（体素 `1.0 / 0.5 / 0.25 m`，最大对应距离 `3.0 / 1.0 / 0.5 m`，核宽 `1.0 / 0.3 / 0.1 m`）。
- 基于查询局部地图 `0.1 m` 体素 KD 树与 `0.5 m` 邻域法向量，计算参考点落入查询点 `fit_dist` 内的重叠比例 `overlap`、`rmse`，以及水平法向协方差最小/最大特征值比 `xy_constraint`（用于识别缺乏纵向约束的走廊退化）。

### 4. 地面法向对齐误差计算与五类状态分级
回环测量参考局部地图在查询局部地图坐标系下的相对位姿 `T_qr`，SLAM 轨迹给出两段起点的世界位姿 `P_r` 与 `P_q`，误差变换为：

```text
E = T_qr · P_r⁻¹ · P_q
```

误差在查询局部地图的地面法向对齐坐标系（`z` 沿当地地面法向）下分解，避免倾斜的 SLAM 世界坐标系将高度误差混入水平误差，输出 `err_xy`、`err_dx`、`err_dy`、`err_z`、`err_yaw`、`err_tilt`、`err_3d`、`travelled` 与 `per_100m`（`100 * err_xy / travelled`）。

所有候选自动归类为 5 种状态（仅 `ok` 与 `raw` 计入汇总统计）：
- `ok`（已确认）：满足 `overlap >= min_overlap`、MapClosures 候选经 ICP 移动不超过 `max_icp_shift`、通过可信度检验且未退化。
- `raw`：关闭 `icp` 时直接使用 MapClosures 2D 位姿（精度约半个密度网格）。
- `degenerate`（走廊退化）：`xy_constraint < min_constraint`，沿走廊方向误差不可观。
- `implausible`（不可信）：满足任一条件——`err_xy > 1.0 + max_drift% * travelled`、`|err_yaw| > max_yaw` 或 `err_tilt > 10°`（通常对应对称建筑或重复结构引起的感知混淆）。
- `unconfirmed`（未确认）：ICP 后重叠率低于 `min_overlap`，或 MapClosures 候选经 ICP 修正超过 `max_icp_shift`。

### 5. 可视化报告与交互式任务面板
- 展示 7 项 KPI 卡片：局部地图数与轨迹长度、确认/候选回环数及来源拆解、平面误差中位数/最大值、每 100 m 漂移率、高度误差中位数、航向误差中位数。
- 渲染俯视轨迹回环图 `loops_top.png`（按 `err_xy` 橙色渐变着色，两端接近时画成圆环，未确认候选以细灰线标出）与最大误差回环三联对比图 `worst_closure.png`（参考/查询密度图 + 去除地面后 `0.3–2.5 m` 结构点的回环位姿与 SLAM 位姿叠加对比）。
- 提供默认按 `err_xy` 降序的可排序回环明细表与产物下载链接；当任务列表内嵌 `result` 超过 64 KiB 时，前端自动从 `/api/ext/loop_closures/jobs/{id}/files/result.json` 拉取完整结果。

## 前置条件

1. **插件独立 Python 虚拟环境**：在控制台「插件」页或本插件页面顶部的 PythonGate 提示栏安装 `map_closures==2.2.0`、`kiss-icp==1.3.0`、`numpy>=2.1,<2.3`、`pillow>=9`、`pyyaml>=6`，状态为 `ready` 后方可提交任务。
2. **带原始扫描的文件夹地图**：仅支持控制台文件夹格式地图（`kind == 'folder'`）且 `has_scans` 为 `true`。需在控制台「回放」页回放数据包时开启「保存原始扫描」，再从该次回放保存地图（生成 `scans.bin`、`index.csv` 及 TUM 格式轨迹文件）。
3. **有效扫描与路线长度**：原始扫描与轨迹按时间戳最近邻匹配（`max_dt = 0.005 s`）后至少需有 2 帧有效扫描；由于 MapClosures 跳过紧邻查询地图的前 3 段局部地图，一圈路线至少需切分出约 5 段局部地图才能检测到回环。

## 安装与使用流程

1. 在控制台「插件」页从市场安装并启用「回环检查（`loop_closures`）」。
2. 在「回放」页回放数据包时勾选「保存原始扫描」，建图结束后保存地图。
3. 从侧边栏进入「回环检查」页面（`#/ext/loop_closures/main`）；若顶部 PythonGate 提示依赖未就绪，点击「安装」等待独立 venv 配置完成。
4. 在「地图与参数」面板中选择带有「原始扫描」标记的地图（无原始扫描的地图会灰显禁用）。
5. 按场景调整参数：室内或园区步行建议将 `local_map_size` 设为 `20–30 m`，`density_map_resolution` 保持 `0` 由插件自动缩放，点击「开始检查」。
6. 在下方任务列表中跟踪后台阶段（拼局部地图并检测回环 -> 计算回环误差 -> 写出结果），完成后查看 KPI 卡片、`loops_top.png`、`worst_closure.png` 及回环明细表。
7. 通过页面底部的下载链接导出 `result.json`、`closures.csv`、`local_maps.csv`、`loops_top.png` 或 `worst_closure.png`。

## 参数与配置说明

### 插件级设置（`plugin.yaml`）
无。`plugin.yaml` 未声明全局 `settings` 项，所有参数均在每次提交任务时配置。

### 页面表单参数

| 参数 | 类型 | 默认值 | 范围 / 步长 | 说明 |
|---|---|---|---|---|
| `local_map_size` | `float` | `20.0` m | `5.0–200.0`（步长 `5`） | 扫描距当前局部地图起点超过此距离时结束当前段并开启下一段 |
| `max_range` | `float` | `0.0` m | `0.0–200.0`（步长 `5`） | 扫描最远裁剪距离；`0` 表示等于 `local_map_size`（非 `0` 时须 `>= min_range`） |
| `min_range` | `float` | `0.5` m | `0.0–10.0`（步长 `0.1`） | 扫描最近截断距离，用于滤除机器人本体点 |
| `density_map_resolution` | `float` | `0.0` m | `0.0–2.0`（步长 `0.05`，非 `0` 须 `>= 0.05`） | 2D 密度图网格大小；`0` 自动取 `min(0.5, max(0.1, local_map_size / 100.0))` |
| `inliers_threshold` | `int` | `5` | `2–1000` | MapClosures 2D RANSAC 最少内点数阈值（要求严格大于该值） |
| `scan_stride` | `int` | `1` | `1–20` | 扫描抽帧步长（每隔 `n` 帧取 1 帧，始终包含最后一帧） |
| `icp` | `bool` | `true` | `true / false` | 是否启用 KISS-ICP 三阶段细配准及重叠/退化验证 |
| `nearby` | `bool` | `true` | `true / false` | 是否启用基于 SLAM 轨迹水平邻近处的额外候选（关闭 `icp` 时禁用） |
| `max_drift` | `float` | `10.0` % | `0.0–100.0`（步长 `1`） | 可信度判定的平面漂移上限百分比（上限 = `1.0 + max_drift / 100 * travelled`） |
| `min_overlap` | `float` | `0.3` | `0.0–1.0`（步长 `0.05`） | ICP 细配准后参考点落入查询点 `fit_dist` 内的最低重叠比例（关闭 `icp` 时禁用） |

### 仅 API 支持的高级参数

| 参数 | 类型 | 默认值 | 范围 | 说明 |
|---|---|---|---|---|
| `density_threshold` | `float` | `0.05` | `0.0–0.5` | MapClosures 密度图阈值 |
| `hamming_distance_threshold` | `int` | `50` | `1–256` | MapClosures ORB 描述子 HBST 匹配汉明距离阈值 |
| `fit_dist` | `float` | `0.3` m | `0.05–2.0` | ICP 验证中计算重叠率与 RMSE 的最近邻距离阈值 |
| `max_icp_shift` | `float` | `3.0` m | `0.1–20.0` | MapClosures 候选经 ICP 允许的最大平移修正量（`nearby` 来源不受此限） |
| `min_constraint` | `float` | `0.05` | `0.0–1.0` | 水平法向特征值比下限，低于该值标记为 `degenerate` |
| `max_yaw` | `float` | `20.0`° | `0.0–180.0` | 可信度判定的最大航向角误差阈值 |
| `nearby_radius` | `float` | `0.0` m | `0.0–100.0` | `nearby` 候选水平搜索半径；`0` 自动取 `local_map_size / 2` |

## 输入、输出与接口

### 输入
- 控制台文件夹地图及其关联的原始扫描记录目录：`scans.bin` + `index.csv`（body 坐标系 `float32 x y z intensity`）与 TUM 格式轨迹文件（`scans.trajectory`）。
- 全程只读分析，不修改原地图，也不创建新的派生地图版本。

### 输出文件（任务目录）

| 文件 | 内容说明 |
|---|---|
| `result.json` | 汇总统计 `summary`、最多 150 条回环记录 `closures`（按 `err_xy` 降序选取后按序号排序）、局部地图列表 `local_maps`、最大误差回环编号 `worst`、图幅几何 `figure`、实际使用的 `density_map_resolution_used`、运行参数与总耗时 |
| `closures.csv` | 全部候选回环明细：来源、局部地图对、内点数、状态、起止时间、间隔行程、平面/高度/航向/倾角/3D/每 100 m 误差、MapClosures 原始误差、ICP 前后重叠率、RMSE、`xy_constraint`、ICP 平移/偏航修正量及两端 SLAM 坐标 |
| `local_maps.csv` | 全部局部地图的 `id`、起止扫描帧号、起止时间、里程位置、起点坐标、轨迹中心与点数 |
| `loops_top.png` | 轨迹与回环俯视图（最长边 `1400 px`，含误差色阶与比例尺） |
| `worst_closure.png` | 仅在存在已确认回环时生成：最大平面误差回环三联图（参考/查询密度图 + 查询地面坐标系下 `0.3–2.5 m` 结构点云的回环位姿橙色与 SLAM 位姿蓝色叠加对比） |

### HTTP 接口

| 方法与路径 | 说明 |
|---|---|
| `GET /api/ext/loop_closures/maps` | 列出控制台文件夹地图及是否包含原始扫描（返回 `name`、`created`、`algorithm`、`bag`、`length`、`duration`、`has_scans`） |
| `POST /api/ext/loop_closures/run` | 提交回环检查后台任务（请求体 `{map, params}`） |
| `GET /api/ext/loop_closures/jobs` | 通用任务路由（插件接口 v1）：列出任务 |
| `GET /api/ext/loop_closures/jobs/{id}` | 查询单个任务状态与结果 |
| `POST /api/ext/loop_closures/jobs/{id}/cancel` | 取消运行中的任务 |
| `GET /api/ext/loop_closures/jobs/{id}/log` | 查看任务运行日志 |
| `GET /api/ext/loop_closures/jobs/{id}/files/{name}` | 下载任务目录中的产物文件（`result.json`、`closures.csv`、`local_maps.csv`、`loops_top.png`、`worst_closure.png`） |

## 局限与注意事项

- **原始扫描与命名限制**：仅支持带原始扫描记录的文件夹地图；地图名称须匹配正则 `^[A-Za-z0-9_-]{1,64}$`。
- **密度图尺寸与 ORB 边界**：MapClosures 提取 ORB 特征需要 `31 px` 边界，密度图宽度小于约 `80–100` 格时无法提取特征；窄走廊或小局部地图需匹配较小的 `density_map_resolution`（默认 `0` 会自动按 `local_map_size / 100` 缩放）。室内密度图包含地面，会增加不同区域外观相似度。
- **对称场景与可信度过滤权衡**：对称建筑或重复走廊可能出现高重叠率误报，当前依赖 `max_drift`、`max_yaw`（默认 `20°`）及内置 `MAX_TILT = 10.0°` 过滤；若真实建图漂移超过该上限，同样会被标记为 `implausible` 而排除在统计之外。
- **邻近候选的轨迹依赖**：`nearby` 候选依赖 SLAM 轨迹水平漂移仍在 ICP 收敛范围内（数米级），结果不独立于 SLAM 轨迹。
- **误差度量范围**：仅度量不同局部地图起点帧之间的相对漂移，不度量单段局部地图内部漂移；回环两端须至少相隔 4 段局部地图。
- **离线运行与进程隔离**：控制台主进程仅通过 `ctx.api` 只读获取地图信息，不导入 `map_closures` 或 `kiss_icp`；全部计算在插件独立 venv 子进程本地离线完成，无外部网络通信。学术使用请按上游仓库要求引用 MapClosures（Gupta et al., ICRA 2024 / IJRR 2026）。
