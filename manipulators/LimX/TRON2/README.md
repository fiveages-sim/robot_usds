# LimX TRON2

本目录维护 TRON2 家族在 FaSim 中的组件、机型装配和拼装预览场景。
USD 使用米和千克，世界坐标系为 Z 向上。

## 目录

| 路径 | 用途 |
| --- | --- |
| `components/TRON2B_Torso`、`TRON2B_Head`、`TRON2B_Arm`、`TRON2_Gripper` | 躯干、头、双臂和夹爪的资产与安装层 |
| `components/TRON2_Fixed_Base` | DACH 固定底座及其躯干安装层 |
| `components/TRON2_Mobile_Base` | DAM 移动底盘装配、底盘传感器及拼装场景的躯干安装层 |
| `components/TRON2_Lift` | DAM 升降机构，供移动底盘装配引用 |
| `components/TRON2B_Upper` | 两款 B 型整机共用的上半身装配、物理、传感器开关与 ROS 配置 |
| `TRON2B_DACH/`、`TRON2B_DAM/` | 各机型的整机装配 USD 和独立 `env/` 场景 |
| `env/assembly.usda` | 家族组件拼装场景 |

A、B 共用的固定底座、移动底座、升降机构和夹爪采用 `TRON2_` 前缀。现有躯干、头部、双臂和上半身装配保留 `TRON2B_` 前缀。头部网格可共用，现有头部 USD 使用 B 型的关节配置。

组件目录保存自己的同名入口 USD、`payloads/` 以及适用的 `Textures/`。
Ranger Air 底盘从共享的 [Ranger Air 资产](../../../mobile_base/Agilex/Ranger%20Air)引用。
DAM 和 DACH 分别装配组件，共用 `TRON2B_Upper`。DAM 专用的安装关节、整机物理变体和 Isaac Robot 配置定义在 `TRON2B_DAM/TRON2B_DAM.usda`。

## 在 Isaac Sim 中拼装

打开 [env/assembly.usda](env/assembly.usda)，在 Stage 选中
`/tron2_assembly`，通过 Property 面板的 Variants 装入组件。
初始机器人只有躯干。

| 接口 | 默认 | 可选 |
| --- | --- | --- |
| `Base` | `none` | `Fixed_Base_DACH`、`Mobile_Base_DAM` |
| `Head` | `none` | `v1` |
| `Upper` | `none` | `dual_arms` |
| `Lower` | `none` | 预留轮足和双足 |
| `Rear` | `none` | 预留半人马后部模块 |

选择 `Upper=dual_arms` 后，在 `Arm_Left` 和 `Arm_Right` 上分别设置
`EE=tron2_gripper`，把夹爪装到各自末端的 TCP 接口。
装入移动底盘后，可以通过视口的相机下拉菜单查看 `chassis_camera`。
相机内参为预览值。

## 安装接口

- 躯干安装基准是 `Torso/Geometry/base_link`。头通过固定关节接入，双臂通过各自肩部的 `proximal_pitch_Joint` 接入。
- DACH 的 `Base_Dach/Geometry/base_2_Link` 固定到躯干。Articulation Root 在躯干。
- DAM 的 Ranger Air 接到升降支架，升降平台接到躯干。安装姿态对应 `lift_Joint = 0.611 m`。Articulation Root 在 `Ranger_Air/Geometry/chassis_Link`。
- 家族拼装和 DAM 的空场环境均用场景内的 `ParkedChassis` 固定移动底盘，方便预览升降。DAM 整机入口保留浮动底盘，不含 ROS 控制。

## 独立机型

- [DACH 整机](TRON2B_DACH/TRON2B_DACH.usda) · [空场](TRON2B_DACH/env/empty.usda)
- [DAM 整机](TRON2B_DAM/TRON2B_DAM.usda) · [空场](TRON2B_DAM/env/empty.usda) · [桌面](TRON2B_DAM/env/grasp_table.usda)

DACH 的 `fiveages.usda` 和 `grasp_table.usda` 使用远程 Omniverse
桌面道具。离线拼装和模型检查可使用各机型的 `env/empty.usda` 或家族拼装场景。
DACH 的躯干是头部、双臂和固定底座的安装基准，组合这些部件时使用 `Torso=v1`。
