# Primitive data types, operators, names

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
* `const` - variable can't change its value
* `unsigned` - variable has unsigned representation
* `signed` - variable has signed representation (default) 

Example:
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
## Operators
* arithmetic operators
    - `+`, `-`, `*`, `/` - intuitive   
    - `%` remainder of division (`8%3` equals `2`)
    - `++` increases number by 1
    - `--` decreases number by 1
* relational operators
    - `==` equals
    - `!=` not equals
    - `<`, `>` smaller, bigger
    - `<=`, `>=` smaller or equals, bigger or equals
* logic operators
    - `&&` and
    - `||` or
    - `!` negation
* assignment operators
    - `=` assignment
    - `+=` add and assign (results of `x = x + 5` and `x += 5` will be the same)
    - `-=`, `*=`, `/=` `%=` similar to above
* bitwise operators
    - `&`, `|`, `<<`, `>>`, `~`, `^`
    - `&=`, `|=`, `<<=`, `>>=`, `~=`, `^=` bitwise operators with assignment
* ternary operator
    - `?:`

**Note:** Remember that you can also include parentheses `(` `)` to your expressions.

**Note:** `=` and `==` are not the same. It is one of the most common and hard to find bugs.

## Own names
* obviously can't be C++ keywords but can contain them
* can't have a number as a first character
* shouldn't start with __ (double underscore) unless you know what you are doing 
* name should describe value it has `result`, `count`, `sum`, `nameOfCat`, `name_of_cat`
* must be unambiguously recognizable by the compiler in its namespace scope (kind of unique but it is tough)