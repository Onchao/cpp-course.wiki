# Loops - problems (easy)
### Problem 1. Rectangle X
Given two positive integer numbers draw a rectangle of `X`-es.

input 1: `2 2` \
output 1:
```
XX
XX
```

input 2: `3 6`\
output 2:
```
XXXXXX
XXXXXX
XXXXXX
```


***

### Problem 2. Strong parity
Check how many times positive integer number can be divided by 2 without remainder.

input 1: `5` \
output 1: `0`

input 2: `8`\
output 2: `3`

input 3: `20`\
output 3: `2`

***

### Problem 3. Make a game "Guess my number"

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