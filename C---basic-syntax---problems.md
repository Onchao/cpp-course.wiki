# C++ basic syntax - problems

### Problem 1. Inline swap
Edit the code so that it swaps `a` and `b` values.
``` c++
#include <iostream>
using namespace std;

int main()
{
    int a, b;
    cin >> a >> b;
    
    // edit only here
    
    cout << a << b;

    return 0;
}
```
input 1: `4 6`\
output 1: `6 4`

input 2: `5 5`\
output 2: `5 5`

***

### Problem 2. Not by 6
Given an integer check if it is divisible by 2 or 3 and not by 6. Print `YES` or `NO`

input 1: `5` \
output 1: `NO`

input 2: `45`\
output 2: `YES`

input 3: `42`\
output 3: `NO`

***

### Problem 3. Sort 3 numbers
Given three integers sort them in non-decreasing order.

input 1: `5 -4 3` \
output 1: `-4 3 5`

input 2: `2 3 2`\
output 2: `2 2 3`

***

### Problem 4. Calculator
Given two non-negative integers and a math operator `+` `-` `*` `/` print the result of math operation. You can assume that between numbers and operator are spaces. `/` should be handled as a division with remainder. Make sure that the program doesn't divide by 0 (check what happens). See examples.

input 1: `5 + 4` \
output 1: `= 9`

input 2: `9 / 2`\
output 2: `= 4 r 1`

input 3: `9 / 3`\
output 3: `= 3 r 0`

input 4: `0 / 0`\
output 4: `Undefined!`

***


### Problem 3. Inline primality
Check if the nonnegative integer number is prime. Print `YES` or `NO`.

input 1: `1` \
output 1: `NO`

input 2: `2`\
output 2: `YES`

input 3: `3`\
output 3: `YES`

input 4: `25`\
output 4: `NO`

***

### Problem 4. Strong parity
Check how many times positive integer number can be divided by 2 without remainder.

input 1: `5` \
output 1: `0`

input 2: `8`\
output 2: `3`

input 3: `20`\
output 3: `2`

***

### Problem 5. Make a game "Guess my number"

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