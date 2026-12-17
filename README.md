# Data Structures and Algorithms in C

29 standalone programs covering array operations, linked structures, expression evaluation, sorting and graph traversal. Each exercise has its own entry point.

## Three comparisons to try

- **Queue storage** · Follow a dequeue and a subsequent enqueue in the [linear](15_12_samuel.c), [circular](15_13_samuel.c) and [linked](15_17_samuel.c) versions. Where can the next item go?
- **Sorting** · Give merge sort and quicksort the same five values. Trace when each algorithm divides the array and when it moves elements into order.
- **Traversal** · Starting at the same vertex, compare the order in which breadth-first and depth-first search visit the graph.

## Run merge sort

```sh
cc -std=c11 -Wall -Wextra 15_23_samuel.c -o merge
./merge
```

Enter a size of `5` followed by `8 3 5 1 3`. The sorted sequence should be `1 3 3 5 8`. Keep inputs within the fixed array sizes in each exercise. Some earlier labs use compiler-specific C conventions.

## Exercise index

| Arrays and structures | Abstract data types | Algorithms |
| --- | --- | --- |
| [Fibonacci membership](15_01_samuel.c) | [Array stack](15_11_samuel.c) | [Bubble sort](15_21_samuel.c) · [Selection sort](15_21%281%29_samuel.c) |
| [Pascal’s triangle](15_02_samuel.c) | [Linear queue](15_12_samuel.c) | [Insertion sort](15_22_samuel.c) |
| [Sort student records by roll number](15_03_samuel.c) | [Circular queue](15_13_samuel.c) | [Merge sort](15_23_samuel.c) |
| [Rank students by percentage](15_04_samuel.c) | [Double-ended queue](15_14_samuel.c) | [Quicksort](15_24_samuel.c) |
| [Largest element](15_05_samuel.c) | [Singly linked list](15_15_samuel.c) | [Binary search](15_25_samuel.c) |
| [Insert, delete, traverse and search an array](15_06_samuel.c) | [Linked stack](15_16_samuel.c) | [Binary search tree](15_26_samuel.c) |
| [Advance a clock with rollover](15_07_samuel.c) | [Linked queue](15_17_samuel.c) | [Breadth-first search](15_27_samuel.c) |
| [Compare two arrays](15_08_samuel.c) | [Evaluate postfix expressions](15_18_samuel.c) | [Depth-first search](15_28_samuel.c) |
| [Count duplicates](15_09_samuel.c) | [Convert infix expressions to postfix](15_19_samuel.c) |  |
| [Find unique elements](15_10_samuel.c) | [Priority queue](15_20_samuel.c) |  |

Lab exercises by Samuel Leon D’souza · Batch A · Roll 15
