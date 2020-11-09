This repository also implements the _cuckoo search_ that was introduced by Xin-She Yang and Suash Deb in their paper [Cuckoo Search via Lévy flights](https://ieeexplore.ieee.org/document/5393690) in 2009 (DOI: 10.1109/NABIC.2009.5393690).  

## Features

Enables to apply cuckoo search to one of the provided 2D functions.
The algorithm tries to find the global minimum of the selected function.
Any of [landscapes'](https://github.com/nathanrooy/landscapes#readme) 2D or nD functions can be selected.

The plot shows all nests of the current cuckoo generation as _red_ markers. The best nests of all (previous) generations are indicated by _yellow_ markers. The abandonment of a nest is indicated by a _dark grey_ transition.

## CLI

To print all available options execute:

```
swarm cuckoos -h
```

## API

In addition to the cli you can also use the API:

```python
from swarmlib import CuckooProblem, FUNCTIONS

problem = CuckooProblem(function=FUNCTIONS['michalewicz'], nests=14)
best_nest = problem.solve()
problem.replay()
```

# Example

![cukoo search](https://raw.githubusercontent.com/wiki/HaaLeo/swarmlib/assets/cuckoos.gif)
