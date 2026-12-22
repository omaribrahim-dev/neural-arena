# Neural Arena

A Tron-style browser game with an AI opponent that learns to play through reinforcement learning. The game, the learning agent and the training dashboard are plain JavaScript with no external libraries.

**[Play it in your browser](https://omaribrahim-dev.github.io/neural-arena/)**

![Neural Arena game and training dashboard](screenshot.png)

## Results

Win rate against an opponent that picks random legal moves:

| Agent | Win rate |
|---|---|
| Random baseline | about 49% |
| After 5,000 training games | 67–85% |
| After 20,000 training games | 81–85% |

Measured over 5 separate training runs, with 4,000 evaluation games each.

## How it works

- **Algorithm:** tabular Q-learning. Despite the name, there is no neural network.
- **State:** the distance to obstacles in three directions, plus the opponent's relative position. This keeps the table to about 500 states.
- **Actions:** turn left, go straight or turn right.
- **Rewards:** +1 for a win, -1 for a loss and 0 for a draw.
- **Exploration:** epsilon-greedy, starting at 70% random moves and decaying to 8%.
- **Evaluation:** separate games that are not used for training.

## Run it

Use the link above, or download the repository and open `index.html` in a modern browser. There is nothing to install.

Steer with the arrow keys or WASD. Click **Train 5,000 games** (four times for 20,000), then choose **Trained AI** and start a match.

## Limitations and next steps

- The agent trains only against random moves. Training it against itself should make it stronger.
- It sees only nearby obstacles, so it cannot plan around the whole board.
