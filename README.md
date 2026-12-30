# Traffic light control with Q-learning

Can a traffic light learn when to switch?
This group project trains a Q-learning agent on a simulated intersection with two directions. This is a corrected version: the first one learned to stop switching.

## Results

Average number of cars queueing with light traffic (1 car arriving per turn, 1.5 able to leave):

| Traffic light | Average queue |
|---|---|
| Q-learning, original reward | 9.74 (4.20 to 11.72) |
| **Q-learning, corrected reward** | **3.14** (3.01 to 3.24) |
| Longest queue first | 3.30 |
| Best fixed time (switch every turn) | 3.62 |
| *Shortest possible queue* | *2.84* |

In brackets: lowest and highest of five training runs.

- The corrected agent has shorter queues than the best fixed-time light.
- **The gain over a simple rule is small**: giving green to the longer queue does almost as well.
- With Poisson arrivals the order is the same: 3.50 for the corrected agent, 3.65 for the longest queue, 4.38 for fixed time.

![Average queue for each traffic light](images/average_queue.png)

## What went wrong at first

- **Too much traffic.** 2 cars arrived per turn and only 1.5 could leave. Full queues turn cars away without counting them, so blocking one direction gave almost the shortest measured queue (13.2 cars, against a minimum of 13.1). With this traffic, changing the reward alone does not help.
- **The wrong reward.** It looked mainly at the queue with the green light, so a full queue at red cost nothing.

The corrected version uses lighter traffic, and a reward equal to minus all the cars queueing, minus 1 for each switch.

![When each agent switches the light](images/learned_policy.png)

## Changing the parameters

| Variation | Average queue |
|---|---|
| Base model (alpha 0.1, gamma 0.9) | 3.14 |
| Cars leaving follow a Poisson distribution | 3.22 |
| Higher learning rate (alpha 0.8) | 3.97 |
| Lower discount factor (gamma 0.2) | 11.72 |

With gamma 0.2 the light never switches. With alpha 0.8 it does worse than the fixed-time light.

## Limitations

- The deep Q-learning code in the slides is a possible next step: it has no results and is not in this repository.
- A small simulation, not real traffic data: one intersection, at most 11 cars per queue.
- Switching takes no time (no yellow light), which favours frequent switching.
- The corrected agent was tested only with light traffic and with the original heavy traffic, where it also stops switching.

## Files

- `traffic_light_q_learning.ipynb`: simulation, training, comparison, parameter variations and charts
- `presentation.pdf`: slides, updated with the corrected results
- `requirements.txt`: Python packages

## Authors

Isabella Cappiello, Ines Lemmiz. Reinforcement Learning course (Prof. Bertrand Koebel), Université de Strasbourg, 2024–2025.

*The simulation and the first agent are from the group project. The corrected reward, the lighter traffic and the comparisons were added later.*
