# C++ basic syntax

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

## Selection statements
`if`, `if else`, `else`, `switch` serve to specify what has to be done by a program and what has not

### `if`, `if else`, `else` statements
Syntax:
``` c++
if (condition)
{
    // Executes this block if
    // condition is true
}
else if (condition)
{
    // Executes 
***
this block if
    // condition is true AND previous conditions weren't true
}
.
.
else
{
    // Executes this block if
    // previous conditions weren't true
}
```
Example:
``` c++
#include <iostream>
using namespace std;

int main()
{
    int number;
    cout << "number to check: ";
    cin >> number;
    if (number > 0)
        cout << number << " is positive" << endl;
    else if (number < 0)
        cout << number << " is negative" << endl;
    else
        cout << number << " is zero" << endl;
}
```
### `switch` statement
`switch` provides cleaner syntax with multiple conditions.

Syntax:
``` c++
switch (n)
{
    case 45: // code to be executed if n = 45;
        break;
    case 23: // code to be executed if n = 23;
        break;
    default: // code to be executed if n doesn't match any cases
}
```

Example:
``` c++
#include <iostream>
using namespace std;

int main()
{
    int day = 3; // feel free to change
    cout << "it is "
    switch (day) {
    case 1:
        cout << "Monday";
        break;
    case 2:
        cout << "Tuesday";
        break;
    case 3:
        cout << "Wednesday";
        break;
    case 4:
        cout << "Thursday";
        break;
    case 5:
        cout << "Friday";
        break;
    default:
        cout << "Weekend";
}
```
**Note:** `break`s are obligatory in most of cases

## Loops
Loops specify how many times the block of code has to be executed. 
### `for` loop
``` c++
for (initialization expr; test expr; update expr)
{    
     // body of the loop
     // statements we want to execute
}
```
### `while` loop
``` c++
initialization expression;
while (test_expression)
{
   // statements
 
  update_expression;
}
```
### `do while` loop
``` c++
initialization expression;
do
{
   // statements

   update_expression;
} while (test_expression);
```
**Note:** In `do while` loop the loop body will execute at least once.


Example:
``` c++
#include <iostream>
using namespace std;

int main()
{
    int iter = 0; // feel free to change number of iterations
    int i;

    cout << "for loop (i < " << iter << "): ";
    for (i = 0; i < iter; i++)
    {
        cout << i << " ";
    }

    cout << "\n\nwhile loop (i < " << iter << "): ";
    i = 0;
    while (i < iter)
    {
        cout << i << " ";
        i++;
    }

    cout << "\n\ndo while loop (i < " << iter << "): ";
    i = 0;
    do
    {
        cout << i << " ";
        i++;
    } while (i < iter);
    cout << endl;

    return 0;
}
```
Additional flow control:
* `break` - can be used to leave the **outermost** loop immediately
* `continue` - can be used to start a new cycle of the **outermost** loop immediately

## Own names
* obviously can't be C++ keywords but can contain them
* can't have a number as a first character
* shouldn't start with __ (double underscore) unless you know what you are doing 
* name should describe value it has `result`, `count`, `sum`, `nameOfCat`, `name_of_cat`
* must be unambiguously recognizable by the compiler in its namespace scope (kind of unique but it is tough)