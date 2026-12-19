# ROS2VLA

![ROS 2 Humble](https://img.shields.io/badge/ROS%202-Humble-22314E?logo=ros&logoColor=white)
![Ubuntu 22.04](https://img.shields.io/badge/Ubuntu-22.04-E95420?logo=ubuntu&logoColor=white)
![Code release](https://img.shields.io/badge/code-January%202027-lightgrey)

A ROS 2 framework for teleoperating a robot arm, recording demonstrations and deploying Vision-Language-Action
(VLA) models. The framework is designed to be reusable across ROS 2 driven robot arms: all it needs is a **robot profile** describing the robot and, depending on the robot, a small amount of adapter code.

ROS2VLA was developed during the work for the MSc thesis *Fine-Tuning a Vision-Language-Action Model on an
Unseen Embodiment* (University of Genoa, 2026), where it was used to collect a dataset
([v1](https://huggingface.co/datasets/FilippoGorini/vla_kinova_gen3_clutter_pick_place), later edited into
[v2](https://huggingface.co/datasets/FilippoGorini/vla_kinova_gen3_clutter_pick_place_v2)) and to evaluate two
fine-tuned π0.5 policies ([v1](https://huggingface.co/FilippoGorini/pi05_kinova_clutter_rtc),
[v2](https://huggingface.co/FilippoGorini/pi05_kinova_clutter_rtc_v2)) on a Kinova Gen3.

> [!NOTE]
> The code will be published in this repository by **January 31, 2027**.

## Overview

The framework covers three stages:

1. **Teleoperation**: an operator moves the arm with the hand controllers of a Meta Quest 2 or 3 headset. The
   arm follows the controller pose in all six degrees of freedom while an enable button is held.
2. **Recording**: joint states, camera images and gripper commands are written directly into a LeRobot dataset
   at a fixed rate, one episode at a time, driven by a session automation script.
3. **Deployment**: a policy client on the robot computer sends observations to a policy server on a GPU machine and
   executes the returned action chunks, either synchronously or asynchronously, optionally with training-time real-time chunking (RTC).

The framework does not address training: it deploys VLA policies that output action chunks, served by any policy
server that speaks the same WebSocket protocol as the clients.

## Architecture

### Teleoperation and recording

<p align="center">
  <img src="docs/framework_collection.png" alt="Teleoperation and recording" width="85%">
</p>

The controller poses reach the robot computer over TCP and become a target pose, which the pose tracking node
turns into a velocity command at 100 Hz, using the current pose of the control point read from TF. The recorder
samples joint states, images and the last gripper command into a LeRobot dataset, used for fine-tuning offline.
Everything specific to one robot is in the gray block on the right.

### Policy deployment

<p align="center">
  <img src="docs/framework_deployment.png" alt="Policy deployment" width="85%">
</p>

The policy client sends observations over a WebSocket to the policy server and executes the returned action chunks.
The synchronous client sends each chunk to the `FollowJointTrajectory` action of the joint trajectory controller
(JTC). The asynchronous client requests the next chunk while the arm is still moving and publishes a 30 Hz plan,
which reaches the JTC through its topic interface (`joint_trajectory`), either directly or resampled by the
optional trajectory streamer. In the diagrams, the policy server and the
training are the openpi fork used in the Kinova example.

## Packages

| Package | Role |
|---|---|
| `vla_robots` | robot profiles |
| `vla_teleop` | pose tracking node, Quest2ROS2 launch |
| `vla_data_collection` | recorder launch, session automation script |
| `vla_policy_client` | policy clients, speech node |
| `vla_jtc_streamer` | trajectory streamer (optional) |

The teleoperation and recording stages build on existing projects, two of which were forked:

| Project | Role | Origin | Changes |
|---|---|---|---|
| [Quest2ROS app](https://quest2ros.github.io/) | headset app | reused | |
| [ROS-TCP-Endpoint](https://github.com/Unity-Technologies/ROS-TCP-Endpoint) | TCP bridge to ROS 2 | reused | |
| [Quest2ROS2](https://github.com/Taokt/Quest2ROS2) | controller pose to target pose | [fork](https://github.com/FilippoGorini/Quest2ROS2) | robot values from the robot profile, single-arm mode, hold-to-move enable button, trigger-based gripper control, last gripper command published for recording |
| [lerobot_ros](https://github.com/sacovo/lerobot_ros) | dataset recorder | [fork](https://github.com/FilippoGorini/lerobot_ros) | runs on ROS 2 Humble, joints read by name, one topic can feed both state and action, episodes stored one at a time and the dataset finalized by a service |

## Bringing up a robot

The framework assumes the robot side is already running: the robot's own bringup, its `ros2_control` controllers
and the camera drivers are outside the framework. A robot needs to provide:

- a joint state broadcaster and a joint trajectory controller;
- a gripper action controller;
- RGB cameras publishing image topics;
- a Cartesian velocity input for teleoperation, from a vendor controller or from MoveIt Servo.

On top of that, it needs a **robot profile**, a folder in `vla_robots` with two files:

| File | Contents |
|---|---|
| `robot.yaml` | arm and gripper joint names, gripper positions and thresholds, camera keys and topics (real and simulated), base frame and control point, controller interfaces, home pose |
| `recorder.toml` | joints that make up the state and action vectors, cameras and resolutions, recording rate, output folder |

Every launch file takes the name of a profile and configures its nodes from it, so moving to a new robot starts
from a new profile instead of changes to the code. Adapter code is only needed where the robot's interfaces don't
match what the framework sends: on the Gen3, for example, the teleoperation twist is computed in the base frame for a
control point between the fingertips, while the Kortex firmware expects it in its tool frame, so a small node
changes its reference frame before passing it to the robot's twist controller.

## Policy clients

| Client | How it executes | Notes |
|---|---|---|
| Synchronous | sends the whole chunk as one trajectory goal, then waits for it to finish | works with any chunked policy; the arm stops between chunks |
| Asynchronous, with RTC | requests the next chunk while the current one runs, sending the actions that will execute meanwhile as a fixed prefix | the arm never stops; needs a policy trained for RTC |
| Asynchronous, without RTC | same, but no prefix is sent and consecutive chunks are cross-faded | works with any chunked policy; consecutive chunks can disagree and make the arm oscillate |
| Prompted | asynchronous client (with or without RTC) that reads the instruction from a topic | instructions can change at any time, also by voice through the speech node |

The clients implement the openpi WebSocket protocol on their own, without any openpi code, so they work with any
policy server that exchanges the same messages. Images are resized on the client, the gripper output goes through
a hysteresis gate, and every chunk can be logged to a trace file for later analysis.

## Scope

- Single arm with a binary gripper; policies that output absolute joint positions.
- ROS 2 Humble on Ubuntu 22.04.
- Bimanual setups and mobile bases are not supported.

## Example: Kinova Gen3

The framework was developed and tested on a Kinova Gen3 6-DoF with a Robotiq 2F-85 gripper, an external RealSense
D435 and the wrist camera of the arm, both on the real robot and in Isaac Sim 5.1. Its robot profile,
`kinova_gen3_6dof`, ships with the framework.

| Component | Role | Origin |
|---|---|---|
| `kinova_description` | robot description, control point between the fingertips | new |
| `kinova_bringup` | controllers and bringup, twist adapter | new |
| `kinova_sensors` | camera bringup | new |
| [ros2_kortex](https://github.com/Kinovarobotics/ros2_kortex) | Kinova driver | [fork](https://github.com/FilippoGorini/ros2_kortex): continuous positions for the joints that rotate without limits, fixes in the high-level twist mode |
| [openpi](https://github.com/Physical-Intelligence/openpi) | training and policy server | [fork](https://github.com/FilippoGorini/openpi) (branch `train_rtc`): Gen3 input and output mapping, training-time RTC for π0.5 |

The `kinova_*` packages are mostly wrappers that bring up this particular setup. The only adapter in the
framework's sense is the twist adapter, which moves the teleoperation twist from the base frame and the control
point to the tool frame the Kortex firmware expects. The policy is π0.5, fine-tuned and served with the openpi fork.

Datasets and models recorded and trained with this setup:

| | v1 | v2 |
|---|---|---|
| Dataset | [vla_kinova_gen3_clutter_pick_place](https://huggingface.co/datasets/FilippoGorini/vla_kinova_gen3_clutter_pick_place) | [vla_kinova_gen3_clutter_pick_place_v2](https://huggingface.co/datasets/FilippoGorini/vla_kinova_gen3_clutter_pick_place_v2) |
| Fine-tuned π0.5 (RTC) | [pi05_kinova_clutter_rtc](https://huggingface.co/FilippoGorini/pi05_kinova_clutter_rtc) | [pi05_kinova_clutter_rtc_v2](https://huggingface.co/FilippoGorini/pi05_kinova_clutter_rtc_v2) |
