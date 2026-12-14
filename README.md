# Advanced Data Structures

A collection of C programs for practicing arrays, sorting, searching, linked structures, queues, stacks, sets, and graph algorithms. Each experiment is stored in its own numbered folder.

## Experiments

| No. | Folder | Topic | Source file |
| --- | --- | --- | --- |
| 1 | `01array` | Array operations | `array.c` |
| 2 | `02oddeven` | Display odd and even values | `printoddeven.c` |
| 3 | `03linearsearch` | Linear search | `linear.c` |
| 4 | `04mergearray` | Merge sorted arrays | `mergesortedarray.c` |
| 5 | `05bubblesort` | Bubble sort | `bubblesort.c` |
| 6 | `06stackarray` | Stack using an array | `stack.c` |
| 7 | `07sumarray` | Sum of array elements | `sumarray.c` |
| 8 | `08queuearray` | Queue using an array | `queue.c` |
| 9 | `09circularqueue` | Circular queue | `circularqueue.c` |
| 10 | `10singlylinkedlist` | Singly linked list | `singlylinkedlist.c` |
| 11 | `11singlylinkedstack` | Stack using a singly linked list | `linkedstack.c` |
| 12 | `12set` | Set operations | `set.c` |
| 13 | `13disjointset` | Disjoint-set operations | `disjointset.c` |
| 14 | `14breadthfirstsearch(BFS)` | Breadth-first search (BFS) | `bfs.c` |
| 15 | `15depthfirstsearch(DFS)` | Depth-first search (DFS) | `dfs.c` |
| 16 | `16topologicalsort` | Topological sorting | `topological.c` |
| 17 | `17kruskals` | Minimum spanning tree using Kruskal's algorithm | `kruskal.c` |
| 18 | `18prims` | Minimum spanning tree using Prim's algorithm | `prims.c` |
| 19 | `19binarysearchtree` | Binary search tree | `bst.c` |

## Compile and run

Compile an experiment from its folder with GCC. For example:

```bash
cd 01array
gcc array.c -o array
./array
```

To run another experiment, change to its folder and compile its .c source file. You can also compile from the repository root by including the folder in the source path:

```bash
gcc 03linearsearch/linear.c -o linear
./linear
```

## Requirements

- A C compiler such as GCC or Clang
- A terminal to compile and run the programs
