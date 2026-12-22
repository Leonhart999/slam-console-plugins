[← 返回插件目录](../../README.md) · [控制台本体 (slam-autonav-console)](https://github.com/Leonhart999/slam-autonav-console)

# 多楼层导航（`multi_floor_nav`）

面向单台轮式机器人、每层独立 2D 导航地图与 AMCL 定位的多楼层导航插件，支持人工换层、双层示例仿真传送与 Open-RMF 全自动乘梯。

| 项目 | 说明 |
|---|---|
| 插件 ID | `multi_floor_nav` |
| 当前版本 | `0.5.1`（市场 `index.json` 当前发布 `0.4.0`） |
| 插件接口版本 | `api: 1` |
| 分发方式 | 市场插件（Market） |
| 许可证 | `MIT` |
| 源码仓库 | [Leonhart999/slam-console-plugins (`console-multi_floor_nav-v0.4.0`)](https://github.com/Leonhart999/slam-console-plugins/releases/tag/console-multi_floor_nav-v0.4.0) |
| 上游项目 | 无（原创插件，可选对接 Open-RMF `rmf_lift_msgs` / `rmf_door_msgs`） |
| Python 依赖 | 无额外第三方 Python 依赖（`requirements: []`） |
| 界面入口 | 侧边栏插件页「多楼层导航」（`path: 'main'`，页内含 4 步向导、跨层任务执行面板与历史任务表） |

## 简介与适用场景

`multi_floor_nav` 用于在 SLAM & AutoNav Console 中组织单台轮式机器人的跨楼层导航任务。当每层楼拥有独立的 2D 占据栅格地图、且机器人使用 AMCL 在当前楼层定位时，插件负责管理楼层地图绑定、电梯交接点与轿厢停靠位标定、多梯路线规划、跨层切换时的导航栈启停与初始位姿重定位，以及定位核对和异常中断恢复。

适用场景包括：

- **开箱体验与仿真验证**：直接导入插件内置的双层办公楼示例包（`two_floor_office`），无需手工建图即可跑通多层导航流程。
- **自定义多层仿真建图与标定**：在页内按楼层完成仿真启动、FAST-LIO 建图、航点巡航、地图保存和楼层/电梯标定。
- **跨层导航执行**：支持人工转运换层、双层示例仿真传送，以及对接 Open-RMF 梯控的全自动呼梯与进出轿厢。

## 核心功能

### 1. 内置双层办公楼示例包
- 随插件附带 `demo/two_floor_office_static.sdf`、`demo_two_floor_L1` 与 `demo_two_floor_L2` 栅格地图，以及 `demo_bundle.json`（含 `L1`/`L2` 楼层、`lift_1` 门外交接点与轿厢停靠位 `car` 及 4 个目的地）。
- 支持一键导入场景、地图与建筑标定；若当前已存在非默认标定，会要求显式确认后再覆盖。

### 2. 四步全流程向导与分层建图辅助
- 页内提供 4 个向导标签页：`1. 示例与场景`、`2. 分层建图`、`3. 楼层标定`、`4. 多层导航`。
- 自动识别并置顶多层仿真场景预设，实时显示 `sim`、`mapping_fastlio`、`waypoints`、`navigation` 栈状态与 `/lidar/points` 频率。
- 在「分层建图」页可直接启停仿真、FAST-LIO 建图、航点巡航、保存楼层地图并绑定楼层；非跨层任务期间可通过 `sim_teleport.py` 将仿真机器人传送至目标楼层继续建图。

### 3. 楼层与电梯可视化标定
- 每层绑定地图库中唯一的带栅格导航地图，并记录地图几何指纹（`resolution`、`width`、`height`、`origin`）；地图缺失、内容变动或原点旋转时自动告警。
- 支持在栅格图上单击放点、按住拖动设定朝向，或直接读取当前机器人位姿。
- 支持标定电梯门外交接点、可选轿厢内停靠位（`car`）与目的地，并配置楼层的 `rmf_floor` 及电梯启停状态与 `rmf_name`。

### 4. 多梯路线规划与栅格连通性预检
- 支持最多 4 次换乘（枚举上限 200 条简单路径），按「乘梯次数 × 60 + 直线距离」排序，返回最多 3 条候选路线及告警。
- 前端通过 Web Worker（`ui/passability.js`）拉取 `/api/maps/<map>/edit/grid`，按「预检半径」在保守自由空间（格值 `254`）上执行 BFS 连通性预检。

### 5. 一键起点环境准备与持久化跨层状态机
- 支持分步准备起点楼层环境：启动仿真、停止旧图导航、启动起点楼层 AMCL 导航栈（`clinic_rmf_humble` 场景自动选用 `amcl_both` 变体），并设置示例出生点位姿。
- 发出外部指令前先原子写入意图日志（`building.json` 与 `.bak`），状态机覆盖 `dispatch`、`driving`、`arrived`、`stopping`、`transfer`、`riding`、`starting`、`restarting`、`seed`、`verify`、`canceling`、`interrupted`、`done`、`ended`、`failed` 阶段，并内置超时保护（`canceling` 30 s、乘梯作业取消 20 s、`stopping` 40 s、`starting` 120 s、`restarting` 40 s）。

### 6. 自动推进、AMCL 原地收敛与启动自愈
- 开启 `auto_advance` 后，到达交接点自动停止本层导航、切图后发送初始位姿并在定位确认后自动派发下一段（首段仍需人工派发）。
- 设置初始位姿后，由 `amcl_settle.py` 调用 `/request_nomotion_update` 8 次（间隔 `0.3 s`）促使静止粒子收敛。
- 换层后新楼层导航栈在 `start_retry_s` 内未就绪时自动重启（每次换层最多重试 2 次）。
- Nav2 报告到达后校验实时定位与本段目标的距离不超过 `arrival_tolerance_m`，避免定位未更新时误判到达。

### 7. Open-RMF 全自动乘梯与安全联锁
- 开启 `auto_lift` 后，由后台作业 `lift_ride.py` 执行 5 阶段乘梯：`calling` → `boarding` → `in_transit` → `exiting` → `releasing`。
- 基于 `/wheel_odom` 闭环控制机器人驶入和驶出轿厢，自动判断是否倒车出梯。
- 全程校验新鲜 `/lift_states`（延迟 `≤ 2 s`）与 `/lidar/points` 行进方向扇区障碍（`±25°`，`z ∈ [-0.15, 0.50] m`，前向 `0.35–0.55 m` / 后向 `0.35–0.70 m`）；障碍持续超过 `8 s` 或无进展超过 `15 s` 立即停车报错，并落盘诊断轨迹 `ride_trace.jsonl`。
- 开启 `lift_bridge_doors` 后，乘梯期间将 `/adapter_door_requests` 转发到 `/door_requests`，适配无独立门控服务的 Gazebo 场景。

### 8. 定位核对、实时扫描叠加与重启安全恢复
- `verify` 阶段展示距交接点距离、朝向差、AMCL `x`/`y` 标准差，以及实时激光点云与占据栅格的贴合比例（`0.25 m` 内），支持人工确认或 `auto_verify` 自动接受。
- 异常中断或控制台重启后任务进入 `interrupted`；执行「核对并恢复」时按实际导航栈与乘梯作业状态安全接续，不重复派发运动指令。

## 前置条件

1. 控制台支持插件接口 `api: 1`，并具备 Nav2 + AMCL 定位导航栈及控制台 REST API（`/api/navigation/*`、`/api/mapping/*`、`/api/stacks`、`/api/maps/*/edit/grid`）。
2. 执行跨层任务前，至少标定 2 个有效楼层（每层绑定地图库中唯一的带栅格导航地图）、至少 1 部连通多层且启用的同名电梯交接点，以及至少 1 个目的地。
3. 使用 `auto_lift`（Open-RMF 自动乘梯）或 `verify_rmf_lift` 时：
   - 控制台 ROS 2 环境需安装 `rmf_lift_msgs`（开启 `lift_bridge_doors` 时还需 `rmf_door_msgs`）。
   - 需提供 `/lift_states`、`/lift_requests`、`/wheel_odom`、`/lidar/points` 与 `/cmd_vel` 话题。
   - 自动乘梯要求出发层与目标层均已标定轿厢内停靠位（`car`）。
4. 使用分层建图传送或双层示例的「仿真传送」时，需运行单一 Ignition Gazebo 世界且环境中可用 `ign` 命令行工具（调用 `/world/<world>/set_pose`）。

## 安装与使用流程

1. **安装并启用**：在控制台「插件 → 插件市场」安装「多楼层导航」，启用后重启控制台，从侧边栏进入「多楼层导航」页面。
2. **准备场景与地图**：
   - 快速体验：在「1. 示例与场景」一键导入内置双层办公楼示例包。
   - 自定义场景：选择多层仿真场景后进入「2. 分层建图」，依次启动仿真与 FAST-LIO 建图（可选航点巡航），逐层保存地图并绑定楼层；换层建图前先停止建图，再通过「仿真传送」或人工移动机器人到下一层。
3. **标定楼层与交接点**：进入「3. 楼层标定」，为每层绑定唯一地图，在栅格图上单击/拖动标定同名电梯交接点（启用自动乘梯时需同时标定两层轿厢停靠位 `car`）和目的地；若对接 Open-RMF，填写楼层 `rmf_floor` 与电梯 `rmf_name`，点击「保存标定」。
4. **规划并创建任务**：进入「4. 多层导航」，选择起点楼层、目标楼层、目的地及预检半径；点击「一键准备起点环境」（或自行在导航页启动起点地图并完成 AMCL 定位），点击「预览路线」选定路线后点击「创建任务」，再手动点击「发送本段目标」。
5. **换层与定位核对**：机器人到达电梯交接点后，插件停止本层导航并进入换层阶段——按配置执行 Open-RMF 自动乘梯、双层示例仿真传送，或人工转运后确认到达楼层。切图并完成 AMCL 原地更新后，核对定位指标与实时扫描重合度并点击「接受定位」（或由 `auto_verify` 自动接受），随后继续前往目的地；任务结束后自动记入「历史任务」。

## 参数与配置说明

### 插件设置（`plugin.yaml`，在「插件 → 设置」中配置）

| 参数键 | 类型 | 默认值 | 取值范围 | 说明 |
|---|---|---|---|---|
| `auto_advance` | `boolean` | `true` | `true` / `false` | 自动推进导航步骤：在交接点自动停止导航、切图后设初始位姿并在定位确认后派发下一段（首段仍由操作员派发）。 |
| `auto_verify` | `boolean` | `false` | `true` / `false` | 自动确认定位：连续至少 3 次检查通过且时间跨度 `≥ 2 s` 时自动接受交接点定位。 |
| `auto_lift` | `boolean` | `false` | `true` / `false` | 自动乘梯：使用 Open-RMF 呼梯并基于 `/wheel_odom` 进出轿厢（需两层均标定 `car`）。关闭后暂停发起新的自动乘梯。 |
| `lift_drive_speed` | `number` | `0.35` | `0.05` – `0.8` | 机器人通过电梯门进出轿厢的最大线速度（m/s）。 |
| `lift_timeout_s` | `number` | `180` | `30` – `600` | 在出发层和到达层分别等待电梯停稳并开门的最长墙钟时间（秒）。 |
| `lift_bridge_doors` | `boolean` | `false` | `true` / `false` | 乘梯期间将 `/adapter_door_requests` 转发到 `/door_requests`，适配无独立门控服务的 Gazebo 场景。 |
| `start_retry_s` | `number` | `45` | `≥ 10` | 换层后新楼层导航栈仍未就绪时的等待时间（秒），超时自动重启导航栈（每次换层最多重试 2 次，手动模式亦生效）。 |
| `anchor_tolerance_m` | `number` | `0.75` | `≥ 0` | 确认定位时机器人距标定交接点的最大位置容差（米）。 |
| `arrival_tolerance_m` | `number` | `1.0` | `≥ 0.1` | Nav2 报告到达后，定位位姿与本段目标的最大距离容差（米），超出则判定本段失败。 |
| `anchor_tolerance_deg` | `number` | `30` | `≥ 0` | 确认定位时机器人航向与标定航向允许的最大夹角（度）。 |
| `amcl_max_std_m` | `number` | `0.3` | `≥ 0` | 确认定位时 AMCL 在 `x` 和 `y` 方向标准差的上限（米）。 |
| `verify_rmf_lift` | `boolean` | `false` | `true` / `false` | 跨层切图前调用 `lift_probe.py` 核对 `/lift_states`，确认目标电梯在到达层已停稳、门全开且处于人工或 AGV 模式（需 `rmf_lift_msgs`）。 |

### 页面表单参数

| 参数 | 类型 | 默认值 | 取值范围 / 步长 | 说明 |
|---|---|---|---|---|
| 预检半径（`plan.radius`） | `number` | `0.33` | `0` – `2`，步长 `0.05` | 预览路线时在栅格图上检查已知自由空间连通性的机器人净空半径（米）。 |

## 输入、输出与接口

### 输入与持久化产物
- **输入**：控制台地图库中的 2D 导航地图与占据栅格（`/api/navigation/maps`、`/api/maps/<map>/edit/grid`）、导航栈实时状态/AMCL 位姿/激光扫描、建筑标定配置，以及 Open-RMF `/lift_states`、`/wheel_odom`、`/lidar/points` 话题。
- **状态存储**：插件数据目录下的 `building.json`（schema v2，保存楼层/电梯标定、当前任务状态机意图日志及最近 20 条历史任务摘要）及原子替换备份 `building.json.bak`（文件损坏时转存为 `building.json.bad-<ns>`）。
- **作业与导入产物**：Open-RMF 自动乘梯作业在作业目录输出 `result.json`、`error.json` 与诊断轨迹 `ride_trace.jsonl`；一键导入示例向控制台导入 `two_floor_office` SDF 场景及 `demo_two_floor_L1`、`demo_two_floor_L2` 地图。

### HTTP API 端点

| 方法与路径 | 说明 |
|---|---|
| `GET /api/ext/multi_floor_nav/building` | 获取当前建筑标定、`revision`、可用地图列表、`auto_lift` 状态与健康告警 |
| `PUT /api/ext/multi_floor_nav/building` | 校验并原子保存楼层、点位与电梯标定（基于 `revision` 乐观锁） |
| `POST /api/ext/multi_floor_nav/preview` | 规划并返回最多 3 条候选跨层路线及告警 |
| `POST /api/ext/multi_floor_nav/task` | 校验地图一致性并锁定所选路线创建跨层任务 |
| `GET /api/ext/multi_floor_nav/task` | 查询当前任务状态、`verify` 定位检查、乘梯进度、导航栈摘要与自动推进阻塞原因 |
| `GET /api/ext/multi_floor_nav/history` | 获取最近 20 条历史跨层任务摘要 |
| `POST /api/ext/multi_floor_nav/step` | 执行状态机动作（`dispatch`、`stop_floor`、`transfer`、`auto_lift`、`seed`、`verify`、`reseed`、`recover`、`end`） |
| `GET /api/ext/multi_floor_nav/workflow` | 获取 4 步向导状态（多层预设列表、系统栈状态、LiDAR 频率、示例安装状态、标定就绪度与推荐步骤） |
| `POST /api/ext/multi_floor_nav/demo/install` | 一键导入内置双层办公楼示例场景、`L1`/`L2` 地图与建筑标定 |
| `POST /api/ext/multi_floor_nav/mapping/action` | 执行分层建图与仿真辅助动作（`start_sim`、`start_mapping`、`stop_mapping`、`start_waypoints`、`stop_waypoints`、`save_floor`、`bind_floor`、`sim_transfer_floor`） |
| `POST /api/ext/multi_floor_nav/prepare` | 分步准备起点楼层环境（启动仿真、切换并启动 AMCL 导航栈、发送初始位姿并触发 AMCL 原地更新） |

## 局限与注意事项

- **单机单端约束**：仅面向单台轮式机器人、单栋建筑与单操作端调度；控制台的取消与停止接口为全局接口，不支持多端并发抢占控制。
- **定位与规模上限**：仅支持 AMCL 定位与每层绑定唯一导航地图；建筑上限 100 层、每层上限 500 个点位，路线规划最多 4 次换乘、枚举上限 200 条路径。
- **前端预检范围**：栅格连通性预检仅作提示（上限 800 万像素、净空半径上限 64 像素，仅认格值 `254` 为自由空间），不替代 Nav2 实际路径规划。
- **仿真传送限制**：跨层任务进行期间，「仿真传送」仅允许用于内置双层办公楼示例（`two_floor_office`）且每段限用一次，不经过电梯与梯控；多个 Ignition Gazebo 世界并存时 `sim_teleport.py` 会拒绝自动选择世界。
- **Open-RMF 自动乘梯与真机部署要求**：自动乘梯要求交接点与轿厢位相对位移处于 `0.5–10.0 m` 之间，且依赖 `/wheel_odom`、`/lidar/points`、`/lift_states` 实时有效；真机部署仍需宿主提供真机导航分支、底盘控制权管理与独立急停。
- **版本说明**：源码 `plugin.yaml` 当前为 `0.5.1`（含 4 步向导、双层示例包、分层建图与仿真传送），市场 `index.json` 当前收录的发布包为 `0.4.0`；如通过市场安装，请以实际安装版本的界面功能为准。
