When the name of a variable or function is defined in a program,
the places where that name is visible is referred to as the _scope_ of the name.
For example, consider the following program.

~~~
int main() {
   int k = 3;
   cout << addOne(k); // prints 4
}

int addOne(int i) { 
   return i + 1; 
}
~~~

The above code will not compile because the function _addOne_ is defined after the main function
and so it is no visible to the main function.  You can fix this problem in one of 2 ways.
In the first way, you move the function so that it precedes the main function,
which is shown in the following.

~~~
int addOne(int i) { 
   return i + 1; 
}

int main() {
   int k = 3;
   cout << addOne(k); // prints 4
}
~~~

In the second way, you use a _forward declaration_ to declare the existence of the function
and information needed to call it (name, return type, parameters).  The definition of the function
can then be done after code that calls it.  The following code illustrates this.

~~~
int addOne(int i);

int main() {
   int k = 3;
   cout << addOne(k); // prints 4
}

int addOne(int i) { 
   return i + 1; 
}
~~~

So a name needs to be declared before it is used.

