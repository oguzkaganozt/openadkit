# Vision Pilot on CARLA simulation

A kit on `carla-simulation`: Vision Pilot drives from the front camera, and
Open AD Kit's control and vehicle containers follow its trajectory as they
are. Only the differences from the base deployment are here.

| File | What it changes |
| --- | --- |
| `deployments/visionpilot-carla/compose.yaml` | Adds the `visionpilot` service; keeps `planning` idle, so Vision Pilot is the one source of `/planning/trajectory` |
| `deployments/visionpilot-carla/sensor_mapping.yaml` | Enables `CAM_FRONT` at 53 degrees, the field of view Vision Pilot is built for |
| `deployments/visionpilot-carla/vision_pilot*.conf` | Vision Pilot's settings: ROS 2 input, CPU inference, trajectory output in the map frame |

Vision Pilot publishes `/planning/trajectory` in the map frame itself
(`planning.output = trajectory`, `trajectory.frame = map`), with the ego pose
and speed from `/localization/kinematic_state`.

## Run

Set `VISIONPILOT_IMAGE` to a Vision Pilot image built with the ROS 2 interface
and pinned by digest (`name@sha256:...`), in
`~/.config/openadkit/visionpilot-carla.env`. Then, from this directory:

```bash
openadkit run visionpilot-carla
```

## Before a closed-loop run

- Vision Pilot's homography for the `CAM_FRONT` mount of the CARLA sensor kit.
- `trajectory.origin_to_base_link_x_m` in `vision_pilot_ros2.conf`, from the
  same calibration.
- A kit deployment runs on one host. Split host (Vision Pilot on an Arm
  computer, CARLA on a GPU computer) needs the camera in the Zenoh allowlist.
