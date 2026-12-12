# Travelling Salesman Problem: Heuristics

Comparison of four heuristics for the travelling salesman problem on two kinds of maps:
5000 random cities and a regular 5000-city grid. Subsets of 20, 50, 100, 1000 and 5000 cities are tested.

## Algorithms

- Centroid greedy: cities visited in order of distance from the center of the map.
- Nearest neighbor: always go to the closest unvisited city.
- 2-opt: local search that removes crossing edges.
- Simulated annealing with parameters tuned on a 100-city random map (`T_start=100`, `T_end=0.01`, `alpha=0.999`).

Every run has a 60-second time limit. Routes are drawn as plots with arrows.

## Results

Best route length per map and size:

| Map | Cities | Best method | Route length |
|---|---|---|---|
| grid | 20 | Simulated annealing | 200.0 (optimal) |
| grid | 100 | 2-opt | 1024.9 |
| grid | 1000 | 2-opt | 10280.9 |
| random | 20 | Simulated annealing / 2-opt | 3629.1 |
| random | 100 | 2-opt | 8339.9 |
| random | 5000 | 2-opt | 62083.0 |

- On small maps (20–50 cities) simulated annealing finds the best routes, on the 20-city grid it reaches the optimum.
- From 100 cities 2-opt gives the best or an equal route. With about 9200 iterations, annealing does not get past the nearest-neighbor route on 1000 and 5000 cities. It would need a much slower cooling schedule.
- Centroid greedy is 3–50 times worse than the others and serves only as a baseline.

## Run

```
pip install -r requirements.txt
jupyter notebook tsp.ipynb
```

City maps are generated on the first run.
