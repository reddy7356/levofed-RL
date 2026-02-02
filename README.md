# Levofed-RL: Automated Norepinephrine Titration using PPO

This project implements a Deep Reinforcement Learning (RL) agent using Proximal Policy Optimization (PPO) to automate the titration of Norepinephrine (Levophed) for maintaining hemodynamic stability in a simulated ICU environment.

## Project Overview

The system simulates a hypotensive patient in an Intensive Care Unit (ICU) and trains an RL agent to adjust the infusion rate of Norepinephrine to maintain the Mean Arterial Pressure (MAP) within a safe target range (65-75 mmHg).

### Key Components

- **Simulation Environment (`NorepinephrineEnv`)**: A custom Gymnasium environment that mimics physiological responses to Norepinephrine, including drug sensitivity, saturation, decay rates, and random noise to simulate patient variability.
- **RL Agent**: A PPO agent from `stable-baselines3` that learns the optimal dosing strategy by interacting with the environment.
- **Reward System**: A reward function designed to prioritize patient safety, penalizing hypotension and hypertension while rewarding maintenance of the target MAP.

## Files

- `PPO`: The main Python script containing the environment definition, agent training, testing, and visualization code.

## Installation

Ensure you have Python installed. Install the required dependencies using pip:

```bash
pip install gymnasium numpy matplotlib stable-baselines3 shimmy
```

*Note: `shimmy` is required for Gymnasium compatibility with Stable Baselines 3.*

## Usage

Run the main script to train the agent and visualize the results:

```bash
python PPO
```

### What to Expect

1.  **Training**: The script will train the PPO agent for 60,000 timesteps. You will see training logs in the console.
2.  **Testing**: After training, the agent will control the infusion pump in a new simulation episode.
3.  **Visualization**: A plot will be generated showing the patient's MAP and the agent's dosing actions over time.

## Methodology

The problem is modeled as a Markov Decision Process (MDP):

-   **State Space**: `[Current MAP, Current Dose]`
-   **Action Space**: `Decrease Dose`, `Do Nothing`, `Increase Dose`
-   **Reward Function**:
    -   Positive reward for MAP within 65-75 mmHg.
    -   Negative penalty for MAP outside safe limits, scaled by severity.

## Disclaimer

This is a **simulation** for research and educational purposes only. It is **not** a clinical tool and should not be used for actual patient care.
