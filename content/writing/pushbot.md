+++
title = "PushBot: running a 500 Hz MuJoCo humanoid and recurrent RL policy in the browser"
date = 2026-12-10
slug = "pushbot"
description = "How PushBot runs a 500 Hz MuJoCo 3.3.8 WASM Unitree G1 humanoid and a 50 Hz recurrent ONNX RL policy in a static browser tab, with a lockstep counterfactual ghost twin and live physics X-ray."
og_image = "images/pushbot/ghost-xray.png"
+++

**Live simulator:** [schlieper.ch/pushbot](https://schlieper.ch/pushbot/) | **Source code:** [github.com/xSurus/pushbot](https://github.com/xSurus/pushbot)

## Why build this?

Browser-based MuJoCo policy viewers like `mjswan`, `humanoid-policy-viewer`, and NVIDIA Metatron already run Unitree G1 policies live in the browser. PushBot adds a lockstep counterfactual setup: it clones the full simulation state, including LSTM memory and the latency buffer, into a second world that differs in one parameter. Videos and single-robot runs show that a policy can walk or recover from a shove, while a side-by-side comparison exposes how thin the stability margin is once a few dozen milliseconds of control latency, a low-friction floor, or weaker ankle actuators enter the loop.

[PushBot](https://schlieper.ch/pushbot/) puts a Unitree G1 humanoid physics simulation and a recurrent reinforcement learning locomotion policy directly in a static browser tab. You can steer the robot with `W/A/S/D`, drag any body part to shove it, throw blocks at it, perturb latency and friction live, and inspect the resulting contact forces and Capture Point margin as they happen.

![PushBot running a nominal Unitree G1 alongside a translucent orange counterfactual ghost twin with +36 ms control latency and live ground reaction force X-ray](/images/pushbot/ghost-xray.png)

## How it fits in a static browser tab

Nothing runs on a backend server. Every physics step, neural network forward pass, and 3D frame executes client-side on GitHub Pages.

Physics runs at 500 Hz using MuJoCo 3.3.8 compiled to WebAssembly via `mujoco-js`, stepping the Unitree G1 articulated rigid-body model at `dt = 0.002 s` (10 physics substeps per policy tick). Policy inference runs at 50 Hz in ONNX Runtime Web (WASM, CPU), executing the open-source pre-trained Unitree G1 LSTM-64 locomotion policy from [`unitreerobotics/unitree_rl_gym`](https://github.com/unitreerobotics/unitree_rl_gym) (BSD-3-Clause). The PyTorch recurrent actor was exported to ONNX with explicit hidden and cell state inputs and outputs, verified to `2.38e-6` max absolute error against PyTorch across 25 recurrent steps on random inputs.

At each policy tick, a 47-dimensional proprioceptive observation vector (base angular velocity, projected gravity, velocity commands, 12 leg joint positions and velocities, previous actions, and gait phase sin/cos) maps to 12 leg actions (`targets = 0.25 x action + default pose`), tracked by a PD controller at 500 Hz. For rendering, 27 Unitree G1 CAD `.STL` meshes are loaded into Three.js and driven directly from MuJoCo's per-body `xpos` and `xquat` buffers each frame.

## The dual-world counterfactual ghost twin

Single-robot sliders make it hard to tell whether a fall happened because of the perturbation or because the shove was already unrecoverable. PushBot addresses this by stepping two MuJoCo `MjData` worlds in lockstep, each with its own independent LSTM hidden state `(h, c)`.

Both worlds start from a shared state, receive identical `W/A/S/D` velocity commands, and absorb identical external impulses on the same simulation tick. Compared against the primary robot at default conditions, the translucent orange ghost twin differs in one deployment perturbation: `+36 ms` control latency delays policy actions through a ring buffer while keeping physics identical, `0.30x` ice floor drops foot-floor sliding friction to 30% of nominal, and `0.60x` weak motors scales the PD actuator torque to 60%.

Under a lateral shove (such as a 17 N·s impulse), the primary policy at default conditions can plant a recovery step while the `+36 ms` latency or `0.30x` ice ghost can diverge and fall.

## Live physics X-ray and custom `.onnx` drop-in

PushBot extracts 3D ground-reaction forces directly from MuJoCo's constraint force buffer (`efc_force`) at active foot-floor contacts and renders them as scaled 3D arrows under each foot. Per-joint torque saturation halos highlight leg actuators as they approach their limits so ankle pitch or knee saturation is visible before a fall begins. The Linear Inverted Pendulum Model (LIPM) instantaneous Capture Point is computed relative to the foot support polygon, plotting both center of mass and Capture Point live alongside the scalar stability margin in centimeters.

Raycasting against the G1 meshes lets you click and drag any link (shoulder, torso, hip, leg) with a live impulse readout in `N·s`. A push survival map runs a 16-direction x 5-impulse survival grid in the browser to compare nominal and perturbed recovery. Dropping any compatible 47-input, 12-output Unitree G1 `.onnx` checkpoint onto the page swaps the active policy in place.

![Dragging the left shoulder of the Unitree G1 to apply a 17 N·s impulse with live LIPM Capture Point margin and deployment perturbation controls](/images/pushbot/shoulder-shove.png)

## Engineering gotchas I hit

Three practical issues took the most debugging while getting the browser build to behave cleanly.

First, undoing MuJoCo's internal mesh centering (`mesh_pos` / `mesh_quat`). When MuJoCo compiles an `.STL` mesh, it shifts and rotates the vertices into its own principal-axis frame and stores the transform in `mesh_pos` and `mesh_quat`. If you load the raw `.STL` files in Three.js and apply only the XML geom or body pose, every visual link floats off its joint. Inverting MuJoCo's compiled mesh offset when binding each `.STL` restores alignment with the XML link frames.

Second, passive joint damping after a fall. Once a walking policy hits the ground, its proprioceptive observations go far out of distribution and it commands aggressive leg swings against the floor. Those repeated high-impulse floor contacts look unnatural and burn extra MuJoCo constraint solver iterations. Detecting a fall and switching the actuators to passive joint damping stops the robot from kicking the floor and keeps frame times steady until reset.

Third, keeping the static WASM bundle lean for GitHub Pages. Shipping MuJoCo WASM, ONNX Runtime Web, and 27 CAD meshes as a static site means asset size directly affects initial load time. Keeping only the WASM runtime backend, decimating visual STL meshes for web delivery, and avoiding redundant mesh copies reduces the static transfer footprint.

## Attribution and open source

The pre-trained Unitree G1 LSTM-64 locomotion policy and Unitree G1 robot description/meshes originate from [`unitreerobotics/unitree_rl_gym`](https://github.com/unitreerobotics/unitree_rl_gym) under the BSD-3-Clause license.

- Live simulator: [schlieper.ch/pushbot](https://schlieper.ch/pushbot/)
- Source code and ONNX export tooling: [github.com/xSurus/pushbot](https://github.com/xSurus/pushbot)
