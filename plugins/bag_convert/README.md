[← 返回插件目录](../../README.md) · [控制台本体 (slam-autonav-console)](https://github.com/Leonhart999/slam-autonav-console)

# 数据包转换（`bag_convert`）

将 ROS1 `.bag` 数据包转换为 ROS2 数据包（`sqlite3` 或 `mcap`），直接输出到控制台上传目录供回放页播放，支持话题筛选以及将 Livox `CustomMsg` 转换为 `sensor_msgs/msg/PointCloud2`。

| 项目 | 说明 |
| --- | --- |
| 插件 ID | `bag_convert` |
| 当前版本 | `0.1.0` |
| 插件接口版本 | `api: 1` |
| 分发方式 | 插件市场（`bundled-bag_convert-v0.1.0`） |
| 许可证 | MIT（上游依赖 `rosbags` 为 Apache-2.0） |
| 源码仓库 | [slam-autonav-console / robot_console/plugins/bag_convert](https://github.com/Leonhart999/slam-autonav-console/tree/main/robot_console/plugins/bag_convert) |
| 上游项目 | [ternaris/rosbags](https://gitlab.com/ternaris/rosbags) |
| Python 依赖 | `rosbags==0.11.9`、`numpy>=1.23,<3` |
| 界面入口 | 侧边栏「数据包转换 / Bag converter」（路径 `main`）；全局设置位于「插件 → 设置」 |

## 简介与适用场景

控制台回放与建图流水线基于 ROS2（Humble）数据包运行。当手头的数据集为 ROS1 `.bag` 格式（例如公开 LiDAR-IMU 数据集或旧版设备录制的 Livox `CustomMsg` 数据包）时，可通过本插件在浏览器内完成扫描、话题检查、选择性转换与回放衔接，无需手动配置 ROS1/ROS2 混合环境。

主要适用场景：

- 将 ROS1 `.bag` 批量或单次转换为 ROS2 `sqlite3`（`.db3`）或 `mcap`（`.mcap`）数据包并直接进入控制台回放列表。
- 剔除不需要的图像等大体积话题，只保留 LiDAR、IMU 等建图所需话题。
- 将 `livox_ros_driver/msg/CustomMsg` 或 `livox_ros_driver2/msg/CustomMsg` 转为标准 `sensor_msgs/msg/PointCloud2`（含逐点时间与线号），使控制台 SLAM 适配器可直接读取。

## 界面预览

![数据包转换插件界面](../../docs/images/plugin_bag_convert.png)

## 核心功能

- **自动发现 ROS1 `.bag` 文件**：汇总控制台上传目录及其父目录、`GET /api/playback/bags` 返回的数据包根目录，以及插件设置 `search_dirs` 中配置的额外目录（支持 `~` 展开）；递归搜索最多 4 层子目录，自动跳过隐藏目录、隐藏文件及包含 `metadata.yaml` 的 ROS2 数据包目录。
- **网页端流式上传与管理**：支持将本地 `.bag` 流式上传至 `<upload_dir>/ros1/`，采用 2 MiB 分块刷盘、`.part` 临时文件原子替换并校验字节数，界面实时显示上传进度；支持删除通过本页上传且当前未在转换中的 `.bag` 文件。
- **ROS1 话题检查（`bagtool.py`）**：解析数据包时长、起止时间戳、总消息数、文件大小及每个话题的类型、条数与平均频率（Hz）；自动标注 Livox 话题（`livox_ros_driver/msg/CustomMsg`、`livox_ros_driver2/msg/CustomMsg`）与图像话题（`sensor_msgs/msg/Image`、`sensor_msgs/msg/CompressedImage`），前端首次检查后默认勾选所有非图像话题。
- **ROS1 转 ROS2（`worker.py`）**：基于 `rosbags`（`AnyReader`、`create_connections_converters`、`Writer` version 8，目标 typestore 为 `Stores.ROS2_HUMBLE`）输出 `sqlite3` 或 `mcap` 格式；先写入同盘隐藏暂存目录 `<upload_dir>/.bag_convert/<uuid>/<name>`，完成后原子重命名至 `<upload_dir>/<name>`，防止回放页读取到未写完的包；启动新转换前自动清理非活跃任务的遗留暂存目录。
- **Livox `CustomMsg` 转 `PointCloud2`（`livox.py`）**：直接解包 ROS1 序列化的 `CustomMsg`，过滤 `(0, 0, 0)` 零点，构造 24 字节小端紧凑点格式（`x`、`y`、`z`、`intensity`、`time`、`ring`、`tag` 及 1 字节填充），以 `ROS2_HUMBLE` CDR 序列化写出为标准 `sensor_msgs/msg/PointCloud2`。
- **异步任务与进度跟踪**：基于插件接口 v1 后台任务机制（每 1.5 s 轮询状态），分阶段显示 `opening` / `converting` / `finishing` 进度，支持取消、查看日志与清理记录；完成后展示各话题转换前后统计，并提供「去回放页」（`#/playback`）快捷跳转。

## 前置条件

1. 在插件页面顶部通过 `PythonGate` 为插件创建独立 Python 虚拟环境并安装依赖（`rosbags==0.11.9`、`numpy>=1.23,<3`）。
2. 控制台上传目录（`GET /api/playback/storage` 返回的 `upload_dir`）至少保留 `512 MiB` 剩余磁盘空间；上传 `.bag` 文件时要求「文件大小 + 512 MiB」不超过可用空间。

## 安装与使用流程

1. 在控制台「插件」页从插件市场安装并启用「数据包转换（`bag_convert`）」。
2. 从侧边栏进入「数据包转换」页面；若顶部 `PythonGate` 提示环境未就绪，点击安装等待 `rosbags` 与 `numpy` 安装完成。
3. 在「ROS1 数据包」列表中选择已发现的 `.bag` 文件，或点击「上传 `.bag`」上传本地文件；如需扫描其他目录，可在「插件 → 设置」中填写 `search_dirs` 后刷新列表。
4. 选中文件后页面自动执行话题检查；在话题表格中核对或勾选需要保留的话题（默认已勾选所有非图像话题）。
5. 若数据包包含 Livox `CustomMsg` 话题，按需开启或关闭「Livox CustomMsg 转成 PointCloud2」（检测到 Livox 话题时默认开启）。
6. 确认或修改「输出名称」（默认根据原文件名清理后拼接 `_ros2`）与存储格式（`sqlite3` 或 `mcap`），点击「开始转换」。
7. 在下方任务列表中等待任务完成，核对输出路径与各话题条数/点数后，点击「去回放页」直接播放生成的 ROS2 数据包。

## 参数与配置说明

### 插件全局设置（`plugin.yaml`）

在控制台「插件 → 设置」中配置：

| 参数名 | 类型 | 默认值 | 范围 / 约束 | 说明 |
| --- | --- | --- | --- | --- |
| `search_dirs` | `text` | 空 | 最大长度 4000 | 额外查找 `.bag` 的目录路径，每行一个，支持 `~` 展开 |
| `storage` | `select` | `sqlite3` | `sqlite3` \| `mcap` | 默认 ROS2 数据包存储格式 |

### 转换表单参数（`POST /api/ext/bag_convert/convert`）

| 参数名 | 类型 | 默认值 | 范围 / 约束 | 说明 |
| --- | --- | --- | --- | --- |
| `topics` | `string[]` | 首次检查后默认全选非图像话题 | 空数组表示转换全部话题 | 待保留并转换的话题列表 |
| `livox` | `boolean` | 检测到 Livox 话题时为 `true` | 仅在检测到 Livox 话题时显示 | 是否将 Livox `CustomMsg` 转换为 `sensor_msgs/msg/PointCloud2` |
| `storage` | `enum` | 继承全局设置 `storage` | `sqlite3` \| `mcap` | 本次转换的 ROS2 存储格式 |
| `name` | `string` | `<stem>_ros2` | 必填，正则 `^[A-Za-z0-9_.-]{1,64}$` 且不能以 `.` 开头 | 输出 ROS2 数据包目录名 |

## 输入、输出与接口

### 输入与输出产物

- **输入**：位于控制台数据包目录、上传目录（含 `<upload_dir>/ros1/` 上传文件）或 `search_dirs` 中的 ROS1 `.bag` 文件。通过网页上传的文件名须符合 `^[A-Za-z0-9_.()\- ]{1,120}\.bag$` 且不能以 `.` 开头。
- **输出数据包**：`<upload_dir>/<name>/` 目录下的 ROS2 数据包（含 `metadata.yaml` 及 `.db3` 或 `.mcap` 数据文件，`rosbag2` version 8，`ROS2_HUMBLE` typestore）。
- **任务产物**：任务目录下的 `input.json`、`result.json`（记录 `output`、`name`、`size`、`seconds`、`messages`、`storage` 及各话题转换前后类型、条数与点数）及失败时的 `error.json`。

### HTTP API 端点

| 方法与路径 | 说明 |
| --- | --- |
| `GET /api/ext/bag_convert/sources` | 列出已发现的 ROS1 `.bag` 文件、`upload_dir`、`roots`、磁盘剩余空间及默认 `storage` |
| `POST /api/ext/bag_convert/inspect` | 检查单个 `.bag`（请求体 `{path}`），返回时长、消息数、大小及话题列表（单次超时 180 s） |
| `POST /api/ext/bag_convert/convert` | 提交后台转换任务（请求体 `{path, name, topics, livox, storage}`） |
| `PUT /api/ext/bag_convert/upload?name=<name>&size=<bytes>` | 以原始请求体流式上传 `.bag` 至 `<upload_dir>/ros1/` |
| `DELETE /api/ext/bag_convert/upload?path=<path>` | 删除通过本页上传且未在转换中的 `.bag` 文件 |
| `GET /api/ext/bag_convert/jobs` | 列出后台转换任务 |
| `GET /api/ext/bag_convert/jobs/{jid}` | 查询单个任务状态与结果 |
| `POST /api/ext/bag_convert/jobs/{jid}/cancel` | 取消运行中的任务 |
| `DELETE /api/ext/bag_convert/jobs/{jid}` | 删除任务记录 |
| `GET /api/ext/bag_convert/jobs/{jid}/log` | 查看任务运行日志 |
| `POST /api/plugins/bag_convert/python/install` | 安装插件独立 Python 虚拟环境依赖 |

## 局限与注意事项

- **路径白名单与防穿越**：后端通过 `os.path.realpath` 与 `commonpath` 校验路径，`inspect` 与 `convert` 仅允许访问可搜索根目录内的 `.bag` 文件，`DELETE /upload` 仅允许删除 `<upload_dir>/ros1/` 中由本页上传的文件。
- **目录扫描深度**：自动发现固定最多递归 4 层子目录（`DEPTH = 4`），并跳过隐藏目录与隐藏文件。
- **不覆盖同名输出**：目标目录 `<upload_dir>/<name>` 已存在或存在同目标运行中任务时，接口返回 `409 output_exists`。
- **Livox 消息支持范围**：Livox 转换仅支持 `livox_ros_driver/msg/CustomMsg` 与 `livox_ros_driver2/msg/CustomMsg`。若关闭转换为 `PointCloud2`，保留的 `CustomMsg` 在 ROS2 回放阶段需要宿主机额外安装对应 Livox 驱动消息包。
- **磁盘空间与超时**：剩余空间低于 `512 MiB` 时拒绝上传或启动转换（`507 no_space`）；剩余空间小于源包大小的 1.1 倍时页面显示低空间警告。话题检查（`bagtool.py`）单次超时上限为 `180 s`。
