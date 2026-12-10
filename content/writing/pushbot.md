+++
title = "PushBot: Running a 500 Hz MuJoCo Humanoid and Recurrent RL Policy in the Browser"
date = 2026-12-10
slug = "pushbot"
description = "How PushBot runs a 500 Hz MuJoCo 3.3.8 WASM Unitree G1 humanoid and a 50 Hz recurrent ONNX RL policy in a static browser tab, with a lockstep counterfactual ghost twin and live physics X-ray."
og_image = "images/pushbot/ghost-xray.png"
+++

**Live simulator:** [schlieper.ch/pushbot](https://schlieper.ch/pushbot/) | **Source code:** [github.com/xSurus/pushbot](https://github.com/xSurus/pushbot)

## Why build this?

Most humanoid locomotion demos are pre-rendered videos. Videos show that a policy can walk or recover from a shove, but they hide how thin the stability margin actually is once real-world imperfections enter the loop: a few dozen milliseconds of control latency, a low-friction floor, or saturated ankle actuators.

[PushBot](https://schlieper.ch/pushbot/) puts a real Unitree G1 humanoid physics simulation and a real recurrent reinforcement learning locomotion policy directly in a static browser tab. You can steer the robot with `W/A/S/D`, drag any body part to shove it, throw blocks at it, perturb latency and friction live, and inspect the resulting contact forces and Capture Point margin in real time.

![PushBot running a nominal Unitree G1 alongside a translucent orange counterfactual ghost twin with +35 ms control latency and live ground reaction force X-ray](/images/pushbot/ghost-xray.png)

## How a real humanoid RL simulator fits in a static browser tab

Nothing runs on a backend server. Every physics step, neural network forward pass, and 3D frame executes client-side on GitHub Pages:

- **Physics at 500 Hz:** MuJoCo 3.3.8 compiled to WebAssembly via `mujoco-js`, stepping the full Unitree G1 articulated rigid-body model at `dt = 0.002 s` (10 physics substeps per policy tick).
- **Policy inference at 50 Hz:** ONNX Runtime Web (WebGPU with WASM fallback) running the open-source pre-trained Unitree G1 LSTM-64 locomotion policy from [`unitreerobotics/unitree_rl_gym`](https://github.com/unitreerobotics/unitree_rl_gym) (BSD-3-Clause). The PyTorch recurrent actor was exported to ONNX with explicit hidden and cell state inputs/outputs, verified to `2.38e-6` max absolute error against PyTorch across multi-step rollouts.
- **Observation and action interface:** A 47-dimensional pure proprioceptive observation vector (base angular velocity, projected gravity, velocity commands, 12 leg joint positions and velocities, previous actions, and gait phase sin/cos) producing target joint positions for the 12 leg actuators, tracked by a PD controller at 500 Hz.
- **Geometry:** 27 official Unitree G1 CAD `.STL` meshes loaded into Three.js, driven directly from MuJoCo's per-body `xpos` and `xquat` buffers each render frame.

## The Dual-World Counterfactual Ghost Twin

Single-robot sliders make it hard to tell whether a fall happened because of the perturbation or because the shove was already unrecoverable. PushBot solves this by stepping two lockstep MuJoCo `MjData` worlds in parallel, each with its own independent LSTM hidden state `(h, c)`.

Both worlds start from the exact same state, receive the exact same `W/A/S/D` velocity commands, and absorb the exact same external impulses at the exact same simulation tick. The translucent orange ghost twin differs in exactly one sim-to-real parameter:

- **`+35 ms` Control Latency:** Buffers policy observations/actions through a delay ring while keeping the physics identical.
- **`0.30x` Ice Floor:** Drops foot-floor sliding friction to 30% of nominal.
- **`0.60x` Weak Motors:** Caps actuator torque authority at 60%.

When you shove the robot, you immediately see the nominal policy plant a clean recovery step while the `+35 ms` latency or `0.30x` ice ghost diverges and tips over.

## Live Physics X-Ray and Custom `.onnx` Drop-In

To make failure modes legible rather than purely visual, PushBot exposes the underlying MuJoCo solver state and stability geometry live in the viewport:

- **3D Ground-Reaction Forces:** Extracted directly from MuJoCo's constraint force buffer (`efc_force`) at active foot-floor contacts and rendered as scaled 3D force arrows under each foot.
- **Per-Joint Torque Saturation Halos:** Highlights leg actuators as they approach their torque limits so you can see ankle pitch or knee saturation before a fall begins.
- **LIPM Capture Point Margin:** Computes the Linear Inverted Pendulum Model (LIPM) instantaneous Capture Point relative to the foot support polygon, plotting both center of mass and Capture Point live alongside the scalar stability margin in centimeters.
- **Any-Body Click-and-Drag Shoves:** Raycasting against the G1 meshes lets you pull from any link (shoulder, torso, hip, leg) with a live impulse readout in `N·s`.
- **Custom `.onnx` Drop-In:** Dropping any compatible Unitree G1 `.onnx` checkpoint onto the page swaps the active policy in place, making it straightforward to compare custom trained policies under identical pushes and perturbations.

![Dragging the left shoulder of the Unitree G1 to apply a 17 N·s impulse with live LIPM Capture Point margin and sim-to-real perturbation controls](/images/pushbot/shoulder-shove.png)

## Engineering Gotchas We Hit

Three practical issues took the most debugging while getting the browser build to behave cleanly:

1. **Undoing MuJoCo's internal mesh centering (`mesh_pos` / `mesh_quat`):** When MuJoCo compiles an `.STL` mesh, it shifts and rotates the vertices into its own principal-axis frame and stores the transform in `mesh_pos` and `mesh_quat`. If you load the raw `.STL` files in Three.js and apply only the XML geom or body pose, every visual link floats off its joint. Inverting MuJoCo's compiled mesh offset when binding each `.STL` restores exact alignment with the XML link frames.
2. **Passive joint damping after a fall:** Once a walking policy hits the ground, its proprioceptive observations go far out of distribution and it commands aggressive leg swings against the floor. Those repeated high-impulse floor contacts both look terrible and burn extra MuJoCo constraint solver iterations. Detecting a fall and switching the actuators to passive joint damping stops the robot from kicking the floor and keeps frame times steady until reset.
3. **Keeping the static WASM bundle lean for GitHub Pages:** Shipping MuJoCo WASM, ONNX Runtime Web, and 27 CAD meshes as a pure static site means every megabyte affects time-to-interactive. Keeping only the required runtime backends, serving static assets directly without heavy bundling overhead, and avoiding redundant mesh copies kept the site fast to boot in a cold browser tab.

## Attribution and Open Source

The pre-trained Unitree G1 LSTM-64 locomotion policy and Unitree G1 robot description/meshes originate from [`unitreerobotics/unitree_rl_gym`](https://github.com/unitreerobotics/unitree_rl_gym) under the BSD-3-Clause license.

- Live simulator: [schlieper.ch/pushbot](https://schlieper.ch/pushbot/)
- Source code and ONNX export tooling: [github.com/xSurus/pushbot](https://github.com/xSurus/pushbot)
