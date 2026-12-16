# xArm 1S | Robotic Manipulation Lab

**SCRAPYARD LABS · Bench testing**

This project uses a Hiwonder xArm 1S as a platform for exploring servo motion, repeatable routines and camera-assisted robotics. A camera mounted near the claw supports computer-vision experimentation.

## Hardware baseline

| Component | Role |
|---|---|
| Hiwonder xArm 1S | Servo-driven manipulator with gripper |
| USB serial / Bluetooth | Control-link experiments |
| Claw-mounted camera | Visual input |
| Host workstation | Motion scripting and computer-vision tests |

```mermaid
flowchart LR
 A[Motion routine] --> B[Arm control interface] --> C[Servo joints and claw]
 D[Camera] --> E[Vision pipeline]
 E -. proposed feedback .-> A
```

## Development record

- [x] Repeatable scripted motion and sweep routines developed.
- [x] Camera detection and YOLO experiments demonstrated separately.
- [ ] Resolve intermittent control connectivity and verify reliable motion.
- [ ] Calibrate joint limits and camera geometry.
- [ ] Test closed-loop visual feedback in a constrained workspace.
- [ ] Evaluate standalone embedded computing options.

Closed-loop autonomous manipulation is a future objective, not a demonstrated capability. Testing requires appropriate mechanical clearance and operator supervision.

[SCRAPYARD LABS portfolio](https://github.com/jeepstang3471-glitch)
