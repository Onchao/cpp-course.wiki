# Ifs, loops, names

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
    // Executes this block if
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