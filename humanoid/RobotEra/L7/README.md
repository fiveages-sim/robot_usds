# RobotEra L7 (FaSim Isaac)

## Entry points and variants

G1-style **2-part** humanoid USD: `L7_Upper` + `L7_Lower`, hands via **EE payload**.

| Variant | Default | Behavior |
|---------|---------|----------|
| `Upper` | `upper` | waist + torso + neck + dual arms |
| `Lower` | `none` | `lower` adds both legs and releases the fixed upper-body root |
| `EE_Left` / `EE_Right` | `none` | `xhand1` attaches the shared left/right hand; `none` omits that hand |
| `Camera` | `none` | `camera` loads the D455 housing and RGB `head_camera` |
| `Lidar` | `none` | `lidar` loads the MID360 housing and Livox MID-360 `mid360_lidar` |
| `Physics` | `physx` | PhysX for the assembly |
| `ROS` | `none` | `enable` loads the clock, joint-state/command and camera bridge |
| `Robot` | `none` | Existing `none` selection |

**Import policy:** URDF expanded with `type:=none isaac:=true` (no hand meshes, no camera shells). Collision uses visual meshes (convex hull), not simplified boxes.


## Quick open

```text
robots/humanoid/RobotEra/L7/env/upper_sorting.usda   # parcel sorting (upper only + Xhand1)
robots/humanoid/RobotEra/L7/env/full.usda            # Upper + Lower + Xhand1
robots/humanoid/RobotEra/L7/L7.usda               # asset root
```

