---
layout: project
title: "Teaching a Unitree Go2 to Box Step"
description: "A reinforcement learning approach to beat-synchronized quadruped locomotion, validated in simulation and on physical hardware."
---

*MAE 4110 — Final Project*

For this project, my team trained a Unitree Go2
quadruped robot to perform a six-beat waltz box step
in synchronization with music.

Our approach combined a beat-driven gait reference,
inverse kinematics, and a reinforcement learning
policy trained using Proximal Policy Optimization (PPO)
to achieve coordinated and stable movement.

Through iterative training, reward tuning, domain
randomization, and hardware testing, we investigated
the challenges of transferring learned locomotion
policies from simulation to a physical robot.

In our final hardware tests, the robot danced for
a cumulative 325 seconds across five runs at 70 and
90 BPM, with only one fall.

[View the full project report (PDF)]({{ "/assets/Final_4110_report_boxstep.pdf" | relative_url }})