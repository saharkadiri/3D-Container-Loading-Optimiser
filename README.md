# 3D Container Loading Optimiser

How many parcels can you fit in a truck without crushing the fragile ones? This project compares three optimisation algorithms on the **3D bin packing problem**, an NP-hard problem, using 109 boxes and a 160 × 105 × 80 cm container.

**The genetic algorithm packed 108 of 109 boxes, versus 88 for the greedy baseline.**

![Genetic algorithm packing](results/ga_packing.png)

**[Open the interactive 3D view](https://saharkadiri.github.io/3D-Container-Loading-Optimiser/results/ga_packing.html)**

## Results

| Algorithm | Boxes packed | Volume used | Stability | Score | Runtime |
|---|---|---|---|---|---|
| Greedy | 88 / 109 | 73.96% | 0.613 | 67.59 | 0.9 s |
| Simulated annealing | 103 / 109 | 79.27% | 0.571 | 69.89 | 143.5 s |
| **Genetic algorithm** | **108 / 109** | **82.24%** | 0.580 | **72.48** | 183.6 s |

All the boxes together fill 82.58% of the container, so that is the highest volume any algorithm could reach here.

![Algorithm comparison](results/algorithm_comparison.png)

## Rules every packing must follow

- Boxes stay inside the container and never overlap.
- At least 70% of each box's base is supported.
- Nothing is placed on top of a fragile box, and fragile boxes stay upright.

The score combines volume used (60%) and stability (40%), with a penalty for boxes left out. All three algorithms use the same rules and the same score. A separate check at the end of the notebook found no violations in any of the three packings.

## Algorithms

- **Greedy:** places large boxes first, in the spot with the most contact, and can rearrange a few boxes to make room.
- **Simulated annealing:** changes the loading order step by step and sometimes accepts a worse one to avoid getting stuck.
- **Genetic algorithm:** evolves a population of loading orders with selection, crossover and mutation, evaluated in parallel.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook 3D_Bin_Packing_AI_Project.ipynb
```

The full run takes about 6 minutes. On Windows, use Google Colab or WSL, because the genetic algorithm uses multiprocessing, which can hang in Windows notebooks. In Colab, upload `dataset.csv` next to the notebook.

Interactive 3D views: [genetic algorithm](https://saharkadiri.github.io/3D-Container-Loading-Optimiser/results/ga_packing.html), [simulated annealing](https://saharkadiri.github.io/3D-Container-Loading-Optimiser/results/sa_packing.html) and [greedy](https://saharkadiri.github.io/3D-Container-Loading-Optimiser/results/greedy_packing.html).

## Repository

```text
3D_Bin_Packing_AI_Project.ipynb   full notebook with results
Data/dataset.csv                  109 boxes: size, weight, fragile flag
results/                          charts and 3D views
```

## Limitations

- These are the results of one run on one dataset. The genetic algorithm stops on a time limit, so its result can change slightly between runs and computers.
- The algorithms do not use the same computing time.
- The dataset is small (109 boxes from seven delivery companies), and there is no truck weight limit.

## Context

Team project for the Introduction to Artificial Intelligence course at ENSIA, 2025-2026.
