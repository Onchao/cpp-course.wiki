# Ifs, loops, names - problems (harder)

### Problem 1. Third smallest 
Print the third smallest number in a sequence of numbers.

The first line of input consists of one integer `n` >= 3.\
The second line consists of `n` integer numbers divided by spaces.

example input 1: 
```
7
6 -4 3 5 -2 2 9
```
expected output 1: `2`

***

### Problem 2. Rectangle on plane
You are given four different points on the plane each in the new line. Check if they form a rectangle. Print `YES` or `NO`.

example input 1: 
```
-1 1
4 1
0 3
3 -1
```
expected output 1: `YES`

\
example input 2: 
```
0 0
0 3
2 0
2 2
```
expected output 2: `NO`

***

### Problem 3. Two towers
You are a builder of two towers. Sauron wants to have both towers of equal height and of width 1. A squad of goblins will deliver you `n` blocks of sizes 1x1 (`1`) and 1x2 (`2`). For example from blocks `2 2 1 2` you could build a tower of height `7`. Decide if you should `Run!` for your life or `Build!` towers.

The first line of input consists of one integer `n` >= 2 (number of blocks).\
The second line consists of `n` numbers `1` or `2` which stands for sizes of blocks. 

example input 1: 
```
4
2 1 2 1
```
expected output 1: `Build!`

\
example input 2: 
```
3
2 2 1
```
expected output 2: `Run!`

***