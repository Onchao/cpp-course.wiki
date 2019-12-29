# Recursion, backtracking

## Recursion

Function in C++ can call themselves. It is called **recursion**.

A good example can be the Fibonacci sequence. A sequence starts with `0 1` where 0 is an index zero element. All following elements are the sum of the two previous elements.\
Therefore first 10 elements of Fibonacci sequence are: `0 1 1 2 3 5 8 13 21 34 ...`.

We can calculate its elements in C++ using recursion.

``` c++
#include <iostream>
using namespace std;

int counter = 0;

int fib(int x)
{
    counter++;

    if (x == 0)
        return 0;
    if (x == 1)
        return 1;
    return fib(x - 1) + fib(x - 2);
}

int main()
{
    int i;
    cout << "Calculate Fibonacci at index: ";
    cin >> i;
    cout << "Result: " << fib(i) << endl;
    cout << "Calls: " << counter << endl;

    return 0;
}
```

The number of calls is growing exponentially. That's because we are calculating the same values multiple times.

 