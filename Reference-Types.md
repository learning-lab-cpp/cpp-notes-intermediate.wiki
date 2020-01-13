# Reference Types

C++ includes a type known as a reference. A reference type is simply an alias for another type. It "refers to" or "references" another type in your code.  A reference type overloads the use of the `&` operator. So far you have seen the `&` operator used to represent the address-of operator for obtaining the address of a variable. References also use this operator to denote a reference to another variable.  

You declare a reference type using a syntax similar to declaring a pointer variable. That is, you declare the data type of the C++ variable or object that will be referred to, then you use the `&` character followed immediately by the reference type name. Finally, it's important to note that when declaring a reference, you must assign it at that time. It behaves similar to a constant in this sense. An example demonstrates the declaration.

```cpp
int num = 3;
int &refNum = num;
int &refNum2; // error (not initialized)
cout << refNum << endl;
```

In the code sample above we create an integer variable called `num` and assign it a value of 3. Next we declare a reference called `refNum`. The `&` character tells us this is a reference value. Note that we immediately assign it to the `num` variable. This binds `refNum` to `num`. This reference cannot be reassigned later in program code.  

The third line in the code sample will cause an error because it has not been initialized. The last line will output the value 3, which is correct because `refNum` is an alias or reference to `num`, which holds the value 3.  

To see how this affects the original value of `num`, let's create another small code sample that displays the value for `num`, modifies it through `refNum`, then outputs the memory addresses of `num` and `refNum`.

```cpp
int num = 3;
int &refNum = num;

cout << "num contains " << num << endl;
cout << "refNum contains " << refNum << endl;

refNum++;    // increment refNum by 1

cout << "num contains " << num << endl;
cout << "refNum contains " << refNum << endl;
cout << "refNum is located at " << &refNum << " and num is located at " << &num << endl;
```
