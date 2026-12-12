# Webots Pick-and-Place Arena

A starter Webots project containing a three-axis articulated arm, a two-jaw gripper,
green pickup marker, blue drop-off marker, yellow cube, and an automated controller.

## Files
- `worlds/pick_and_place_arena.wbt` — simulation world and robot model
- `controllers/pick_place_controller/pick_place_controller.py` — motor sequence

## Run
1. Install Webots (R2025a or a compatible recent release).
2. Open `worlds/pick_and_place_arena.wbt` in Webots.
3. Let Webots compile/load the Python controller if prompted.
4. Press **Run** (▶) to execute the repeated pick-and-place sequence.

## Joint and device names
| Axis | Webots device | Function |
|---|---|---|
| q1 | `q1_base_rotation` | Base yaw |
| q2 | `q2_shoulder` | Shoulder pitch |
| q3 | `q3_vertical_lift` | Vertical wrist slide |
| Gripper | `left_jaw`, `right_jaw` | Two jaw sliders |

## Important engineering note
This is a runnable starter model, not a calibrated industrial robot. The arm's
link geometry and joint limits are illustrative. The controller uses preset joint
positions rather than inverse kinematics. Depending on the Webots version and
physics behavior, you may need to tune the q2/q3 positions and the pickup/drop
coordinates so the jaws align precisely with the cube. The cube is a dynamic
physics object; a physical grasp may require adding a connector or a supervisor
attachment mechanism if friction alone does not retain it reliably.
