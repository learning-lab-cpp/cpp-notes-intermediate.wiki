# Friend Functions

A class can define an external function as a friend function. This allows the friend function to access all the members of the class, including private members. Friend functions are non-members, which means they don't receive a "this" pointer. Consequently, they must require an explicit parameter to access an object. 

The following example shows how a class can declare an external function named SomeExternalFunction() as a friend function of the class. SomeExternalFunction() receives a reference parameter that identifies the object the function will deal with: 

_MyClass.h_

```cpp

class MyClass
{
    friend void SomeExternalFunction(MyClass & targetObject);

    // Data members and member functions, as required.
    ...
};
```
The following code snippet shows how you might implement SomeExternalFunction(). Typically, you put friend function implementations in the same source file as member function implementations, because they are all part of the semantic meaning of the same class. However you don't prefix friend functions with the ClassName:: syntax, because they are not members of the class:

_MyClass.cpp_

```cpp
#include "MyClass.h"

void SomeExternalFunction(MyClass & targetObject)
{
    // Access any members on the target object, i.e. public, private, or protected members.
    ...
}
```

_Code Sample_

_MyClass.h_

```h
#pragma once

class MyClass
{
private:
    int value;

public:
    MyClass();
    ~MyClass();

    void setValue(int);
    friend void print(MyClass);
};
```

_MyClass.cpp_

```cpp
#include <iostream>
#include "MyClass.h"

MyClass::MyClass()
{
}

MyClass::~MyClass()
{
}

void MyClass::setValue(int value)
{
    this -> value = value;
}

void print(MyClass mc)
{
    std::cout << mc.value << '\n';
}
```

_main.cpp_

```cpp
#include "MyClass.h"

int main()
{
    MyClass mc;
    mc.setValue(10);
    print(mc); // 10

    return 0;
}
```

[Code](https://github.com/learning-lab-cpp/cpp-notes-intermediate/tree/master/src/FriendFunction)