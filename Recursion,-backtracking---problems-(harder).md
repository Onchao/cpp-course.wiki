# Recursion, backtracking - problems (harder)

### Problem 1. Paths 

Find the number of paths from `(0,0)` to `(n,n)` assuming you can only move by vector `(0,1)` or `(1,0)`. Implement recursive, non-recursive (dynamic programming), and closed-form approach. Input consists of single integer `n`.

Example input 1: `3` \
Expected output 1:`20`

Example input 2: `8` \
Expected output 2:`12870`

Example input 3: `25` \
Expected output 3: `126410606437752` Wrong answer only in closed-form solution? It can be fixed.



### Problem 2. Sudoku
Solve sudoku using backtracking. For example this one:

```
0 0 0   1 8 6   7 5 0
0 8 3   0 0 0   4 1 9
7 1 5   0 4 3   0 0 0

4 0 2   8 0 0   0 6 7
8 0 6   4 7 1   0 0 0
0 5 0   0 6 0   8 3 4

5 7 0   3 0 4   6 0 0
9 2 4   6 0 0   3 0 0
0 0 0   7 0 2   9 4 1
```
