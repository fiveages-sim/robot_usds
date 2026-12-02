# RobotEra L7 (FaSim Isaac)

## Entry points and variants

Top-level selections belong to `/L7`. The original defaults and variant order are
retained.

| Variant | Default | Behavior |
|---------|---------|----------|
| `Upper` | `upper` | Loads the upper body |
| `Lower` | `none` | `lower` adds both legs and releases the fixed upper-body root |
| `EE_Left` / `EE_Right` | `none` | `xhand1` attaches the shared left/right hand; `none` omits that hand |
| `Sensor` | `none` | `sensors` loads the D455/MID360 housings and RGB camera |
| `Physics` | `physx` | PhysX for the assembly |
| `ROS` | `none` | `enable` loads the clock, joint-state/command and camera bridge |
| `Robot` | `none` | Existing `none` selection |

For a fixed upper body with hands, camera and ROS, select:

```text
Upper=upper  Lower=none  EE_Left=xhand1  EE_Right=xhand1
Sensor=sensors  Physics=physx  ROS=enable
```

Use `ROS=none` for a preview without ROS. Select `Lower=lower` for a full body.
The standalone Upper retains Physics `none/physics/physx`, Sensor `none/sensors`
and Robot `none/robot`. Its Sensor default is `sensors`; Physics has no authored
selection. The standalone Lower defaults to `Physics=physx`.

## Shared hand assembly

The restored hierarchy is:

```text
/L7/L7_Upper/left_wrist_roll_link/Xhand1
    hand_base/AssemblerFixedJoint
    hand_index_bend_link
    ...
    joints/left_hand_*
/L7/L7_Upper/right_wrist_roll_link/Xhand1
    hand_base/AssemblerFixedJoint
    ...
    joints/right_hand_*
```

The fixed joint connects the wrist-roll rigid body to the hand's own `hand_base`.
The hand selects `Physics=physx`, Side `left` or `right`, and Flange, Sensor,
Robot and ROS `none`, as in the original assembly. Its independent `root_joint`
is disabled so it joins the L7 articulation rather than creating another root.

Both mounts translate `(0, 0, -0.051)` m relative to their wrist-roll links.
Orientation is derived from the new left/right TCP frames with the shared hand's
original 180-degree local Z correction. The payload transform and fixed joint
use the same mount, preserving closure at the attachment.

Wrist mass, center of mass and inertia are copied directly from the no-hand source:
each wrist has mass **0.091311 kg**. No palm inertia is subtracted or reconstructed.
The shared hand contributes its own independent palm and finger masses, inertias,
limits, collision settings and existing drive tuning. Hand data does not come
from the embedded hands of `12.1`.

The body has 19 upper-body DoF and 12 leg DoF. Each hand adds 12 DoF; a complete
assembly has **55 DoF**, 58 rigid bodies and two wrist-to-hand fixed joints.

## Articulation roots

With `Lower=none`, `/L7/L7_Upper/root_joint` fixes the upper body to the world and
owns the articulation root. With `Lower=lower`, that fixed joint is disabled and
the articulation root moves to `/L7/L7_Upper/base`.

The lower component's standalone `base` and `root_joint` are disabled when it is
assembled, and both hips attach to the Upper base. The two hand `root_joint`
prims are also disabled on assembly. These inactive prims are deliberate payload
overrides and may appear grey in the Stage tree; they are not active joints.

## Head sensors

Sensor housing meshes, materials and world poses come from the no-hand source.
The Sensor payload routes them to the existing sensor paths, and retains the
existing camera intrinsics, exposure and ROS camera path.

| Item | Path relative to `/L7/L7_Upper/neck_pitch_link` |
|------|------------------------------------------------|
| MID360 housing | `lidar_link/mid360_mount/MID360` |
| D455 housing | `stereo_link/stereo_optical_frame/D455` |
| RGB camera | `stereo_link/Camera` |

The lidar frame is at `(-0.014255, 0, 0.127300)` m, with a 180-degree X rotation.
The stereo frame is at `(0.074308, 0.04746145, 0.123940)` m with the source
orientation; the optical frame is coincident with it. Old housing mount corrections
are not reapplied. The camera rotates 180 degrees about optical X to convert
ROS optical axes to USD camera axes. MID360 is a visual housing; no lidar scan
or point-cloud publisher is added. The historical, unused `mid360_from_glb.usdc`
file is retained for layout continuity.

## ROS control

The existing ROS OmniGraph file is unchanged. Topics remain `/clock`,
`/isaac/joint_states`, `/isaac/joint_command`, `camera/color/image_raw` and
`camera/color/camera_info`. The camera gate skips rendering with Sensor disabled.

The existing joint bridge targets `/L7/L7_Upper/root_joint`. Use `Lower=none`
for that fixed-upper ROS setup. Selecting legs does not retarget the bridge or
supply a walking controller. The ROS workspace and controller models are unchanged.

```bash
source ~/ros2_ws/install/setup.bash
ros2 launch ocs2_arm_controller full_body.launch.py robot:=robotera_l7 hardware:=isaac
```

## Layout and verification

The original `L7.usda`, `components/L7_Upper`, `components/L7_Lower` and top-level
payload directories remain. `payloads/EE_Left/xhand1.usda` and
`payloads/EE_Right/xhand1.usda` reference the shared hand directly, as before.
There is no `components/L7_Upper/payloads/Hands` directory or flat embedded finger
rigid bodies beneath Upper.

Build script, pre-change backup, checksums and verification results are under
`/home/fiveages/workspace/l7_isaac_ws/artifacts/l7_nohand_xhand_20261201/`.
Verification covers all 32 Lower/EE/Sensor/ROS combinations, repeated hand
switching and standalone physics modes. It compares 32 body rigid bodies,
31 body joints and 45 body meshes to the no-hand source, plus 26 hand rigid bodies,
24 hand joints and 96 hand meshes to the shared hand source. Body geometry and
material resource files are byte-identical to the no-hand source. The maximum
joint-frame gap at zero pose is 8.59e-8 m / 2.40e-5 degrees.

The environment cannot access the NVIDIA driver. Isaac playback, rendering and
live ROS publications have not been verified by this update.
