# Advanced Data Structures

A collection of C programs for practicing array operations and fundamental data structures. Each experiment is kept in its own numbered folder.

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

## Compile and run

These programs can be compiled with GCC. From the repository root, for example:

```bash
cd 01array
gcc array.c -o array
./array
```

To run another experiment, change to its folder and compile its `.c` source file in the same way. You can also compile from the repository root by including the folder in the source path:

```bash
gcc 03linearsearch/linear.c -o linear
./linear
```

## Requirements

- A C compiler such as GCC or Clang
- A terminal to compile and run the programs
