# Recursion, backtracking

## Recursion

Function in C++ can call themselves. It is called **recursion**.

A good example can be the Fibonacci sequence. A sequence starts with `0 1` where 0 is an index zero element. All following elements are the sum of the two previous elements.\
Therefore first 10 elements of Fibonacci sequence are: `0 1 1 2 3 5 8 13 21 34 ...`.

We can calculate its elements in C++ using recursion.

``` c++
#include <iostream>
using namespace std;

int counter = 0;

int fib(int x)
{
    counter++;

    if (x == 0)
        return 0;
    if (x == 1)
        return 1;
    return fib(x - 1) + fib(x - 2);
}

int main()
{
    int i;
    cout << "Calculate Fibonacci at index: ";
    cin >> i;
    cout << "Result: " << fib(i) << endl;
    cout << "Calls: " << counter << endl;

    return 0;
}
```

The number of calls is growing exponentially. That's because we are calculating the same values multiple times.

## Backtracking

**Backtracking** can be defined as a general algorithmic technique that considers searching every possible combination in order to solve a computational problem. 

When the algorithm decides that this is not a solution, it will return **back** the same **track** to the last moment when everything was fine.

A good example is The Knight’s tour problem. We have a chess knight is in the top left corner of `n*n` board and using legal moves we would like to visit each tile exactly once. It is a special case of the Hamiltonian path (path in a graph that visits each vertex exactly once) on a graph where tiles are vertices and edges are all legal knight moves.

The algorithm checks every possible move and prints a solution if it exists.
``` c++
#include <iostream>
#include <iomanip> // setw( )
#include <cstdlib> // system( )
using namespace std;

const int n = 5; // edit
const bool printVeryVerySlowly = true; // edit

int a[n][n] = { 0 };
bool leave = false;

void print()
{
    for (int i = 0; i < n; i++)
    {
        for (int j = 0; j < n; j++)
        {
            if(a[i][j] == 0) 
                cout << setw(4) << "-";
            else
                cout << setw(4) << a[i][j];
        }
        cout << endl;
    }
}


void knight(int x, int y, int k)
{
    if (x < 0 || y < 0 || y >= n || x >= n || a[x][y] != 0 || leave)
        return;

    a[x][y] = k;

    if (printVeryVerySlowly)
    {
        print();
        getchar();
        if (system("cls")) system("clear");
    }    

    if (k == n * n)
    {
        print();
        leave = true;
        return;
    }

    knight(x + 1, y + 2, k + 1);
    knight(x - 1, y + 2, k + 1);
    knight(x + 1, y - 2, k + 1);
    knight(x - 1, y - 2, k + 1);    
    knight(x + 2, y + 1, k + 1);
    knight(x - 2, y + 1, k + 1);
    knight(x + 2, y - 1, k + 1);
    knight(x - 2, y - 1, k + 1);

    a[x][y] = 0;
}

int main()
{
    knight(0, 0, 1);
    return 0;
}
```