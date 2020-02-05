# Friend Classes

A class can define another class as its friend. A friend class can access all the members of the first class. This is useful if you have a "binary system", that is two classes that are intimately related to each other. 

A good example of friend classes is the "handle-body" idiom in C++. This idiom splits one semantic class into two related class - a "body" class that defines the private data, and a "handle" class that defines the public behavior. The body defines the handle class as a friend class, so that the handle class can access all the members (including private members) in the body class. 

The following code listings show how to implement the handle-body idiom in C++ using friend classes.

_Body.h_

```h
class Handle;  // Forward reference of the "handle" class, so the compiler knows about it.

class Body
{
    friend class Handle;

private:
    int someData;
};
```

_Handle.h_

```h
#pragma once
#include "Body.h"

class Handle
{
private:
    Body * body;   // The "handle" class typically maintains an internal instance of the "body" class.

public:
    Handle();
    ~Handle();

    void someOperationOnBody(int);
};
```

_Handle.cpp_

```cpp
#include <iostream>
#include "Handle.h"

Handle::Handle() : body{ new Body }  // Create the underlying "body" object.
{   
}

Handle::~Handle()
{
    delete body;      // Delete the underlying "body" object.
    std::cout << "Destructor of Handle class." << '\n';
}

void Handle::someOperationOnBody(int data)
{
    body -> someData = data;    // Perform operations on the underlying "body" object.
    std::cout << data << " is written." << '\n';
}
```

Client code just works with the "handle" class - the client code has no knowledge of the underlying "body" class. Consider the following example:

_Main.cpp_

```cpp

#include "Handle.h"

int main()
{
    Handle h;
    h.someOperationOnBody(10);

    return 0;
}

// Output:
// 10 is written.
// Destructor of Handle class.
```

[Code](https://github.com/learning-lab-cpp/cpp-notes-intermediate/tree/master/src/FriendClass)