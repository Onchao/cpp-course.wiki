# C++ keywords

## Variable data types
Bit sizes depend on the architecture and can be checked with `sizeof(int/char/...)`. Usually (on 64-bit systems) are like follows. 
### integer
* `short int` (`short`) [16 bits]

* `int` [32 bits]

* `long long int` (`long long`) [64 bits]

Use `int` for ordinary cases.

### boolean
* `bool` [8 bits]
### character
* `char` [8 bits]

### floating point
* `float` [64 bits]
* `double` [128 bits]

### Examples
``` c++
#include <iostream>
using namespace std;

int main()
{
    int sum = 56;
    char letter = 'b';
    char notLetter = 98;
    char haha = 1;
    const bool isItBoring = false;
    const double PI = 3.14159265358979323846;

    cout << "sum = " << sum << endl;
    cout << "letter = " << letter << endl;
    cout << "notLetter = " << notLetter << endl;
    cout << "haha = " << haha << endl;
    cout << "isItBoring = " << isItBoring << endl;
    cout << "PI = " << PI << endl;
    return 0;
}


```
`const` variables can't be modified.

More information about primitive data types https://en.cppreference.com/w/cpp/language/types

