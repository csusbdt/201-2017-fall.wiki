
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
