# LimX TRON2 · FaSim USD 资产

本包包含 TRON2B 的四种装配，以及可在 Isaac Sim 中组合的躯干、头、手臂、夹爪、底座和腿足模块。USD 使用米、千克和 Z 向上的坐标系。

## 打开哪个文件

| 机型 | 默认装配 | 整机资产 | Isaac Sim 场景 |
| --- | --- | --- | --- |
| DACH | 固定底座、躯干、头、双臂和夹爪 | [整机 USD](TRON2B_DACH/TRON2B_DACH.usda) | [空场](TRON2B_DACH/env/empty.usda) · [抓取桌面](TRON2B_DACH/env/grasp_table.usda) · [共享桌面](TRON2B_DACH/env/fiveages.usda) · [ROS 2](TRON2B_DACH/env/ros2.usda) |
| DAM | Ranger Air、升降机构、躯干、头、双臂和夹爪 | [整机 USD](TRON2B_DAM/TRON2B_DAM.usda) | [空场](TRON2B_DAM/env/empty.usda) · [抓取桌面](TRON2B_DAM/env/grasp_table.usda) |
| SF | 躯干和双脚足 | [整机 USD](TRON2B_SF/TRON2B_SF.usda) | [空场](TRON2B_SF/env/empty.usda) |
| WF | 躯干和双轮足 | [整机 USD](TRON2B_WF/TRON2B_WF.usda) | [空场](TRON2B_WF/env/empty.usda) |

组合不同模块时，打开[家族拼装场景](env/assembly.usda)。离线检查优先使用各机型空场或家族拼装场景。DACH 抓取桌面引用远程道具，共享桌面还依赖 FaSim 的环境资产。

## 目录与职责

```text
TRON2/
├── components/             组件资产、组件间挂载接口和共享着色器
├── assemblies/assembly/    共享上半身装配和跨组件物理规则
├── TRON2B_DACH/             DACH 整机入口和环境
├── TRON2B_DAM/              DAM 整机入口和环境
├── TRON2B_SF/               SF 整机入口和环境
├── TRON2B_WF/               WF 整机入口和环境
└── env/assembly.usda        家族交互拼装场景
```

### 组件

| 组件 | 内容和复用关系 |
| --- | --- |
| [TRON2B_Torso](components/TRON2B_Torso) | 躯干、上身与腿足的连接基准、D435 和 IMU 安装坐标系。 |
| [TRON2B_Head](components/TRON2B_Head) | B 型头部的俯仰、偏航结构及 D455 挂载。 |
| [TRON2B_Arm](components/TRON2B_Arm) | 左右臂共用网格库和实例层，Side 层保留各侧的位姿和关节配置，EE 层定义末端工具挂载。 |
| [TRON2_Gripper](components/TRON2_Gripper) | 夹爪的外观、关节和物理配置，左右通过 Side 层接入。 |
| [TRON2_Fixed_Base](components/TRON2_Fixed_Base) | DACH 固定底座及躯干挂载接口。 |
| [TRON2_Mobile_Base](components/TRON2_Mobile_Base) | 引用共享 [Ranger Air](../../../mobile_base/Agilex/Ranger%20Air) 和升降组件，通过 `Physics/physics.usda` 固定 Ranger Air 与升降支架，维护底盘传感器及升降平台到躯干的挂载接口。 |
| [TRON2_Lift](components/TRON2_Lift) | 升降支架、平台、行程关节和碰撞。 |
| [TRON2B_Legs](components/TRON2B_Legs) | `feet_leg` 保存 SF 资源和共享大腿，`wheel_leg` 保存 WF 独有的小腿和轮足并引用共享大腿。两款腿足均引用手臂组件中的共用髋部网格。 |
| [Textures](components/Textures) | 家族共用的 `pbr.mdl` 着色器。 |

固定底座、移动底盘、升降机构和夹爪沿用 `TRON2_` 前缀。当前 B 型躯干、头、手臂和腿足使用 `TRON2B_` 前缀。

组件按需建立以下文件和目录。

| 层 | 用途 |
| --- | --- |
| 组件入口 `*.usda` | 组合组件自身的层，声明适用的变体。腿足通过各自的躯干挂载层接入。 |
| `payloads/base.usda` | 节点、连杆层级和局部坐标。 |
| `payloads/geometries.usd` | 可复用的网格库。 |
| `payloads/instances.usda`、`materials.usda` | 显示网格实例、材质绑定和材质定义。 |
| `payloads/Physics/` | `physics.usda` 管刚体和关节，`collisions.usda` 管碰撞声明，`collisions.usdc` 按需存放专用碰撞数据。 |
| `payloads/Mount/` | 组件装到其他节点时的接口。`torso.usda` 接躯干，`robot_root.usda` 接整机根，`sensor.usda` 维护本组件的传感器。 |
| `payloads/Side/`、`payloads/EE/`、`Textures/` | 按需存放左右侧配置、末端工具配置和组件自有贴图。 |

