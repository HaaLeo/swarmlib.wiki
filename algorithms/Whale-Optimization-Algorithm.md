This repository also implements the _whale optimization algorithm_ that was introduced by Yuhui Shi and Russell C. Eberhart in their paper [The Whale Optimization Algorithm](https://www.sciencedirect.com/science/article/abs/pii/S0965997816300163) in 2016 (DOI: 10.1016/j.advengsoft.2016.01.008). 

## Features

Enables the whale optimization algorithm to one of the provided 2D functions.
The algorithm tries to find the global minimum of the selected function.
Any of [landscapes'](https://github.com/nathanrooy/landscapes#readme) 2D or nD functions can be selected.

The plot shows all whales and their velocities.

## CLI

To print all available options execute:

```
swarm whales -h
```

## API

In addition to the cli you can also use the API:

```python
from swarmlib import WOAProblem, FUNCTIONS

problem = WOAProblem(function=FUNCTIONS['michalewicz'], whales=14, iteration_number=10)
best_whale = problem.solve()
problem.replay()
```

## Example

![whale optimization algorithm](https://raw.githubusercontent.com/wiki/HaaLeo/swarmlib/assets/whales.gif)
