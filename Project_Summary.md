# Project Summary: Levofed-RL

## Objective
The primary objective of this project is to develop and validate an automated control system using Deep Reinforcement Learning (RL) to manage the titration of Norepinephrine (Levophed) in hypotensive patients. The goal is to maintain the Mean Arterial Pressure (MAP) within a specific therapeutic range (65-75 mmHg) more consistently and safely than traditional manual titration.

## Approach
We utilize the **Proximal Policy Optimization (PPO)** algorithm, a state-of-the-art policy gradient method known for its stability and efficiency.

The system is built upon a custom simulation environment (`NorepinephrineEnv`) that models patient physiology. This environment accounts for:
- **Pharmacodynamics**: Variable drug sensitivity and saturation effects.
- **Physiology**: Natural blood pressure fluctuations and autoregressive decay.
- **Constraints**: Realistic infusion pump limits and safety bounds.

## Key Features
1.  **Adaptive Control**: The RL agent learns to dynamically adjust infusion rates based on real-time feedback (current MAP and current dose).
2.  **Safety-First Reward Structure**: The training process employs a shaped reward function that heavily penalizes dangerous states (hypotension/hypertension), encouraging the agent to prioritize patient safety above all else.
3.  **Continuous Monitoring**: The system operates in a closed-loop fashion, capable of making dose adjustments every time step.

## Potential Impact
-   **Clinical Support**: Assisting ICU staff by automating a high-frequency, high-stakes task.
-   **Stability**: Potentially reducing the time a patient spends in hypotensive states, thereby reducing the risk of organ failure.
-   **Efficiency**: Reducing the cognitive load on bedside nurses, allowing them to focus on other critical aspects of patient care.
