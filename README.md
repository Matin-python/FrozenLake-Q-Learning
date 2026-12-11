# FrozenLake Q-Learning

A Reinforcement Learning project implemented in Python using Q-learning to train an agent to solve the FrozenLake environment from Gym.

The agent learns how to navigate a frozen lake, avoid holes, and reach the goal by interacting with the environment and updating its Q-table through trial and error.

The implementation also supports configuring different Gym environments with discrete state and action spaces.

## Overview

Reinforcement Learning (RL) is a branch of Machine Learning in which an agent learns to make decisions by interacting with an environment and receiving rewards or penalties.

In this project, the agent starts with no knowledge of the optimal route. During training, it explores different actions and gradually learns which actions lead to higher expected rewards.

The project demonstrates the fundamentals of tabular Q-learning and the exploration-exploitation trade-off.


## Environment

The default environment is FrozenLake, which consists of a grid with different types of tiles:

| Tile | Description |
|---|---|
| `S` | Starting position |
| `F` | Frozen surface; safe to walk on |
| `H` | Hole; falling into it ends the episode |
| `G` | Goal; reaching it gives a reward |

The environment uses a discrete state space and a discrete action space.

The agent can move in four directions:

- Left
- Down
- Right
- Up

The environment is slippery by default, meaning the agent may move in a different direction than intended.

The environment can also be configured to use other Gym environments with discrete observation and action spaces.


## Features

- **Configurable Environment:** Choose the Gym environment used for training.
- **Q-Table Initialization:** Create a table of state-action values.
- **Q-Learning:** Update Q-values using rewards and estimated future rewards.
- **Epsilon-Greedy Strategy:** Balance exploration and exploitation.
- **Exploration Decay:** Gradually reduce random actions during training.
- **Reward Tracking:** Record the reward obtained in each training episode.
- **Training Performance Visualization:** Plot average rewards to monitor the agent's learning progress.
- **Separate Training and Evaluation:** Evaluate the trained agent independently from the training process.
- **Evaluation Metrics:** Calculate the average reward over multiple evaluation episodes.
- **Model Saving and Loading:** Save and reuse the trained Q-table without retraining.
- **Environment Visualization:** Render the trained agent's behavior using Gym and Pygame.


## Technologies Used

- **Python** – Main programming language.
- **NumPy** – Q-table initialization and numerical operations.
- **Gym** – Reinforcement Learning environment.
- **Pygame** – Rendering the FrozenLake environment.
- **Matplotlib** – Visualizing training performance.
- **Random** – Random action selection during exploration.


## Q-Learning Algorithm

The agent learns by updating its Q-table according to the following equation:

\[
Q(s,a) \leftarrow Q(s,a) + \alpha
\left[r + \gamma \max_{a'}Q(s',a') - Q(s,a)\right]
\]

Where:

- \(Q(s,a)\): Current value of taking action \(a\) in state \(s\).
- \(\alpha\): Learning rate.
- \(r\): Reward received after taking the action.
- \(\gamma\): Discount factor.
- \(s'\): New state.
- \(\max_{a'}Q(s',a')\): Maximum estimated future reward.

The agent uses an epsilon-greedy strategy to select actions.

With probability \(\epsilon\), it chooses a random action to explore the environment. Otherwise, it selects the action with the highest Q-value.

As training progresses, epsilon decreases, allowing the agent to rely more on what it has learned.


## Training Parameters

The following parameters are used in the default training configuration:

| Parameter | Value | Description |
|---|---:|---|
| Total episodes | 100,000 | Number of training episodes |
| Learning rate | 0.8 | How quickly Q-values are updated |
| Maximum steps | 99 | Maximum steps per episode |
| Discount factor | 0.95 | Importance of future rewards |
| Initial epsilon | 1.0 | Initial exploration probability |
| Minimum epsilon | 0.01 | Minimum exploration probability |
| Epsilon decay rate | 0.01 | Exploration decay rate |
| Evaluation episodes | 1,000 | Number of episodes used to evaluate the trained agent |


## Installation

Clone the repository:

```bash
git clone https://github.com/Matin-python/FrozenLake-Q-Learning.git
```

Navigate to the project directory:

```bash
cd FrozenLake-Q-Learning
```

Install the required libraries:

```bash
pip install -r requirements.txt
```


## How to Run

Open the Jupyter Notebook:

```bash
jupyter notebook FrozenLake-Q-Learning.ipynb
```

Run the notebook cells in order.

The notebook initializes the selected environment, trains the agent, displays the Q-table, visualizes training performance, evaluates the trained agent, and allows the trained Q-table to be saved and loaded.


## Results

During training, the agent gradually improves its decision-making by updating the Q-values associated with different states and actions.

The training rewards are recorded and visualized using Matplotlib to help monitor the learning process.

After training, the agent is evaluated over 1,000 episodes using a greedy policy, selecting the action with the highest Q-value for the current state.

The average evaluation reward is calculated to measure the agent's performance.

The trained Q-table can also be saved and loaded using NumPy, allowing the agent to be reused without repeating the training process.


## Project Structure

```text
FrozenLake-Q-Learning/
│
├── FrozenLake-Q-Learning.ipynb
├── README.md
├── requirements.txt
│
└── training_rewards.png
```

*Note: The Q-table and training plot are generated by the notebook.*

## Requirements

The project uses the following Python libraries:

```text
gym==0.26.2
numpy==1.26.4
pygame==2.6.1
matplotlib==3.7.5
```

**Note:** This project uses Gym 0.26.2 and NumPy 1.26.4. NumPy is intentionally pinned below version 2.0 because older Gym versions and related dependencies may not be compatible with NumPy 2.x.

Gym 0.26.2 uses the newer environment API. The `reset()` method returns `(state, info)`, and `step()` returns `(new_state, reward, terminated, truncated, info)`.

## Limitations

- The project uses tabular Q-learning, which is suitable for small discrete environments.
- The Q-table becomes impractical for environments with large or continuous state spaces.
- The agent's performance depends on training parameters and the environment configuration.
- Evaluation results may vary depending on the environment and random outcomes.
- The current implementation focuses on discrete observation and action spaces.

## Future Improvements

Potential improvements include:

- Calculating the success rate for environments with a clearly defined success condition.
- Comparing different learning rates and exploration strategies.
- Testing the agent on the 8×8 FrozenLake environment.
- Comparing slippery and non-slippery environments.
- Running experiments with multiple random seeds.
- Comparing performance across different Gym environments.
- Implementing more advanced Reinforcement Learning algorithms.


## Contributing

Contributions are welcome.

You can improve the feature engineering, add new classification algorithms, improve the evaluation process, or add additional visualizations to the project.


## License

This project is licensed under the **MIT License**.

See the `LICENSE` file for more information.


## Author

**Mohammad Reza Bakhshandeh**

Electrical Engineering (Electronics) Graduate

Interested in Python Development, Machine Learning, Computer Vision, Artificial Intelligence, and Data Science.
