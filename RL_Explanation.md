# Reinforcement Learning & Algorithm Selection Rationale

## 1. How Reinforcement Learning (RL) Works

Reinforcement Learning is a type of machine learning where an AI agent learns to make decisions by getting feedback from its environment. It's similar to training a pet: you give rewards for good behavior and penalties (or lack of rewards) for bad behavior.

The core loop involves:
1.  **State ($S$):** The agent observes the current situation (e.g., Patient's Blood Pressure is 50 mmHg).
2.  **Action ($A$):** The agent makes a decision (e.g., Increase Norepinephrine dose).
3.  **Environment:** The "world" reacts to the action (e.g., The drug enters the patient, blood pressure rises).
4.  **Reward ($R$):** The agent receives feedback (e.g., "Good job" if BP is safer, "Bad job" if it went too high).
5.  **Experience:** The agent remembers $(S, A, R, S_{new})$ and updates its strategy (Policy) to maximize total future rewards.

Over thousands of trials, the agent figures out a "Policy" ($\pi$)—a mapping of exactly what action to take in every possible state to get the best long-term outcome.

---

## 2. Why PPO (Proximal Policy Optimization)?

We chose PPO for this project. Here is why we picked it over other common algorithms:

### vs. Dynamic Programming (e.g., Value Iteration)
*   **The Limitation:** Dynamic Programming requires you to know *exactly* how the world works beforehand—specifically, the perfect mathematical probability of moving from State A to State B for every action.
*   **Our Case:** In medicine (and our simulation), physiological responses are complex and noisy. We cannot perfectly calculate the transition probabilities matrix. RL allows us to learn from *experience* (sampling) rather than needing a perfect pre-defined equation.

### vs. SARSA & Q-Learning (Tabular Methods)
*   **The Limitation:** These older methods usually require a "table" to store values for every single possible state.
*   **Our Case:** Even though our simulation is simple, real medical data is continuous (Blood Pressure can be 70.0, 70.1, 70.05...). A table cannot handle infinite possible numbers. PPO uses Neural Networks to *approximate* these values, allowing it to handle complex, continuous data easily.

### vs. DQN (Deep Q-Network)
*   **The Limitation:** DQN tends to be unstable during training. It can "forget" good behaviors or oscillate wildly because a small change in its neural network can drastically change its policy (Value-based method).
*   **Our Case:** PPO is a "Policy Gradient" method designed specifically to be stable. It explicitly limits how much the agent changes its mind in a single step (the "Proximal" part). This makes training smoother and reliable, which is crucial for proving feasibility in medical applications. PPO is currently the industry standard for a balance of performance and ease of use.

### PPO/RL Process Visualization

```mermaid
graph TD
    subgraph Phase1 ["Phase 1: Data Collection (Rollout)"]
        direction TB
        A["<b>Initial/Current Policy</b><br/>(Actor-Critic Network)"] -->|Interacts| B("<b>NorepinephrineEnv</b><br/>Environment")
        B -->|"Step(Action)"| C{"Observation & Reward"}
        C -->|"State: MAP, Dose<br/>Reward: +/- based on Target"| D["<b>Rollout Buffer</b><br/>Stores: States, Actions, Rewards, Values"]
        D -->|"Repeat for n_steps"| B
    end

    subgraph Phase2 ["Phase 2: Calculate Advantage"]
        direction TB
        D --> E["<b>GAE Calculation</b><br/>Generalized Advantage Estimation"]
        E -->|Compute| F["Advantages & Returns<br/>(How much better was the action than expected?)"]
    end

    subgraph Phase3 ["Phase 3: Policy Optimization (Improvement)"]
        direction TB
        F --> G["<b>PPO Epochs</b><br/>Loop K times"]
        G --> H["<b>Mini-batch Sampling</b>"]
        H --> I["<b>Compute Losses</b>"]
        
        subgraph LossDetails ["Loss Details"]
            I1["<b>Surrogate Loss</b><br/>(Maximize Prob of Good Actions)<br/><i>Clipped to prevent drastic changes</i>"]
            I2["<b>Value Loss</b><br/>(Minimize Error in Critic's Value Pred)"]
            I3["<b>Entropy Loss</b><br/>(Encourage Exploration)"]
            I --> I1
            I --> I2
            I --> I3
        end

        I1 & I2 & I3 --> J["<b>Gradient Descent Update</b><br/>Optimize Weights"]
        J -->|"Update Weights"| A
    end

    style A fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style B fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style J fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style I1 fill:#fff3e0,stroke:#e65100
    style I2 fill:#fff3e0,stroke:#e65100
    style I3 fill:#fff3e0,stroke:#e65100
```

---

## 3. A Note for Physicians (Non-ML Experts)

Think of this AI Agent as an **intern resident** who never sleeps and can practice on thousands of simulated patients in minutes.

*   **Training:** Instead of reading a textbook, we put the "intern" in a simulation. It starts knowing nothing. It tries random doses.
    *   If the patient crashes (hypotension), we give it a "penalty" (negative score).
    *   If the patient stabilizes (MAP 65-75), we give it a "reward" (positive score).
*   **Learning:** After treating 60,000 simulated patients, the intern learns patterns. It learns that "If BP is 50, I must increase dose fast" and "If BP is 72, I should hold steady."
*   **The Goal:** We aren't hard-coding rules (like "If BP < 65 then increase"). We are defining the *goal* (Safety). The AI figures out the best *rules* to achieve that goal, often discovering subtle strategies that rigid protocols might miss.
