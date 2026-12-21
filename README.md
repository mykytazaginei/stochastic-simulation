# Stochastic Simulation

Python notebooks on stochastic simulation: generating random variables, optimizing with randomness, modelling a queue, and computing integrals with Monte Carlo methods.

Each notebook gives the derivations step by step, then checks them numerically with simulations and plots.

## Notebooks

| # | Notebook | Topics |
|---|----------|--------|
| 1 | [Random variable generation](01_random_variable_generation.ipynb) | Inverse transform method, Box-Muller method, uniform, exponential and normal distributions |
| 2 | [Acceptance-rejection method](02_acceptance_rejection.ipynb) | Simulating distributions that cannot be inverted, choice of the envelope, acceptance rate |
| 3 | [Simulated annealing](03_simulated_annealing.ipynb) | Stochastic optimization, comparison with gradient descent, escaping local minima |
| 4 | [M/M/1 queue](04_mm1_queue.ipynb) | Exponential distribution, memoryless property, Poisson process, Erlang distribution, queue simulation and stability |
| 5 | [Monte Carlo integration](05_monte_carlo_integration.ipynb) | Estimating π, Hit or Miss and Sample Mean methods, confidence intervals, importance sampling, stratified sampling |

## Requirements

- Python 3
- numpy
- matplotlib
- scipy

```bash
pip install -r requirements.txt
```

## Usage

Open any notebook in Jupyter and run the cells from top to bottom. Random seeds are fixed, so the results are reproducible.

```bash
jupyter notebook
```

## Context

These notebooks are based on the practical sessions of the course *Statistical Learning and Data Analysis* (M1, Université Paris 8), rewritten in English with full derivations and numerical checks.
