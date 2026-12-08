# FlappyBirdAI

A Python project that uses NEAT (NeuroEvolution of Augmenting Topologies) to train agents to navigate a side-scrolling obstacle course. Pygame renders the simulation so you can watch the population learn across generations.

## Run locally

Use Python 3 and a desktop environment that can open a Pygame window.

```bash
git clone https://github.com/PraneetS11/FlappyBirdAI.git
cd FlappyBirdAI/FlappyBirdAI
python -m pip install pygame "neat-python==0.92"
python Flappy.py
```

Run the script from the inner `FlappyBirdAI` directory because it loads sprites from `imgs/` relative to the working directory. The NEAT version is pinned to match the repository's configuration format.

## How training works

- Each bird is controlled by a feed-forward network with three inputs: its vertical position and its vertical distances from the top and bottom edges of the upcoming pipe gap.
- The bird jumps when the network's single output exceeds 0.5. Fitness rewards survival and passing pipes, and penalizes pipe collisions.
- Training starts with 50 genomes and runs for up to 50 generations, with a fitness threshold of 100. The game window shows the score and generation, and NEAT prints training progress to the terminal.

## Files

| Path | Purpose |
| --- | --- |
| [`Flappy.py`](FlappyBirdAI/Flappy.py) | Game loop, collision detection, rendering, and genome evaluation |
| [`config-feedforward.txt`](FlappyBirdAI/config-feedforward.txt) | Network structure, mutation settings, and population parameters |
| [`imgs/`](FlappyBirdAI/imgs) | Sprites loaded by the simulation |
