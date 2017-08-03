## Learning Objectives of this Assignment

* Continue to practice using fundamental aspects of the C++ language.
* ??

## Exercise 1: OR operator (10 points)

Write a C++ program that prompts the user for a temperature.  If the user enters a number less than 50 or greater than 90 then print "Let's not go out today."

## Exercise 2: Modulo operator (10 points)

Write a C++ program that prompts the user for an integer. The program reads the integer and displays "even number" if the number is even or "odd number" if the number is odd.

Hint: use the modulo operator (%)

## Exercise 3: Random integers (10 points)

Write a program that prints a random integer.

The C++ standard library contains a pseudo random number generator that you can use to solve this problem. The function _rand_ returns a pseudo random number. To use _rand_ in your programs, you need to include the cstdlib header as follows.

~~~
#include <cstdlib>
~~~

The function _rand_ will return the same sequence of values for a given seed. You can change the sequence of values it returns by changing the seed as follows.

~~~
srand(719);  // Seed the random number generator with 719.
~~~

The following is an example of how you can use the return value of _rand_.

~~~
cout << rand();
~~~

You can vary the seed passed into _srand_ by calling the time function. Calling the time function with 0 as an argument produces the number of seconds from a given epoch (January 1, 1970 by convention). The following code shows how to seed _rand_ with this time.

~~~
srand(time(0));
~~~

You'll need to call srand with the time function in order to get a different random number each time you run the program.
