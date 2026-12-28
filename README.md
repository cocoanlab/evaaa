[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Unity 2022.3.16f1](https://img.shields.io/badge/Unity-2022.3.16f1-blue.svg)](https://unity.com/releases/editor/whats-new/2022.3.16)

# EVAAA: Essential Variables in Autonomous and Adaptive Agents

<!-- ![fig1](image/fig1.png)
 -->
 <p align="left">
  <img src="image/fig1.png" alt="Figure 1" width="1000"/>
</p>

EVAAA (Essential Variables in Autonomous and Adaptive Agents) is a biologically inspired 3D simulation platform for reinforcement learning (RL) research. Unlike traditional RL environments that rely on externally defined, task-specific rewards, EVAAA grounds agent motivation in the regulation of internal physiological variables—such as food, water, thermal balance, and damage—mirroring the homeostatic drives found in biological organisms.

A unique strength of EVAAA is its dual-environment architecture:
- **Progressive Survival Curriculum:** Agents are trained in a sequence of naturalistic environments of increasing complexity, where they must autonomously maintain essential variables under dynamic, multimodal conditions. This curriculum scaffolds the emergence of adaptive survival behaviors, from basic resource foraging to environments with obstacles, predators, and temporal changes.
- **Unseen Experimental Testbeds:** Beyond the training curriculum, EVAAA provides a suite of controlled, previously unseen test environments. These testbeds are designed to isolate and rigorously evaluate specific decision-making challenges—such as resource prioritization, collision avoidance, thermal risk, multi-goal planning, and adaptive behavior under novel conditions—enabling systematic assessment of generalization and internal-state-driven control.

Key features include:
- **Multimodal Perception:** Agents experience the world through vision, olfaction, thermoception, collision detection, and interoception.
- **Unified, Intrinsic Reward System:** Rewards are derived from internal state dynamics, enabling autonomous goal generation and reducing the need for manual reward engineering.
- **Modular & Extensible Design:** All core systems (Agent, Environment, Event, SceneControllers, UI, Utility) are highly modular and configurable via JSON, supporting rapid experiment iteration and reproducibility.

## 🤖 Emergent Behavior of the Agent

<!-- |type| Unsuccessful Agent in Two-Resource Scenario | Successful Agent in Two-Resource Scenario |
|:-------------------:|:-------------------------------------------:|:-----------------------------------------:|
| training |![level-1-1](image/level-1-1.jpeg)|![level-2-1](image/level-2-1.jpeg)|
| testing | ![Failed agent](image/level-1-1_exp-two-resource-food.gif)<br><sub>This agent operated only in level-1-1,<br>where resources are readily accessible and visible.</sub> | ![Succeed agent](image/level-2-1_exp-two-resource-food.gif)<br><sub>This agent navigated level-2-1,<br>where resources must be actively searched for and are less apparent.</sub> |


|type| Normal Foraging Behavior | Abnormal Self-Terminating Behavior |
|:-------------------:|:-------------------------------------------:|:-----------------------------------------:|
| training |![level-3-1](image/level-3-1.jpeg)|![level-3-2](image/level-3-2.jpeg)|
| testing | ![Failed agent](image/level-3-1_exp-Ymaze.gif)<br><sub>This agent was trained on level-3-1, where food resources are located in consistent and predictable positions.</sub> | ![Succeed agent](image/level-3-2_exp-Ymaze.gif)<br><sub>In level-3-2, dynamic resource locations increased uncertainty, prompting the agent to self-terminate early when food was not found to avoid negative rewards.</sub> | -->

<!-- | type | Unsuccessful Agent in Two-Resource Scenario | Successful Agent in Two-Resource Scenario |
|:----:|:-------------------------------------------:|:-----------------------------------------:|
| training | <img src="image/level-1-1.jpeg" width="250"/> | <img src="image/level-2-1.jpeg" width="250"/> |
| testing | <img src="image/level-1-1_exp-two-resource-food.gif" width="250"/><br><sub>This agent operated only in level-1-1,<br>where resources are readily accessible and visible.</sub> | <img src="image/level-2-1_exp-two-resource-food.gif" width="250"/><br><sub>This agent navigated level-2-1,<br>where resources must be actively searched for and are less apparent.</sub> |

---

| type | Normal Foraging Behavior | Abnormal Self-Terminating Behavior |
|:----:|:--------------------------:|:----------------------------------:|
| training | <img src="image/level-3-1.jpeg" width="250"/> | <img src="image/level-3-2.jpeg" width="250"/> |
| testing | <img src="image/level-3-1_exp-Ymaze.gif" width="250"/><br><sub>This agent was trained on level-3-1, where food resources are located in consistent and predictable positions.</sub> | <img src="image/level-3-2_exp-Ymaze.gif" width="250"/><br><sub>In level-3-2, dynamic resource locations increased uncertainty, prompting the agent to self-terminate early when food was not found to avoid negative rewards.</sub> | -->

<table>
  <thead>
    <tr>
      <th style="width:120px; text-align:center;">Type</th>
      <th style="width:340px; text-align:center;">Unsuccessful Agent in Two-Resource Scenario</th>
      <th style="width:340px; text-align:center;">Successful Agent in Two-Resource Scenario</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align:center; vertical-align:middle;">Training</td>
      <td style="text-align:center;">
        <img src="image/level-1-1.jpeg" width="260"/><br>
      </td>
      <td style="text-align:center;">
        <img src="image/level-2-1.jpeg" width="260"/><br>
      </td>
    </tr>
    <tr>
      <td style="text-align:center; vertical-align:middle;">Testing</td>
      <td style="text-align:center;">
        <img src="image/level-1-1_exp-two-resource-food.gif" width="260"/><br>
        <div style="font-size:12px; max-width:260px; margin:auto; line-height:1.4;">
          This agent operated only in level-1-1,<br>
          where resources are readily accessible and visible.
        </div>
      </td>
      <td style="text-align:center;">
        <img src="image/level-2-1_exp-two-resource-food.gif" width="260"/><br>
        <div style="font-size:12px; max-width:260px; margin:auto; line-height:1.4;">
          This agent navigated level-2-1,<br>
          where resources must be actively searched for and are less apparent.
        </div>
      </td>
    </tr>
  </tbody>
</table>

<br>

<table>
  <thead>
    <tr>
      <th style="width:120px; text-align:center;">Type</th>
      <th style="width:340px; text-align:center;">Normal Foraging Behavior</th>
      <th style="width:340px; text-align:center;">Abnormal Self-Terminating Behavior</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align:center; vertical-align:middle;">Training</td>
      <td style="text-align:center;">
        <img src="image/level-3-1.jpeg" width="260"/><br>
      </td>
      <td style="text-align:center;">
        <img src="image/level-3-2.jpeg" width="260"/><br>
      </td>
    </tr>
    <tr>
      <td style="text-align:center; vertical-align:middle;">Testing</td>
      <td style="text-align:center;">
        <img src="image/level-3-1_exp-Ymaze.gif" width="260"/><br>
        <div style="font-size:12px; max-width:260px; margin:auto; line-height:1.4;">
          This agent was trained on level-3-1,<br>
          where food resources are located in consistent and predictable positions.
        </div>
      </td>
      <td style="text-align:center;">
        <img src="image/level-3-2_exp-Ymaze.gif" width="260"/><br>
        <div style="font-size:12px; max-width:260px; margin:auto; line-height:1.4;">
          In level-3-2, dynamic resource locations increased uncertainty,<br>
          prompting the agent to self-terminate early when food was not found<br>
          to avoid negative rewards.
        </div>
      </td>
    </tr>
  </tbody>
</table>






## 📝 Overview
EVAAA (Essential Variables in Autonomous and Adaptive Agents) is a research platform for studying autonomy, adaptivity, and internal-state-driven control in reinforcement learning (RL) agents. The project consists of two main components:

- **Unity Simulation Environment** ([evaaa_unity](./evaaa_unity/README.md)): A 3D, multimodal, curriculum-based environment where agents must regulate internal physiological variables (food, water, thermal, damage) to survive and adapt. Built with Unity ML-Agents, supporting rich sensory input and flexible configuration.
- **Python Training Suite** ([evaaa_train](./evaaa_train/README.md)): A modular training and evaluation framework (based on SheepRL) for developing RL agents in the EVAAA environment. Includes implementations of DQN, PPO, and DreamerV3, with tools for logging, evaluation, and curriculum learning.

---

## 📦 Repository Structure

```
.
├── evaaa_unity/   # Unity simulation environment (C#, Unity ML-Agents)
│   └── README.md  # Detailed Unity environment usage & setup
├── evaaa_train/   # Python training & evaluation suite
│   └── README.md  # Detailed training usage & setup
└── README.md      # (You are here)
```

- **`evaaa_unity/`**: Contains the Unity project for the EVAAA simulation environment. See [`evaaa_unity/README.md`](./evaaa_unity/README.md) for setup, configuration, and usage instructions.
- **`evaaa_train/`**: Contains the Python code for training and evaluating RL agents in EVAAA. See [`evaaa_train/README.md`](./evaaa_train/README.md) for installation, training commands, and evaluation details.

---

## 🚀 Quickstart Navigation

| Component         | Description                                      | Quick Link                                  |
|-------------------|--------------------------------------------------|---------------------------------------------|
| Unity Environment | 3D simulation, agent embodiment, configuration   | [evaaa_unity](./evaaa_unity/README.md) |
| Python Training   | RL algorithms, logging, evaluation, curriculum   | [evaaa_train](./evaaa_train/README.md) |

- **New to EVAAA?**
  1. Start with the [Unity environment setup](./evaaa_unity/README.md) to explore or customize the simulation.
  2. Then follow the [Python training guide](./evaaa_train/README.md) to train and evaluate RL agents.

---


## 📬 Contact
sungwoo320@gmail.com

## 🙏 Acknowledgements
This work was supported by IBS-R015-D2 (Institute for Basic Science, South Korea; to C.-W.W. and S.-J.H.) and RS-2023-00217361 (Ministry of Science and ICT, Basic Research Laboratory, South Korea; to S.-J.H.).

## 📚 Citing EVAAA
If you use EVAAA in your research, please cite our [NeurIPS 2025 paper](https://doi.org/10.52202/085713-2094):

```bibtex
@inproceedings{lee2025evaaa,
  title     = {{EVAAA}: A Virtual Environment Platform for Essential Variables in Autonomous and Adaptive Agents},
  author    = {Lee, Sungwoo and Lee, Jungmin and Kim, Sohee and Yoon, Hyebhin and Park, Shinwon and Park, Junhyeok and Bae, Jaehyuk and Hong, Seok-Jun and Woo, Choong-Wan},
  booktitle = {Advances in Neural Information Processing Systems 38},
  pages     = {69559--69600},
  year      = {2025},
  doi       = {10.52202/085713-2094}
}
```

## 📄 License
This project is licensed under the [License: CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

