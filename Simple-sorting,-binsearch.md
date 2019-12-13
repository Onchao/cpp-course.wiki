# Simple sorting, binsearch

## Insert Sort

Many people unconsciously use it for arranging cards in their hand in some order. On the hand, they keep everything sorted and they pick up one by one card from the table to **insert** it in the proper position. Some people also call it **insertion sort**.

In most the cases it is the best sorting algorithm for small sizes of arrays. 

Implementation:
``` c++
void insertsort(int* arr, int n)  
{  
    int j;
    for (int i = 1; i < n; i++) // in [0, i-1] everything is sorted
    {
        int tmp = arr[i]; // tmp is first value that can be smaller than previous elements
        j = i - 1;
       
        while (j >= 0 && arr[j] > tmp) // index j must be within table AND we look for first element smaller than tmp 
        {  
            arr[j + 1] = arr[j]; // we move subarray by one position
            j = j - 1;
        }  
        arr[j + 1] = tmp; // we have to insert tmp value, which has been overwritten in the array
    }
}  

```
Complexity: `O(n^2)`

## Binary search
**Binary search** or just **binsearch** is used to finding an index of an element in the array under the assumption that array is sorted.

Name comes from making **binary** decisions. We find the middle element of an array and then compare it to element we are looking for. If they are not equal then we analyze the left or the right side of an array.

Implementation:
``` c++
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
        else // if (arr[m] > x)           
            r = m - 1;        
    }
    return -1;
}
```
Complexity: `O(log n)`


