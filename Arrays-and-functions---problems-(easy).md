# Array and functions - problems (easy)

### Problem 1. Same elements
Write a function `duplicates` that takes three arguments `array`, `number of elements to check`, `value to check` and returns the number of elements equal to the `value to check` in the first `number of elements to check` elements of an `array`. Complete the following code so that it gives expected output.

``` c++
#include <iostream>
using namespace std;

// function duplicates

int main()
{	
	int a[] = { 2, 4, 2, 4, 1, 8, 8, 1, 6, 5, 9, 2 };
	cout << duplicates(a, 12, 2) << endl;
	cout << duplicates(a, 6, 7) << endl;
	cout << duplicates(a, 11, 9) << endl;
	cout << duplicates(a, 10, 9) << endl;

	return 0;
}
```
expected output:
```
3
0
1
0
```
***

### Problem 2. Swap again
**a)**\
Write a function `swap(a, b)` that swaps two values. 

**b)**\
Does it work? Print values in every possible place to see what is happening. How to fix it?

**c)**\
Implement a swap that doesn't use a temporary value. Can it fail?

*** 

### Problem 3. Prime numbers
**a)**\
Write a function that checks if a non-negative integer is prime. It should return `true` for prime numbers and `false` for others. Check how many prime numbers are there between 0 and 100. Your program should say that it is `25`.

**b)**\
Check how many numbers are there between 0 and 1000? The answer is `168`.\
Check how many numbers are there between 0 and 10000? The answer is `1129`.\
Check how many numbers are there between 0 and 100000? The answer is `9592`.\
Check how many numbers are there between 0 and 1000000? The answer is `78498`.\
Check how many numbers are there between 0 and 10000000? The answer is `664579`.

Is it getting slow? How to do it faster?

**c)**\
Implement Eratosthenes sieve to solve the problem.

***