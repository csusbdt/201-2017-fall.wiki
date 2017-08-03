## Overview

The purpose of this lab is to continue to practice using fundamental aspects of the C++ language.
This includes the following language elements.

* modulo operator
* rand function
* switch statement
* while loop
* for loop
* do while loop

## Exercise 1: Modulo operator (10 points)

Write a C++ program that prompts the user for an integer. The program reads the integer and displays "even number" if the number is even or "odd number" if the number is odd.

Hint: use the modulo operator (%)

## Exercise 2: Random integers (10 points)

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

## Exercise 3: 'While' Loops

Write a C++ program that prints every integer between 330 and 550, inclusive.  Use a _while_ loop.

## Exercise 4: 'For' Loops (10 points)

Provide a solution to exercise 3 that uses a _for_ loop.

## Exercise 5: Guess-the-Number Game (10 points)

Write a program that implements Guess-the-Number game. The program should enter a loop that starts by printing "What year did Pakistan achieve independence?" After printing this, it reads the user response. (Use cin >> n to read the user response.) If the user enters a value less than 1947, the program prints "too early" and continues the loop. If the user enters a number larger than 1947, the program prints "too late" and continues the loop. If the user enters the number 1947, the program prints "you got it" and then terminates. 

## Exercise 6: Random integers (10 points)

Write a program that generates a list of 100 random integers in [0, 100), which means between 0 and 99 inclusive.

To solve this problem, use the _randomInteger_ function you developed for the [[A3 Functions]] assignment.  In other words, use a loop to call the randomInteger function 100 times.

Save the program output by redirecting the standard output stream to a file. To do this, run the program as follows.

~~~
./a.out > numbers.txt
~~~

Open numbers.txt in a text editor to see the result.

## Exercise 4: Detecting prime numbers (10 points)

Write a console program that asks the user to enter an integer greater than 1. The program determines if the number entered is prime and writes a message to standard output stream stating whether the number is prime or not. For example, if the user enters 42, the program displays "42 is not prime." If the user enters 47, the program displays "47 is prime."

Be sure to test your program's output with 8 different numbers. It is important to test your program's output after compiling it to make sure that your code is correct. Document these test cases at the bottom of your code, showing the input and output of each. Example:

~~~~
/*
n      result
1      prime
2      not prime
3      prime

and so on
*/
~~~~

## Exercise 5: Detecting prime numbers with functions (10 points)

Implement a function that takes an integer value and returns true if the integer is a prime number and false otherwise. The function should have the following signature.

~~~
bool isPrime(int n)
~~~

Include the function in a console program that calls the isPrime function with a range of values that test several common cases as well as the boundary cases. Use cout for each test case. 

## Exercise 6: Factoring numbers (10 points)

Write a console program that asks the user to enter a positive integer greater than 1. The program computes the prime factors of the number and prints them. For example, if the user enters 100, the program displays 2 2 5 5.

Develop 8 test cases and verify that your program runs correctly for them. The test cases should contain some prime numbers as well as non-prime numbers. Include tests for edge cases, such as the numbers 2 (the first prime) and 4 (the first non-prime).

Include a description of your test cases in a multi-line comment near the top of your source code. Make sure the comment is nicely organized and easy to read and understand.

