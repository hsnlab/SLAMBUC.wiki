## Input tree format

Input trees (DAG) are required to be given as directed out-tree that can be imported with the [NetworkX](https://networkx.org/documentation/stable/index.html) package.

For the supported serialization formats, refer to the regarding documentation: [Reading and writing graphs](https://networkx.org/documentation/stable/reference/readwrite/index.html).

For our test files under the [tests](https://github.com/hsnlab/SLAMBUC/tree/main/tests/data), we use the human-readable Graph Modelling Language (GML) format that has the advantage of modifying attributes on-the-fly.

In input trees single-threaded serverless functions and their relationships are characterized with the following attributes.

Functions (Nodes):
  * `time` - Funtion execution time [ms] (used constant: RUNTIME)
  * `mem` - Memory demands [MB] (used constant: MEMORY)

Invocations (Edges):
  * `rate` - sum call rate [1/s] (used constant: RATE)
  * `data` - intermediary data size [MB] (used constant: MEMORY)

One node representing the serverles platform (and its API gateway) is reserved with node ID `P` and must be pesent in the tree structure.

### Minimal example tree

Example tree with 2 function nodes and an edges:

```
┌───────┐          ┌───────┐          ┌───────┐
│       │          │       │          │       │
│   P   ├─────────►│   1   ├─────────►│   2   │
│       │          │       │          │       │
└───────┘          └───────┘          └───────┘
```

```gml
graph [
  directed 1
  name "example"
  node [
    id 0
    label "P"
  ]
  node [
    id 1
    label "1"
    time 79
    mem 5
  ]
  node [
    id 2
    label "2"
    time 83
    mem 3
  ]
  edge [
    source 0
    target 1
    rate 1
    data 12
  ]
  edge [
    source 1
    target 2
    rate 3
    data 4
  ]
]
```

## Algorithm parameters

For the same algorithm parameters the same syntax parameter are used for all algorithms impelmented in SLAMBUC.

These parameters and their descritpions are collected in the following:

### Chain algorithms

| Parameter | Description                                                                                |
| --------- | ------------------------------------------------------------------------------------------ |
| runtime   | _running times in ms_                                                                      |
| memory    | _memory requirements in MB_                                                                |
| rate      | _avg. rate of function invocations_                                                        |
| data      | _input data fetching delay in ms_                                                          |
| M         | _upper memory bound of the partition blocks (in MB)_                                       |
| N         | _upper CPU core bound of the partition blocks_                                             |
| L         | _latency limit defined on the critical path in the form of subchain[start -> end] (in ms)_ |
| start     | _head node of the latency-limited subchain_                                                |
| end       | _tail node of the latency-limited subchain_                                                |
| delay     | _invocation delay between blocks_                                                          |
| unit      | _rounding unit for the cost calculation (default: 100 ms)_                                 |

## Partitioning output format