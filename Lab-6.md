## Assignment Folder

Place source code files for this assignment in a folder named _searching_ within your Cloud9 workspace.

## Exercise 1: Linear Search (10 points)

~~~
int search(int a[], int size, int k);
~~~

Implement a function that searches for a given value k in an array of integers. Do not assume the values are in order. If the value is found, the function returns the index of the value in the array; otherwise it returns -1. For example, for v = (-2, 4, 18, 6, -10) and k = 1, the function returns -1. and for k = 4 it returns 1. A declaration of the function is given above. Include test code with assertions.

## Exercise 2: Binary search (10 points)

~~~
int binarySearch(int a[], int size, int k);
~~~

Implement a function that uses binary search to find a given value _k_ in an array of integers _a_ whose elements are in increasing order. If the value is found, the function returns the index of the value in the array; otherwise it returns -1. For example, for _a_ = (-2, 4, 5, 6, 8) and _k_ = 1, the function returns -1. For _k_ = 5 it returns 2. A declaration of the function is given above. Write your own implementation of binary search; do not use the search function available in the C++ standard library.

Write test code that thoroughly tests your function. Express your tests using assertions.

## Exercise 3: Sorting (10 points)

~~~
void mysort(int a[], int len);
~~~

Write a function called mysort that rearranges elements of an array _a_ so that they form an increasing sequence of values. Allow for different array positions to contain the same value.

Develop your own sorting algorithm; do not use a predefined sort routine from the standard library.

Implement a simple sorting algorithm rather than an efficient algorithm.

Write code that thoroughly tests your function. Express your tests using assertions.

## Exercise 4: Comparison (10 points)

For this exercise, create 2 programs defined in files _slow.cpp_ and _fast.cpp_.

In slow.cpp, generate a random array of size 200,000 and pass it to your sorting algorithm. Run the program and observe that it never ends. Press CTRL C to terminate the process.

In fast.cpp, generate a random array of size 200,000 and pass it to the sort routine that is part of the C++ standard library. The following code shows how you would call the sort function on an array _a_ or size 200,000.

~~~
sort(a, a + 200000);
~~~

If the above line fails to compile, you may need to include the algorithm header as follows.

~~~
#include <algorithm>
~~~

Run fast.cpp and notice how quickly it terminates. The reason for this is that the sorting function in the standard library is using is more efficient than the one you produced. How quickly algorithms terminate is within an area of computer science referred to as complexity theory.

## Submit Your Work

Submit your work by sending the url of your Cloud9 workspace to the teaching assistant and CC me.  The subject line of your email should be _CSE201 Assignment: Searching and Sorting_.

<!--
## Example quiz questions

1) Implement a function that searches for a given value _k_ in an array of integers. Do not assume the values are in order. If the value is found, the function returns the index of the value in the array; otherwise it returns -1. The following is a declaration of the function.
~~~
int search(int a[], int size, int k)
~~~

2) Write a function called binarySearch that finds an occurrence of an integer _k_ in an array _a_ using binary search where the integers in _a_ form an increasing sequence. The function signature is given below. The function returns true if _k_ is in _a_, otherwise it returns false.  Do not use the search function available in the C++ standard library.
~~~
bool binarySearch(int a[], int size, int k)
~~~

3) Write a function called binarySearch that finds an occurrence of an integer _k_ in an array _a_ using binary search, where the integers in _a_ form a __decreasing__ sequence. The function signature is given below. The function returns the position of _k_ in _a_, otherwise it returns -1.  Do not use the search function available in the C++ standard library.
~~~
int binarySearch(int a[], int size, int k)
~~~

4) Write a function called _mysort_ that rearranges elements of an array _a_ so that they form an increasing sequence of values. Allow for different array positions to contain the same value. Do not use a predefined sort routine from the C++ standard library.  Figure 6 shows the function declaration. The first argument of the function _a_ is the array and the second argument _len_ is the number of values in the array.
~~~
void mysort(int a[], int len)
~~~


## Answers to example quiz questions

1) 
~~~
for (int i = 0; i < size; ++i)  {
    if (a[i] == k) return i;
}
return -1;
~~~

2)
~~~
int s = 0;
int e = size - 1;
while (s <= e) {
    int m = (s + e) / 2;
    if (k < a[m]) e = m - 1;
    else if (k > a[m]) s = m + 1;
    else return true;
}
return false;
~~~

3) 
~~~
int s = 0;
int e = size - 1;
while (s <= e) {
    int m = (s + e) / 2;
    if (k < a[m]) e = m - 1;
    else if (k > a[m]) s = m + 1;
    else return m;
}
return -1;
~~~

4) 
~~~
for (int i = 0; i < len - 1; ++i) {
    for (int j = i; j < len; ++j) {
        if (a[i] > a[j]) swap(a[i], a[j]);
    }
}
~~~
-->
