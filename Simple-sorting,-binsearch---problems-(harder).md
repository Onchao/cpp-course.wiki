# Simple sorting, binsearch - problems (harder)

### Problem 1. Tablecloths

Kate wants to buy tablecloths for her multiple tables. For each table, she wants a tablecloth that has at least the same surface area but the smallest possible. Her tables are beautiful so tablecloth doesn't have to cover it entirely. Therefore she provides you only with areas of her tables.

Kate has `t` tables. You came to Bitland supermarket and you see `c` different tablecloths. You feel quite terrified that you can't buy just the biggest one for each table. Fortunately, Bitland has unlimited resources and each tablecloth has a different area. Implement an algorithm that will help you satisfy her needs.

**Input:**\
The first line consists of two numbers `t` and `c`, which are the number of tables and tablecloths you have to buy.\
The second line consists of `t` numbers which are surface areas of Kate's tables.\
Next `c` lines consist of two numbers which are lengths of sides of tablecloths.

**Output:** \
Print lengths of sides of tablecloths for each Kate's table. Print -1 if there is no proper tablecloth. 

Example input:
```
5 8
12 6 20 41 8
2 5
5 8
3 5
7 3
4 4
6 4
2 2
1 11
```
Expected output:
```
3 5
2 5
7 3
-1
2 5
```
***

### Problem 2. Routers
There are `n` homes on the straight street and their positions are integer numbers. \
You are an internet provider and you want to set up routers so that every house has access to the internet. \
Each of your routers has range `r`. It means that if a router is on position `5` then homes from position `5-r` to `5+r` will have access to the internet. \
Find a minimum number of routers you have to setup.

**Input:**\
The first line consists of numbers `n`<=10^6 and `r` divided by a space.\
The second line consists of `n` numbers which are positions of houses. 

**Output:**\
A single number, the minimum number of routers to setup.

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
