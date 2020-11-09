The Grey Wolf Optimization (GWO) algorithm was proposed by S. Mirjalili et  al. in the paper [Grey Wolf Optimizer](https://www.sciencedirect.com/science/article/pii/S0965997813001853?casa_token=IJMUjrkkBVkAAAAA:TIW5bZqXDqgQwD1aX-5vqsDvmf4AgWFODvWepUiZi79MgSii3MlDMXMwgMVPcQvuGlZYLKm5GA).
The paper proposed a novel algorithm based on the hunting and the hierarchy structure in grey wolves

## Features

Enables the GWO algorithm to one of the provided 2D functions.
The algorithm tries to find the global minimum of the selected function.
Any of [landscapes'](https://github.com/nathanrooy/landscapes#readme) 2D or nD functions can be selected.

The plot indicates the alpha, beta and delta wolves by the following colors:
* Alpha: green
* Beta: yellow
* Delta: brown

## CLI

To print all available options execute:

```
swarm wolves -h
```

## API

In addition to the cli you can also use the API:

```python
from swarmlib import GWOProblem, FUNCTIONS

problem = GWOProblem(wolves=10, function=FUNCTIONS['michalewicz'])
best_wolf = problem.solve()
problem.replay()
```

## Example

![GWO Sample](https://raw.githubusercontent.com/wiki/HaaLeo/swarmlib/assets/gwo.gif)