### 共享装配、机型和场景

[共享装配入口](assemblies/assembly/TRON2B_Assembly.usda) 为 DACH 和 DAM 组合躯干、头、双臂及其传感器。共享 `payloads/Physics/` 负责向下选择物理变体和设置跨组件碰撞过滤。SF、WF 和家族场景也引用共享 PhysX 层。普通夹爪随手臂进入 `NonDexHand` 自碰撞过滤组，`dexhand_self_collision.usda` 留作灵巧手接入模板。

机型入口选择组件并维护整机级配置。DACH 在整机入口定义 ROS 和 Robot 变体。DAM 在整机入口维护浮动底盘、整机物理和 Isaac Robot 配置。环境层负责地面、道具、驻车和预览初始位姿。

## 家族拼装

在 Isaac Sim 打开 [`env/assembly.usda`](env/assembly.usda)，选中 Stage 中的 `/tron2_assembly`，在 Property → Variants 中组合组件。默认只装躯干，躯干相机随默认传感器选项加载。

| 变体 | 默认 | 选项和约束 |
| --- | --- | --- |
| `Base` | `none` | `Fixed_Base_DACH` 或 `Mobile_Base_DAM`。 |
| `Head` | `none` | `v1`。 |
| `Upper` | `none` | `dual_arms`。 |
| `Lower` | `none` | `SF` 或 `WF`，在 `Base=none` 时出现。 |
| `Rear` | `none` | 预留后部模块。 |
| `Sensor` | `sensors` | `none` 关闭可选的传感器外观和相机视角。 |

装入双臂后，可在 `Arm_Left`、`Arm_Right` 上分别选择 `EE=tron2_gripper`。夹爪接在各臂的 TCP 接口。

### 安装与物理

- **DACH** 的固定底座通过 `base_2_Link` 接躯干 `base_link`，Articulation Root 位于躯干。
- **DAM** 的 Ranger Air 接升降支架，升降平台通过移动底盘的 `Mount/torso.usda` 接躯干。整机和家族场景共用这份固定关节。预览基准对应 `lift_Joint = 0.611 m`，Articulation Root 在 `Ranger_Air/Geometry/chassis_Link`。DAM 空场和家族场景使用 `ParkedChassis` 做驻车预览。
- **SF/WF** 以躯干 `base_link` 为安装基准。右腿显示网格沿各连杆的局部 Y 镜像，WF 大腿另有安装旋转。髋部、小腿和足端均使用凸包。SF 保留脚底承载面和多个接触点的布局，WF 保留轮轴、轮径和轮宽。空场和家族拼装可固定躯干用于被动预览。

### 碰撞约定

- 机器人组件使用 `PhysicsMeshCollisionAPI` 和 `physics:approximation = "convexHull"`。场景地面和道具各自管理碰撞。
- 躯干、头、手臂、夹爪和固定底座在 `Physics/collisions.usda` 写碰撞声明。实例层通过子层把声明组合到同一网格原型，使 USD 实例继续共用显示网格数据，并保留碰撞 Prim 路径。固定底座的独立支撑凸包也在该碰撞层定义。
- SF/WF 在物理层加载 `collisions.usda`。脚底原有盒体和接触球改为网格凸包，轮足原有圆柱改为圆周 32 段的网格凸包。左右同尺寸形状共用 `collisions.usdc` 的网格。球和圆柱的接触面现在是多面体近似。
- 升降机构继续使用 `Physics/collisions.usdc` 中的专用凸包。Ranger Air 继续引用共享底盘资产自带的凸包。跨组件碰撞过滤由共享装配层管理。

### 传感器与控制

| 位置 | 资产和仿真节点 |
| --- | --- |
| 头部 | 共享 D455 外壳及 `head_camera` USD 相机。 |
| 躯干 | 共享 D435 外壳及 `bottom_camera` USD 相机。IMU 保留 `base_imu` 坐标系和固定关节。 |
| DAM 底盘 | `chassis_camera` USD 相机及前后两个共用网格的 C1 雷达外观实例。 |

三处相机可从 Isaac Sim 视口菜单切换，当前内参用于预览。C1 和 IMU 的仿真数据输出尚未接入。DAM 尚未接入 ROS 控制，SF 和 WF 尚未接入站立或行走控制。
