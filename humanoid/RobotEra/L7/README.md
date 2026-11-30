# RobotEra L7 (FaSim Isaac)

Two-part humanoid USD: **L7_Upper** + **L7_Lower**, with XHand1 hands and head sensors attached through payloads. The default assembly is a world-fixed upper body with a 3-DoF waist, two 7-DoF arms and a 2-DoF neck.

## Variants

These selections belong to `/L7` in [L7.usda](L7.usda).

| Variant | Default | Choices and behavior |
|---------|---------|----------------------|
| `Upper` | `upper` | Loads waist, torso, arms and neck from `L7_Upper` |
| `Lower` | `none` | `lower` attaches both leg chains to the Upper pelvis and releases the fixed-world joint; `none` keeps the upper body world-fixed |
| `EE_Left` / `EE_Right` | `none` | `xhand1` attaches the corresponding shared XHand1 hand to its wrist |
| `Sensor` | `none` | `sensors` loads both D455 and MID360 under `L7_Upper`; `none` omits their payloads |
| `Physics` | `physx` | The assembled asset exposes `physx` |
| `ROS` | `none` | `enable` loads the clock, joint-state/command and camera bridge graphs |
| `Robot` | `none` | The assembled asset exposes `none` |

The standalone [L7_Upper](components/L7_Upper/L7_Upper.usda) has its own variants:
`Physics=none/physics/physx`, `Sensor=none/sensors`, and `Robot=none/robot`.
Its authored Sensor default is **sensors**, while Physics has no authored selection;
select **physx** for a standalone physics preview. The assembled L7 selects Upper
Physics through its own Physics payload and defaults Sensor to **none**.

## Quick open

```text
robots/humanoid/RobotEra/L7/L7.usda                       # assembled asset
robots/humanoid/RobotEra/L7/components/L7_Upper/L7_Upper.usda
robots/humanoid/RobotEra/L7/components/L7_Lower/L7_Lower.usda
```

For the upper-body setup, open `L7.usda` and select:

```text
Upper    = upper
Lower    = none
EE_Left  = xhand1
EE_Right = xhand1
Sensor   = sensors
Physics  = physx
ROS      = enable       # use none for a preview without ROS
```

For a full-body assembly, select `Lower=lower`. The Lower payload disables its
duplicate pelvis and attaches both hip chains to `L7_Upper/base`. It disables
`L7_Upper/root_joint` and places the articulation root on the Upper pelvis.
The supplied ROS WBC configuration and bridge setup below target the fixed upper
body; selecting Lower does not provide a leg or walking controller.

## ROS control

The ROS source package is `robotera_l7_description` under
`~/ros2_ws/src/robot-descriptions/humanoid/RobotEra/`.
Its README covers build, RViz, hardware selection and controller configuration.

For the fixed upper body, keep `Lower=none`, enable both XHand1 payloads, select
`ROS=enable`, then start simulation. In a ROS terminal:

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=robotera_l7 hardware:=isaac
```

The articulation root is `/L7/L7_Upper/root_joint`. The graph is authored against
this upper-body root; Lower composition changes that root as described above.

| Topic | Direction relative to Isaac | Content |
|-------|-----------------------------|---------|
| `/clock` | Publishes | Simulation time |
| `/isaac/joint_states` | Publishes | Articulation joint states |
| `/isaac/joint_command` | Subscribes | Joint commands for the articulation controller |
| `camera/color/image_raw` | Publishes | D455 RGB image, when Sensor is enabled |
| `camera/color/camera_info` | Publishes | Camera information, when Sensor is enabled |

The WBC model has **19 DOF** in order `[waist×3 | left arm×7 | right arm×7 | neck×2]`.
Its default modes are `HM_DUAL_RELATIVE_FIXED_BASE` and `HEAD_GAZE`.
The planning URDF freezes finger joints; the control model retains hand interfaces.
Controller/WBC update rate is 100 Hz and MPC frequency is 50 Hz.

## Head sensors

Both sensors follow `neck_pitch_link` and load from the
[Upper Sensor payload](components/L7_Upper/payloads/Sensor/sensors.usda).
`Sensor=none` removes both sensor payloads. The camera graph skips rendering when
its camera prim is absent.

| Sensor | Mesh source | Composed path under `/L7/L7_Upper` |
|--------|-------------|-------------------------------------|
| D455 | Shared `robots/sensors/realsense/d455.usd`, corresponding to `sensor_models/meshes/realsense/d455.glb` | `neck_pitch_link/stereo_link/stereo_optical_frame/D455` |
| MID360 | Existing `sensor_models/meshes/livox/mid360.glb`, converted to the L7-local [mid360_from_glb.usdc](components/L7_Upper/payloads/Sensor/mid360_from_glb.usdc) | `neck_pitch_link/lidar_link/mid360_mount/MID360` |

The camera prim is `neck_pitch_link/stereo_link/Camera`, with ROS frame ID
`stereo_optical_frame` (+Z forward, +X right, +Y down).

MID360 uses the existing shared GLB as its sole geometry source, without changing
the shared `common` directory. The local USD bakes GLB node transforms and retains
native scale, Z-up coordinates, triangles, normals and constant PBR materials.
Its root records the source GLB path and SHA256 for verification.

`lidar_link` remains at `xyz=(-0.014255, 0, 0.10675)` relative to the neck-pitch link.
The MID360 mount adds `xyz=(0.000005, 0, 0.01315)` and a 180-degree X rotation,
matching the ROS visual and aligning the dome center to the original head sphere.
The dome has about 0.5 mm radial clearance; its flat tip differs from the original
full spherical tip. The housing is visual geometry only: no lidar scan sensor or
point-cloud publisher is configured. Existing head mass properties are retained.

In ROS xacro, both housings use `xacro:unless value="$(arg isaac)"`:
`isaac:=false` loads their GLBs; `isaac:=true` omits the URDF visuals while retaining
the frames. The USD Sensor variant separately controls loading in Isaac.
Keep the original `meshes/body/lidar_link.glb` as a historical 5 mm frame marker;
it is not the lidar housing. Its imported marker visual and collider are disabled.

## Asset layout and maintenance

| Path | Role |
|------|------|
| `L7.usda` | Assembly entry point and top-level variants |
| `components/L7_Upper/` | Upper geometry, physics, sensor and robot layers |
| `components/L7_Lower/` | Standalone leg component and physics layers |
| `payloads/Upper/`, `payloads/Lower/` | Component composition and articulation-root handling |
| `payloads/EE_Left/`, `payloads/EE_Right/` | Shared XHand1 attachments and fixed joints |
| `payloads/ROS/enable.usda` | Clock, joint bridge and camera graphs |
| `components/L7_Upper/payloads/Sensor/` | D455/MID360 mounts and the GLB-derived MID360 USD |

When rebuilding from ROS, expand the description with `type:=none isaac:=true`
so hand and sensor housing meshes are supplied by their USD payloads. Preserve
the assembly's hand mounts, Sensor variants and ROS graph layers during reimport.

The MID360 conversion and verification scripts are currently in
`~/ros2_ws/artifacts/l7_lidar/` (`export_mid360.py`, `validate_mount.py`).
The exporter requires `pxr`, `trimesh` and `numpy`, reads the shared GLB, and stages
`mid360_from_glb.usdc` for the L7 Sensor directory. Re-run conversion after a source
GLB update and verify the mounted geometry before replacing the payload asset.
