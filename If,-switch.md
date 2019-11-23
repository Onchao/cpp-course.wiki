# If, switch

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
