Function in C++ can call themselves. It is called **recursion**.

The Fibonacci sequence starts with `0 1` where 0 is an index zero element. All following elements are the sum of the two previous elements.\
Beginning of the Fibonacci sequence: `0 1 1 2 3 5 8 13 21 34 55 ...`.

We can calculate its values in C++ using recursion.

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

