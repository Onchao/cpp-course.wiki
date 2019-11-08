# C++ keywords

## Primitive data types
Bit sizes depend on the architecture and can be checked with `sizeof(int/char/...)`. Usually (on 64-bit systems) are following.
* **integer**
  - `short int` (`short`) [16 bits]
  - **`int` [32 bits]**
  - `long long int` (`long long`) [64 bits]
* **boolean**
  - `bool` [8 bits]
* **character**
  - `char` [8 bits]
* **floating point**
  - `float` [64 bits]
  - `double` [128 bits]

Modifiers include:
* `const` - variable can't be modified
* `unsigned` - variable has unsigned representation
* `signed` - variable has signed representation (default) 

### Example
``` c++
#include <iostream>
using namespace std;

int main()
{
    int sum = 56;
    unsigned int positive = -1;
    char letter = 'b';
    char notLetter = 98;
    char haha = 1;
    const bool isItBoring = false;
    const double PI = 3.14159265358979323846;

    cout << "sum = " << sum << endl;
    cout << "positive = " << positive << endl;
    cout << "letter = " << letter << endl;
    cout << "notLetter = " << notLetter << endl;
    cout << "haha = " << haha << endl;
    cout << "isItBoring = " << isItBoring << endl;
    cout << "PI = " << PI << endl;
    return 0;
}
```
More information about primitive data types https://en.cppreference.com/w/cpp/language/types

