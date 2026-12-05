# FrozenLake Q-Learning

A Reinforcement Learning project implemented in Python using Q-learning to train an agent to solve the FrozenLake environment from Gym.

The agent learns how to navigate a frozen lake, avoid holes, and reach the goal by interacting with the environment and updating its Q-table through trial and error.

## Overview

Reinforcement Learning (RL) is a branch of Machine Learning in which an agent learns to make decisions by interacting with an environment and receiving rewards or penalties.

In this project, the agent starts with no knowledge of the optimal route. During training, it explores different actions and gradually learns which actions lead to higher expected rewards.

The project demonstrates the fundamentals of tabular Q-learning and the exploration-exploitation trade-off.


## Environment

The FrozenLake environment consists of a grid with different types of tiles:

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


## Features

- **Q-Table Initialization:** Create a table of state-action values.
- **Q-Learning:** Update Q-values using rewards and estimated future rewards.
- **Epsilon-Greedy Strategy:** Balance exploration and exploitation.
- **Exploration Decay:** Gradually reduce random actions during training.
- **Reward Tracking:** Record the reward obtained in each episode.
- **Training Performance:** Calculate the average reward over all training episodes.
- **Environment Visualization:** Render the trained agent's behavior using Gym and Pygame.


## Technologies Used

- **Python** – Main programming language.
- **NumPy** – Q-table initialization and numerical operations.
- **Gym** – Reinforcement Learning environment.
- **Pygame** – Rendering the FrozenLake environment.
- **Random** – Random action selection during exploration.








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
