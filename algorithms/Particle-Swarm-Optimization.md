This repository also implements modified _particle swarm optimization_ that was introduced by Yuhui Shi and Russell C. Eberhart in their paper [A modified particle swarm optimizer](https://ieeexplore.ieee.org/document/699146) in 1998 (DOI: 10.1109/ICEC.1998.699146). Their approach introduces a so called _inertia weight_ w. To get the [original particle swarm optimization](https://ieeexplore.ieee.org/document/488968) algorithm, just set the parameter `--weight=1`.

## Features

Enables particle swarm optimization to one of the provided 2D functions.
The algorithm tries to find the global minimum of the selected function.
Any of [landscapes'](https://github.com/nathanrooy/landscapes#readme) 2D or nD functions can be selected.

The plot shows all particles and their velocities.

## CLI

To print all available options execute:

```
swarm particles -h
```

## API

In addition to the cli you can also use the API:

```python
from swarmlib import PSOProblem, FUNCTIONS

problem = PSOProblem(function=FUNCTIONS['michalewicz'], particles=14)
best_particle = problem.solve()
problem.replay()
```

## Example

![particle swarm optimization](https://raw.githubusercontent.com/wiki/HaaLeo/swarmlib/assets/particles.gif)
