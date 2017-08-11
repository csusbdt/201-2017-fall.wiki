## Exercise 1: Finding the maximum value (10 points)

Provide an implementation of the maximum function whose declaration is shown below. The only argument of the function is a vector _v_ of int. The function returns the largest int that is in the vector _v_.  Write test code that thoroughly tests the function. The test code should use assertions.
~~~
int maximum(const vector<int> & v)
~~~

## Exercise 2: Appending vectors (10 points)

Provide an implementation of the _appendVector_ function whose declaration is shown below. Both arguments of the function are vectors of int. The function should modify vector _v_ by appending to it all the elements of _w_. For example, if _v_ = (4, 2, 5) and _w_ = (11, 3), then _v_ will become (4, 2, 5, 11, 3) as a result of calling the function. Hint: the vector class has a function called _push_back_ that appends values passed into it.

~~~
void appendVector(vector<int> & v, const vector<int> & w);
~~~

Write test code that thoroughly tests the function. The test code should use assertions.

## Exercise 3: Probability of a prime number (10 points)

~~~
int countPrimes(const vector<Number> & v);
~~~

Write a function named countPrimes that takes a vector of Number class instances and returns the number of prime numbers in the the vector. Use the Number class you defined in the [[A7 Classes]] assignment. The declaration of countPrimes is given above.

Note: For your code to compile, the _isPrime_ function of your Number class should be declared _const_.

Use the following code for your main function.

~~~
#include <iostream>
#include <vector>
#include <cmath>
#include <cstdlib>
#include <ctime>

int main() {
        srand(time(0));
        const int N = 1000;
        vector<Number> v;
        for (int i = 0; i < N; ++i) {
                int r;
                do { r = rand(); } while (r < 2); // Make sure r is not 0 or 1.
                v.push_back(Number(r));
        }
        cout    << "The percentage of primes in [2, " << INT_MAX << "] is "
                << countPrimes(v) / (double) N 
                << endl;
}
~~~

## Exercise 4: Prime factors (10 points)

Implement a function that takes an integer as its sole argument and returns a vector containing the prime factors of that number.  For example, if you pass in 100, then function returns the vector _(2, 2, 5, 5)_.  The function signature should look like the following.

~~~
vector<int> factor(int n)
~~~

Write test code that thoroughly tests the function. The test code should use assertions.

Note: You solved a similar problem in the [[A4 Loops]] assignment.  

## Exercise 5: Vector insertion

Suppose a vector _v_ contains a sequence of integers ordered from lowest to highest. For example, _v_ might contain the values 3, 6, 7, 12. Write a function called insert that takes this vector _v_ as a first argument and an integer _k_ as the second argument. The function inserts _k_ into the vector so that it preserves the order of elements. For example, if _v_ were (3, 6, 7, 12) and _k_ were 5, then after calling the function, _v_ would be (3, 5, 6, 7, 12). In your implementation of insert, do not use the insert function of the vector class (v.insert).
