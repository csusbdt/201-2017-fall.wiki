## Learning Objectives of this Assignment

* Continue learning how to work from the Linux command line.
* Learn how to write programs to solve simple problems.
* Learn the bool data type.
* Learn about comparison operators (==, <=, !=, etc.) and boolean operators (and, or, not).

## Exercise 1: Working with Folders/Directories

Create the following directories using the command line.
Do not create these folders using a file system browser.

__Step 1:__

On your local machine, under your home directory, create a folder named _Academics._

Under the Academics folder, create three subfolders named _Fall2017_, _Winter2018_ and _Spring2018_.

Under the Fall2017 folder, create subfolders for each of the classes you are taking.  For example, you would create a subfolder under Fall2017 named _CSE201_.

Under the CSE201 folder, create subfolders named _Lecture_ and _Lab_.

__Step 2:__

Create the same folder hierarchy in the [Google Drive](https://www.google.com/drive/) that comes with your Coyote email ID.

## Exercise 2: Working with folders and files

__Step 1:__

Create the following files and folders.
Use a text editor to put some text in each of the files.
For example, in horses.txt you can write _I own 5 horses._

~~~
~/farm1/
    animals/
        horses.txt
        wheat.txt
        peanuts.txt
        apples.txt
        rice.txt
        cars.txt
    crops/
        oats.txt
        dog.txt
        bicycle.txt
        cat.txt
        cow.txt
        chicken.txt
~~~

__Step 2:__

Copy the entire _farm1_ folder to a new folder named _farm2_.
Rearrange the files in farm2 so that the animal files go under the animals folder 
and the crop files go under the crops folder.
Delete the files that do not represent either animals or crops.

## Exercise 3: Practice with mathematical expressions (10 points)

Write a console program that prompts the user for 2 double precision floating point values x and y. Have the program compute and display the sine of the average of x and y.

The sine function is declared in the cmath header so you'll need to include it as follows.

~~~
#include <cmath>
~~~

## Exercise 4: The _if_ Statement (10 points)

Write a C++ program that prompts the user to enter a temperature.
If the user enters a number greater than 85, then the program should print "Turn the AC on."

## Exercise 5: OR operator (10 points)

Write a C++ program that prompts the user for a temperature.  If the user enters a number between 70 and 85, then print "good weather" else print "bad weather".  Use the __or__ operator (||) to solve this problem.

## Exercise 6: AND operator (10 points)

Provide a solution to exercise 5 using the __and__ operator (&amp;&amp;).

## Exercise 7: The _if-else_ Statement (10 points)

Write a C++ program that prompts the user to enter a number between 3 and 12, inclusive. If the user enters a number inside [3, 12], the program displays "good number", otherwise the program displays "bad number".

## Exercise 8: The else-if statement (10 points)

Write a C++ program that prompts the user for a temperature value. The program should print "cool" when the temperature is greater than 40 and less than or equal to 60, should print "warm" when the temperature is greater than 60 and less than or equal to 85 and should print "don't go outside" for all other temperature values.

## Exercise 9: The switch statement (10 points)

Provide a solution to exercise 8 using a switch statement.
