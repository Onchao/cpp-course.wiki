# Simple sorting, binsearch - problems (easy)

### Problem 1. Use of insertsort
1. Add `int main()` function to the provided `insertsort` implementation
2. Create an array of size 10 and fill it with numbers.
3. Use provided sorting algorithm to sort an array and print result.
4. Add `int counter = 0;` at the beginning of `insertsort` function and `counter++` inside internal `while`. Print counter at the end of `insertsort` function.
5. Adjust elements of a given array so that counter is maximal (without changing its size).

***

### Problem 2. Another sort
Find a way of sorting numbers different than presented and implement it.

***

### Problem 3. First duplicate
Edit `binsearchfirst` so that it finds the first occurrence of an element instead of first encountered. 
Edit the following code so that it gives expected output.

``` c++
#include <iostream>
using namespace std;

int binsearch(int* arr, int x, int n)
{
    int l = 0;
    int r = n - 1;
    int m;

    while (l <= r)
    {
        m = (l + r) / 2;
        //cout << l << " " << m << " " << r << endl;

        if (arr[m] < x)
            l = m + 1;    
        else if (arr[m] == x)
            return m;        
        else// if (a[m] > x)        
            r = m - 1;        
    }
    return -1;
}

int binsearchfirst(int* arr, int x, int n)
{
    return -1;
}

int main()
{
    int a[10] = { 0, 0, 1, 2, 2, 3, 3, 3, 5, 5 };

    for (int i = 0; i < 7; i++)
        cout << binsearch(a, i, 10) << " ";
    cout << endl;

    for (int i = 0; i < 7; i++)
        cout << binsearchfirst(a, i, 10) << " ";
    cout << endl;

    return 0;
}
```
Expected output:
```
1 2 4 7 -1 8 -1
0 2 3 5 -1 8 -1
```

***


 

