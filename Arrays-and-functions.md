# Arrays and functions

## Arrays
An array in C or C++ is a collection of items stored at contiguous memory locations and elements can be accessed using indices of an array.

### Declaration
Declaration of the array consists of `type name[size] = something`, where `something` is optional.
 
Examples:
``` c++
int arr1[10]; // an array of 10 integers (in memory can be anything)
int arr2[6] = {0} // an integer array of 6 zeros
int arr3[6] = { 10, 20, 30, 40 }; // equivalent to {10, 20, 30, 40, 0, 0}
int arr4[] = { 10, 20, 30, 40 }; // equivalent to {10, 20, 30, 40}
bool arr5[4] = {false} // boolean array of 4 false's
```
**Note:** Entire array can be only initialized with default value of type. `int arr[4] = {1};` will be equal to `int arr[4] = { 1, 0, 0, 0 };` 

### Access

After the declaration of an array, its elements can be accessed using `name[index]`, where the index starts from 0.

Example:
``` c++
#include <iostream>
using namespace std;

int main()
{
	int arr[5];
	for (int i = 0; i < 5; i++)	
		arr[i] = i;
	
	for (int i = 0; i < 5; i++)
		arr[i] = 2 * arr[i] + 1;

	for (int i = 0; i < 5; i++)
		cout << arr[i] << " ";
	cout << endl;

	return 0;
}
```

## Functions
A function is a set of statements that take inputs, do some computation and produces output.
``` c++
return_type function_name(arg1_type arg1_name, arg2_type arg2_name) // can have 0 or more arguments
{
	// some computation
	
	return something; // something have to be of type return_type
}
```
**Note:** `void` type states for a function that doesn't return a value. You can still exit function at any time by calling `return;`.

Function `maximum` returns maximum of two numbers:
``` c++
#include <iostream>
using namespace std;

int maximum(int x, int y)
{
	if (x > y)
		return x;
	return y;
}

int main()
{
	int a, b;
	cin >> a >> b;
	
	int max = maximum(a, b);
	cout << "max: " << max << endl;
	cout << "max2: " << maximum(a, b) << endl;
}
```
Arguments of functions can be also arrays:

``` c++
#include <iostream>
using namespace std;

void print(int* a, int n)
{
	for (int i = 0; i < n; i++)
		cout << a[i] << " ";
	cout << endl;
}

int main()
{	
	cout << "5 numbers please: ";
	int arr[5];
	for (int i = 0; i < 5; i++)
		cin >> arr[i];
	
	int n;
	for (;;)
	{
		cout << "how many do you want to print? ";
		cin >> n;
		print(arr, n);
	}
	
	return 0;
}
```

### I recommend reading about `string`s. We skip them on that course for there are more interesting things. 


