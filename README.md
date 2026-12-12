
# 🤖 Maze Problem Using Reinforcement Learning (Q-Learning)

##  Project Overview
## 🖼️ Project Preview

![Maze Q-Learning GUI](Q_Learning_Maze.png)

This project implements a Maze Problem using Reinforcement Learning, specifically the Q-Learning algorithm.

The goal is to train an agent (robot) to navigate through a maze from a starting position (S) to a goal position (G), while avoiding walls and learning the optimal path through trial and error.

The project also includes an interactive GUI to visualize the maze, train the agent, and display its learned path.

##  Project Objectives

- Understand Reinforcement Learning.
- Implement the Q-Learning algorithm.
- Create and initialize a Q-Table.
- Apply exploration and exploitation.
- Find the optimal path from Start to Goal.
- Visualize the robot's movement using a GUI.

##  Q-Learning Parameters

| Parameter | Value | Description |
|---|---|---|
| Learning Rate (Alpha) | 0.1 | Controls learning speed |
| Gamma | 0.9 | Discount factor |
| Epsilon | 1.0 | Initial exploration rate |
| Epsilon Decay | 0.995 | Reduces exploration over time |
| Minimum Epsilon | 0.01 | Minimum exploration rate |
| Episodes | 3000 | Number of training episodes |

##  Actions

The agent can perform four actions:

- UP
- DOWN
- LEFT
- RIGHT

## 🏆 Reward Function

| Situation | Reward |
|---|---:|
| Reaching the Goal | +100 |
| Normal Movement | -1 |
| Hitting a Wall or Boundary | -10 |

## 🛠️ Technologies Used

- Python
- NumPy
- Matplotlib
- IPython Widgets
- Google Colab

## 🚀 How to Run

1. Download the `Maze_Q_Learning.ipynb` notebook.
2. Open [Google Colab](https://colab.research.google.com/).
3. Upload the notebook.
4. Run all cells in order.
5. Click the TRAIN button to train the agent.
6. Click the RUN button to visualize the learned path.
7. Click RESET to restart the environment.

## 📂 Project Structure

```text
Maze-Q-Learning/
│
├── README.md
├── Maze_Q_Learning.ipynb
├── requirements.txt
└── screenshots/
```

## 📊 Expected Results

The agent learns to navigate through the maze using Q-Learning and attempts to find an optimal path from the starting position to the goal while avoiding obstacles.

## 👩‍💻 Project Type

Reinforcement Learning 
