# An AI Agent That Masters a Game: Keeping the Pole Balanced in CartPole

Reinforcement-learning agents learn to play Gymnasium's CartPole-v1. Each step the pole stays up earns +1 point, up to 500 points per game. Every agent is tested on the same 100 games.

Reference: "Build an AI Agent to Master a Game" by Aman Kharwal (amanxai.com), from the assignment's project list. It is a DQN written from scratch in PyTorch. Its settings are applied as described on the page:
- two hidden layers of 128 units
- replay buffer of 10,000, batch size 64, an update every 4 steps
- learning rate 5e-4, gamma 0.99
- epsilon decay 0.995
- training stops when the 100-game average reaches 195
- no separate target network

## Results (mean score over 100 test games, max 500)

| Agent | Test mean | Lowest – highest | Training |
|---|---|---|---|
| Random | 21.2 | – (highest 75) | – |
| stable-baselines3 DQN (course code, 50k steps) | 135.2 | 13 – 153 | 50,000 steps |
| Reference: DQN from scratch | 487.3 | 354 – 500 | 253 games |

Figures are from the English notebook. The course DQN uses no seed, so its score changes a lot between runs (another run averaged 273).

## Key findings

- The reference DQN learns fastest and scores highest. Its 253 games to reach the goal match the page's reported 261.
- With the course settings, 50,000 steps are too few for stable-baselines3 DQN on CartPole; its result is unstable.

## Files

| File | Content |
|---|---|
| `CartPole_Agent.ipynb` | Notebook |
| `cartpole_dqn.zip` | stable-baselines3 DQN model (course code) |

## Tools

Python, NumPy, pandas, Matplotlib, Gymnasium, stable-baselines3, PyTorch
