# Array and functions - problems (harder)

### Problem 1. Missing number
Find a missing element between two sequences of numbers.

The first line of input consists of one positive integer `n`.\
The second line is a sequence of `n` integer numbers.\
The third line is a sequence consisting of the same numbers as the previous line but one number is missing (therefore its size is `n-1`).

As a practice, I recommend solving the problem for easier cases like in the first two examples below.

example input 1: 
```
6
1 2 3 4 5 6
1 2 3 5 6
```
expected output 1: 
```
4
```

\
example input 2: 
```
5
5 2 3 4 1
1 4 3 6
```
expected output 2: 
```
2
```

\
example input 3: 
```
7
-7 45 8 -21 8 6 12
12 -21 8 6 -7 8
```
expected output 3: 
```
45
```

***

### Problem 2. Routers
There are `n` homes on the straight street and their positions are integer numbers. \
You are an internet provider and you want to set up routers so that every house has access to the internet. \
Each of your routers has range `r`. It means that if a router is on position `5` then homes from position `5-r` to `5+r` will have access to the internet. \
Find a minimum number of routers you have to setup.

Input:\
The first line consists of numbers `n`<=10^6 and `r` divided by a space.\
The second line consists of `n` numbers which are positions of houses. 

example input 1: 
```
5 0
4 -2 8 7 2
```
expected output 1: 
```
5
```

\
example input 2: 
```
5 1
4 -2 8 7 2
```
expected output 2: 
```
3
```

\
example input 3: 
```
5 2
4 -2 8 7 2
```
expected output 3: 
```
2
```

***
