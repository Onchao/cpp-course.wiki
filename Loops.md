# Loops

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