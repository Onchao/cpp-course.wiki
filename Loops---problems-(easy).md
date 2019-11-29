# Loops - problems (easy)
### Problem 1. Sum of a sequence
In the first line of input, you are given a `n`>0 - number of elements of a sequence.\
Second line of input consists of `n` integer numbers.\
Find a sum of numbers from the second line and print it.\
Solve a task in three ways using `while`, `do while` and `for` loops. 

example input 1: 
```
3
0 -1 2
``` 
expected output 1: 
```
1
```

\
example input 2:
```
5
7 4 1 -3 0
```
expected output 2: 
```
9
```

***

### Problem 2. Rectangle X
Given two positive integer numbers draw a rectangle of `X`-es.

example input 1: 
```
2 2
```
expected output 1:
```
XX
XX
```
\
example input 2: 
```
3 6
```
expected output 2:
```
XXXXXX
XXXXXX
XXXXXX
```

***

### Problem 3. Strong parity
Check how many times positive integer number can be divided by 2 without a remainder.

example input 1: `5` \
expected output 1: `0`

example input 2: `8`\
expected output 2: `3`

example input 3: `20`\
expected output 3: `2`

***

### Problem 4. Make a game "Guess my number"

In this game, the computer chooses a random number between 1 and 100, and the player tries to guess the number. Each time the player enters a guess, the computer tells him whether the guess is too high, too low, or right. Once the player guesses the number, the game is over.

The following code chooses a random number between 1 and 100 and stores it in the `number` variable. Implement the rest.

``` c++
#include <iostream>
#include <cstdlib>
#include <ctime>
using namespace std;

int main()
{
    int number;
    srand(time(0)); //seed random number generator
    number = rand() % 100 + 1; // random number between 1 and 100
    
    // edit here
    
    return 0;
}

```

***
