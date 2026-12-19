# An AI Agent That Masters a Game: Keeping the Pole Balanced in CartPole

Reinforcement-learning agents learn to play Gymnasium's CartPole-v1. Each step the pole stays up earns +1 point, up to 500 points per game. Every agent is tested on the same 100 games and trained with three seeds, because RL results depend strongly on chance.

Reference: "Build an AI Agent to Master a Game" by Aman Kharwal (amanxai.com), from the assignment's project list. It is a DQN written from scratch in PyTorch. Its settings are applied as described on the page:
- two hidden layers of 128 units
- replay buffer of 10,000, batch size 64, an update every 4 steps
- learning rate 5e-4, gamma 0.99
- epsilon decay 0.995
- training stops when the 100-game average reaches 195
- no separate target network

## Results (mean score over 100 test games, max 500)

| Agent | Test mean | Seed range | Training games | Training time |
|---|---|---|---|---|
| Random | 21.4 | – | – | – |
| Q table (course method, discretised states) | 270.5 | 207.8 – 371.8 | 5,000 | ~18 s |
| stable-baselines3 DQN (course settings, 50k steps) | 153.8 | 140.9 – 175.2 | 2,164 on average | ~24 s |
| Reference: DQN from scratch | 408.3 | 350.8 – 487.3 | 274 on average | ~9 s |

## Key findings

- The reference DQN learns fastest and scores highest. Its 253–309 games to reach the goal match the page's reported 261.
- The Q table scores about 12× the random agent without any neural network. However, discretising continuous observations makes it highly seed-dependent.
- With the course settings, 50,000 steps are too few for stable-baselines3 DQN on CartPole.
- All three methods vary a lot between seeds, so a single training run would be misleading.

## Files

| File | Content |
|---|---|
| `CartPole_Agent.ipynb` | Notebook |
| `cartpole_dqn_sb3.zip` | Best stable-baselines3 DQN model (seed 3) |
| `cartpole_qtable.pkl` | Best Q table (seed 2) with its bins and limits |

## Tools

Python, NumPy, pandas, Matplotlib, Gymnasium, stable-baselines3, PyTorch, joblib
