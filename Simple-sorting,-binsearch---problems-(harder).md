# Simple sorting, binsearch - problems (harder)

### Problem 1. Routers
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
